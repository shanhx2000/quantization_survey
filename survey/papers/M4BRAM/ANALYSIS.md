# M4BRAM — paper notes

**M4BRAM: Mixed-Precision Matrix-Matrix Multiplication in FPGA Block RAMs**
Yuzong Chen, Jordan Dotzel, Mohamed S. Abdelfattah (Department of Electrical and Computer Engineering, Cornell University)
**FPT 2023** (IEEE International Conference on Field-Programmable Technology, ICFPT) ｜ pages: **not known** ｜ DOI: **not known**
Publication info checked 2026-12-01. Venue evidence: the arXiv `comments` field, verbatim
"10 pages, 12 figures, 3 tables, IEEE ICFPT 2023" (export.arxiv.org API, read 2026-12-01). The arXiv PDF
prints no venue, DOI or page numbers, and the team's venue note gives no DOI. DOI and pages were **not
looked up** (IEEE Xplore returns 403 to scripts, AGENT-GUIDE §3).
Archived here: **arXiv 2311.02758v1** (5 Nov 2023), the only arXiv version (API `updated` = `published`)
and the version the venue note links (`abs/2311.02758v1`). It is the authors' manuscript; it was **not
compared** with the published FPT version ｜ 10 pages (9 of text and figures, 1 of references).

Status: **analysis ready** ｜ Last updated: 2026-12-01
Tags: `compute-in-BRAM` `bit-serial` `LUT-GEMM` `mixed-precision` `FPGA` `modeled`
How far it was read: **everything.** All prose (Secs. I–VI) read line by line. Figs. 3–7 (architecture,
parallelism configurations, duplication shuffler, instruction format, BPE and M4BRAM-L) read from
120-dpi page renders as well as the text layer; Tables I–III read from the renders; Figs. 9–12 read
for the values the prose quotes and the geomean labels printed on the bars. Figs. 1, 2 and 8 (DSP
packing curves, prior-work dataflows, DLA tiling) **skimmed**. The dataflow inside a BPE is **not
restated in this paper**: it defers to BRAMAC ("More details on the above bit-serial MAC2 dataflow, as
well as the circuit design of different components, are detailed in [23]", Sec. IV-F), so answers about
the table's construction rely on [`../BRAMAC/ANALYSIS.md`](../BRAMAC/ANALYSIS.md) and are marked.

> Original: https://arxiv.org/abs/2311.02758v1
> The PDF is **not committed** (1.2 MB). Re-download: `curl -sSL -o 2311.02758v1.pdf https://arxiv.org/pdf/2311.02758v1`
> Extract text: `python3 extract.py` → `extracted/` (committed, greppable)
>
> **Why this paper is in the survey**: filed 2026-12-01 at the human's request while reading stage 3 T1
> of `QuantArchSurvey/survey/stage3/t1-into-the-table.md`, subsection **§T1a** ("The table holds
> products"). It is a row there (FPT venue, owner Wei), and the T1 writing guidelines (§2.3, §2.5, §3)
> cite it with BRAMAC as a class-2 (table beside the adder) example.

Abbreviations used in this file: **BRAM** block RAM (FPGA on-chip SRAM block); **M20K** Intel's 20-kb
BRAM; **CIM** compute-in-memory; **MAC** multiply-accumulate; **MAC2** the two-term MAC
`P = W1·I1 + W2·I2` inherited from BRAMAC; **BPE** in-BRAM processing element (the paper's compute
engine, a small "dummy" SRAM array with an adder); **eFSM** embedded finite-state machine; **N_W** number
of weights multiplied by one activation; **N_I** number of activations multiplied by one weight
("weight-sharing factor"); **DP-sram** the configuration cell holding the duplication factor;
**M4BRAM-S / -L** variants with 7 × 32 / 7 × 64 BPE arrays; **SY / DP** synchronous / double-pumped BPE;
**DP-M4S, SY-M4L, DP-M4L** the three configurations of Fig. 9; **DSP** the FPGA's hard multiplier block;
**DLA** Intel's Deep Learning Accelerator overlay; **Hetero-DLA** DLA with M4BRAM as a bit-serial engine
beside the DSPs; **COFFE** an automatic FPGA transistor-sizing and area/delay modelling tool; **CCB /
CoMeFa** earlier compute-in-BRAM designs (FCCM'21 / FCCM'22); **μ** the number of operands whose bits
form one table index (the manuscript's `v`).

---

## Brief

### 1. Motivation

DSP packing gains little when only activations narrow, or when weights halve (Fig. 1, Sec. III-A).
Compute-in-BRAM should add throughput **while the BRAM keeps feeding the DSPs**, which CCB and CoMeFa
cannot do in CIM mode, and which BRAMAC (by this paper's account) does only partly. BRAMAC also ties
weight and activation precision together.

### 2. Overview

The single wide BRAMAC dummy array becomes **four small BPEs** (7 × 32 in M4BRAM-S, 7 × 64 in -L), each
computing BRAMAC's MAC2 by the same 2-bit table lookup. A **duplication shuffler** (four 4:1 muxes)
sends weight slice `i` of a 32-bit weight vector to BPE `i`, or replicates one slice to 2 or 4 BPEs, so
that the four BPEs can multiply **different activations by the same weights** (weight sharing,
`N_I` = 1, 2, 4). Weight precision (2/4/8) is set in configuration SRAM; activation precision (2–8) is
set at run time by the CIM instruction. Computation uses only **port A** (the write port in compute
mode); **port B** stays a read port for the DSPs. In the accelerator (Hetero-DLA), M4BRAM is a bit-serial
engine and the DSPs a bit-parallel one, splitting each layer along the output-width tile `Q_VEC`.

### 3. Pros and cons

**Pros**

- Decouples weight and activation precision; latency scales linearly with activation width
  (`n + 2` cycles, `n/2 + 2` double-pumped, Sec. IV-F).
- The DSPs keep random read access to the same BRAM during compute (Secs. IV-B, IV-H).
- Clean ablation of its two ideas (Fig. 11): one-port interoperability alone 1.06× over BRAMAC-1DA,
  plus weight sharing up to 1.64×.

**Cons**

- **Everything is modeled** (COFFE 22 nm, cycle-accurate simulator); no silicon, no board.
- The lookup engine is BRAMAC's, unchanged in principle; **the table is duplicated, never shared**.
- Weight precision is fixed per block, so a 4/8-bit mixed-weight model splits the FPGA into two groups.
- Lane widths are tied to the weight precision; overflow at narrow weights and wide activations is not
  discussed (**inferred** problem, see Limitations).

### 4. Where it applies

Stage 3 §T1a, next to BRAMAC, as the same μ = 2 table scaled out by **copies**. Its primary
contribution is mixed precision (`S2T2`) and dataflow flexibility, not the table.

---

## Conclusions

1. **The stored set is BRAMAC's `{0, W1, W2, W1+W2}`, built per MAC2 inside each BPE.** Fig. 7(a) lists
   the seven BPE rows as `32'b0`, `Sign-Extended W1`, `Sign-Extended W2`, `(W1 + W2)`, `INV`,
   `MAC2 Result P`, `Accumulator` (**verified** from the figure). "To start a MAC2 operation, a 32-bit
   weight vector consisting of multiple low-precision weight elements is copied from the main BRAM array
   to 4 BPEs through port-A's read circuits. The duplication shuffler can select a subset of the weight
   vector and duplicate it multiple times" (Sec. IV-B, **verified**); "the eFSM needs 2 cycles to receive
   2 CIM instructions, which contain information for 2 weight/activation vectors, respectively"
   (Sec. IV-E, **verified**), i.e. one `W1` vector and one `W2` vector per MAC2. That `W1+W2` is written by
   the BPE's own bit-parallel adder after the copy is **inferred** from BRAMAC (the paper defers the
   dataflow to [23]). Since the shuffler sits between the main array and the BPEs and outputs raw 8-bit
   (S) or 16-bit (L) weight slices (Figs. 5, 7c), each BPE that receives a duplicated slice builds its
   own copy of the sum (**inferred**). Unit of work: one MAC2 per BPE lane for one activation pair.

2. **Reuse is the same as BRAMAC's: `n` lookups per stored set, one activation pair, one output.**
   - *Across activation bits:* one lookup per activation bit; "the MAC2 operation in M4BRAM takes
     (n + 2) cycles for n-bit activation" (Sec. IV-F, **verified**), `n` = 2…8.
   - *Across input vectors:* **by duplication, not reuse.** With `N_I` = 2 or 4 the same weight slice is
     copied into 2 or 4 BPEs, "the 4 BPEs in M4BRAM can receive different activations and multiply them
     with the same weight to also exploit weight-sharing" (Sec. IV-C, **verified**); each copy is read by
     its own activation pair.
   - *Across output columns:* each lane of a BPE (`N_W` per BPE: 1/2/4 lanes for 8/4/2-bit weights in
     M4BRAM-S, Sec. IV-C, Fig. 7b) holds a different output's weights; one 2-bit index serves all lanes
     of a BPE (**verified** for BRAMAC; carried over by "The circuit design of BPE is based on the dummy
     BRAM array of BRAMAC", Sec. IV-C).
   - **No stored set is read by more than one MAC or output** (**inferred** from the above; the paper
     never describes sharing a table).

3. **One lookup is the same length-2 inner product with two 1-bit activations.** "In every cycle,
   based on the received two activation bits {I2[n], I1[n]}, the partial sum is chosen from one of the
   first four BRAM rows and added to the MAC2 result P. The INV row is used to store a temporary
   inverted partial sum if the activation is a signed number. The final MAC2 result P is added to the last
   BRAM row for accumulation" (Sec. IV-F, **verified**). No reduction over more than two products per
   lookup. Sums across bits: in `P` (shift-and-add, BRAMAC's Algorithm 1; **inferred** carried over).
   Sums across the dot product: in the `Accumulator` row; "when the BPE completes a dot product, the result
   needs to be read out through the main BRAM's read port, forcing the DSP to stall for 4 cycles and 8
   cycles in M4BRAM-S and M4BRAM-L" (Sec. IV-H, **verified**). Results then go to the output buffer
   (Fig. 8b); any further reduction is not described.

4. **The "dummy array" survives as the BPE: four 7 × 32 (or 7 × 64) arrays instead of one or two
   7 × 160.** "The circuit design of BPE is based on the dummy BRAM array of BRAMAC [23] but with a
   different physical geometry. In BRAMAC, the dummy BRAM array has a physical geometry of 7 rows × 160
   columns … In M4BRAM, however, each BPE contains a dummy array with 7 rows × 32 columns that can
   multiply the same activation with one 8-bit, two 4-bit, or four 2-bit weights" (Sec. IV-C,
   **verified**).

5. **Memory mode vs compute mode: the block switches by a configuration cell, and in compute mode it
   still serves as (restricted) memory.** "The configuration SRAM cell, mode-sram, allows M4BRAM to
   operate in the memory mode or the compute mode. During the memory mode, M4BRAM is identical to a
   conventional BRAM with configurable depth and data width" (Sec. IV-A, **verified**). In compute mode
   it "is automatically configured as a simple dual-port memory with a depth of 512 and a data width of
   32 bits … port-A and port-B are configured as write and read ports"; asserting the read port's
   write-enable `wenB` turns port A's data and address into a CIM instruction; "Since the read port-B is
   not occupied by BPE and eFSM during the entire MAC2 operation, it can continue to send the main BRAM
   array's data to other logic resources such as DSP" (Sec. IV-B, **verified**). Port A is occupied for 2
   cycles per MAC2 ("the BPE and eFSM of M4BRAM only occupy the main BRAM array's write port (for 2
   cycles)", Sec. IV-H) and otherwise loads the next tile ("when the eFSM is not receiving a CIM
   instruction, the main BRAM array's write port is free and can be used to load the next tile",
   Sec. IV-H). So both at once: **yes**, compute plus random reads by the DSPs, but only in the
   512 × 32 simple-dual-port configuration, with 4/8-cycle read stalls per dot product. The abstract's
   "maintain full functionality as a memory unit" overstates this against memory mode's "configurable
   depth and data width" (**inferred** reading).

6. **What M4BRAM adds over BRAMAC, in the paper's own words, and whether the mechanism changed.**
   "Our proposed M4BRAM extends some concepts from BRAMAC to support variable activation precision from 2
   to 8 bits with linearly scaled MAC latency. Moreover, M4BRAM simplifies interoperability with DSPs and
   improves hardware utilization through a novel data duplication scheme that can extract DNN computation
   parallelism from both weight-sharing and activation-sharing" (Sec. II-B, **verified**). "Although
   M4BRAM shares a few common features with BRAMAC, such as using a dummy BRAM array (but with different
   sizes) to compute MAC2, it can perform mixed-precision computation as opposed to BRAMAC" (Sec. V-C,
   **verified**). The additions: (a) **mixed precision**: weight precision 2/4/8 "pre-defined in
   configuration SRAM while the activation precision is run-time configurable through the CIM
   instruction" (Sec. IV-B), activation sign and precision changeable per layer via `inClr` (Sec. IV-E);
   (b) **the duplication shuffler** and `N_I` ∈ {1, 2, 4} (Sec. IV-D), i.e. **table duplication**;
   (c) **one main-array port** for compute (Sec. IV-A); (d) four smaller BPEs and an L variant with a
   banked main array (Sec. IV-G). **The lookup mechanism is the same**; the paper says the BPE is "based
   on" BRAMAC's dummy array, "uses a look-up table approach to generate the partial sum" and refers to
   BRAMAC for its details (Secs. IV-C, IV-F, **verified**).

7. **The paper contradicts itself on BRAMAC's `N_I`.** Sec. IV-C: "compared to BRAMAC which only
   supports one parallelism configuration (i.e., N_I = 1)"; Table II and Sec. V-C: "BRAMAC-2SA with
   N_I = 2" (**verified**, both).

8. **Results are modeled; the headline 2.16× is an average of three configurations.** "the average
   speedups achieved by DP-M4S, SY-M4L, and DP-M4L are 1.92×, 2.26×, and 2.31×, respectively" with 8-bit
   weights, 6-bit activations, < 0.5% top-1 loss on VGG-16, ResNet-18, ResNet-34 (Sec. V-D, Fig. 9,
   **verified**). Against BRAMAC at equal W = A precision, 1.43× on average (Fig. 10, **verified**).

---

## Method

**Quantization (Sec. V-A).** FP32 PyTorchCV models "quantized to fixed-point using uniform symmetric
quantization. The quantization clipping thresholds are determined by minimizing the mean absolute error
on the original weights and activations, where activation statistics are estimated with a large random
training batch" (**verified**). Scale granularity is **not stated**. For intra-layer weight mixing,
"the weights are partitioned into two slices along the output dimension and then quantized
individually", then fine-tuned with Adam, learning rate 1e-5, 20 epochs, cosine decay (**verified**).
Weights 2/4/8 bits; activations 2–8 bits, swept 4–8 in Fig. 9 and set to 6 bits in Table III.

**Block (Secs. IV-A to IV-G, Figs. 3–7).** M20K-like main array (128 × 160) plus four BPEs, a
duplication shuffler and an eFSM. In compute mode the array is a 512 × 32 simple dual-port memory; port
A (write) receives CIM instructions (flagged by `wenB`) and is used to read the weight vector into the
BPEs; port B (read) stays available. Shuffler: four 4:1 muxes and a decoder; the 32-bit weight vector is
cut into slices A, B, C, D; `DP-sram` = 1 sends A–D to BPE-1…4; `DP-sram` = 4 broadcasts the slice chosen
by the 2-bit `addrDP` to all four (Sec. IV-D). CIM instruction (Fig. 6): port-A address holds
`addrRow`, `addrCol`, `addrDP`; port-A data holds four 8-bit activations `in1`–`in4`, one per BPE; the
byte-enable carries `reset`/`start`/`copy`/`done`, or `inSign`/`inPrecision` when `inClr` is set. BPE
(Fig. 7a): 7 rows × 32 columns, 2:4 demux driven by `{I2[n], I1[n]}`, bit-parallel adder. Parallelism
(Fig. 7b, M4BRAM-S): `(N_I, N_W)` = (1, 16), (2, 8), (4, 4) at 2-bit weights; (1, 8), (2, 4), (4, 2) at
4-bit; (1, 4), (2, 2), (4, 1) at 8-bit; M4BRAM-L doubles `N_W`. M4BRAM-L banks the main array into two
64 × 160 banks to read two 32-bit vectors at once; the banking area is not counted (footnote 2).

**Accelerator (Sec. IV-H, Fig. 8).** Hetero-DLA: the workload of a layer is split along `Q_VEC` between
the BPEs (bit-serial) and the DSPs (bit-parallel); both read filters from the shared M4BRAM; double
buffering uses port A when idle. Design-space exploration per DNN optimising `perf × (perf/area)`;
cycle-accurate simulator; the ViT-Base attention matmul is converted to 1-D convolution.

**Modelling (Secs. V-A, V-B).** COFFE with 22-nm predictive technology; eFSM synthesized at TSMC 28 nm
and scaled to 22 nm; baseline Stratix-10 GX400 and GX650 (Table I).

## Key numbers, with their frame

All hardware numbers are **modeled** (COFFE 22 nm, analytical resource model, cycle-accurate
simulator). Accuracy numbers are ImageNet top-1 from the authors' quantization and fine-tuning, not from
hardware. Baseline accelerator: Intel DLA without compute-in-BRAM.

| Setting | Model / workload | Metric | Baseline | Result | Source |
|---|---|---|---|---|---|
| Block area | — | µm², % of M20K | M20K | shuffler 42, eFSM 238, 4 BPEs 856 µm² → **+19.6%** (S); **+33.4%** (L) | Sec. V-B |
| Core area | — | % FPGA core | Stratix-10 GX400/GX650 (M20K ≈ 29% of core) | +5.6% (S), +9.5% (L) | Sec. V-B |
| Critical path, Fmax | — | ps, MHz | M20K 730 MHz (20 nm); BRAMAC BPE 958 ps | BPE 903 / 925 ps (S / L); double-pumped limits M20K to 553 / 540 MHz | Sec. V-B |
| Activation sweep, W8, A6 | VGG-16, ResNet-18, ResNet-34, ImageNet | speedup over DLA; top-1 loss | DLA, GX650 | DP-M4S 1.92×, SY-M4L 2.26×, DP-M4L 2.31× → **2.16×** average, < 0.5% top-1 loss vs FP32 | Sec. V-D, Fig. 9 |
| Activation at 5 bits | same | top-1 loss | FP32 | > 0.5% on all three, max 0.94% (ResNet-18) | Sec. V-D |
| Mixed weights, A6 | ResNet-34 | top-1; speedup | FP32 75.16%, retrained 75.49%; all-4-bit DLA, GX400 | 95% 4b + 5% 8b: 75.22%, **2.33×**; 85/15: 75.26%, 2.02×; 75/25: 75.37%, 2.02× (SY-M4L) | Table III |
| Equal W = A precision 2/4/8 | AlexNet, VGG-16, ResNet-18, ResNet-34, ViT-Base | geomean speedup over DLA | DLA | BRAMAC-1DA 1.35×, -2SA 1.67×; M4BRAM-S (double-pumped) 2.16×, -L 2.13× → "1.43× higher performance on average" than BRAMAC | Sec. V-E, Fig. 10 |
| Ablation | AlexNet, ViT-Base, ResNet-34 | geomean speedup | BRAMAC-1DA | `N_I` = {1}: 1.06×; {1, 2}: 1.35×; {1, 2, 4}: 1.64× (M4BRAM-S, double-pumped) | Sec. V-E, Fig. 11 |
| Peak capacity | — | total dummy array | BRAMAC-1DA 7 × 160 | M4BRAM-S 7 × 128: BRAMAC-1DA has "1.25× higher peak performance" | Sec. V-E |
| Equal area vs DSP, W8, A4–8 | AlexNet, ResNet-18, ResNet-34 | speedup (analytical) | GX-DSP: 2489 BRAM + 640 DSP | GX-M4 (2489 M4BRAM-L, no DSP): 1.98× (sync), 2.95× (double-pumped) | Sec. V-F, Fig. 12 |
| DSP stall from result readout | VGG-16, W8, A4–8 | share of execution time | — | 4.8% | Sec. IV-H |

## Fairness

- **Evidence level: circuit model plus simulation**; accuracy from software fine-tuning.
- **The 2.16× (abstract) is a mean of three M4BRAM configurations** picked by design-space exploration
  on GX650 (1.92 / 2.26 / 2.31×). Fig. 10's own 2.16× (M4BRAM-S on equal-precision models) is a
  different experiment that happens to give the same number.
- **The mixed-weight 2.33× uses an all-4-bit DLA as baseline**, i.e. a lower-precision (and less
  accurate) model on the baseline side than the 5%-8-bit model on M4BRAM's side.
- **Iso-device, not iso-area** except Sec. V-F, which is analytical.
- **The 1.43× over BRAMAC** averages over both variants of each design (**inferred**: (2.16 + 2.13)/2
  over (1.35 + 1.67)/2 ≈ 1.42); M4BRAM-S at `N_I` = 1 is only 1.06× faster than BRAMAC-1DA, so most of
  the gain is the weight-sharing dataflow, not the block.
- **Quote:** 1.06× → 1.64× over BRAMAC-1DA as `N_I` widens (Fig. 11); +5.6–9.5% core area. **Quote with
  care:** 2.16× (average of three configurations, < 0.5% top-1 loss).

## Cost and requirements

- **A new FPGA block** (M20K redesign); not available on any device.
- **Weight precision fixed per block** by configuration SRAM; mixed 4/8-bit filters are run by splitting
  the FPGA's resources into a 4-bit group and an 8-bit group (Sec. V-D).
- **Duplication factor `N_I` also in configuration SRAM** (`DP-sram`), so it is chosen per design, by
  the design-space exploration per DNN (**inferred**: set at configuration time, not per layer).
- **Accumulator bitwidth: not stated in this paper.** BPE lanes are sign-extended weights sized by the
  weight precision (by BRAMAC's scheme, 8 / 16 / 32-bit lanes for 2 / 4 / 8-bit weights, **inferred**).
- **Retraining:** the activation sweep (Fig. 9) uses calibrated PTQ (**inferred**: fine-tuning is
  described only for the intra-layer weight experiment); the mixed-weight models are fine-tuned 20 epochs.

## Limitations and open questions

- **Possible lane overflow (inferred, not discussed by the paper).** With 2-bit weights a lane is 8 bits
  (four lanes in a 32-column BPE, Fig. 7b `N_W` = 16 at `N_I` = 1), yet a W2 × A8 MAC2 can reach
  |P| = 2 · 2 · 128 = 512, which needs 11 signed bits. W4 × A6 (16-bit lanes, Table III's setting) can
  reach 2 · 8 · 32 = 512 per MAC2, so a 16-bit accumulator overflows in the worst case after about 64
  MAC2s. How lanes are sized for wide activations is not described.
- The paper and BRAMAC disagree on whether BRAMAC lets DSPs read the BRAM during CIM (see
  [Relation to other entries](#relation-to-other-entries)).
- Workload split only along `Q_VEC`; other partitions are left to future work (Sec. IV-H).
- Scale granularity and the handling of first/last layers are not stated.

## Relation to other entries

- [`BRAMAC`](../BRAMAC/ANALYSIS.md) (FCCM'23, same group): the parent design, and M4BRAM's main
  baseline. **Disagreement between the two papers:** M4BRAM says BRAMAC's "two BRAM ports are both
  occupied by the in-BRAM MAC unit" in CIM mode (Sec. III-B) and its Table II marks BRAMAC "Allow DSP
  access during CIM: ✗"; BRAMAC itself says the main array is busy only 1–2 cycles per MAC2 and otherwise
  "can perform normal read operations to feed LBs/DSPs" (BRAMAC Sec. IV-C). Recorded, not resolved.
- [`TableLookupMAC`](../TableLookupMAC/ANALYSIS.md) (FPGA'24): same orientation (activation bits index
  weight sums) with a compile-time, shared table in soft logic.
- [`XtraMAC`](../XtraMAC/ANALYSIS.md): an FPGA mixed-precision MAC on the DSP/logic side, for contrast
  with the BRAM-side approach (not compared in this paper).
- [`LUTTensorCore`](../LUTTensorCore/ANALYSIS.md), [`TransitiveArray`](../TransitiveArray/ANALYSIS.md),
  [`Omni-LUT`](../Omni-LUT/ANALYSIS.md): ASIC tables of activation sums indexed by weight bits and shared
  by many columns. M4BRAM's `N_I` copies are the opposite answer to the same utilization problem:
  replicate the (weight) table rather than broadcast it.
- [`Slim-Llama`](../Slim-Llama/ANALYSIS.md): a per-unit register table on silicon (μ = 3).
- CCB (FCCM'21), CoMeFa (FCCM'22), Intel DLA and the DSP-packing work it cites (ref. [25]) are not filed.

## Survey placement (stage 3 T1)

**Current row** in `QuantArchSurvey/survey/stage3/t1-into-the-table.md` §T1a: Q? **Q**, Path
**`S2→S3`**, Stage type **`S2T2 · S2T5 · S3T1`** (venue note: primary `S2T2`), mechanism "Two activation
bits select analytically precomputed0,W1,W2,W1+W2 in modified BRAM, followed by partial-sum
accumulation; primaryS2T2 associatedS2T5/S3T1" (the braces and spaces were lost in that cell; it should
read "{0, W1, W2, W1+W2}" and "primary S2T2, associated S2T5/S3T1").

**Table lens.** Same as BRAMAC: `{0, W1, W2, W1+W2}` per lane, μ = 2, built per MAC2 at run time by a
copy and one add, indexed by two activation bits, read `n` times by one lane; lives in each BPE's SRAM
rows. `N_I` > 1 **replicates** the table across 2 or 4 BPEs.

**Subsection and path.** Right subsection on the same terms as BRAMAC, and equally weak as a table
(μ = 2, reuse over `n` activation bits only). `S2→S3` direction is right. Making `S2T2` primary is
**well supported**: decoupled weight (2/4/8, per block) and activation (2–8, per layer) precisions are
the paper's title and first contribution, and latency scales with activation width (Sec. IV-F).

**Q vs non-Q.** Swap test at plain INT8: the BPE, shuffler and one-port design all survive, so the
hardware mechanism is not Q-specific; what disappears is the mixed-precision scaling that the paper is
about (Figs. 9–10, Table III). **Q is defensible on the contribution**, but it makes BRAMAC (non-Q) and
M4BRAM (Q) differ on exactly that point; the survey should say so in one line.

**Class.** Class 2 (table next to its adder lane), with the twist that M4BRAM's answer to low
utilization is **more copies** of the table (`N_I`), the opposite of class 1's broadcast. Its Fig. 11
(1.06× → 1.35× → 1.64× as copies are allowed) is the cleanest copies-versus-utilization data point in
the FPGA rows.

## Venue note check

`QuantArchSurvey/venues/FPT/notes/m4bram.md` (reader Wei, 2026-10-13). Numbers check out. To fix or add:

- **Wrong section reference:** "A duplication shuffler chooses combinations of weight-sharing and
  activation-sharing (Secs. IV-B/E; Figs. 4–6)": the shuffler is **Sec. IV-D** (Fig. 5); the
  parallelism configurations are Sec. IV-C (Fig. 4); IV-E is the instruction format.
- **Imprecise:** "with 32-bit dummy-row and MAC2 state in the small variant (Fig. 7)": the rows are 32
  columns wide, split into 1, 2 or 4 lanes of 32, 16 or 8 bits depending on weight precision (Sec. IV-C,
  Fig. 7b); only 8-bit weights get a 32-bit lane.
- **Imprecise:** "2.33× for the above mixed ResNet-34 point versus all-4-bit DLA (Fig. 9; Table III)":
  the 2.33× is from Table III alone (GX400, SY-M4L); Fig. 9 is the 8-bit-weight activation sweep.
- **Omission:** the 2.16× is the mean of three configurations (1.92 / 2.26 / 2.31×, Sec. V-D).
- **Omission:** the comparison with BRAMAC (1.43× on average, Fig. 10) and the ablation (1.06× at
  `N_I` = 1 rising to 1.64×, Fig. 11). The note names "BRAMAC-enhanced DLA" as a baseline but gives no
  result.
- **Omission:** M4BRAM-S has **lower** peak capacity than BRAMAC-1DA (7 × 128 vs 7 × 160, "1.25× higher
  peak performance" for BRAMAC-1DA, Sec. V-E).
- **Omission:** weight precision and `N_I` are configuration-SRAM settings (fixed per block); only the
  activation precision is run-time (Secs. IV-B, IV-D, IV-E).
- **Omission:** the BPE is BRAMAC's dummy array; the paper says the mechanism is BRAMAC's and defers its
  details to BRAMAC (Secs. IV-C, IV-F). The note's "explicit operand-derived lookup" is right but does
  not say it is inherited.
- **Omission:** the paper's internal contradiction about BRAMAC's `N_I` (Sec. IV-C vs Table II).

## Abstract (verbatim)

> Mixed-precision quantization is a popular approach for compressing deep neural networks (DNNs).
> However, it is challenging to scale the performance efficiently with mixed-precision DNNs given the
> current FPGA architecture and conventional accelerator dataflows. In this work, we enhance the FPGA's
> capability for accelerating mixed-precision DNNs by proposing M4BRAM, a novel compute-in-block RAM
> (BRAM) architecture that can compute mixed-precision matrix-matrix multiplication. On the precision
> side, M4BRAM supports a wide range of mixed-precision DNN configurations – the weight precision can be
> 2/4/8 bits while the activation precision can vary from 2 to 8 bits. On the dataflow side, M4BRAM
> leverages a novel in-BRAM data duplication scheme to achieve high hardware utilization. Moreover,
> during M4BRAM computation, other FPGA resources can seamlessly access its data without the need for a
> separate buffer. Hence, unlike prior compute-in-BRAM proposals, M4BRAM can simultaneously perform
> mixed-precision computation and maintain full functionality as a memory unit to truly complement the
> existing compute resources on FPGAs. Experiments show that adding M4BRAM to a tiled DNN accelerator
> can achieve an average speedup of 2.16× across various DNNs on the ImageNet classification task while
> incurring a negligible accuracy loss of < 0.5%. Compared to the same tiled accelerator that employs a
> prior compute-in-BRAM architecture, M4BRAM delivers 1.43× higher performance on average across
> various DNNs.
