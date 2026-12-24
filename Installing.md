# Installing

Each [release](https://github.com/YadeWira/PEA/releases) carries, per
platform, the `pea` command and `libpea` (the C library and 7-Zip plugin):

| platform | command | library | notes |
|---|---|---|---|
| Linux x86-64 | `pea-VERSION-linux-x86_64.tar.gz` | `pea-VERSION-lib-linux-x86_64.tar.gz` | glibc 2.34 or later |
| Linux x86 (32-bit) | `pea-VERSION-linux-x86.tar.gz` | `pea-VERSION-lib-linux-x86.tar.gz` | glibc 2.34 or later |
| Linux arm64 | `pea-VERSION-linux-arm64.tar.gz` | `pea-VERSION-lib-linux-arm64.tar.gz` | glibc 2.34 or later |
| macOS (Apple silicon) | `pea-VERSION-macos-arm64.tar.gz` | `pea-VERSION-lib-macos-arm64.tar.gz` | theoretical support, not tested on a Mac; not in every release; not signed: see below |
| Windows x64 | `pea-VERSION-windows-x64.zip` | `pea-VERSION-lib-windows-x64.zip` | checked on Windows 10 |
| Windows x86 | `pea-VERSION-windows-x86.zip` | `pea-VERSION-lib-windows-x86.zip` | checked on Windows 10 and XP |

The command's archive holds `pea` (`pea.exe`), README.md, LICENSE, NOTICE
and the manual (CLI.md). The library's holds `pea.so` / `pea.dylib` /
`pea.dll`, `pea.h`, LIBRARY.md, LICENSE and NOTICE
([[Library and 7-Zip|Library-and-7-Zip]]).

## Checking the download

`SHA256SUMS` in the release lists every archive:

```sh
sha256sum -c --ignore-missing SHA256SUMS
```

## macOS

Support is theoretical ([[Platforms]]): run `pea selftest` before relying on
it. A release may have no macOS files; if so, [[build it|Building]].

The binaries are not signed. After unpacking, take the quarantine off:

```sh
xattr -d com.apple.quarantine pea
```

## After installing

```sh
pea selftest
```

compresses the samples inside the binary and checks each `.pea` is the
expected bytes and each sample comes back. A `.pea` made on any platform
opens on any other ([[Platforms]]).

To build PEA yourself, see [[Building]].
