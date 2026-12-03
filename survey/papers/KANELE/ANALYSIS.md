# KANELE — paper notes

**KANELÉ: Kolmogorov–Arnold Networks for Efficient LUT-based Evaluation**
Duc Hoang, Aarush Gupta (equal contribution), Philip Harris (Massachusetts Institute of Technology, Cambridge, MA, USA)
**FPGA 2026** (Proceedings of the 2026 ACM/SIGDA International Symposium on Field Programmable Gate Arrays,
FPGA '26, Seaside, CA, 22–24 Feb 2026), pp. **44–55** ｜ DOI: **10.1145/3748173.3779202**
Publication info verified 2026-12-01 **from the archived PDF itself** (p. 1: ACM Reference Format, footer
"FPGA '26, Seaside, CA, USA", ACM ISBN 979-8-4007-2079-6/2026/02, the DOI, "12 pages"). The page range is
**not printed on the PDF**; pp. 44–55 come from Crossref (`api.crossref.org/works/10.1145/3748173.3779202`).
arXiv `comments` field, verbatim: "International Symposium on Field-Programmable Gate Arrays 2026
(ISFPGA'2026)"; the arXiv record's DOI field gives the same DOI (arXiv API, 2026-12-01).
Archived here: arXiv **2512.12850v3** (16 Jun 2026, latest), 12 pages, ACM-formatted under CC BY 4.0. **The
team note cites v2** (18 Feb 2026). v2 was downloaded from arXiv to scratch and diffed against v3 on
2026-12-01: the only changes are the theorem wording in Fig. 1 ("finite sum of univaritate functions" →
"finite composition of univariate functions"), the basis indices in Fig. 2 (B0…B3 → B1…B5) and the spline
notation B_{p,k} → B_k. **No number in any table or in the text changed.** The ACM camera-ready itself was not
compared. ｜ 12 pages

Status: **analysis ready** ｜ Last updated: 2026-12-01
Tags: `LUT-network` `FPGA` `KAN` `QAT` `pruning` `adder-tree` `pipelining`
How far it was read: **everything.** Secs. 1–6, Eqs. 1–12, Tables 1–7 read line by line; Figs. 1–7 read from
200-dpi renders (Fig. 6 ablation and Fig. 7 learning curves for their stated conclusions); references skimmed.

> Original: https://arxiv.org/abs/2512.12850v3
> The PDF is **not committed** (3.0 MB). Re-download: `curl -sSL -o 2512.12850v3.pdf https://arxiv.org/pdf/2512.12850v3`
> Extract text: `python3 extract.py` → `extracted/` (committed, greppable)
>
> **Why this paper is in the survey**: filed 2026-12-01 at the human's request while reading stage 3 T1
> of `QuantArchSurvey/survey/stage3/t1-into-the-table.md`, subsection **T1b** ("The table holds a trained
> function — FPGA soft logic"). It is the evidence that a network whose every edge is a one-input learned table
> can match multi-input LUT networks on JSC — and that in such a network **the node sum stays in adders**.

Abbreviations used in this file: **KAN** Kolmogorov–Arnold network (learnable one-dimensional functions on
edges, sums at nodes); **L-LUT / P-LUT** logical LUT (a truth table extracted from the network) / physical
FPGA LUT; **LUT** look-up table; **QAT** quantization-aware training; **STE** straight-through estimator;
**BN** batch normalization; **n_l** layer bit width; **d_l** layer dimensions; **G, S, [a, b]** spline grid
size, order and domain; **T, t_0, t_f** pruning threshold, warm-up start and target epochs; **n_add** adder-tree
fan-in per stage; **JSC** jet substructure classification; **NLA** NeuraLUT-Assemble; **DWN** differentiable
weightless neural network; **FF** flip-flop; **DSP** hard multiplier block; **BRAM / LUTRAM** block / LUT-based
RAM; **OOC** out-of-context synthesis; **AUC** area under the ROC curve; **pp** percentage points; **S3 / S3→S2**
stage codes of `QuantArchSurvey/TAXONOMY.md` §4 (S3: the multiply is not an arithmetic GEMM; S3→S2: the design
leaves that domain and hands an ordinary number back to arithmetic).

---

## Brief

**Motivation.** KANs replace an MLP's fixed activations and matrix multiply with a learnable 1-D function on
every edge and a sum at every node. The one earlier FPGA mapping (Tran et al.) evaluated the B-splines in
DSPs and BRAM and concluded KANs were impractical in hardware.

**Overview.** QAT with layer-wise uniform quantizers (Brevitas); edges pruned by the L2 norm of their spline
response; every surviving edge enumerated over its quantized input domain into an integer L-LUT; VHDL with a
balanced, pipelined adder tree per node, quantize-and-saturate after it, and registers between layers.

**Pros.** Matches multi-input LUT networks on JSC at fewer LUTs with no DSP/BRAM; pruning is natural (an edge
is a table plus one adder input); open source. **Cons.** Adder trees and registers are a large share of the
cost (FFs ≈ LUTs on MNIST); latency above NLA on JSC; prior-KAN baseline is weak; HGQ-LUT's evaluation audit
is not answered in v3.

**Where it applies.** Stage 3 T1b, with HGQ-LUT, as the "edge table + adder tree" form of a LUT network.

---

## Conclusions

1. **The KAN node sum is in adders, not in a table.** "Each L-LUT is instantiated as a memory-mapped component,
   organized into layers, with balanced adder trees for output accumulation" (Sec. 4.1.3); "Each neuron computes
   a weighted sum of active inputs via a reduction tree over L-LUT outputs ... we implement a balanced, pipelined
   adder tree with registers after each stage ... depth_ℓ = ⌈log_{n_add}(N_ℓ)⌉"; "At the end of the adder tree,
   quantization and saturation of the sum are performed" (Sec. 4.2, Fig. 5) — all **verified**. The paper's own
   summary: it maps KAN functions "onto learned LUTs and additions" (Sec. 1, **verified**).
2. **What is tabulated is one whole edge function.** "For every active edge, the input state space is enumerated
   and the KAN layer's pre-activation response is evaluated and quantized. This produces per-connection truth
   tables ... integer-valued L-LUTs" (Sec. 4.1.2, **verified**). By Eq. 2 the edge function is
   w_base·b(x) + Σ_k w_spline,k·B_k(x), so the table holds base activation plus spline, not the spline alone
   (**inferred** from Eq. 2 and "pre-activation response").
3. **Table size is exponential in input bits, linear in fan-in.** "LUT size scales exponentially with input
   bitwidth, though only linearly with fan-in" (Sec. 4.2, **verified**). One logical input of n bits gives 2^n
   entries. With Table 2's widths: JSC CERNBox n = [8, 8, 6] → 256-entry tables in both layers; OpenML
   [6, 7, 6] → 64 and 128; MNIST [1, 6, 6] → **2-entry** first-layer tables (a 1-bit pixel selects one of two
   constants) and 64-entry second-layer tables (**inferred**: our reading of n_l as input width followed by
   layer-output widths; the paper does not list table sizes). Table output width: **not stated**.
4. **No DSP, no BRAM, but the adders and registers are not free.** FFs are 4,133 against 3,809 LUTs on MNIST
   and 1,917 against 5,034 on CERNBox (Table 3, **verified**). "For high-dimensional inputs, preserving KAN's
   structure requires long adder chains, reducing throughput and increasing resource usage" (Sec. 4.2,
   **verified**).
5. **Quantization is standard; bit width is a knob.** Brevitas QAT; uniform n_l-bit quantizer with a learnable
   scale s_l "fixed at inference" on a shared domain [a, b]; the input quantizer adds a bias; STE gradients;
   BN folded into an affine shift–scale (Sec. 3.2, Eqs. 6–9) — **verified**. Table 1: n_l is a "Direct
   trade-off between accuracy and resource cost"; Fig. 6(d): LUTs fall exponentially as bit width drops,
   "diminishing returns observed below 6 bits" — **verified**.
6. **Pruning removes whole edges.** Importance = L2 norm of the spline component over the quantized input grid;
   mask m_{q,p} = 1 if the norm exceeds τ(t), with an exponential warm-up reaching 95% of T at epoch t_f; output
   neurons with no surviving outgoing edge are pruned backwards (Sec. 3.3, Eqs. 10–12) — **verified**. Removing
   an edge removes a table and one adder input.
7. **Competitive with multi-input LUT networks on JSC, weaker on MNIST, and slower in latency.** CERNBox 75.1%
   at 5,034 LUTs vs NLA 75.0% at 8,539, but 8.1 ns vs 5.7 ns; OpenML 76.0% at 1,232 vs NLA 1,780, but 7.1 vs
   2.1 ns; MNIST 96.3% vs NLA 97.9% (Table 3, **verified**). Higher Fmax, more cycles.
8. **v3 does not answer the later audit.** HGQ-LUT (FCCM'26, April 2026) reports that KANELÉ selected models
   on the test set, skipped input clamping and synthesised with unregistered outputs, and estimates LUTs at
   1,488 (OpenML) and 5,318 (CERNBox) — **second-hand**, from [`HGQ-LUT`](../HGQ-LUT/ANALYSIS.md) Sec. V-C and
   Table II. v3 (June 2026) changes no number (diff above). KANELÉ itself never states its validation split
   (**verified**: no occurrence of "validation" in the text).

---

## Method

**Training** (Sec. 3, Table 1). KAN layers of B-spline edge functions (grid G, order S, domain [a, b]); QAT
with quantizers after the input and after every layer; pruning by Eqs. 10–12; AdamW by default. Hardware
knobs: d_l, n_l, T. Hyperparameters per task in Table 2.

**Conversion** (Sec. 4.1.2). Each surviving edge's quantized input space is enumerated; the response is
quantized and stored as an integer truth table (JSON).

**RTL** (Secs. 4.1.3–4.2). VHDL: per-layer packages, one memory-mapped LUT entity per edge with an
initialisation file, a configuration package for "bit widths, signal types, and accumulator sizes", balanced
pipelined adder trees (registers after each stage), quantize/saturate at the tree output, registers between
layers. Vivado 2024.1, `Flow_PerfOptimized_high`, OOC; xcvu9p-flgb2104-2-i (LUT-network comparison) and
xczu7ev-ffvc1156-2-e (prior KAN comparison).

**Table lens.** Index: one input, n_{l} bits; entries 2^n; output an integer of unstated width; placement LUT6
soft logic (BRAM 0, LUTRAM 0 in Table 5); one table per surviving edge; sum in integer adders.

## Key numbers, with their frame

Post-place-and-route OOC core results; "Input bit-widths are consistent with those used in prior works"
(Table 3 caption). LUT-network baselines are quoted from their papers, not rerun.

| Setting | Model / task | Metric | Baseline | KANELÉ | Source |
|---|---|---|---|---|---|
| d = [16,12,5], n = [8,8,6], T = 0.14, VU9P | JSC CERNBox | acc / LUT / FF / Fmax / latency | NLA: 75.0%, 8,539, 1,332, 352 MHz, 5.7 ns | **75.1%, 5,034, 1,917, 870 MHz, 8.1 ns**, 0 DSP / BRAM | Tables 2–3 |
| d = [16,8,5], n = [6,7,6], VU9P | JSC OpenML | same | NLA: 76.0%, 1,780, 540, 941 MHz, 2.1 ns | 76.0%, 1,232, 900, 987 MHz, 7.1 ns | Tables 2–3 |
| d = [784,62,10], n = [1,6,6], T = 1.0 | MNIST | same | NLA 97.9%, 5,070, 2.1 ns; DWN 97.8%, 2,092 | 96.3%, 3,809, 4,133 FF, 864 MHz, 9.3 ns | Tables 2–3 |
| d = [16,2,7], n = [6,6,8], ZU7EV | Dry Bean (prior-KAN benchmark) | LUT / DSP / BRAM / latency | Tran et al.: 1,677,558, 9,111, 781, 18,960 ns | 402, 0, 0, 7.1 ns (92%) | Table 4 |
| d = [64,16,8,16,64], xc7a100t | ToyADMOS (MLPerf Tiny) | AUC / LUT / DSP / latency / energy | hls4ml: 0.83, 51,429, 207, 45 µs, 98.4 µJ | 0.83, 29,981, 0, 0.07 µs, 0.01 µJ (energy method not stated) | Table 5 |
| 8-bit actor, d = [17,6], ZU7EV | HalfCheetah (PPO, 5 seeds) | reward / LUT / latency | 8-bit MLP via hls4ml: 1,558.8; **HLS estimate**, does not fit | 2,762.2; 1,136 LUT, 2,828 FF, 884 MHz, 4.5 ns | Table 7 |
| ablation | JSC OpenML | LUT, FF | — | linear in unpruned edges and in hidden width; exponential in bit width | Fig. 6 |

## Fairness

- **Evidence level:** OOC place-and-route plus functional RTL simulation; no board, no measured power.
- **LUT-network comparison:** same input widths and device class, baselines as published (not rerun).
  HGQ-LUT's audit (second-hand) says KANELÉ's own numbers carry test-set model selection, missing input
  clamping and unregistered outputs; v3 is unchanged.
- **Prior-KAN comparison** (2,700× latency, >4,000× LUTs) is "tabulate the spline" against "evaluate the spline
  in DSPs and BRAM"; it measures the idea, not KANELÉ against a competitive design.
- **Table 7's MLP column is an HLS estimate of a design that does not fit**; its 230,400 LUTs and 460,800 FFs
  equal the xczu7ev's total LUT and FF capacity (**inferred** from the device's published resources; the paper
  does not say so).
- **Clock:** reported Fmax up to 1,736 MHz (Moons) is a core OOC number; the paper notes the device's global
  clock limits the real clock (Sec. 4.1.4).
- **Quote:** CERNBox 75.1% at 5,034 LUTs (5,318 per HGQ-LUT's estimate), 0 DSP/BRAM, 8.1 ns, VU9P. **Do not
  quote:** 2,700×, 4,000×, Table 7's MLP column, 1,736 MHz, ToyADMOS energy without its method.

## Cost and requirements

- **Retraining:** QAT from scratch (PyTorch + Brevitas); no stock-checkpoint path.
- **Toolflow:** push-button, emits RTL "within seconds" (Sec. 1); code at https://github.com/Duchstf/KANELE
  (not checked).
- **Accumulator / table-output widths:** set in a configuration package, **not reported**.
- **Escape hatch:** the input affine (folded BN), clip and quantize; whether it is in the RTL is not stated
  (HGQ-LUT says clamping was skipped, second-hand).

## Limitations and open questions

- Dense, high-dimensional layers (MNIST) need aggressive pruning and lose accuracy (Sec. 4.2).
- Latency is above NLA and TreeLUT on JSC and MNIST despite higher Fmax: the adder trees add cycles.
- Only the B-spline basis; convolutional and transformer KANs are future work (Sec. 6).
- How much of the LUT count is tables and how much is adder trees is not broken down.

## Relation to other entries

- [`HGQ-LUT`](../HGQ-LUT/ANALYSIS.md) (FCCM'26): the same datapath (one-input table per edge, adder tree per
  node), with per-element learned widths instead of per-layer widths; it audits and re-estimates KANELÉ.
- [`NeuraLUT-Assemble`](../NeuraLUT-Assemble/ANALYSIS.md) (FCCM'25): the main baseline (multi-input tables).
- [`PolyLUT`](../PolyLUT/ANALYSIS.md), [`LogicNets`](../LogicNets/ANALYSIS.md), [`NeuraLUT`](../NeuraLUT/ANALYSIS.md):
  Table 3 baselines; the paper contrasts its linear-in-fan-in tables with PolyLUT's exponential growth (Sec. 2.2).
- [`SparseLUT`](../SparseLUT/ANALYSIS.md): another answer to "which edges survive" (fixed fan-in, prune and
  regrow) versus KANELÉ's norm threshold with free fan-in.

## Survey placement (stage 3 T1)

**Current row** (§T1b): KANELÉ, 2026, FPGA, **Q**, Path `S3`, Stage type `—`, "Discretised learned **spline**
functions — the one record where what is tabulated is not a neuron".

- **What is tabulated:** one trained univariate edge function (base activation + spline), 1 logical input of
  n bits, 2^n entries (256 on CERNBox), integer output; trained by QAT, then enumerated; LUT6 soft logic.
- **Is the KAN sum in a table or in adders? In adders** (conclusion 1). Arithmetic left on the datapath:
  balanced pipelined integer adder trees, quantize/saturate after each, registers between layers. So `lut.md`
  question 2's "nothing returns to arithmetic" **fails for KANELÉ**.
- **Path:** the same choice as for HGQ-LUT. Under `lut.md`'s rule (LUTNet's table → popcount is `S3→S2`) this is
  `S3→S2`. The team note's case for `S3` ("the adder trees complete KAN's native sum-of-functions operator")
  applies word for word to LUTNet's popcount, so whichever answer is chosen must be applied to both.
- **Q vs non-Q — weak; under a strict swap test it leans non-Q.** Swap the format for INT8: the KAN-to-table
  mapping, the norm pruning and the pipelined adder trees all survive, and the tables stay feasible (256 entries
  per edge; CERNBox already runs [8, 8, 6], the HalfCheetah actor is 8-bit). The quantizer is stock layer-wise
  uniform QAT. *For Q:* bit width is one of the two strongest resource levers (Fig. 6d), and tabulation needs a
  finite quantized input domain. *General point:* the swap test bites far less on one-input tables (2^n) than
  on multi-input tables (2^(nF)); "tabulation needs quantized inputs" as a rule would make every T1b paper Q.
  Owner's call; I would not keep Q on this paper's own contribution.
- **Right subsection?** Yes, T1b. **Fix the row's claim**: KANELÉ is not the only record whose table is not a
  neuron — HGQ-LUT tabulates per-edge functions too, and LUTNet tabulates K-input operators. Proposed Stage
  type: `S3T1`.

## Venue note check

Team note: `QuantArchSurvey/venues/FPGA/notes/kanele.md` (reader Wei, confirmed 2026-09-29).

- **Version:** the note links v2; v3 (16 Jun 2026) is current. No number differs (diff, 2026-12-01), so the
  note's numbers still hold.
- Correct: Table 2 widths and the `BINARY INT5 INT6 INT7 INT8` tags; Brevitas QAT, s_l, [a, b], STE; per-edge
  enumeration into integer L-LUTs; balanced adder trees with quantize/saturate; 95%-of-T warm-up; CERNBox 75.1%,
  5,034 LUT, 1,917 FF, 870 MHz, 8.1 ns vs NLA 8,539 LUT, 352 MHz; OpenML 1,232 LUT, 987 MHz, 7.1 ns; Dry Bean
  7.1 vs 18,960 ns; MNIST −1.6 points vs FP KAN; Vivado 2024.1, VU9P / ZU7EV.
- **Error — fairness "Yes".** Too generous: HGQ-LUT's audit (test-set model selection, no input clamping,
  unregistered outputs; LUT re-estimates); baselines quoted, not rerun; the prior-KAN baseline evaluates
  splines; Table 7's MLP column is an HLS estimate at the device's capacity; ToyADMOS energy has no method.
- **Omission — latency.** The note reports the CERNBox LUT and Fmax wins over NLA but not that latency is worse
  (8.1 vs 5.7 ns; OpenML 7.1 vs 2.1 ns).
- **Omission — table sizes.** Per-layer widths imply 2- to 256-entry tables (2-entry on MNIST's first layer).
- **Contested:** "the adder trees complete KAN's native sum-of-functions operator ... not ... S3→S2" — see
  Survey placement.

## For the note

**§1 one line.** Every surviving KAN edge (base activation + B-spline, after layer-wise QAT and L2-norm edge
pruning) is enumerated into a one-input integer table; node sums run in balanced pipelined adder trees. No
DSP/BRAM; CERNBox JSC 75.1% at 5,034 LUTs / 8.1 ns vs NLA 75.0% at 8,539 / 5.7 ns.

| Axis | Proposed | Evidence |
|---|---|---|
| Level | `ALGO+ARCH` (agree) | QAT + pruning; RTL generator with pipelined adder trees |
| Q-oriented | `Q` weak / leans `non-Q` | contribution survives an INT8 swap |
| Data type | `BINARY` `INT5`–`INT8` `LUT` `MIXED` (agree) | Table 2 |
| Stage | Path `S3→S2` (or `S3` together with LUTNet); Stage type `S3T1` | adder trees after tables |

**§4 fairness.** Iso-input-width, iso-device-class vs LUT networks, baselines as published; HGQ-LUT's audit
unanswered. Quote 75.1% @ 5,034 LUT, 0 DSP; not 2,700× / 4,000× / Table 7 MLP.

## Abstract (verbatim)

> Low-latency, resource-efficient neural network inference on FPGAs is essential for applications demanding
> real-time capability and low power. Lookup table (LUT)-based neural networks are a common solution,
> combining strong representational power with efficient FPGA implementation. In this work, we introduce
> KANELÉ, a framework that exploits the unique properties of Kolmogorov–Arnold Networks (KANs) for FPGA
> deployment. Unlike traditional multilayer perceptrons (MLPs), KANs employ learnable one-dimensional splines
> with fixed domains as edge activations, a structure naturally suited to discretization and efficient LUT
> mapping. We present the first systematic design flow for implementing KANs on FPGAs, co-optimizing training
> with quantization and pruning to enable compact, high-throughput, and low-latency KAN architectures. Our
> results demonstrate up to a 2700x speedup and orders of magnitude resource savings compared to prior
> KAN-on-FPGA approaches. Moreover, KANELÉ matches or surpasses other LUT-based architectures on widely used
> benchmarks, particularly for tasks involving symbolic or physical formulas, while balancing resource usage
> across FPGA hardware. Finally, we showcase the versatility of the framework by extending it to real-time,
> power-efficient control systems.
