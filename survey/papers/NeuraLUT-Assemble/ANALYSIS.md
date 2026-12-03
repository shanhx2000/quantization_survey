# NeuraLUT-Assemble — paper notes

**NeuraLUT-Assemble: Hardware-aware Assembling of Sub-Neural Networks for Efficient LUT Inference**
Marta Andronic, George A. Constantinides (Imperial College London)
**FCCM 2025**, pp. 208–216 ｜ DOI: **10.1109/FCCM62733.2025.00077**
Publication info: DOI and pages from the Crossref API, 2026-12-01 (second-hand: the PDF, the arXiv record
and the team note give none).
Archived here: **arXiv 2504.00592v1** (the only version; the one the team note cites; not compared with
the IEEE version) ｜ 9 pages

Status: **analysis ready** ｜ Last updated: 2026-12-01
How far it was read: **everything**, by a reading agent on 2026-12-01 (§I–§V, Tables I–IV, Figs. 1–5).
This file was compiled by the coordinating agent from that agent's report.

> Original: https://arxiv.org/abs/2504.00592v1
> The PDF is **not committed** (0.5 MB). Re-download: `curl -sSL -o 2504.00592v1.pdf https://arxiv.org/pdf/2504.00592v1`
> Extract text: `python3 extract.py` → `extracted/` (committed, greppable)
> arXiv `comments`: empty ｜ `journal_ref`: empty
>
> **Why this paper is in the survey**: filed 2026-12-01 at the human's request while reading stage 3
> **§T1b** of `QuantArchSurvey/survey/stage3/t1-into-the-table.md`. It builds a wide neuron as a tree of
> small tables, so each table stays at about 6 address bits.

Abbreviations: **L-LUT** logical table; **F** fan-in per tree node; **β** bits per input; **JSC** jet
substructure classification (CERNBox and OpenML variants); **NID** network intrusion detection;
**ADP** area-delay product; **QAT** quantization-aware training.

---

## Conclusions

1. **A wide neuron becomes a fixed tree of small enumerated tables** whose input mapping is learned
   (Fig. 2; §II-F, Fig. 3) — **verified**. Halving F takes the square root of the table size at the
   price of about 3× more nodes (p. 4) — **verified**.
2. **No adder is exposed.** The tree-level skip path is "entirely hidden within the L-LUT synthesizable
   Boolean function" (p. 4), explicitly contrasted with PolyLUT-Add, which "relies on LUTs to perform the
   summation" (p. 3) — **verified**. Native `S3`; the strongest case in the line. **Inferred:** the tree
   sits where a wide neuron's adder tree would be, but every node is a learned table.
3. **Tables are tiny.** MNIST: β = 1, F = 6 → 64 entries (one LUT6 per output bit). JSC-CERNBox: 8-bit
   inputs with F = 1, then 4-bit with F = 2 → 256 entries (Table II) — **verified**.
4. **The headline numbers were partly not reproduced** by a later paper: HGQ-LUT (arXiv 2604.22293v1,
   §V-C, Table II) re-ran the code and reports CERNBox 74.9%, 8,819 LUTs, **10.3 ns** (vs 5.7 ns
   reported) and OpenML 75.5% (vs 76.0%), and says the test set was used for model selection —
   **second-hand**, from HGQ-LUT.

## Method

Fixed trees of nodes; dense pre-training with a hardware-aware group regularizer → structured pruning to
choose each node's inputs → retraining (§II-F, Fig. 3). Activations are removed inside the tree except at
its last layer, giving a linear skip path from tree input to output (Fig. 1). QAT with per-layer bit widths
(input, inner, output: e.g. 8/4/8-bit on JSC-CERNBox), then enumeration of each node (a NeuraLUT MLP,
L = 2, N = 64). Registers after every layer or every 3 layers, with Vivado retiming (Table III).
Training precision inside nodes: "dense, full-precision sub-networks" (p. 2).

## Key numbers, with their frame

Post-place-and-route, out-of-context; accuracy from software (Table IV).

