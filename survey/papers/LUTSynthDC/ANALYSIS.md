# LUTSynthDC — paper notes

**Synthesis of LUT Networks for Random-Looking Dense Functions with Don't Cares — Towards Efficient FPGA Implementation of DNN**
Yukio Miyasaka, Alan Mishchenko, John Wawrzynek (University of California, Berkeley, USA); Nicholas J. Fraser
(AMD Research and Advanced Development, Dublin, Ireland)
**FCCM 2024** (2024 IEEE 32nd Annual International Symposium on Field-Programmable Custom Computing Machines),
pp. 126–132 ｜ DOI: **10.1109/FCCM60383.2024.00023**
Publication info checked 2026-12-01. **Venue, pages and DOI are second-hand**: the archived PDF prints none of
them (grepped: no `DOI`, `10.1109`, `FCCM`, copyright line or page folio). Sources: the coordinator's Crossref
lookup (DOI, pp. 126–132); reference [19] of the archived [`NeuraLUT-Assemble`](../NeuraLUT-Assemble/ANALYSIS.md)
paper (same venue, pp. 126–132, same DOI); reference [23] of the archived [`LUT-LLM`](../LUT-LLM/ANALYSIS.md)
paper (same venue, pp. 126–132). The team note gives the venue only.
**No arXiv version**: arXiv API title search `ti:"Random-Looking Dense Functions"`, 0 results, 2026-12-01.
Archived here: an **author manuscript, not the IEEE version** — pdfTeX output created 2024-05-01, 7 pages, no
IEEE banner, no DOI, no venue line, no page folios; its filename `fccm24_lut.pdf` is that of the copy on the
Berkeley author page that the team note links. Seven pages fits the published range 126–132 (**inferred**).
**The two were not compared.** Page citations below are PDF pages 1–7 of this copy.

Status: **analysis ready** ｜ Last updated: 2026-12-01
Tags: `LUT-network` `FPGA` `logic-synthesis` `don't-care` `non-Q`
How far it was read: **everything** (7 pages). §I–§V line by line; Code 1, Fig. 1 and Tables I–IV read and
checked against 200-dpi page renders; Fig. 2 (LUTs and test accuracy against rarity, three plots) read for its
trends only (bitmap curves; numbers come from Table IV); references skimmed.

> Publisher record (not fetched): https://doi.org/10.1109/FCCM60383.2024.00023
> **There is no arXiv version.** The PDF was handed over by the human in the top-level `uploads/` folder on
> 2026-12-01 (`uploads/fccm24_lut.pdf`, copied here). It is **not committed** (0.26 MB).
> Extract text: `python3 extract.py` → `extracted/` (committed, greppable)
>
> **Why this paper is in the survey**: filed 2026-12-01 at the human's request while reading stage 3 T1 of
> `QuantArchSurvey/survey/stage3/t1-into-the-table.md`, subsection **§T1b**, where it is the `LUTSynthDC†` row
> ("Boundary case — a logic-synthesis paper"). It had been judged from its team note only
> ([Notes-005](../../../Claude/notes/Notes-005-stage3-t1b-lut-networks-reading.md)). It is the evidence for how
> an enumerated 2^(βγ)-entry neuron table becomes LUT6s, and how much synthesis — exact, and with
> training-distribution don't cares — shrinks it.

Abbreviations used in this file: **LUT** look-up table (**6-LUT / LUT6** a six-input FPGA LUT); **BDD** binary
decision diagram (here ordered, reduced, shared, with complemented edges); **SOP** sum of products; **EDA**
electronic design automation; **TSM / OSM / OSDM** two-sided match / one-sided match / one-sided don't-care
match (node-merging criteria of Shiple et al. [7]); **FBDD** a BDD-based synthesis tool [17]; **ABC** Berkeley's
logic synthesis and verification system [16] (`mfs2`, `&if -K 6`); **CUDD** a BDD package [14]; **DCT** discrete
cosine transform; **JSC** jet substructure classification; **NID** network intrusion detection (UNSW-NB15);
**β** activation bit-width; **γ** inputs per neuron; **βi, γi** first-layer input width and inputs; **γo** last-layer
inputs; **δ** last-layer output width; **rarity** the threshold below which a training-set input pattern is
treated as a don't care; **Q / non-Q** the team TAXONOMY's quantization-oriented test; **S3** TAXONOMY stage 3;
**S3T1** stage-3 type T1 (into the table); **SYS** TAXONOMY level "system/software".

---

## Brief

### 1. Motivation
Logic functions that compute mathematics — notably the truth tables of LogicNets neurons — are "random-looking"
and "dense": no compact SOP, so SOP-based synthesis does poorly, and generic BDD packages are slow and
memory-hungry. Machine-learning functions also tolerate unspecified outputs, which can be traded for area.

