# The zpaq-std plugin

Not yet. [zpaq-std](https://github.com/YadeWira/zpaq-std) takes the
family's recompressors as codecs with `-sa`, and each block carries a
ZPAQL decoder so that any zpaq extracts it. PEA's decoder (its
context-mixing model, plus NRV and LZMA re-encoding for UPX's streams)
has no ZPAQL version, and writing one is a project of its own.

Until then, zpaq-std stores executables its usual way; for PEA's ratio
inside an archive, use 7-Zip with `libpea` ([[Library and 7-Zip|Library-and-7-Zip]]),
or `.pea` files.
