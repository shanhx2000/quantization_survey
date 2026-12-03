# AmigoLUT — paper notes

**Greater than the Sum of its LUTs: Scaling Up LUT-based Neural Networks with AmigoLUT**
Olivia Weng (UC San Diego), Marta Andronic (Imperial College London), Danial Zuberi (UC San Diego), Jiaqing Chen
(Arizona State University), Caleb Geniesse (Lawrence Berkeley National Laboratory), George A. Constantinides
(Imperial College London), Nhan Tran (Fermi National Accelerator Laboratory), Nicholas J. Fraser (AMD Research and
Advanced Development, Dublin), Javier Mauricio Duarte, Ryan Kastner (UC San Diego)
**FPGA 2025** (2025 ACM/SIGDA International Symposium on Field Programmable Gate Arrays, FPGA '25, February 27 –
March 1, 2025, Monterey, CA, USA), pp. 25–35 ｜ DOI: **10.1145/3706628.3708874**
Publication info checked 2026-12-01. Venue, dates, DOI, "ACM ISBN 979-8-4007-1396-5/25/02" and "11 pages" are
printed on p. 1 of the archived PDF (ACM Reference Format block and first-page footer) — **verified**. The page
range 25–35 is **second-hand**: the reference lists of three archived papers ([`KANELE`](../KANELE/ANALYSIS.md)
[47], [`HGQ-LUT`](../HGQ-LUT/ANALYSIS.md) [8], [`TeLLMe`](../TeLLMe/ANALYSIS.md) [13]); 11 pages is consistent.
**No arXiv version**: arXiv API title searches `ti:"AmigoLUT"` and `ti:"Greater than the Sum of its LUTs"`,
0 results, 2026-12-01.
Archived here: an **open-access copy from eScholarship (University of California), not the ACM Digital Library
file** — filename `qt6v04460t_noSplash_c5331be0d99ad6edeb0673048ae929c3.pdf` (eScholarship item qt6v04460t with
its splash page removed; the same URL the team note links). It is the ACM camera-ready layout (acmart; DOI and
"Creative Commons Attribution International 4.0 License" block on p. 1; created 2025-01-06) with no ACM DL banner.
**Not compared with the ACM DL version**; same DOI, licence and layout suggest the same content (**inferred**).
11 pages; page citations are PDF pages 1–11 (the copy prints no folios).

Status: **analysis ready** ｜ Last updated: 2026-12-01
Tags: `LUT-network` `FPGA` `ensemble` `QAT` `I/O-quantization` `adder-tree`
How far it was read: **everything** (11 pages). §1–§6 line by line; Tables 1–4 transcribed where used; Fig. 7
(the architecture) from a 200-dpi render; Figs. 1–3, 8, 9, 12–14 (bitmap plots) for trends only — numbers come
from the text and Table 4; Figs. 4–6 and 10–11 (diversity plots) for their stated conclusions only; references
skimmed.

> Publisher record (not fetched): https://doi.org/10.1145/3706628.3708874
> **There is no arXiv version.** The PDF was handed over by the human in the top-level `uploads/` folder on
> 2026-12-01 (`uploads/qt6v04460t_noSplash_c5331be0d99ad6edeb0673048ae929c3.pdf`, copied here). It is **not
> committed** (6.9 MB). Code: https://github.com/KastnerRG/amigolut (stated on p. 2; not checked).
> Extract text: `python3 extract.py` → `extracted/` (committed, greppable)
>
> **Why this paper is in the survey**: filed 2026-12-01 at the human's request while reading stage 3 T1 of
> `QuantArchSurvey/survey/stage3/t1-into-the-table.md`, subsection **§T1b**, where it is the `AmigoLUT` row
> (`S3→S2`). It had been judged from its team note only
> ([Notes-005](../../../Claude/notes/Notes-005-stage3-t1b-lut-networks-reading.md)). It is the §T1b record that
> scales capacity by **replicating tables and adding their outputs**, i.e. the table family buying back an
> adder.

