cmake_minimum_required(VERSION 3.16.0)

project(ComponentRuby C)

include(ExternalProject)
include(ProcessorCount)

set(CRUBY_VERSION "4.0.6" CACHE STRING "CRuby release to build")
set(CRUBY_SHA256
    "837d299e8f7ddf2be31a229a7a7e019d354979825117989acb3b32b1a9be262a"
    CACHE STRING "SHA256 of the CRuby release tarball"
)

if(NOT TARGET muslc_imported)
    message(FATAL_ERROR "muslc_imported not found; CAmkES build environment is not set up")
endif()

# Derive the staged musl install from the target CAmkES already exports, rather
# than hardcoding a path into the build tree.
get_target_property(CRUBY_MUSL_LIBC muslc_imported IMPORTED_LOCATION)
get_filename_component(CRUBY_MUSL_LIBDIR "${CRUBY_MUSL_LIBC}" DIRECTORY)
get_filename_component(CRUBY_MUSL_STAGE "${CRUBY_MUSL_LIBDIR}" DIRECTORY)

ProcessorCount(CRUBY_JOBS)
if(CRUBY_JOBS EQUAL 0)
    set(CRUBY_JOBS 1)
endif()

set(CRUBY_PREFIX "${CMAKE_CURRENT_BINARY_DIR}/cruby")
set(CRUBY_SRC_DIR "${CRUBY_PREFIX}/src/cruby_external")
set(CRUBY_BUILD_DIR "${CRUBY_PREFIX}/build")
set(CRUBY_STATIC_LIB "${CRUBY_BUILD_DIR}/libruby-static.a")

# Statically linked extensions are not part of libruby-static.a: common.mk:400
# builds that archive from the core objects only, and common.mk:398 links the
# extensions separately. extinit.c registers each one under its ".so" name via
# ruby_init_ext, so `require 'io/console'` resolves without touching the
# filesystem.
set(CRUBY_EXT_INIT_OBJ "${CRUBY_BUILD_DIR}/ext/extinit.o")
set(CRUBY_EXT_CONSOLE_LIB "${CRUBY_BUILD_DIR}/ext/io/console/console.a")
set(CRUBY_EXT_WAIT_LIB "${CRUBY_BUILD_DIR}/ext/io/wait/wait.a")
# json is two extensions under one directory; ext/json itself has no C source.
# extinit.c registers them as json/ext/parser.so and json/ext/generator.so, which
# is what json/ext.rb requires.
set(CRUBY_EXT_JSON_PARSER_LIB "${CRUBY_BUILD_DIR}/ext/json/parser/parser.a")
set(CRUBY_EXT_JSON_GENERATOR_LIB "${CRUBY_BUILD_DIR}/ext/json/generator/generator.a")

# Encodings are static as well (ENCSTATIC = static), and the generated
# enc/encinit.c provides the real Init_enc. libruby-static.a also carries
# dmyenc.o, whose Init_enc does nothing; dmyenc.c:11 notes that a statically
# linked ruby is supposed to use enc/encinit.c instead. Linking the generated
# object is therefore what keeps the encodings from going unregistered.
set(CRUBY_ENC_INIT_OBJ "${CRUBY_BUILD_DIR}/enc/encinit.o")
set(CRUBY_ENC_LIB "${CRUBY_BUILD_DIR}/enc/libenc.a")
set(CRUBY_TRANS_LIB "${CRUBY_BUILD_DIR}/enc/libtrans.a")


# The extensions linked in. Kept in a variable so the configure step can be made
# to depend on it below.
#
# Each entry is matched against every directory holding an extconf.rb with
# File.fnmatch (extmk.rb), one directory at a time, so "json" selects ext/json
# alone -- which has no C source and builds nothing -- and json/* is what selects
# json/parser and json/generator.
set(CRUBY_EXTS "io/console,io/wait,json,json/*")

# The compiler flags CRuby is built with. The optimisation level has to be given
# here: configure puts its own -O3 in $(cflags), but the generated Makefile
# compiles with $(CFLAGS) alone, and once CFLAGS comes from the environment
# nothing adds $(cflags) to it. Without -O3 here the interpreter is built at -O0.
# The value matches CRuby's default optflags.
set(CRUBY_CFLAGS "--sysroot=${CMAKE_SYSROOT} -m64 -D__KERNEL_64__ -march=nehalem -O3 -fno-fast-math")

