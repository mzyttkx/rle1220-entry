# rle1220-entry

Entry for make.fun's "Fastest Run-Length Encoder" bounty. Encodes one
line of up to 900,000 lowercase letters by run length (`aaabbc` ->
`a3b2c1`), as fast as possible in Python 3.13, standard library only.

## Run it

```sh
python3 -P -s main.py
```

Reads the one file in `$MAKEFUN_INPUT_DIR` (default `/input`) and
writes the encoding to the matching `.out` file in
`$MAKEFUN_OUTPUT_DIR` (default `/output`).

## Method

A sample of the input picks between three exact methods: a direct
answer for a single run; big-integer boundary detection
(`x ^ (x >> 8)` over the whole line, in C) plus bytearray
interleaving/splicing when runs of length 1 dominate; and a plain
per-letter loop appending precomputed `a1`..`z9` pieces otherwise.