Abbreviations used in this file: **LUT** look-up table (**LUT6** six-input FPGA LUT); **NN** neural network;
**Mi** ensemble member i; **N** ensemble size; **I/O** input/output; **MAC** multiply-accumulate; **QAT**
quantization-aware training (here Brevitas); **JSC** jet substructure classification (5 classes); **HGCal**
CMS high-granularity endcap calorimeter compression (autoencoder); **EMD** earth mover's distance (lower is
better); **DER** disagreement-error ratio; **DWN** differentiable weightless neural network; **OOC** out-of-context;
**Fmax** maximum clock frequency; **β** bits per input; **F** inputs per neuron (Table 3's "fan-in"); **X = β·F**
table index bits; **Q / non-Q** the team TAXONOMY's quantization-oriented test; **S2 / S3** TAXONOMY stages;
**S3T1** stage-3 type T1 (into the table); **S2T1 / S2T2** stage-2 types granularity / mixed precision.

---

## Brief

### 1. Motivation
LUT-based NNs (LogicNets, PolyLUT, NeuraLUT) cost Ω(2^n) LUTs in neuron fan-in n = synapses × bit-width, so
growing a network to gain accuracy runs out of LUTs and latency. Weak, sparse, quantized models are good
ensemble members.

### 2. Overview
Compare averaging, bagging and AdaBoost on LogicNets for MNIST, JSC and HGCal (averaging wins; diversity plots
and DER explain why). Map averaging ensembles to the FPGA without per-member floating-point rescaling: one shared
input quantizer (6-bit, offline), member-specific requantization in LUT6s, an extra output layer that puts every
member on the same output quantization scheme, and adders that sum the members. Evaluate ensembles of LogicNets,
PolyLUT and NeuraLUT members, OOC place-and-route on a VU9P.

### 3. Pros and cons
**Pros**: LUTs grow linearly with members; latency nearly flat up to large ensembles; I/O cost included (except
the shared 6-bit input quantizer); a reusable framework over three base families.
**Cons**: loses to DWN at every JSC and MNIST point and concedes it; its largest wins are against LogicNets;
prior-work rows are quoted, not re-run; the reduction's width and the ÷N are not described.

### 4. Where it applies
§T1b, as a design whose tables are inherited and whose own contribution is the reduction after them and the
quantizer sharing around them.

---

## Conclusions

1. **What one table holds: an unchanged member table.** "We evaluate AmigoLUT on LogicNets, PolyLUT, and
   NeuraLUT, creating ensembles with them as base models" (§2.2) — **verified**. Table 3: JSC members use β = 2,
   F = 3, so X = 6 (64 entries; one LUT6 per output bit); JSC NeuraLUT-S's first layer β = 4, F = 3 (X = 12);
   MNIST members 1 × 8 or 2 × 4 (X = 8); HGCal members up to about 12–15 bits (Table 3 does not make the
   per-layer pairing of widths and fan-ins explicit — **inferred**). The paper defines fan-in as "number of
   synapses × synapse bitwidth" (abstract), but Table 3's "fan-in" columns are synapse counts.
2. **Capacity grows by replication.** "creating ensembles of smaller LUT-based NNs that scale linearly with
   respect to the number of models" (abstract); "adding more ensemble members increases the accuracy, resulting
   in a linear increase in LUTs" (§5.2, p. 9) — **verified**.
3. **Training averages; members are trained jointly.** "we randomly initialize each model's weights differently
   and backpropagate the averaged outputs of the ensemble through each model, training the models dependently
   together as one" (§2.1, p. 2) — **verified**. Brevitas QAT (§4). Averaging beat bagging and AdaBoost
   (§3.1, Figs. 1–3), except MNIST_L, where "bagging performs the best, but only outperforms averaging by
   0.14%" (pp. 3–4) — **verified**.
4. **In hardware the reduction is a sum.** "At the output, AmigoLUT implements an extra NN layer that quantizes
   each ensemble member's outputs to the same precision so that they can be summed together efficiently on an
   FPGA" (§5, p. 7); "By quantizing the outputs using the same scaling factor, we would only need to sum the
   ensemble member's outputs to get the final result" (§4, p. 6); Fig. 7 (right) draws one "+" per output —
   **verified**. **Not described**: division by N (irrelevant to a classification arg-max — **inferred**), the
   adder width, signedness, and what follows the adders (Fig. 7 draws a column of LUT quantizers after the "+";
   the text is silent). **Inferred**: the sum is integer (all members share one quantization scheme) and needs
   at least b + ⌈log2 N⌉ bits for b-bit member outputs — 6 bits for 16 JSC members at 2 bits, 10 bits for 16
   HGCal members at 6 bits, if the common output width equals the members' last-layer width in Table 3.
   DSP = 0 and BRAM = 0 in every design (Table 4), so the adders are fabric logic.
5. **Why a sum and not a MAC.** Brevitas "learns a floating point scaling factor" and zero-point per quantizer;
   with unique quantizers "we would need to scale each model's output by the floating point scaling factor
   Brevitas learns. This requires multiplication using either DSPs or LUTs … combining all ensemble outputs
   requires implementing multiply-accumulate (MAC) operations" (§4, p. 6) — **verified**. Sharing every quantizer
   removes the MAC but costs accuracy: eight JSC_S members gain 2.1% with unique and 0.8% with shared quantizers;
   for HGCal_S, shared quantizers give EMD 1.792 against a single model's 1.589 (§4, p. 7; the paper's wording
   "reduces HGCal_S's EMD by 35% to 1.792" is self-contradictory — EMD rose) — **verified**. The hybrid stays
   within 1% of unique quantizers on MNIST and JSC (§5.1) — **verified**. This is a **scale-sharing
   (granularity) design**.
