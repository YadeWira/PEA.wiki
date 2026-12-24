# Building

Toolchain: FreePascal 3.2 and a C compiler (gcc or clang; `CC` picks it).
No other libraries.

```
./build.sh                 # build/pea and the test programs
sh .github/test.sh         # the tests CI runs
build/pea selftest
```

- 32-bit Linux: `FPC="fpc -Pi386" CC="gcc -m32" ./build.sh build32` (or the i386
  compiler `scripts/fpc-i386.sh` fetches, as CI does).
- Windows: CI builds with the official FreePascal 3.2.2 installers for
  win64 and win32, and MSYS2's MinGW-w64 for the C part.

## Tests

| test | what it covers |
|---|---|
| `test_blake3` | BLAKE3 against the official vectors |
| `test_format` | the `.pea` container: header, damaged inputs |
| `test_nrv` | NRV2B/2D/2E against UCL's output (sizes and BLAKE3), decoding, damaged streams, the early-stopping compare |
| `test_lzma` | LZMA against the SDK 4.43's output, UPX's parameters, decoding, damaged streams |
| `test_deflate` | deflate streams found, taken and written again; Installer VISE's; damaged recipes; streams of many encoders |
| `pas/tests/cli.sh` | the command: names, `-f`, exit codes, `--json`, `t`, `list` |
| `pea selftest` | the samples inside the binary give the expected `.pea` and come back |
| `hash.txt` | the `.pea` of each sample is the same bytes on every platform |
