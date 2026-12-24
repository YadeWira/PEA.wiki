# Source layout

| file | what it does |
|---|---|
| `pas/pea.pas` | the command: options, files, threads, output |
| `pas/peaformat.pas` | the `.pea` header, stored or coded |
| `pas/peacodec.pas` | the coded payload: segments, E8/E9 runs, the model |
| `pas/peaupx.pas` | finding UPX's PackHeaders and streams, and rebuilding them |
| `pas/peanrv.pas` | NRV2B/2D/2E: UCL 1.03's compressors and decoders, byte for byte |
| `pas/pealzma.pas` | the LZMA SDK 4.43 encoder and decoder, byte for byte |
| `pas/peadeflscan.c`, `peadefl.pas` | finding deflate streams; their recipes, over PPA's engine |
| `pas/peaswap.pas` | regions of swapped bytes (Installer VISE) |
| `vendor/ppa/` | PPA's deflate engine, a copy (`VENDOR.md`) |
| `pas/peacm.pas` | the context-mixing model and arithmetic coder; E8/E9 |
| `pas/peax86.pas` | the x86 / x86-64 instruction follower for the model |
| `pas/peainfo.pas`, `peainfopea.pas`, `peainfoexe.pas` | `pea info`: the tree, the `.pea` and the executables |
| `pas/peaexe.pas`, `peapxl.pas` | `pea exe`: the `.pex` and its trailer; PXL1, the fast LZ it uses |
| `pas/stub/`, `pas/peastub.inc` | the `.pex` loader (C, no libc) and its bytes, made by `scripts/mkstub.sh` |
| `pas/peablake3.pas` | BLAKE3 |
| `pas/peafs.pas` | durable writes, temporaries, `--clean-temps` |
| `pas/peathread.pas`, `peapack.pas`, `peastage.pas` | threads, packing of the work, timing |
| `pas/peareport.pas`, `peasysinfo.pas`, `peabench.pas`, `peaselftest.pas` | `report`, `--version`, `bench`, `selftest` |
| `pas/lib/` | libpea, the C interface and the 7-Zip plugin |
| `pas/tests/` | the test programs and their reference data |
| `tests/samples/` | samples PEA wrote itself (`scripts/mksamples.py`) |
| `doc/` | CLI.md, FORMAT.md, CODEC.md, RESEARCH.md |
