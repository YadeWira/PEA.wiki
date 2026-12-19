# Safety and robustness

The rule: the original comes back byte for byte, or nothing is written.

## How

- **A hash and a size.** The `.pea` header stores the original's size
  and BLAKE3-128; `pea x` and `pea t` check both before writing.
- **Verified before writing.** `pea a` decodes the `.pea` it made, in
  memory, and compares it with the input. Only then does it write.
- **UPX streams proved.** A stream is replaced by its unpacked bytes only
  if PEA's encoder gives back exactly its bytes; otherwise it stays as it
  is.
- **Temporaries.** Output goes to a temporary in the same folder, flushed
  to the disk, then renamed to its name: a crash, a kill or a full disk
  never leaves a partial file under the output's name. Ctrl-C deletes the
  temporary; `--clean-temps` removes ones a killed run left.
- **No overwriting** without `-f`; with `-f` a symbolic link at the
  output's name is replaced, never written through.
- **Caps.** `x` and `t` refuse a declared size above `--max-output`
  (256 MiB by default) before decoding; every count and length in a
  `.pea` is checked against the bytes there are.

## Measured

On a 71 KB UPX-packed program (`ls`, NRV2B), with PEA at commit 0b58f59,
December 2026 (the script: one `.pea`, then each test):

| test | result |
|---|---|
| 2,000 single-bit flips in the `.pea` | 1,999 refused, 1 came back right, **0 wrong files** |
| the `.pea` cut at every 97th length (554) | **0** accepted, no output left |
| 300 inputs with 8 random bytes changed | all taken, **all came back** |
| a symbolic link at the output's name | refused without `-f`; with `-f` replaced by a file, its target untouched |
| killed (SIGKILL) at a random moment, 10 times | **no** partial file under the output's name, no temporaries left |
| a write that fails (file size limit) | the old file under the output's name kept |

What PEA does not do: repair a damaged `.pea` (keep backups, or use an
archiver with recovery records), or authenticate one (BLAKE3 catches
accidents, not tampering: anyone can write a `.pea` with a matching
hash).