ExternalProject_Add(
    cruby_external
    PREFIX "${CRUBY_PREFIX}"
    URL "https://cache.ruby-lang.org/pub/ruby/4.0/ruby-${CRUBY_VERSION}.tar.gz"
    URL_HASH "SHA256=${CRUBY_SHA256}"
    SOURCE_DIR "${CRUBY_SRC_DIR}"
    BINARY_DIR "${CRUBY_BUILD_DIR}"
    # CRuby configure probes the staged musl headers and libc.a, so musl has to
    # be staged first.
    DEPENDS muslc_gen
    CONFIGURE_COMMAND
        ${CMAKE_COMMAND} -E env
            "CC=${CMAKE_C_COMPILER}"
            "CPPFLAGS=--sysroot=${CMAKE_SYSROOT} -I${CRUBY_MUSL_STAGE}/include"
            "CFLAGS=${CRUBY_CFLAGS}"
            "LDFLAGS=--sysroot=${CMAKE_SYSROOT} -L${CRUBY_MUSL_STAGE}/lib -static"
            "LIBS=${CRUBY_MUSL_STAGE}/lib/libc.a"
        "${CRUBY_SRC_DIR}/configure"
            --host=x86_64-linux-musl
            # Force cross-compilation mode so configure never runs target binaries.
            --build=x86_64-pc-linux-gnu
            --disable-shared
            --disable-install-doc
            --with-compress-debug-sections=no
            --without-gmp
            --with-static-linked-ext
            # Without this, miniruby fails with 'RUBY_FUNCTION_NAME_STRING' undeclared.
            rb_cv_function_name_string=__func__
            # The seL4 sysroot provides neither zlib.h nor libz.a.
            ac_cv_lib_z_uncompress=no
            # The CAmkES static morecore path does not implement mremap.
            ac_cv_func_mremap=no
            # No process control in a CAmkES component.
            ac_cv_func_fork=no
            ac_cv_func_vfork=no
            ac_cv_func_popen=no
            ac_cv_func_getpgrp=no
            ac_cv_func_setpgid=no
            # configure runs without -nostdinc and finds gcc's C23 stdckdint.h,
            # but CAmkES components compile with -nostdinc, where only the staged
            # musl headers are visible and stdckdint.h is absent. Force CRuby onto
            # its __builtin_*_overflow fallback instead.
            ac_cv_header_stdckdint_h=no
            # reline needs io/console and io/wait, and Termfront needs json.
            # Building every extension would fail on the ones wanting zlib,
            # openssl and friends, none of which exist in this sysroot. ext/Setup
            # is no longer consulted in Ruby 4.0; exts.mk is generated from
            # configure's selection instead.
            --with-ext=${CRUBY_EXTS}
        # exts.mk records which extensions are built, but nothing in common.mk
        # makes it stale when configure runs again: it depends on
        # ext/configure-ext.mk, which is rewritten only when its text changes,
        # and on timestamp files made once. Removing it here, which only
        # happens when configure does, has the next make regenerate it from
        # the new selection.
        COMMAND ${CMAKE_COMMAND} -E rm -f exts.mk
    # common.mk:292 has main depend on both exts and libencs; building exts alone
    # leaves the encodings unbuilt (common.mk:991).
    BUILD_COMMAND make -j${CRUBY_JOBS} exts
    COMMAND make -j${CRUBY_JOBS} libencs
    COMMAND make -j${CRUBY_JOBS} libruby-static.a
    INSTALL_COMMAND ""
    BUILD_BYPRODUCTS
      "${CRUBY_STATIC_LIB}"
      "${CRUBY_EXT_INIT_OBJ}"
      "${CRUBY_EXT_CONSOLE_LIB}"
      "${CRUBY_EXT_WAIT_LIB}"
      "${CRUBY_EXT_JSON_PARSER_LIB}"
      "${CRUBY_EXT_JSON_GENERATOR_LIB}"
      "${CRUBY_ENC_INIT_OBJ}"
      "${CRUBY_ENC_LIB}"
      "${CRUBY_TRANS_LIB}"
    # Stream configure/build output instead of capturing it to log files. During
    # bring-up the failures are the point.
    USES_TERMINAL_DOWNLOAD TRUE
    USES_TERMINAL_CONFIGURE TRUE
    USES_TERMINAL_BUILD TRUE
)

