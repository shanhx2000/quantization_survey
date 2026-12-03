# PolyLUT — paper notes

**PolyLUT: Learning Piecewise Polynomials for Ultra-Low Latency FPGA LUT-based Inference**
Marta Andronic, George A. Constantinides (Imperial College London)
**FPT (ICFPT) 2023**, Yokohama, pp. 60–68 ｜ DOI: **10.1109/ICFPT59805.2023.00012**
Publication info verified 2026-12-01 via the arXiv API `journal_ref` and `doi` fields (the PDF prints
neither; the arXiv `comments` field is empty).
Archived here: **arXiv 2309.02334v2** (author preprint; not compared with the IEEE version) ｜ 9 pages.
The team note cites v1. A word-level v1/v2 diff found no changed number; v2 says "minimal overhead"
where v1 said "zero overhead", renames LUT → L-LUT / P-LUT and N → F, and adds a limitation sentence in §V.

Status: **analysis ready** ｜ Last updated: 2026-12-01
How far it was read: **everything**, by a reading agent on 2026-12-01 (§I–§V, Tables I–IV, Figs. 1–6).
This file was compiled by the coordinating agent from that agent's report; section references are
the reading agent's.

> Original: https://arxiv.org/abs/2309.02334v2
> The PDF is **not committed** (1.2 MB). Re-download: `curl -sSL -o 2309.02334v2.pdf https://arxiv.org/pdf/2309.02334v2`
> Extract text: `python3 extract.py` → `extracted/` (committed, greppable)
> arXiv `comments`: empty ｜ `journal_ref`: `2023 International Conference on Field Programmable Technology (ICFPT), Yokohama, Japan, 2023, pp. 60-68`
>
> **Why this paper is in the survey**: filed 2026-12-01 at the human's request while reading stage 3
> **§T1b** ("the table holds a trained function — FPGA soft logic") of
> `QuantArchSurvey/survey/stage3/t1-into-the-table.md`. It is the step in the LogicNets line that puts
> more function inside each enumerated table.

Abbreviations: **LUT** look-up table (L-LUT: the paper's logical table, one per neuron; P-LUT: a
physical 6-input FPGA LUT); **F** fan-in (inputs per neuron); **β** bits per input; **D** polynomial
degree; **QAT** quantization-aware training; **JSC** jet substructure classification; **NID** network
intrusion detection; **VU9P** AMD Virtex UltraScale+ device.

---

## Conclusions

