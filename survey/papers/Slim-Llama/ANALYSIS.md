# Slim-Llama — paper notes

**Slim-Llama: A 4.69mW Large-Language-Model Processor with Binary/Ternary Weights for Billion-Parameter Llama Model**
Sangyeob Kim, Jungwan Lee, Hoi-Jun Yoo (KAIST, Daejeon, Korea)
**ISSCC 2025** (2025 IEEE International Solid-State Circuits Conference), Session 23 "AI Accelerators",
paper 23.9, pp. 422–423 plus the digest's unnumbered continuation page ｜ DOI: **10.1109/ISSCC49661.2025.10904761**
Publication info verified 2026-11-29 from the archived PDF itself: the page-1 footer carries the
conference name, ISBN line and DOI; the PDF's embedded `Subject` metadata repeats the DOI and gives
volume 68; the running header reads "ISSCC 2025 / SESSION 23 / AI-ACCELERATORS / 23.9" and
"February 19, 2025 / 11:35 AM". The page range is the two printed folios (422, 423); the third page is
"ISSCC 2025 Paper Continuations and References" and has no folio.
**No JSSC version** according to `QuantArchSurvey/venues/JSSC-ISSCC/README.md` ("No JSSC version
exists yet for … Slim-Llama") — **second-hand, not rechecked here** (IEEE Xplore 403s scripts, see
[`Notes-002`](../../../Claude/notes/Notes-002-paper-source-access.md)).
Archived here: the **published IEEE digest PDF** (Xplore banner "Authorized licensed use limited to:
Duke University. Downloaded on November 29, 2026"), 3 pages.

Status: **analysis ready** ｜ Last updated: 2026-11-29
Tags: `LUT-GEMM` `binary/ternary` `sparsity` `mixed-precision` `accelerator` `silicon`
How far it was read: **everything.** An ISSCC digest is two pages of prose plus seven figures. The
prose (both columns of pp. 422–423) was read line by line. **The figures are bitmaps**, so
`pdftotext` does not see them; all seven (Figs. 23.9.1–23.9.7) were read from 300-dpi renders, and
the two tables inside them (the comparison table in Fig. 23.9.6 and the specification table in
Fig. 23.9.7) are **transcribed by hand** in [Key numbers](#key-numbers-with-their-frame). There is
nothing else to read: the digest has no methods section, no abstract, and does not say how the
evaluated models were obtained.

> Publisher record: https://ieeexplore.ieee.org/document/10904761
> **There is no arXiv version** (arXiv API title search `ti:"Slim-Llama"`, 0 results, 2026-11-29).
> The PDF was downloaded by the human from IEEE Xplore and handed over in the top-level `uploads/`
> folder on 2026-11-29. It is **not committed** (1.6 MB) and has no public URL.
> Extract text: `python3 extract.py` → `extracted/` (committed, greppable).
>
> **Why this paper is in the survey**: it is a row in the team repo's JSSC/ISSCC venue (owner
> Yuzhe), filed here at the human's request on 2026-11-29 for **stage 3 T1, "into the table"**
> (§5.1 of the manuscript). It is the **only fabricated chip** among the corpus's LUT-GEMM
> designs, and its table lives **in registers inside every processing element** — the "class 2"
> design that the T1 writing guidelines say no ASIC in the corpus has.

Abbreviations used in this file: **LUT** look-up table; **S-LUT** sparsity-aware LUT (the paper's
unit); **BMM** binary matrix multiplication; **SBC** S-LUT-based BMM core; **EMA** external memory
access; **PE** processing element; **EE** energy efficiency; **PPL** perplexity (lower is better);
**QAT** quantization-aware training; **PTQ** post-training quantization; **μ** the number of weights
whose pattern indexes one table (FIGLUT's notation; `v` in the manuscript).

---

## Brief

### 1. Motivation

LLM ASICs before this one ran small models (GPT-2, BERT; 110–708M parameters) because external
memory traffic dominates: normalised per parameter, prior chips spend **79–222 pJ/param** on 1024
input tokens, and the best EMA-reducing design (C-Transformer, ISSCC'24, same group) still
**26 pJ/param**. Binary and ternary LLMs (BitNet, BitNet b1.58) cut EMA energy by 80.3–87.5%, which
leaves **computation** as the cost to attack. Two obstacles: binary weights have **no zeros** and
ternary ones fewer than 35%, so there is little sparsity to exploit; and the previous LUT-based
binary MAC (UNPU, ISSCC'18) reads one pre-stored result per cycle **regardless of sparsity**, so it
cannot turn zeros into throughput.

### 2. Overview

A 28 nm chip with 8 clusters × 8 cores (SBCs) × 8 columns × 8 S-LUTs. Each **S-LUT** is an 8×7-bit
register file with 2 read ports, 5 multiplexers and 1 adder, and runs in one of two modes:

- **LUT mode** (dense weights): holds the 4 sums `A0 ± A1 ± A2` (the sign of `W0` is applied by an
  inverter, so only half the 8 sign patterns are stored); 3 binary weights index it, giving
  **3 operations per cycle** regardless of sparsity.
- **Buffer mode** (sparse weights): holds 8 activations; two non-zero weights are fetched per cycle,
  so 8 weights at 75% sparsity finish in one cycle.

Sparsity is **manufactured offline**: output-channel weight vectors are clustered at compile time,
the cluster centre is computed densely, and every other vector is computed as the centre's result
plus a correction only where its signs differ (**output reuse**). That yields 67.4% (binary) and
62.3% (ternary) sparsity. The adder tree then dominates core energy, so index vectors are
**reordered at compile time** to cut bit toggles. Activations are 4-bit per core; 8- and 16-bit
activations are split into 4-bit slices across cores and recombined by shift-and-add.

### 3. Pros and cons

**Pros**

- **Silicon.** Every other LUT-GEMM design in stage 3 T1 is post-synthesis or simulated; this one is
  measured (Samsung 28 nm, 20.25 mm²).
- **The table is per-PE, in registers** — the class-2 implementation the T1 storyline argues is the
  practical one, and here it is built: 8 × 7-bit entries next to each adder, no broadcast network.
- **It measures where the LUT stops paying.** Its own trade-off curve puts the crossover at
  **38% sparsity**: above it zero-skipping alone is efficient, below it "both modes are efficient"
  (p. 422, verified); the paper does not say the LUT is strictly cheaper below 38%. That is a
  number the LUT-versus-sparsity argument needs and no other corpus paper provides.
- Turning weight-vector **similarity into sparsity** is a genuinely new source of sparsity for
  binary weights, which have no zeros of their own.

**Cons**

- **Three pages.** No description of how the 1-bit / 1.58-bit Llama models were obtained, how
  activation precision is assigned among 4/8/16 bits, what the accumulator width is, or what the
  1D SIMD unit does.
- **Headline comparisons cross models and precisions**: 4.59× benchmark EE is Llama-3B ternary
  against GPT-2 Large INT8 on the previous chip.
- Works only for binary/ternary weights: QAT-from-scratch models, not stock checkpoints.
- `μ = 3` is small (4 entries), so the table saves at most 2 of every 3 additions — the paper's
  sparsity machinery carries more of the gain than the LUT does.

### 4. Where it applies

Stage 3 T1a (the table holds products, `S2→S3`), as the **class-2, per-PE register-table** example
and the **only silicon** in the group. Also the corpus's measurement of the LUT-versus-zero-skipping
crossover, which belongs in the T1 opening that presents the LUT as the end point of bit sparsity.

---

## Conclusions

1. **It is LUT-GEMM with the table in each PE's registers.** "An S-LUT comprises an 8×7-bit register
   file with 2 read ports, 5 multiplexers, and 1 adder" and "In LUT mode, combinations for 3
   operations are stored, and the output is fetched using an index based on 3 dense weights. To
   reduce LUT size, only the results of operations where W0 equals "+1" are stored, and an inverter
   operates according to the sign of W0" — **verified** (p. 422, right column; Fig. 23.9.2).
   Fig. 23.9.4 shows the LUT-mode contents: `A0+A1+A2`, `A0+A1−A2`, `A0−A1+A2`, `A0−A1−A2` in four
   registers and `A0`, `A1`, `A2`, `0` in the other four — **verified from the figure**. So μ = 3,
   2^(μ−1) = 4 stored sums, the same sign-symmetry halving as LUT Tensor Core's `{0,1}→{−1,1}`
   remap. Every one of the 4096 S-LUTs (8 clusters × 8 SBCs × 8 columns × 8 S-LUTs — product
   **inferred** from Fig. 23.9.2's hierarchy) builds and holds its own table; there is no shared
   table and no broadcast.
2. **The LUT is only used when weights are dense; above 38% sparsity zero-skipping wins.** "using
   only Buffer mode is efficient when sparsity exceeds 38%, while both modes are efficient below
   this. In actual networks, workloads with sparsity above 38% account for 65.4%, while those below
   account for 34.6%" — **verified** (p. 422). Sparse vectors go to all-Buffer-mode cores; dense
   vectors go to cores split 50/50 between modes, and "if all 3 operands are non-zero, the operation
   is processed in LUT mode; otherwise, it is handled in Buffer mode". Dual-mode processing
   "increases energy efficiency by 36%" — **verified** (p. 423). **Inferred:** at μ = 3 the
   measured crossover (38%) sits far below the 87.5% that the T1 guidelines equate with a 256-entry
   (μ = 8) table — consistent with the argument that a table pays only when its saving (1 − 1/μ)
   beats what zero-skipping already removes.
3. **Sparsity is created, not found, and the creation is exact.** Output reuse: "when there are 3
   similar vectors … For the second vector, where the sign of ch1 is "-1" instead of the first
   vector's sign ("+1"), the correct result can be obtained by simply subtracting "A1<<1" from the
   first vector's result" — **verified** (p. 422). Clustering is done "at the pre-compile stage";
   "the proposed method generates 67.4% sparsity for the binary Llama and 62.3% for the ternary
   Llama. Moreover, optimal sparsity can be achieved when the weight matrix is divided into 128
   clusters" — **verified** (p. 423). **Inferred:** the correction is algebraically exact for
   binary weights (each differing sign contributes ±2·A_i); the digest shows only the binary case
   and does not spell out the ternary correction.
4. **Zero-skipping moves the energy into the adder tree, and compile-time reordering takes it back
   out.** The adder tree is 49.5% of core energy (Fig. 23.9.1, **verified from figure**). Because
   index patterns are known after compilation, index vectors are reordered by similarity so the
   tree sees fewer transitions: "reduces the transition ratio by 59.1% and power consumption by
   21.3%" — **verified** (p. 423). **The paper gives two numbers for this ratio:** 59.1% in the text,
   52.2% in footnote 5 of Fig. 23.9.6 for the benchmark run. Recorded, not resolved.
5. **Activation precision is 4/8/16-bit, built from 4-bit slices.** "each SBC is designed to handle
   4b activations, with higher-bit operations handled by the shift-and-addition logic in the
   aggregation network, increasing energy efficiency by 20%" — **verified** (p. 423). Fig. 23.9.5
   shows a 16-bit activation split into four 4-bit slices on four SBCs, recombined with `<<12`,
   `<<8`, `<<4`. "Using only 8b activations increases perplexity by 4.09 compared to the 16b case,
   but using a mixed precision of 4/8/16b only increases perplexity by 0.39" — **verified** (p. 423);
   the model and dataset of that comparison are not stated. **How a value is assigned 4, 8 or 16
   bits is not stated**; Fig. 23.9.5's input-distribution sketch (4b over the centre, 8b and 16b on
   the tails) suggests a range-based, outlier-style assignment — **inferred / not verified**.
6. **What the 1.58-bit weights mean for the table.** Ternary zeros never enter LUT mode (a
   3-weight group goes to LUT mode only if all three are non-zero), so the table only ever sees
   ±1 — **verified** (p. 423, quoted in point 2). The table therefore has the binary shape for
   ternary models too.
7. **The headline numbers are silicon measurements, but the comparisons are not like-for-like.**
   See [§ Fairness](#fairness).

---

## Method

**Model side (inherited, not contributed).** Bit-linear layers from BitNet / BitNet b1.58 replace the
linear layers in attention (Q, K, V projections) and the feed-forward network (Fig. 23.9.1). "After
Binary Matrix Multiplication (BMM) between 8b activations and 1b weights, a scaling factor is
applied for dequantization" — **verified** (p. 422). Fig. 23.9.1 draws a `Quant.` step (γ) before
and a `Dequant.` step (β) after the 1-bit weights, BitNet's absmax activation scale and absmean weight
scale. **Their granularity is not stated in this paper.** In the BitNet papers the weight scale is
per tensor and the activation scale per token — **second-hand, from memory, not checked against
those papers**.

**Hardware.** Top level (Fig. 23.9.2): 8 SBC clusters, an aggregation network, a NoC, a 1D SIMD unit,
a top controller and 2 external interfaces. An SBC holds 8 BMM columns, an SBC controller, a local
accumulator, an output-reuse unit, a NoC switch, and weight/output memories. A BMM column is 8 S-LUTs
feeding an 8-input adder tree. 500 KB SRAM in total (Fig. 23.9.7).

**S-LUT dual mode** (Fig. 23.9.4). LUT mode: 4 stored sums + inverter, 3 ops/cycle at any sparsity.
Buffer mode: 8 activations stored, 2 non-zero weights fetched per cycle, an inverter per operand on
its sign, one adder; throughput scales with sparsity, 8 ops/cycle at 75%. A per-core workload
allocator sends vectors with sparsity > 38% to all-Buffer cores, the rest to 50/50 cores.

**Output reuse** (Fig. 23.9.3). Offline: cluster the output-channel weight vectors (128 clusters is
optimal for sparsity); per cluster, mark positions where each vector equals the centre as skippable.
On chip: the centre vector runs densely, its accumulated result is stored in the output-reuse unit
under its cluster ID; each remaining vector runs only its differing positions and adds the stored
centre result.

**Index vector reordering** (Fig. 23.9.5). Offline, after sparsity generation: reorder the index
vectors by similarity so consecutive cycles feed the adder tree nearly identical inputs.

**Multi-precision activations** (Fig. 23.9.5). 4-bit slices on separate SBCs, shift-and-add in the
aggregation network; 4/8/16-bit chosen per value class (rule not stated).

## Key numbers, with their frame

Every number is a **silicon measurement** on the Samsung 28 nm 1P8M chip. Rows marked *(fig.)* are
transcribed from the bitmap tables in Fig. 23.9.6 / 23.9.7 (300-dpi render, read 2026-11-29).

| Setting | Model / workload | Metric | Baseline | Result | Source |
|---|---|---|---|---|---|
| Lowest power point | — | system power | — | **4.69 mW** @ 25 MHz, 0.58 V | Fig. 23.9.7 *(fig.)*; text p. 423 |
| Highest power point | — | system power | — | 82.07 mW @ 200 MHz, 1.0 V | Fig. 23.9.7 *(fig.)* |
| Peak throughput, A 8b, W 1b/1.58b | — | TOPS | — | **4.92** (no sparsity) – **13.1** (87.5% sparsity by output reuse) @ 200 MHz, 1.0 V | Fig. 23.9.6/7 *(fig.)*, footnotes 1–2 |
| Peak EE, A 8b, W 1b/1.58b | — | TOPS/W | — | 77.6 (no sparsity) – 189.8 (87.5% sparsity); V/f not given for this row | Fig. 23.9.6 *(fig.)* |
| Benchmark EE | Llama 1.58-bit (3B) | TOPS/W, **EMA excluded** | C-Transformer [6]: 33.4 (GPT-2 Large, INT8) | **153.6** @ 50 MHz, 0.65 V, INT4/8/16 mixed activations, 67.4% sparsity, 52.2% transition reduction | Fig. 23.9.6 *(fig.)*, footnotes 3–5 |
| Benchmark EE by activation width | Llama, W 1.58b | TOPS/W | — | 255.9 (A 4b) · 128.0 (A 8b) · 64.1 (A 16b) @ 50 MHz, 0.65 V | Fig. 23.9.7 *(fig.)* |
| System energy, **EMA included** (DDR3), per token normalised to 1024 input tokens | Llama 1bit / 1.58bit / 8bit, 3B each, activations INT8 | µJ/token | C-Transformer: 18.1 (GPT-2 Large, 708M) | **28.3 / 41.3 / 226.7** @ 50 MHz, 0.65 V | Fig. 23.9.6/7 *(fig.)* |
| Latency, EMA included, 1024 input tokens | same three models | ms | — | 489 / 635 / 3915 @ 200 MHz, 1.0 V (per token or per run is not stated) | Fig. 23.9.7 *(fig.)* |
| Accuracy | Llama 1bit ("English Corpus": Pile, Common Crawl, RealNews, CC-Stories) / Llama 1.58bit (WikiText2) / Llama 8bit (WikiText2) | PPL | — | 17.07 / 10.3 / 10.0 | Fig. 23.9.7 *(fig.)* |
| Per-parameter energy (FOM = µJ/token ÷ M params × 1000) | as above | pJ/param | [2] 217, [3] 77, [5] 684, [6] 26 | **9** (1b) / **14** (1.58b) | Fig. 23.9.6 *(fig.)*; text "9pJ/param" p. 422 |
| Mechanism: similarity-based sparsity | ternary Llama benchmark, 62.3% sparsity | EE / performance | no output reuse | up to **2.58×** EE, **1.36×** performance | text p. 423; Fig. 23.9.6 plot |
| Mechanism: index reordering | ternary Llama, 62.3% sparsity | EE | no reordering | up to **1.56×** EE; transitions −59.1%, core power −21.3% | text p. 423; Fig. 23.9.5 |
| Mechanism: dual-mode S-LUT | — | EE | Buffer-only or LUT-only (not stated which) | **+36%** | text p. 423 |
| Mechanism: 4b SBC + shift-add for 8/16b | — | EE | not stated | **+20%** | text p. 423 |
| Adder tree energy vs input transition ratio 0–100% | — | pJ | — | 8-way: 0.03–0.24; 16-way: 0.07–0.51 | text p. 423 |
| Mixed-precision accuracy | not stated | ΔPPL vs A 16b | A 16b | A 8b only: +4.09; A 4/8/16 mixed: +0.39 | text p. 423 |
| Die and memory | — | — | — | 20.25 mm², 500 KB SRAM, 1.6 GB/s external @ 200 MHz | Fig. 23.9.7 *(fig.)* |

**Second-hand numbers in this paper** (other chips' values, as Slim-Llama reports them): prior ASICs
79–222 pJ/param for 336–682M models; C-Transformer 26 pJ/param for 708M; Fig. 23.9.6's columns for
ISSCC'22 [2], ISSCC'23 [3], [4], [5], ISSCC'24 [6]. Not checked against those papers.

## Fairness

- **Evidence level: silicon measurement.** Rare in stage 3 T1, and the reason to cite it.
- **Iso-node:** 28 nm against four of five baselines ([5] is 12 nm). **Iso-die-area** only with
  C-Transformer (both 20.25 mm², same group).
- **Not iso-model, not iso-precision, not iso-accuracy.** The 4.59× benchmark-EE claim divides
  153.6 TOPS/W (Llama 3B, ternary weights, mixed 4/8/16-bit activations, EMA excluded) by 33.4
  (GPT-2 Large, INT8). No baseline is run on the same model, and no accuracy is compared.
- **TOPS count binary-weight operations** as operations, against INT8 operations in the baselines.
- **Peak versus benchmark:** 13.1 TOPS and 189.8 TOPS/W assume 87.5% output-reuse sparsity; the
  measured Llama benchmark reaches 62–67%.
- **The per-parameter FOM** divides energy per token by parameter count, so a larger model scores
  better for the same energy per token; it favours the 3B model over 110–708M baselines.
- **Quote:** 4.69 mW (25 MHz, 0.58 V); 153.6 TOPS/W benchmark (50 MHz, 0.65 V, EMA excluded);
  28.3 / 41.3 µJ/token with DDR3. **Do not quote:** 189.8 TOPS/W, 13.1 TOPS, 4.59×.

## Cost and requirements

- **Retraining.** The chip consumes binary/ternary-weight models, which are trained that way
  (BitNet-style QAT) — **inferred**: the digest never says how its "Llama 1bit" and "Llama 1.58bit"
  3B models were obtained. Not reachable from a stock FP16 checkpoint.
- **Offline preprocessing** is part of the method: weight clustering (output reuse) and index
  reordering run at compile time. Cheap once per model, but the chip needs the compiled weights.
- **Table cost** is per S-LUT: 8 × 7 bits = 56 bits of register file, 2 read ports, 5 muxes, 1 adder;
  the area share of the S-LUTs is not reported.
- **Accumulator width: not stated.** The 7-bit entries are sums of three 4-bit activations; the
  adder tree, local accumulator and output-reuse widths are not given.
- **Escape hatches, all undescribed:** the 1D SIMD unit (presumably the non-linear operators); the
  BitNet scale/dequantization steps; attention's activation × activation products (the spec lists
  weights as "INT1-16 or Ternary", which suggests multi-bit operands run as bit planes on the same
  cores — **inferred / not verified**).

## Limitations and open questions

- How are the 1-bit and 1.58-bit 3B Llama models obtained? Trained by the authors, or a public
  BitNet b1.58 3B reproduction? (PPL 10.3 on WikiText2 is in the range reported for public 3B b1.58
  models — **inferred**.)
- The "Llama 1bit" PPL (17.07) is on a different dataset from the other two models, so the 1-bit row
  cannot be compared with the 1.58-bit and 8-bit rows.
- What rule assigns 4, 8 or 16 bits to an activation, and at what granularity?
- Is the 52.2% (footnote 5) or 59.1% (text) transition reduction the one behind the benchmark numbers?
- **Inferred, worth a check if the per-token figures are used:** a 3B model at 1–2 bits per weight is
  375–750 MB against 1.6 GB/s of external bandwidth, about 0.23–0.47 s just to stream the weights
  once, which is the same order as the reported 489 / 635 ms latencies. If those latencies are per
  token, the chip is bandwidth-bound and the compute savings above do not set its speed.

## Relation to other entries

- [`LUTTensorCore`](../LUTTensorCore/ANALYSIS.md) (ISCA'25): the same sign-symmetry halving of the
  table (store sums with the first weight positive, negate on read), and both papers position against
  **UNPU** (ISSCC'18) as the earlier LUT-based binary MAC. LUT Tensor Core broadcasts one table to many
  readers (class 1); Slim-Llama gives every S-LUT its own (class 2).
- [`TransitiveArray`](../TransitiveArray/ANALYSIS.md) (ISCA'25): **result reuse** between weight rows
  that differ in a few bits. Slim-Llama's output reuse is the same idea at whole-output-channel
  granularity with **offline clustering** instead of Hamming-order scheduling.
- [`Omni-LUT`](../Omni-LUT/ANALYSIS.md) (ISCA'26) and FIGLUT (HPCA'25, not filed here): class-1
  tables, post-synthesis only. FIGLUT's physical-design search lands on μ = 4 with 32 readers per
  table; Slim-Llama uses μ = 3 with one reader per table.
- C-Transformer (ISSCC'24, same KAIST group) is the main baseline; it is not filed here.
- **Our own hardware sweep:** [`hardware/mac_lut_tradeoff/`](../../../hardware/mac_lut_tradeoff/README.md)
  models per-PE register-file tables against SRAM tables. Slim-Llama is a silicon data point for
  the register-file option at μ = 3 with 4-bit activations (7-bit entries).
- Team repo: row in `QuantArchSurvey/venues/JSSC-ISSCC/README.md` (owner Yuzhe); listed in
  `QuantArchSurvey/survey/stage3/t1-into-the-table.md` §T1a since 2026-11-29.

## For the note

### §1 one-line summary

Binary/ternary-weight LLM chip (28 nm silicon) whose LUT-GEMM table lives in an 8×7b register file
inside every PE (μ = 3, half table), switched to zero-skipping above 38% sparsity; offline clustering
of similar weight vectors manufactures 62–67% sparsity, compile-time reordering cuts adder-tree
toggles. 4.69 mW, 153.6 TOPS/W on ternary Llama-3B.

### Proposed values on their four axes

| Axis | Proposed | Evidence |
|---|---|---|
| Level | `ARCH` | A chip; the compile-time clustering and reordering are arguably `SYS` (they drive the hardware and are claimed as contributions, Sols. 1 and 3 in Fig. 23.9.1) — owner's call |
| Q-oriented | `Q-ORIENTED` | Swap for INT8: the S-LUT, the sign-difference output reuse and the dual mode all disappear |
| Data type | `BINARY` `TERNARY` `INT4` `INT8` `INT16` `MIXED` `LUT` | 1b / 1.58b weights; activations 4/8/16b from 4b slices (Fig. 23.9.5, 23.9.7) |
| Stage | `S2` (path `S2→S3`); Stage type `S3T1a · S2T5 · S2T2` | Table of activation sums replaces the multiply (`S3T1a`); 8/16b activations as 4b slices + shift-add (`S2T5`); 4/8/16b mixed activations (`S2T2`). The tail-wide assignment might also be `S2T4` (outliers); not enough detail to say |

### Proposed venue-list row

For `QuantArchSurvey/venues/JSSC-ISSCC/README.md` (owner Yuzhe). On 2026-11-29 only `LUT` (Data type)
and `LUT-GEMM` (Optimization) were changed in the live row, so that it derives `S2→S3`. The rest is a
proposal for the owner:

```
| [ ] | [Slim-Llama: A 4.69mW Large-Language-Model Processor with Binary/Ternary Weights for Billion-Parameter Llama Model](https://ieeexplore.ieee.org/document/10904761) | ISSCC'25 23.9 | ARCH | Q | | `BINARY` `TERNARY` `INT4` `INT8` `INT16` `MIXED` `LUT` | S2 | `weight-only` `binary/ternary` `LUT-GEMM` `sparsity` `output reuse` `bit-serial activations` `EMA` | Binary/ternary weights index a per-PE register table of 4b-activation sums (3 weights, half table); above 38% sparsity the registers become a zero-skipping buffer. Offline clustering of similar weight vectors creates 62–67% sparsity. 28 nm silicon, 4.69 mW |
```

Changes from the current row, and why: `INT4` `INT16` added (activations are 4/8/16-bit); the Note
drops "per-block scaling factor" (the digest says only "a scaling factor is applied for
dequantization", with no granularity) and "8b activations" (they are 4/8/16). **Classifier caution**
(`QuantArchSurvey/survey/gen/README.md`): the proposed Note avoids `codebook`, `centroid` and
`cluster`-adjacent phrases like "weight cluster", which `S3SIG` would read as a learned codebook and
use to re-derive the path as `S3→S2`. **Tested 2026-11-29** in a scratch copy of the team repo:
with this row the path stays `S2→S3`, and the only new `5-check.py` finding is that papers.md's Type
cell must change from `T1 · T2` to **`T5 · T2`** (granularity drops out with the unsupported
"per-block" claim; the 4-bit activation slicing reads as bit splitting). Pasting it therefore also
means editing that cell, and Slim-Llama's row in `survey/stage2/t1-granularity.md` would no longer
belong there.

### §4 fairness verdict

Silicon measurement; iso-node (28 nm) with four of five baselines, iso-area with C-Transformer only.
**Not iso-model, iso-precision or iso-accuracy** (Llama-3B ternary vs GPT-2 Large INT8). Do not quote
4.59×, 189.8 TOPS/W or 13.1 TOPS (87.5% sparsity); quote 153.6 TOPS/W (EMA excluded) and
28.3–41.3 µJ/token (DDR3).

## Abstract

**None in the archived PDF** — an ISSCC digest has no abstract. The IEEE Xplore record has one, but
Xplore 403s scripts ([`Notes-002`](../../../Claude/notes/Notes-002-paper-source-access.md)), so it was
not fetched. The paper's own opening paragraph instead (verbatim, p. 422):

> Recently, multiple ASICs [1-6] have been proposed to accelerate large language models (LLMs).
> However, the enormous number of LLM parameters leads to significant energy consumption due to
> external memory access (EMA). When normalizing the system energy required to process 1024 input
> tokens by the number of parameters, previous ASICs [1-5] required 79-222pJ/param for small models
> with 336-682M parameters, as shown in Fig. 23.9.1. Even an ASIC [6] designed to reduce EMA still
> consumes 26pJ/param for a 708M model. Due to large EMA, prior works [1-6] were limited to processing
> small models like GPT-2 [7] and cannot handle highly accurate AI models with billions of parameters,
> such as Llama [8]. To overcome this, we adopt binary or ternary quantization and new hardware
> optimizations, enabling the proposed ASIC to consume 9pJ/param and less than 5mW power for a
> billion-parameter Llama.
