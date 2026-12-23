# Platforms

| OS | architectures | checked |
|---|---|---|
| Linux (glibc) | x86-64, x86, arm64 | CI on every push; 0.3.0 also built and tested on a Debian 13 arm64 VM |
| macOS | arm64 | CI on every push |
| Windows | x64, x86 | CI on every push; each release checked on Windows 10 (x64, x86) and XP (x86) |

What CI checks on every platform: the build, the tests, `pea selftest`,
and that each sample's `.pea` is the same bytes as on the others
(`hash.txt`). The model uses integer arithmetic only, so a `.pea` made
anywhere opens anywhere.

`pea exe` packs on every platform, and every build writes the same
`.pex`; a `.pex` itself runs on Linux x86-64 only (Linux 3.19 or later).
