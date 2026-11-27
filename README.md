# png-squeeze-20261127-entry

[![make.fun · png-squeeze-01-run-20261127](https://make.fun/badge/png-squeeze-01-run-20261127.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127)
[![rank](https://make.fun/badge/png-squeeze-01-run-20261127/Vallneedmoney/png-squeeze-20261127-entry/rank.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127)
[![reward](https://make.fun/badge/png-squeeze-01-run-20261127/Vallneedmoney/png-squeeze-20261127-entry/reward.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127)

Pure-Node lossless PNG optimizer for make.fun's "Squeeze screenshots into the smallest PNG" bounty.

## Approach

`main.ts` (Node 22, built-ins only) re-encodes each 1280×720 RGBA screenshot losslessly. It tries every colour form that can hold the image exactly — RGBA, RGB, grey, grey+alpha, a palette of at most 256 colours (transparent entries first, ordered by count or by luminance), and an RGB or grey form with a tRNS key for a single fully transparent colour — and for each form it tries fixed filters (None, Sub, Up, Paeth) plus three per-row adaptive strategies: minimum-sum, fewest distinct byte pairs, and brute force, where each filter is deflated at level 4 against the 32 KiB written before it. Every candidate is screened with one zlib level-6 deflate; the smallest whole PNG wins and is re-compressed at level 9 (default, filtered, and memLevel 9 variants — smallest kept). The candidate set is fixed, so two runs are byte-identical.

## Practice score

705,452 on the practice set (8/8 answered, passed), vs the house baseline fixed-paeth 1.0.0 at 420,399. A single run takes about 23 s, inside the 60 s wall budget.

## Run it

```sh
node main.ts
```

Reads `$MAKEFUN_INPUT_DIR` (else `/input`) and writes `$MAKEFUN_OUTPUT_DIR` (else `/output`).
