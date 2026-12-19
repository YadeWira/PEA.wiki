# FreePascal pitfalls

The traps met while writing PEA (the family's list is in the group's
template; these are the ones that bit here).

| trap | how it showed | fix |
|---|---|---|
| A `LongWord(...)` cast around an Int64 expression made FPC 3.2 evaluate the inside in 32 bits | the model's counters went the wrong way for bit 0; files came out 30% larger | compute in Int64 variables, step by step; convert at the end |
| `shr` on a signed integer is a logical shift | the squash function gave nonsense for negative inputs | shift a value made non-negative first, or use `SarLongint` / `SarInt64` |
| `for k := a to z - 1` with an unsigned `z = 0` wraps | the early-stopping NRV compare read past its buffer on 32-bit bit buffers | a `while` loop when the bound can be 0 |
| A QWord is no for-loop variable on 32-bit targets | the i386 build stopped with "Ordinal expression expected" | a SizeInt variable, checked before the loop |
| `inline` is not honoured for some routines (an `out` parameter, an open array) | the APM was a function call per bit | write the code out in place |
| Integer division by a power of two is slower than a shift and rounds toward zero | the mixer spent time in `div` | `SarLongint` (rounds down; the format follows it) |