# Mirror the muslc_imported pattern: wrapping the archive in an IMPORTED target
# lets DeclareCAmkESComponent take it by name and lets CMake order the build.
# ExternalProject runs configure once and never again: a change to the arguments
# above does not make it stale, so a build tree configured before an extension
# was added keeps an exts.mk without it, and the link then fails on an archive
# that was never built. Recording the list in a file and making configure
# depend on it closes that gap. file(CONFIGURE) only touches the file when the
# contents differ, so an unchanged list costs nothing.
#
# The compiler flags are recorded alongside, so that changing them configures
# again. That alone does not recompile anything: CRuby's objects depend on their
# sources and headers, not on the flags in the Makefile. A build tree whose
# objects predate a flag change has to be removed by hand.
set(CRUBY_EXTS_STAMP "${CRUBY_PREFIX}/configure-exts.txt")
file(CONFIGURE OUTPUT "${CRUBY_EXTS_STAMP}" CONTENT "${CRUBY_EXTS}\n${CRUBY_CFLAGS}\n")
ExternalProject_Add_StepDependencies(cruby_external configure "${CRUBY_EXTS_STAMP}")

add_library(cruby_static STATIC IMPORTED GLOBAL)
add_dependencies(cruby_static cruby_external)
set_property(TARGET cruby_static PROPERTY IMPORTED_LOCATION "${CRUBY_STATIC_LIB}")

add_library(cruby_ext_init OBJECT IMPORTED GLOBAL)
add_dependencies(cruby_ext_init cruby_external)
set_property(TARGET cruby_ext_init PROPERTY IMPORTED_OBJECTS "${CRUBY_EXT_INIT_OBJ}")

add_library(cruby_ext_console STATIC IMPORTED GLOBAL)
add_dependencies(cruby_ext_console cruby_external)
set_property(TARGET cruby_ext_console PROPERTY IMPORTED_LOCATION "${CRUBY_EXT_CONSOLE_LIB}")

add_library(cruby_ext_wait STATIC IMPORTED GLOBAL)
add_dependencies(cruby_ext_wait cruby_external)
set_property(TARGET cruby_ext_wait PROPERTY IMPORTED_LOCATION "${CRUBY_EXT_WAIT_LIB}")

add_library(cruby_ext_json_parser STATIC IMPORTED GLOBAL)
add_dependencies(cruby_ext_json_parser cruby_external)
set_property(TARGET cruby_ext_json_parser PROPERTY IMPORTED_LOCATION "${CRUBY_EXT_JSON_PARSER_LIB}")

add_library(cruby_ext_json_generator STATIC IMPORTED GLOBAL)
add_dependencies(cruby_ext_json_generator cruby_external)
set_property(TARGET cruby_ext_json_generator PROPERTY IMPORTED_LOCATION "${CRUBY_EXT_JSON_GENERATOR_LIB}")

# Termfront, the terminal FPS the launcher runs alongside the slides. It is pure
# Ruby, so it is only unpacked: its lib/ and the event data it reads go into the
# archive, and nothing is built. Pinned like CRuby, so that the archive does not
# change underneath a build.
set(TERMFRONT_COMMIT "0e71130c289df3c62014fefd0e15ae73da0cc41d" CACHE STRING "Termfront commit to embed")
set(TERMFRONT_SHA256
    "f30e3a18a1dd97d94a77e2ad29bcdb61806689cace14f0a0331c79900086d77d"
    CACHE STRING "SHA256 of the Termfront source tarball"
)
set(TERMFRONT_SRC_DIR "${CMAKE_CURRENT_BINARY_DIR}/termfront/src/termfront_external")

ExternalProject_Add(
    termfront_external
    PREFIX "${CMAKE_CURRENT_BINARY_DIR}/termfront"
    URL "https://github.com/S-H-GAMELINKS/termfront/archive/${TERMFRONT_COMMIT}.tar.gz"
    URL_HASH "SHA256=${TERMFRONT_SHA256}"
    SOURCE_DIR "${TERMFRONT_SRC_DIR}"
    CONFIGURE_COMMAND ""
    BUILD_COMMAND ""
    INSTALL_COMMAND ""
)

add_library(cruby_enc_init OBJECT IMPORTED GLOBAL)
add_dependencies(cruby_enc_init cruby_external)
set_property(TARGET cruby_enc_init PROPERTY IMPORTED_OBJECTS "${CRUBY_ENC_INIT_OBJ}")

add_library(cruby_enc STATIC IMPORTED GLOBAL)
add_dependencies(cruby_enc cruby_external)
set_property(TARGET cruby_enc PROPERTY IMPORTED_LOCATION "${CRUBY_ENC_LIB}")

add_library(cruby_trans STATIC IMPORTED GLOBAL)
add_dependencies(cruby_trans cruby_external)
set_property(TARGET cruby_trans PROPERTY IMPORTED_LOCATION "${CRUBY_TRANS_LIB}")

