# LogicNets — paper notes

**LogicNets: Co-Designed Neural Networks and Circuits for Extreme-Throughput Applications**
Yaman Umuroglu\*, Yash Akhauri\*, Nicholas J. Fraser, Michaela Blott (Xilinx Research Labs, Dublin,
Ireland; \*equal contribution)
**FPL 2020** (International Conference on Field-Programmable Logic and Applications) ｜ pp.: not
established ｜ DOI: not established
Publication info checked 2026-12-01. The arXiv PDF prints no venue, pages or DOI; the arXiv
`comments` field is **empty** and there is no journal_ref (API query 2026-12-01). FPL 2020 is
**second-hand**: the team note (`QuantArchSurvey/venues/FPL/notes/logicnets.md`) and reference [18] of
the archived [`LogicShrinkage`](../LogicShrinkage/ANALYSIS.md) paper. The team note gives no DOI/pages.
Archived here: **arXiv 2004.03021v1** (6 April 2020; only version; the seven-page author version, not
compared with the FPL published version; same version as the team note) ｜ 7 pages.
Companion: the FCCM 2020 one-page extended abstract *High-Throughput DNN Inference with LogicNets*
(same authors), which this paper says it extends (§I, ref. [8]). Not archived (no arXiv version).

Status: **analysis ready** ｜ Last updated: 2026-12-01
Tags: `lut-accelerator` `accelerator`
How far it was read: **everything.** §I–§VI line by line (text + layout extraction); Figs. 1–7 and
Tables I–II read from 100-dpi renders. References skimmed.

> Original: https://arxiv.org/abs/2004.03021v1
> The PDF is **not committed** (0.49 MB). Re-download: `curl -sSL -o 2004.03021v1.pdf https://arxiv.org/pdf/2004.03021v1`
> Extract text: `python3 extract.py` → `extracted/` (committed, greppable)
>
> **Why this paper is in the survey**: filed 2026-12-01 at the human's request while reading stage 3 T1
> of `QuantArchSurvey/survey/stage3/t1-into-the-table.md`, **§T1b**: the first record in the corpus
> whose table holds a whole neuron (accumulation, normalisation, activation), not just an operator.

Abbreviations used in this file: **NEQ** neuron equivalent (trainable PyTorch neuron); **HBB**
hardware building block (its Verilog truth table); **X:Y** truth table with X input and Y output
bits; **β** activation bit-width; **γ** inputs (connections) per neuron; **X = β·γ** fan-in in bits;
**JSC** jet substructure classification; **NID** network intrusion detection (UNSW-NB15);
**II** initiation interval; **OOC** out-of-context; **BN** BatchNorm; **LUT** look-up table;
**T1a / T1b**, **S2 / S3** as in TAXONOMY.

---

## Brief
### 1. Motivation
Physics triggers and line-rate packet filtering need hundreds of millions of inferences per second at
sub-microsecond latency; instruction-scheduled accelerators carry overhead.
### 2. Overview
A neuron with quantized inputs and outputs is a truth table. Restrict fan-in X = β·γ by low-bit
activations and fixed sparse connectivity so each table is small; train sparse NEQs (FP32 weights, BN,
quantized ReLU) in PyTorch; enumerate each into a Verilog truth table; pipeline with registers between
layers; synthesise.
### 3. Pros and cons
**Pros**: no arithmetic datapath at all; one LUT level between registers at X ≤ 6; an analytical
cost model; lossless enumeration.
**Cons**: cost exponential in X, so only small sparse MLPs (16 or 49 inputs); the sparsity is random,
not learned; comparisons are cross-paper; no board measurement.
### 4. Where it applies
Stage 3 §T1b, as the whole-neuron (native `S3`) end, against LUTNet's operator-only end.

---

## Conclusions
1. **The table holds a whole quantized neuron.** "Regardless of the internal complexity of the
   neuron, we can always implement its functionality with an X-input, Y-output (denoted X : Y) truth
   table by enumerating all of its possible 2^X different inputs, observing the output, and recording
   it into the truth table" — **verified** (§III-A, pp. 2–3). NEQ = FP32 weights, Σ, BN, "uniform
   quantization with learned scale factors using Brevitas" — **verified** (Fig. 4a; §IV-A).
2. **Enumerated after training, not learned as a table**: "we follow the enumeration-based
   procedure … to evaluate each input combination and add an entry into the HBB truth table. The truth
   tables are expressed as read-only memories (ROMs) with a case statement" — **verified** (§IV-B).
   Lossless with respect to the trained NEQ ("we use a lossless method", contrasted with NullaNet's
   sampling, §II-B); post-synthesis simulation returns "the same results as the original PyTorch
   network" (§V) — **verified**.
