# Platforms

| OS | architectures | checked |
|---|---|---|
| Linux (glibc) | x86-64, x86, arm64 | CI on every push |
| macOS | arm64 | CI on every push |
| Windows | x64, x86 | CI on every push; to be checked on the Windows 10 and XP machines before each release |

What CI checks on every platform: the build, the tests, `pea selftest`,
and that each sample's `.pea` is the same bytes as on the others
(`hash.txt`). The model uses integer arithmetic only, so a `.pea` made
anywhere opens anywhere.
