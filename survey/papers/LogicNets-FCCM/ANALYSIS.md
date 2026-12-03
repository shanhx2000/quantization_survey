# LogicNets-FCCM — paper notes

**High-Throughput DNN Inference with LogicNets**
Yaman Umuroglu, Yash Akhauri, Nicholas J. Fraser, Michaela Blott (Xilinx Research Labs, Dublin, Ireland)
**FCCM 2020** (2020 IEEE 28th Annual International Symposium on Field-Programmable Custom Computing Machines),
**one-page extended abstract, p. 238** ｜ DOI: **10.1109/FCCM48280.2020.00071**
Publication info verified 2026-12-01 from the archived PDF itself: the running header carries the conference
name, the footer carries "2576-2621/20/$31.00 ©2020 IEEE", the folio 238 and "DOI 10.1109/FCCM48280.2020.00071";
the PDF's embedded `Subject` metadata repeats the conference and the DOI. The team note
(`QuantArchSurvey/venues/FCCM/notes/logicnets-fccm.md`) gives the same page.
**No arXiv version**: arXiv API title search `ti:"High-Throughput DNN Inference with LogicNets"`, 0 results,
2026-12-01 (the same API returns the FPL paper 2004.03021 for `ti:"LogicNets"`, so the search works).
Archived here: the **published IEEE PDF** (Xplore banner "Authorized licensed use limited to: Duke University.
Downloaded on December 01,2026 at 16:57:45 UTC from IEEE Xplore"), 1 page.
Companion: the seven-page FPL 2020 paper [`LogicNets`](../LogicNets/ANALYSIS.md) (arXiv 2004.03021v1), which
extends this abstract ("Extending on our abstract in [8]", FPL §I).

Status: **analysis ready** ｜ Last updated: 2026-12-01
Tags: `LUT-network` `FPGA` `sparsity`
How far it was read: **everything.** One page: both columns line by line; Fig. 1 (a, b) and Table I read from a
200-dpi render, Table I transcribed in full below; the three references checked. There is nothing else to
read: no methods section, no baseline, no training or tool settings.

> Publisher record: https://doi.org/10.1109/FCCM48280.2020.00071
> **There is no arXiv version.** The PDF was downloaded by the human from IEEE Xplore and handed over in the
> top-level `uploads/` folder on 2026-12-01 (`uploads/High-Throughput_DNN_Inference_with_LogicNets.pdf`, copied
> here). It is **not committed** (0.13 MB) and has no public URL.
> Extract text: `python3 extract.py` → `extracted/` (committed, greppable)
>
> **Why this paper is in the survey**: filed 2026-12-01 at the human's request while reading stage 3 T1 of
> `QuantArchSurvey/survey/stage3/t1-into-the-table.md`, subsection **§T1b** ("The table holds a trained
> function — FPGA soft logic"), where it is the `LogicNets-FCCM†` row. It had been judged from its team note
> only ([Notes-005](../../../Claude/notes/Notes-005-stage3-t1b-lut-networks-reading.md)); this file checks that
> judgment against the paper. It is the first publication of LogicNets and the companion of the FPL paper,
> not a second design.

Abbreviations used in this file: **LUT** look-up table (**6:1 LUT** a physical 6-input, 1-output FPGA LUT;
**X:Y LUT** a logical table with X input and Y output bits); **NEQ** neuron equivalent (the trainable PyTorch
neuron); **HBB** hardware building block (the NEQ's Verilog truth table); **β** activation bit-width;
**γ** inputs per neuron (the paper's "connectivity"); **X = γ·β** input bits of one neuron's table;
**JSC** jet substructure classification (CERN LHC L1 trigger task); **NID** network intrusion detection
(UNSW-NB15); **ROC AUC** area under the receiver-operating-characteristic curve; **FC** fully connected;
**BN** batch normalization; **OOC** out-of-context (the network alone, no I/O); **Fmax** maximum clock
frequency; **II** initiation interval; **Q / non-Q** the team TAXONOMY's quantization-oriented test ("swap the
format for plain INT8; what is left?"); **S2 / S3** TAXONOMY stages; **S3T1** stage-3 type T1 (into the table).

---

## Brief

### 1. Motivation
Physics triggers and line-rate packet filtering "may require data processing rates in the millions of samples
per second and sub-microsecond latency". A neuron with quantized inputs and outputs can be enumerated into a LUT
(NullaNet [1]), but the LUT has 2^(γ·β) entries, so this "cannot be applied to most existing DNNs due to dense
connectivity and high activation bitwidth".

### 2. Overview
Co-design the topology instead of converting an existing network: keep γ and β small so each neuron's X:Y table
"maps to at most tens or hundreds of 6:1 FPGA LUTs"; train sparse networks of NEQs (FP32 weights, sum, BN,
quantized ReLU) in PyTorch; convert each NEQ into an HBB truth table in Verilog; synthesize, place and route
with Vivado. Six design points on JSC and NID (Table I), OOC on an `xcvu9p-flgb2104-2-i`.

### 3. Pros and cons
**Pros**: the first publication of the whole-neuron table; Fig. 1a states the mechanism completely (weights,
sum, BN and activation all inside one table); the table size 2^(γ·β) is stated.
**Cons**: one page; no baseline, no training details, no layer widths, no first/last-layer widths; JSC is
reported as ROC AUC, unlike the FPL paper's top-1; five of its six design points differ from FPL's.

### 4. Where it applies
§T1b, as the companion of the FPL LogicNets row (same work, earlier and shorter), not as a separate design.

---

## Conclusions

1. **One table holds one whole quantized neuron.** Fig. 1a draws the NEQ as "FP32 weights" → Σ → "Batch Norm"
   → "Quant ReLU" → "Y-bit output" over "total X bits of input", and its HBB as an X:Y truth table —
   **verified** (Fig. 1a). "It is possible to convert a neuron with quantized inputs and outputs into a lookup
   table (LUT) by evaluating all input-output combinations, as shown in prior work by Nazemi et al. [1].
   However, for a neuron with γ inputs of β-bits each, the LUT has 2^γ·β entries" — **verified** (p. 238).
2. **Contents are produced by enumerating the trained neuron.** "we define and train sparsely-connected neural
   networks in PyTorch and convert the trained networks to netlists in Verilog for synthesis, place and route
   with Vivado" — **verified**; the conversion is `NEQtoHBB(..)` in Fig. 1. That the enumeration is exhaustive
   and lossless is stated in FPL §II-B/§IV-B, not here — **second-hand from the companion**.
3. **Table size is bounded by co-design.** "The key to designing such DNN topologies is to keep the
   connectivity γ and activation bitwidth β small"; "Each NEQ is constrained to have a small number of inputs,
   such that X = γ · β maps to at most tens or hundreds of 6:1 FPGA LUTs" — **verified**. Table I gives
   X = 6 (JSC1), 12 (JSC2, JSC3), 14 (NID1, NID3), 15 (NID2): 64 to 32,768 entries per table — **computed**
   from Table I's β and γ, assuming every layer uses them (the page lists no first/last-layer exceptions; FPL
   does).
4. **No arithmetic is described after the tables.** The deployed network is a "Netlist of configured HBBs"
   (Fig. 1b); no MAC, adder, accumulator or DSP appears on the page — **verified by absence**. "By exposing the
   DNN as a netlist, we are also able to exploit synthesis optimizations in existing EDA tools to further
   compress the DNN to use fewer resources" — **verified**. Input feature quantization and the output class
   decision are not described.
5. **JSC numbers are ROC AUC, not accuracy.** Table I footnote: "JSC accuracy metric is average area under RoC
   curve for all classes." — **verified**. NID is labelled "Accuracy", undefined.
6. **The design points are not FPL's, except one.** NID1 (2-layer FC, β 2, γ 7, 83.88%, 3,586 LUTs, 811 MHz)
   is identical to FPL Table I's NID-S. The other five share β, γ and depth with an FPL row but report
   different LUT counts and clocks (and, for JSC, a different metric) — **verified** against
   [`LogicNets`](../LogicNets/ANALYSIS.md) Table I. **Inferred**: these are an earlier run (FPL calls this page
   "our abstract").
7. **Credit for the idea.** The page attributes the neuron-to-LUT conversion to NullaNet (Nazemi et al., arXiv
   1807.08716) and claims the co-design of γ and β as its own contribution — **verified** (p. 238).

## Method

1. Define NEQs in PyTorch (6:1, 5:2, generic X:Y) that map to HBBs (Fig. 1a).
2. Constrain each NEQ to γ inputs of β bits so X = γ·β is small.
3. Train sparsely connected networks of NEQs (FP32 weights, BN, quantized ReLU) in PyTorch (Fig. 1b).
   Sparsity pattern, optimizer and epochs: **not stated** (FPL §IV-B and §V: fixed random sparsity; Adam,
   1000 epochs).
4. Convert each trained NEQ into an HBB truth table, emit Verilog, synthesize, place and route with Vivado;
   synthesis compresses the netlist further. Vivado version and settings: **not stated**.
5. Target `xcvu9p-flgb2104-2-i`, out of context.

## Key numbers, with their frame

All rows: Table I, `xcvu9p-flgb2104-2-i`, "out-of-context synthesis results", Vivado (version not stated). Whether
LUT counts are post-synthesis or post-route, and whether Fmax is post-route, is not stated. **No baseline.**
JSC metric = **average ROC AUC over classes**; NID metric = "Accuracy" (undefined). Last column: the FPL row with
the same β and γ, from [`LogicNets`](../LogicNets/ANALYSIS.md) Table I (FPL's JSC values are top-1 accuracy).

| Name | Topology | β | γ | X = γβ | Metric | LUT | Fmax | FPL row with the same β, γ (metric / LUT / Fmax) |
|---|---|:-:|:-:|:-:|---|---:|---:|---|
| JSC1 | 4-layer FC | 2 | 3 | 6 | 84.36% AUC | 185 | 1,529 MHz | JSC-S: 67.8% top-1 / 214 / 1,585 MHz |
| JSC2 | 4-layer FC | 3 | 4 | 12 | 87.22% AUC | 12,691 | 471 MHz | JSC-M: 70.6% / 14,428 / 599 MHz |
| JSC3 | 5-layer FC | 3 | 4 | 12 | 90.88% AUC | 34,740 | 383 MHz | JSC-L: 71.8% / 37,931 / 427 MHz (384 MHz in FPL Table II) |
| NID1 | 2-layer FC | 2 | 7 | 14 | 83.88% | 3,586 | 811 MHz | NID-S: 83.88% / 3,586 / 811 MHz — **identical** |
| NID2 | 4-layer FC | 3 | 5 | 15 | 88.44% | 12,162 | 586 MHz | NID-L: 88.68% / 25,050 / 418 MHz |
| NID3 | 4-layer FC | 2 | 7 | 14 | 91.43% | 27,129 | 475 MHz | NID-M: 91.30% / 15,949 / 471 MHz |

"throughput in the hundreds of millions of samples per second" — **verified** as a sentence; **inferred** to
mean one inference per clock at the listed Fmax (the page states neither II nor latency).

## Fairness

- **No comparison at all**: no baseline, no MAC implementation, no prior LUT network. Table I is a sample of the
  design space.
- **Evidence level**: OOC Vivado results on a VU9P; no board run, no power, no latency.
- **Metric**: next to FPL's top-1 (67.8–71.8%), the JSC AUC values look 15–19 points better; they are not
  comparable.
- **JSC1's 1,529 MHz** is beyond what the device's clock network delivers (FPL §V-A says its 1,585 MHz "cannot
  be achieved in practice") — second-hand from the companion.
- **Quote**: the mechanism (Fig. 1a) and the 2^(γ·β) table size. **Do not quote**: JSC AUC values next to any
  top-1 accuracy; 1,529 MHz. For anything quantitative, prefer the FPL paper.

## Cost and requirements

Training from scratch with a custom sparse topology (no stock checkpoint). Table cost is exponential in
X = γ·β (here X ≤ 15). No DSP, BRAM or FF counts are reported.

## Limitations and open questions

- Layer widths, first/last-layer widths and the sparsity pattern are not given.
- Why NID1 alone is identical to an FPL row is not explained (**inferred**: NID-S was not re-run for FPL).
- **Inferred, worth a note in the FPL entry**: FPL Table II's 384 MHz for JSC-L is within 1 MHz of JSC3's 383 MHz
  here, while FPL Table I says 427 MHz — Table II may reuse this earlier run. Not resolvable from the two papers.
- Fig. 1a labels the truth table's output columns `out1 … outX` although the HBB is X:Y (a figure typo).
- FPL's Figs. 5–6 plot JSC "Accuracy %" at 83–90%; the JSC AUC values here (84.36–90.88%) fall in that range,
  which supports, but does not prove, the reading in [`LogicNets`](../LogicNets/ANALYSIS.md) that those figures
  plot AUC — **inferred**.

## Relation to other entries

- [`LogicNets`](../LogicNets/ANALYSIS.md) (FPL 2020): the full paper of the same work. It adds the cost model
  (Eq. 1), the X ≤ 15 bound, Table II's baselines and the lossless-enumeration claim.
- [`LUTNet`](../LUTNet/ANALYSIS.md) (FCCM 2019): the operator-only table that LogicNets generalises to a whole
  neuron (the contrast is drawn in FPL, not here).
- [`LUTSynthDC`](../LUTSynthDC/ANALYSIS.md) (FCCM 2024): logic synthesis of LogicNets neuron tables, Fraser
  co-author, on retrained LogicNets networks.
- [`PolyLUT`](../PolyLUT/ANALYSIS.md), [`NeuraLUT`](../NeuraLUT/ANALYSIS.md), [`AmigoLUT`](../AmigoLUT/ANALYSIS.md):
  successors built on the same whole-neuron table.
- NullaNet (Nazemi et al., arXiv 1807.08716): cited here as the origin of neuron-to-LUT conversion; not in the
  corpus.
- Team repo: row in `QuantArchSurvey/venues/FCCM/README.md` (owner Wei); `LogicNets-FCCM†` in
  `QuantArchSurvey/survey/stage3/t1-into-the-table.md` §T1b; "LogicNets (2020, FCCM)" in
  `QuantArchSurvey/survey/lut.md`.

## Survey placement (stage 3 T1)

Current row (§T1b): `LogicNets-FCCM†` · `Q` · `S3` · stage type `—` · "One-page extended abstract. Low-fan-in
neurons compiled to truth tables".

- **Subsection: right, as a companion, not as a design of its own.** Same four authors, same method and figure
  as FPL; FPL §I calls it "our abstract". For a row of its own: it is the first publication. Against: it adds no
  mechanism, and one of its six design points is FPL's NID-S verbatim. Notes-005 S-1 (fold into the FPL row, or
  keep it with `S3T1` and an AUC warning) stands; add "NID1 = FPL NID-S" if the row is kept.
- **Path `S3` (native)**: test (b) holds — multiply, sum, BN and activation are inside the X:Y table (Fig. 1a)
  and no arithmetic follows the tables (Conclusion 4), so there is nothing to return to (`S3`, not `S3→S2`).
  Test (a) fails (β-bit codes are ordinary numbers). lut.md's history line "LogicNets was `S2` at FCCM'20" has
  no support on this page: it describes no arithmetic datapath.
- **Q**: swap β for plain INT8 and X = 8γ ≥ 24 bits even at γ = 3 (16.8M entries per neuron); the mechanism
  disappears. Choosing β jointly with γ is the stated contribution. Against: the quantizer itself is not
  designed here. `Q` stands.
- **Stage type**: `S3T1` (Notes-005 S-8 stands). **Level** `ALGO+ARCH`.

## Venue note check

`QuantArchSurvey/venues/FCCM/notes/logicnets-fccm.md` (reader Wei, 2026-09-25). **No factual errors found.**
Correct: p. 238; xcvu9p; the NEQ→HBB flow; FP32 training weights, BN, quantized ReLU; 2^(γβ); 2-/3-bit
activations; JSC2 87.22% / 12,691 LUTs / 471 MHz and JSC3 90.88% / 34,740 / 383 MHz, **explicitly labelled
average ROC AUC**; OOC; no matched baseline.
Omissions and slips:
- Quotes two of six rows; omits the three NID rows and the fact that NID1 equals FPL's NID-S exactly while the
  other rows match no FPL row.
- Does not record that the page credits NullaNet [1] with converting quantized neurons into LUTs.
- No DOI (10.1109/FCCM48280.2020.00071, printed on the page).
- Calls it "the poster" once; the PDF calls it an extended abstract.
- "neuron fan-in from 3 to 7" is γ. The page itself says "connectivity" and never "fan-in", but FPL uses
  "fan-in" for γ too (§IV-B, §V), so this is not an error.

## For the note

**§1**: First, one-page publication of LogicNets: sparse NEQs (FP32 weights, sum, BN, quantized ReLU) with γ
inputs of β bits are enumerated into X:Y truth tables (X = γβ ≤ 15) and synthesized as a pure LUT netlist; six
OOC design points on xcvu9p; JSC in average ROC AUC. Same work as FPL'20.
**Axes**: unchanged — `ALGO+ARCH`, `Q`, `LUT`, `S3`; stage type `S3T1` (proposed).

## Abstract (verbatim)

The page is itself the extended abstract; there is no separate abstract. Its opening paragraphs (p. 238):

> Deep Neural Networks (DNNs) have a wide application scope beyond computer vision tasks, promising to replace
> manual algorithmic implementations in applications ranging from large-scale physics experiments to
> next-generation network security. Such applications may require data processing rates in the millions of
> samples per second and sub-microsecond latency, which is possible with customized FPGA or ASIC
> implementations. We present a novel method called LogicNets for co-design of DNN topologies and hardware
> circuits that maps to a very efficient FPGA implementation to address the needs of such applications.
>
> It is possible to convert a neuron with quantized inputs and outputs into a lookup table (LUT) by evaluating
> all input-output combinations, as shown in prior work by Nazemi et al. [1]. However, for a neuron with γ
> inputs of β-bits each, the LUT has 2^γ·β entries and this technique cannot be applied to most existing DNNs
> due to dense connectivity and high activation bitwidth. Instead of mapping existing neural networks to LUTs,
> we propose to co-design DNN topologies in a way that avoids intractibly large LUTs. The key to designing such
> DNN topologies is to keep the connectivity γ and activation bitwidth β small.
