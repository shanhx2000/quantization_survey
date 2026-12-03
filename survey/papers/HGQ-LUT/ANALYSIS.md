# HGQ-LUT — paper notes

**HGQ-LUT: Fast LUT-Aware Training and Efficient Architectures for DNN Inference**
Chang Sun (California Institute of Technology), Zhiqiang Que (University of Bristol; Imperial College London),
Bakhtiar Zadeh (Imperial College London), Qibin Liu (SLAC National Accelerator Laboratory), Kevin H. Alvarez
(Imperial College London), Wayne Luk (Imperial College London), Maria Spiropulu (California Institute of Technology)
**FCCM 2026** (2026 IEEE 34th Annual International Symposium on Field-Programmable Custom Computing Machines),
pp. **19–28** ｜ DOI: **10.1109/FCCM68464.2026.00017**
Publication info verified 2026-12-01 via a Crossref bibliographic search (exact title match, same seven
authors and affiliations, pages `19-28`, issued 2026-05-13). **Neither the arXiv PDF nor the arXiv record
states the venue**: the PDF has no venue line and the record has no `comments` field and no journal reference
(arXiv API, 2026-12-01). The team note `QuantArchSurvey/venues/FCCM/notes/hgq-lut.md` says FCCM 2026,
consistent with Crossref.
Archived here: arXiv **2604.22293v1** (24 Apr 2026, the only version; the team note cites the same v1). This
is the **preprint, not the published FCCM version**; the two were not compared. ｜ 10 pages

Status: **analysis ready** ｜ Last updated: 2026-12-01
Tags: `LUT-network` `FPGA` `mixed-precision` `per-element-bitwidth` `pruning` `compiler` `hybrid`
How far it was read: **everything.** Secs. I–VI, Algorithm 1, Eqs. 1–5 and Tables I–III read line by line;
Figs. 1–5 read from 200-dpi renders; the two reference pages skimmed (checked refs [2], [13], [15], [22]).