3. **No arithmetic on the datapath**: "all operations and weights are packed into a truth table and no
   explicit MAC or activation datapath is present" — **verified** (§II-B, Fig. 1b). Registers between
   layers only (§V). JSC-L uses "no DSP slices" (§V-E). LUTNet, by contrast, keeps "explicit popcount
   and thresholding datapaths" (§II-B). **Not described**: how raw features become β_i-bit codes, and
   what consumes the β_o-bit outputs — **inferred** to be outside the netlist.
4. **Cost is exponential in X**: LUTCost(X,Y) = Y/3·(2^(X−4) − (−1)^X) 6:1 LUTs (Eq. 1); a 32:1 NEQ
   needs "close to a hundred million 6:1 LUTs" (§III-B); exploration is limited to X ≤ 15 (§V) —
   **verified**. Sparsity is fixed random a priori, after [11] (§II-A, §IV-B) — **verified**.
5. **Synthesis cuts the tables hard**: post-synthesis LUTs "on average 39× smaller" than Eq. 1 (JSC
   1.5–8×); per 14:2 HBB 682 modelled vs 10–262 observed — **verified** (§V-C).
6. **β is the knob that matters**: "the activation bitwidth β is vital to achieving good accuracy"
   — **verified** (§V-B).

## Method
1. Define HBBs (6:1, 5:2, generic X:Y) and the matching NEQs (§IV-A).
2. Build a topology with fixed random sparsity of γ inputs per neuron; train with Adam, 1000 epochs,
   batch 1024, step-decayed learning rate from 0.1 (§IV-B, §V).
3. Enumerate each NEQ into a ROM; insert registers at input, output and between layers; Vivado 2018.3
   OOC synthesis, `Flow_PerfOptimized_high` place-and-route, 1 ns clock constraint, xcvu9p-flgb2104-2-i
   (§IV-C, §V).
Table I settings: JSC-S β = 2, γ = 3; JSC-M/L β = 3, γ = 4 (JSC-L β_i = 4, β_o = 7, γ_o = 5); NID-S/M
β = 2, γ = 7; NID-L β = 3, γ = 5 (β_i = 2, γ_i = 7). Entries per table: 2^X × Y bits.

## Key numbers, with their frame
xcvu9p-2, Vivado 2018.3 OOC; LUT/FF = post-synthesis; clock = reported Fmax after place-and-route;
II = 1. Baselines are **cross-paper, second-hand** numbers from [1] and [2].

| Setting | Model / task | Metric | Baseline | Result | Source |
|---|---|---|---|---|---|
| NID-M (β 2, γ 7) | 593-256-128-128 MLP / UNSW-NB15 | acc; Fclk; latency; LUT | Murovic [2]: 90.1%, 51 MHz, 19.6 ns, 51k LUT | **91.30%, 471 MHz, 10.5 ns, 15.9k LUT** (9.2× throughput, 1.9× latency, 3.2× LUT) | Table II; §V-E |
| JSC-L (β 3, γ 4) | 32-64-192-192-16 / JSC | same | hls4ml [1]: 75%, 200 MHz, 50 ns, 88k LUT + 1k DSP (softmax excluded) | **71.8%, 384 MHz, 13 ns, 37.9k LUT, 0 DSP** (1.9× throughput, 3.8× latency, −3.2 pp) | Table II; §V-E |
| JSC-S / M / L | JSC | acc; synth LUT; FF; Fmax | — | 67.8% / 70.6% / 71.8%; 214 / 14,428 / 37,931; 244 / 440 / 810; 1,585 / 599 / 427 MHz | Table I |
| NID-S / M / L | UNSW-NB15 | same | — | 83.88% / 91.30% / 88.68%; 3,586 / 15,949 / 25,050; 1,320 / 1,274 / 1,421; 811 / 471 / 418 MHz | Table I |
| Model vs synth LUTs | all six | ratio | Eq. 1 | 39× on average | §V-C |

