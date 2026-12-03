# LUTNet — paper notes

**LUTNet: Rethinking Inference in FPGA Soft Logic**
Erwei Wang, James J. Davis, Peter Y. K. Cheung, George A. Constantinides (Department of Electrical and
Electronic Engineering, Imperial College London)
**FCCM 2019** (2019 IEEE 27th Annual International Symposium on Field-Programmable Custom Computing
Machines), pp. 26–34 ｜ DOI: **not established**
Publication info checked 2026-12-01. The archived arXiv PDF prints no venue, pages or DOI. arXiv
`comments`, verbatim: *"Accepted manuscript uploaded 01/04/19. DOA 03/03/19"* (DOA = date of
acceptance). Venue name and **pp. 26–34 are second-hand**, from reference [7] of the archived
[`LogicNets`](../LogicNets/ANALYSIS.md) paper (arXiv v1, p. 7). The team note
(`QuantArchSurvey/venues/FCCM/notes/lutnet.md`) gives no DOI or pages; the DOI was not looked up.
Archived here: **arXiv 1904.00938v1** (1 April 2019; only version; accepted manuscript, not compared
with the IEEE version; the team note cites the same v1) ｜ 9 pages (8 text + 1 references).

Status: **analysis ready** ｜ Last updated: 2026-12-01
Tags: `lut-accelerator` `accelerator`
How far it was read: **everything.** §I–§VII line by line; Table I and Figs. 1, 4–8 from 100–200-dpi
renders (bar annotations are not in the text layer). Fig. 3 (loss curves), Fig. 9 and references skimmed.

> Original: https://arxiv.org/abs/1904.00938v1
> The PDF is **not committed** (0.36 MB). Re-download: `curl -sSL -o 1904.00938v1.pdf https://arxiv.org/pdf/1904.00938v1`
> Extract text: `python3 extract.py` → `extracted/` (committed, greppable)
>
> **Why this paper is in the survey**: filed 2026-12-01 at the human's request while reading stage 3 T1
> of `QuantArchSurvey/survey/stage3/t1-into-the-table.md`, **§T1b**, where it is listed as the origin of
> the LUT-network line; this file also checks the "LUTNet, read in full" section of
> `QuantArchSurvey/survey/lut.md`.

Abbreviations used in this file: **LUT** look-up table; **K-LUT** LUT with K one-bit inputs; **BNN**
binarised neural network; **XNOR** the BNN multiply; **popcount** population count (the BNN sum);
**HLS** high-level synthesis; **XPA** Xilinx Power Analyzer; **pp** percentage points; **CNV / LFC**
FINN's convolutional / fully connected benchmark nets; **ReBNet** residual binarised network (FCCM'18,
baseline); **T1a / T1b** stage 3 type T1 halves (table of products / table of a trained function);
**S2 / S3** TAXONOMY stages.

---

## Brief

### 1. Motivation
Unrolled on an FPGA, a BNN multiply is free (XNOR with a constant becomes a wire or inverter
"subsumed into the downstream adder logic", §I); the popcount over thousands of terms is what costs.
A K-LUT can compute any K-input Boolean function, so BNNs under-use it.

### 2. Overview
Replace each retained XNOR product by a trained Boolean function `g_n` of K binary inputs (one K-LUT),
keep the popcount and the activation, and prune hard first so that Ñ ≪ N terms need summing (Eq. 2,
Fig. 1). Selected layers are unrolled into K-LUTs; the rest stay time-multiplexed ReBNet.

### 3. Pros and cons
**Pros**: first design to make the K-LUT the trained operator; a well-controlled iso-throughput,
iso-device comparison against a matched baseline; an area breakdown (Fig. 7) showing the saving lands
in the popcount trees.
**Cons**: only one conv layer is LUTNet on CNV and AlexNet (Table I); loses on LFC/MNIST (0.827×);
energy is a vectorless estimate; no time-multiplexing (§VI).

### 4. Where it applies
Stage 3 §T1b, as its origin and its operator-only end: the table replaces the multiply, the
accumulation stays arithmetic.

