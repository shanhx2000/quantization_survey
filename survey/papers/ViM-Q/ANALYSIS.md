# ViM-Q — paper notes

**ViM-Q: Scalable Algorithm-Hardware Co-Design for Vision Mamba Model Inference on FPGA**
Shengzhe Lyu, Yuhan She, Patrick S. Y. Hung, Ray C. C. Cheung, Weitao Xu (City University of Hong Kong;
Cheung and Xu corresponding)
**FCCM 2026** (IEEE International Symposium on Field-Programmable Custom Computing Machines) ｜ pages:
**not known** ｜ DOI: **not known**
Publication info checked 2026-12-01. Venue evidence: the arXiv `comments` field, verbatim "Accepted to
IEEE International Symposium On Field-Programmable Custom Computing Machines (FCCM 2026). Code:
https://github.com/shengzhelyu65/ViM-Q-FCCM-2026" (export.arxiv.org API, read 2026-12-01). The PDF
itself prints no venue, DOI or pages; its only venue trace is the code URL in footnote 1. The venue note
gives no DOI. DOI and pages were **not looked up** (IEEE Xplore returns 403 to scripts).
Archived here: **arXiv 2605.01935v1** (3 May 2026), the only arXiv version (API `updated` =
`published`) and the version the venue note links (`abs/2605.01935v1`); it is the accepted manuscript
and was **not compared** with the published version ｜ 10 pages (8 of text and figures, 2 of references).

Status: **analysis ready** ｜ Last updated: 2026-12-01
Tags: `Vision Mamba` `APoT` `W4A8` `dynamic per-token` `per-block` `LUT-GEMM` `FPGA` `post-route`
How far it was read: **everything, with the SSM part read for orientation only.** Secs. I–V and VII
read line by line; Sec. VI (SSM engine) read once, since it is not quantized. Fig. 4 (linear engine)
read from a 300-dpi render; Tables IV–VII read from 120-dpi renders. Figs. 2, 5–11 **skimmed** for the
values quoted in the prose. Filed at the coordinator's request with a shorter analysis than the other
T1a papers ("just file it"); the table facts are complete, the quantization and SSM parts are summarised.

