# Installing

There is no release yet. Until the first one, build PEA from its source
([[Building]]): FreePascal 3.2, and a C compiler for the library.

CI builds and tests, on every push:

| build | for |
|---|---|
| linux-x64 | Linux x86-64, glibc |
| linux-x86 | Linux x86 (32-bit), glibc |
| linux-arm64 | Linux arm64, glibc |
| macos-arm64 | macOS on Apple silicon |
| win64 | Windows x64 |
| win32 | Windows x86 |

Each CI run keeps the binaries as artifacts (Actions tab, the run, its
artifacts). A `.pea` made on any of them opens on any other
([[Platforms]]).

When there are releases, each will carry these binaries and `libpea` for
7-Zip ([[Library and 7-Zip|Library-and-7-Zip]]).