---

## Conclusions

1. **The table holds one learned K-input Boolean operator per product term.** "each product is
   replaced with an arbitrary term-specific Boolean function g_n : {−1,1}^K → {−1,1} … each g_n maps
   directly to a single K-LUT"; "LUTNet's weights are encoded in its LUT masks, thus do not appear as
   inputs" — **verified** (§I, Eq. 2, Fig. 1, p. 1). 2^K one-bit entries; K = 2, 4, 6 (Fig. 4), 2–7
   (Figs. 7, 9).
2. **Learned directly, not enumerated.** A Lagrange-interpolating polynomial "comprising 2^K trainable
   parameters ĉ" (Eqs. 6–7), initialised from the pruned weights (Eqs. 8–9), retrained; "the binarised
   training parameters c_d = sign(ĉ_d) can be directly interpreted as the configuration mask of each
   K-LUT" — **verified** (§III-C).
3. **Ordinary arithmetic remains after the LUTs and is most of the area.** Eq. 2 keeps
   `y = f(Σ g_n(x̃^(n)))`; "Activation function blocks … follow the adders" (Fig. 1); "all hardware
   apart from the inference K-LUTs is generated from C templates with Vivado HLS" (§IV); "Most of the
   fully unrolled networks' area consumption is attributable to popcount adder trees" (§V-E) — all
   **verified**. Future work: "learning the popcount circuitry along with XNOR substitutes, replacing
   the summation as well as w_n x_n in (1)" — **verified** (§VI). LogicNets says LUTNet keeps "explicit
   popcount and thresholding datapaths" — **verified** (LogicNets §II-B).
4. **The saving comes from pruning the sum.** Operators cost LUTs, "more than outweighed by
   significant popcount area reduction" — **verified** (§V-D). At equal density 4.02%, 2/4/6-LUTNet
   have 1.41/1.91/2.00 pp lower error than ReBNet (Fig. 5a, **verified from figure**).
5. **About 2× on CNV and AlexNet, a loss on LFC**: 2.45× SVHN, 2.08× CIFAR-10, 1.90× ImageNet,
   **0.827×** MNIST — **verified** (Fig. 6, §V-C). The "mean area reduction of 1.81×" (§VII) equals the
   mean of the four — **inferred** (arithmetic).
6. **K = 4 wins because of LUT6 packing**: two logical K-LUTs share a 6-LUT if they share ≥5 (K = 5) or
   ≥3 (K = 4) inputs; 6-LUTNet also overfits (∼0.1 pp below 4-LUTNet) — **verified** (§V-C).
7. **The format is inherited**: high-precision training, pruning, α scales and B = 2 residual
   binarisation are used, but "None of these lies at the heart of our proposal" — **verified** (§II).
   Pruning makes the weights "effectively … ternary" — **verified** (§II).

## Method
- **Training (§III-A)**: high precision, layer-wise α, L2 regulariser λ = 5 × 10⁻⁷ (Eq. 3).
- **Pruning (§III-B)**: zero |ŵ| ≤ θ (Eq. 5), residual-binarise with B = 2 (Eq. 4), retrain.
- **Logic expansion (§III-C)**: each surviving XNOR becomes a K-LUT. Input 1 is the original
  connection; K−1 inputs are **randomly** chosen from the same convolution window, no duplicates.
  Polynomial extension (Eqs. 6–7), initialisation (Eqs. 8–9), retrain, mask = sign(ĉ). Epochs
  200/50/200 (small datasets), 20/5/20 (ImageNet); four GTX 1080 Ti (§V-B).
- **Implementation (§IV)**: Python RTL generator for LUT arrays, Vivado HLS for everything else,
  Vivado implementation; XCKU115, all designs meet 200 MHz (§V-A).
- **Unrolled layers (Table I, bold, read from render)**: LFC, four of five FC layers; CNV, **one** (the
  second Conv256); AlexNet, **one** (Conv256). The rest are time-multiplexed with ReBNet folding.
