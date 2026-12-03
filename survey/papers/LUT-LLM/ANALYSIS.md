# LUT-LLM — paper notes

**LUT-LLM: Efficient Large Language Model Inference with Memory-based Computations on FPGAs**
(arXiv title; the PDF header and the team note omit "Large")
Zifan He, Jason Cong (UCLA); Shengyu Ye, Rui Ma, Yang Wang (Microsoft Research)
**FCCM 2026** ｜ DOI: none found; pages: none found
Publication info verified 2026-12-01 via the arXiv `comments` field ("Extended, 11 pages, FCCM 2026").
Archived here: **arXiv 2511.06174v2** (the "extended" preprint; the version the team note cites; not
compared with the published version) ｜ 11 pages

Status: **analysis ready** ｜ Last updated: 2026-12-01
How far it was read: **everything**, by a reading agent on 2026-12-01, including figure reads of Figs. 10,
11 and 13 at 150 dpi; an earlier full read on 2026-11-30 was re-verified. Compiled by the coordinating
agent from that report.

> Original: https://arxiv.org/abs/2511.06174v2
> The PDF is **not committed** (4.7 MB). Re-download: `curl -sSL -o 2511.06174v2.pdf https://arxiv.org/pdf/2511.06174v2`
> Extract text: `python3 extract.py` → `extracted/` (committed, greppable)
> arXiv `comments`: `Extended, 11 pages, FCCM 2026` ｜ `journal_ref`: empty
>
> **Why this paper is in the survey**: filed 2026-12-01 at the human's request while reading stage 3
> **§T1a** of `QuantArchSurvey/survey/stage3/t1-into-the-table.md`, where it is currently listed. The
> reading concludes it belongs in **§T3a** next to its predecessor [LUT-DLA](../LUT-DLA/ANALYSIS.md).

Abbreviations: **VQ** vector quantization; **v** sub-vector length; **c_a, c_w** activation and weight
codebook sizes; **G** weights per weight-codebook group; **QAT** quantization-aware training; **STE**
straight-through estimator; **V80** AMD Alveo V80 FPGA card; **HBM** high-bandwidth memory; **URAM**
UltraRAM; **LUTRAM** distributed RAM in FPGA LUTs.

---

## Conclusions

