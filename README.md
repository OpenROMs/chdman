# chdman (standalone)

`chdman` — the MAME Compressed Hunks of Data (CHD) manager — extracted from the
MAME source tree so it can be built without cloning MAME.

Extracted from MAME `d2ab267b7313a30460d96fc76a5ed01ab501b8be` (release
`mame0289`, 2026-12-02). See `MAME_VERSION`.

## Build

Requirements:

- CMake ≥ 3.20
- A C++20 compiler (GCC 10+, Clang 12+, MSVC 2022). MAME uses `std::endian`
  and `requires` clauses, so C++17 is not sufficient for current sources.
- zlib development headers (CMake fetches and builds a static copy if absent,
  which is what the Windows CI job does)
- POSIX (Linux/macOS) or Windows (MSVC or mingw-w64). `libutil` is linked on
  Linux for `openpty`.

The build defines `LSB_FIRST` on little-endian targets, as MAME does, so CHD
SHA-1 header fields are written in the format upstream `chdman` produces.

```sh
cmake -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build -j"$(nproc)"
./build/chdman --help
```

Windows (Visual Studio 2022):

```powershell
cmake -B build -G "Visual Studio 17 2022" -A x64
cmake --build build --config Release
.\build\Release\chdman.exe --help
```

Cross-compile from Linux with mingw-w64:

```sh
sudo apt-get install g++-mingw-w64-x86-64
cmake -B build-win -DCMAKE_TOOLCHAIN_FILE=cmake/mingw-w64-x86_64.cmake \
  -DCMAKE_BUILD_TYPE=Release
cmake --build build-win
```

## Commands

```
info        verify      createraw   createhd    createcd
createdvd   createld    extractraw  extracthd   extractcd
extractdvd  extractld   copy        addmeta     delmeta
dumpmeta    listtemplates
```

Help for a command: `chdman help <command>`.

## Layout and provenance

Every file below is copied verbatim from MAME (copyright headers intact);
`extract.py` reproduces this tree from a MAME checkout.

| Path | Source in MAME | Why it is here |
| --- | --- | --- |
| `src/chdman.cpp` | `src/tools/chdman.cpp` | The tool itself: command parsing, CHD creation/extraction, HD templates. |
| `src/util/chd.cpp` | `src/lib/util/` | CHD container format, header/metadata handling, compression orchestration. |
| `src/util/chdcodec.cpp` | `src/lib/util/` | Hunk codecs (zlib/deflate, LZMA, zstd, FLAC, huffman). |
| `src/util/huffman.cpp` | `src/lib/util/` | Huffman codec used by CHD v1–v4. |
| `src/util/flac.cpp` | `src/lib/util/` | FLAC wrapper used for CD audio compression (`cdfl`). |
| `src/util/avhuff.cpp`, `aviio.cpp`, `bitmap.cpp`, `palette.cpp`, `vbiparse.cpp` | `src/lib/util/` | Laserdisc/AV CHD support (`createav`/`extractav` paths) and VBI metadata. |
| `src/util/cdrom.cpp`, `dvdrom.cpp` | `src/lib/util/` | CD/DVD sector formats for `createcd`/`extractcd`/`createdvd`. |
| `src/util/hashing.cpp`, `hash.cpp`, `md5.cpp` | `src/lib/util/` | SHA1/MD5 metadata written into CHD headers and used by `verify`. |
| `src/util/corefile.cpp`, `ioprocs*.cpp` | `src/lib/util/` | `core_file` abstraction and stream/filter readers used by every codec. |
| `src/util/corestr.cpp`, `coreutil.cpp`, `corealloc.cpp`, `coretmpl.h`, `utilfwd.h`, `abi.h`, `bitstream.h`, `multibyte.h`, `vecstream.cpp`, `timeconv.cpp`, `unicode.cpp`, `strformat.cpp`, `path.cpp` | `src/lib/util/` | Utility layer the above depend on (string formatting, paths, UTF-8, bit readers, allocation). |
| `src/osd/osdcore.cpp`, `osdcore.h`, `osdcomm.h`, `osdfile.h`, `osdepend.h` | `src/osd/` | OSD core: `osd_printf_*`, `osd_ticks`, `osd_sleep`, output stack. |
| `src/osd/osdsync.cpp`, `osdsync.h` | `src/osd/` | `osd_work_queue` used by the multi-threaded compressor. |
| `src/osd/posixfile.cpp`, `posixsocket.cpp`, `posixptty.cpp` | `src/osd/modules/file/` | POSIX `osd_file` implementation (regular files; socket/ptty paths are linked but unused). |
| `src/osd/winfile.cpp`, `winfile.h`, `winptty.cpp`, `winsocket.cpp`, `windir.cpp` | `src/osd/modules/file/` | Windows `osd_file` implementation (regular files, named pipes, sockets, directory iteration). |
| `src/osd/winutil.cpp`, `winutil.h`, `winutf8.h` | `src/osd/windows/` | Win32 helpers used by the file backends (`win_error_to_error_condition`, `osd_subst_env`, entry metadata). |
| `src/osd/strconv.cpp`, `eminline.h`, `eigcc*.h`, `eivc*.h` | `src/osd/` | Compiler intrinsics and string conversion helpers pulled in by the OSD headers. |
| `src/osd/osdlib_mini.cpp` | — (this project) | 12-line POSIX shim providing `osd_getenv`; MAME's `osdlib_unix.cpp` would drag in SDL. |
| `src/osd/osdlib_win.cpp` | — (this project) | Windows shim providing `osd_getenv` via `GetEnvironmentVariableA`. |
| `src/version.cpp` | — (generated) | `build_version` string; MAME generates this at build time from git metadata. |
| `vendor/lzma` | `3rdparty/lzma` | 7-Zip SDK: LZMA codec and 7z reader headers. |
| `vendor/flac` | `3rdparty/flac` | libFLAC 1.4.3 for CD audio compression. |
| `vendor/zstd` | `3rdparty/zstd` | Zstandard codec (`zstd` CHD compression). |
| `vendor/utf8proc` | `3rdparty/utf8proc` | Unicode normalisation used by `unicode.cpp`/`path.cpp`. |