> Original: https://arxiv.org/abs/2605.01935v1
> The PDF is **not committed** (1.9 MB). Re-download: `curl -sSL -o 2605.01935v1.pdf https://arxiv.org/pdf/2605.01935v1`
> Extract text: `python3 extract.py` → `extracted/` (committed, greppable)
> Code (stated in footnote 1 and the arXiv comment, **not inspected**): https://github.com/shengzhelyu65/ViM-Q-FCCM-2026
>
> **Why this paper is in the survey**: filed 2026-12-01 at the human's request while reading stage 3 T1
> of `QuantArchSurvey/survey/stage3/t1-into-the-table.md`, subsection **§T1a** ("The table holds
> products"), where it is a row (FCCM venue, owner Wei); the T1 writing guidelines (§2.3) ask whether its
> tables are per PE or shared.

Abbreviations used in this file: **ViM** Vision Mamba; **SSM** state space model; **APoT** additive
powers-of-two (each weight level a sum of powers of two); **PoT** power of two; **W4A8** 4-bit weights,
8-bit activations; **PTQ** post-training quantization; **LUT** look-up table (here a small table of
precomputed activation multiples, not an FPGA LUT-6, except where "LUTs" counts FPGA resources); **PE**
processing element; **T** the tile size (activations per tile = PE lanes = output channels per tile);
**F** the pre-shift (8 bits); **BRAM** block RAM; **DSP** the FPGA's hard multiplier block; **FF**
flip-flop; **NVML** NVIDIA Management Library; **μ** the number of operands whose bits form one table
index (the manuscript's `v`).

---

## Brief

### 1. Motivation

ViM's linear layers have per-token activation outliers that static quantization misses, uniform 4-bit
weights waste levels on Gaussian tails, and the GPU's associative scan for the SSM does not fit an FPGA
stream. GPUs are also slow at batch 1 with dynamic quantization (Figs. 2, 5; Sec. I).

### 2. Overview

PTQ: offline channel smoothing (α = 0.5) folded into weights; dynamic per-token absmax INT8
activations; 4-bit APoT weights (1 sign + 3 magnitude bits, magnitude = coarse {0, 1/2, 1/4, 1/16} + fine
{0, 1/8}) with one absmax scale per block of 32 weights (Sec. III). Hardware on a ZCU102: a unified
linear engine that, **per 1 × T activation tile, builds an 8-entry table of each activation's APoT
multiples once and broadcasts it to T output-channel lanes**, where the 3-bit weight magnitude drives an
8:1 MUX and the sign bit an inverter, summed by a T-input adder tree (Sec. V-C, Fig. 4); a three-stage
pipelined SSM engine kept in high precision (Sec. VI).

### 3. Pros and cons

**Pros:** end-to-end ViM on an FPGA with timing at 350 MHz; per-block APoT recovers most of the 4-bit
accuracy; the table removes per-PE shifters. **Cons:** the table saves LUTs, not cycles (Table VI); the
prose claim of beating the quantized GPU "across all tests" is contradicted by Table VII; FPGA power is a
Vivado estimate; the tile size T is never given.

### 4. Where it applies

Stage 3 §T1a as a **μ = 1 product table broadcast to many readers** (class 1 in the T1 guidelines'
terms), the same shape as LosslessQCNN's power-of-two product table.

---

## Conclusions

1. **The table: 8 entries per activation, indexed by the 3-bit APoT weight magnitude, built at run time
   per activation tile.** "As a 1 × T activation tile streams in, a unit generates eight potential results
   per element without considering the sign, populating T parallel LUTs" (Sec. V-C, **verified**).
   Fig. 4 shows the generator: `x≪7`, `x≪6`, `x≪4`, `x≪5` into `LUT[1]`–`LUT[4]`, three adders adding
   `x≪5` to the first three into `LUT[5]`–`LUT[7]`, and `0` into `LUT[0]` (**verified** from the
   300-dpi render), i.e. 4 shifts and 3 adds per activation (**inferred** count). With the pre-shift
   `F = 8`, "for weight basis 2^−k, the engine directly computes x ≪ (F − k)" (Sec. V-C, **verified**),
   so the entries are `x · {0, 1/2, 1/4, 1/16, 1/8, 5/8, 3/8, 3/16} · 2^8`, exact in integers.

2. **What indexes it and how many lanes share it.** "pre-computed LUTs are broadcast to T parallel PE
   lanes, each corresponding to an output channel. Inside each lane, the 3-bit weight magnitude index
   controls an 8-to-1 multiplexer to select the pre-computed term from the LUT, while the sign bit drives
   a conditional inverter for negation. These retrieved values are then summed via an adder tree"
   (Sec. V-C, **verified**). So each activation's table is read by **T lanes** (one per output channel),
   one 8:1 MUX per reader; each lane holds T MUXes (one per activation of the tile) and a T-input adder
   tree (Fig. 4). **T is never given as a number** (**verified** by full-text search). Tables travel to
   the lanes through a "LUT and Control Packet FIFO" (Fig. 4); the storage type of the tables is not
   stated.

3. **Fig. 4 is inconsistent on the code-to-entry mapping.** Its `Didx` listing maps `000 → x≪7`,
   `001 → x≪6`, `110 → (x≪6)+(x≪5)`, `111 → (x≪4)+(x≪5)`, whereas the generator puts `0` in `LUT[0]`,
   `x≪7` in `LUT[1]` and `(x≪6)+(x≪5)` in `LUT[6]` (**verified** from the figure); the lanes are labelled
   `0 … T−1` and then `T`. Recorded, not resolved.

4. **The table saves LUTs, not cycles.** Table VI (one layer, In 192, Out 384, synthesis):
   bit-shift decoding 58,840 cycles / 77,070 LUTs / 131,100 FFs (inexact: right shifts drop fractional
   bits, Fig. 4 ➍); adding the precision-preserving pre-shift 58,780 / 94,336 / 132,932; adding the
   LUT precompute 58,780 / **77,918** / 142,200 (**verified**). Net: −16.4k LUTs and +9.3k FFs against the
   pre-shift stage, +848 LUTs against the inexact shift-only stage, same latency.

5. **The latency claim in the prose is contradicted by the table.** Sec. VII-C2: "This allows us to
   outperform the quantized GPU on latency across all tests"; Table VII at 224 × 224: ViM-s on the FPGA
   127.3 ms vs 119.1 ms on the quantized RTX 3090 (**verified**). ViM-t: 53.76 ms vs 117.1 ms (quantized
   GPU) and 54.60 ms (FP16 GPU). The quantized GPU baseline is itself slower than FP16 on the GPU
   (Table VII; the paper blames dynamic-quantization overhead, Fig. 5).

6. **Accuracy (ImageNet-1k top-1, W4A8, per-block 32):** ViM-t 74.23% vs FP16 76.07%; ViM-s 79.89% vs
   80.48%; ViM-b 81.67% vs 81.88% (Table IV, **verified**).

7. **The largest APoT level is 5/8 while the block scale maps the block maximum to 1.0**
   (`s = max(abs(w_blk))`, `w_n = clamp(w_blk / s, −1, 1)`, nearest level, Fig. 3; levels from Table II),
   so each block's largest weight is quantized to 0.625 s (**inferred** from Fig. 3 and Table II; not
   discussed by the paper).

---

## Method

**Quantization (Sec. III).** Linear and convolution layers only; "we retain the SSM module in high
precision" (format not stated). Activations: smoothing `s_j = max|X_j|^α / max|W_j|^(1−α)`, α = 0.5,
fused offline into weights (an explicit smoothing layer only where a nonlinearity intervenes); dynamic
per-token absmax to INT8 at run time. Weights: post-training, per-block (B = 32) absmax scale, 4-bit
APoT (Fig. 3, Table II); B and the width chosen by a sweep over W ∈ {3, 4, 5}, B ∈ {16, 32, 64}
(Fig. 8). No retraining.

**Linear engine (Secs. IV-A, V, Fig. 4).** Activations stream as `1 × T` vectors against `T × T`
weight tiles; weights reordered offline into 256-bit AXI words; streaming absmax quantizer; table
generator (pre-shift F = 8) → FIFO with a control packet (group IDs, reset/flush) → T stateless lanes,
each with T 8:1 MUXes, sign inverters and a T-input adder tree; block-scale multiplication and row
accumulation; fused dequantization, bias and nonlinear activation (SiLU/SoftPlus as ReLU plus a
half-size difference table). Runtime-parameterizable shapes.

**SSM engine (Sec. VI).** Three macro-pipeline stages (state update, state projection, fused output),
`N_B` states in parallel, hidden state in registers, exponential approximation for `exp(Δ·A)`.

**Implementation (Sec. VII-A).** Vitis HLS 2025.2 modules, SpinalHDL 1.10.1 top level, Vivado 2025.2
place and route; power from Vivado post-implementation reports. GPU baselines on an RTX 3090 at batch 1,
FP16 and a dequantize-to-FP16 W4A8 path, NVML power minus an estimated 50 W idle.

## Key numbers, with their frame

| Setting | Model | Metric | Baseline | Result | Source |
|---|---|---|---|---|---|
| W4A8, APoT per-block 32, dynamic per-token A8 | ViM-t / ViM-s / ViM-b, ImageNet-1k | top-1 | FP16 76.07 / 80.48 / 81.88% | 74.23 / 79.89 / 81.67% | Table IV |
| Same, granularity ablation | ViM-t | top-1 | APoT per-channel 72.04% | 74.23% per-block | Table IV |
| Implementation | — | clock; resources | ZCU102 (16 nm) | 350 MHz; 121,721 LUT-logic, 27,520 LUT-memory, 277,278 FF, 737 BRAM tiles (80.81%), 1,377 DSP | Table V |
| Power | — | W, **Vivado estimate** | — | 11.96 dynamic + 0.81 static = 12.77 W | Table V |
| One linear layer In 192, Out 384, synthesis | — | cycles; LUT; FF | shift-only (inexact) 58,840 / 77,070 / 131,100; + pre-shift 58,780 / 94,336 / 132,932 | with table: 58,780 / 77,918 / 142,200 | Table VI |
| End-to-end, 224 × 224, batch 1 | ViM-t | latency; energy | quantized RTX 3090 117.1 ms, 18.00 J; FP16 RTX 3090 54.60 ms, 10.98 J | 53.76 ms, 0.686 J | Table VII |
| Same | ViM-s | latency; energy | quantized 119.1 ms, 18.54 J; FP16 60.86 ms, 12.53 J | **127.3 ms** (slower than both GPU paths), 1.625 J | Table VII |
| Across resolutions 96–256 | ViM-t / ViM-s | average speedup; energy efficiency | quantized RTX 3090 | 4.96× / 2.14×; 59.8× / 26.1× | Sec. VII-C3, Fig. 11 |

## Fairness

- **Evidence:** post-route resources and timing; end-to-end latencies reported for the board (the
  measurement method is not described); FPGA power is a Vivado estimate, GPU power is NVML minus 50 W.
- **Weak GPU baseline:** the quantized GPU path dequantizes to FP16 and is slower than plain FP16; the
  4.96× and 59.8× headlines are against it. Against FP16 on the GPU, ViM-t is on par (53.76 vs 54.60 ms)
  and ViM-s is 2.1× slower.
- **Do not quote** "outperform the quantized GPU on latency across all tests"; Table VII contradicts it.

## Cost and requirements

- PTQ only: calibration for the smoothing factors (offline), per-token absmax at run time.
- Escape hatches: SSM in unstated high precision; scales, dequantization and accumulator widths not
  stated.
- Table cost: 8 entries per activation per tile (one of them the constant 0), widths not stated; +9.3k
  FFs in Table VI's layer.

## Limitations and open questions

- T (tile size = lanes per table) is never stated.
- Accumulator and SSM bitwidths are not stated.
- The 5/8 maximum APoT level against a block scale that maps the maximum to 1.0 (Conclusion 7) is not
  discussed.
- Fig. 4's index-to-entry mapping is inconsistent (Conclusion 3).

## Relation to other entries

- [`TeLLMe`](../TeLLMe/ANALYSIS.md) and [`LUT-LLM`](../LUT-LLM/ANALYSIS.md): the other recent FPGA §T1a
  rows (ternary LLM, vector-quantized LLM).
- [`LUTTensorCore`](../LUTTensorCore/ANALYSIS.md) (cited as ref. [30]), T-MAC (ref. [33]),
  [`LUT-DLA`](../LUT-DLA/ANALYSIS.md) (ref. [53]), FIGLUT (ref. [54]) and LUT-GEMM (ref. [55]) are the LUT
  works the paper cites for its linear engine. Unlike them, ViM-Q's index is one weight's 3-bit APoT
  magnitude (μ = 1), not a group of weight bits.
- [`BRAMAC`](../BRAMAC/ANALYSIS.md), [`M4BRAM`](../M4BRAM/ANALYSIS.md),
  [`TableLookupMAC`](../TableLookupMAC/ANALYSIS.md): the other FPGA §T1a rows filed with it; ViM-Q is the
  one that broadcasts an activation-derived table to many output lanes.
- APoT (Li, Dong and Wang, ICLR 2020) is the inherited weight format; not filed.

## Survey placement (stage 3 T1)

**Current row:** Q? **Q**, Path **`S2→S3`**, Stage type **`S2T1 · S2T3 · S3T1`**.

**Table lens.** Holds `x · level` for the 8 APoT magnitude levels of one INT8 activation `x` (μ = 1),
pre-shifted by 8 bits, exact. Built at run time once per activation tile (4 shifts + 3 adds per
activation, inferred from Fig. 4). Indexed by one weight's 3-bit magnitude; the sign is applied after
the lookup. Broadcast through a FIFO to T output-channel lanes, one 8:1 MUX per reader. Arithmetic
remaining: sign inversion, T-input adder trees, block-scale multiplication and dequantization.

**Verdict.** §T1a is right (an analytic product table; nothing learned). **Class 1** (one table per
activation, broadcast to T readers), answering the T1 guidelines' "check before writing" for ViM-Q.
Q holds by the swap test: with INT8 weights the table would need 128 magnitudes per activation. The
`S3T1` part is small in the paper's own accounting (Table VI: LUTs, not cycles).

## Venue note check

`QuantArchSurvey/venues/FCCM/notes/vim-q.md` (reader Wei, 2026-09-25). Accurate; it already flags the
Table VII contradiction and the Table VI LUT/latency point. To add:

- **Omission:** T is never given; the table count is T per tile and each table has T readers.
- **Omission:** the table costs +9.3k FFs and ends 848 LUTs **above** the inexact shift-only stage
  (Table VI); the note compares only with the pre-shift stage.
- **Omission:** the quantized GPU baseline is slower than FP16 on the GPU; ViM-t only ties FP16 and
  ViM-s is 2.1× slower than FP16 (Table VII).
- **Omission:** Fig. 4's inconsistent code-to-entry mapping, and the 5/8 maximum level under an absmax
  block scale.

## Abstract (verbatim)

> Vision Mamba (ViM) models offer a compelling efficiency advantage over Transformers by leveraging the
> linear complexity of State Space Models (SSMs), yet efficiently deploying them on FPGAs remains
> challenging. Linear layers struggle with dynamic activation outliers that render static quantization
> ineffective, while uniform quantization fails to capture the weight distribution at low bit-widths.
> Furthermore, while associative scan accelerates SSMs on GPUs, its memory access patterns are
> misaligned with the streaming dataflow required by FPGAs. To address these challenges, we present
> ViM-Q, a scalable algorithm-hardware co-design for end-to-end ViM inference on the edge. We introduce a
> hardware-aware quantization scheme combining dynamic per-token activation quantization and per-channel
> smoothing to mitigate outliers, alongside a custom 4-bit per-block Additive Power-of-Two (APoT) weight
> quantization. The models are deployed on a runtime-parameterizable FPGA accelerator featuring a linear
> engine employing a Lookup-Table (LUT) unit to replace multiplications with shift-add operations, and a
> fine-grained pipelined SSM engine that parallelizes the state dimension while preserving sequential
> recurrence. Crucially, the hardware supports runtime configuration, adapting to diverse dimensions and
> input resolutions across the ViM family. Implemented on an AMD ZCU102 FPGA, ViM-Q achieves an average
> 4.96× speedup and 59.8× energy efficiency gain over a quantized NVIDIA RTX 3090 GPU baseline for
> low-batch inference on ViM-tiny. This co-design shows a viable path for deploying ViM models on
> resource-constrained edge devices.
