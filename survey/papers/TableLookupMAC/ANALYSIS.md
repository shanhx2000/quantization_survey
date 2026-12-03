# TableLookupMAC — paper notes

**Table-Lookup MAC: Scalable Processing of Quantised Neural Networks in FPGA Soft Logic**
Daniel Gerlinghoff, Benjamin Chen Ming Choong, Rick Siow Mong Goh (Institute of High Performance
Computing, A\*STAR, Singapore); Weng-Fai Wong (National University of Singapore); Tao Luo (Institute of
High Performance Computing, A\*STAR; corresponding author)
**FPGA 2024** (FPGA '24, 2024 ACM/SIGDA International Symposium on Field Programmable Gate Arrays,
March 3–5, 2024, Monterey, CA, USA), ACM, 11 pages (proceedings page range not printed) ｜ DOI:
**10.1145/3626202.3637576**
Publication info verified 2026-12-01 from the archived PDF itself: page 1 prints "FPGA '24, March 3–5,
2024, Monterey, CA, USA", "ACM ISBN 979-8-4007-0418-5/24/03" and the DOI, and the ACM Reference Format
line gives "11 pages". The arXiv record's DOI field carries the same DOI; its `comments` field is empty
(export.arxiv.org API, read 2026-12-01).
Archived here: **arXiv 2403.11414v1** (18 Mar 2024), the only arXiv version (API `updated` = `published`)
and the version the venue note links (`abs/2403.11414v1`). It carries the ACM copyright block and the
FPGA '24 running heads, so it appears to be the camera-ready layout; it was **not compared** with the
ACM Digital Library copy ｜ 11 pages.

Status: **analysis ready** ｜ Last updated: 2026-12-01
Tags: `LUT-GEMM` `FPGA soft logic` `bit-serial` `weight-group sharing` `place and route` `INT2/3/4` `post-implementation`
How far it was read: **everything.** All prose (Secs. 1–7) read line by line, including Eqs. 1–6 and
Algorithm 1. Figs. 2–3 (PE dataflow and hardware) from the text layer; Figs. 5, 6, 8, 9 and Table 1 read
from 130-dpi page renders (their numbers are bitmaps or garbled in the text layer). Fig. 1 and Fig. 4
(flow diagrams) and Fig. 7 (area–accuracy scatter) **skimmed**. Sec. 2 (related work) read for what
it says about BRAMAC, LUTNet and LogicNets only.

