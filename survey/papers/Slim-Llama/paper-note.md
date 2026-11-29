# Slim-Llama: A 4.69mW Large-Language-Model Processor with Binary/Ternary Weights for Billion-Parameter Llama Model

**Venue / Year:** ISSCC 2025 (23.9) · **Link:** https://ieeexplore.ieee.org/document/10904761 (DOI 10.1109/ISSCC49661.2025.10904761) · **Reader:** Haoxuan · **Date:** 2026-11-29

## Tags

| | |
|---|---|
| **Level** | `ARCH` |
| **Q-oriented** | `Q-ORIENTED` |
| **Data type** | `BINARY` `TERNARY` `INT4` `INT8` `INT16` `MIXED` `LUT` |
| **Stage** | `S2` (path `S2→S3`) |
| **Stage type** | `S3T1a` · `S2T5` · `S2T2` |
| **Optimization** | LUT-GEMM · per-PE register LUT · sparsity-aware dual mode · output reuse · index reordering · bit-serial activations |

## Stage-type tags

**`S3T1a` · `S2T5` · `S2T2`** — most-matched first. Binary weights index a table of activation sums
(`S3T1a`); 8/16-bit activations run as 4-bit slices recombined by shift-add (`S2T5`); 4/8/16-bit
activations coexist (`S2T2`).

## 1. One-line summary

Binary/ternary-weight LLM chip, **28 nm silicon**. Table of 4b-activation sums (μ = 3, half table by
W0's sign) in an **8×7b register file inside every PE** → 3 ops/cycle at any sparsity; above **38%
sparsity** the same registers become a zero-skipping buffer (8 ops/cycle at 75%). Sparsity is made
offline: cluster similar weight vectors, compute the centre once, the rest as centre ± corrections
→ 62–67%. **4.69 mW; 153.6 TOPS/W** on ternary Llama-3B.

## 2. Data type

**Formats.** W 1b / 1.58b (BitNet, b1.58) × A 4/8/16b. Spec also lists W INT1–16 (presumably as bit planes).

**Table.** 4 entries `A0 ± A1 ± A2`, 7 bits each; W0's sign by inverter. Ternary groups with a 0 skip the table (Buffer mode).

**Granularity.** Not stated. BitNet's per-tensor weight scale β / per-token activation scale γ, dequant after BMM.

**Outliers.** 4b covers the distribution's centre, 8b/16b the tails (Fig. 23.9.5); assignment rule not stated.

**Escape hatch.** 16b activations; 1D SIMD unit (undescribed); A×A attention not described. Accumulator width not stated.

**Retraining.** QAT-from-scratch binary/ternary models; stock checkpoint not usable. Model source not stated.

## 3. Optimization

**S-LUT dual mode.** LUT mode (dense): stored sums, 3 ops/cycle fixed. Buffer mode (sparse): 8
activations stored, 2 non-zero weights/cycle, throughput rises with sparsity. Energy crossover at
38% sparsity; 65.4% of real workloads are above it → all-Buffer cores, the rest on 50/50 cores. +36% EE.

**Output reuse.** Binary weights have no zeros, ternary < 35%. Offline clustering of output-channel
vectors (128 clusters best); non-centre vectors compute only where their signs differ from the centre
(`centre − A1<<1`). 67.4% (binary) / 62.3% (ternary) sparsity → up to 2.58× EE, 1.36× perf.

**Index reordering.** After skipping, the adder tree is 49.5% of core energy. Compile-time reorder of
index vectors by similarity → transitions −59.1%, core power −21.3%, up to 1.56× EE.

**Multi-precision.** 4b SBC; 8/16b as 4b slices across SBCs, `<<4/<<8/<<12` + 4-way adder in the
aggregation network. +20% EE; mixed 4/8/16 costs +0.39 PPL vs A16 (A8-only: +4.09).

Cost: 56 bits of registers + 2 read ports + 5 muxes + 1 adder per S-LUT, 4096 S-LUTs; no table broadcast.

## 4. Results

| | |
|---|---|
| Baseline | ISSCC'22 ×2, ISSCC'23 ×2 (one 12 nm), C-Transformer ISSCC'24 (same group, same 20.25 mm²) — each on its own model |
| Models / datasets | Llama 3B: 1-bit (English corpus, PPL 17.07), 1.58-bit (WikiText2, 10.3), 8-bit (WikiText2, 10.0) |
| Accuracy delta | No baseline accuracy comparison. A 4/8/16 mixed: +0.39 PPL vs A16 |
| Speedup | 4.92 (dense) – 13.1 (87.5% sparsity) TOPS, A8 W1/1.58b, 200 MHz. Latency 489 / 635 / 3915 ms (1b / 1.58b / 8b) |
| Energy / area | **4.69 mW** @ 25 MHz 0.58 V. **153.6 TOPS/W** Llama-1.58b (50 MHz, EMA excl.); 255.9 / 128.0 / 64.1 TOPS/W at A4/8/16. **28.3 / 41.3 µJ/token** with DDR3 = 9 / 14 pJ/param (C-Transformer 26). 20.25 mm², 500 KB SRAM |
| Technology node | Samsung 28 nm 1P8M |
| Evidence level | **silicon measurement** |
| **Is the comparison fair?** | **Silicon**; iso-node (28 nm, 4 of 5); iso-area with C-Transformer only. **Not iso-model / precision / accuracy** (Llama-3B ternary vs GPT-2 Large INT8). Don't quote 4.59×, 189.8 TOPS/W, 13.1 TOPS (87.5% sparsity); pJ/param favours big models |

## 5. Comment


## 6. Claude notes

*Suggestions from the reading agent. **Strip this section before copying into
`QuantArchSurvey/venues/JSSC-ISSCC/notes/`.** (This paper belongs to the JSSC/ISSCC venue, owner
Yuzhe, not ISCA: where the note goes is Yuzhe's call.)*

- **§5 material — class 2 in silicon.** The T1 guidelines (§2.3) say "No ASIC row in the corpus is
  clearly class 2" and §T1d says "No silicon". Slim-Llama is both: per-PE register tables, measured
  chip. Worth a sentence in §5.1 rather than the "open, more practical point" framing.
- **§5 material — the LUT/sparsity crossover.** The storyline "87.5% sparsity is a 256-entry LUT"
  has a measured counterpart here: at μ = 3 the LUT beats zero-skipping only below 38% sparsity.
  Slim-Llama keeps both and picks per vector, so in silicon the LUT is *one* end of the sparsity
  line, not the end.
- **Output reuse ≈ Transitive Array's result reuse**, one level up: whole output channels, offline
  clustering, instead of Hamming-ordered table entries. A natural pairing in §5.1.
- **The venue row's "per-block scaling factor" is not in the paper** — it says only "a scaling factor
  is applied for dequantization". Proposed replacement row in `ANALYSIS.md` § For the note.
- **Possibly bandwidth-bound** (inferred): 375–750 MB of weights over 1.6 GB/s ≈ 0.23–0.47 s, the
  order of the 489 / 635 ms latencies. If those are per token, compute savings don't set the speed.
