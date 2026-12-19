# Reporting bugs

The short way:

```
pea report app.exe -o report.txt
```

Then open the link it prints: a GitHub issue with the report in it.

## What a report contains

- PEA's version, commit, build date, FreePascal version and target;
- the system and processor;
- the command line, with paths cut to their names;
- for the file: its size, BLAKE3-128, structure (`pea info`: format,
  machine, UPX headers and streams) and what `pea a` does with it.

## What it does not contain

No bytes of the file, no strings from it, no folders. If you want to
share the file itself, `--with-file` copies it beside the report as
`pea-report-NAME`; it goes nowhere unless you attach it.

## Before reporting

- `pea t FILE.pea`: does it extract and verify?
- `pea selftest`: does this build pass its own samples?
- Exit status 3 means a bug in PEA: always worth a report.

## Speed problems

`pea bench FILE` gives the best of 3 runs of `a`, `a --no-verify` and `x`;
`--stats` with `a`, `x` or `t` says where each file's time went.