# The archive carries both this repository's scripts and the Ruby library files
# reline needs, because there is only one _cpio_archive symbol pair and
# libsel4muslcsys registers exactly one archive.
set(RUBY_SCRIPT_DIR "${CMAKE_CURRENT_LIST_DIR}/scripts")
set(RUBY_ARCHIVE_STAGE "${CMAKE_CURRENT_BINARY_DIR}/archive-root")
set(RUBY_ARCHIVE_CPIO "${CMAKE_CURRENT_BINARY_DIR}/ruby_archive.cpio")
# Everything under scripts/ goes into the archive, so a change to any of it has
# to rebuild. CONFIGURE_DEPENDS re-runs the glob when the directory changes,
# which is what makes a newly added script or deck picked up without a manual
# CMake run.
file(GLOB RUBY_SCRIPT_FILES CONFIGURE_DEPENDS "${RUBY_SCRIPT_DIR}/*")

set(RUBY_ARCHIVE_ASM "${CMAKE_CURRENT_BINARY_DIR}/ruby_archive.S")
set(RUBY_ARCHIVE_OBJ "${CMAKE_CURRENT_BINARY_DIR}/ruby_archive.o")

# Depends on cruby_external because rbconfig.rb is produced by CRuby's configure.
add_custom_command(
    OUTPUT "${RUBY_ARCHIVE_OBJ}"
    COMMAND "${CMAKE_CURRENT_LIST_DIR}/make-archive.sh"
            "${CRUBY_SRC_DIR}"
            "${CRUBY_BUILD_DIR}"
            "${TERMFRONT_SRC_DIR}"
            "${RUBY_SCRIPT_DIR}"
            "${RUBY_ARCHIVE_STAGE}"
            "${RUBY_ARCHIVE_CPIO}"
            "${RUBY_ARCHIVE_ASM}"
            "${RUBY_ARCHIVE_OBJ}"
            "${CMAKE_C_COMPILER}"
    DEPENDS cruby_external termfront_external ${RUBY_SCRIPT_FILES}
    BYPRODUCTS "${RUBY_ARCHIVE_CPIO}" "${RUBY_ARCHIVE_ASM}"
    COMMENT "Generate embedded Ruby CPIO archive"
    VERBATIM
)

add_custom_target(ruby_archive_gen DEPENDS "${RUBY_ARCHIVE_OBJ}")

add_library(ruby_archive OBJECT IMPORTED GLOBAL)
add_dependencies(ruby_archive ruby_archive_gen)
set_property(TARGET ruby_archive PROPERTY IMPORTED_OBJECTS "${RUBY_ARCHIVE_OBJ}")

# These include directories do not exist until cruby_external has built. That is
# fine: CAmkES resolves absolute include paths without requiring them to exist.
DeclareCAmkESComponent(
    Ruby
    SOURCES
        src/ruby.c
        src/hidden_command.c
        src/ruby_alloc.c
        src/ruby_libc_init.c
        src/ruby_syscall_fs.c
        src/console/fb_console.c
        src/console/font_8x16.c
        src/console/font_blocks.c
        src/console/font_shinonome.c
        src/xhci/hid.c
        src/xhci/pci.c
        src/xhci/xhci.c
        src/stub/ruby_ps2.c
        src/stub/ruby_pthread.c
        src/stub/ruby_syscall_clock.c
        src/stub/ruby_syscall_console.c
        src/stub/ruby_syscall_poll.c
        src/stub/ruby_syscall_proc.c
        src/stub/ruby_syscall_random.c
        src/stub/ruby_syscall_tty.c
    # The build type is Debug, which compiles at -O0. The console parses every
    # byte written to it and repaints glyphs pixel by pixel, once per frame, so
    # this component is optimised on its own; the kernel and the other
    # components keep their debug build.
    C_FLAGS
        -O2
    INCLUDES
        "${CRUBY_BUILD_DIR}/.ext/include/x86_64-linux-musl"
        "${CRUBY_SRC_DIR}/include"
    LIBS
        # extinit.o first: it needs Init_io_console and Init_io_wait from the
        # archives after it, and libruby's undefined Init_ext is satisfied by an
        # object regardless of position.
        cruby_ext_init
        cruby_ext_console
        cruby_ext_wait
        cruby_ext_json_parser
        cruby_ext_json_generator
        # Same shape as the extensions: encinit.o pulls Init_big5 and friends out
        # of the archives that follow it.
        cruby_enc_init
        cruby_enc
        cruby_trans
        cruby_static
        ruby_archive
)
