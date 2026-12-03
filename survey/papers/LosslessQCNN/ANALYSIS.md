# LosslessQCNN — paper notes

**FPGA-based Accelerator for Losslessly Quantized Convolutional Neural Networks**
Mankit Sit, Ryosuke Kazami, Hideharu Amano (Department of Information and Computer Science, Keio University,
Yokohama, Japan)
**FPT 2017** (2017 International Conference on Field-Programmable Technology, ICFPT), **Design Competition** entry,
pp. 295–298 ｜ DOI: **10.1109/FPT.2017.8280164**
Publication info verified 2026-12-01 from the archived PDF: the page-1 footer reads "978-1-5386-2656-6/17/$31.00
©2017 IEEE" and "FPT 2017"; the printed folios run 295–298; the PDF metadata gives the title above, Author "Mankit
Sit, Ryosuke Kazami, Hideharu Amano" and Subject "ICFPT 2017 : Design Competition"; the paper says it presents a
system "for FPT2017 Design Competition [15]" (Sec. I, p. 295). **The DOI is not printed in the PDF**: it is
second-hand, from the team note's Xplore link (document 8280164) and the coordinator's brief, and not rechecked
(IEEE Xplore 403s scripts, see [`Notes-002`](../../../Claude/notes/Notes-002-paper-source-access.md)).
Archived here: the **published IEEE PDF** (Xplore banner "Authorized licensed use limited to: Duke University.
Downloaded on December 01,2026 at 14:42:11 UTC from IEEE Xplore. Restrictions apply."), 4 pages.

Status: **analysis ready** ｜ Last updated: 2026-12-01
Tags: `POW2` `INQ` `product table` `μ = 1` `FPGA` `HLS` `CNN` `AlexNet`
How far it was read: **everything.** Four pages: all prose (§§I–V) read line by line; Figs. 1–5 and Tables I–II read
from 150–250 dpi renders (Table II transcribed by hand); references skimmed. There is nothing more to read. The
paper does not give data widths, does not say how the sign bit or the zero weight is applied, and does not say how
power was measured.

> Publisher record: https://ieeexplore.ieee.org/document/8280164 (second-hand, from the team note)
> **There is no arXiv version** (arXiv API title search `ti:"Losslessly Quantized Convolutional"`, 0 results,
> 2026-12-01).
> The PDF was downloaded by the human from IEEE Xplore on 2026-12-01 and handed over in the top-level `uploads/`
> folder; filed the same day as `10.1109_FPT.2017.8280164.pdf`. It is **not committed** (0.5 MB) and has no public
> URL.
> Extract text: `python3 extract.py` → `extracted/` (committed, greppable).
>
> **Why this paper is in the survey**: filed 2026-12-01 at the human's request while reading stage 3 **§T1a** ("The
> table holds products") of `QuantArchSurvey/survey/stage3/t1-into-the-table.md`, where it is the 2017 row (the
> idea "seven years early") and §T1c's example of an accuracy drop that is not the lookup's fault. It is a row in
> the team repo's FPT venue (owner Wei).