- How the two residual binary levels (B = 2) enter the K-LUTs is **not described** (Eq. 2 defines LUT
  inputs as single ±1 signals).

## Key numbers, with their frame
All: XCKU115, 200 MHz, identical throughput; baseline = the authors' ReBNet with the same unrolled
layers and the same pruning. "Area" = whole-design LUTs (post-synthesis vs post-implementation not
stated; Figs. 7–8 are post-place-and-route).

| Setting | Model / dataset | Metric | Baseline | Result | Source |
|---|---|---|---|---|---|
| 4-LUTNet, ±0.300 pp of unpruned ReBNet | CNV / CIFAR-10 (1 layer) | area decrease | pruned ReBNet | **2.08×** | Fig. 6; §I |
| same | AlexNet / ImageNet (1 layer) | area decrease | pruned ReBNet | **1.90×** | Fig. 6; §I |
| same | CNV / SVHN | area decrease | pruned ReBNet | 2.45× | Fig. 6 |
| same | LFC / MNIST (4 layers) | area decrease | pruned ReBNet | **0.827×** (LUTNet larger) | Fig. 6; §V-C |
| 91.1%-pruned 4-LUTNet | CNV / CIFAR-10 | area; accuracy | **unpruned** ReBNet (660,196 LUTs) | 2.27× less; +0.590 pp | §V-C |
| K = 2/4/5/6/7, ±0.300 pp | CNV / CIFAR-10 | area decrease | pruned ReBNet | 1.57/2.08/1.87/2.17/2.28× | Fig. 7 |
| same | CNV / CIFAR-10 | est. power decrease (= energy, iso-throughput) | pruned ReBNet (≈31 W est., read from fig.) | 4.43/5.85/**6.66**/6.37/6.11× | Fig. 8; XPA vectorless, 12.5% toggle |
| density 4.02% / 11.3%, K = 2/4/6 | CNV / CIFAR-10 | error decrease | ReBNet, same density | 1.41/1.91/2.00 pp; 0.660/0.840/0.750 pp | Fig. 5a |
| training time/epoch, K = 2…7 | CNV / CIFAR-10 | increase | ReBNet | ≈1.00–1.03× to K = 4; 1.67/2.24/4.33× K = 5/6/7 | Fig. 9 |

## Fairness
Iso-device, iso-clock, iso-throughput, accuracy band ±0.300 pp, matched unrolling and pruning: well
controlled. Not iso-density, by design. "Whole-network" area with one LUTNet layer on CNV and AlexNet.
Energy is estimated (the paper puts vectorless error at ±10–20%, §V-E). The conclusion's "up to 6.66×
greater than reported by the authors of related prior works" is the 5-LUTNet bar against the authors'
own pruned ReBNet. **Quote** 2.08× / 1.90× at ±0.300 pp. **Do not quote** 6.66× as a measurement, or
1.81× without the MNIST loss.

## Cost and requirements
Three training phases from scratch (no stock checkpoint). 2^K parameters per operator. Hardened weights
mean no time-multiplexing (§VI) and no block RAM for those layers (§VII). Accumulator width not stated
(Fig. 1 shows ⌈log₂ Ñ⌉ bits out of the popcount); threshold, BatchNorm and α formats not stated; DSP
use not reported.

## Limitations and open questions
- §VI: no time-multiplexing; diminishing returns for K > 2, blamed on the one-bit output of g_n (it
  proposes {−1,1}^K → ℕ, i.e. learning the popcount); overfitting at K = 6; no zero-skipping in training.
- B = 2 residual levels vs one-bit LUT inputs: unexplained; check the code or the TC'20 journal version.
- "unpruned ReBNet test error rate (84.5%)" (§V-D) is the accuracy (error ≈ 15.5%, Fig. 4). Typo.
- Fig. 7's split was taken with hierarchy optimisation disabled; "these relative area data are not
  particularly meaningful" (§V-D). Use only the qualitative point.

