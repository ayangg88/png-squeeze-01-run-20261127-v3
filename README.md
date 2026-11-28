# png-squeeze v3 — WASM optimal-parse DEFLATE

![make.fun](https://make.fun/badge/png-squeeze-01-run-20261127.svg)
![reward](https://make.fun/badge/png-squeeze-01-run-20261127/ayangg88/png-squeeze-01-run-20261127-v3/reward.svg)

Entry for the [make.fun bounty png-squeeze-01-run-20261127](https://make.fun/bounty/png-squeeze-01-run-20261127): squeeze 1280×720 screenshots into the smallest possible lossless PNG.

Referral code: `ye9vf8mj`

## What it does

`main.ts` reads each `/input/<id>/image.png`, re-encodes it losslessly (every pixel, including fully-transparent colours, decodes exactly), and writes the smallest PNG it can find to `/output/<id>/image.png`. No network, no dependencies, no clock, no randomness — two runs write byte-identical output.

## How it works

1. **Form choice.** The image is analysed (opaque? grey? ≤256 distinct colours? a single transparent colour?). Palette forms (count / luminance / first-seen orderings) are tried when the image has few colours; otherwise a channel form is chosen (grey / grey+alpha / RGB / RGBA, with a `tRNS` key when a single transparent colour exists).
2. **Row filters.** For every row, all five PNG filters are computed and scored by signed-sum and by distinct adjacent-pair count; each form tries filter 0, filter 4, min-sum and min-pairs selections.
3. **Level-6 screen.** Every candidate filtered stream is compressed with zlib level 6; the two smallest (stream + chunk overhead) survive.
4. **WASM optimal-parse DEFLATE.** The best screened candidate is re-compressed by an inlined WebAssembly module — an AssemblyScript port of a zopfli-style optimal-parse DEFLATE encoder (greedy parse, one DP pass with a 4096-chain, block size 131072). The zlib-level-6 and WASM results compete head-to-head and the smaller PNG wins.

Local practice grade: **733,766** (8/8 answered), per-instance points 755179 / 734161 / 720158 / 711495 / 763677 / 721393 / 721212 / 742856.
