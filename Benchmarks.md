# Benchmarks

## How

Each tool on each file of a set, one at a time and one thread, every
output extracted and compared with the input (no tool failed a round
trip). The size is each set's whole output against its input; 7-Zip's
and zpaq's include their archive headers. Machine: two Xeon E5-2697A v4,
Debian 13. PEA at commit a34ef45 (sizes) and 07939ac (times; the same
model on these files), December 2026.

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
| Linux | 26.74% | 24.56% | 23.14% | 22.44% | 21.15% | **20.30%** |
| Windows, code | 56.38% | 55.07% | 54.38% | 55.03% | 51.84% | **51.81%** |
| Windows, all | 84.05% | 83.60% | 83.37% | 83.59% | **81.86%** | 82.08% |
| UPX | 99.04% | 99.09% | 99.09% | 99.09% | 98.76% | **87.33%** |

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
| compress | 26 | 29 | 30 | **20** | 208 | 279 |
| decompress | **0.4** | 1.1 | 1.1 | 1.3 | 209 | 130 |

PEA's compress time includes decoding the whole result again to verify it
(`--no-verify` skips that, and is about half). Decompression is about
0.45 MB/s a thread; several files run at once with `-th`.

## Why each number is what it is

- **Programs**: the x86 model and E8/E9 give PEA 5 to 12% over xz's own
  x86 filter; zpaq -m5's context mixing is close behind on Windows code.
- **UPX**: every other tool sees UPX's compressed streams and can do
  nothing with them; PEA unpacks the ones it can rebuild exactly. The
  NRV streams of official UPX releases come from a closed compressor
  PEA cannot reproduce, so those files gain about 2%.
- **Installers**: most of their bytes are LZMA or deflate already. PEA
  keeps blocks that look random out of the model, but its model is not
  better than zpaq's on what is left.
