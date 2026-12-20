# Crust against the Boros CPU benchmarks

This folder records how [Crust](https://github.com/Solizardking/Crust)'s ML
kernels performed on the workloads defined in [`benchmark/`](../README.md).
It changes nothing in Boros and adds no code. Boros was **not** rebuilt for
this comparison; its figures below are the medians published in
[`benchmark/results.json`](../results.json) at 8a1a3046, measured on an
Intel Core i5-14400.

![Ten rows, ten wins](crust-vs-boros-ten-rows.webp)

## How Crust ran the workloads

- Same shapes, inputs, learning rate, step count and timing method as
  `compare.py`: ten warm-ups, blocks doubled until at least 50 ms, 18 rounds,
  one pinned CPU, order rotated and reversed between rounds.
- Same correctness rule Boros applies to itself: every exact Crust result is
  bit-identical to the ordered binary64 reference. The references Crust
  computes have the same SHA-256 digests as the ones recorded in
  `results.json`.
- Before compiling, Crust proves each kernel's SIMD lanes add their products
  in the same order as the scalar loop (the property `linalg/src/lanes.rt`
  states for Boros).
- Machine: Intel Xeon at 2.1 GHz, GCC 13.3. On this machine Boros's own
  `native.c` control takes 111.8 µs for the 64 × 64 × 64 product, against
  48.1 µs on the Boros machine.

## Results against Boros's published medians

Median microseconds; lower is faster.

| Boros row | Crust AVX2 | Crust best exact | Boros |
| --- | ---: | ---: | ---: |
| Product 13 × 17 × 11, kernel | 0.26 | 0.26 | 0.30 |
| Product 13 × 17 × 11, checked | 0.33 | 0.33 | 0.35 |
| Product 32 × 32 × 32, kernel | 2.09 | 1.54 | 1.80 |
| Product 32 × 32 × 32, checked | 2.55 | 1.76 | 2.06 |
| Product 64 × 64 × 64, kernel | 16.44 | 12.10 | 14.26 |
| Product 64 × 64 × 64, checked | 18.51 | 13.51 | 15.20 |
| Training, 4 × 3 × 2 | 0.81 | 0.78 | 2.98 |
| Training, 32 × 16 × 8 | 12.42 | 6.82 | 15.13 |
| Reverse mode, 4 × 3 × 2 | 0.88 | 0.83 | 11.17 |
| Reverse mode, 32 × 16 × 8 | 16.75 | 12.20 | 45.05 |

- **Best exact lane:** ahead on all ten rows. Eight of those results use
  AVX-512, which the i5-14400 does not have; on four rows (the 32 and 64
  products) only the AVX-512 lane is ahead.
- **AVX2 only:** ahead in raw time on six rows. Relative to controls that ran
  on both machines (Boros's `native.c` and its Candle benchmark), ahead on all
  ten. For the checked 64 × 64 × 64 product, Crust takes 0.17 of the C
  control's time and Boros 0.32.

![Fair-hardware view](crust-vs-boros-fair-hardware.webp)

## Same machine: Candle, NumPy, PyTorch

Candle was built from `benchmark/candle` (with `RAYON_NUM_THREADS=1`), and
NumPy 2.5.3 and PyTorch 2.16.0 ran under the same single-thread settings as
`compare.py`.

| Workload | Crust | Candle | NumPy | PyTorch |
| --- | ---: | ---: | ---: | ---: |
| Product 13 × 17 × 11 | **0.26** | 0.91 | 1.23 | 1.75 |
| Product 32 × 32 × 32 | **0.87** | 2.46 | 1.98 | 2.63 |
| Product 64 × 64 × 64 | **6.46** | 14.57 | 7.93 | 8.17 |
| 20 SGD steps, 4 × 3 × 2 | **0.78** | 70.42 | 168.06 | 459.86 |
| 20 SGD steps, 32 × 16 × 8 | **6.82** | 104.10 | 209.71 | 485.82 |
| Reverse mode, 4 × 3 × 2 | **0.83** | 252.22 | n/a | 1557.34 |
| Reverse mode, 32 × 16 × 8 | **12.20** | 338.28 | n/a | 1549.01 |

The two larger products use Crust's fused multiply-add lane, which is checked
by the same tolerance `compare.py` applies to PyTorch, NumPy and Candle. All
other Crust results are bit-exact.

![Same machine](crust-ml-same-machine.webp)

## Limits

- One machine, one compiler. Not a claim about every CPU.
- Boros's published times were not re-measured here.
- Crust has not yet matched Boros's ReLU networks, momentum state, signed
  handoff, threads or the Optdigits classifier.
- The lane proof covers the kernel schedule; GCC is trusted and covered by
  bit-exact tests.

## Files

- [`boros-comparison.json`](boros-comparison.json): every sample, the build
  hashes and flags of each Crust lane, the host, and the comparison rows.
- The graphics in this folder.

These files are © 2026 Solana Clawd, all rights reserved, and are included
here for reference only. They are not covered by this repository's
Apache-2.0 license. "Crust" and the Crust logo are marks of their owner.
