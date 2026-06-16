# NovaHash

A custom, high-performance C++20 hash table that combines **Robin Hood hashing**
with **SIMD-accelerated (SSE2/AVX2) control-byte scanning**, targeting workloads
where `std::unordered_map` falls short on cache locality and tail latency.

## Why

Standard node-based hash tables (like `std::unordered_map`) scatter key-value
pairs across heap-allocated buckets, causing frequent L1/L2 cache misses.
NovaHash instead uses a **Structure of Arrays (SoA)** layout — a compact array
of 1-byte control/metadata bytes alongside a tightly packed key-value array —
so that probing can be done by scanning 16 control bytes at once with a single
SIMD instruction.

Target use cases:

- **Algorithmic trading / order books** — bounded-variance O(1) lookups, no GC pauses
- **Vector database index layers** (e.g. backing kd-trees / R-trees for ANN search)
- **Competitive programming / constrained environments** — zero-allocation, tightly packed map

## Core Design

| Component | Description |
|---|---|
| Control Metadata Array | `int8_t[]` — high bit = slot state (empty/deleted/occupied), low 7 bits = hash fingerprint |
| Key-Value Storage Array | Raw contiguous storage, lifecycle managed via `std::construct_at` + move semantics |
| Probing | Robin Hood displacement — minimizes variance in probe sequence length |
| Search | SSE2: broadcast fingerprint via `_mm_set1_epi8`, compare 16 control bytes via `_mm_cmpeq_epi8`, extract match mask via `_mm_movemask_epi8` |

The central engineering challenge is reconciling Robin Hood's dynamic element
shifting with the rigid 16-byte alignment SIMD scanning requires.

## Current Status

🚧 **Phase 1 — Baseline Initialization**

What exists right now is a plain linear-probing hash table (`include/novahash/hash_table.hpp`)
with a CMake build and a Google Benchmark harness comparing it against
`std::unordered_map`. This is the scaffolding the Robin Hood + SIMD layout will
replace in Phases 2-3.

## Roadmap

- [x] **Phase 1 - Baseline Initialization**: CMake setup, generic `<K,V>` templating, linear probing, Google Benchmark integration
- [ ] **Phase 2 - Algorithmic Overhaul**: Robin Hood probe-distance tracking, backward-shift deletion
- [ ] **Phase 3 - Hardware Vectorization**: SoA memory layout split, SSE2/AVX2 intrinsics, bitwise control-byte scanning
- [ ] **Phase 4 - Profiling & Optimization**: Benchmark against `absl::flat_hash_map`, cache-miss analysis via `perf stat`

## Build & Run

```bash
mkdir build && cd build
cmake .. -DCMAKE_BUILD_TYPE=Release
cmake --build .
./bench/novahash_bench
```

## Requirements

- C++20 compiler (GCC/Clang)
- CMake 3.16+
- Linux + `perf` (for Phase 4 profiling)
- SSE2/AVX2-capable CPU (for Phase 3 onward)

## Repo Layout

```
include/novahash/   # header-only table implementation
bench/               # Google Benchmark harness (vs std::unordered_map)
```