Abbreviations used in this file: **INQ** incremental network quantization (Zhou et al., cited as CoRR
abs/1702.03044); **PoT** power of two; **LUT** look-up table; **BRAM** FPGA block RAM; **DSP** FPGA DSP slice;
**FF** flip-flop; **HLS** high-level synthesis; **GOPS** giga-operations per second; **CU** compute unit (the paper's
"compute unit"); **IPU** inner product unit (the paper's "inner product unit"); **Kvec × Cvec** the input-tile size
and **Pvec** the number of CUs (the paper's parameters); **μ** the number of weights whose pattern indexes one table
(FIGLUT's notation; `v` in the manuscript); **pt** percentage point; **QAT** quantization-aware training.

---

## Brief

### 1. Motivation

FPGAs lag GPUs on floating-point CNNs because "FPGAs have much fewer floating point units and less on-chip memory
buffers" (Sec. I). INQ quantizes a pre-trained CNN to PoT-or-zero weights with retraining, so "the original
floating-point multiplication operations can be replaced by more hardware-friendly binary bit shift operations"
(Sec. II-B).

### 2. Overview

A 4-page FPT 2017 Design Competition accelerator, written in HLS (SDSoC 2017.2), for a ZC706 board. Weights are INQ
5-bit codes: a sign bit and a 4-bit index into an ordered PoT set (Fig. 3). One precompute unit shifts every feature
of the current input tile by every entry of a configured shift table. That gives the feature's product with every
permitted weight magnitude, and the products are sent to Pvec CUs, each of which holds its own table memory. Inside a
CU all IPUs share that table; the weight's index field selects the entry, which goes to an accumulator. Evaluated on
AlexNet / ImageNet only.

### 3. Pros and cons

**Pros**

- The earliest corpus instance of an activation-generated product table whose entries serve several output
  channels.
- A real FPGA implementation with a baseline on the same device; DSPs drop from 708 to 108.

**Cons**

- Four pages. No data widths, no sign or zero handling, no power method.
- The table is replicated per CU (+38% BRAM, 98% of the device).
- Table I's accuracy is a software number. "Lossless" is the title's claim, not Table I's.
- Several internal inconsistencies (Conclusion 6).

### 4. Where it applies

§T1a, as the 2017 μ = 1 product table (the shape ViM-Q repeats in 2026). It also corrects how guidelines §1 and §2.4
describe this paper.

---

## Conclusions

1. **What the table holds and who builds it.** "Since all filter data is quantized into a small finite set of
   values, it is possible to precompute all possible product terms for each of the input features with the quantized
   filter data. A precompute unit consists of a block of shifters and a shift table." … "Each feature is shifted with
   all entries of the shift table." (Sec. III-C, p. 297) — **verified**.
   - The **shift table** is a configuration constant: "a shift table is pre-set at the beginning … The table is
     configured according to the quantization set".
   - The **product table** is data-dependent and **rebuilt for every input tile at run time**: "The buffer
     controller … produces an input feature tile with size Kvec × Cvec to the precompute unit each cycle. The
     precompute unit create a lookup table for all features of the input tile to the compute array" (Sec. III-A,
     p. 296) — **verified**.
   - The entries are exact shifted copies of the feature (analytic), up to right-shift truncation, which depends on
     a feature width the paper never gives.
2. **What indexes it: the 4-bit index field; μ = 1.** "An encoded filter data consists of two parts: the sign bit
   and the index" (Sec. III-B); Fig. 3 shows "sign bit | index field" = "1 | 0101"; "an encoded filter data is
   fetched from filter cache and the index field is used to locate the corresponding lookup table entry"
   (Sec. III-D, p. 297) — **verified**. One weight indexes the table (μ = 1) with 4 bits, so at most 16 entries per
   feature (**inferred** from the field width); the paper's example set {2, 0, 2^−1, 2^−2, 2^−3} has 5. **How the
   sign bit is applied, and how the zero weight is handled, are not described.**
3. **Where it lives and who reads it: one generator, a copy per compute unit.** "each input feature of an input tile
   enters the precompute unit, is shifted and sent to the compute units" (Sec. III-C). "All inner product units in a
   compute unit share a lookup table" and "The number of inner product units per compute unit is equal to the size of
   an input tile" (Sec. III-D). "each compute unit requires a lookup table memory to hold the precomputed values, so
   about 20% more BRAM resources are consumed in total" (Sec. IV-B-1, p. 298). All three **verified**.
   With Pvec = 32 CUs (Sec. IV-B-2), each generated entry reaches 32 copies, one per CU, i.e. one per output feature
   being computed (**inferred** from "Pvec compute units … compute Pvec independent output features concurrently",
   Sec. III-D). Which IPU reads which entry is not described.
4. **After the lookup: sign, accumulate, nothing else.** "The table lookup results are sent to the accumulator to
   generate a partial sum. The partial sum is either sent out as the final result or stored back to the accumulator
   registers for next accumulation" (Sec. III-D) — **verified**. The accumulator width is not stated. With μ = 1
   every weight still costs one accumulation: the table replaces a per-product shifter (or multiplier), not additions
   (**inferred**).
5. **"Lossless" is not what Table I shows, and Table I is a software number.** Table I (p. 297): AlexNet (5 bits)
   55.804% / 78.548% top-1 / top-5, against AlexNet (32-bit fixed point) 56.522% / 79.066%: −0.718 / −0.518 pt. The
   paper calls this "without noticeable accuracy loss" (Sec. IV-A). The accuracy comes from "We apply INQ to the
   Alexnet pre-trained model using Pytorch" (Sec. IV-A) — **verified**; no accuracy is measured on the FPGA. So the
   drop belongs to the INQ model, and to whatever activation format the PyTorch run used (not stated), not to the
   lookup — **inferred, consistent with §T1c**.
6. **Internal inconsistencies, all verified as printed:**
   - (a) "our design utilizes 30% fewer resources than the baseline" (Sec. IV-B-1), against Table II, where LUT
     (103K vs 115K) and DSP (108 vs 708) fall but FF (275K vs 148K, +86%) and BRAM (534 vs 387, +38%) rise.
   - (b) "about 20% more BRAM" against +38% (+27 pt of the device).
   - (c) FF "275K (73%)": 275K is about 63% of the XC7Z045's 437,200 flip-flops (device total from memory, not
     from the paper). The other seven cells of Table II match the device.
   - (d) Fig. 4: input 2 with shift table [1, 0, −1, −2, −3] is printed as [4, 2, 0.5, 0.25, 0.125]; those shifts
     give [4, 2, 1, 0.5, 0.25].
   - (e) The example set {2, 0, 2^−1, 2^−2, 2^−3} maps its "0" to shift 0, i.e. ×1.
   - (f) "the accumulated portion of quantized weight is {0.3, 0.6, 0.8, 0.1}": INQ's schedule ends at 1 (probable
     typo, **inferred**).
   - (g) "As shown in Table refacc": a broken reference.