1. **One table holds a whole neuron, and nothing in a neuron is exposed as arithmetic.** The table
   covers the polynomial, the sum, batch norm, the activation and the output quantizer ("no exposed
   datapath within a neuron", §III-A, p. 4) — **verified**. Table IV reports DSP = 0 and BRAM = 0 for
   every PolyLUT design — **verified**.
2. **The new thing is the function family inside the table.** Each neuron expands its F inputs into all
   M = C(F+D, D) monomials up to degree D before the linear layer (Eq. 2). The table size stays
   2^(βF), as in LogicNets, so the polynomial is free in table size — **verified** (§III-B).
3. **The extra expressiveness is spent on removing layers.** At one cycle per layer, fewer layers means
   lower latency and fewer LUTs. The only like-for-like comparison: a 2-layer D=3 network at 71.79%
   against a 4-layer D=1 network at 71.78% on JSC, same β, F and flow: **2.29× lower latency, 2.69×
   fewer LUTs** (§IV-C-2) — **verified**.
4. **Table contents are computed after training, not learned as tables.** The network is trained in
   floating point with Brevitas quantizers (learned scales) at layer inputs and outputs, then every
   neuron is evaluated on all 2^(βF) inputs and written out as a registered Verilog ROM (§III-C) —
   **verified**.

## Method

- Sparse, fixed connectivity from LogicNets: each neuron reads F inputs of β bits (§II-B, §III-B).
- Inputs → monomials up to degree D → linear layer → batch norm → quantized activation (Eq. 2).
- QAT with Brevitas; learned scales at each layer's input and output quantizers (§III-C-1).
- Enumerate each neuron over 2^(βF) input states; each output bit is a Boolean function that Vivado
  maps onto P-LUTs (§III-C-2, §III-C-3). Registers between layers; one cycle per layer.
- Formats: inputs and outputs of every table are β-bit fixed point from Brevitas quantizers; the
  internal computation is floating point at training time and disappears into the table. No
  accumulator exists in hardware. Retraining: QAT from scratch (no off-the-shelf checkpoint).

## Key numbers, with their frame

All post-place-and-route, out-of-context, VU9P, Vivado 2020.1; accuracy is software test accuracy.

| Setting | Model / task | Metric | Baseline | Result | Source |
|---|---|---|---|---|---|
| 2-layer D=3 vs 4-layer D=1, same β, F, flow | JSC | latency, LUTs | PolyLUT D=1 (= LogicNets-style) | 2.29× lower latency, 2.69× fewer LUTs at 71.79 vs 71.78% | §IV-C-2 |
| JSC-M Lite, D=6 | JSC | acc / LUTs / latency | LogicNets JSC-M: 72%, 37,931 LUTs, 13 ns | 72%, 12,436 LUTs, 5 ns | Table IV |
| NID Lite | UNSW-NB15 NID | acc / LUTs / latency | LogicNets: 91%, 15,949 LUTs, 13 ns | 92%, 3,336 LUTs, 9 ns | Table IV |
| JSC-XL, β=5 | JSC | acc / LUTs / latency | Fahim et al.: 76%, 63,251 LUTs, 38 DSP, 45 ns | 75%, 236,541 LUTs, 21 ns | Table IV |

## Cost and requirements

QAT from scratch in PyTorch + Brevitas; exhaustive enumeration of every neuron (2^(βF) evaluations
each); Vivado synthesis of the resulting ROMs. Tables per neuron: 2^12–2^15 entries in the reported
configurations (β×F = 3×4, 2×6, 2×7, 5×3).

## Limitations and open questions

- §III-B says β < 4, but JSC-XL uses β = 5 with a 7-bit first layer.
- The LogicNets rows are the 2020 numbers (a footnote points to newer LogicNets results on GitHub).
- The 19.38× latency claim against FINN compares with a 200 MHz XNOR design from 2017; do not quote it.
- Out-of-context implementation: the raw-feature input quantizer and the output arg-max are outside the
  reported hardware.

## Survey placement (stage 3 T1)

Current row: Q · `S3` · `S3T1` · §T1b. **Right subsection; native `S3` holds for the reported core**
(nothing returns to arithmetic inside the network). Q passes the TAXONOMY swap test (INT8 interfaces
with F = 4 would need 2^32-entry tables), but PolyLUT's own step beyond LogicNets is the function
family, not a format decision, so it is the weakest Q of the Andronic–Constantinides line. The
guidelines' "Built when: at synthesis" is slightly off: contents are computed before synthesis.

## Venue note check (`QuantArchSurvey/venues/FPT/notes/polylut.md`)

- Numbers and tags are correct.
- Omits the 2.29× / 2.69× like-for-like comparison, the best evidence in the paper, and the β < 4
  inconsistency.
- Attributes "hiding multiplication…" to Fig. 4 (the toolflow figure); the text is in §III-A/B.
- Quotes v1's "zero overhead", which v2 softened to "minimal overhead".
- Encoding tags disagree across the family's notes for the same Brevitas quantizers: PolyLUT `FIXED*`,
  NeuraLUT none, NeuraLUT-Assemble "Unspecified", AmigoLUT `INT*` (lut.md question 4).

## Relation to other entries

- Predecessor: [LogicNets](../LogicNets/ANALYSIS.md) (same connectivity and enumeration; D = 1).
- Successors: [NeuraLUT](../NeuraLUT/ANALYSIS.md) (a hidden MLP instead of a polynomial),
  [NeuraLUT-Assemble](../NeuraLUT-Assemble/ANALYSIS.md) (cites the extended 2025 PolyLUT, arXiv
  2501.08043, not this paper, in its Table IV). PolyLUT-Add (FPL'24) sums sub-neurons in LUT adders and
  is not in the corpus.

## Abstract (verbatim)

> Field-programmable gate arrays (FPGAs) are widely used to implement deep learning inference.
> Standard deep neural network inference involves the computation of interleaved linear maps and
> nonlinear activation functions. Prior work for ultra-low latency implementations has hardcoded the
> combination of linear maps and nonlinear activations inside FPGA lookup tables (LUTs). Our work is
> motivated by the idea that the LUTs in an FPGA can be used to implement a much greater variety of
> functions than this. In this paper, we propose a novel approach to training neural networks for FPGA
> deployment using multivariate polynomials as the basic building block. Our method takes advantage of
> the flexibility offered by the soft logic, hiding the polynomial evaluation inside the LUTs with
> minimal overhead. We show that by using polynomial building blocks, we can achieve the same accuracy
> using considerably fewer layers of soft logic than by using linear functions, leading to significant
> latency and area improvements. We demonstrate the effectiveness of this approach in three tasks:
> network intrusion detection, jet identification at the CERN Large Hadron Collider, and handwritten
> digit recognition using the MNIST dataset.