## Fairness
Cross-paper comparisons, different topologies; JSC trades 3.2 pp of accuracy and excludes the
baseline's softmax; LUT counts are post-synthesis, clocks post-route; no power or board measurement.
**Quote**: NID-M 91.30%, 15.9k LUT, 10.5 ns. **Do not quote**: 1,585 MHz ("cannot be achieved in
practice", §V-A); Fig. 5's 88.7% / 85.3% (see Limitations).

## Cost and requirements
Training from scratch with a custom sparse topology (no stock model). Exponential table cost forces
X ≤ 15 and small MLPs. No DSP, no BRAM reported; FFs only between layers.

## Limitations and open questions
- §V-D concedes: no dense high-fan-in networks; a large design space to search.
- JSC-L is 427 MHz in Table I and 384 MHz in Table II; unexplained.
- Figs. 5–6 plot "Accuracy %" for "the JSC task" at 83–90%, but JSC top-1 in Table I is ≤ 71.8%. The
  plotted metric is probably ROC AUC (the FCCM abstract reports JSC as average ROC AUC in that range)
  or the plots are NID — **inferred**; do not quote those values.
- JSC-L's first layer (β_i = 4, γ = 4) would have X = 16, above the stated X ≤ 15 — **inferred**
  (γ_i not given for JSC-L).
- NullaNet (arXiv 2018, ref. [14]) already compiled whole neurons into truth tables (lossy sampling,
  dense, binary only); it is not in the corpus.

## Relation to other entries
- [`LUTNet`](../LUTNet/ANALYSIS.md): the operator-only predecessor this paper contrasts with (Fig. 1a).
- [`LogicShrinkage`](../LogicShrinkage/ANALYSIS.md): cites LogicNets as a fixed-topology tool;
  continues the LUTNet branch instead.
- [`PolyLUT`](../PolyLUT/ANALYSIS.md), [`NeuraLUT`](../NeuraLUT/ANALYSIS.md): successors that enrich
  the enumerated neuron.
- Team repo: `QuantArchSurvey/venues/FPL/README.md`; the FCCM companion row in
  `QuantArchSurvey/venues/FCCM/README.md`.

## Survey placement (stage 3 T1)
Current row: §T1b, `Q`, `S3`, `S3T1`. **All correct.** Native `S3`: the accumulation, BN and
activation are inside the table (Conclusions 1, 3), so nothing returns to arithmetic inside the
network; the input/output boundary is not described. **Q**: swap to INT8 and X ≥ 16 even at γ = 2,
X = 48 at γ = 6, so the mechanism collapses; §V-B makes β a design variable. Caveat: the quantizer is
off-the-shelf (Brevitas). The FCCM extended abstract is the same work (§I: "Extending on our abstract
in [8]") and should carry the same Stage type.

## Venue note check
`venues/FPL/notes/logicnets.md`: widths, X = βγ, Table I/II numbers and caveats all correct.
Omissions: the Table I vs II clock discrepancy; the Figs. 5–6 metric problem; that the sparsity is
fixed random (the tag "sparse QAT" suggests learned); that input and output handling is unstated.

## For the note
**§1**: Sparse, 2–3-bit networks whose every neuron (weights, sum, BN, quantized ReLU) is enumerated
into a truth table; LUTs and pipeline registers only, no DSP. NID-M: 91.30%, 15.9k LUT, 10.5 ns at
471 MHz on xcvu9p (post-synthesis / post-route).
**Axes**: unchanged — `ALGO+ARCH`, `Q`, `LUT` `MIXED`, `S3`, `S3T1`.

## Abstract (verbatim)
> Deployment of deep neural networks for applications that require very high throughput or extremely
> low latency is a severe computational challenge, further exacerbated by inefficiencies in mapping the
> computation to hardware. We present a novel method for designing neural network topologies that
> directly map to a highly efficient FPGA implementation. By exploiting the equivalence of artificial
> neurons with quantized inputs/outputs and truth tables, we can train quantized neural networks that
> can be directly converted to a netlist of truth tables, and subsequently deployed as a highly
> pipelinable, massively parallel FPGA circuit. However, the neural network topology requires careful
> consideration since the hardware cost of truth tables grows exponentially with neuron fan-in. To
> obtain smaller networks where the whole netlist can be placed-and-routed onto a single FPGA, we
> derive a fan-in driven hardware cost model to guide topology design, and combine high sparsity with
> low-bit activation quantization to limit the neuron fan-in. We evaluate our approach on two tasks
> with very high intrinsic throughput requirements in high-energy physics and network intrusion
> detection. We show that the combination of sparsity and low-bit activation quantization results in
> high-speed circuits with small logic depth and low LUT cost, demonstrating competitive accuracy with
> less than 15 ns of inference latency and throughput in the hundreds of millions of inferences per
> second.
