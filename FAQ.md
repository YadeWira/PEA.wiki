# FAQ

**Is it really lossless?**
Yes, to the byte. `pea x` gives back the very file you compressed,
signature, overlay and all. `pea a` checks it before writing, and `pea x`
checks the size and a BLAKE3 hash before writing.

**Does it unpack UPX like `upx -d`?**
No, it does more and less. `upx -d` gives a runnable program that is not
the original file. PEA keeps the UPX-packed file and gives back exactly
that file; inside the `.pea` it holds UPX's streams unpacked so that they
compress better.

**Can the `.pea` run?**
No: a `.pea` is for storing and sending. `pea exe` packs a Linux x86-64
program into a `.pex` that still runs, and `pea x` restores it exactly.

**Can I open a `.pea` made on another computer?**
Yes. The `.pea` is the same bytes on Linux and Windows, 32 or 64 bits,
with any number of threads; CI compares them on five platforms. macOS
should write the same, but its support is theoretical ([[Platforms]]).

**What if a file is not an executable?**
It still goes through the model. A file that would not get smaller is
stored as it is: a `.pea` is never more than 30 bytes larger than its
original.

**What happens with a damaged `.pea`?**
`pea x` refuses it and writes nothing. With `--keep-corrupt` it keeps
what it decoded as `NAME.corrupt`.

**How many threads does it use?**
The processors, up to 8, unless you pass `-th N`: several files at once,
one thread per file.

**Is the format stable?**
Not yet: it may change until a 0.9.x release freezes it. Every `.pea` a
release wrote will keep opening.

**Encryption?**
None. The hash catches accidents, not tampering.

**How do I report a bug?**
`pea report FILE`, then open the link it prints ([[Reporting bugs|Reporting-bugs]]).
