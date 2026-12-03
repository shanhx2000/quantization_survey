# SparseLUT — paper notes

**SparseLUT: Sparse Connectivity Optimization for Lookup Table-based Deep Neural Networks**
Binglei Lou, Ruilin Wu, Philip Leong (School of Electrical and Computer Engineering, The University of Sydney, Australia)
**FCCM 2025** (2025 IEEE 33rd Annual International Symposium on Field-Programmable Custom Computing Machines),
**one-page poster, p. 270** ｜ DOI: **10.1109/FCCM62733.2025.00030**
Publication info verified 2026-12-01 via Crossref (`api.crossref.org/works/10.1109/FCCM62733.2025.00030`:
same title and three authors, page `270-270`, container FCCM 2025, issued 2025-05-04). The team note
`QuantArchSurvey/venues/FCCM/notes/sparselut.md` gives the same page and DOI. The arXiv PDF prints no
venue line, and its arXiv record has **no `comments` field and no journal reference** (arXiv API, 2026-12-01).
**What is archived here is the full-length arXiv preprint, not the one-page FCCM poster.** They are two
different documents. The poster was not obtained (its only copies are on fccm.org and IEEE Xplore, outside
the provenance rule), so **the two were not compared**: every statement below is about the preprint.
Archived here: arXiv **2503.12829v1** (17 Mar 2025, the only version; the team note cites the same v1 as the
"companion preprint") ｜ 10 pages

Status: **analysis ready** ｜ Last updated: 2026-12-01
Tags: `LUT-network` `FPGA` `connectivity` `dynamic-sparsity` `training` `non-Q`
How far it was read: **everything** (10 pages). Secs. I–V, Algorithms 1–2 and Tables I–IV read line by line;
Figs. 2, 3 and 7 read from 200-dpi renders; Figs. 5–6 (heatmaps, box plots) read for their stated
conclusion only; references skimmed.

