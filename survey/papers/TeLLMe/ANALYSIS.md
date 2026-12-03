# TeLLMe — paper notes

**TeLLMe v2: An Efficient End-to-End Ternary LLM Prefill and Decode Accelerator with Table-Lookup Matmul on Edge FPGAs**
Ye Qiao, Zhiheng Chen, Yifan Zhang, Yian Wang, Sitao Huang (University of California, Irvine)
**FPGA 2026** (FPGA ’26, Seaside, CA, 22–24 Feb 2026), 11 pages ｜ DOI: **10.1145/3748173.3779191**
Publication info checked 2026-12-01: the arXiv entry has no `comments` or `journal_ref`, and page 1 of the
PDF still carries the blank ACM template ("ISBN 978-x-xxxx…, doi 10.1145/nnnnnnn"). (That was the arXiv PDF; the venue is now confirmed by the published PDF below.)
Archived here: **arXiv 2510.15926v2** (preprint; the version the team note links) ｜ 11 pages.
The earlier TeLLMe (v1 of the design) is a different arXiv id, 2504.16266, cited as ref. [8].
**Added 2026-12-01: the published ACM PDF** (`10.1145_3748173.3779191.pdf`, ACM DL download of 7 March 2026,
CC BY 4.0), supplied by the human in the top-level `uploads/`. Its ACM Reference Format line gives the venue, DOI
and "11 pages" above. **The published title is "TeLLMe: An Efficient End-to-End Ternary LLM Prefill and Decode
Accelerator with Table-Lookup Matmul on Edge FPGAs"** (no "v2"). Spot-checked against arXiv v2 on 2026-12-01: the
TLMM design is the same (N_TB = 3^G, "each TL table has to duplicate Q times", G = 3, T = 28, Q = 16; Table 4's
23,082 / 35,200 / 43,176 LUTs), and the published text no longer has v2's G = 4 slip. No other comparison was made.

Status: **analysis ready** ｜ Last updated: 2026-12-01
How far it was read: **everything**, by a reading agent on 2026-12-01; an earlier full read on
2026-11-30 (slide deck "Into the Table: T1 Paper Reading") was re-verified against the text. This file
was compiled by the coordinating agent from the reading agent's report.

> Original: https://arxiv.org/abs/2510.15926v2
> The PDF is **not committed** (5.2 MB). Re-download: `curl -sSL -o 2510.15926v2.pdf https://arxiv.org/pdf/2510.15926v2`
> Extract text: `python3 extract.py` → `extracted/` (committed, greppable)
> arXiv `comments`: empty ｜ `journal_ref`: empty
>
> **Why this paper is in the survey**: filed 2026-12-01 at the human's request while reading stage 3
> **§T1a** of `QuantArchSurvey/survey/stage3/t1-into-the-table.md`. It is the only FPGA row of §T1a whose
> table is LUT-GEMM in the §5.1 draft's sense (weights index sums of activations).