| Setting | Task | Metric | Baseline | Result | Source |
|---|---|---|---|---|---|
| JSC-CERNBox | JSC | acc / LUTs / latency | NeuraLUT 92,357 LUTs, 14 ns; AmigoLUT-NeuraLUT 74.4%, 42,742 LUTs, 9.6 ns | 75.0%, 8,539 LUTs, 5.7 ns; ADP 26× vs NeuraLUT, 8.42× vs AmigoLUT | Table IV |
| MNIST | MNIST | acc / LUTs / latency | NeuraLUT 96% | 97.9%, 5,070 LUTs, 2.1 ns (62× ADP, not at equal accuracy) | Table IV |
| NID | UNSW-NB15 | acc / LUTs / latency | — | 93.0%, 91 LUTs, 1.4 ns | Table IV |
| 2-input vs 4-input nodes | ablation | area, accuracy | 4-input nodes | 26× less area for < 0.5 pp | Fig. 5 |

## Cost and requirements

Dense pre-training, pruning and retraining (three phases); enumeration; Vivado with retiming.

## Limitations and open questions

- Reported Fmax 849–1,471 MHz exceeds the device's global clock limit; the paper concedes this.
- "PolyLUT [9]" rows in Table IV are the extended 2025 PolyLUT (arXiv 2501.08043), not the FPT'23 paper.
- Reproduction gap reported by HGQ-LUT (Conclusion 4).

## Survey placement (stage 3 T1)

Current row: Q · `S3` · stage type `—` · §T1b. **Right subsection; native `S3`. Proposed stage type
`S3T1`.** If AmigoLUT keeps `S2T2` for its mixed interface widths, the same evidence exists here
(8/4/8-bit; the abstract says "mixed-precision techniques"); treat the two consistently. Q is the
strongest of the line: the βF budget is the contribution, and INT8 interfaces at F = 2 would need 2^16
entries per node.

## Venue note check (`QuantArchSurvey/venues/FCCM/notes/neuralut-assemble.md`)

- Numbers are correct, and its HGQ-LUT caveat checks out against HGQ-LUT's own text.
- **Error:** says training precision is "Unspecified"; the paper says "dense, full-precision sub-networks" (p. 2).
- Omits the stage type (hence `—` in the T1 row), the per-node table sizes (64 or 256 entries, F = 1 input
  layers), and that Table IV's PolyLUT is the 2025 version.

## Relation to other entries

[NeuraLUT](../NeuraLUT/ANALYSIS.md) is the node; [PolyLUT](../PolyLUT/ANALYSIS.md) and AmigoLUT (FPGA'25,
team note only) are the baselines; [HGQ-LUT](../HGQ-LUT/ANALYSIS.md) re-runs it.

## Abstract (verbatim)

> Efficient neural networks (NNs) leveraging lookup tables (LUTs) have demonstrated significant
> potential for emerging AI applications, particularly when deployed on field-programmable gate arrays
> (FPGAs) for edge computing. These architectures promise ultra-low latency and reduced resource
> utilization, broadening neural network adoption in fields such as particle physics. However,
> existing LUT-based designs suffer from accuracy degradation due to the large fan-in required by
> neurons being limited by the exponential scaling of LUT resources with input width. In practice, in
> prior work this tension has resulted in the reliance on extremely sparse models. We present
> NeuraLUT-Assemble, a novel framework that addresses these limitations by combining mixed-precision
> techniques with the assembly of larger neurons from smaller units, thereby increasing connectivity
> while keeping the number of inputs of any given LUT manageable. Additionally, we introduce skip-
> connections across entire LUT structures to improve gradient flow. NeuraLUT-Assemble closes the
> accuracy gap between LUT-based methods and (fully-connected) MLP-based models, achieving competitive
> accuracy on tasks such as network intrusion detection, digit classification, and jet classification,
> demonstrating up to $8.42\times$ reduction in the area-delay product compared to the state-of-the-
> art at the time of the publication.
