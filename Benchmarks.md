# Benchmarks

## How

Each tool on each file of a set, one at a time and one thread, every
output extracted and compared with the input (no tool failed a round
trip). The size is each set's whole output against its input; 7-Zip's
and zpaq's include their archive headers. Machine: two Xeon E5-2697A v4,
Debian 13. PEA 0.4.0, December 2026; the speeds are 0.2.0's. The sets ran at the
same time, one thread a file.

| tool | settings |
|---|---|
| zstd 1.5 | `-19 --long=27 -T1` |
| xz 5.8 | `-9e -T1` |
| xz, x86 filter | `--x86 --lzma2=preset=9e -T1` |
| xz, ARM64 filter | `--arm64 --lzma2=preset=9e -T1` |
| 7-Zip 25.01 | `a -mx9 -mmt1` (LZMA2, with BCJ2 on executables) |
| zpaq 7.15 | `a -m5 -t1` |
| PEA | `a -th 1` |

## The sets

| set | what | files | size |
|---|---|---|---|
| Linux | ELF programs and libraries of a Debian system, x86-64 | 40 | 59.2 MB |
| Linux ARM64 | ELF programs and libraries of a Debian 13 arm64 system | 40 | 22.5 MB |
| Windows, code | PE programs and libraries from the corpus, 1 KB to 14.5 MB, without the ones whose bytes are mostly compressed already (zstd -3 saves under 10%) | 76 | 97.5 MB |
| Windows, all | the code set plus 20 large ones: installers (Wise, Setup Factory and others) and programs with compressed data inside | 96 | 305.1 MB |
| UPX | UPX-packed programs from outside: official UPX 3.91 to 5.3.1 releases, Linux programs built by GoReleaser, older Windows programs; NRV2B/2D/2E and LZMA | 66 | 230.9 MB |

## Sizes

| set | zstd -19 | xz -9e | xz, x86 | 7-Zip | zpaq -m5 | PEA |
|---|---|---|---|---|---|---|
| Linux | 26.74% | 24.56% | 23.14% | 22.44% | 21.15% | **18.61%** |
| Linux ARM64 | 26.09% | 22.46% | 20.83% (ARM64 filter) | 21.16% | 20.21% | **17.26%** |
| Windows, code | 56.38% | 55.07% | 54.38% | 55.03% | 51.84% | **43.96%** |
| Windows, all | 84.05% | 83.60% | 83.37% | 83.59% | 81.86% | **72.48%** |
| UPX | 99.04% | 99.09% | 99.09% | 99.09% | 98.76% | **84.37%** |

On six ARM64 programs for Windows and macOS (ripgrep, fd and PEA's own
build): xz with its ARM64 filter 4,580,808 bytes, PEA 3,922,924.

## Speed

The Linux set, one thread, seconds for the whole set:

| | zstd -19 | xz -9e | xz, x86 | 7-Zip | zpaq -m5 | PEA |
|---|---|---|---|---|---|---|
| compress | 26 | 29 | 30 | **20** | 208 | 304 |
| decompress | **0.4** | 1.1 | 1.1 | 1.3 | 209 | 154 |

These times are PEA 0.2.0's. A file with deflate in it (since 0.4.0) takes
longer, both ways: what is modeled is its contents, larger than the file
may be.

PEA's compress time includes decoding the whole result again to verify it
(`--no-verify` skips that, and is about half). Decompression is about
0.1 to 0.4 MB/s a thread; several files run at once with `-th`.

## Why each number is what it is

- **Programs**: the x86 model, E8/E9 and (since 0.2.0) the filters on the
  executable's tables give PEA 6 to 20% over xz's own x86 filter; its
  context mixing is 1 to 12% smaller than zpaq -m5's.
- **Blocks**: a file whose data for the model is above 8 MiB is coded in
  blocks of about 8 MiB, on several threads. Each block starts its model
  afresh; measured in 0.1.0: 0.04 points on the Linux set, 0.08 on Windows
  code, 0.3 on the UPX set (its files are larger), for 3 to 4.6 times the
  speed on a large file with 8 threads.
- **UPX**: every other tool sees UPX's compressed streams and can do
  nothing with them; PEA unpacks the ones it can rebuild exactly. The
  NRV streams of official UPX releases come from a closed compressor
  PEA cannot reproduce, so those files gain about 2%.
- **Installers**: 46% of the bytes of the set with installers are deflate,
  Installer VISE's byte-swapped archives included. PEA unpacks them and
  writes them again bit for bit: 81.95% in 0.3.0, 72.48% in 0.4.0. Some of
  the "code" set's programs hold deflate as well (51.36% to 43.96%).
  These are installers of the 1990s and 2000s; those of today mostly use
  LZMA, which PEA does not unpack yet.

## The runnable mode against UPX

`pea exe` (0.1.0) against UPX 5.0.2 on the Linux set; every packed
program run and its output compared with the original's. Start-up: one
10 MB program (`perf --version`), the mean of 50 runs.

| | size | start-up | back byte for byte |
|---|---|---|---|
| original | 100% | 18 ms | |
| UPX `--best` | 27.62% | 64 ms | not guaranteed |
| UPX `--best --lzma` | 23.27% | 170 ms | not guaranteed |
| PEA `exe` | 33.24% | **44 ms** | **always** |

Of PEA's 26 ms over the original on that program, measured apart: about
8 ms to decode PXL1, 3 ms to undo E8/E9 and 6 ms for the kernel to give
the memory file its pages; the rest is the second exec.
