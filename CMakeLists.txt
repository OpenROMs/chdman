cmake_minimum_required(VERSION 3.20)
project(chdman LANGUAGES C CXX)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)
set(CMAKE_C_STANDARD 99)

if(NOT CMAKE_BUILD_TYPE AND NOT CMAKE_CONFIGURATION_TYPES)
    set(CMAKE_BUILD_TYPE Release CACHE STRING "Build type" FORCE)
endif()

# ---------------------------------------------------------------- system deps
find_package(ZLIB REQUIRED)
find_package(Threads REQUIRED)

if(UNIX AND NOT APPLE)
    find_library(UTIL_LIBRARY util REQUIRED)
endif()

# ------------------------------------------------------------ vendored deps
# 7-Zip SDK: MAME ships no CMake build for it, so the target is defined here.
# Source list and defines mirror MAME's scripts/src/3rdparty.lua.
file(GLOB LZMA_SOURCES CONFIGURE_DEPENDS ${CMAKE_CURRENT_SOURCE_DIR}/vendor/lzma/C/*.c)
add_library(lzma STATIC ${LZMA_SOURCES})
target_include_directories(lzma PUBLIC ${CMAKE_CURRENT_SOURCE_DIR}/vendor/lzma)
target_compile_definitions(lzma PUBLIC Z7_PPMD_SUPPORT Z7_ST)

set(BUILD_CXXLIBS OFF CACHE BOOL "" FORCE)
set(BUILD_PROGRAMS OFF CACHE BOOL "" FORCE)
set(BUILD_EXAMPLES OFF CACHE BOOL "" FORCE)
set(BUILD_TESTING OFF CACHE BOOL "" FORCE)
set(BUILD_DOCS OFF CACHE BOOL "" FORCE)
set(WITH_OGG OFF CACHE BOOL "" FORCE)
set(INSTALL_MANPAGES OFF CACHE BOOL "" FORCE)
set(INSTALL_PKGCONFIG_MODULES OFF CACHE BOOL "" FORCE)
set(INSTALL_CMAKE_CONFIG_MODULE OFF CACHE BOOL "" FORCE)
add_subdirectory(vendor/flac)

set(ZSTD_BUILD_PROGRAMS OFF CACHE BOOL "" FORCE)
set(ZSTD_BUILD_CONTRIB OFF CACHE BOOL "" FORCE)
set(ZSTD_BUILD_TESTS OFF CACHE BOOL "" FORCE)
set(ZSTD_BUILD_SHARED OFF CACHE BOOL "" FORCE)
set(ZSTD_BUILD_STATIC ON CACHE BOOL "" FORCE)
add_subdirectory(vendor/zstd/build/cmake)

set(UTF8PROC_INSTALL OFF CACHE BOOL "" FORCE)
set(UTF8PROC_ENABLE_TESTING OFF CACHE BOOL "" FORCE)
add_subdirectory(vendor/utf8proc)

# ------------------------------------------------------------------- chdman
add_executable(chdman
    src/chdman.cpp

    src/util/chd.cpp
    src/util/chdcodec.cpp
    src/util/huffman.cpp
    src/util/flac.cpp
    src/util/avhuff.cpp
    src/util/aviio.cpp
    src/util/bitmap.cpp
    src/util/palette.cpp
    src/util/vbiparse.cpp
    src/util/hashing.cpp
    src/util/hash.cpp
    src/util/md5.cpp
    src/util/strformat.cpp
    src/util/path.cpp
    src/util/corefile.cpp
    src/util/corealloc.cpp
    src/util/corestr.cpp
    src/util/coreutil.cpp
    src/util/ioprocs.cpp
    src/util/ioprocsstream.cpp
    src/util/ioprocsfilter.cpp
    src/util/unicode.cpp
    src/util/timeconv.cpp
    src/util/cdrom.cpp
    src/util/dvdrom.cpp
    src/util/vecstream.cpp

    src/osd/osdcore.cpp
    src/osd/osdsync.cpp
    src/osd/posixfile.cpp
    src/osd/posixsocket.cpp
    src/osd/posixptty.cpp
    src/osd/strconv.cpp
    src/osd/osdlib_mini.cpp

    src/version.cpp
)

target_include_directories(chdman PRIVATE
    src
    src/util
    src/osd
    vendor
)

if(WIN32)
    target_compile_definitions(chdman PRIVATE CRLF=3)
else()
    target_compile_definitions(chdman PRIVATE CRLF=2)
endif()

target_compile_definitions(chdman PRIVATE
    _FILE_OFFSET_BITS=64
    _GNU_SOURCE
)

target_link_libraries(chdman PRIVATE
    ZLIB::ZLIB
    lzma
    FLAC
    libzstd_static
    utf8proc
    Threads::Threads
)

if(UTIL_LIBRARY)
    target_link_libraries(chdman PRIVATE ${UTIL_LIBRARY})
endif()