6. **Nothing else is arithmetic.** Member requantizers are tables: "each ensemble member's input neuron can be
   quantized uniquely with a single LUT6 per bit" (§5); Fig. 7 caption: "only two LUT6 to the lower 2-bit
   precision" — **verified**. The shared input quantizer is offline: "we assume that the AmigoLUT inputs are
   similarly quantized to 6 bits offline; however, we do add the hardware required to quantize those 6 bits into
   say unique 2 bit inputs for each ensemble member" (§5.2, p. 9) — **verified**. The output decision is not
   described.
7. **It does not beat the state of the art, and says so.** "Although AmigoLUT does not achieve higher accuracy or
   lower LUT usage than recent state-of-the-art work [5, 16] …" (§1, p. 2) — **verified**. In Table 4, DWN
   dominates every AmigoLUT point on JSC and MNIST.
8. **Fmax beyond the device.** "Most FPGA devices do not provide a 1 GHz clock, so in a real system we would be
   limited by the global clock network, which is around ∼800 MHz for the VU9P device we target" (p. 9) —
   **verified**.

## Method

1. Base models from LogicNets, PolyLUT or NeuraLUT, chosen by architecture search (Table 3); every member has the
   same structure and different weights.
2. Train N members jointly with Brevitas QAT, backpropagating the averaged output (§2.1).
3. Inputs quantized once to 6 bits (shared, offline); each member's input neuron re-quantizes to its own width
   with one LUT6 per output bit; an extra output layer quantizes every member's outputs to one common scheme;
   one adder per output sums the N members (§5, Fig. 7).
4. Enumerate each member into tables as its base method does; Vivado 2020.2, `Flow_PerfOptimized_high`, OOC
   synthesis and place-and-route on `xcvu9p-flgb2104-2-i` (§5.2).

## Key numbers, with their frame

