# What PEA handles

## Modeled

| what | how |
|---|---|
| executables in general: PE (Windows `.exe`, `.dll`, `.sys`...), ELF (Linux, BSD), Mach-O | x86 and x86-64: the model follows the instructions (prefixes, opcodes, ModRM, SIB, displacements, immediates) and CALL/JMP targets become absolute (E8/E9). ARM64 (since 0.3.0): BL targets and ADRP pages become absolute, instructions are written opcode first, and the model has its own contexts |
| files packed by UPX with **NRV2B, NRV2D, NRV2E** (8, 16 and 32-bit bit buffers), built with UCL (Linux distributions, CI pipelines such as GoReleaser) | the stream is unpacked, modeled as code, and rebuilt byte for byte on extraction |
| files packed by UPX with **LZMA** (official releases and UCL builds) | the same, with the LZMA SDK 4.43 encoder UPX uses |
| UPX's x86 filters (CT/CTO) | the data are kept as UPX filtered them (already absolute targets); E8/E9 skips them |
| **deflate streams** in any file (since 0.4.0): installers' files, zlib resources; from 512 bytes, with zlib's header or none | the stream is unpacked, modeled (an executable inside gets its own filters), and written again bit for bit, whichever encoder made it: zlib, miniz, libdeflate, or any other through a predictor and its corrections |
| **Installer VISE** archives (since 0.4.0): deflate with every pair of bytes swapped | swapped back first, then as any deflate |

The stub, headers and everything else UPX wrote stay as they are and go
through the model too.

## As bytes

| what | why |
|---|---|
| NRV streams of the **official UPX releases** (NRV 0.84, a closed library) | PEA cannot reproduce that compressor, and recording its choices costs more than it saves (doc/RESEARCH.md) |
| UPX's zstd and other methods | not rebuilt yet |
| installers' payloads in LZMA, bzip2 or cabinets (LZX), images, other packers | not unpacked; they go through the model as bytes |
| deflate streams whose contents are compressed already (a JPEG in a zip) | nothing to gain |
| code for other processors (32-bit ARM, MIPS, ...), ARM64 packed by UPX, universal Mach-O with an x86 slice beside the ARM64 one | the generic and x86 contexts; a universal file still gets the ARM64 code filter |

Anything else goes through the model as bytes; a file that would not get
smaller is stored as it is.

## Every case is checked

A UPX stream is taken only if it decodes, the decoder uses exactly its
bytes, and PEA's encoder gives back exactly those bytes at some UPX level;
otherwise it stays as its bytes. A deflate stream is taken only if its
recipe gives back exactly its bits. `pea a` then decodes the whole `.pea`
and compares it with the input before writing. The test sets: 66
UPX-packed programs from outside (official UPX 3.91 to 5.3.1 builds,
GoReleaser-built Linux programs, older Windows programs), executables and
libraries from Windows and Linux, and PEA's own samples.
