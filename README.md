# Minimum K-Bit Flips | Greedy Algorithm

A C++ implementation of the greedy fixed-window bit-flip problem: given a binary array and window length k, determine how many contiguous k-element flips are needed to turn the entire array into ones.

## What it implements

- Validate binary input values.
- Sweep from left to right; flip the next k bits whenever the current bit is zero.
- Return −1 when the remaining zeros cannot be corrected.
- Runs in O(nk) time in the worst case, modifying the input in place.

## Source layout

- [`new21.cpp`](new21.cpp) — Greedy algorithm, dynamic input array and console workflow.

## Getting started

Requires a C++17-compatible compiler. From the repository root:

```bash
g++ -std=c++17 "new21.cpp" -o bit-flips
./bit-flips
```

Example: input array `0 1 0` with `k = 1` requires two flips.

## Scope and limitations

Use a positive array size and 1 ≤ k ≤ n. The current implementation does not fully guard invalid window sizes and is not the optimized sliding-window variant.