### 2. Overview
Treat each neuron's truth table as an expanded decision diagram: count BDD nodes directly on the truth table
(unique cofactor segments per level, complements, redundant nodes), reorder variables by a hybrid
node-based swap, and — when don't cares are given — merge nodes with two-sided matching, reordering against the
minimized result. Map BDD multiplexers into 6-LUTs, then iterate ABC across neurons. Don't cares come from the
training set: input patterns a neuron never sees (or sees fewer than *rarity* times).

### 3. Pros and cons
**Pros**: about 1.5× fewer LUTs than Vivado and about 10× faster on most LogicNets networks; don't cares remove
another ~23% at unchanged test accuracy; simple data structure (truth table + index vectors).
**Cons**: LUT counts only (no place-and-route, timing or depth); loses to Vivado on 6- and 8-input neurons; runtime
exponential in table inputs; with don't cares the hardware no longer equals the trained network on unseen
patterns.

### 4. Where it applies
§T1b as a **tool**: how a whole-neuron table reaches the fabric. Not a network design.

---

## Conclusions

1. **A logic-synthesis tool, not a network design.** "This paper describes efficient synthesis and LUT mapping
   for this class of functions using a novel method that implements BDD-based minimization based on truth
   tables" (abstract) — **verified**. "the Boolean functions of quantized neurons computed in LogicNets [4] are
   random-looking and dense. Synthesis and mapping of Boolean functions arising in the LogicNets project has
   served as a primary motivation" (§I, p. 1) — **verified**. A 12-input, 32-output DCT is the non-DNN example
   (§IV-C).
2. **One table = one LogicNets neuron.** "The number of inputs is β × γ and the number of outputs is β for each
   truth table"; first layer βi × γi inputs, last layer β × γo inputs and δ outputs (§IV-A, p. 4) —
   **verified**. Table I's networks give 6 to 15 input bits (JSC_S 6, MNIST_S 8, MNIST_M 10, JSC_M/JSC_L 12,
   NID_S/NID_M 14, NID_L 15; JSC_L's last layer 15 in / 7 out) — **computed** from Table I and the listed
   exceptions.
3. **The contents come from LogicNets; this paper changes them only through don't cares.** "we assigned don't
   care for the patterns that do not appear at the inputs of a neuron on any examples from the training set";
   with a rarity threshold, "the patterns that occur at least rarity times in the training set are cares, while
   the other patterns are don't cares" (§IV-D, p. 5) — **verified**. **Inferred consequence**: with don't
   cares the synthesized neuron differs from the trained one on unseen patterns — an exact enumeration becomes
   approximate at synthesis time.
4. **Mechanism.** Code 1 counts BDD nodes top-down on the truth table: per level, a vector of unique non-constant
   segment indices, complement matches, and redundant indices whose two cofactors coincide (§III-A); variable
   reordering by a hybrid of sorting and node-based swap (§III-B); don't-care minimization by level-order TSM,
   with reordering re-evaluated on the minimized result (§III-C) — **verified**. Mapping: "Since each BDD node
   is a multiplexer, we constructed a LUT network by grouping the multiplexers in a depth-first order to have
   nodes with at most six inputs", then ABC `mfs2` and `&if -K 6 -a` iterated "as long as the area keeps on
   reducing" (§IV-C, p. 4) — **verified**.
5. **Exact results.** "Our method achieved about 1.5x area reduction compared to Vivado except JSC_S and
   MNIST_S, where the number of inputs per neuron is too small (6 and 8) for our method to work"; Vivado "10x
   slower than the proposed method on average" (§IV-C, p. 5) — **verified**. Per network, 1.28× (MNIST_M) to
   2.93× (NID_S); **larger than Vivado** on JSC_S (233 vs 227) and MNIST_S (15,078 vs 13,509) — **computed**
   from Table III.
6. **Don't-care results.** "With rarity 1, where all patterns appeared in the training set were preserved, we
   got about 20% area reduction for JSC_L and MNIST_M with less than 0.01% test accuracy drop, and 75% reduction
   for NID_L with 0.02% drop … about 10% more reduction at rarity 4. The runtime was at most three minutes."
   (§IV-D) — **verified**; Table IV gives −23% (JSC_L, MNIST_M) and −75% (NID_L) at rarity 1.
7. **No arithmetic anywhere.** The inputs are LogicNets networks (pure tables) and the output is a 6-LUT netlist
   (§IV-A, §IV-C) — **verified by construction**. Nothing to report about adders or accumulators.
8. **The same exponential wall LogicNets designs around.** "the runtime of our algorithm increases exponentially
   over the number of inputs"; random completely-specified functions of 16 to 24 inputs, runtime ×3 per added
   input, 20 s at 20 inputs; CUDD "more than 30 minutes for 23 inputs" (§V, p. 6) — **verified**.

## Method

