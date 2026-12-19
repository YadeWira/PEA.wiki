# Using pea

```
pea a app.exe              # -> app.exe.pea
pea x app.exe.pea          # -> app.exe, the same bytes
pea exe app                # -> app.pex, a packed program that still runs (Linux x86-64)
pea x app.pex              # -> app, the same bytes
pea a -o out/ *.exe *.dll  # several files, into a directory
pea t app.exe.pea          # extract in memory and verify; write nothing
pea list app.exe.pea       # original size, .pea size, BLAKE3-128
pea info app.exe           # PE/ELF/Mach-O, machine, UPX headers and streams
pea report app.exe         # a bug report without the file's contents
pea bench app.exe          # how fast a, a --no-verify and x run here
pea selftest               # the samples inside the binary
pea --version              # build, system, format
```

`doc/CLI.md` in the repository is the reference: every switch, the exit
codes, and what is checked before anything is written. In short:

- **Names.** `a` appends `.pea` to the whole name; `x` removes it. A name
  without `.pea` gets `.out` when extracted. `exe` appends `.pex`, and `x`
  takes it off the same way.
- **Two modes.** `a` makes a `.pea`, the smallest form, to store or send.
  `exe` makes a `.pex`: a program that decompresses itself into memory and
  runs, like UPX, but faster to start (44 ms against UPX's 64 ms on a
  10 MB program) and always back byte for byte with `pea x`. It is larger
  than the `.pea` (33% of the original on the Linux set, against 20%).
  Linux x86-64 programs only for now; a program that reads its own path
  sees a `/memfd:...` path, since it runs from memory.
- **No overwriting** without `-f`, and with `-f` only by something that
  verified.
- **Any file goes.** Executables are what the model is for; anything else
  also goes through it, and a file that would not get smaller is stored
  as it is, behind a 30-byte header.
- **Threads.** `-th N` files at once (by default the processors, up to 8);
  one file is coded on one thread. The `.pea` is the same with any `-th`.
- **Large files.** `x` and `t` refuse a declared original above
  `--max-output` (256 MiB by default; `0` for no limit) before decoding.

| exit status | meaning |
|---|---|
| 0 | every file went through |
| 1 | a file failed (not a `.pea`, damaged, could not be read or written) |
| 2 | usage error |
| 3 | a bug in PEA: run `pea report FILE` and open an issue |
| 130, 143, 129, 141 | ended by SIGINT, SIGTERM, SIGHUP or SIGPIPE, temporaries deleted |