1. **Both operands are vector-quantized with learned codebooks.** v = 2; c_a = 64 activation centroids
   per length-2 slice of the hidden dimension, per layer (App. VII; §IV-B "codebooks are varied across
   hidden dimensions and layers"); c_w = 16 weight centroids per group of G = 512 weight vectors (§V-A) —
   **verified**. Activation codebooks: K-means initialisation then QAT with STE, using "the two-stage
   training scheme of LUT-DLA", cut "from over 1,000 … to approximately 10 A100 GPU hours"; weights then
   reconstructed and quantized with GPTVQ (§V-A) — **verified**.
2. **The table holds products of learned centroids.** Entry (i, j) = dot product of activation centroid i
   and weight centroid j (§IV-C): 64 × 16 = 1,024 INT8 entries with per-tensor zero-point (Eq. 10) —
   **verified**. One table per (weight group, input slice), about 1 B per weight (**inferred**, arithmetic).
   Computed offline, stored in HBM, loaded into a BRAM + URAM + LUTRAM "2D LUT buffer"; the selected row
   goes to row registers "duplicated so that each copy drives only a subset of multiplexers" — **verified**.
3. **The index is found at run time.** Row = 6-bit activation index from a nearest-centroid search
   (Chebyshev / L∞ distance against FP32 centroids, 4 chains of 16 distance PEs plus a 2-level reduction
   tree, Eq. 9); columns = 4-bit weight indices in a length-512 register, selected through multiplexers
   (§IV-B/C) — **verified**.
4. **The 1.21× is decode only.** Headline: "1.10∼3.29× faster… 3.05∼6.60× higher energy efficiency than
   GPUs". In Fig. 11, 1.21× (A100 INT8), 1.10× (INT4) and 3.29× (MI210) are decode geomeans; end to end
   LUT-LLM is about **0.92×** of A100 INT8 (figure read) — **verified from the figure**, numbers ±0.04.
   The 1.46× in the team note cannot be traced to any bar.

## Method

Linear layers run as table lookups: per token, each length-2 activation slice is matched to its nearest
of 64 FP32 centroids; the 6-bit index selects a row of the slice's centroid×centroid table; 4-bit weight
codes select entries through multiplexers; a SIMD adder chain accumulates INT8 lookups ("INT8 table
lookup and accumulation", §III-B; accumulator width not stated); dequantization to FP32 with per-tensor
scale and shift. Attention stays FP32 on two GEMM/GEMV engines; SwiGLU and LayerNorm on special-function
units.

## Key numbers, with their frame

| Setting | Model | Metric | Baseline | Result | Source |
|---|---|---|---|---|---|
| Decode | Qwen3-1.7B, V80 at 250 MHz, 32/128 input tokens | speed-up (geomean) | A100 INT8 / INT4 / MI210 (measured) | 1.21× / 1.10× / 3.29× | Fig. 11 |
| End to end | same | speed-up | A100 INT8 | about 0.92× (figure read) | Fig. 11 |
| Accuracy | Qwen3-1.7B | SQuAD v2 / MMLU-Pro / RTE | FP16: 72.8 / 33.1 / 80.9 | 69.7 / 30.8 / 76.5 | Table III |
| Resources | V80 | utilization | — | LUT 52.7%, CLB 80.2%, DSP 45.5% | Fig. 10 |
| vs FPGA accelerators | Allo / InTAR (simulated) | speed-up | — | text 5.6× / 1.9×; Fig. 13 geomeans about 7.9× / 2.8× (disagree) | §VI, Fig. 13 |

## Cost and requirements

QAT of activation codebooks (about 10 A100 GPU-hours) plus GPTVQ; implemented V80 bitstream; tables
stream from HBM (about 1 B per weight).

## Limitations and open questions

- How FPGA latency and power were measured is not described. FPGA competitors are simulated; GPU
  baselines are measured. Short contexts only (32 or 128 input tokens).
- One model (Qwen3-1.7B).
- Cites T-MAC as activation-VQ / distance-PE work, which looks like a mis-citation (**inferred**).

## Survey placement (stage 3 T1)

Current row: Q · `S3→S2` · `S3T1 · S2T3 · S2T1` · §T1a. **Proposed: move to §T3a (codebook arithmetic)**,
in the "both operands, centroid × centroid, offline" row with RapidNN and OASIS and next to LUT-DLA.
§T1a's own definition says "Entries are derived from the operands… Nothing is learned. That is what
separates this group from every codebook in §T3a"; this table holds learned centroid × centroid products.
It is `S3` by both test (a) (values are centroid indices) and test (b) (no GEMM). Q-oriented.

## Venue note check (`QuantArchSurvey/venues/FCCM/notes/lut-llm.md`)

- Presents 1.21× as the headline without saying it is decode only; the 1.46× cannot be traced.
- "≤ 50%" for every resource type is wrong: LUT use is 52.7%.
- The text's 5.6× / 1.9× over Allo / InTAR disagree with Fig. 13's geomeans (about 7.9× / 2.8×).
- Omits the LUT-DLA lineage (shared authors Ye and Wang; the training scheme is LUT-DLA's), how FPGA
  power was measured, and the short-context frame.

## Relation to other entries

Direct predecessor: [LUT-DLA](../LUT-DLA/ANALYSIS.md) (cited in §II-C: "it still requires non-trivial large
storage for LLMs… its single-pipeline centroid search creates bottlenecks in the decode stage"; no
hardware comparison). Same table shape as [OASIS](../OASIS/ANALYSIS.md) (both operands, Cartesian product
table). Cites LUT-NN and PQA; does not cite MADDNESS.

## Abstract (verbatim)

> The rapid development of large language models (LLM) has greatly enhanced everyday applications.
> While many FPGA-based accelerators, with flexibility for fine-grained data control, exhibit superior
> speed and energy efficiency compared to GPUs, recent GPU-specific optimizations have diminished this
> advantage. When limited to arithmetic-based computation, FPGAs often underperform GPUs due to their
> comparatively fewer computational resources. To address this challenge, we exploit a key advantage
> of FPGAs over GPUs: abundant distributed on-chip memory embedded among computational units. We
> believe that shifting LLM inference from arithmetic-based to memory-based computations through table
> lookups can improve the efficiency on FPGAs to compete with GPUs. However, existing methods are
> inefficient or unable to scale and deploy language models due to algorithm and architecture design
> limitations. This paper introduces \textbf{LUT-LLM}, the first FPGA accelerator that deploy 1B+
> language model with memory-based computation, leveraging vector quantization. We construct a
> performance model, evaluate multiple quantization schemes, and identify activation-weight vector co-
> quantization as the most effective approach. To support this scheme, LUT-LLM features (1) bandwidth-
> aware parallel centroid search to reduce decoding latency, (2) efficient 2D table lookups, and (3) a
> spatial-temporal hybrid design to reduce data caching for a higher throughput table lookup. We
> develop a training recipe that converts existing models to support table lookups with high accuracy
> and prototype LUT-LLM for Qwen 3 1.7B model on the AMD V80 FPGA, reducing arithmetic operations by
> $4\times$ and achieving a $1.10\sim3.29\times$ faster generation speed and a $3.05\sim 6.60\times$
> higher energy efficiency than GPUs.
