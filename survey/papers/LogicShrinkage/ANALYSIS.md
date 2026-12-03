# LogicShrinkage — paper notes

**Logic Shrinkage: Learned FPGA Netlist Sparsity for Efficient Neural Network Inference**
Erwei Wang, James J. Davis, Georgios-Ilias Stavrou, Peter Y. K. Cheung, George A. Constantinides
(Imperial College London); Mohamed S. Abdelfattah (Cornell University)
**FPGA '22** (2022 ACM/SIGDA International Symposium on Field-Programmable Gate Arrays), Feb 27–Mar 1
2022, virtual; "11 pages" ｜ DOI: **10.1145/3490422.3502360**
Publication info verified 2026-12-01 from the archived PDF itself (p. 1 ACM permission block and ACM
Reference Format: venue, dates, ISBN 978-1-4503-9149-8/22/02, DOI). The proceedings page range is not
printed. arXiv `comments`, verbatim: *"Accepted manuscript uploaded 04/12/21. DOA 22/11/21"*.
Archived here: **arXiv 2112.02346v2** (2 Jan 2022, latest; v1 of 4 Dec 2021 is the uploaded accepted
manuscript; v1 and v2 not compared; the team note links the unversioned abstract page) ｜ 11 pages.

Status: **analysis ready** ｜ Last updated: 2026-12-01
Tags: `lut-accelerator` `accelerator`
How far it was read: **everything.** §1–§6 line by line; Tables 1–4, Algorithm 1 and Figs. 1, 4–8
read from renders; Fig. 3 and Fig. 9 skimmed; references skimmed.

> Original: https://arxiv.org/abs/2112.02346v2
> The PDF is **not committed** (0.79 MB). Re-download: `curl -sSL -o 2112.02346v2.pdf https://arxiv.org/pdf/2112.02346v2`
> Extract text: `python3 extract.py` → `extracted/` (committed, greppable)
>
> **Why this paper is in the survey**: filed 2026-12-01 at the human's request while reading stage 3 T1
> of `QuantArchSurvey/survey/stage3/t1-into-the-table.md`, **§T1b**, where it is listed as LUTNet's
> successor (the fan-in of each LUT is learned).

Abbreviations used in this file: **LUT / K-LUT** look-up table with K one-bit inputs; **K'** a
LUT's fan-in after shrinkage; **θ** node (weight) sparsity from BNN pruning; **δ** LUT-input sparsity;
**BNN** binarised neural network; **NAS** neural architecture search; **XPA** Xilinx Power Analyzer;
**pp** percentage points; **T1a / T1b**, **S2 / S3** as in TAXONOMY.

---

## Brief
### 1. Motivation
LUTNet fixes K by hand (per network) and wires the extra LUT inputs at random; neither is a good
topology choice (abstract, §1).
### 2. Overview
Start from a trained LUTNet; score every LUT input by how much flipping it changes the LUT's
real-valued output; remove the least salient inputs by averaging truth-table entry pairs (a
matrix-vector product, GPU-friendly); retrain; repeat for three iterations. LUTs become smaller,
wires or constants, and Vivado optimises them away.
### 3. Pros and cons
**Pros**: per-LUT K learned; beats random input pruning by 1.50×; cheap to train (+8–19% per epoch).
**Cons**: only one conv layer is logic-expanded in CNV (and one on ImageNet); the headline pair is not
iso-node-sparsity; MNIST gets worse; energy is estimated.
### 4. Where it applies
Stage 3 §T1b lineage (LUTNet branch). Its contribution is connectivity; see the Q discussion below.

---

## Conclusions
1. **The table is LUTNet's learned Boolean function, with a learned fan-in.** Each LUT has 2^K
   real-valued parameters during training, binarised into the mask; shrinkage replaces each K-LUT by a
   K'_n-LUT, K'_n ≤ K, and "When K'_n = 0, LUT n can be removed entirely" — **verified** (§1, §3,
   Fig. 1).
2. **Salience and removal**: s_i = Σ|ĉ(d1,1,d2) − ĉ(d1,−1,d2)| (Eq. 3, §4.1); removal averages entry
   pairs (Eqs. 4–5), cast as c' = Uc with U_i = I ⊗ ½·1(2×2) ⊗ I (Eq. 6, §4.3); T = 3 iterations of P = 20
   epochs (§4.4, Alg. 1) — **verified**.
3. **Ordinary arithmetic remains**: the BNN output is y = φ(xᵀw) with "activation function
   φ : ℕ≥0 → {−1, 1}" (§1); Fig. 1 keeps Σ and the activation after the LUTs in all three panels;
   "compaction of the adder tree more than compensates for the marginal area penalty attributable to
   the K-LUTs" (§1); future work extends learning to "other components—accumulators, activation
   functions, etc." (§6) — **verified**. Non-expanded layers remain "standard BNN structures" (§2.1).