### Deliberately excluded

| Excluded | Reason |
| --- | --- |
| `src/lib/util/unzip.cpp`, `un7z.cpp`, `archiver.cpp`, `zippath.cpp`, `expat` | chdman never opens `.zip`/`.7z` inputs; these exist for other MAME tools. Removing them also drops the expat dependency. |
| `src/lib/util/delegate.cpp` | Only needed by `mfpresolve.h`; no chdman code path uses it. |
| `src/lib/util/harddisk.cpp` | The HD template table is compiled directly into `chdman.cpp`. |
| `src/osd/modules/file/stdfile.cpp` | Provides `osd_file::open_stdio` (stdin/stdout files); needs OSD pieces absent from the mini OSD and is unused by chdman. |
| `src/lib/formats/` | `cdrom.cpp` lives in `src/lib/util/` in current MAME; `src/lib/formats` holds floppy/tape formats only. |
| Full OSD (SDL, input, render, sound) | Not needed by a command-line tool. |

## Verification

- Builds clean with GCC 14 on Linux (0 errors; the only warning is a known
  `-Wstringop-overflow` false positive inside libstdc++ triggered from
  `util::edit_distance`, not from the extracted sources).
- `createhd` → `verify` → `extracthd` round-trip is byte-identical.
- All four codecs exercised end-to-end: `zlib`, `lzma`, `zstd`, `flac` — each
  passes `chdman verify` with both raw and overall SHA1 OK.
- `createcd`/`extractcd` round-trip of a MODE1/2048 image is byte-identical.
- `listtemplates` and `createhd -tp pci-ide-4gb` work.
- Cross-compiles with mingw-w64 (`cmake/mingw-w64-x86_64.cmake`); the resulting
  `chdman.exe` links the mingw runtime statically and imports only system DLLs.
- The Windows binary was smoke-tested under Wine: `--help` prints usage, and a
  zlib `createraw` → `verify` round-trip reports both SHA1 checks OK.

## Keeping in sync with MAME

`extract.py` copies the exact file list above from a MAME checkout:

```sh
git clone --depth 1 --filter=blob:none --sparse https://github.com/mamedev/mame.git /tmp/mame
cd /tmp/mame && git sparse-checkout set src/tools src/lib/util src/osd \
  src/osd/modules/file src/osd/windows \
  3rdparty/lzma 3rdparty/flac 3rdparty/zstd 3rdparty/utf8proc
python3 extract.py /tmp/mame /path/to/chdman-standalone
```

`.github/workflows/sync.yml` runs this weekly, builds the result, and only
commits when the build and smoke test pass — so a MAME refactor shows up as a
failed run rather than a broken commit.

## Caveats

- **C++20 is required.** MAME moved to C++20; `coretmpl.h` uses `requires` and
  `chdcodec.cpp` uses `std::endian`.
- **zlib is a system dependency** (as in MAME's own build, which links
  `ext_lib("zlib")`); the other codecs are vendored. When no zlib package is
  found, CMake fetches and builds a static copy, which is how the Windows CI
  image builds.
- **`-version`/help string is static.** MAME derives it from git; here it is
  baked in by `extract.py` at sync time.
- **Cross-platform OSD.** POSIX builds use `posixfile.cpp`/`posixptty.cpp`;
  Windows builds use `winfile.cpp`/`winptty.cpp`/`winsocket.cpp` plus
  `winutil.cpp`. CMake selects the right set; the core is identical.
- **No archive inputs.** `chdman -i` accepts plain files only in this build
  (that matches upstream chdman behaviour).

## License

GPL-2.0. `LICENSE` is MAME's `COPYING` file, copied verbatim; every source file
keeps its original copyright header.
