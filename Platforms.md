# Platforms

| OS | architectures | checked |
|---|---|---|
| Linux (glibc) | x86-64, x86, arm64 | CI on every push; 0.3.0 also built and tested on a Debian 13 arm64 VM |
| Windows | x64, x86 | CI on every push; each release checked on Windows 10 (x64, x86) and XP (x86) |
| macOS | arm64 | **theoretical support**: not tested on a Mac; see below |

What CI checks on Linux and Windows: the build, the tests, `pea selftest`,
and that each sample's `.pea` is the same bytes as on the others
(`hash.txt`). The model uses integer arithmetic only, so a `.pea` made
anywhere opens anywhere.

## macOS

macOS support is theoretical. GitHub's macOS machines are too busy to count
on, so neither CI nor a release waits for them: a separate workflow, run by
hand, builds PEA there and runs the same tests when a machine is free. The
macOS files of the releases up to 0.3.0 were built and passed those tests
on GitHub's machines; nobody has tried them on a Mac of their own. Later
releases may come without macOS files. If you use PEA on a Mac, please
[say how it went](https://github.com/YadeWira/PEA/issues).

## The runnable mode

`pea exe` packs on every platform, and every build writes the same
`.pex`; a `.pex` itself runs on Linux x86-64 only (Linux 3.19 or later).