> Original: https://arxiv.org/abs/2403.11414v1
> The PDF is **not committed** (2.0 MB). Re-download: `curl -sSL -o 2403.11414v1.pdf https://arxiv.org/pdf/2403.11414v1`
> Extract text: `python3 extract.py` → `extracted/` (committed, greppable)
>
> **Why this paper is in the survey**: filed 2026-12-01 at the human's request while reading stage 3 T1
> of `QuantArchSurvey/survey/stage3/t1-into-the-table.md`, subsection **§T1a** ("The table holds
> products"), where it is a row (FPGA venue, owner Wei). It is also the record that "tests the seam"
> between §T1a and §T1b (§T1c there, and `QuantArchSurvey/survey/lut.md`): an FPGA soft-logic design
> whose tables hold exact, analytically derived sums rather than a trained function.

Abbreviations used in this file: **TLMAC** Table-Lookup Multiply-Accumulate (the paper's framework);
**MAC** multiply-accumulate; **LUT** look-up table; **LUT-6** the six-input, one-output LUT primitive of
AMD/Xilinx UltraScale+ logic; **LUT array** `N_lut` LUT-6s sharing their six inputs, one per output bit;
**PE** processing element (here: one per convolution layer); **G** activations per lookup (= kernel
width `D_k` = 3); **B_w / B_a / B_p / B_l** weight / activation / accumulator / LUT-array output
bitwidths; **N_clus** weight groups selectable inside one LUT array (`2^(6−G)`); **N_arr** LUT arrays in a
PE; **N_uwg** unique weight groups in a layer; **D_p / D_s** parallel outputs / sequential steps of a
PE; **N2UQ** Nonuniform-to-Uniform Quantisation (CVPR'22, the quantizer whose checkpoints are used);
**BN** batch normalisation; **SLR** super logic region (one die of a multi-die FPGA); **HLS**
high-level synthesis; **μ** the number of operands whose bits form one table index (the manuscript's
`v`; here `μ = G = 3`).

---

## Brief

### 1. Motivation

LUT-based neural networks (LUTNet, Logic Shrinkage, LogicNets, PolyLUT) unroll the network into
logic, so only small or binary networks fit, and binary ImageNet models lose accuracy. A direct
bit-parallel table for a MAC over `G` activations of `B_a` bits needs `2^(G·B_a−6) · B_p` LUT-6s
(Eq. 2), "over 200 million LUTs" for ResNet-18's convolutions (Sec. 3.1.1).

### 2. Overview

Feed activations **one bit plane at a time** (LSB first), so a LUT-6 only sees `G ≤ 6` activation bits;
the table holds, for a fixed **weight group** (one 3-weight row of a 3 × 3 kernel), the sum of the
weights selected by the bit pattern. A LUT array of `B_w + log2(G)` LUT-6s outputs that sum; its three
spare inputs select one of `N_clus = 8` weight groups stored in it. A PE (one per layer) holds a pool of
`N_arr` arrays fed by the same activation bits, a step-indexed ROM choosing each array's group, MUX
"switches" routing array outputs to `D_p = 192` accumulators, and shift-add accumulators. Weights become
LUT initialisation bits in the bitstream. A compiler clusters steps that share weight groups (spectral
clustering) to minimise `N_arr`, then swaps groups between arrays (simulated annealing) to minimise
pool-to-switch wires.

### 3. Pros and cons

**Pros**

- Exact: the tables hold arithmetic sums of the trained quantized weights, so a stock N2UQ checkpoint
  runs unchanged; no LUT-aware training.
- Large models fit: all eight ResNet-18 basic blocks at 2 and 3 bits on one XCVU13P at 200 MHz.
- Exploits low-bit weight redundancy: unique weight groups are often under 5% of a layer's parameters.

**Cons**

- **No speed result at all**: no latency, throughput or comparison with a DSP/MAC accelerator.
- Routing, not logic, is the limit: the 4-bit network places but block 8 fails to route.
- The time-multiplexing barely works: 1.01 / 1.30 / 1.86 weight groups per array out of 8.
- Weights are frozen into the bitstream; changing them means re-running place and route and synthesis.

### 4. Where it applies

Stage 3 §T1a: an analytic product table reached from bit splitting, fixed at compile time and shared by
every output that uses the same weight group. The FPGA counterpart of a **shared** table, not a
per-PE one (see [Survey placement](#survey-placement-stage-3-t1)).

---

## Conclusions

1. **The table is built offline, by the TLMAC compiler and FPGA synthesis, once per model.** "the
   weights are incorporated in the LUT initialisations during the compilation process and synthesised
   into the FPGA's bitstream" (Sec. 4, **verified**); "Based on that [the place-and-route assignment], the
   64-bit LUT initialisation values are derived and included into the synthesis, which embeds the model
   weights into the FPGA bitstream" (Sec. 5, **verified**). Content: for weight group
   `W = {w_0 … w_{G−1}}`, the entry at activation-bit pattern `(a_0^b … a_{G−1}^b)` is
   `Σ_g a_g^b · w_g` (Eq. 3's inner sum, **verified**), i.e. `2^G = 8` sums per group for `G = 3`; a LUT-6
   holds one output bit of those sums for `N_clus = 2^(6−G) = 8` groups (Eq. 5) = 64 entries; a LUT array
   has `N_lut = B_w + log2(G)` LUT-6s (Eq. 4), which for `G = 3` must round up to `B_w + 2` = 4 / 5 / 6
   bits at 2 / 3 / 4-bit weights (**inferred**: the paper writes `log2(G)` without saying how a
   non-integer is rounded). Nothing is generated at run time; only the select index `s` (from a
   step-addressed ROM) and the MUX settings change per step (Sec. 4).

2. **One table is read by several outputs: weight-group sharing across output channels and kernel rows
   within a step, and across input channels over time.** The PE produces `D_p = 64 · D_k = 192` partial
   sums per step, "all kernel rows spanning 64 output channels, based on the same set of D_k input
   values" (Sec. 3.2, **verified**); all arrays share the input signals ("with the inputs signals shared
   among them", Sec. 3.2, **verified**); each output's MUX "is linked to a specific subset of LUTs, rather
   than all N_arr of them" (Sec. 4, **verified**); weight groups shared by the steps of a cluster "only
   need to be stored once within their cluster" and "N_arr … is determined by the cluster with the
   maximum number of unique weight groups across all steps within this cluster" (Sec. 5.1,
   **verified**). At 2 bits a layer has at most `4^3 = 64` unique weight groups (Fig. 5's dashed line)
   and `N_arr` is about the same (logic density 1.01, Sec. 6.2.1), against 192 outputs per step, so in
   each step an active array feeds **on average at least 3 accumulators** (**inferred** from Fig. 5,
   Sec. 3.2 and Sec. 5.1; the paper never reports readers per table). Over the `D_s = D_i · D_o / 64`
   steps the same array serves whichever outputs use its group; for the last 2-bit layers this needs
   "almost complete connectivity between pool and switches" (Sec. 6.2.2, **verified**), i.e. an array
   wired to nearly all 192 switches. At 3 and 4 bits, `N_uwg` per layer approaches 512 and 4096 (Fig. 5),
   so within-step sharing is lower; **not reported**. There is **no sharing across PEs**: "Each layer is
   processed by its dedicated PE" (Sec. 3, **verified**).

3. **The datapath relies on activation bits having binary place values.** Eq. 3 decomposes
   `p = Σ_b 2^b (a_0^b w_0 + … + a_{G−1}^b w_{G−1})` with `a_g^b ∈ {0, 1}` the binary digits of `a_g`
   (**verified**), and Sec. 4: "The MUX output is shifted to the left b times to match the power-of-two
   scaling of the currently selected input bit. The result is added to the existing high-resolution
   partial sum stored in the accumulator" (**verified**); planes enter "beginning with the LSB". The same
   table serves every plane **only because** each plane's weight `2^b` is applied outside the table. There
   is no negative-MSB term, so the activations must be unsigned (**inferred**; the paper does not state
   signedness). The weights, by contrast, need no place value: any value can be baked into the INIT bits.

4. **With arbitrary k-bit activation codes (no place value) the bit-plane trick breaks; what would have
   to change (all inferred, from Eqs. 2–5).** `Σ_b 2^b Σ_g code_g^b w_g = Σ_g code_g · w_g`, which equals
   `Σ_g f(code_g) · w_g` only if `f(c)` is the binary value of `c`. Three ways out:
   (a) **Codes that are binary-coded with arbitrary plane scales** (`f(c) = α_0 + Σ_b α_b c^b`, e.g.
   BCQ-style): keep the tables, replace "shift by `b`" with "multiply by `α_b`" (a shift only if `α_b` are
   powers of two), and fold `α_0 · Σ_g w_g` into the bias. If the `α_b` are compile-time constants, the
   plane index can instead become a LUT input that selects plane-specific tables `α_b Σ_g a_g^b w_g`,
   paid for with select bits (`log2 B_a` of the `6 − G` spare inputs, so `N_clus` drops from 8 to 2 at
   `B_a = 4`).
   (b) **Fully arbitrary codes** (a non-linear codebook): index the table with the **whole** code of each
   activation, entries `Σ_g f(c_g) w_g`; by Eq. 2 the cost is `2^(G·k−6)` LUT-6s per output bit, so only
   `G · k ≤ 6` fits one LUT-6 (k = 2 → G = 3 with no spare select bits; k = 3 → G = 2; k = 6 → G = 1). No
   shifter, one cycle per lookup, but weight-group time-multiplexing disappears and `G` shrinks, so
   `N_arr` and the adder count grow.
   (c) **Decode first**: if the code levels lie on a uniform grid, a small decoder turns each code into its
   binary integer and the datapath is unchanged (this is the N2UQ case: its learned thresholds are
   non-uniform but its output levels are uniform, Sec. 6.1, which is why TLMAC can use it).

5. **Area results are post-implementation and strong; there is no speed result.** For ResNet-18's sixth
   basic block, post-implementation LUTs are 54,716 / 110,391 / 186,435 at 2 / 3 / 4 bits against
   665,720 for Logic Shrinkage (12.2× / 6.0× / 3.6× fewer); LUTNet's 1,840,666 post-synthesis LUTs do not
   fit the device (Table 1, **verified**). All eight basic blocks at 3 bits use 706.1k LUTs and route at
   200 MHz; the 4-bit network (1,166.8k LUTs) places, but "block 8 presented a challenge, with four regions
   experiencing routing congestion of level 5 that Vivado could not resolve" (Sec. 6.3.2, Fig. 8,
   **verified**). No latency or throughput is reported anywhere (**verified** by full read).

6. **Accuracy is inherited, not measured.** "TLMAC … maps pre-trained model parameters onto the LUTs,
   guaranteeing equivalence between FPGA and software computations. Consequently, the accuracy reported
   below is consistent with the original quantisation papers" (Sec. 6, **verified**); Table 1's TLMAC
   accuracies carry footnote "Accuracy as reported in [20]" (N2UQ).

7. **Internal inconsistencies, recorded.** The conclusion claims "full-precision accuracy on ImageNet of
   71.8%" while Table 1 gives 71.94% for the 3-bit model. Sec. 5.2 claims "a routing reduction of up to
   50%"; Sec. 6.2.2 says "A high degree of reduction down to less than 50% is achieved", and Fig. 6's
   4-bit curves end near 40% remaining connections.

---

## Method

**Model side (inherited).** ResNet-18 quantized with N2UQ at W2A2, W3A3 and W4A4; "batch
normalisation, quantisation and activation functions remain in floating-point precision. Furthermore,
the first and last layers are maintained at full precision" (Sec. 6.1, **verified**). On the FPGA the
floating-point layers run on DSPs through HLS (12 DSP slices per block, Sec. 6.2.3); "the first
convolution and the fully connected layer are offloaded to the host PC" (Sec. 6.1). No retraining;
scale granularity is N2UQ's and is not restated.

**Lookup MAC (Sec. 3.1).** Bit-parallel tables are rejected by Eq. 2. Hybrid bit-serial: one bit plane
of the `G` activations per cycle, `G ≤ 6`; a LUT array of `N_lut = B_w + log2(G)` LUT-6s produces the
`B_l`-bit weighted sum; the `6 − G` spare inputs select one of `N_clus = 2^(6−G)` weight groups (Eq. 5);
a `B_p`-bit adder accumulates across planes. `B_p` is "determined by the heuristics of partial sums
during training" and not given per layer.

**Convolution mapping (Sec. 3.2).** Weight group = one kernel row (`G = D_k = 3`); `D_p = 64 · D_k`
parallel outputs (three output rows × 64 output channels) from one `1 × D_k` input window; sequential
dimension `D_s = D_i · D_o / 64`; the input-channel dimension cannot be parallelised inside one PE
because it would need more LUT inputs. Two of the three output rows are buffered in a partial-sum memory
outside the PE.

**PE hardware (Sec. 4, Fig. 3).** LUT pool (`N_arr` arrays, shared inputs, select `s` from a step-indexed
read-only mapping memory, held in a BRAM, Sec. 5.1); switches (one MUX per output, each wired to a
subset of arrays, selection per step from a ROM); accumulators (`B_p`-bit registers, loaded from and
stored to a block memory; each adds the MUX output shifted left by `b`). Layers are dataflow-connected
by FIFOs; control loops in HLS, PEs in SystemVerilog.

**Compiler (Sec. 5).** (1) Extract the `N_uwg` unique weight groups; build a binary step-by-group
assignment matrix `C`; spectral clustering (Cluster-QR label assignment) of the `D_s` steps into
`N_clus` clusters, so that steps sharing groups share a select index. (2) Simulated annealing (> 10^5
iterations, decay `α` = 1.4) swaps groups of the same cluster between arrays to minimise the number of
pool-to-switch routes `R` (Eq. 6). (3) Derive the 64-bit INIT strings and static wiring; Vivado
synthesis and implementation (default strategies), XCVU13P at 200 MHz; power by Vivado estimation.

## Key numbers, with their frame

Platform: AMD Xilinx Virtex UltraScale+ XCVU13P, Vivado default strategies, 200 MHz target.
Model: ImageNet ResNet-18 with N2UQ weights and activations at the stated width; first conv and FC on
the host. Resources are post-synthesis or post-implementation as labelled; power is **Vivado
estimation**, not measured.

| Setting | Model / block | Metric | Baseline | Result | Source |
|---|---|---|---|---|---|
| One block, W2A2 / W3A3 / W4A4 | ResNet-18 sixth basic block (256 channels) | post-impl. LUTs | Logic Shrinkage (binary) 665,720 | 54,716 / 110,391 / 186,435 → **12.2× / 6.0× / 3.6× fewer** | Table 1 |
| Same | same | post-synth. LUTs | Logic Shrinkage 690,357; LUTNet 1,840,666 (does not fit) | 54,973 / 112,000 / 187,908 | Table 1 |
| Same | same | BRAM; power (dyn. / static) | baseline power not reported | 79.5 / 97.0 / 103.5 BRAM; 0.6 / 1.0 / 3.1 W dynamic, 3.0 W static | Table 1 |
| Same | ImageNet top-1, **inherited from N2UQ** | % | Logic Shrinkage 53.40%, LUTNet 54.87% (binary) | 69.42 / 71.94 / 72.88% | Table 1 (footnote a) |
| All eight basic blocks, 2 / 3 / 4 bits | ResNet-18 | post-impl. LUTs; FFs; BRAM | — | 376.8k / 706.1k / 1,166.8k LUTs; 203.6k / 253.7k / 302.1k FFs; 785.5 / 978.0 / 1,018.5 BRAM | Fig. 8 |
| Same | ResNet-18 | Vivado power, static + dynamic | — | 3.0 + 5.8 / 3.2 + 9.2 / 3.7 + 27.9 W | Fig. 8 |
| Same | ResNet-18 | routing | — | 2 and 3 bits route at 200 MHz; 4 bits: block 8 fails routing (four regions, congestion level 5) | Sec. 6.3, Fig. 9 |
| Logic density | ResNet-18 3×3 layers | unique weight groups per LUT array (max 8) | — | 1.01 / 1.30 / 1.86 at 2 / 3 / 4 bits | Sec. 6.2.1 |
| Clustering | same | LUT reduction | no clustering | up to 23% (3-bit), 46% (4-bit) | Sec. 6.2.1 |
| Annealing | same | pool-to-switch routes | random placement | "up to 50%" fewer (Sec. 5.2); Fig. 6 curves reach ~40–55% remaining except the last 2-bit layers (~100%) | Sec. 5.2, Fig. 6 |
| Weight redundancy | quantized ResNet-18 | unique groups / layer parameters | — | "often fewer than 5%" | Sec. 6.1.1, Fig. 5 |

## Fairness

- **Evidence level: post-place-and-route resources and timing; Vivado-estimated power.** No board run.
- **Same block, different models.** The LUT comparison is like-for-like in workload (the same ResNet-18
  block, post-implementation LUTs), but TLMAC runs multi-bit N2UQ models and the baselines run their own
  binary models; the accuracy gap belongs to the quantizers, not to TLMAC.
- **No speed comparison.** TLMAC takes `B_a` cycles per step and the paper reports no latency or
  throughput, against LUT networks that compute a layer in one pass. The claim "TLMAC outperforms
  previous works on all metrics" (Sec. 6.2.3) rests on area and on power **inferred** from the
  area–power correlation, since the baselines report no ImageNet power.
- **Only LUT-network baselines**; no comparison with a DSP or BRAM-based accelerator on the same device.
- **Quote:** 6.0× fewer LUTs than Logic Shrinkage for the 3-bit block (post-implementation); all eight 3-bit
  blocks in 706.1k LUTs at 200 MHz. **Do not quote** the accuracy gap as a TLMAC result.

## Cost and requirements

- **Weights in the bitstream.** Any weight change means re-running clustering, annealing, synthesis and
  implementation; the compile time of the annealer (> 10^5 iterations per layer) and of Vivado is not
  reported.
- **One PE per layer** (dataflow), so the whole network's unique weight groups must fit in LUTs at once.
- **Escape hatches:** BN, quantisation functions, activations and skip connections in floating point on
  DSPs (FP format and width not stated); first conv and FC on the host.
- **Accumulator bitwidth `B_p`:** set from training statistics, value not given (Sec. 3.1).
- **Table cost:** 64 INIT bits per LUT-6, `B_w + 2` LUT-6s per array, `N_arr` arrays per layer (Fig. 5
  bars); plus mapping ROMs/BRAMs and the switch MUXes, which the block-level LUT totals of Table 1
  presumably include (**inferred**; no breakdown is given).

## Limitations and open questions

- Readers per LUT array per step are never reported; the sharing degree in item 2 of the Conclusions is
  an inference from Fig. 5 and the PE dimensions.
- How `log2(3)` is rounded in Eq. 4 is not stated (4 / 5 / 6-bit arrays assumed).
- Activation signedness is not stated; the datapath has no negative-MSB correction.
- The paper concedes the routing limit: "The routing demands, however, are exceeding the limits of what
  today's FPGAs can handle" (Sec. 6.3.2).
- No end-to-end latency, throughput or energy per image.

## Relation to other entries

- [`LUTNet`](../LUTNet/ANALYSIS.md) and [`LogicShrinkage`](../LogicShrinkage/ANALYSIS.md): the two
  baselines (binary networks with learned K-input functions, §T1b); TLMAC differs in that its tables are
  analytic sums of fixed quantized weights, not trained functions.
- [`LogicNets`](../LogicNets/ANALYSIS.md), [`PolyLUT`](../PolyLUT/ANALYSIS.md),
  [`NeuraLUT`](../NeuraLUT/ANALYSIS.md): §T1b, whole neurons enumerated into truth tables; cited by TLMAC
  as limited to small problems.
- [`BRAMAC`](../BRAMAC/ANALYSIS.md) and [`M4BRAM`](../M4BRAM/ANALYSIS.md): the same orientation
  (activation bits index sums of weights), but their table is rebuilt per MAC2 at run time, holds μ = 2
  sums and serves one lane; TLMAC's is fixed at compile time, μ = 3, and shared by every output that
  uses the group. TLMAC cites BRAMAC in Sec. 2.1.
- [`LUTTensorCore`](../LUTTensorCore/ANALYSIS.md), [`TransitiveArray`](../TransitiveArray/ANALYSIS.md),
  [`Omni-LUT`](../Omni-LUT/ANALYSIS.md): tables of activation sums indexed by weight bits and shared
  across columns; TLMAC shares tables of weight sums across outputs with the same weight group.
- [`ViM-Q`](../ViM-Q/ANALYSIS.md): another FPGA table with fan-out to many output lanes, built at run
  time instead.
- N2UQ (the quantizer, ref. [20]) is not filed.

## Survey placement (stage 3 T1)

**Current row** in `QuantArchSurvey/survey/stage3/t1-into-the-table.md` §T1a: Q? **Q**, Path
**`S2→S3`**, Stage type **`S2T5 · S3T1`**, mechanism "Activation bit-plane decomposition bounds LUT
fan-in; shifted weighted-sum table outputs reconstruct the multi-bit result (Sec. 3.1, Eqs. 3–5)".

**Table lens.** Holds `Σ_g a_g^b w_g` for all 8 bit patterns of 3 activations, for up to 8 weight groups
per LUT array (64 entries per LUT-6, `B_w + 2` bits wide). Computed **at compile time** (analytic
precompute, embedded by synthesis). Indexed by one bit plane of `G = 3` activations (μ = 3) plus 3
select bits. Lives in LUT-6 soft logic. Remaining arithmetic: one `B_p`-bit shift-add accumulator per
output, plus the floating-point layers on DSPs.

**Subsection: §T1a is right.** *For:* the entries are exact arithmetic sums of the operands, nothing
trained (Sec. 6: "guaranteeing equivalence between FPGA and software computations"); it is bit splitting
(`T5`) pushed to a lookup, the `S2→S3` path. *Against:* it lives in the §T1b substrate (LUT-6 INIT bits,
synthesis) and its baselines are §T1b papers, which is why `lut.md` first filed it there. The TAXONOMY
test that separates the halves, "who computed the table", answers §T1a.

**Q vs non-Q: Q.** Swap test at INT8: each array would need `8 + 2` LUTs and the number of unique
3-weight groups (up to `256^3`) would end the sharing the whole design depends on (Sec. 6.1.1); 8 bit
planes would also double the cycles over 4-bit.

**Class 1 vs class 2: closer to class 1 than the T1 guidelines say.** §2.3 of the T1 page lists it as
class 2 ("tables compiled into the LUTs next to each accumulation"). The paper's tables are **not** one
per accumulator: each unique weight group's table is stored once per cluster and its output is switched
to every accumulator that needs it, through MUXes whose wiring is the design's bottleneck (Sec. 5.2; the
4-bit network fails on routing congestion, Sec. 6.3.2). That is the class-1 signature (shared table,
one MUX per reader, routing-limited), with two differences: the table is static (never rebroadcast),
and what fans out is each array's `B_l`-bit output, not the table contents. Suggested wording: "a
compile-time shared table whose fan-out, not its size, limits the design".

**For the §2.5 "check" cell:** index = one activation bit plane × 3 activations (+ 3 select bits);
entries = 8 per weight group, 64 per LUT-6; built at synthesis; exact.

**`lut.md` wording.** Its row says "**Analytic** MAC tables shared across weight groups". More precisely,
one LUT array is time-shared by up to 8 weight groups (`N_clus`), and each group's table is shared by
all outputs that use that group.

## Venue note check

`QuantArchSurvey/venues/FPGA/notes/tlmac.md` (reader Wei, 2026-09-25). Numbers and section references
check out. To fix or add:

- **Omission (matters for T1):** a LUT array's output is routed to **several** accumulators; weight
  groups that repeat across output channels and kernel rows are stored once and read by all of them
  (Secs. 3.2, 4, 5.1). The note's "switches connecting lookup results to parallel output accumulators"
  does not say that one result feeds many accumulators.
- **Omission:** the place-value dependence: activations are fed as binary bit planes and each plane's
  result is shifted by `b` (Eq. 3, Sec. 4); this works because N2UQ's output levels are uniform.
- **Omission:** the achieved time-multiplexing is low: 1.01 / 1.30 / 1.86 weight groups per array of a
  possible 8 (Sec. 6.2.1).
- **Omission:** BRAM use (79.5–103.5 per block, 785–1,019 for all eight blocks; Table 1, Fig. 8) for the
  mapping memories and partial-sum buffers, and one PE per layer.
- **Omission:** the paper's inconsistencies (71.8% in the conclusion vs 71.94% in Table 1; "up to 50%"
  vs "down to less than 50%" routing reduction).
- **Style:** the Stage-type paragraph ends "**Evidence status:** 已核对既有正文笔记" — Chinese inside an
  English note.
- **Imprecise, Data type:** `INT5` `INT6` label LUT-array sums (4 / 5 / 6 bits at 2 / 3 / 4-bit weights,
  the note says so), not operands; the operand types are only `INT2` `INT3` `INT4` plus `FP`.

## Abstract (verbatim)

> Recent advancements in neural network quantisation have yielded remarkable outcomes, with three-bit
> networks reaching state-of-the-art full-precision accuracy in complex tasks. These achievements
> present valuable opportunities for accelerating neural networks by computing in reduced precision.
> Implementing it on FPGAs can take advantage of bit-level reconfigurability, which is not available on
> conventional CPUs and GPUs. Simultaneously, the high data intensity of neural network processing has
> inspired computing-in-memory paradigms, including on FPGA platforms. By programming the effects of
> trained model weights as lookup operations in soft logic, the transfer of weight data from memory
> units can be avoided, alleviating the memory bottleneck. However, previous methods face poor
> scalability – the high logic utilisation limiting them to small networks/sub-networks of binary models
> with low accuracy. In this paper, we introduce Table Lookup Multiply-Accumulate (TLMAC) as a framework
> to compile and optimise quantised neural networks for scalable lookup-based processing. TLMAC clusters
> and maps unique groups of weights to lookup-based processing elements, enabling highly parallel
> computation while taking advantage of parameter redundancy. Further place and route algorithms are
> proposed to reduce LUT utilisation and routing congestion. We demonstrate that TLMAC significantly
> improves the scalability of previous related works. Our efficient logic mapping and high degree of
> reuse enables entire ImageNet-scale quantised models with full-precision accuracy to be implemented
> using lookup-based computing on one commercially available FPGA.
