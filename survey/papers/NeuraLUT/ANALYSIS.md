# NeuraLUT — paper notes

**NeuraLUT: Hiding Neural Network Density in Boolean Synthesizable Functions**
Marta Andronic, George A. Constantinides (Imperial College London)
**FPL 2024**, Torino, pp. 140–148 ｜ DOI: **10.1109/FPL64840.2024.00028**
Publication info verified 2026-12-01 via the arXiv API `journal_ref` and `doi` fields (`comments` empty).
Archived here: **arXiv 2403.00849v2** (author preprint, the version the team note cites; not compared
with the IEEE version) ｜ 9 pages

Status: **analysis ready** ｜ Last updated: 2026-12-01
How far it was read: **everything**, by a reading agent on 2026-12-01 (§I–§V, Table III, Figs. 1–6).
This file was compiled by the coordinating agent from that agent's report; section references are
the reading agent's.

> Original: https://arxiv.org/abs/2403.00849v2
> The PDF is **not committed** (1.8 MB). Re-download: `curl -sSL -o 2403.00849v2.pdf https://arxiv.org/pdf/2403.00849v2`
> Extract text: `python3 extract.py` → `extracted/` (committed, greppable)
> arXiv `comments`: empty ｜ `journal_ref`: `2024 34th International Conference on Field-Programmable Logic and Applications (FPL), Torino, Italy, 2024, pp. 140-148`
>
> **Why this paper is in the survey**: filed 2026-12-01 at the human's request while reading stage 3
> **§T1b** of `QuantArchSurvey/survey/stage3/t1-into-the-table.md`. It hides a dense floating-point
> sub-network inside each enumerated table.

Abbreviations: **L-LUT** the paper's logical table (one per sub-network); **P-LUT** a physical 6-input
FPGA LUT; **F** fan-in; **β** bits per input; **L, N, S** layers, width and skip interval of the hidden
MLP; **MLP** multilayer perceptron; **QAT** quantization-aware training; **JSC** jet substructure
classification; **ADP** area-delay product.

---

## Conclusions

1. **Each table is a whole hidden network.** An L-LUT holds a full-precision MLP (L = 4 layers, N = 8–16
   wide, a skip every S = 2 layers) plus batch norm and the boundary quantizer; quantization exists only
   at partition boundaries (§III-A/C/E, Eqs. 1–3) — **verified**.
2. **The residual adds are inside the table too.** "they can also be encapsulated inside the L-LUT"
   (§III-B, p. 4) — **verified**. DSP = 0, BRAM = 0 in Table III — **verified**. Native `S3` for the core.
3. **Table size is unchanged from LogicNets**: 2^(βF) entries (2×6 or 4×3 → 4,096; first layer 7×2 →
   16,384), so density inside the table is free in table size — **verified**. But richer functions are
   less compressible by logic synthesis ("may require more P-LUTs", p. 7): the area win comes from
   fewer layers, not cheaper tables — **verified**.
4. **Tables are computed, not learned as tables**: train the network (floating point inside, Brevitas at
   boundaries), then evaluate every sub-network on all 2^(βF) inputs and emit registered ROMs — **verified**.

## Method

Sparse circuit-level connectivity (F inputs of β bits per table) between tables; a dense MLP inside each
table; skip connections every S layers inside the MLP; QAT with quantizers only at sub-network inputs and
outputs; enumeration; Verilog ROMs; Vivado out-of-context on a VU9P; one cycle per table layer.
Formats: β-bit fixed point at table boundaries (Brevitas, learned scales); floating point inside at
training time, compiled away. No hardware accumulator. Retraining: QAT from scratch.

## Key numbers, with their frame

Post-place-and-route, out-of-context, VU9P; accuracy from software (Table III).

| Setting | Task | Metric | Baseline | Result | Source |
|---|---|---|---|---|---|
| JSC-2L | JSC | acc / LUTs / latency / ADP | PolyLUT JSC-M Lite: 12,436 LUTs, 5 ns | 72%, 4,684 LUTs, 3 ns; ADP 1.4×10^4 LUT·ns, 4.4× better than PolyLUT, 35.2× than LogicNets | Table III |
| JSC-5L | JSC | acc / LUTs / latency | PolyLUT JSC-XL | 75%, 92,357 LUTs, 14 ns; ADP 3.8× better | Table III |
| MNIST | MNIST | acc / LUTs / latency | PolyLUT | 96%, 54,798 LUTs, 12 ns; ADP 1.7× better | Table III |
| N=L=1 sweep (LogicNets-equivalent tables), same flow | MNIST | latency at equal test error | NeuraLUT tables | 1.3–1.5× lower latency | Fig. 6 |

## Cost and requirements

QAT from scratch (PyTorch + Brevitas); enumeration of every table; Vivado synthesis. No power numbers.

## Limitations and open questions

- Headline ratios have different bases: the abstract's 4.3× is against LogicNets, the conclusion's 26×
  against FINN. The LogicNets rows are the 2020 numbers.
- Boundary quantizer and arg-max sit outside the out-of-context hardware.
- No power or energy.

## Survey placement (stage 3 T1)

Current row: Q · `S3` · `S3T1` · §T1b. **Right subsection; native `S3` holds** (residual adds inside the
table). Q is slightly stronger than PolyLUT's: the paper places precision deliberately — floating point
inside a partition, β bits between partitions.

## Venue note check (`QuantArchSurvey/venues/FPL/notes/neuralut.md`)

No factual errors; numbers match v2. Omits what the headline ratios are measured against (4.3× vs
LogicNets, 26× vs FINN) and the outdated-baseline footnote.

## Relation to other entries

[LogicNets](../LogicNets/ANALYSIS.md) → [PolyLUT](../PolyLUT/ANALYSIS.md) → NeuraLUT →
[NeuraLUT-Assemble](../NeuraLUT-Assemble/ANALYSIS.md); [HGQ-LUT](../HGQ-LUT/ANALYSIS.md) and
[KANELE](../KANELE/ANALYSIS.md) compare against this line.

## Abstract (verbatim)

> Field-Programmable Gate Array (FPGA) accelerators have proven successful in handling latency- and
> resource-critical deep neural network (DNN) inference tasks. Among the most computationally
> intensive operations in a neural network (NN) is the dot product between the feature and weight
> vectors. Thus, some previous FPGA acceleration works have proposed mapping neurons with quantized
> inputs and outputs directly to lookup tables (LUTs) for hardware implementation. In these works, the
> boundaries of the neurons coincide with the boundaries of the LUTs. We propose relaxing these
> boundaries and mapping entire sub-networks to a single LUT. As the sub-networks are absorbed within
> the LUT, the NN topology and precision within a partition do not affect the size of the lookup
> tables generated. Therefore, we utilize fully connected layers with floating-point precision inside
> each partition, which benefit from being universal function approximators, but with rigid sparsity
> and quantization enforced between partitions, where the NN topology becomes exposed to the circuit
> topology. Although cheap to implement, this approach can lead to very deep NNs, and so to tackle
> challenges like vanishing gradients, we also introduce skip connections inside the partitions. The
> resulting methodology can be seen as training DNNs with a specific FPGA hardware-inspired sparsity
> pattern that allows them to be mapped to much shallower circuit-level networks, thereby
> significantly improving latency. We validate our proposed method on a known latency-critical task,
> jet substructure tagging, and on the classical computer vision task, digit classification using
> MNIST. Our approach allows for greater function expressivity within the LUTs compared to existing
> work, leading to up to $4.3\times$ lower latency NNs for the same accuracy.
