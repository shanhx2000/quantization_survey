# Notes-005 — Stage 3 §T1b (LUT networks): the twelve records read, and their categories re-checked

*Created 2026-12-01 at the human's request ("read papers in T1b … provide me another note to process those
papers, summary, and rethink if their category is correct or not. Examine their notes under
QuantArchSurvey"). Companion: [Notes-004](Notes-004-stage3-t1a-owner-reading-checked.md) (the §T1a FPGA rows).
Slides: the "Into the Table: T1 Paper Reading" deck, section "T1b".*

**Scope.** The twelve rows of §T1b, *"The table holds a trained function — FPGA soft logic (12)"*, in
`QuantArchSurvey/survey/stage3/t1-into-the-table.md`, their team notes under `QuantArchSurvey/venues/`
(FCCM, FPL, FPT, FPGA; owner Wei) and the family page `QuantArchSurvey/survey/lut.md`.
**Nothing in `QuantArchSurvey/` was edited** (it is read-only for agents, AGENT-GUIDE §0b). Every change
below is a suggestion, marked **▶ S-n**, for the human to apply or to pass to the row owner.

**How it was read.** Nine papers were read in full from arXiv and filed in `survey/papers/` (one directory
each, `analysis ready`). The other three have no arXiv version and were first judged from their team notes:
LogicNets-FCCM, LUTSynthDC, AmigoLUT. **Update 2026-12-01 (later the same day):** the human uploaded all
three. They were filed and read in full: the published IEEE page for LogicNets-FCCM, an author manuscript for
LUTSynthDC, the eScholarship open-access copy for AmigoLUT. Their entries below now rest on the full text, and
the three corrections that followed are marked *corrected after the full read*.
Reading was done by three reading agents and checked by the coordinating agent against their reports; each
paper's evidence, with page and section references, is in its `ANALYSIS.md`.

