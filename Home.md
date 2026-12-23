# PEA

**packEXE Algorithm**: lossless recompression of executables (PE, ELF,
Mach-O), UPX-packed or not. `pea a app.exe` gives `app.exe.pea`; `pea x`
gives back the very same bytes, checked against a BLAKE3 hash before
anything is written. Of the original, what is left: Linux programs 18.61%,
Linux ARM64 17.25%, Windows code 51.36%, UPX-packed programs 84.37%
([[Benchmarks]]).

- [[Installing]] and [[Using pea|Using-pea]]
- [[What PEA handles|What-PEA-handles]]: executables, UPX's NRV and LZMA streams
- [[Benchmarks]]: against zstd, xz, 7-Zip and zpaq
- [[Safety and robustness|Safety-and-robustness]]
- [[Library and 7-Zip|Library-and-7-Zip]] and [[The zpaq-std plugin|The-zpaq-std-plugin]]
- [[Platforms]], [[Building]], [[Source layout|Source-layout]], [[FreePascal pitfalls|FreePascal-pitfalls]]
- [[How it works|How-it-works]], [[Releases]], [[FAQ]], [[Reporting bugs|Reporting-bugs]]

## Two modes

1. **`.pea` files** (`pea a`): the best ratio, for storing and sending
   executables.
2. **Packed executables** (`pea exe`, Linux x86-64): like UPX, the result
   still runs; it starts faster than UPX's and `pea x` gives back the very
   original bytes.

## The family

PEA belongs to a family of recompressors that share one rule: the
original comes back byte for byte, and nothing is written unless it
verified.

| Sibling | Formats | Successor of |
|---|---|---|
| [PJA](https://github.com/YadeWira/PJA) | JPEG, JPEG-LS and JPEG 2000 | [packJPG](https://github.com/YadeWira/packJPG) |
| [PMPA](https://github.com/YadeWira/PMPA) | MPEG audio (MP1, MP2, MP3) | [packMP3](https://github.com/YadeWira/packMP3), [packMP2](https://github.com/YadeWira/packMP2) |
| [PRA](https://github.com/YadeWira/PRA) | raster images (PNM, BMP, TIFF, PSD, HDR, ...) | [packPNM](https://github.com/packjpg/packPNM) |
| [PPA](https://github.com/YadeWira/PPA) | the PNG family (PNG, APNG, MNG, JNG) | [packPNG](https://github.com/YadeWira/packPNG) |
| [PAIA](https://github.com/YadeWira/PAIA) | animated images (GIF, WebP, FLI/FLC, ANI, ...) | (new) |
| [POA](https://github.com/YadeWira/POA) | Ogg (Vorbis, Opus, FLAC, Speex, Theora) | (new) |
| [PDA](https://github.com/YadeWira/PDA) | documents (PDF, Office, OpenDocument, EPUB, CHM, ...) | (new) |
| [PZA](https://github.com/YadeWira/PZA) | deflate streams: zip, gzip, zlib | packZIP |
| **PEA** | executables (PE, ELF, Mach-O), UPX-packed or not | (new) |

| Cousin | What it does | Why a cousin |
|---|---|---|
| [PLZO](https://github.com/YadeWira/plzo) | LZO: a compressor (LZO1X) and a recompressor of LZO streams (lzop, kernels and initramfs, squashfs, ...) | a clean-room LZO, byte for byte with LZO 2.10; not a pack* successor |
