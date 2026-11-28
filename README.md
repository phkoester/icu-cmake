# icu-cmake

[![Linux](https://github.com/phkoester/icu-cmake/actions/workflows/ci-linux.yml/badge.svg?branch=main)](https://github.com/phkoester/icu-cmake/actions/workflows/ci-linux.yml?query=branch%3Amain)
[![macOS](https://github.com/phkoester/icu-cmake/actions/workflows/ci-macos.yml/badge.svg?branch=main)](https://github.com/phkoester/icu-cmake/actions/workflows/ci-macos.yml?query=branch%3Amain)
[![Windows](https://github.com/phkoester/icu-cmake/actions/workflows/ci-windows.yml/badge.svg?branch=main)](https://github.com/phkoester/icu-cmake/actions/workflows/ci-windows.yml?query=branch%3Amain)

icu-cmake adds a CMake build to [ICU4C](https://github.com/unicode-org/icu). It downloads the ICU4C release
source and data files, builds ICU’s own data tools, generates the ICU data from the text sources, and
builds the libraries shown in the following table.

With `BUILD_SHARED_LIBS` left `OFF`, they are static. With `BUILD_SHARED_LIBS` set to `ON`, they are shared:
`.so` on Linux, `.dylib` on macOS, and `.dll` on Windows. A Windows shared build also writes import libraries
(`.lib`) beside the DLLs.

| Linux (GNU, LLVM) | macOS (GNU, LLVM)    | Windows (LLVM, MSVC) | CMake Target | Content
| :-----------------| :--------------------| :------------------- | :----------- | :------
| `libicudata.a/so` | `libicudata.a/dylib` | `icudata.lib/dll`    | `ICU::data`  | the ICU data package (`icudtNNl` or `icudtNNb`)
| `libicui18n.a/so` | `libicui18n.a/dylib` | `icui18n.lib/dll`    | `ICU::i18n`  | internationalization library
| `libicuio.a/so`   | `libicuio.a/dylib`   | `icuio.lib/dll`      | `ICU::io`    | Unicode standard I/O library
| `libicutu.a/so`   | `libicutu.a/dylib`   | `icutu.lib/dll`      | `ICU::tu`    | tool utilities
| `libicuuc.a/so`   | `libicuuc.a/dylib`   | `icuuc.lib/dll`      | `ICU::uc`    | common library

icu-cmake may be used out of the box. Just fetch the content and link to the desired targets. It’s as simple
as that. See the [detailed instructions](#how-to-use-it-with-cmake).

## CMake Requirements

- CMake 4.2 or higher.
- Python 3.10 or higher. On Windows, both a native Windows Python and an MSYS Python will work.
- On Windows, a Developer Command Prompt from Microsoft Visual Studio is required.

## How to Use It with CMake

Adding icu-cmake to your project is straightforward:

```cmake
include(FetchContent)

# Select the desired ICU version
set(MY_ICU_VERSION 79.1)

# Look for an already-installed ICU package. If it can be found, there is nothing left to do
find_package(ICU ${MY_ICU_VERSION} COMPONENTS uc)
if(NOT ICU_FOUND)
  # Declare the icu-cmake repository
  FetchContent_Declare(
    icu-cmake
    GIT_REPOSITORY https://github.com/phkoester/icu-cmake.git
    GIT_TAG        v0.1.6
  )

  # Tell icu-cmake which ICU version we want, fetch the subproject
  set(ICU_CMAKE_ICU_VERSION ${MY_ICU_VERSION})
  FetchContent_MakeAvailable(icu-cmake)
endif()

# Link the common library to your target. That’s it!
target_link_libraries(my-target PRIVATE ICU::uc)
```

## How It Works

1. The release archives `icu4c-VERSION-sources.tgz` and `icu4c-VERSION-data.zip` are downloaded with
   `FetchContent`. (Since ICU 68, the data text sources are no longer part of the sources archive.)
2. `common`, `i18n`, `io`, and `toolutil` are compiled into object libraries, using the `sources.txt` files
   ICU ships in each directory.
3. ICU’s data tools (`genbrk`, `genccode`, `gencfu`, `gencnval`, `gendict`, `genrb`, `gensprep`, `icupkg`,
   `makeconv`, and `pkgdata`) are built against the object libraries and the stub data library.
4. `python -m icutools.databuilder` runs the tools on the text sources, `pkgdata` packs the result into
   `icudtNNl.dat` (little-endian) or `icudtNNb.dat` (big-endian), and `genccode` turns the archive into an
   assembly file (Linux, macOS), an object file (Windows), or a C file.
5. The libraries are assembled from the object libraries and the generated data. They are static unless
   `BUILD_SHARED_LIBS` is on. `ICU::uc` links `ICU::data` publicly, so consumers never have to care about
   link order. A static build publishes `U_STATIC_IMPLEMENTATION` through the library interface.

## CMake Variables

All of the following may be supplied either as defined CMake variables or as environment variables:

| Name                       | Type       | Default                                  | Description
| :------------------------- | :--------- | :--------------------------------------- | :----------
| `BUILD_SHARED_LIBS`        | `BOOL`     | `OFF`                                    | build shared libraries
| `BUILD_TESTING`            | `BOOL`     | `ON`                                     | enable testing
| `CMAKE_BUILD_TYPE`         | `STRING`   | `Release` if single configuration        | the build type (`Debug` or `Release`)
| `ICU_CMAKE_BUILD_ICU_TEST` | `BOOL`     | `ON` if top-level project                | build the ICU tests
| `ICU_CMAKE_BUILD_TEST`     | `BOOL`     | `ON` if top-level project                | build the smoke test
| `ICU_CMAKE_DATA_FORMAT`    | `STRING`   | `asm` (macOS, Linux), `object` (Windows) | how `genccode` emits the data: `asm`, `object`, or `c`
| `ICU_CMAKE_DATA_VERBOSE`   | `BOOL`     | `OFF`                                    | print every command of the ICU data build
| `ICU_CMAKE_ICU_VERSION`    | `STRING`   | `79.1`                                   | ICU version to download (`release-VERSION` tag; 78.1 and later use this naming scheme)

## Limitations

- No cross-compilation: the data tools must run on the build host.
- The `tzdata` override and ICU4J data are not built.
- ICU’s own tests are registered when `ICU_CMAKE_BUILD_ICU_TEST` is `ON`. Programs are discovered from the
  makefiles under `source/test`. `perf` benchmarks are not run by ICU’s `check` target. `hdrtst`, `depstest`,
  and `letest` are not registered. `letest` needs the layout library, which this project does not build.

## Third-Party Components

- [ICU](https://github.com/unicode-org/icu) ([license](license/ICU/LICENSE))

## License

Licensed under either of

- Apache License, Version 2.0 ([LICENSE-APACHE](LICENSE-APACHE) or
  http://www.apache.org/licenses/LICENSE-2.0)
- MIT license ([LICENSE-MIT](LICENSE-MIT) or http://opensource.org/licenses/MIT)

at your option.
