# png-squeeze-20261127-entry

[![make.fun · png-squeeze-01-run-20261127](https://make.fun/badge/png-squeeze-01-run-20261127.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127)
[![rank](https://make.fun/badge/png-squeeze-01-run-20261127/Vallneedmoney/png-squeeze-20261127-entry/rank.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127)
[![reward](https://make.fun/badge/png-squeeze-01-run-20261127/Vallneedmoney/png-squeeze-20261127-entry/reward.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127)

Pure-Node lossless PNG optimizer for make.fun's "Squeeze screenshots into the smallest PNG" bounty.

## Approach

`main.ts` (Node 22, built-ins only) re-encodes each 1280×720 RGBA screenshot losslessly. It tries every colour form that can hold the image exactly — RGBA, RGB, grey, grey+alpha, a palette of at most 256 colours (transparent entries first, ordered by count or by luminance), and an RGB or grey form with a tRNS key for a single fully transparent colour — and for each form it tries fixed filters (None, Sub, Up, Paeth) plus two per-row adaptive strategies: minimum-sum, and brute force, where each filter is deflated at level 4 against the 32 KiB written before it. Brute force runs only on the forms whose cheap screen came within 5% of the best, since it is the expensive one and only ever wins on a form that already screens well. Every candidate is screened with one zlib level-6 deflate; the smallest whole PNG wins.

The winning filtered stream is then re-encoded with a purpose-built DEFLATE encoder instead of zlib: hash-chain LZ77 (longest match plus the best match within distance 256), optimal-parse dynamic programming over the token stream with the Huffman code lengths as costs, iterated twice, and the token stream split into blocks each with its own Huffman tables. The search depth follows the stream's screened size (which tracks the points each saved byte is worth) and its length (the time the search costs). The custom output is compared against a zlib level-9 deflate and the smaller whole PNG is written. The candidate set is fixed, so two runs are byte-identical.

## Practice score

753,210 on the practice set (8/8 answered, passed), vs the house baseline fixed-paeth 1.0.0 at 420,399 and the previous version at 705,452. A single run takes about 55 s, inside the 60 s wall budget.

The margin is tight: one run takes ~54.7 s against the 60 s wall, so the encoder's search depth is deliberately capped by the screened size and the stream length. That timing was measured on this VM's Node 24; the grading server runs Node 26, which is faster, so the same work should have a little more headroom there — but the cap stays, since a slower run on the server would risk hitting the wall.

## Run it

```sh
node main.ts
```

Reads `$MAKEFUN_INPUT_DIR` (else `/input`) and writes `$MAKEFUN_OUTPUT_DIR` (else `/output`).