## Relation to other entries
- [`LogicShrinkage`](../LogicShrinkage/ANALYSIS.md): same group; prunes LUT inputs of a trained LUTNet.
- [`LogicNets`](../LogicNets/ANALYSIS.md): its Fig. 1 contrasts LUTNet ("weights in LUT + popcount
  datapath" + "activation datapath") with whole-neuron tables.
- [`PolyLUT`](../PolyLUT/ANALYSIS.md), [`NeuraLUT`](../NeuraLUT/ANALYSIS.md),
  [`SparseLUT`](../SparseLUT/ANALYSIS.md): later §T1b members.
- ReBNet (FCCM'18, not filed): baseline. Team repo: `QuantArchSurvey/venues/FCCM/README.md` (owner
  Wei); §T1b of `survey/stage3/t1-into-the-table.md`; `survey/lut.md`.

## Survey placement (stage 3 T1)
Current row: §T1b, `Q`, `S3`, Stage type `—`. **Subsection right** (the table holds a trained
function). **Q**: swap to INT8 and a one-bit-input K-LUT operator cannot exist, so `Q`; caveat, the
format is inherited (Conclusion 7).
**S3 vs S3→S2** (lut.md question 2). *For*: popcount, threshold and α stay ordinary HLS arithmetic and
dominate area (Conclusion 3); §VI names replacing the summation as future work; LogicNets' Fig. 1
draws this line. *Against*: §T1a rows have the same table-then-adder shape and are `S2→S3`; the
popcount only sums ±1 bits as the BNN did; the team note says the inherited popcount does not
establish a return path. *Verdict*: lut.md's structural claim is verified; **`S3→S2` is the better
label** because a learned, non-analytic output enters the adder (in §T1a it is an exact product).
If adopted, qualify §T1b's "All 14 are native `S3`". Proposed Stage type: `S3T1`.

## Venue note check
`venues/FCCM/notes/lutnet.md`: numbers correct. Omissions: one LUTNet layer on CNV and AlexNet;
random selection of the extra K−1 inputs (§III-C), which is what Logic Shrinkage attacks; the
popcount area share (Fig. 7); the §VI "replacing the summation" sentence. Disputed judgment: the
Stage line's "inherited popcount/scaling does not by itself establish an S3→S2 return path".
`survey/lut.md` "LUTNet, read in full": 2.08×, 1.90×, ±0.300 pp, 2.27× / +0.590 pp, XNOR-is-free,
popcount dominance, ternary remark: **all verified**. Omits the MNIST loss, the one-layer scope and
that energy is estimated.

## For the note
**§1**: BNN whose retained XNORs become trained K-input Boolean functions (one K-LUT each, 2^K
entries learned via an interpolating polynomial); heavier pruning thins the popcount trees, which stay
arithmetic and dominate area. About 2× less area than pruned ReBNet on CNV and AlexNet at iso-throughput
(one unrolled layer each); a loss on LFC.
**Axes**: Level `ALGO+ARCH`; `Q`; Data type `BINARY` `LUT` `MIXED`; Stage `S3` (path `S3→S2`), Stage
type `S3T1` — owner's call.

## Abstract (verbatim)
> Research has shown that deep neural networks contain significant redundancy, and that high
> classification accuracies can be achieved even when weights and activations are quantised down to
> binary values. Network binarisation on FPGAs greatly increases area efficiency by replacing
> resource-hungry multipliers with lightweight XNOR gates. However, an FPGA's fundamental building
> block, the K-LUT, is capable of implementing far more than an XNOR: it can perform any K-input
> Boolean operation. Inspired by this observation, we propose LUTNet, an end-to-end hardware-software
> framework for the construction of area-efficient FPGA-based neural network accelerators using the
> native LUTs as inference operators. We demonstrate that the exploitation of LUT flexibility allows
> for far heavier pruning than possible in prior works, resulting in significant area savings while
> achieving comparable accuracy. Against the state-of-the-art binarised neural network implementation,
> we achieve twice the area efficiency for several standard network models when inferencing popular
> datasets. We also demonstrate that even greater energy efficiency improvements are obtainable.