7. **The baseline is "full precision", possibly floating point.** "We compare our design with a full precision
   baseline without any pre-computation" and "As the design requires much fewer floating point operations compared
   to the baseline, it requires much fewer DSP blocks" (Sec. IV-B) — **verified**. So the 1.49× throughput mixes the
   weight format with the lookup. The datapath formats of both designs are unstated, and the paper does not say what
   the accelerator's remaining 108 DSPs do.

---

## Method

**INQ** (Sec. II-B, Fig. 1): partition the weights, quantize one group to PoT-or-zero, retrain the rest, iterate.
The authors use 7 epochs per fine-tuning step, batch 256, weight decay 0.0005, momentum 0.9 (Sec. IV-A).

**Architecture** (Fig. 2, Sec. III-A):
- Buffer controller.
- Feature map buffers: Kvec × Cvec of them, double-buffered, holding whole layers on chip.
- Filter caches: one per CU, double-buffered.
- The precompute unit.
- A linear compute array of Pvec CUs. Each CU gets one input tile per cycle and produces an inner product per Cvec
  cycles (Sec. III-D).
- Post-processors (ReLU, max-pooling; bypassable).

"All Pvec × Kvec × Kvec × C filters are partitioned into Pvec subsets … each filter cache has a single filter tile
with size Kvec × Kvec × C" (Sec. III-E).

**Implementation:** Xilinx SDSoC 2017.2 HLS on a ZC706 (XC7Z045). Best point: Cvec = 16, Pvec = 32
(Sec. IV-B-2). Kvec is not given.

## Key numbers, with their frame

| Setting | Model / data | Metric | Baseline | Result | Source |
|---|---|---|---|---|---|
| Accuracy | AlexNet, ImageNet, INQ 5-bit weights (PyTorch; activation format not stated) | top-1 / top-5 | 32-bit fixed point: 56.522% / 79.066% | 55.804% / 78.548% (−0.718 / −0.518 pt) | Table I; Sec. IV-A |
| Throughput | AlexNet, ZC706, Cvec = 16, Pvec = 32 | GOPS ("peak throughput"; op counting not defined) | "full precision baseline without any pre-computation": 103.9 | 155.1 (1.49×) | Table II; Sec. IV-B-2 |
| Energy efficiency | same | GOPS/W (power measurement not described) | 8.59 | 12.9 (1.50×) | Table II; abstract |
| Implied power | same | W | 103.9 / 8.59 ≈ 12.1 | 155.1 / 12.9 ≈ 12.0 | derived (**inferred**) |
| Latency | AlexNet | ms | — | 52.8 ("current best latency") | Sec. IV-B-2 |
| Resources | XC7Z045 | LUT / FF / DSP / BRAM | 115K (53%) / 148K (34%) / 708 (78%) / 387 (71%) | 103K (47%) / 275K (73%) / 108 (12%) / 534 (98%) | Table II |

## Fairness

- **Evidence level:** an FPGA implementation evaluated "on a Xilinx Zynq-7000 SoC ZC706 Evaluation board"
  (Sec. IV-B). Whether throughput and power were measured on the board or estimated by tools is not stated.
- **Not iso-format:** the baseline is "full precision" (Conclusion 7), while Table I's accuracy baseline is 32-bit
  fixed point. The 1.49× does not isolate the table.
- **The GOPS/W gain is the GOPS gain:** both designs draw about 12 W (derived), probably board-level power
  (**inferred**).
- **Peak vs end-to-end:** 155.1 GOPS is "peak throughput". 52.8 ms per AlexNet image is about 27 GOPS if AlexNet is
  about 1.45 GOP (op count from memory, not from the paper — **inferred / not verified**).
- **Quote:** −0.72 pt top-1 (software); 108 vs 708 DSPs; 534 vs 387 BRAM. **Do not quote** "lossless", "30% fewer
  resources", or 12.9 GOPS/W without "power method not stated".

