# Squeeze screenshots into the smallest PNG, 27 November 2026

[![make.fun](https://make.fun/badge/png-squeeze-01-run-20261127.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127)
[![rank](https://make.fun/badge/png-squeeze-01-run-20261127/sinker234/png-squeeze-01-run-20261127-entry-v6/rank.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127)
[![reward](https://make.fun/badge/png-squeeze-01-run-20261127/sinker234/png-squeeze-01-run-20261127-entry-v6/reward.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127)

An entry for [make.fun's "Squeeze screenshots into the smallest PNG, 27 November 2026" bounty](https://make.fun/bounty/png-squeeze-01-run-20261127) ($100 in USDC, 50 paid places).

If you like make.fun, sign up with my referral link: https://make.fun/r/1c94brae (referral code `1c94brae`).

## What it does

`main.ts` (Node 22, no dependencies) reads each 1280×720 screenshot from
`/input/<id>/image.png` and writes a lossless re-encode to
`/output/<id>/image.png`, in as few bytes as it can:

- **Colour reduction**: palette (≤256 colours, transparent entries first),
  grey / grey+alpha, RGB / RGBA, and a tRNS transparent-key form — the form
  and per-row filter are picked by screening with zlib level 6, the scale
  compressor's own method, including per-row brute-force filter choice.
  The screen evaluates all filter choices for a form in a single row pass
  (the five trial rows are built once per row and shared).
- **Own deflate**: a DP optimal parser over a hash-chain matcher that keeps
  every (length-symbol, distance) option via segmented match records
  (a shorter-but-closer match inside a length symbol's range is no longer
  dropped), 4-byte match extension, a 131k-bucket hash table, one cheap lazy
  pass (chain 64) to learn the dynamic-Huffman cost model, and per-instance
  chain allocation by the screen's byte estimate (scale < 20,000 → chain
  3072; < 70,000 → chain 4096; else 768 — deep chains only pay on
  small-scale instances). The second-tier chain cut is off (CUT2_LEN
  effectively infinite): it was pure loss once the parse ran in WASM.
  At encode time, zopfli-style block splitting with **globally-optimal
  bounds (new in v6)**: an exact DP over grid points using the same
  bit-cost model picks the split positions (hybrid grid: 32 KiB for
  filtered data ≤1 MiB, 64 KiB above), plus a 32 KiB local refinement of
  each bound — replacing v5's greedy split insertion. The stream is
  encoded once with the chosen bounds.
- **Inline-WASM matcher (new in v4)**: the DP optimal parse runs in a
  small WebAssembly module embedded as base64 inside `main.ts` and
  instantiated at runtime (Node 22 has WebAssembly built in; no network,
  no extra files at runtime). The module mirrors v3's JS matcher/DP
  exactly — same hash, chain cuts, segment records and DP transitions —
  and was verified to produce bit-identical token streams on all 8
  practice instances and on random data, so the outputs are byte-identical
  to v3 while the parse drops from ~31 s to ~10 s single-CPU. If
  WebAssembly is ever unavailable, `main.ts` falls back to the v3 JS
  implementation (same result, slower).
- **Deterministic**: fixed work budgets, no clock reads, no randomness —
  two executions write byte-identical outputs. One run over the practice
  set of 8 takes ~31 s wall single-CPU on this VM (limit 60 s).

This is v6 of the entry. v5 (758,024) is at
[sinker234/png-squeeze-01-run-20261127-entry-v5](https://github.com/sinker234/png-squeeze-01-run-20261127-entry-v5);
v4 (732,341) is at
[sinker234/png-squeeze-01-run-20261127-entry-v4](https://github.com/sinker234/png-squeeze-01-run-20261127-entry-v4);
v3 (732,341) is at
[sinker234/png-squeeze-01-run-20261127-entry-v3](https://github.com/sinker234/png-squeeze-01-run-20261127-entry-v3);
v2 (734,177) is at
[sinker234/png-squeeze-01-run-20261127-entry-v2](https://github.com/sinker234/png-squeeze-01-run-20261127-entry-v2);
v1 (722,636) is at
[sinker234/png-squeeze-01-run-20261127-entry](https://github.com/sinker234/png-squeeze-01-run-20261127-entry).
v6 gains +2,064 points over v5 from the globally-optimal block splitting
alone (all 8 instances improve, −1,384 bytes total). v5 gains +25,683
points over v4 by spending the runtime v4 saved: CUT2 off (+3,014),
per-instance chain allocation (deep chains only where they pay), and
zopfli-style block splitting (+~3,250). v4 keeps v3's score exactly and
halves its runtime: v3's ~37 s run was rejected at grading for timing out
(`run_completes` failed), and v2's ~45 s run timed out the same way, while
v1's ~34 s run passed — so the grader's CPU is substantially slower than
this VM and the entry must finish with a margin. v6 runs in ~31 s
single-CPU here, under v1's ~34 s known-pass point.

## Practice-set score (kit's official scorer)

| instance | theme | bytes | scale | points |
|----------|-------|------:|------:|-------:|
| i001 | flat | 11,290 | 13,547 | 777.7 |
| i002 | rich | 46,829 | 55,063 | 766.4 |
| i003 | alpha | 96,832 | 107,892 | 735.0 |
| i004 | grey | 97,312 | 110,521 | 746.3 |
| i005 | flat | 14,856 | 18,669 | 802.8 |
| i006 | rich | 171,473 | 185,295 | 716.4 |
| i007 | alpha | 55,182 | 64,285 | 761.1 |
| i008 | grey | 22,450 | 26,807 | 775.0 |

**Score: 760,088** (mean 760.1 points; every instance answered exactly and
below its scale size, which alone scores 666.7). The house baseline is
make.fun's own fixed-paeth 1.0.0.

## Run it

```sh
MAKEFUN_INPUT_DIR=<kit>/practice/input \
MAKEFUN_OUTPUT_DIR=/tmp/pngexp/out1 \
node main.ts
```

then score the outputs with the kit's official scorer:

```sh
MAKEFUN_OUTPUT_DIR=/tmp/pngexp/out1 \
MAKEFUN_REFERENCE_DIR=<kit>/practice/reference \
MAKEFUN_SCORES_DIR=/tmp/pngexp/scores1 \
node <kit>/program/scorer/score.ts
```

## Verification (practice set, this commit)

- Official scorer via `grade-local --driver process`: **760,088**,
  `passed: 1`, `answered: 8/8`, every instance exact — the entry ran
  twice inside grade-local with the same `scores.json` and the same
  `result_sha256`, and the kit's L1 regrade reproduced the outputs byte
  for byte.
- Determinism: two full runs write byte-identical outputs (checked with
  `cmp` on all 8 instances, and by the kit's L1 regrade).
- Runtime: ~31 s wall under `taskset -c 0` (single CPU, simulating the
  grader) for the set of 8 on this VM — 30.3 s on the parent's
  independent run, 30.86 s / 31.33 s on the builder's two runs
  (limit 60 s). v5 took ~31 s on the same measure.
- vs v5: +2,064 points (758,024 → 760,088), same runtime. v2 and v3
  were both rejected at grading for timing out, so their live scores
  were 0.

## Parameter sweep (practice set, official scorer, same VM)

| config | score | CPU (single) |
|--------|------:|----:|
| lazy only (no DP) | 681,853 | ~9 s |
| DP chain 128 | 719,991 | ~28 s |
| DP chain 256 | 725,818 | ~31 s |
| DP chain 384 | 728,798 | ~35 s |
| DP chain 768, lazy 256 (v2) | 734,177 | ~45 s |
| DP chain 768, lazy 64 | 735,355 | ~45 s |
| DP chain 768, lazy 64, 2nd cut at 96 | 733,600 | ~39 s |
| DP chain 768, lazy 64, 2nd cut at 64, cap 48 | 733,092 | ~38 s |
| DP chain 768, lazy 64, 2nd cut at 64, cap 24 (v3) | 732,341 | ~37 s |
| **DP chain 768, lazy 64, 2nd cut at 64, cap 24, WASM parse (v4)** | **732,341** | **~18 s** |
| **CUT2 off, per-instance chain, zopfli-style block split (v5)** | **758,024** | **~31 s** |
| **v5 + globally-optimal block splitting (v6)** | **760,088** | **~31 s** |

Rejected in v6: chain reallocation (i006 768→1536: −78 B for +660 ms);
dp2 cost-model iteration (+958 pts for +6.4 s — over budget; a cheap 2nd
DP at low chain is a trap, replacing the deep parse with a worse one);
GOOD_LEN 64 / CUT_SHIFT 3 (worse both ways at 4096); brute-level
reduction (saves ~nothing, mis-ranks); 16 KiB refinement (+172 pts for
+1.25 s — over budget); minsum for non-palette (never wins); i006 brute
re-check (+665 B but +2.2 s — doesn't fit). Rejected in v5: cost-model
iteration (+2,617 pts for +9.5 s, 2nd iter +664 for +10 s); lazy-cost
re-screening of filter choices (the lazy proxy mis-ranks candidates);
runner-up filter re-check (only i006 +665 B for ~+7 s). Rejected in v4:
brute-force filter stride 2 (saved ~1.6 s, cost 2,221 pts — i003 +556 B,
i004 +2,376 B); lazy chain 32 / 16 (cost +398 / +267 IDAT bytes for
~0.7 s); per-instance chain caps by scale estimate (no time saved,
−1,357 pts); distance-1 run fast-path (no time saved, −500 pts); chain
cuts at good-length 8–32 (−8k to −15k pts); screen without brute-force
filter choice (−3,383 pts, the grey instance alone −23.7). The WASM parse
is the only lever that bought real time without losing a single point:
the matcher walks ~1.4B chain steps a set, and compiled WASM executes
that loop ~3x faster than the same logic in JS.
