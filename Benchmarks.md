# Benchmarks

## How

Each tool on each file of a set, one at a time and one thread, every
output extracted and compared with the input (no tool failed a round
trip). The size is each set's whole output against its input; 7-Zip's
and zpaq's include their archive headers. Machine: two Xeon E5-2697A v4,
Debian 13. PEA 0.1.0, December 2026. The four sets ran at the same time, one
thread each.

| tool | settings |
|---|---|
| zstd 1.5 | `-19 --long=27 -T1` |
| xz 5.8 | `-9e -T1` |
| xz, x86 filter | `--x86 --lzma2=preset=9e -T1` |
| 7-Zip 25.01 | `a -mx9 -mmt1` (LZMA2, with BCJ2 on executables) |
| zpaq 7.15 | `a -m5 -t1` |
| PEA | `a -th 1` |

## The sets

| set | what | files | size |
|---|---|---|---|
| Linux | ELF programs and libraries of a Debian system, x86-64 | 40 | 59.2 MB |
| Windows, code | PE programs and libraries from the corpus, 1 KB to 14.5 MB, without the ones whose bytes are mostly compressed already (zstd -3 saves under 10%) | 76 | 97.5 MB |
| Windows, all | the code set plus 20 large ones: installers (Wise, Setup Factory and others) and programs with compressed data inside | 96 | 305.1 MB |
| UPX | UPX-packed programs from outside: official UPX 3.91 to 5.3.1 releases, Linux programs built by GoReleaser, older Windows programs; NRV2B/2D/2E and LZMA | 66 | 230.9 MB |

## Sizes

| set | zstd -19 | xz -9e | xz, x86 | 7-Zip | zpaq -m5 | PEA |
|---|---|---|---|---|---|---|
| Linux | 26.74% | 24.56% | 23.14% | 22.44% | 21.15% | **20.34%** |
| Windows, code | 56.38% | 55.07% | 54.38% | 55.03% | **51.84%** | 51.89% |
| Windows, all | 84.05% | 83.60% | 83.37% | 83.59% | **81.86%** | 82.14% |
| UPX | 99.04% | 99.09% | 99.09% | 99.09% | 98.76% | **87.63%** |

On the UPX set by kind of stream (PEA at 0b58f59, before the second
mixer):

| streams | files | PEA |
|---|---|---|
| NRV2E, UPX built from source (GoReleaser) | 12 | 78.7% |
| LZMA, GoReleaser | 18 | 92.8% |
| LZMA, official UPX | 11 | 91.6% |
| NRV2E, official UPX (closed NRV: as bytes) | 15 | 98.2% |
| NRV2B/2D, older Windows programs (closed NRV) | 10 | 98.2-99.9% |

## Speed

The Linux set, one thread, seconds for the whole set:

| | zstd -19 | xz -9e | xz, x86 | 7-Zip | zpaq -m5 | PEA |
|---|---|---|---|---|---|---|
| compress | 26 | 29 | 30 | **20** | 208 | 240 |
| decompress | **0.4** | 1.1 | 1.1 | 1.3 | 209 | 128 |

PEA's compress time includes decoding the whole result again to verify it
(`--no-verify` skips that, and is about half). Decompression is about
0.45 MB/s a thread; several files run at once with `-th`.

## Why each number is what it is

- **Programs**: the x86 model and E8/E9 give PEA 5 to 12% over xz's own
  x86 filter; zpaq -m5's context mixing is level with it on Windows code
  (0.05 points smaller in 0.1.0).
- **Blocks**: since 0.1.0 a file whose data for the model is above 8 MiB
  is coded in blocks of about 8 MiB, on several threads. Each block
  starts its model afresh: 0.04 points on the Linux set, 0.08 on Windows
  code, 0.3 on the UPX set (its files are larger), for 3 to 4.6 times the
  speed on a large file with 8 threads.
- **UPX**: every other tool sees UPX's compressed streams and can do
  nothing with them; PEA unpacks the ones it can rebuild exactly. The
  NRV streams of official UPX releases come from a closed compressor
  PEA cannot reproduce, so those files gain about 2%.
- **Installers**: most of their bytes are LZMA or deflate already. PEA
  keeps blocks that look random out of the model, but its model is not
  better than zpaq's on what is left.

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