4. **After shrinkage the learned operators are a small part of the design.** Table 3 (K = 4, θ = 94%):
   post-synthesis operator LUTs fall 53,430 → 3,212 as δ goes 0 → 75% — **verified**. Against the whole
   design's 220,060 post-synthesis LUTs (Table 4), operators are about 1.5% — **inferred** (Table 3 was
   synthesised with hierarchy optimisation disabled).
5. **Headline 1.54× is iso-accuracy, not iso-θ**: LUTNet at θ = 91% (15.42%) vs shrunk at θ = 94%,
   δ = 75% (15.26%) — **verified** (Table 4). At equal θ = 94%, shrinking improves error 15.89 → 15.26%
   (Table 3), which is what allows the harder node pruning.
6. **K = 4 is the best starting point**, for the same LUT6 packing reason as LUTNet (§5.4.2) —
   **verified**.

## Method
Pretrained ReBNet → node pruning (θ) → logic expansion (LUTNet) → 50 epochs high-precision retraining
→ three shrinkage iterations of 20 epochs → 200 epochs binarised retraining (§5.3.1); ImageNet:
Bi-Real-18, 32 / 8 / 64 epochs (§5.3.2). RTX 3090 GPUs. Hardware: unchanged LUTNet flow (Keras layers,
C++ templates, Vivado), XCKU115 (XCVU9P for ImageNet), all at 200 MHz (§5.1–5.2). Logic-expanded
layers (Table 2, bold): LFC four FC layers; CNV the second Conv256; Bi-Real-18 the first conv of the
second ResBlk256.

## Key numbers, with their frame
Initial K = 4 unless stated; 200 MHz, identical throughput; baseline = LUTNet trained as in its paper.

| Setting | Model / dataset | Metric | Baseline | Result | Source |
|---|---|---|---|---|---|
| θ 91 → 94%, δ 75% | CNV / CIFAR-10 (1 layer) | post-impl. LUTs; error | LUTNet 291,349; 15.42% | **188,765 (1.54×)**; 15.26% | Table 4 |
| same | CNV / CIFAR-10 | est. power decrease | LUTNet | **1.31×** (K = 4); 1.14× K = 2; 1.44× K = 5 | Fig. 8; XPA vectorless, post-P&R |
| θ 30%, δ 75%, target layer only | Bi-Real-18 / ImageNet | post-synth. LUTs; error | LUTNet 1,840,666 (does not fit XCVU9P); 45.13% | **690,357 (2.67×)**; **46.60% (+1.47 pp)** | Table 4 |
| θ 95 → 98%, δ 75% | CNV / SVHN | post-synth / post-impl; error | LUTNet | 1.13× / 1.13×; 3.80 → 3.75% | Table 4 |
| θ 99.9 → 90.0%, δ 75% | LFC / MNIST | post-synth / post-impl; error | LUTNet | **0.98×** / 1.06×; 2.13 → 2.53% | Table 4 |
| ±0.3 pp of unpruned ReBNet, K = 2/4/5 | CNV / CIFAR-10 | post-impl. LUT decrease | best LUTNet | 1.34× / 1.54× / 1.76× | Fig. 6 |
| salience vs random, K = 4 | CNV / CIFAR-10 | area | random input pruning | 1.50× | Fig. 7 |
| training | MNIST / CIFAR-10 / SVHN / ImageNet | time per epoch | LUTNet | ≈1.0 / 1.08 / 1.15 / 1.19× | Fig. 9 |

## Fairness
Same network family, device, clock, flow and throughput as LUTNet: fair for CIFAR-10 area at matched
accuracy, but the pair differs in θ (disclosed in Table 4). "Complete" CNV designs contain one
LUT-based layer. ImageNet is one layer, post-synthesis, at worse accuracy. Energy is a vectorless
estimate. **Quote**: 1.54× (CIFAR-10, iso-accuracy, iso-throughput). **Do not quote**: the abstract's
"2.71× the area efficiency of an equally accurate, heavily pruned BNN" (no derivation in the body);
2.67× without "one layer, +1.47 pp".

## Cost and requirements
Everything LUTNet needs, plus four more retraining phases (+8–19% time per epoch). The U matrices take
"never exceed 10 s" to build (§4.3). Post-shrinkage masks keep 2^K parameters (redundant; removed by
Vivado). Accumulator and activation widths not stated; DSP use not reported.

## Limitations and open questions
- θ matters more than δ ("a 7 pp change in θ has a larger impact … than a change in δ more than 10×",
  §5.4.1); some shrunk designs are larger than their LUTNet start, which the paper blames on Vivado
  placement heuristics.