> Original: https://arxiv.org/abs/2503.12829v1
> The PDF is **not committed** (1.0 MB). Re-download: `curl -sSL -o 2503.12829v1.pdf https://arxiv.org/pdf/2503.12829v1`
> Extract text: `python3 extract.py` → `extracted/` (committed, greppable)
>
> **Why this paper is in the survey**: filed 2026-12-01 at the human's request while reading stage 3 T1
> of `QuantArchSurvey/survey/stage3/t1-into-the-table.md`, subsection **T1b** ("The table holds a trained
> function — FPGA soft logic"), where it is a `non-Q` row. It is the evidence that, at a fixed table size,
> *which* inputs a LUT neuron sees is an accuracy lever of its own, independent of the numeric format.

Abbreviations used in this file: **LUT** look-up table; **LUT-DNN** LUT-based deep neural network (the
paper's term); **F** fan-in, the number of inputs per table neuron; **β** bit width of each neuron input and
output; **D** polynomial degree (PolyLUT); **A** number of sub-neurons summed (PolyLUT-Add); **DeepR** Deep
Rewiring; **RigL** Rigged Lottery; **JSC** jet substructure classification; **FF** flip-flop; **OOC**
out-of-context synthesis; **pp** percentage points; **S3 / S3→S2** stage codes of `QuantArchSurvey/TAXONOMY.md`
§4 (S3: the multiply is not an arithmetic GEMM; S3→S2: the design leaves that domain and hands an ordinary
number back to arithmetic).

---

## Brief

**Motivation.** A LUT-DNN neuron with F inputs of β bits becomes a truth table of 2^(βF) entries, so F is
kept small (2–6). LogicNets, PolyLUT, PolyLUT-Add and NeuraLUT all choose those F inputs **at random**.
Layer-level pruning methods do not enforce a per-neuron fan-in.

**Overview.** A training-time search for a per-neuron connectivity mask under a hard fan-in limit F:
DeepR-style parameters (θ magnitude, fixed random sign), random regrowth when a neuron has fewer than F
active edges, a gradual penalty (then hard removal) when it has more. The mask replaces the random mask in
the host network, which is retrained and compiled with its own unchanged flow.

**Pros.** Clean ablation (same host, same F, same β; only the mask changes); post-route hardware shown to be
unchanged; applies to four host families. **Cons.** No hardware contribution; gains on the high-accuracy JSC
models are 0.05–0.17 pp; baseline accuracies in Table IV are partly quoted from prior papers.

**Where it applies.** Stage 3 T1b as a non-Q training satellite of the LogicNets → PolyLUT → NeuraLUT line.

---

## Conclusions

1. **The contribution is a connectivity mask, nothing else.** "It can be applied to any LUT-DNN without LUT
   or routing resource overhead as it only affects how the F inputs in Figure 1 are chosen" — **verified**
   (Sec. I, contribution 1). The flow "generates the connectivity feature mask M ... and directly replaces the
   random connectivity ... The subsequent steps, including DNN re-training, neuron-to-LUT conversion, and RTL
   file generation, remain unchanged" — **verified** (Sec. III-C, Fig. 4).
2. **The mask search is done in full precision.** "Full-precision training is used for faster convergence and
   better precision in identifying critical connections" — **verified** (Sec. IV-B, p. 6). The host is then
   retrained at its own β (Table II). So the numeric format plays no part in the contribution.
3. **What the table holds is set by the host, and in every host nothing returns to ordinary arithmetic.**
   Fig. 3 (**verified from figure**): after training, a neuron is a "pre-calculated truth table" with β×F input
   wires, β output wires and 2^(β×F) entries; for LogicNets, PolyLUT and NeuraLUT the weights, the sum, the
   polynomial expansion or sub-network, the activation and the quantizer are all inside it. For PolyLUT-Add the
   A sub-neuron tables feed an "adder" block, and the paper costs that block at O(2^(A(β+1))) LUTs (Sec. II-A)
   — exponential in its input bits, i.e. the adder is **itself a truth table, not a carry-chain adder**
   (**inferred** from the cost expression; the paper does not say so in words). The only non-table hardware
   in the reported designs is pipeline registers (the FF counts of Fig. 7).
4. **Accuracy gains are real where random sparsity loses information, and small elsewhere.** Up to +2.13 pp
   on MNIST and +0.94 pp on JSC — **verified** (abstract; Table IV). The paper ties the size of the gain to the
   gap δ between a dense model and the random-sparse one: δ > 3% on MNIST, about 0.8% on most JSC models
   — **verified** (Sec. IV-D). On the four high-accuracy JSC models the gain is +0.05 to +0.17 pp (Table IV,
   **verified**; the differences are our subtraction).
5. **No hardware cost** at the same clock-cycle budget: "SparseLUT achieves similar hardware consumption, and
   the F max comparison shows no speed penalty" — **verified** (Sec. IV-D, Fig. 7). Fig. 7 is a bar chart
   without numbers, so "similar" cannot be quantified from the paper.

---

## Method

**Parameterisation** (Sec. III-A, Algorithm 1). Each edge k has a trainable θ_k ≥ 0 and a constant random
sign s_k ∈ {−1, +1}; the effective weight is w_k = θ_k · s_k · 1(θ_k > 0). Initial θ = |W0| ⊙ mask with
initial fan-in F_i (set to N, i.e. a dense start, in the experiments).

**Training** (Algorithm 2). Every step, active θ_k get θ_k ← θ_k − η∂E/∂θ_k − ηα + ηv_k (v_k Gaussian noise,
as in DeepR); an edge whose θ goes negative becomes inactive. Per neuron, R = active edges − F_o.
R < 0: activate |R| random inactive edges at θ = ε1 (10^−12). R > 0 and t < T: subtract ε2
(10^−5 to 10^−4) from the |R| lowest-ranked edges ("progressive sparsification"); t ≥ T: set them to 0
("fine-tuning", strict fan-in). Output: binary mask M. 300 epochs, T = 240, AdamW (Sec. IV-B).

**Deployment.** M replaces the host's random mask; the host is retrained with its published settings
(Table II) and compiled by its own flow.

**Hosts and table sizes** (Table II, **verified**; entries per table = 2^(βF), our arithmetic):

| Dataset | Host | β | F | entries per neuron table |
|---|---|:-:|:-:|---|
| MNIST | PolyLUT HDR (D = 1, 2) / NeuraLUT HDR-5L | 2 | 6 | 2^12 = 4096 |
| MNIST | PolyLUT-Add HDR-Add2 | 2 | 4 | 2^8 per sub-neuron, plus the adder table |
| JSC high | PolyLUT JSC-XL | 5 | 3 | 2^15 |
| JSC high | NeuraLUT JSC-5L | 4 | 3 | 2^12 |
| JSC low | PolyLUT JSC-M Lite | 3 | 4 | 2^12 |
| JSC low | NeuraLUT JSC-2L | 4 | 3 | 2^12 |

First layers of the JSC-XL models use β_i = 7 with F_i = 2 or 1 (Table II remarks). PolyLUT with D = 1 is
LogicNets.

## Key numbers, with their frame

All accuracies are test accuracy; "random" is the host as originally published (Sec. IV-D: these values
"are sourced from referenced papers and open-source projects"). Hardware: xcvu9p-flgb2104-2-i, Vivado
2020.1, OOC synthesis, default place and route (Sec. IV-B).

| Setting | Host / dataset | Metric | Baseline (random mask) | SparseLUT | Source |
|---|---|---|---|---|---|
| β = 2, F = 6, D = 1 | PolyLUT (= LogicNets) / MNIST | accuracy | 93.76% | **95.89%** (+2.13 pp); dense 98.55% | Table IV |
| β = 2, F = 6 | NeuraLUT HDR-5L / MNIST | accuracy | 95.20% | 96.96%; dense 98.61% | Table IV |
| β = 4, F = 3 | NeuraLUT JSC-2L / JSC | accuracy | 72.01% | **72.95%** (+0.94 pp); dense 73.34% | Table IV |
| β = 5, F = 3, D = 1 | PolyLUT JSC-XL / JSC | accuracy | 74.48% | 74.65% (+0.17 pp); dense 75.46% | Table IV |
| 5 MNIST hosts | random (5 seeds, box) vs SparseLUT | accuracy | random-sparsity range | above it by 1.4–2.1% | Fig. 6, Sec. IV-C |
| all 15 Table IV models | post-route LUT, FF, Fmax | — | random mask | "similar", no Fmax penalty, same cycle count | Fig. 7 (no numbers) |

## Fairness

- **Iso-hardware, iso-host, iso-β, iso-F**: only the mask differs. This is a clean ablation.
- **Not iso-training**: SparseLUT adds a full 300-epoch mask search before the host's own retraining.
- **Baseline provenance is mixed.** Sec. IV-B says "All results in this section are obtained by retraining
  the models using their publicly available implementations", while Sec. IV-D says the random-sparsity
  accuracies in Table IV "are sourced from referenced papers and open-source projects". The two statements
  do not agree; Table IV's baseline column is best read as published numbers.
- **Seeds**: random sparsity has 5 seeds in Fig. 6; the number of SparseLUT runs is not stated.
- **Quote:** +2.13 pp (MNIST, PolyLUT D = 1, β = 2, F = 6) and +0.94 pp (JSC-2L NeuraLUT, β = 4, F = 3),
  each with "versus the published random-mask host". **Do not quote** "no hardware overhead" as a number:
  Fig. 7 gives none.

## Cost and requirements

- **Training only**: one extra full-precision training run per model to find M; inference hardware unchanged.
- **Retraining**: the host is retrained from scratch with M (quantization-aware at β, as the host requires).
- **Table cost**: unchanged, 2^(βF) entries per neuron; SparseLUT never changes F or β.
- **Accumulator**: none of its own; the hosts fold the sum into the table (conclusion 3).
- Code: https://github.com/bingleilou/SparseLUT (not checked).

## Limitations and open questions

- Regrowth is uniformly random; the paper names guided regrowth as future work (Sec. V).
- The mask is found in full precision and then used at β = 2–5 bits: whether a quantization-aware mask search
  would choose differently is not tested.
- No numbers behind Fig. 7, so the "similar" hardware claim cannot be checked per model.
- Only MNIST and JSC; both are the family's standard benchmarks.

## Relation to other entries

- Hosts: [`LogicNets`](../LogicNets/ANALYSIS.md), [`PolyLUT`](../PolyLUT/ANALYSIS.md),
  [`NeuraLUT`](../NeuraLUT/ANALYSIS.md) (directories filed in parallel on 2026-12-01). PolyLUT-Add (FPL'24,
  same first author) is not filed.
- [`LogicShrinkage`](../LogicShrinkage/ANALYSIS.md) learns **how many** inputs each LUT keeps (variable K by
  pruning); SparseLUT fixes F and learns **which** inputs. `lut.md` calls SparseLUT "Logic Shrinkage's
  question asked again"; it is the neighbouring question, not the same one.
- [`HGQ-LUT`](../HGQ-LUT/ANALYSIS.md) (FCCM'26) solves the same connectivity problem by quantization: every
  input–output pair gets a 1-input table and a 0-bit quantizer prunes the unneeded ones. That turns this
  paper's non-Q question into a Q one.
- [`KANELE`](../KANELE/ANALYSIS.md) (FPGA'26) prunes whole edge tables by their L2 norm, another answer to
  "which edges survive".

## Survey placement (stage 3 T1)

**Current row** (`t1-into-the-table.md` §T1b): SparseLUT†, 2025, FCCM, **non-Q**, Path `S3`, Stage type `—`,
"Prune-and-regrow connectivity for a LUT network. `non-Q`: the contribution is connectivity".

- **What is tabulated, and is any arithmetic left?** Nothing new: the host's whole neuron (F inputs × β bits →
  β bits, 2^(βF) entries), trained then enumerated by the host's flow, in LUT6 soft logic. In LogicNets,
  PolyLUT and NeuraLUT hosts no arithmetic remains; in PolyLUT-Add the adder is costed as a table
  (conclusion 3, inferred). Only pipeline registers. So for this paper's hosts `lut.md` question 2's reading
  ("nothing returns to arithmetic") **holds**.
- **Q vs non-Q — agree with non-Q.** Swap the format for INT8: the mask search survives untouched (it already
  runs in full precision). What would not survive is the host (2^(8·6) entries per neuron), but that is the
  host's quantization, not this paper's. Against: the fan-in budget F exists because of the β-bit table cost,
  so the problem is created by quantization; TAXONOMY §2 misreading ① ("does the design depend on how its
  values are represented?") is exactly the argument to reject here.
- **Stage**: `S3`, inherited from the host; no stage-type code of its own (`—` is right: no numeric design
  object).
- **Belongs in T1b?** As a cited satellite, yes; as a body paper, no. Level `ALGO`, no hardware of its own. It
  is useful for one sentence: at fixed table size, choosing the table's inputs well is worth up to 2 pp.

## Venue note check

Team note: `QuantArchSurvey/venues/FCCM/notes/sparselut.md` (reader Wei, 2026-09-26). It labels poster
content and companion content separately. **Poster-side claims could not be checked** (poster not archived);
companion-side claims were checked against the preprint.

- Correct against the preprint: θ/sign parameterisation and θ·sign·1(θ>0) (Alg. 1); 240 of 300 epochs
  (Sec. IV-B); β = 2 for MNIST, 3/4/5 for JSC, 7-bit first-layer exceptions (Table II); 93.76 → 95.89 and
  72.01 → 72.95 (Table IV); VU9P, Vivado 2020.1 OOC (Sec. IV-B); dense accuracy "a reasonable indicator
  rather than an upper bound" (Sec. IV-D).
- **Locator slip**: "The number of logical table entries is unchanged ... (Fig. 4)" — that statement is in
  Sec. IV-D with Fig. 7; Fig. 4 is the workflow.
- **Omission**: the preprint contradicts itself on baselines (Sec. IV-B "retraining" vs Sec. IV-D "sourced
  from referenced papers"); the note mentions only the second.
- **Omission**: high-accuracy JSC gains are 0.05–0.17 pp; the note's "smaller gains on JSC" is right in
  direction but gives no size.
- **Omission**: Fig. 7 has no numbers, so the note's "Similar LUT/FF counts" is the paper's word, not a
  measured margin.
- The note's opening section is in Chinese; not an error, but survey text drawn from it needs English.

## For the note

**§1 one line.** Fixed-fan-in prune-and-regrow search (full precision) for which F inputs each LUT neuron
sees; drop-in mask for LogicNets/PolyLUT/PolyLUT-Add/NeuraLUT; up to +2.13 pp MNIST, +0.94 pp JSC at
unchanged table size and post-route cost.

| Axis | Proposed | Evidence |
|---|---|---|
| Level | `ALGO` | training algorithm only |
| Q-oriented | `non-Q` | mask search is full precision; survives an INT8 swap |
| Data type | `LUT` (inherited, β = 2–5, first layers 7) | Table II |
| Stage | `S3` (host's), Stage type `—` | no numeric design object |

**§4 fairness.** Iso-host, iso-β, iso-F, iso-hardware; not iso-training (extra search); baselines partly
published numbers. Quote +2.13 / +0.94 pp with that frame; no numbers behind "no overhead".

## Abstract (verbatim)

> The deployment of deep neural networks (DNNs) on resource-constrained edge devices such as
> field-programmable gate arrays (FPGAs) requires a careful balance of latency, power, and resource usage
> while maintaining high accuracy. Existing Lookup Table (LUT)-based DNNs, including LogicNets, PolyLUT,
> PolyLUT-Add, and NeuraLUT, exploit native FPGA resources with random sparse connectivity. This paper
> introduces SparseLUT, a connectivity-centric training technique tailored for LUT-based DNNs. SparseLUT
> leverages a non-greedy training strategy that prioritizes the pruning of less significant connections and
> strategically regrows alternative ones, resulting in efficient convergence to the target sparsity.
> Experimental results show consistent accuracy improvements across benchmarks, including up to a 2.13%
> increase on MNIST and a 0.94% improvement for Jet Substructure Classification compared to random sparsity.
> This is done without any hardware overhead and achieves state-of-the-art results for LUT-based DNNs.

(Abstract of arXiv v1. The FCCM poster's text was not read.)