## Cost and requirements

- **Retraining:** QAT, as INQ retraining from a pre-trained model (7 epochs per step).
- **BRAM:** one table memory per CU; +147 BRAM (+38%), reaching 98% of the device. The paper argues the table size
  "is only proportional to the quantization bitwidth and the bitwidth of the input feature" (Sec. IV-B-1).
- **Write bandwidth (inferred):** if a CU's table for a whole Kvec × Cvec tile (up to 16 entries per feature) is
  rewritten every cycle, each CU must write up to 16·Kvec·Cvec entries per cycle. How that fits the BRAM ports is not
  explained.
- **Widths:** feature, table entry and accumulator widths are all unstated.

## Limitations and open questions

- How is the sign bit applied (negate before accumulating?), and how is the zero weight handled (a table entry, or
  a skip)?
- How many entries does the 5-bit AlexNet model's set have? The paper does not restate INQ's 5-bit set.
- Which IPU reads which entry? Is an entry of a CU's table read by more than one IPU (for example through
  sliding-window reuse)?
- Is the baseline floating point (Conclusion 7)?
- Do the fully-connected layers run on the accelerator? Sec. II describes them; the evaluation does not say.

## Relation to other entries

- [`ViM-Q`](../ViM-Q/ANALYSIS.md) (FCCM'26): the same μ = 1 shape, with APoT weights: an activation-generated table
  of products with each weight level, read by many output-channel lanes. Difference: ViM-Q shares one table across T
  lanes, while LosslessQCNN keeps a copy per CU. ViM-Q's ANALYSIS calls the two "the same shape"; the storage
  differs.
- [`Cambricon-C`](../Cambricon-C/ANALYSIS.md) (MICRO'24): grouped with it as "product enumeration" in the T1
  guidelines. Cambricon-C's table is constant and read once per output; LosslessQCNN's is rebuilt per tile and read
  once per product.
- [`BRAMAC`](../BRAMAC/ANALYSIS.md), [`M4BRAM`](../M4BRAM/ANALYSIS.md): per-MAC tables with one reader (now stage 2
  T5). LosslessQCNN's per-CU copies are also read once per product, but they are generated once for 32 CUs.
- [`TeLLMe`](../TeLLMe/ANALYSIS.md): duplicated single-reader tables (16 copies), μ = 3; the class-2 FPGA example.
  [`TableLookupMAC`](../TableLookupMAC/ANALYSIS.md): tables in soft logic, shared through switches.
- Dense8bitMAC (FCCM'20, not filed here) is the T1 page's contrast case: "a product table read once per product is a
  multiplier".
- INQ (Zhou et al.) is the inherited weight format; not filed.
- Team repo: row in `QuantArchSurvey/venues/FPT/README.md` (owner Wei); §T1a row in
  `QuantArchSurvey/survey/stage3/t1-into-the-table.md`.

## Survey placement (stage 3 T1)

**Current:** §T1a, `Q`, path `S2→S3`, Stage type `S3T1`, row marked †.

**Verdict: the right subsection, with a caveat on the membership test.**

- **For T1a.** The entries are analytic (feature × 2^k), derived from the operand at run time, nothing learned, and
  exact up to unstated truncation. The multiply becomes a table read: test (b).
- **Class.** Generated once (class-1-like: one precompute unit sends each tile's products to all Pvec CUs) but stored
  per CU (class-2-like copies; the +38% BRAM is the cost). As far as the paper describes, each stored copy is read
  once per product. The sharing is in generation: up to 16 shifts per feature serve up to 32 output-channel
  products. Under the pending test "each entry read by more than one product", it passes only if reads are counted
  across copies.
- **Not the subset-sum LUT.** With μ = 1 no additions are saved; what disappears is a per-product shifter. That is
  why "had the idea in 2017" (the §T1a closing paragraph) overstates: the paper had the product-table idea, not the
  μ > 1 table of the 2024–2026 rows. Its index was already 4 bits, so it was not waiting for 4-bit weights.
- **Q vs non-Q (swap to INT8).** A 256-entry table per feature would need multipliers to build, and nothing of the
  design survives → **`Q`**, agreeing with the row.
- **Path and type.** `S2→S3` is fine by scope (a shared generator for an array). `S3T1` only, no T5 — agreeing with
  the note.

**Claims in `t1-into-the-table.md` checked against the paper:**

| Where | Claim | Paper |
|---|---|---|
| §T1a row | "analytic PoT-weight product table generated online, index selection feeds accumulator; declared lossless but reported accuracy decreases" | **Verified**: Secs. III-C, III-D; title, Sec. I, Sec. II-B, Sec. IV-A; Table I. Refinement: the index is the 4-bit index field; the sign bit is applied outside the table (how is not said). |
| §T1c | the drop "comes from the five-bit power-of-two weights it assumes, not from the lookup that replaced the multiply" | **Consistent, not demonstrated.** Table I is a PyTorch run of the INQ model (Sec. IV-A), so the lookup is not in it. But that run's activation format is not stated, and no accuracy is measured on the hardware. |
| Guidelines §1 | "A product table for power-of-two weights, shared across convolution units." | The generator is shared. The table memory is per CU (Sec. IV-B-1), shared by the IPUs inside a CU (Sec. III-D). |
| Guidelines §2.4 | "The table is constant, so neither class 1 nor class 2 applies in the same way." | **Wrong for LosslessQCNN**: the product table is rebuilt per input tile (Secs. III-A, III-C); only the shift table is constant. |
| §T1a closing paragraph | "had the idea in 2017 … waiting for 4-bit weights" | A μ = 1 product table that saves no additions, and its index was already 4 bits. |

## Venue note check

`QuantArchSurvey/venues/FPT/notes/losslessly-quantized-cnn.md` (Wei, 2026-10-13):

1. §4 fairness: "its FF row also prints 25k(23%) versus 148k(34%)" → Table II prints **275K (73%)** against
   148K (34%) (p. 298). The inconsistency is 275K vs 73%.
2. §2: "seven epochs reported for retraining (§II)" → it is in Sec. IV-A, and the authors chose it ("While the
   number of epochs per INQ iteration for Alexnet is not specified, we use 7 epochs").
3. §1 and §3 item 1: products shared across units → they are generated once, but each CU stores its own copy
   (Sec. IV-B-1); the sharing is among IPUs within a CU (Sec. III-D).
4. §4 Baseline: "Same-board accelerator without precomputation" → the paper says "a full precision baseline without
   any pre-computation" (Sec. IV-B). "Same board" is inferred, and the baseline may be floating point
   (Conclusion 7).
5. §3 item 4: "(§V)" → Sec. IV-B-2. Reading Cvec as "input-channel parallelism" is the note's interpretation.
6. §2: "a five-bit code containing sign and an index" is correct. Omission: the index is 4 bits (Fig. 3), so a
   feature's table has at most 16 entries.
7. Omissions:
   - the authors (Sit, Kazami, Amano, Keio University);
   - its status as a Design Competition paper;
   - Table I is a software result;
   - "30% fewer resources" is contradicted by the FF and BRAM rows;
   - Fig. 4's arithmetic error;
   - the sign and zero handling is not described;
   - both designs draw about 12 W (derived);
   - peak 155.1 GOPS against a 52.8 ms latency (about 27 GOPS, inferred).

## For the note

**§1 one-line summary (proposal).** INQ 5-bit PoT weights. One precompute unit shifts each input feature by every
permitted power of two; each of 32 CUs keeps a copy of these products in BRAM, selects one with the 4-bit weight index
and accumulates it (μ = 1). AlexNet on ZC706: 155.1 vs 103.9 GOPS, DSP 108 vs 708, BRAM +38%; top-1 −0.72 pt
(PyTorch).

| Axis | Proposed | Evidence |
|---|---|---|
| Level | `ARCH` | unchanged |
| Q-oriented | `Q` | swapped to INT8, the shift-generated table disappears |
| Data type | `POW2_5` `LUT` (activation and accumulator widths unspecified) | unchanged |
| Stage | `S2` (path `S2→S3`) | unchanged |
| Stage type | `S3T1` | unchanged |

Proposed change to the FPT README row (owner Wei): in the Note, replace "selects on-the-fly shifted product table"
with "selects from per-CU copies of an on-the-fly shifted product table (4-bit index)", and fix the FF reading to
"FF printed 275K (73%), inconsistent". **Not tested** against `QuantArchSurvey/survey/gen`.

## Abstract (verbatim, p. 295)

> Convolutional Neural Networks (CNN) have been widely used for various computer vision tasks. While GPUs are the
> most common platform for CNN implementation, FPGAs are promising alternatives to provide better energy efficiency.
> Recent work demonstrates the potential of network quantization to reduce the model size and enhance computation
> efficiency while maintaining comparable accuracy to the full precision counterparts. Quantized CNN is especially
> suitable for FPGA implementation due to the presence of values with non-trivial bitwidth. In this paper, we present
> the design of an FPGA-based accelerator for losslessly quantized CNNs using High Level Synthesis tool. The
> experiment result shows that our design achieves 12.9 GOPS/Watt for quantized Alexnet on Imagnet Dataset.