Abbreviations: **LUT** look-up table (L-LUT: a logical table in a network; LUT6: a physical 6-input FPGA LUT);
**F** fan-in, inputs per table; **β** bits per input; **K** LUT inputs (LUTNet's name for F at β = 1);
**BNN** binarised neural network; **QAT** quantization-aware training; **JSC** jet substructure
classification; **NID** network intrusion detection; **NLA** NeuraLUT-Assemble; **KAN** Kolmogorov–Arnold
network; **OOC** out-of-context implementation (the network alone, no I/O); **Q / non-Q** the team
TAXONOMY's quantization-oriented test ("swap the format for plain INT8; what is left?"); **S2 / S3** the
TAXONOMY stages; **μ** the §5.1 draft's group size.

---

## Conclusions

1. **All twelve are LUT networks, but they are nine designs, two tools and one duplicate.** LogicNets-FCCM
   is the one-page abstract of the FPL LogicNets paper ("Extending on our abstract in [8]", FPL §I),
   SparseLUT is a training method with no hardware of its own, and LUTSynthDC is a logic-synthesis tool.
   Counting them as twelve designs overstates the family. **▶ S-1, S-2.**
2. **lut.md's question 2 ("LUTNet and Logic Shrinkage are `S3→S2`, LogicNets and everything after are
   native `S3`; the split dates to 2020") is half right.** The structural claim holds for the first five
   records, but the two newest — **KANELÉ and HGQ-LUT — return to integer adder trees**, and AmigoLUT sums
   its ensemble members in an adder. What decides whether arithmetic survives is **what one table holds**,
   not the year:

   | What one table holds | Index | Arithmetic after the tables | Records |
   |---|---|---|---|
   | **an operator** (one product term, learned) | K one-bit inputs | popcount tree, threshold, scale | LUTNet, Logic Shrinkage |
   | **a whole neuron or sub-network** | F inputs × β bits, 2^(βF) entries | **none** | LogicNets, PolyLUT, NeuraLUT, NeuraLUT-Assemble (+ SparseLUT, LUTSynthDC as tools) |
   | **a one-input edge function** | one input of n bits, 2^n entries | adder tree per node | KANELÉ, HGQ-LUT |
   | **an ensemble of whole-neuron networks** | as its members | one integer sum of member outputs | AmigoLUT |

   **▶ S-3.**
3. **This is §T1a's μ trade-off seen from the other side.** A multi-input table absorbs the sum but grows as
   2^(βF), which forces β·F ≤ about 15 bits (LogicNets keeps X = β·γ ≤ 15). A one-input table stays at 2^n
   entries, so inputs can be 8 bits wide, but the sum goes back into adders — exactly the μ = 1 end of the
   §5.1 cost model (a table that removes multipliers, not additions; cf. ViM-Q and LosslessQCNN in §T1a).
   NeuraLUT-Assemble's tree of small tables sits in between: it rebuilds a wide neuron's adder tree out of
   tables. (*Inferred*: a synthesis across the papers, not a claim any one of them makes.)
4. **HGQ-LUT names the T1a / T1b split itself.** Its "LUT-aware training (LAT)" (learned tables) versus
   "LUT-based arithmetic mapping (LAM)" (tables of products, with LUT-LLM as its example) is the survey's
   §T1b / §T1a line in the field’s own words — **verified** (HGQ-LUT §II: "LUT-aware training (LAT)"; "The LUT-LLM [9] and CD-LLM [10] methods are examples of LAM approaches"). Worth citing in §5.1.
5. **Two Q entries look inconsistent.** Logic Shrinkage is Q while SparseLUT is non-Q, yet both contribute
   only connectivity (how many inputs a LUT keeps vs which ones). KANELÉ's Q is weak: its KAN-to-table
   mapping, pruning and adder trees all survive an INT8 swap. **▶ S-4, S-5.**
6. **The §T1b page and lut.md carry four factual slips** (counts, "native S3" for all, KANELÉ as "the one
   record where what is tabulated is not a neuron", stale `S2` text). **▶ S-6 to S-9.**
7. **The team notes' numbers are almost all right; their omissions matter more.** The recurring gaps: which
   baseline a headline ratio is against, that only one layer is a LUT network in LUTNet and Logic Shrinkage,
   out-of-context and software-only evaluation, and HGQ-LUT's audit of NeuraLUT-Assemble and KANELÉ.
   Five outright errors are listed in [Team-note check](#team-note-check-for-the-row-owner) (one replaced after the
   full reads of 2026-12-01).
8. **Evaluation caveat for the whole family.** Every number is post-place-and-route **out of context** with
   **software** accuracy; input quantizers and output arg-max sit outside the hardware; no paper reports
   measured power. HGQ-LUT re-ran NeuraLUT-Assemble and got 10.3 ns where NLA reports 5.7 ns, and says NLA
   selected models on the test set (second-hand, HGQ-LUT §V-C). Quote ratios within one paper's flow.

---

## Suggested changes

All target `QuantArchSurvey/` and none is applied. §T1b rows belong to Wei; S-n are for the human to decide
or forward.

| # | Where | Now | Suggested | Why |
|---|---|---|---|---|
| **S-1** | t1-into-the-table.md §T1b, LogicNets-FCCM† row | its own row, stage type `—` | Fold into the LogicNets (FPL) row as "companion: FCCM'20 one-page abstract"; or keep the row with stage type `S3T1` and the note "same work as FPL'20; JSC numbers are ROC AUC, not accuracy" | Same authors, same work (FPL §I cites it as "our abstract"); its JSC numbers (87.22% / 90.88% AUC) must not be mixed with FPL's 67.8–71.8% top-1; its NID1 row is FPL's NID-S exactly |
| **S-2** | §T1b, SparseLUT† and LUTSynthDC† rows | counted in "(12)" as designs | Keep both rows but mark them as **tools** (training method; logic synthesis) outside the count of designs: "(9 designs + 2 tools)" | SparseLUT has no hardware of its own (its mask drops into LogicNets, PolyLUT, NeuraLUT); LUTSynthDC maps someone else's truth tables (Level SYS) |
| **S-3** | lut.md question 2; t1-into-the-table.md §T1b paths | LUTNet, Logic Shrinkage `S3` (Q2 proposes `S3→S2`); HGQ-LUT, KANELÉ `S3`; AmigoLUT `S3→S2` | Decide one rule and apply it to all five records with a reduction after the tables: **either** `S3→S2` for LUTNet, Logic Shrinkage, KANELÉ, HGQ-LUT, AmigoLUT, **or** `S3` for all of them ("no multiply anywhere"). Replace Q2's dating ("the split is 2020") with the table-arity axis in Conclusion 2 | Q2's claim fails for KANELÉ and HGQ-LUT (adder trees, verified in both papers); AmigoLUT is already `S3→S2` for the same reason |
| **S-4** | §T1b, Logic Shrinkage row | `Q` | `non-Q`, with "†" like SparseLUT — or make SparseLUT `Q`; the two should match | Both contribute connectivity only; every LUT input stays one bit, K is fan-in, not precision |
| **S-5** | §T1b, KANELÉ row | `Q` | Keep `Q` only if the owner reads the β-bit edge budget as the contribution; otherwise `non-Q` | Its mapping, pruning and adder trees survive INT8 (its CERNBox design already runs 8-bit); the quantizer is stock Brevitas |
| **S-6** | §T1b intro | "**All 14 are native `S3`**" under a "(12)" header | "All twelve are `S3`; five of them keep an adder after the tables (see lut.md)" | Count is 12; AmigoLUT is `S3→S2` in its own row |
| **S-7** | §T1b, KANELÉ row; lut.md corpus table | "the one record where what is tabulated is not a neuron" | "tabulates one-input edge functions and sums them in adder trees, like HGQ-LUT" | HGQ-LUT tabulates per-edge functions too, and LUTNet tabulates operators |
| **S-8** | §T1b stage types | `—` for LUTNet, LogicNets-FCCM, Logic Shrinkage, NeuraLUT-Assemble, SparseLUT, LUTSynthDC, HGQ-LUT, KANELÉ | `S3T1` for all designs; HGQ-LUT `S3T1 · S2T2` (learned per-element widths); NeuraLUT-Assemble `S3T1` (add `S2T2` only if AmigoLUT keeps it); the two tools SparseLUT and LUTSynthDC either both `S3T1` or both `—` | Every one is a table of a trained function; HGQ-LUT's per-element width learning is mixed precision |
| **S-9** | lut.md "Why these were unassigned" and `QuantArchSurvey/survey/fpga.md` | "LogicNets was `S2` at FCCM'20 and `—` at FPL'20"; fpga.md ~line 113: "a learned Boolean operator table is `S2`, not `S3` … this whole section is `S2`"; fpga.md's Logic Shrinkage row "S2, not numeric-codebook S3" under an `S3` column | Mark as history ("was … until 2026-09-22") or delete | Both rows are `S3` now; the text contradicts the tables |
| **S-10** | lut.md corpus table | lists LUT-QCNN (FCCM'20) and Table-Lookup MAC | Note that both have left §T1b (TLMAC moved to §T1a; LUT-QCNN is not in t1-into-the-table.md) | lut.md says 14 records; t1-into-the-table.md says 12 |
| **S-11** | §T1b "Full treatment … seven-year LUTNet → HGQ-LUT line" | one line | Say it is **two groups' lines**: Imperial's LUTNet → Logic Shrinkage (Wang, Davis, Cheung, Constantinides), and Xilinx's LogicNets → Imperial's PolyLUT → NeuraLUT → NeuraLUT-Assemble (Andronic, Constantinides), with AmigoLUT, SparseLUT, KANELÉ and HGQ-LUT from other groups building on the second | Authors of the twelve, from the papers |

---

## The twelve, one by one

Each entry: citation · what it does · the table · numbers worth quoting (with frame) · category verdict ·
the team note. Full evidence in each `survey/papers/<Dir>/ANALYSIS.md`.

### LUTNet — FCCM 2019 · [`LUTNet/`](../../survey/papers/LUTNet/ANALYSIS.md) · arXiv 1904.00938v1

Wang, Davis, Cheung, Constantinides (Imperial). **Replaces each retained XNOR of a pruned BNN with a
trained K-input Boolean function in one LUT**, so the network tolerates much heavier pruning, which thins
the popcount trees that dominate area.
- **Table:** a learned operator g: {−1,1}^K → {−1,1}, 2^K one-bit entries; trained as a Lagrange
  interpolating polynomial whose coefficient signs become the truth table (§III-C). The K−1 extra inputs are
  **chosen at random** from the same window. K = 4 is best.
- **Arithmetic left:** popcount adder trees, threshold activations and the α scale (HLS-generated, §IV); they
  are most of the area (Fig. 7). On CNV and AlexNet **only one convolutional layer** is a LUTNet layer.
- **Numbers** (iso-throughput, 200 MHz, XCKU115, accuracy within ±0.3 pp; baseline the authors' own pruned
  ReBNet): **2.08×** area on CNV/CIFAR-10, **1.90×** on AlexNet/ImageNet, **0.827×** (larger) on LFC/MNIST
  (Fig. 6). Power 4.43–6.66× is a vectorless estimate.
- **Verdict:** right subsection (the origin). Q (a one-bit-input operator cannot exist at INT8). Path
  `S3→S2` (S-3). Stage type `S3T1` (S-8).
- **Team note** (`venues/FCCM/notes/lutnet.md`): numbers correct. Omits the one-layer scope, the random extra
  inputs, the popcount share of area, and §VI's own future work, "replacing the summation as well".
  lut.md's "LUTNet, read in full" numbers all check out; it omits the MNIST loss and the one-layer scope.

### LogicNets — FPL 2020 · [`LogicNets/`](../../survey/papers/LogicNets/ANALYSIS.md) · arXiv 2004.03021v1

Umuroglu, Akhauri, Fraser, Blott (Xilinx Research). **Co-designs sparse, low-bit networks so that each whole
neuron can be enumerated into a truth table**; the result is a pipelined LUT-only circuit at one inference
per clock.
- **Table:** the complete neuron (FP32 weights, sum, batch norm, quantized ReLU), enumerated after training
  over γ inputs × β bits, X = β·γ ≤ 15; 2^X × Y bits; emitted as Verilog ROMs (§III-A, §IV-B).
- **Arithmetic left:** none ("no explicit MAC or activation datapath is present", §II-B; no DSPs, §V-E).
  Boundary handling not described. Sparsity is **fixed and random**, not learned.
- **Numbers** (xcvu9p, OOC): NID-M **91.3%, 15.9k LUTs, 471 MHz, 10.5 ns** vs Murovic et al. 90.1%, 51k LUTs
  (Table II, cross-paper). JSC-L 71.8%, 37.9k LUTs, 13 ns vs hls4ml 75% (lower accuracy). Do not quote
  Figs. 5–6 (their "accuracy" of 83–90% on JSC cannot be top-1).
- **Verdict:** all correct: §T1b, Q, native `S3`, `S3T1`. Within the corpus the whole-neuron table starts
  here; LogicNets itself credits NullaNet (2018, not in the corpus) with the idea.
- **Team note** (`venues/FPL/notes/logicnets.md`): correct. Omits the 427 vs 384 MHz discrepancy between
  Tables I and II, the Figs. 5–6 metric problem, the random sparsity and the unstated I/O.

### LogicNets-FCCM† — FCCM 2020, one page (team note only)

*Read in full 2026-12-01: [`LogicNets-FCCM/`](../../survey/papers/LogicNets-FCCM/ANALYSIS.md), published IEEE
page.* Same authors and work as the FPL paper (FPL §I: "Extending on our abstract in [8]"). The page credits
NullaNet with the neuron-to-LUT conversion.
- **Table:** one whole neuron (weights, Σ, BN, quantized ReLU) per table, X = γ·β = 6–15 bits, i.e. 64–32,768
  entries (Table I).
- **Numbers:** JSC numbers are **average ROC AUC** (84.36 / 87.22 / 90.88%), not top-1.
  - *Corrected after the full read:* **NID1 (2 layers, β 2, γ 7, 83.88%, 3,586 LUTs, 811 MHz) is identical to
    FPL's NID-S.** The JSC rows differ from FPL's (185 / 12,691 / 34,740 vs 214 / 14,428 / 37,931 LUTs).
  - *Inferred:* JSC3's 383 MHz sits next to FPL Table II's 384 MHz.
- **Verdict:** a companion, not a second data point (S-1). `S3`, Q and `S3T1` hold.
- **Team note** (`venues/FCCM/notes/logicnets-fccm.md`): no factual errors. It labels the numbers AUC
  correctly. It gives 2 of the 6 rows, and omits the NID1 = NID-S identity, the NullaNet credit and the DOI.
  - *Corrected after the full read:* on "fan-in", FPL uses the word for both X (§III-A) and γ (§IV-B, §V); the
    FCCM page calls γ "connectivity". So the note's "fan-in 3 to 7" is not a clash.

### Logic Shrinkage — FPGA 2022 · [`LogicShrinkage/`](../../survey/papers/LogicShrinkage/ANALYSIS.md) · arXiv 2112.02346v2

Wang, Davis, Stavrou, Cheung, Constantinides (Imperial), Abdelfattah (Cornell). **Starts from a trained
LUTNet and prunes individual LUT inputs by salience**, so each LUT's K is learned (a LUT can shrink to a wire
or vanish).
- **Table:** as LUTNet, with K' ≤ K inputs; removed inputs are averaged out of the truth table, then retrained.
- **Arithmetic left:** the adder tree and activation, as LUTNet; again one expanded layer per network.
- **Numbers** (XCKU115, 200 MHz, iso-throughput): CIFAR-10 CNV **291,349 → 188,765 LUTs (1.54×)**, error
  15.42 → 15.26%, but at 91% vs 94% node sparsity, so most of the gain is extra pruning (Table 4). ImageNet
  one layer 2.67× at **+1.47 pp** error. The abstract's "2.71×" appears nowhere in the body: do not quote it.
- **Verdict:** right lineage; `S3→S2` with LUTNet (S-3); **non-Q** for consistency with SparseLUT (S-4);
  stage type `S3T1`.
- **Team note** (`venues/FPGA/notes/logic-shrinkage.md`): numbers correct and discloses 91 vs 94%. Omits the
  one-layer scope ("complete CNV design"), the MNIST loss (0.98×), the unsupported 2.71×, and that in arXiv
  v2 the captions of Figs. 4 and 5 are swapped.

### PolyLUT — FPT 2023 · [`PolyLUT/`](../../survey/papers/PolyLUT/ANALYSIS.md) · arXiv 2309.02334v2

Andronic, Constantinides (Imperial). **Puts all monomials up to degree D of a neuron's F inputs inside its
enumerated table**; the table size stays 2^(βF), so the polynomial is free in table size and is spent on
removing layers.
- **Arithmetic left:** none in the core (DSP = 0, BRAM = 0, Table IV).
- **Numbers** (VU9P, OOC): the only like-for-like comparison — 2-layer D = 3 vs 4-layer D = 1 on JSC at
  71.79 vs 71.78%: **2.29× lower latency, 2.69× fewer LUTs** (§IV-C-2). JSC-M Lite 12,436 LUTs, 5 ns vs
  LogicNets 37,931, 13 ns (2020 numbers). Do not quote 19.38× vs FINN (a 2017 design).
- **Verdict:** right (§T1b, `S3`, `S3T1`); Q is the weakest of the Andronic line (the step is the function
  family, not a format).
- **Team note** (`venues/FPT/notes/polylut.md`): correct; omits the 2.29×/2.69× comparison and §III-B's "β < 4"
  vs JSC-XL's β = 5; quotes v1's "zero overhead" (v2: "minimal"); points to Fig. 4 for text in §III-A/B.

### LUTSynthDC† — FCCM 2024 (team note only)

*Read in full 2026-12-01: [`LUTSynthDC/`](../../survey/papers/LUTSynthDC/ANALYSIS.md), author manuscript.*
Miyasaka, Mishchenko, Wawrzynek (Berkeley), Fraser (AMD).
- **Method:** logic synthesis for dense LogicNets neuron truth tables (β×γ inputs of 6–15 bits). Steps:
  1. count BDD nodes directly on the truth table;
  2. reorder variables;
  3. merge segments with don't-cares (training patterns seen rarely or never, below a rarity threshold);
  4. group multiplexers into 6-LUTs;
  5. iterate ABC.
- **Results:**
  - Exact mapping is about 1.5× smaller than Vivado. *Corrected after the full read:* it ranges from 0.90× to
    2.93× per network, and it is **larger than Vivado on JSC_S (233 vs 227) and MNIST_S (15,078 vs 13,509)**.
  - Don't-cares save another 23% on JSC_L and MNIST_M at unchanged accuracy, and 75% on NID_L at −0.02 pp.
  - Only LUT counts are reported: no place-and-route, Fmax or depth.
- **Verdict:** non-Q, Level SYS. Cite it in §T1b for *how a 2^(βγ)-entry table becomes LUT6s*, not as a
  design (S-2). The row text's "general truth tables" should be "dense, random-looking" ones.
- **Team note** (`venues/FCCM/notes/lut-synthesis.md`):
  - It links only an author-page PDF and lacks authors, DOI (10.1109/FCCM60383.2024.00023) and pages (126–132).
  - "NID-L 1,025 vs 4,057 LUTs" is misframed: 4,057 is the method without don't-cares, and Vivado is 6,672.
  - It omits the JSC_S / MNIST_S losses.
  - Locator slip: the multiplexer grouping is §IV-C.

### NeuraLUT — FPL 2024 · [`NeuraLUT/`](../../survey/papers/NeuraLUT/ANALYSIS.md) · arXiv 2403.00849v2

Andronic, Constantinides. **Hides a dense floating-point residual MLP inside each table**; quantization only
at partition boundaries; residual adds are inside the table ("encapsulated inside the L-LUT", §III-B).
- **Numbers** (VU9P, OOC, Table III): JSC-2L **72%, 4,684 LUTs, 3 ns** (area-delay 4.4× better than
  PolyLUT). Richer tables compress worse in synthesis, so the win comes from fewer layers.
- **Verdict:** right (§T1b, `S3`, `S3T1`, Q). **Team note** (`venues/FPL/notes/neuralut.md`): no errors; omits
  that the abstract's 4.3× is vs LogicNets and the conclusion's 26× vs FINN.

### AmigoLUT — FPGA 2025 (team note only)

*Read in full 2026-12-01: [`AmigoLUT/`](../../survey/papers/AmigoLUT/ANALYSIS.md), eScholarship open-access
copy.* Weng, Andronic, Zuberi, Chen, Geniesse, Constantinides, Tran, Fraser, Duarte, Kastner (UCSD, Imperial,
ASU, LBNL, Fermilab, AMD).
- **Mechanism:** jointly trained ensembles of small LogicNets / PolyLUT / NeuraLUT networks, so capacity grows
  with the number of members rather than with 2^(βF). JSC members index 6 bits (64 entries); each member's
  6→2-bit input requantizer is one LUT6 per bit; the shared input quantizer is offline.
- **Arithmetic:** *corrected after the full read:* the sum is first-hand. "summed together efficiently on an
  FPGA" (§5), "we would only need to sum" (§4), one "+" per output in Fig. 7. NeuraLUT-Assemble says
  "average", but division by N is not described. The width is unstated (inferred ≥ b + ⌈log2 N⌉ bits). DSP = 0.
- **Numbers** (Table 4, VU9P, out of context):
  - JSC with 16 × NeuraLUT-XS: 72.9%, 1,243 LUTs, 5.0 ns, against standalone NeuraLUT's 4,684 LUTs at 3 ns.
  - **DWN beats every AmigoLUT point** (73.7%, 134 LUTs, 3.7 ns), as the paper concedes.
  - HGCal: better EMD at 6× the LUTs and 2× the latency.
- **Verdict:**
  - `S3→S2` is right.
  - `S2T1` is **well supported**: §4 is a who-shares-a-scale study of unique, shared and hybrid quantizers.
  - `S2T2` is weak.
  - Q leans yes, because the hybrid I/O quantization disappears at INT8.
- **Team note** (`venues/FPGA/notes/amigolut.md`):
  - "supporting T1" means `S2T1` but reads like `S3T1`.
  - "DWN and PolyLUT-Add remain better at some high-accuracy points" understates it: DWN dominates.
  - The ~29× compares different base models.
  - "Fair: Yes" is too generous, since the prior rows are quoted, not re-run.
  - It omits the HGCal cost and the DOI (10.1145/3706628.3708874).
  - Its "accumulator width: Unspecified" is accurate (*corrected after the full read*: not an omission).

### NeuraLUT-Assemble — FCCM 2025 · [`NeuraLUT-Assemble/`](../../survey/papers/NeuraLUT-Assemble/ANALYSIS.md) · arXiv 2504.00592v1

Andronic, Constantinides. **Builds a wide neuron as a fixed tree of small NeuraLUT tables with a learned input
mapping**, so each table stays near 6 address bits (64 entries on MNIST, 256 on JSC); the skip path is hidden
inside the tables, unlike PolyLUT-Add's LUT adders.
- **Numbers** (Table IV): JSC-CERNBox **75.0%, 8,539 LUTs, 5.7 ns**; MNIST 97.9%, 5,070 LUTs, 2.1 ns. HGQ-LUT's
  re-run: 74.9%, 8,819 LUTs, **10.3 ns**. Reported Fmax 849–1,471 MHz exceeds the device clock limit
  (conceded).
- **Verdict:** right; the clearest native `S3`; strongest Q of the line; stage type `S3T1` (S-8).
- **Team note** (`venues/FCCM/notes/neuralut-assemble.md`): numbers right; **error**: "training precision
  Unspecified" (the paper says "dense, full-precision sub-networks", p. 2); omits the stage type, per-node table
  sizes, and that Table IV's "PolyLUT" is the 2025 extended version.

### SparseLUT† — FCCM 2025, one-page poster · [`SparseLUT/`](../../survey/papers/SparseLUT/ANALYSIS.md) · arXiv 2503.12829v1 (full preprint)

Lou, Wu, Leong (Sydney). **A full-precision prune-and-regrow search picks which F inputs each LUT neuron sees**
under a hard fan-in limit; the mask drops into the host flow unchanged.
- **Numbers** (Table IV): +2.13 pp on MNIST (LogicNets-equivalent PolyLUT D = 1, β = 2, F = 6); +0.94 pp on
  NeuraLUT JSC-2L; only +0.05 to +0.17 pp on the four high-accuracy JSC models. Hardware "similar" (Fig. 7 has
  no numbers).
- **Verdict:** non-Q is right; a cited satellite (S-2). lut.md's "Logic Shrinkage's question asked again" is
  off: Logic Shrinkage learns *how many* inputs, SparseLUT *which* ones.
- **Team note** (`venues/FCCM/notes/sparselut.md`): poster claims unverifiable; companion claims correct except a
  locator slip (Fig. 4 → Sec. IV-D / Fig. 7) and omitting that the paper contradicts itself on whether baselines
  were retrained (Sec. IV-B vs IV-D).

### HGQ-LUT — FCCM 2026 · [`HGQ-LUT/`](../../survey/papers/HGQ-LUT/ANALYSIS.md) · arXiv 2604.22293v1

Sun, Que, Zadeh, Liu, Alvarez, Luk, Spiropulu (Caltech, Bristol, Imperial, SLAC). **One-input learned tables
per edge, summed by adder trees** (a_i = Σ_j L-LUT_ij(a_j), Eq. 1), with a learned fixed-point width per
element (0 bits deletes the edge) under a LUT-cost model; training takes 0.833 vs 164 ms per batch against NLA, at different model sizes
(not a method speed-up); its compiler emits mixed LUT and arithmetic RTL.
- **Arithmetic left:** an adder tree at every output node; whole matmul layers in two of four tasks; a
  multiplier, an accumulator and one DSP in the PID design (Fig. 4).
- **Numbers** (VU13P, OOC): OpenML JSC **76.9%, 5,667 LUTs, 9.2 ns, 0 DSP** vs its own HGQ baseline 10,182
  LUTs, 36.3 ns (iso-flow, Table II). Its "corrected" KANELÉ numbers are estimates.
- **Verdict:** §T1b right, but in datapath shape it sits on the §T1a seam (table read + adder tree). Q right.
  Path `S3→S2` under Q2's rule (S-3). Stage type `S3T1 · S2T2` (S-8).
- **Team note** (`venues/FCCM/notes/hgq-lut.md`): **error**: "Granularity: Unspecified" (the paper's quantizers
  are element-wise); enumeration cited to Eq. 1 / Alg. 1 (it is §IV-B); credits HGQ-LUT with an observation
  about KANELÉ that is the note's own; omits the PID multiplier/DSP and that the KANELÉ correction is an estimate.

### KANELÉ — FPGA 2026 · [`KANELE/`](../../survey/papers/KANELE/ANALYSIS.md) · arXiv 2512.12850v3

Hoang, Gupta, Harris (MIT). **Each surviving KAN edge (a learned B-spline after QAT and pruning) is
enumerated into a one-input integer table; node sums run in pipelined adder trees**; no DSP or BRAM.
- **Numbers** (VU9P, OOC, Table 3): JSC-CERNBox **75.1%, 5,034 LUTs, 8.1 ns** vs NLA 75.0%, 8,539 LUTs,
  5.7 ns (fewer LUTs, **higher latency**). Do not quote 2,700×/4,000× (tables vs evaluating splines) or
  Table 7's MLP column (an HLS estimate equal to the device's full capacity).
- **Verdict:** §T1b right; path as HGQ-LUT (S-3); Q weak (S-5); the row text is wrong (S-7).
- **Team note** (`venues/FPGA/notes/kanele.md`): cites v2 (numbers unchanged in v3); "Fair: Yes" is too
  generous (HGQ-LUT's audit unanswered, baselines not rerun); omits that latency is worse than NLA and the
  per-layer table sizes.

---

## Team-note check, for the row owner

Errors (the note says something the paper contradicts):

| Note | Error | Paper |
|---|---|---|
| `FCCM/notes/neuralut-assemble.md` | training precision "Unspecified" | "dense, full-precision sub-networks" (p. 2) |
| `FCCM/notes/hgq-lut.md` | granularity "Unspecified" | element-wise learned quantizers (§III-B) |
| `FPT/notes/polylut.md` | "zero overhead"; Fig. 4 as the source of the mechanism text | v2 says "minimal overhead"; text is §III-A/B |
| `FPGA/notes/amigolut.md` | "supporting T1" | means `S2T1` (stage-2 granularity), reads as `S3T1` |
| `FCCM/notes/lut-synthesis.md` | "NID-L 1,025 vs 4,057 LUTs" | 4,057 is the method without don't-cares; Vivado is 6,672 |

Omissions that change how a number may be quoted: LUTNet and Logic Shrinkage are one LUT layer per network;
NeuraLUT's 4.3× is vs LogicNets and 26× vs FINN; Logic Shrinkage's 2.71× has no support in the body;
NeuraLUT-Assemble's 5.7 ns was not reproduced (10.3 ns); KANELÉ is slower than NLA; HGQ-LUT's KANELÉ
correction is an estimate.

## What was filed

`survey/papers/{LUTNet, LogicNets, LogicShrinkage, PolyLUT, NeuraLUT, NeuraLUT-Assemble, SparseLUT, HGQ-LUT,
KANELE}/`: arXiv PDF (not committed), `extracted/`, `ANALYSIS.md` at `analysis ready`, each with a "Survey
placement" and a "Venue note check" section. Rows added to [`survey/README.md`](../../survey/README.md).

## Not done

- ~~LogicNets-FCCM, LUTSynthDC and AmigoLUT were not read.~~ Done later on 2026-12-01 from the human's uploads.
  Their entries above were updated; the suggestions S-1 to S-11 were kept as they were, apart from S-8 gaining
  LUTSynthDC.
- No suggestion was applied to `QuantArchSurvey/`. The `S3` vs `S3→S2` decision (S-3) is the owner's and should
  be made once for all five records.
- Numbers were not re-derived from released code; nothing here is `thorough ready`.