- In arXiv v2, the captions of Figs. 4 and 5 are swapped relative to the plotted content (Fig. 4 shows
  Pareto frontiers and a combined panel (d), Fig. 5 shows the raw points); the text's figure
  references follow the graphics only partly.
- "negligible slowdown" (abstract) vs up to 1.19× per epoch (Fig. 9).

## Relation to other entries
- [`LUTNet`](../LUTNet/ANALYSIS.md): the starting point, baseline and toolflow.
- [`SparseLUT`](../SparseLUT/ANALYSIS.md) (FCCM'25): prune-and-regrow connectivity for LUT networks —
  the same question, tagged `non-Q` in §T1b.
- [`LogicNets`](../LogicNets/ANALYSIS.md): cited as a fixed-topology tool (§2.1).
- Team repo: `QuantArchSurvey/venues/FPGA/README.md` (owner Wei).

## Survey placement (stage 3 T1)
Current row: §T1b, `Q`, `S3`, Stage type `—`. **Path**: the same evidence as LUTNet (Conclusion 3,
plus §6's "accumulators, activation functions" as future scope), so `S3→S2` if adopted for LUTNet.
**Q, recommended `non-Q`** (owner's call). *For Q*: the literal swap test collapses it (no binary
LUTNet, nothing to prune), and the team note argues that. *Against*: the contribution is connectivity
— every LUT input stays one bit, K is fan-in, not precision (the LUTNet note says so), the paper
frames itself as NAS-style pruning (§2.3), and TAXONOMY §6 "Compression is a different axis" applies.
**SparseLUT†, the same kind of contribution, is `non-Q`**; the two should match. Keep it in the §T1b
lineage, marked † like SparseLUT. Proposed Stage type: `S3T1`.

## Venue note check
`venues/FPGA/notes/logic-shrinkage.md`: numbers correct, including the disclosed θ 91 vs 94%.
Omissions: "complete CNV design" without saying only one layer is LUT-based; the MNIST loss (0.98×
post-synthesis, +0.40 pp); the unsupported 2.71×; §6's accumulators sentence (relevant to its Stage
argument); the Fig. 4/5 caption swap. Disputed: the Q argument ("INT8 MACs remove the specific
LUT-input pruning mechanism") reads like TAXONOMY misreading ① and is inconsistent with SparseLUT.

## For the note
**§1**: Learns each LUT's fan-in in a LUTNet by salience-ranked input pruning (entry-pair averaging,
GPU matrix-vector form) and retraining; shrunk LUTs collapse to wires or constants in synthesis.
CIFAR-10 CNV: 1.54× fewer LUTs than LUTNet at matched accuracy and throughput (one LUT layer; θ 91 vs
94%).
**Axes**: `ALGO+ARCH`; **`non-Q`** proposed (connectivity); `BINARY` `LUT` `MIXED`; `S3` (path
`S3→S2`), Stage type `S3T1` — owner's call.

## Abstract (verbatim)
> FPGA-specific DNN architectures using the native LUTs as independently trainable inference operators
> have been shown to achieve favorable area-accuracy and energy-accuracy tradeoffs. The first work in
> this area, LUTNet, exhibited state-of-the-art performance for standard DNN benchmarks. In this paper,
> we propose the learned optimization of such LUT-based topologies, resulting in higher-efficiency
> designs than via the direct use of off-the-shelf, hand-designed networks. Existing implementations
> of this class of architecture require the manual specification of the number of inputs per LUT, K.
> Choosing appropriate K a priori is challenging, and doing so at even high granularity, e.g. per
> layer, is a time-consuming and error-prone process that leaves FPGAs' spatial flexibility
> underexploited. Furthermore, prior works see LUT inputs connected randomly, which does not guarantee
> a good choice of network topology. To address these issues, we propose logic shrinkage, a
> fine-grained netlist pruning methodology enabling K to be automatically learned for every LUT in a
> neural network targeted for FPGA inference. By removing LUT inputs determined to be of low
> importance, our method increases the efficiency of the resultant accelerators. Our GPU-friendly
> solution to LUT input removal is capable of processing large topologies during their training with
> negligible slowdown. With logic shrinkage, we better the area and energy efficiency of the
> best-performing LUTNet implementation of the CNV network classifying CIFAR-10 by 1.54× and 1.31×,
> respectively, while matching its accuracy. This implementation also reaches 2.71× the area
> efficiency of an equally accurate, heavily pruned BNN. On ImageNet with the Bi-Real Net
> architecture, employment of logic shrinkage results in a post-synthesis area reduction of 2.67× vs
> LUTNet, allowing for implementation that was previously impossible on today's largest FPGAs.