1. Take each neuron's truth table from a trained LogicNets network (Table I: JSC, NID, MNIST).
2. Count BDD nodes directly on the truth table (Code 1); reorder variables (hybrid sorting / node-based swap,
   sifting).
3. Optionally assign don't cares from training-set pattern counts (rarity ∈ powers of two); merge nodes by
   level-order TSM; re-run reordering against the minimized result.
4. Map BDD multiplexers to ≤ 6-input nodes (typically two cascaded muxes into a 5-input node); iterate ABC `mfs2`
   + `&if -K 6 -a` across neurons.
5. Compare with Vivado 2021.2 (default, "resource sharing" on), ABC only, and FBDD (1-minute limit per neuron,
   fallback to ABC on crash or timeout). Host: AMD EPYC 7313.

## Key numbers, with their frame

LUT = 6-LUT count after mapping (the proposed method's count is ABC's, Vivado's is Vivado's); no place-and-route.
Time in seconds on an AMD EPYC 7313. Accuracy = train/test accuracy of the (modified) LogicNets network; how it
was evaluated is not stated. Benchmarks are LogicNets networks retrained for this paper (Table I), **not** the
FPL paper's models.

| Setting | Network (Table I) | Metric | Baseline | Result | Source |
|---|---|---|---|---|---|
| Exact mapping | JSC_L (β 3, γ 4; βi 4, γi 3, γo 5, δ 7), test 73.01% | LUTs; tool time | Vivado 35,419 LUTs, 1,207 s; ABC 87,065; FBDD 69,547 | **22,997 LUTs, 89 s** (1.54×, 13.6× faster) | Table III |
| Exact mapping | NID_L (β 3, γ 5; βi 1, γi 7) | same | Vivado 6,672 LUTs, 14,242 s | 4,057 LUTs, 173 s (1.64×) | Table III |
| Exact mapping | MNIST_M (β 2, γ 5; δ 4) | same | Vivado 73,991, 1,344 s | 57,781, 95 s (1.28×) | Table III |
| Exact mapping, small neurons | JSC_S (6 inputs) / MNIST_S (8 inputs) | LUTs | Vivado 227 / 13,509 | **233 / 15,078 (worse)** | Table III; §IV-C |
| Exact mapping, non-DNN | DCT, 12 in / 32 out | LUTs | Vivado 808 | 507 | Table III |
| Don't cares, rarity 1 / 4 | JSC_L | LUTs; test acc. | exact 22,997; 73.01% | 17,687, 73.01% / 15,815, 72.99% | Table IV |
| Don't cares, rarity 1 / 4 | NID_L | same | exact 4,057; 93.12% | 1,025, 93.10% / 741, 93.08% | Table IV |
| Don't cares, rarity 1 / 4 | MNIST_M | same | exact 57,781; 97.97% | 44,045, 97.97% / 40,959, 97.75% | Table IV |
| Node counting vs CUDD | JSC_L | time; memory | CUDD 10.68 s, 15.0 MB | 6.24 s, 4.2 MB (node-based swap) | Table II |

## Fairness

- **Evidence level**: logic synthesis and LUT mapping only. No place-and-route, Fmax or logic depth; a
  mux-chain structure could change depth relative to Vivado's (**inferred risk**, not reported).
- **Two counting tools.** The proposed count is ABC's 6-LUT count, the baseline Vivado's synthesis count;
  whether the proposed netlists were re-run through Vivado is not stated.
- **FBDD** crashed or timed out on some neurons and fell back to ABC; that column is a practical flow, not
  FBDD at its best (stated in §IV-C).
