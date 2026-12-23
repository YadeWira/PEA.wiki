# Releases

| version | date | what changed |
|---|---|---|
| [0.3.0](https://github.com/YadeWira/PEA/releases/tag/v0.3.0) | 2026-12-23 | ARM64: its own code filter and model, 18% smaller than 0.2.1 on ARM64 programs (Linux, Windows, macOS); x86 files as in 0.2.0. Reads every earlier `.pea`; earlier versions cannot read the new ARM64 ones. |
| [0.2.1](https://github.com/YadeWira/PEA/releases/tag/v0.2.1) | 2026-12-23 | `-f` no longer lets the output be the input itself (`pea a -f -o file file` replaced the file by its `.pea`, `pea x -f -o c.pea c.pea` the archive by what it holds); links, junctions and short names included. Same formats and sizes as 0.2.0. |
| [0.2.0](https://github.com/YadeWira/PEA/releases/tag/v0.2.0) | 2026-12-22 | A smaller `.pea`: filters for the tables of executables and version 2 of the model (Linux programs 20.34% to 18.61%, UPX-packed 87.63% to 84.37%); about a third slower, less memory. Reads the files of 0.0.1 and 0.1.0; they cannot read its files. |
| [0.1.0](https://github.com/YadeWira/PEA/releases/tag/v0.1.0) | 2026-12-19 | The runnable mode: `pea exe` packs a Linux x86-64 program into a `.pex` that still runs, faster to start than UPX, and `pea x` restores it byte for byte. Large files coded in blocks on several threads (model 2) and verified beside the encoder. Format 1 (not frozen before 0.9.0). |
| [0.0.1](https://github.com/YadeWira/PEA/releases/tag/v0.0.1) | 2026-12-19 | First release: UPX streams (NRV2B/2D/2E as UCL, LZMA) unpacked and rebuilt byte for byte; a model for x86 code; libpea and the 7-Zip plugin (PEA1, 03 7F 90). Format 1 (not frozen before 0.9.0). |
