# PNG Squeeze — lossless screenshot re-compressor

A single Node 22 program (`main.ts`, built-ins only) that reads eight
1280×720 RGBA screenshots from `/input/i001/` … `/input/i008/` and writes
each one back losslessly as `/output/<id>/image.png`, in as few bytes as it
can.

## How it works

1. **Decode.** Each input is a stored PNG (colour type 6, every row
   unfiltered). The program parses its chunks, inflates the single zlib
   stream and undoes the row filters, recovering the exact RGBA pixels —
   including a fully transparent pixel's colour.
2. **Analyse.** For each image it checks whether every pixel is opaque,
   whether every pixel is grey, how many distinct colours there are (up to
   256), and whether there is a single fully-transparent value that can be
   keyed with a `tRNS` chunk instead of an alpha channel.
3. **Try lossless forms.** A palette (colour type 3, ordered by count and
   by luminance) when the image has at most 256 colours; grey (type 0) or
   grey+alpha (type 4) when every pixel is grey; RGB (type 2) or RGBA
   (type 6) otherwise, with `tRNS` where a single transparent value fits.
4. **Try filters per form.** Fixed filters 0 and 4, plus three per-row
   choices: minimum signed-sum, fewest distinct neighbouring byte pairs,
   and brute force (each row's filter picked by its real deflate cost with
   the previous 32 KiB as dictionary).
5. **Compress and keep the smallest.** Every candidate is compressed with
   zlib level 9. The winner is then re-tried with the filtered strategy and
   with block splitting — the stream is flushed at a few fixed row counts
   (120, 90, 60, 45, 22 rows) so each segment gets its own dynamic Huffman
   block — and the smallest of all is kept.
6. **Write a minimal PNG.** Only `IHDR`, `PLTE` (palette only), `tRNS`,
   one `IDAT` and `IEND`, with correct CRCs, bit depth 8, not interlaced.

## Determinism and budget

The search is a fixed set of candidates: no clock, no environment, no
randomness. Two runs over the same set write byte-identical outputs. The
whole set runs in about 24 seconds on one CPU, inside the 60-second wall.

## How to run it

```sh
node main.ts
```

It reads `/input/<id>/image.png` and writes `/output/<id>/image.png`
for `i001` … `i008`, creating the output directories itself. It needs
nothing but Node 22 and its built-in modules.

## Practice-set score

Scored with the kit scorer on the practice set: **711,713** out of
1,000,000 (house baseline fixed-paeth 1.0.0: 420,399). Per instance:
i001 724, i002 713, i003 684, i004 698, i005 748, i006 696, i007 706,
i008 724 (points × 1,000).
