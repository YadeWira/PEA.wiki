# How it works

1. **Read the file** and look for what UPX left in it: PackHeaders and
   `b_info` records, and the streams they point to; then for deflate
   streams, at every offset (Installer VISE's, which are byte-swapped, too).
2. **Prove the rebuild**: a stream is taken only if PEA's encoder (UCL's
   NRV, or the LZMA SDK 4.43) gives back exactly its bytes at some UPX
   level, or PPA's deflate engine a deflate stream's bits. Otherwise it stays as it is.
3. **Cut the file into segments**: bytes as they are, and taken streams
   replaced by their unpacked bytes and recipe.
4. **Model and code**: filters turn the tables of an executable
   (relocations, symbols, unwind index) into small, repeating numbers;
   E8/E9 turns x86 CALL and JMP targets absolute,
   then a context-mixing model codes the bytes bit by bit; it follows the
   x86 instructions to know which part of an instruction each byte is.
   ARM64 code has its own transform (opcode first, absolute BL and ADRP)
   and contexts, in place of E8/E9 and the x86 ones.
5. **Verify**: decode the result in memory and compare it with the input.
   Only then is the `.pea` written (a temporary, flushed, then renamed).
   A file that would not get smaller is stored as it is.

Extraction runs it backwards: decode the model, undo E8/E9 and the filters, re-pack each
UPX or deflate stream with its recipe, and check the size and the BLAKE3-128 stored
in the header before writing.

The details: `doc/CODEC.md` (the method) and `doc/FORMAT.md` (the bytes).