Abbreviations: **TLMM** table-lookup matrix multiplication (the paper's kernel); **TL** table lookup;
**LUTRAM** distributed RAM built from FPGA LUTs; **URAM** UltraRAM; **G** weights per group (μ in the
§5.1 draft); **Q** table copies; **KV260** AMD Kria KV260 board; **LM** language model.

---

## Conclusions

1. **The table is LUT-GEMM in the draft's sense.** G = 3 ternary weights form a 5-bit code that indexes a
   table of 3^3 = 27 sums of the current token's INT8 activations, each 10 bits (B_TB = 8 + ⌈log2 G⌉)
   (§3.2.1, §4.1) — **verified**. Accumulation is INT32 (§3.2.1 text) — **verified**.
2. **Full table, by measurement.** The half table ((3^G − 1)/2 = 13 entries plus sign) costs 35,200 LUTs
   at equal parallelism against 23,082 for the full table and 43,176 for direct pass/negate/zero
   selection (Table 4, post-synthesis) — **verified**. The negation is paid per reader.
3. **Duplicated, one reader per copy.** "each TL table has to duplicate Q times", Q = 16 (§3.2.1, §4.1);
   T = 28 tables per 84-activation slice, so 448 copies of about 121 kbit in all (**inferred**,
   arithmetic). Built online by an adder/subtractor precompute tree into LUTRAM (RAM32X1). Each copy
   serves k/Q output columns in sequence (**inferred** from "traversed in steps of Q").
4. **Prior work it names:** T-MAC ("implements a TLMM kernel for CPUs… the prefill speed is not ideal",
   §2.1; "constrained by the limited size of the look-up table (256 bit/128 bit)", §2.3) and Table-Lookup
   MAC ("a CNN-specific TL engine that adopts a coarse-grained approach to distributed LUTRAM", §2.3) —
   **verified**. **bitnet.cpp, Platinum and LUT Tensor Core are not mentioned anywhere** (full-text search).
   No LUT kernel is compared experimentally; Table 4 compares the paper's own three variants.

## Method

Ternary BitNet-style weights (3 trits packed in 5 bits, 1.67 bits per weight), INT8 activations with
runtime ABSMAX scaling, INT32 accumulation, FP16 dequantization (TLMM-FUSE, §3.3). Prefill and decode on
the same engine; the LM head runs W8A8 on the ARM cores. Weights stream from DDR; 59% of decode time is
weight loading (Fig. 11). Retraining: uses a pre-trained ternary (QAT) model; no stock-checkpoint path.

## Key numbers, with their frame

| Setting | Model | Metric | Baseline | Result | Source |
|---|---|---|---|---|---|
| Table variants, equal parallelism | TLMM engine | LUTs (post-synthesis) | half table 35,200; direct select 43,176 | full table 23,082 | Table 4 |
| Headline throughput | 0.73B BitNet, KV260 | tokens/s | — | up to 25 tok/s decode, up to 143 tok/s prefill (abstract); about 87 tok/s prefill at 512 tokens (figure read, earlier deck) | abstract and §1 (contributions); results figure |
| Table copies | — | count | — | Q = 16 per table, 448 in all (inferred) | §3.2.1, §4.1 |

## Cost and requirements

Ternary QAT model required; KV260 edge FPGA; tables rebuilt for every token's activations.

## Limitations and open questions

- §3.2.1 text says G = 4 while the Fig. 3 caption and §4.1 use G = 3.
- Power method not stated; the latency breakdown comes from RTL simulation.
- No experimental comparison with other LUT kernels.

## Survey placement (stage 3 T1)

Current row: Q · `S2→S3` · `S3T1 · S2T3` · §T1a. **Right.** Exact table built from the operands; Q-oriented.
It is a 3^G table of value groups (ternary), not 2^μ bit splitting. For class 1 / class 2 it is a hybrid:
built once, held as single-reader copies ("Duplicated" in the scale-up column).

## Venue note check (`QuantArchSurvey/venues/FPGA/notes/tellme.md`)

- (Withdrawn: "title is missing v2" — the published title has no "v2".)
- Omits the Q = 16 duplication.
- "double-buffered URAM access" is not in the paper; it describes dual-port URAMs partitioned cyclically by Q/2 (§3.4.1).
- Says power was "measured"; no method is given.
- "12.79 … below LLaMAF's 8.89": 12.79 is the worse perplexity.
- Omits the G = 4 / G = 3 inconsistency.
- `QuantArchSurvey/survey/stage3/t2-back-to-analytic.md` F.1 says the table is in "LUTs/registers"; it is in LUTRAM.

## Relation to other entries

[Table-Lookup MAC](../TableLookupMAC/ANALYSIS.md) (cited; transposed roles);
[LUTTensorCore](../LUTTensorCore/ANALYSIS.md) and [Slim-Llama](../Slim-Llama/ANALYSIS.md) (half tables
by sign symmetry; TeLLMe measures the opposite trade-off on FPGA).

## Abstract (verbatim)

> With the emergence of wearable devices and other embedded systems, deploying large language models
> (LLMs) on edge platforms has become an urgent need. However, this is challenging because of their
> high computational and memory demands. Although recent low-bit quantization methods (e.g., BitNet,
> DeepSeek) compress weights to as low as 1.58~bits with minimal accuracy loss, edge deployment is
> still constrained by limited on-chip resources, power budgets, and the often-neglected long latency
> of the prefill stage. We present \textbf{TeLLMe}, the first table-lookup-based ternary LLM
> accelerator for low-power edge FPGAs that fully supports both prefill and autoregressive decoding
> using 1.58-bit weights and 8-bit activations. TeLLMe incorporates several novel techniques,
> including (1) a table-lookup-based ternary matrix multiplication (TLMM) engine utilizing grouped
> activations and online precomputation for low resource utilization and high throughput; (2) a fine-
> grained analytic URAM-based weight buffer management scheme for efficient loading and compute engine
> access; (3) a streaming dataflow architecture that fuses floating-point element-wise operations with
> linear computations to hide latency; (4) a reversed-reordered prefill stage attention with fused
> attention operations for high memory efficiency; and (5) a resource-efficient specialized decoding
> stage attention. Under a 5~W power budget, TeLLMe delivers up to 25~tokens/s decoding throughput and
> 0.45--0.96~s time-to-first-token (TTFT) for 64--128 token prompts, marking a significant energy-
> efficiency advancement in LLM inference on edge FPGAs.