> Original: https://arxiv.org/abs/2604.22293v1
> The PDF is **not committed** (1.2 MB). Re-download: `curl -sSL -o 2604.22293v1.pdf https://arxiv.org/pdf/2604.22293v1`
> Extract text: `python3 extract.py` → `extracted/` (committed, greppable)
>
> **Why this paper is in the survey**: filed 2026-12-01 at the human's request while reading stage 3 T1
> of `QuantArchSurvey/survey/stage3/t1-into-the-table.md`, subsection **T1b** ("The table holds a trained
> function — FPGA soft logic"), where it closes the LUTNet → HGQ-LUT line. It is the evidence that the newest
> LUT networks tabulate **one-input edge functions and sum them in ordinary adders**, and that per-element
> bit-width learning can stand in for connectivity search.

Abbreviations used in this file: **LUT** look-up table; **L-LUT** logical LUT, a learned multi-bit truth table
compiled onto FPGA LUTs; **LUT-X** an FPGA LUT primitive with X inputs; **LAT** LUT-aware training (the paper's
term for learned-table networks); **LAM** LUT-based arithmetic mapping (its term for tables of products);
**HGQ** High Granularity Quantization, the authors' earlier per-element quantizer framework (ref. [13]);
**da4ml** the authors' distributed-arithmetic compiler (ref. [15]); **DAIS** da4ml's intermediate
representation; **EBOPs** effective bit operations, HGQ's differentiable resource surrogate; **WRAP / SAT**
wrap-around / saturating overflow modes of a fixed-point quantizer; **NLA** NeuraLUT-Assemble; **KAN**
Kolmogorov–Arnold network; **JSC** jet substructure classification; **HLF / PLF** high-level / particle-level
features; **TGC** Thin Gap Chamber (ATLAS muon detector); **PID** particle identification; **CEPC** Circular
Electron Positron Collider; **II** initiation interval; **FF** flip-flop; **DSP** hard multiplier block;
**OOC** out-of-context synthesis; **pp** percentage points; **S3 / S3→S2** stage codes of
`QuantArchSurvey/TAXONOMY.md` §4 (S3: the multiply is not an arithmetic GEMM; S3→S2: the design leaves that
domain and hands an ordinary number back to arithmetic).

---

## Brief

**Motivation.** Learned-table networks (LUTNet, LogicNets, NLA) train two orders of magnitude slower than
ordinary networks (multi-input tables need wide MLP surrogates; learned connectivity needs scatter/gather),
need hand-set bit-widths, and have no flow for designs that also contain ordinary layers.

**Overview.** A **LUT-Dense** layer computes a_i = Σ_j L-LUT_ij(a_j): one learned function per input–output
pair, each with a **single** logical (multi-bit) input, summed by adders. Training approximates every table by
a one-hidden-layer MLP and runs all of them as one batched einsum. Every table's input and output get their
own learned fixed-point width (HGQ); width 0 deletes the edge. A LUT-cost surrogate (Eq. 5) steers widths.
After training, tables are enumerated; da4ml gains an L-LUT instruction and emits RTL with the adders,
bit-exact, alongside any conventional layers.

**Pros.** Iso-flow, iso-accuracy comparison against its own conventional baseline (HGQ); training 197× faster
than NLA; an honest audit of prior LUT-network evaluation. **Cons.** Arithmetic is back on the datapath (adder
trees; whole matmul layers in two of four tasks); no width distributions reported; no power.

**Where it applies.** Stage 3 T1b, at the seam with T1a in datapath shape.

---

## Conclusions

1. **The table holds one learned univariate function per edge.** "we choose to use exclusively 1-input
   L-LUTs (not to be confused with LUT primitives). Note that the number of inputs here refers to logical
   inputs, not bits. A single input is likely represented by multiple bits" — **verified** (Sec. III-A, p. 2).
   With L-LUT_ij(x) = w_ij·φ(x) + b_i/N the layer "fully recover[s] the functionality of the dense layer"
   (Eq. 3, **verified**): a table can hold a weight times an activation function. **Inferred:** each L-LUT is a
   learned generalisation of an FPGA constant-coefficient multiplier fused with the preceding activation.
2. **The sum is in adders, not in a table.** "we adopt summation as the reduction operation" (Sec. III-A);
   "summing over the quantized outputs of the MLPs, or equivalently, summing over the outputs of the L-LUTs in
   the hardware implementation" (Sec. IV-A); the da4ml front end emits "a series of L-LUT instructions with the
   corresponding truth tables ... along with the necessary quantization and addition/subtraction
   instructions" (Sec. IV-B) — all **verified**. Every LUT-Dense output is therefore an integer adder tree over
   up to N_in table outputs. Adder widths are not stated. Pipeline registers come from da4ml's heuristic
   pipelining plus Vivado global retiming (Sec. V-A, Fig. 1, **verified**).
3. **Connectivity is decided by quantization.** "there are only m × n possible mappings between m inputs and
   n outputs when using 1-input L-LUTs, we may realize all possible mappings simultaneously, and automatically
   prune away the unnecessary ones during training via quantization" (Sec. III-A); "pruning is automatically
   performed if either the input or output quantizer of an L-LUT is set to 0-bit" (Sec. III-B) — **verified**.
4. **Per-table width sets per-table cost, and the cost model is explicit.** For an m-bit-input, n-bit-output
   L-LUT on LUT-X primitives: 2^(m−X)·n LUTs when m ≥ Y, (m/Y)·2^(Y−X)·n when m < Y (Y = size of the split
   primitive) (Eq. 5); empirically exp(0.985·log(EBOPs)) ≈ #LUTs (Sec. IV-A) — **verified**. Inputs use WRAP
   quantizers (no comparators); outputs use SAT, resolved inside the table at compile time "resulting in no
   additional hardware overhead" (Sec. III-B, **verified**).
5. **Two of the four tasks keep whole arithmetic layers.** Muon tracking: Conv1D and Dense (matmul) feature
   extraction, LUT-Dense head (Fig. 3, Sec. V-E); LUT-Dense alone gave "significant accuracy degradation"
   because each input is binary and tables have one input. PID: one conventional conv layer projects 12-bit
   samples to 8 features, three LUT-Conv layers follow, and "an extra time-dependent lookup-table to weight the
   importance of the outputs at different time steps before the accumulation" feeds an accumulator over 150
   windows (Sec. V-F); Fig. 4 (right) draws a multiplier after that lookup and an output accumulator, and the
   design uses **1 DSP** — all **verified** (text and figure).
6. **Against KANELÉ the margin depends on HGQ-LUT's own correction.** At 76.0% on OpenML HGQ-LUT uses 1,293
   LUTs; KANELÉ reported 1,232, which HGQ-LUT corrects to 1,488 (Table II, **verified**). At 75.1% on CERNBox
   HGQ-LUT uses 3,391 against KANELÉ's 5,034 (corrected 5,318) — a clear win either way.
7. **It audits the field.** NLA and KANELÉ "used the test set for validation directly during training"; designs
   "skipped the required input clamping"; "unregistered outputs of the top module ... leading to ...
   over-optimistic Fmax estimations"; NLA's un-seeded shuffling put "∼80% of the samples used for test
   accuracy reporting" in training (Sec. V-C, **verified**). NLA was rerun with fixes; for KANELÉ only the LUT
   overhead was estimated (set equal to NLA's), "while keeping the potentially overestimated accuracies and
   Fmax values as-is" (**verified**).

---

## Method

**Layer** (Sec. III-A, Eq. 1, Algorithm 1). Input broadcast to (…, C_in, C_out, 1); q_in (WRAP, per-element
learned width); L_h hidden layers of per-edge MLPs as einsum (in practice one hidden layer, tanh); optional
batch normalization before q_out (SAT, per-element width); sum over C_in. LUT-Conv = im2col + LUT-Dense.

**Quantization** (Sec. III-B, IV-A). HGQ element-wise fixed-point quantizers on every L-LUT input and output;
widths trained with an EBOPs penalty weighted by beta, swept exponentially during one training run
(HLF JSC 5e−7 → 1e−3; PLF JSC and TGC 2e−8 → 3e−6) to trace an accuracy–LUT Pareto front (Sec. V-A).
Quantization-aware training from scratch; Adam, cosine annealing with restarts, 10% validation split.

**Compilation** (Sec. IV-B). Tables enumerated per L-LUT after training (all inputs through the MLP, then
q_out), batched by input width; about 100 ms for a 32×32 layer on a CPU. DAIS gets an `L-LUT` opcode with a
truth-table attribute; RTL in Verilog/VHDL; bit-exact emulation in the DAIS interpreter ("up to 64 bits
internally") and in GHDL/Verilator.

**Table lens.** Index: one input of m bits (m learned per element; 0 = pruned). Entries: 2^m. Output: n bits.
Placement: LUT6 soft logic, wider tables using F7/F8/F9 muxes (Sec. IV-A). Count: up to C_in × C_out per layer
(the HLF JSC model is two LUT-Dense layers with 20 and 5 outputs on 16 inputs, i.e. up to 320 + 100 tables).
The distribution of m and n is **not reported**.

## Key numbers, with their frame

Unless stated: xcvu13p-flga2577-2-e, Vivado 2025.1, OOC post-route, global retiming on, II = 1 (Sec. V-A).
Accuracy is test accuracy with model selection on a 10% validation split. Rows marked (a) are prior work
reproduced or corrected by the authors; other baselines are quoted from their papers.

| Setting | Task | Metric | Baseline | HGQ-LUT | Source |
|---|---|---|---|---|---|
| iso-accuracy, same flow | HLF JSC OpenML | acc / latency / LUT / FF / Fmax | HGQ: 76.9%, 20 cyc (36.3 ns), 10,182, 10,480, 551.6 MHz | **76.9%, 6 cyc (9.2 ns), 5,667, 2,434, 649.8 MHz**, 0 DSP | Table II |
| small end of the front | HLF JSC OpenML | acc / latency / LUT | — | 74.2%, 3.0 ns, 226 | Table II |
| vs KANELÉ, 76.0% | HLF JSC OpenML | latency / LUT | KANELÉ (a): 7.1 ns, 1,232 reported, 1,488 corrected | 6.4 ns, 1,293 | Table II |
| vs KANELÉ / NLA, ~75% | HLF JSC CERNBox | acc / latency / LUT | KANELÉ (a) 75.1%, 8.1 ns, 5,034 (5,318); NLA (a) 74.9%, 10.3 ns, 8,819 | 75.1%, 9.0 ns, 3,391 | Table II |
| training time per batch | HLF JSC, batch 16,600, RTX 4090 | ms | NLA 164; KANELÉ 112; HGQ 0.645 | 0.833 (197× vs NLA; **model sizes differ**) | Table I |
| hybrid, iso-resolution | TGC muon tracking | resolution / latency / LUT | HGQ: 1.90 mrad, 47.4 ns, 41,830 | 1.90 mrad, 30.8 ns, 30,612, 0 DSP | Table III |
| GNN, 64 particles × 16 features | PLF JSC | acc / latency / LUT | HGQ: 82.4%, 122.5 ns, 244,515; 80.7%, 45.0 ns, 53,546 | 81.0%, 28.7 ns, 39,765 | Table III |
| hybrid, LUT budget < 10k | CEPC PID, 12-bit input | resources | — | 6,813 LUT, **1 DSP**, 903 FF, 122.1 MHz, latency 154 / II 151 cyc | Sec. V-F |

## Fairness

- **Evidence level:** post-route OOC reports and software accuracy. No board run, no power.
- **Iso-flow against HGQ** (same authors, same device, same toolchain): the cleanest comparison in the paper.
- **Not iso-device against most LUT networks**: HGQ-LUT is on VU13P; quoted baselines (PolyLUT, NeuraLUT,
  AmigoLUT, LogicNets, TreeLUT) carry their own devices and were **not** corrected for the issues HGQ-LUT finds
  in NLA and KANELÉ.
- **The KANELÉ correction is an estimate** (LUT overhead copied from NLA; accuracy and Fmax left as reported).
- **Training time is not iso-model** — the paper says so ("the time per batch may not be directly comparable").
- **PID** also clamps its input outside the hardware ("not realized in the hardware implementation",
  Sec. V-F), the omission the paper criticises in others; here it is justified by the ADC's range.
- **Quote:** 76.9% at 5,667 LUTs / 9.2 ns versus HGQ's 10,182 / 36.3 ns (OpenML, VU13P). **Do not quote:**
  197× as a method speedup; "best Pareto frontier" over KANELÉ at the low-LUT end without the estimate caveat.

## Cost and requirements

- **Retraining:** quantization-aware training from scratch on a GPU; one beta sweep per task.
- **Toolchain:** HGQ + da4ml (open source, https://github.com/calad0i/HGQ2; not checked).
- **Accumulator / adder width:** not stated; set by da4ml from the fixed-point ranges (**inferred**).
- **Escape hatches:** ordinary matmul layers (muon feature extractor, PID projection), the PID time-weight
  multiply and accumulator, input clamping outside hardware in PID.

## Limitations and open questions

- One-input tables are weak on binary, high-dimensional inputs (muon) and too large on wide inputs (12-bit
  PID); both cases fall back to conventional layers (Secs. V-E, V-F).
- Width distributions per layer are not reported, so the table sizes behind each design are unknown.
- Eq. 5 uses a heuristic for small-table packing (Sec. IV-A); Vivado's real packing may differ.
- How much of the LUT count is tables versus adder trees is not broken down.

## Relation to other entries

- [`KANELE`](../KANELE/ANALYSIS.md) (FPGA'26) has the same datapath: one table per edge, adder tree per node.
  HGQ-LUT does not discuss the structural match; it credits DWN for summation as the reduction (Sec. III-A)
  and uses KANELÉ only as a baseline it corrects.
- [`NeuraLUT-Assemble`](../NeuraLUT-Assemble/ANALYSIS.md) (FCCM'25) is the training-time and accuracy
  baseline (multi-input tables, learned scatter/gather).
- [`SparseLUT`](../SparseLUT/ANALYSIS.md) (FCCM'25) searches connectivity at fixed fan-in in full precision;
  HGQ-LUT gets connectivity from 0-bit quantizers.
- [`LUT-LLM`](../LUT-LLM/ANALYSIS.md) is HGQ-LUT's example of "LUT-based arithmetic mapping (LAM)" —
  tables of products — as opposed to its own LAT. That pair of terms is the survey's T1a / T1b split.
- [`LogicNets`](../LogicNets/ANALYSIS.md), [`NeuraLUT`](../NeuraLUT/ANALYSIS.md), [`PolyLUT`](../PolyLUT/ANALYSIS.md),
  [`LUTNet`](../LUTNet/ANALYSIS.md): earlier members of the line (directories filed in parallel).

## Survey placement (stage 3 T1)

**Current row** (§T1b): HGQ-LUT, 2026, FCCM, **Q**, Path `S3`, Stage type `—`, "Element-wise fixed-point
quantizers and zero-bit pruning co-design the trained logic with its pipeline".

- **What is tabulated:** one trained univariate function per (input, output) edge; 1 logical input of m bits
  (learned, 2^m entries), n-bit output; trained as an MLP, then enumerated (Sec. IV-B); LUT6 soft logic.
- **Does arithmetic remain? Yes.** Adder trees at every output node (conclusion 2); whole matmul layers in the
  muon and PID designs; a multiply, an accumulator and 1 DSP in PID (conclusion 5). So `lut.md` question 2's
  claim that from LogicNets on "nothing returns to arithmetic" **fails for HGQ-LUT**.
- **Path: S3 or S3→S2?** *For S3→S2:* the datapath is a learned table feeding an ordinary integer reduction,
  which is the shape `lut.md` calls S3→S2 for LUTNet (popcount); the paper sells "hybrid architectures that
  mix LUT-based with conventional arithmetic blocks". *For S3:* in a pure LUT-Dense network there is no
  multiply anywhere, the sum is part of the operator, and the interface values were never non-analytic (test
  (a) is negative throughout), so nothing "returns". **My verdict:** under the rule as `lut.md` writes it, this
  is `S3→S2`, the same as LUTNet; if the owner prefers `S3`, the rule should say "no multiply" and LUTNet /
  Logic Shrinkage move back to `S3` too. Either way, LUTNet and HGQ-LUT must get the same answer. Proposed
  Stage type: `S3T1 · S2T2` (per-element learned mixed precision).
- **Q vs non-Q — agree with Q, on narrower grounds.** Swap the format for INT8: lost are the per-element
  widths, 0-bit pruning, the table-cost surrogate (Eq. 5) and the WRAP/SAT choice — the machinery that produces
  every resource and latency number. What survives: the einsum training speed-up and the compiler. The HGQ
  quantizer itself is inherited from ref. [13] (same authors), so the new Q content is its use on per-edge
  tables plus Eq. 5.
- **Right subsection?** Yes, T1b (the table holds a trained function). But in datapath shape it sits on the
  T1a / T1b seam: table read plus adder tree, as in LUT-GEMM, with one activation as the index and the weight
  folded into a learned table.
- **Correction to the T1 page:** KANELÉ is described as "the one record where what is tabulated is not a
  neuron". HGQ-LUT also tabulates per-edge functions, and LUTNet tabulates operators.

## Venue note check

Team note: `QuantArchSurvey/venues/FCCM/notes/hgq-lut.md` (reader Wei; "Human review completed ... 2026-09-30").

- Correct: 76.9% / 5,667 LUT / 9.2 ns vs 10,182 / 36.3 ns; 0.833 vs 164 ms; VU13P, Vivado 2025.1 OOC;
  muon 1.90 mrad, 30.8 vs 47.4 ns, 30,612 vs 41,830 LUT; WRAP inputs, SAT outputs; 12-bit PID input with
  clamping outside hardware; the Sec. V-C audit.
- **Error — "Granularity: Unspecified".** The paper states element-wise quantizers on each L-LUT's input and
  output ("fine-grained, element-wise heterogeneous quantization", abstract; Sec. III-B). Granularity is per
  element; what is unreported is the resulting width distribution.
- **Locator slip:** "Tables are generated only after training by exhaustive enumeration (Eq. 1; Algorithm 1)"
  — enumeration is described in Sec. IV-B; Eq. 1 and Algorithm 1 are the layer and its training.
- **Attribution:** "KANELÉ already tabulates one-dimensional functions and sums them" is a fair observation but
  it is the note's, not the paper's; HGQ-LUT credits DWN for summation and never compares structures.
- **Contested:** "summation completes the native operator, without establishing a separate S3→S2 path" — see
  Survey placement; the same argument would make LUTNet `S3`.
- **Omissions:** the KANELÉ correction is an estimate, and at 76.0% OpenML HGQ-LUT does not beat KANELÉ's
  reported LUT count; PID contains a multiplier, an accumulator and 1 DSP; quoted baselines are on other
  devices; no power; the paper's LAT vs LAM terms match the survey's T1b vs T1a.

## For the note

**§1 one line.** One-input learned tables per edge, summed by adder trees; per-element learned fixed-point
widths (0 bits = pruned edge) under a LUT-cost surrogate; einsum training 197× faster than NLA; da4ml compiles
mixed LUT/arithmetic RTL. OpenML JSC: 76.9% at 5,667 LUTs / 9.2 ns vs HGQ 10,182 / 36.3 ns.

| Axis | Proposed | Evidence |
|---|---|---|
| Level | `ALGO+SYS+ARCH` (agree with note) | training method, compiler IR, hybrid RTL |
| Q-oriented | `Q` | per-element widths and Eq. 5 produce the resource front; lost under INT8 |
| Data type | `FIXED` (per-element learned widths) `LUT` `MIXED`; `BINARY` muon input, 12-bit PID input | Secs. III-B, V-E, V-F |
| Stage | Path `S3→S2` (or `S3` if LUTNet is also `S3`); Stage type `S3T1 · S2T2` | adder trees + hybrid layers |

**§4 fairness.** Iso-flow, iso-accuracy vs HGQ (fair). Not iso-device vs quoted LUT networks; KANELÉ correction
estimated; training time not iso-model. Quote 76.9% @ 5,667 LUT / 9.2 ns; not 197×.

## Abstract (verbatim)

> Lookup-table (LUT) based neural networks can deliver ultra-low latency and excellent hardware efficiency on
> FPGAs by mapping arithmetic operations directly onto the logic primitives. However, state-of-the-art
> LUT-aware training (LAT) approaches remain difficult to use in practice: they are often orders of magnitude
> slower to train than conventional networks, require non-trivial manual tuning for hardware efficiency, and
> lack an end-to-end workflow. This work presents HGQ-LUT, a new LAT approach that achieves state-of-the-art
> hardware efficiency while accelerating training by over 100 times on modern GPUs. HGQ-LUT introduces
> LUT-Dense and LUT-Conv layers that are implemented with regular, accelerator-efficient tensor operations
> during training, which are then compiled into logic LUTs for hardware. By combining these layers with
> fine-grained, element-wise heterogeneous quantization (including zero-bit pruning) and a LUT-aware resource
> surrogate, HGQ-LUT enables the automatic exploration of accuracy-resource trade-offs without manual
> bit-width tuning. We further integrate HGQ-LUT into open-source toolchains, enabling unified design,
> compilation, and bit-exact verification of hybrid architectures that mix LUT-based with conventional
> arithmetic blocks. These features make LAT-based DNNs practical for real-world deployment, such as at the
> CERN Large Hadron Collider's experiments.

(Footnote marker after "HGQ-LUT" in the original, pointing to https://github.com/calad0i/HGQ2, omitted.)