Table 4 unless stated: VU9P, Vivado 2020.2, OOC synthesis + place-and-route; LUT/FF post-route; latency in ns;
JSC and MNIST accuracy (top-1 presumably; not defined), HGCal EMD (lower is better). Prior-work rows are
**published numbers quoted from those papers** (PolyLUT 12,436 LUTs / 5 ns and NeuraLUT 4,684 / 3 ns,
54,798 / 12 ns match those papers' tables in this archive); LogicNet rows are the authors' own models.

| Setting | Task | Metric | Baseline | Result | Source |
|---|---|---|---|---|---|
| 16 × NeuraLUT-XS (β 2, F 3; 64-5 neurons) | JSC | acc / LUT / latency / Fmax | NeuraLUT 72%, 4,684 LUT, 3 ns; LogicNet-L 73.1%, 36,415, 6 ns; DWN 73.7%, 134, 3.7 ns | **72.9%, 1,243 LUT, 5.0 ns, 1,008 MHz** (3.8× fewer LUTs, 1.7× slower than NeuraLUT) | Table 4 |
| 4 × NeuraLUT-XS | JSC | same | PolyLUT-Add 72%, 895 LUT, 4 ns | 71.1%, 320 LUT, 3.5 ns, 1,445 MHz | Table 4 |
| 32 × NeuraLUT-S | JSC | same | NeuraLUT 75%, 92,357, 14 ns; DWN 76.3%, 6,302, 14.4 ns | 74.4%, 42,742 LUT, 9.6 ns | Table 4 |
| 4 × NeuraLUT; 2 × LogicNet-XS | MNIST | same | NeuraLUT 96%, 54,798, 12 ns; DWN 97.8%, 2,092, 9.2 ns | 95.5%, 16,081, 7.6 ns; 94.7%, 9,711, 12.3 ns | Table 4 |
| 2 / 16 × LogicNet-S | HGCal | EMD / LUT / latency | LogicNet-L 1.407, 32,529, 12.2 ns | 1.386, 26,400, 15.6 ns / **1.270, 195,724 (6.0×), 24.0 ns** | Table 4 |
| Ensembling method, averaging vs bagging / AdaBoost | JSC-S; MNIST_XS ×16; HGCal_S ×32 | Δacc; ΔEMD | single member | +4.1% vs ≤ 1.8 / ≤ 0.4%; +4.4% vs 3.6 / 3.1%; −28% vs −5 / −9% | §3.1, Figs. 1–3 |
| I/O quantizers, 8 × JSC_S | JSC | Δacc vs one member | — | unique +2.1%, shared +0.8% | §4, p. 7 |

## Fairness

- **Evidence level**: OOC synthesis and place-and-route; no board run, no power.
- **Cross-paper rows**: PolyLUT, NeuraLUT, PolyLUT-Add and DWN are quoted from their papers, not re-run here.
- **The large ratios are against LogicNets.** 36,415 / 1,243 ≈ 29× compares a NeuraLUT-XS ensemble with a
  standalone LogicNet; against standalone NeuraLUT at 72% it is 3.8× fewer LUTs at 1.7× the latency. The paper's
  like-for-like claim ("over an order of magnitude drop in LUT utilization when comparing a standalone LogicNet
  versus AmigoLUT-LogicNet at 72% accuracy", p. 9) exists only as a plot (Fig. 12).
- **I/O**: the 6-bit input quantizer is assumed offline, as in prior work; member requantization is included;
  the output stage beyond the adders is not described.
- **Fmax** above ~800 MHz (1,008, 1,445 MHz) is not achievable in a system (p. 9).
- **Quote**: JSC 72.9%, 1,243 LUTs, 5.0 ns, next to NeuraLUT 72% / 4,684 / 3 ns and DWN 73.7% / 134 / 3.7 ns.
  **Do not quote**: "29×" without the base-model change; Fmax over 800 MHz; the abstract's "order of magnitude"
  without its LogicNets frame.

## Cost and requirements

- Joint QAT of N members (N up to 64 in Fig. 12) from scratch; architecture search (nearly 500 LogicNets models
  for HGCal, p. 10).
- LUTs scale linearly with N; latency roughly flat up to large ensembles on JSC, but doubles from 2 to 16
  members on HGCal (15.6 → 24.0 ns).
- Accumulator: one adder per output, width not stated (Conclusion 4).

## Limitations and open questions

- The adder width, the ÷N and the post-adder stage are not described.
- §3.1 gives two MNIST_XS gains, +4.4% "at ensemble size 16" and +4.9% (size not stated) — **inferred**: different
  ensemble sizes.
- Diversity plots use n = 50 samples, DER n = 680 (§3.2); qualitative.
- Every member has the same architecture; heterogeneous ensembles are not tried.
- Whether the extra output layer is enumerated into LUTs is drawn (Fig. 7 legend: "LUT quantizer") but not
  stated in the text.

## Relation to other entries

- [`LogicNets`](../LogicNets/ANALYSIS.md), [`PolyLUT`](../PolyLUT/ANALYSIS.md), [`NeuraLUT`](../NeuraLUT/ANALYSIS.md):
  the base models whose tables are ensembled.
- [`NeuraLUT-Assemble`](../NeuraLUT-Assemble/ANALYSIS.md) compares against AmigoLUT-NeuraLUT and describes it as
  computing "the average of the outputs of all members" (NLA p. 3) — the hardware here sums.
- [`KANELE`](../KANELE/ANALYSIS.md) and [`HGQ-LUT`](../HGQ-LUT/ANALYSIS.md) quote its Table 4 rows (second-hand there).
- [`SparseLUT`](../SparseLUT/ANALYSIS.md): another way to add capacity at a fixed table size (which inputs a table
  sees).
- PolyLUT-Add (sums PolyLUT tables with LUT adders) and ULEEN (ensembles weightless NNs by summing outputs) are the
  closest "sum after the tables" designs (§2.2); not filed here.
- Team repo: row in `QuantArchSurvey/venues/FPGA/README.md` (owner Wei); §T1b of
  `QuantArchSurvey/survey/stage3/t1-into-the-table.md`; `QuantArchSurvey/survey/lut.md`.

## Survey placement (stage 3 T1)

Current row (§T1b): `AmigoLUT` · `Q` · `S3→S2` · `S3T1 · S2T1 · S2T2`.

- **Subsection: right, as a design.** It is a place-and-routed architecture (members, requantizers, output layer,
  adders), not a tool. Its tables are inherited; its own content is the arithmetic after them and the quantizer
  sharing around them.
- **Path `S3→S2`: supported.** The members are native `S3` (whole-neuron tables, test (b)); their outputs are
  ordinary fixed-point codes on one common scale, summed by adders (Conclusion 4). Whether this family's
  reductions are written `S3→S2` or `S3` is Notes-005 S-3's single decision; the fact itself is verified.
- **`S2T1` (granularity): well supported** — more than "defensible". §4, "Quantization Architecture Tradeoffs",
  is a who-shares-a-scale study: unique per-member scales (need a MAC), one shared scale (accuracy loss), hybrid
  (shared input, member-specific requantization, common output scale).
- **`S2T2` (mixed precision): weak.** The 6-bit → 2-bit member requantization is the paper's own, but the mixed
  widths otherwise come from the base models.
- **Q: leaning yes.** For: §4–5's scale sharing is a quantization decision and disappears under a plain-INT8
  swap with one common scale; the members could not be tables at INT8 at all. Against: two of three
  contributions (the ensembling comparison and the diversity analysis, §3) are format-agnostic.

## Venue note check

`QuantArchSurvey/venues/FPGA/notes/amigolut.md` (reader Wei, 2026-09-21; type recheck 2026-10-13). Correct:
Table 4 numbers quoted (72.9% / 1,243 LUTs; 73.1% / 36,415; 71.1%; 74.4%; 5.0 vs 6.0 ns; HGCal 1.407 → 1.270;
DSP = BRAM = 0); Table 3 widths; Brevitas FP scales and zero-points; offline 6-bit inputs; Vivado 2020.2 OOC; the
~800 MHz clock caveat; "accumulator width Unspecified" (accurate — the paper gives none).
Errors and omissions:
- **"DWN and PolyLUT-Add remain better at some high-accuracy points"** understates it: DWN dominates every
  AmigoLUT point on JSC and MNIST in Table 4 (73.7% at 134 LUTs; 76.3% at 6,302; MNIST 97.8% at 2,092), and the
  paper concedes it does not beat [5, 16] (p. 2).
- **"approximately 29x reduction"** compares across base models (NeuraLUT-XS ensemble vs LogicNet-L). Against
  standalone NeuraLUT at 72%: 3.8× fewer LUTs, 1.7× higher latency.
- **"Is the comparison fair? Yes"** is too generous: the prior-work rows are quoted, not re-run.
- Omits the HGCal cost: 16 members use 6.0× the LUTs and 2× the latency of LogicNet-L.
- "retrains a common-format output layer" — the paper says "implements an extra NN layer"; "retrains" is not in
  the paper.
- "Averaging gives the best accuracy" — except MNIST_L (bagging +0.14%).
- "The measured core" — nothing is measured on a board; OOC place-and-route.
- No DOI (10.1145/3706628.3708874, printed on p. 1) or pages (25–35).
- The stage-type text "supporting T1" means `S2T1` but reads like `S3T1` (wording, not a paper claim).

## For the note

**§1**: Averaging ensembles of small LogicNets / PolyLUT / NeuraLUT networks, trained jointly; one shared 6-bit
input quantizer, member-specific LUT6 requantizers and a common output scale let the members' outputs be summed
by plain adders instead of rescaled by MACs. JSC 72.9% at 1,243 LUTs, 5.0 ns (VU9P, OOC), against NeuraLUT's 72% at
4,684 LUTs, 3 ns; DWN dominates.
**Axes**: `ALGO+ARCH`, `Q` (leaning; §4–5), data type as the team note, `S3` scope, path `S3→S2`, stage type
`S3T1 · S2T1` (`S2T2` weak).

## Abstract (verbatim)

> Applications like high-energy physics and cybersecurity require extremely high throughput and low latency
> neural network (NN) inference. Lookup-table-based NNs address these constraints by implementing NNs as lookup
> tables (LUTs), achieving inference latency on the order of nanoseconds. Since LUTs are a fundamental FPGA
> building block, LUT-based NNs efficiently map to FPGAs. LogicNets (and its successors) form one class of
> LUT-based NNs that target FPGAs, mapping neurons directly to LUTs to meet low latency constraints with minimal
> resources. However, it is difficult to build larger, more performant LUT-based NNs like LogicNets because LUT
> usage increases exponentially with respect to neuron fan-in (i.e., number of synapses × synapse bitwidth). A
> large LUT-based NN quickly runs out of LUTs on an FPGA. Our work AmigoLUT addresses this issue by creating
> ensembles of smaller LUT-based NNs that scale linearly with respect to the number of models. AmigoLUT improves
> the scalability of LUT-based NNs, reaching higher throughput with up to an order of magnitude fewer LUTs than
> the largest LUT-based NNs.