- **Benchmarks are retrained** (JSC_L 73.01% vs FPL's 71.8%; NID_L 93.12% vs 88.68%); LUT counts here are not
  comparable with the LogicNets paper's tables.
- **Quote**: JSC_L 22,997 vs 35,419 LUTs exact (1.54×); −23% more at rarity 1 with test accuracy unchanged.
  **Do not quote**: "1.5x" as universal (0.90×–2.93× per network); NID_L's 75% without saying it is the
  smallest, binary-input network.

## Cost and requirements

CPU minutes per network (at most three minutes with don't cares); 3.6–4.2 MB memory. Don't-care mode needs the
training set to count input patterns per neuron. Code release: not stated.

## Limitations and open questions

- Timing and depth of the mapped netlists are not reported.
- Runtime is exponential in table inputs (§V); small functions (6, 8 inputs) gain nothing or lose.
- Patterns unseen in training can occur at deployment and hit don't-care entries (the team note's point;
  **inferred**, the paper reports only test accuracy).
- Cross-neuron sharing is left to ABC; the method itself is per neuron.

## Relation to other entries

- [`LogicNets`](../LogicNets/ANALYSIS.md) and [`LogicNets-FCCM`](../LogicNets-FCCM/ANALYSIS.md): the source of the
  benchmark functions (Fraser is a co-author of both).
- [`NeuraLUT-Assemble`](../NeuraLUT-Assemble/ANALYSIS.md) cites it as [19]: "[19] and [20] focus on post-training
  hardware optimization, whereas our contributions are in the training process itself" (NLA p. 3);
  [20] is ReducedLUT (table decomposition with don't cares), not in the corpus.
- [`LUT-LLM`](../LUT-LLM/ANALYSIS.md) cites it as [23], among "prior memory-based accelerators" — a loose citation.
- [`SparseLUT`](../SparseLUT/ANALYSIS.md): the other §T1b tool (connectivity, not synthesis).
- [`NeuraLUT`](../NeuraLUT/ANALYSIS.md): its richer tables compress worse in synthesis — the regime this tool
  targets.

## Survey placement (stage 3 T1)

Current row (§T1b): `LUTSynthDC†` · `non-Q` · `S3` · stage type `—` · "BDD/cofactor minimisation of general truth
tables. **Boundary case — a logic-synthesis paper**".

- **Subsection: keep in §T1b, as a tool, not a design** (Notes-005 S-2). It designs no network and no datapath;
  it implements other papers' tables. Its value to §T1b: the table that LogicNets enumerates is not what
  reaches the fabric — exact synthesis shrinks it 1.3–2.9×, and don't cares shrink it further by making it
  approximate.
- **non-Q: confirmed.** Swap the format for INT8: the method is unchanged (it is format-agnostic and also maps a
  DCT); only the tables would be too large to enumerate, which is LogicNets' constraint, not this paper's
  decision. **Level `SYS`: confirmed.**
- **Path `S3`**: as scope, inherited from the S3 tables it maps; nothing returns to arithmetic.
- **Stage type**: `—` now. Notes-005 S-8 proposes `S3T1` for SparseLUT (also a tool) but omits LUTSynthDC.
  The two tools should match: both `S3T1` marked "tool", or both `—`.
- **Row text**: "general truth tables" overstates it; the paper targets "random-looking dense functions"
  (LogicNets neurons, a DCT) and loses to Vivado on 6- and 8-input neurons.

## Venue note check

`QuantArchSurvey/venues/FCCM/notes/lut-synthesis.md` (reader Wei, 2026-09-25). Numbers checked and correct:
JSC-L 22,997 vs 35,419 LUTs, 89 vs 1,207 s; rarity 1: 17,687 LUTs, 73.01%; rarity 4: 15,815, 72.99%; NID-L 1,025,
93.10% vs 93.12%; widths (β 1/2/3; JSC_L βi 4, δ 7; NID βi 1; MNIST δ 4); baselines; AMD EPYC host; FBDD fallback;
exponential runtime.
Errors and omissions:
- **"NID-L rarity 1: 1,025 vs 4,057 LUTs"** — 4,057 is the proposed method *without* don't cares (Table IV
  rarity 0), not Vivado (6,672). As written, it reads like a baseline comparison.
- Omits that the method is **larger than Vivado** on JSC_S and MNIST_S and only 1.28× better on MNIST_M.
- Omits that the LogicNets benchmark networks were retrained (accuracies differ from the FPL paper).
- §3.2 cites "Secs. III-B, IV-C" for the mux grouping and ABC iterations; they are in §IV-C only (§III-B is
  variable reordering).
- No authors, DOI (10.1109/FCCM60383.2024.00023) or pages (126–132); links only the author-page PDF.
- `BINARY` `LUT` `MIXED` describe the benchmark networks, not the method — harmless for a `non-Q` row, but worth
  a word.

## For the note

**§1**: Logic synthesis for dense, random-looking truth tables (LogicNets neurons): BDD node counting directly
on truth tables, variable reordering, and two-sided-match merging of training-set don't cares; about 1.5× fewer
6-LUTs than Vivado (0.90–2.93× per network, LUT counts only), another ~23% at unchanged test accuracy with
unseen patterns as don't cares.
**Axes**: `SYS`, `non-Q`, `S3`; stage type `S3T1` (tool) or `—`, matched with SparseLUT — owner's call.

## Abstract (verbatim)

> Many EDA applications deal with logic functions representing complex mathematical computations. Although in
> many cases, these functions depend on a small number of inputs, they often resemble random functions, making
> it hard to synthesize them using the traditional methods based on SOP minimization. This paper describes
> efficient synthesis and LUT mapping for this class of functions using a novel method that implements
> BDD-based minimization based on truth tables. The paper also investigates optimization with don't cares,
> when the outputs of a function are unspecified for some inputs, which is particularly useful in machine
> learning applications that trade accuracy for area. Compared to optimization and mapping used in academic and
> industrial tools, our method works faster and results in 1.5x smaller networks, while extra 20% area
> reduction was possible with don't cares at almost no accuracy cost.
