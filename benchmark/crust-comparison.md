# Crust comparison: small CPU kernels

This is a companion report from the Crust project, not a new Boros benchmark run or an upstream leaderboard update. It compares Crust's reported medians with the original Boros results in [results.json](results.json), at Boros commit [`8a1a3046`](https://github.com/Solizardking/boros/tree/8a1a3046e514e5c82c04922dce43e2f266b74713).

## Recorded timings

One CPU thread; median of 18 rounds. Times are microseconds per product or complete 20-step training run. Lower is faster.

| Workload | Crust (µs) | Boros published (µs) |
| --- | ---: | ---: |
| 13 × 17 × 11 matrix product, SIMD kernel | 0.26 | 0.30 |
| 13 × 17 × 11 matrix product, checked API | 0.33 | 0.35 |
| 32 × 32 × 32 matrix product, SIMD kernel | 1.54 | 1.80 |
| 32 × 32 × 32 matrix product, checked API | 1.76 | 2.06 |
| 64 × 64 × 64 matrix product, SIMD kernel | 12.10 | 14.26 |
| 64 × 64 × 64 matrix product, checked API | 13.51 | 15.20 |
| Explicit gradients, 4 × 3 × 2 | 0.78 | 2.98 |
| Explicit gradients, 32 × 16 × 8 | 6.82 | 15.13 |
| Reverse mode, 4 × 3 × 2 | 0.83 | 11.16 |
| Reverse mode, 32 × 16 × 8 | 12.20 | 45.05 |

Crust's reported time was lower on **all ten listed rows**. The largest explicit-gradient workload took 6.82 µs vs. 15.13 µs; the 64 × 64 checked product took 13.51 µs vs. 15.20 µs. The small reverse-mode figure here follows Boros's published benchmark README (11.16 µs); the Crust graphic displays 11.17 µs.

## What the comparison shows and what it doesn't

- **Different hardware.** Crust used a 2.1 GHz Xeon; Boros published results from a Core i5-14400 and was not rerun. Five of the ten raw Crust rows use AVX-512, which the Boros test host lacks. Crust reports lower raw times in six rows on its AVX2-only lane. Its control-normalized results are a separate comparison, not a substitute for a shared host.
- **Separate same-machine results.** Crust reports the lowest median on seven workloads against Candle, NumPy and PyTorch on the Xeon, not against Boros. NumPy and PyTorch include Python overhead, and the two larger square matrix products use Crust's tolerance-checked FMA lane.
- **Correctness scope.** The ten Crust rows above are reported bit-exact against the ordered scalar reference. Crust's schedule checker does not verify compiled binaries. The original Boros measurements used `--unproved`.
- **Evidence boundary.** The Crust graphics cite `ml/receipts/boros-comparison.json`; the raw Crust receipt is not included in this PR. These numbers do not extend to digits, multi-threading or signed checkpoint handoff.

[All ten comparison rows (graphic)](https://github.com/Solizardking/Crust/blob/e6ef7246b5d3137e7a60869bf2b1103f15d12672/benchmarks/graphics/boros/ten-published-rows.png) · [AVX2 control-normalized view](https://github.com/Solizardking/Crust/blob/e6ef7246b5d3137e7a60869bf2b1103f15d12672/benchmarks/graphics/boros/avx2-normalized-controls.png) · [Same-machine framework results](https://github.com/Solizardking/Crust/blob/e6ef7246b5d3137e7a60869bf2b1103f15d12672/benchmarks/graphics/boros/same-machine-frameworks.png)

For a follow-up apples-to-apples run, build both at pinned commits on the same AVX2 host, pin one CPU thread, use the same inputs and output checks, and publish all round samples and the C control. Report kernel-only, checked API and proof-enabled timings separately.
