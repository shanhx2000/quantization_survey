# Notes-004 — Stage 3 §T1a FPGA rows: the owner's reading, checked against the papers

*Created 2026-12-01 at the human's request: "Create a note to collect these observations. Verify my
understanding and re-think the category of those papers. In the note, mark suggested changes."
Companion: [Notes-005](Notes-005-stage3-t1b-lut-networks-reading.md) (§T1b). Slides: the "Into the Table: T1
Paper Reading" deck, section "Re-reading §T1a".*

> **Applied 2026-12-01, at the human's request ("apply the observation and suggested changes in T1a").**
> In `QuantArchSurvey/` (uncommitted there):
> - **S-1, S-2, S-3, S-6:** the four rows were removed from §T1a of `survey/stage3/t1-into-the-table.md`,
>   with a "Moved out of §T1a" note and counts updated (T1 23, §T1a 10).
> - **S-4, S-5:** the Table-Lookup MAC and TeLLMe rows gained the full-text details, and the Writing
>   guidelines §1, §2.3, §2.5 and §3 were updated.
> - **Logs and suggestion notes:**
>   - cross-check log rows in `others-need-review.md`;
>   - suggestion notes in `stage2/t5-bit-splitting.md`, `stage2/t2-mixed-precision.md` and
>     `stage3/t3-off-gemm.md`;
>   - a *Suggested modifications* section appended to the venue notes dense8, bramac, m4bram, lut-llm,
>     tlmac, tellme, vim-q and lut-dla.
> - **Left alone:** venue indexes, the notes' tag tables and `papers.md`; those are the owners' step.
> - **S-7 (the membership test) is deferred** ("do it later").
>
> `survey/gen/5-check.py`, run in a scratch copy before and after with the stopgap for unnamed rows: 501
> findings both times, no new ones.
>
> **Correction, same day:** the published FPGA'26 paper is titled "TeLLMe" (DOI 10.1145/3748173.3779191);
> only arXiv 2510.15926v2 is "TeLLMe v2". The tellme.md title is therefore right, and the "title lacks
> v2" item below is withdrawn. The published version has the same TLMM design: G = 3, 3^G entries, Q = 16
> copies, Table 4.

**Scope.** Six §T1a rows of `QuantArchSurvey/survey/stage3/t1-into-the-table.md` that the human commented on
after the 2026-11-30 reading (Dense8bitMAC, BRAMAC, M4BRAM, Table-Lookup MAC, TeLLMe, LUT-LLM), plus LUT-DLA
for the comparison the human asked for. Each observation is quoted verbatim, then checked against the full
text. **Nothing in `QuantArchSurvey/` was edited**; suggested changes are marked **▶ S-n**.

**Evidence.** BRAMAC, M4BRAM, Table-Lookup MAC, TeLLMe, LUT-LLM and LUT-DLA were re-read in full from arXiv on
2026-12-01 and filed in `survey/papers/` (`analysis ready`); their `ANALYSIS.md` files carry the page and
section references. Dense8bitMAC has no arXiv version; it was checked against the FCCM proceedings text read
for the 2026-11-30 deck (§III-A/B, Table I, Figs. 2–5), which the provenance rule does not let us archive.

Abbreviations: **μ** group size, the number of operands whose pattern indexes one table (the §5.1 draft's
symbol; **v** in the human's note); **N** readers (output columns) per table and **B** bit planes, as in the
draft's saving formula 1 − 1/μ − 2^μ/(NB); **MAC2** BRAMAC's two-term multiply-accumulate; **BPE** M4BRAM's
in-BRAM processing element; **DSP** FPGA hard multiplier block; **M20K** Intel 20 kb block RAM; **ALM**
adaptive logic module; **LUTRAM** distributed RAM in FPGA LUTs; **VQ** vector quantization; **QAT**
quantization-aware training; **S2T5** stage-2 bit splitting; **S2T2** stage-2 mixed precision; **S3T1** stage-3
"into the table"; **S3T3a** stage-3 codebook arithmetic.

---

## Conclusions

| Paper | Your reading | Verdict | Now | Suggested |
|---|---|---|---|---|
| Dense8bitMAC | bit split, decomposed work spread over FPGA resources; not T1 | **confirmed** | §T1a · `S2T5 · S3T1` | out of §T1a; `S2T5` only (▶ S-1) |
| BRAMAC | bit split, BRAM as scratchpad for a v = 2 product, no reuse, no reduction | **confirmed, one nuance**: W1+W2 is reused across the activation's n bit planes; nothing is shared across outputs | §T1a · `S2T5 · S2T2 · S3T1` | out of §T1a; `S2T5` primary (▶ S-2) |
| M4BRAM | BRAMAC with a memory/MAC dual mode; still bit split | **mechanism confirmed; "dual mode" corrected**: BRAMAC already has the mode switch. M4BRAM adds mixed precision, weight duplication and a free port | §T1a · `S2T2 · S2T5 · S3T1` | out of §T1a; `S2T2 · S2T5` (▶ S-3) |
| Table-Lookup MAC | one table per activation bit slice; w·b becomes a lookup; table in FPGA LUTs; T1; reused; index may be non-analytic | **mostly confirmed, two corrections**: one table per *weight group*, read by every bit plane; the *index* must keep binary place values, it is the *weights* that may be non-analytic | §T1a · `S2T5 · S3T1` | stays; fix the class (▶ S-4) |
| TeLLMe | TLMM like bitnet.cpp and Platinum; μ = 3 | **confirmed**, with differences that matter for §5.1: full 27-entry table, 16 duplicated copies, and it cites neither | §T1a · `S3T1 · S2T3` | stays (▶ S-5) |
| LUT-LLM | like LUT-DLA | **confirmed**: LUT-DLA's direct successor, and like it a table of learned centroid products | §T1a · `S3T1 · S2T3 · S2T1` | **move to §T3a** next to LUT-DLA and OASIS (▶ S-6) |

**The re-think in one line.** Four of the six (Dense8bitMAC, BRAMAC, M4BRAM, LUT-LLM) fail §T1a's own
definition for one of two reasons. Either no table entry is read by more than one product, so nothing is
reused (Dense8bitMAC, BRAMAC, M4BRAM). Or the entries are learned, not derived from the operands (LUT-LLM). A
membership test that says both out loud is proposed in [Re-thinking §T1a](#re-thinking-the-t1a-membership-test)
(▶ S-7).

---

## 1. Dense8bitMAC (FCCM 2020)

> *"Feel not fit Stage3 T1. It's more like a bitsplit based decomposition and assign decomposed compute to
> various resources on FPGA."*

**Confirmed.** The paper's goal is "to improve the performance density of the mainstream FPGA" (abstract,
§I). It builds 8-bit multipliers three ways and mixes them in each 16-element dot product:
- **DSP:** an 18×7 unsigned multiply packs two 7-bit products into one DSP, with a 3-bit correction from a
  small table in soft logic (§III-A).
- **M20K:** the block RAM is configured as a dual-port ROM with an 11-bit address and 10-bit output, holding
  **all products of a 7-bit × 4-bit pair**. The multiplier is split into nibbles B[3:0] and B[6:4]; the
  two sub-products are shifted and added (§III-B, Figs. 2–4). INT8 needs separate signed and unsigned nibble
  tables.
- **ALM:** pure soft-logic multipliers from the vendor IP.

Each PE uses 11 DSP-based multipliers plus 5 built from M20Ks or logic (Table I). So the "table" is a
**ROM multiplier**: a constant table of products, one lookup per sub-product, no entry shared between
products. The bit splitting (nibbles) is real; the lookup is just one of three ways to build a multiplier.

**▶ S-1.** Remove Dense8bitMAC from the §T1a table, or move it to §2.4 of the Writing guidelines ("Two other
routes into the table (keep short)") as the contrast case: *a product table without reuse is a multiplier,
not LUT computing.* Stage type `S2T5` only; it is already a row of `stage2/t5-bit-splitting.md`, and its line
246 ("A small table of partial products") already describes it correctly.

## 2. BRAMAC (FCCM 2023)

> *"Also bit split without reuse. It uses BRAM as a scratchpad for the computation of v=2 inner product.
> There's no computation reuse and reduction."*

**Confirmed, with one nuance.** **Verified** (`survey/papers/BRAMAC/ANALYSIS.md`):
- **The table is built per MAC2, at run time.** Two copy cycles bring W1 and W2 from the main array into rows
  of a small "dummy array". One SIMD add writes W1+W2. Row 0 is hard-wired to 0 (§III-C1, §IV-A, Fig. 4).
- **One lookup is a length-2 product:** `psum = W1·I1[i] + W2·I2[i]` for activation bit i (Alg. 1, line 3).
  Bit planes are summed with shift and add in a P row, MSB first. The dot product is summed by ordinary
  adds in an Acc row, one per MAC2.
- **Reuse:** each stored set is read **n = 2, 4 or 8 times**, once per activation bit, then overwritten by
  the next MAC2.
  - No reuse across input vectors: the 2SA variant *copies* the same weights into a second array.
  - No reuse across outputs: one 2-bit index drives all 20/10/5 SIMD lanes, but each lane reads its own
    table for its own output.
- **The "scratchpad" reading is exact.** The dummy array is a 7-row SRAM (0, W1, W2, W1+W2, inverter, P,
  Acc). The main array keeps serving as memory except for 1–2 cycles per MAC2 (§IV-C).

**The nuance.** W1+W2 *is* reused, n times, within one MAC. In the draft's terms the table has **μ = 2 and
N = 1 reader**:
- Bit-serial without the table: 2 adds per bit plane, 2n in all.
- With the table: n accumulations plus 1 construction add, n + 1 in all.
- Saving: 1/2 − 1/(2n), which is **43.75% at 8-bit activations** and approaches the 1 − 1/μ = 50% ceiling only
  as n grows (*inferred*, arithmetic).

So "no reuse" is right across products and wrong within one. "No reduction" is right beyond μ = 2. The
point for §5.1: **this is LUT-GEMM with the reader count driven to one**, where it collapses into bit-serial
MAC with one pre-added pair.

*Inferred, worth a sentence:* activation bit planes indexing precomputed sums of fixed weights, then shift and
accumulate, is the structure DSP designers call **distributed arithmetic**. BRAMAC (μ = 2), M4BRAM (μ = 2) and
Table-Lookup MAC (μ = 3) are all instances. None of the three papers uses the term (full-text search).

**▶ S-2.** Remove BRAMAC from §T1a. Make `S2T5` primary (it is already in `stage2/t5-bit-splitting.md`) and
drop or demote `S3T1`; `S2T2` is thin. **Also flag the Q asymmetry:** BRAMAC is `non-Q` and M4BRAM `Q` for the
same mechanism.

## 3. M4BRAM (FPT 2023)

> *"Feels like BRAMAC but with dual mode, allowing the BRAM to switch between memory mode and mac mode. Still
> bitsplit. (need double check)"*

**Mechanism confirmed; the "dual mode" part needs correcting.** **Verified**
(`survey/papers/M4BRAM/ANALYSIS.md`):
- **Same mechanism, in the paper's own words:** "based on the dummy BRAM array of BRAMAC", "extends some
  concepts from BRAMAC". The same {0, W1, W2, W1+W2} set, read once per activation bit (§IV-F).
- **Dual mode is not new.** BRAMAC already has a MEM/CIM mode cell. M4BRAM also has a mode-SRAM cell, and in
  compute mode the block is still a 512×32 simple dual-port RAM:
  - port B stays readable by the DSPs throughout;
  - port A is busy 2 cycles per MAC2 and otherwise loads the next tile.

  So it computes and serves memory at once, partly.
- **What is new:**
  - **Decoupled precision:** weights 2/4/8-bit, fixed in configuration SRAM; activations 2–8-bit, per layer.
  - **A duplication shuffler** with N_I ∈ {1, 2, 4}. It copies one weight slice into 2 or 4 BPEs, each with
    its own activation pair: **duplication, not sharing**, and N_I is a configuration setting.
  - Single-port compute, and an L variant with banking.
- **Still bit split:** yes, bit-serial activations as in BRAMAC.
- No stored set is read by more than one output.
- The paper contradicts itself on BRAMAC: "only … N_I = 1" (§IV-C) vs "N_I = 2" (Table II).

**▶ S-3.** Remove M4BRAM from §T1a. Stage types `S2T2 · S2T5`; mixed precision is its own contribution, and it
is already a row of `stage2/t2-mixed-precision.md`. In the Writing guidelines' §2.3 (class 2), M4BRAM's 1–4
"copies" are duplication of a single-reader table, not a shared table.

## 4. Table-Lookup MAC (FPGA 2024)

> *"For each weight group, it generates a table for each activation bit slice, thus transferring inner
> product of weights and activation bit slice $w*b$ into a table lookup. Such table is written into FPGA LUT
> unit. Can be viewed as Stage3 T1. Table is reused and the index of activation slice can be viewed as (or
> support) non-analytical."*

**Mostly confirmed; two corrections.** **Verified** (`survey/papers/TableLookupMAC/ANALYSIS.md`):

| Your claim | Paper |
|---|---|
| a table **for each activation bit slice** | **One table per weight group**: the 2^3 = 8 subset sums of 3 weights (a kernel row). **Every** bit plane reads the same table, and the result is shifted by b (Eq. 3) |
| w·b becomes a lookup | ✓ (Eqs. 3–4) |
| written into FPGA LUTs | ✓, and **at compile time**. The TLMAC compiler writes the sums into LUT-6 INIT bits, "synthesised into the FPGA's bitstream" (§4–5); the table is never rebuilt at run time. One LUT-6 holds one output bit of 64 entries (8 weight groups × 8 sums); an array is B_w + 2 LUT-6s |
| can be viewed as §T1 | ✓. Exact, analytically generated sums: the cleanest FPGA member of §T1a after TeLLMe |
| table is reused | ✓, more than you said: across the B_a bit planes, across every window position, and **across outputs**. Weight groups are deduplicated ("stored once within their cluster"), and one array feeds several of the 192 accumulators per step (§3.2, §4, §5.1) |
| the activation index can be non-analytic | **✗, the other way round.** The bit-plane identity a = Σ_b 2^b·a_b and the shift-by-b accumulation need the activations to be **binary numbers with place values**. What may be non-analytic is the **table content**: the weights are pre-summed offline, so any weight values work |

What arbitrary activation codes would need (*inferred* from Eqs. 2–4):
- **Per-plane scales:** replace the shift by a multiply by α_b, or move the plane index into the LUT's
  select bits.
- **Truly arbitrary codes:** whole-code tables with G·k ≤ 6, at the exponential cost of Eq. 2.

N2UQ works with TLMAC because its output levels are uniform.

**A further finding.** The Writing guidelines' §2.3 lists Table-Lookup MAC under **class 2** (table in each
PE). But its tables are **shared** through switches by many accumulators, and the design is
**routing-limited**: the 4-bit block 8 fails routing (§6.2.2), and the last 2-bit layers need "almost complete
connectivity". That is the class-1 problem (broadcast wiring), solved with deduplication and placement.

**▶ S-4.** Keep in §T1a (`S2→S3`, `S2T5 · S3T1`). In Writing guidelines §2.3/§2.5, move Table-Lookup MAC to
class 1, or call it a hybrid: shared, compile-time tables reached through routing. Fill its "check" cell: μ = 3,
8 entries per weight group, 64 per LUT-6.

## 5. TeLLMe (FPGA 2026)

> *"core TLMM is similar as bitnet.cpp and platinum. $\mu=3$ for ternary."*

**Confirmed.** **Verified** (`survey/papers/TeLLMe/ANALYSIS.md`):
- **Group and table:** G = 3 ternary weights form a 5-bit code that indexes **3^3 = 27** sums of the token's
  INT8 activations, each 10 bits (§3.2.1, §4.1). It is LUT-GEMM in the draft's direction: weights index
  activation sums.
- **The differences that matter for §5.1:**
  - **Full table, by measurement.** The half table (13 entries plus a sign) costs 35,200 LUTs against 23,082
    for the full table at equal parallelism (Table 4): the negation is paid per reader.
    - Platinum also uses a half table: c = 5, "LUT size reduction via symmetry" (your Platinum
      `method.tex`).
    - bitnet.cpp's ternary kernels also use one: a 3-weight group with a mirrored table and a sign bit. This
      is from memory of the bitnet.cpp paper and was **not checked here**.
  - **Duplicated, not broadcast or local.** Q = 16 copies of each table, one reader each, 448 copies in
    LUTRAM. Each copy serves k/Q output columns in sequence.
  - **What it cites:** **neither bitnet.cpp, nor Platinum, nor LUT Tensor Core** (full-text search). It
    names T-MAC and Table-Lookup MAC as its LUT predecessors (§2.1, §2.3) and compares no LUT kernel
    experimentally.

**▶ S-5.** Keep in §T1a. In `tab:g3:lut-works`: Weight "Ternary, 3 per 5-bit code"; Activation "INT8";
Scale-up "Duplicated, 16 copies"; Table entries "27, μ = 3". Its Table 4 is the counterpoint to the draft's
sentence on halving the table by sign symmetry (Platinum, LUT Tensor Core).

## 6. LUT-LLM (FCCM 2026), and how it differs from LUT-DLA (HPCA 2025)

> *"Alike LUT-DLA. Provide me a further discussion about how it differs from LUT-DLA."*

**Confirmed: LUT-LLM is LUT-DLA's direct successor.**
- The two share authors (Shengyu Ye and Yang Wang, Microsoft Research).
- LUT-LLM says "We optimize the two-stage training scheme of LUT-DLA [20]", cutting training "from over 1,000
  … to approximately 10 A100 GPU hours" (§V-A).
- It positions itself against LUT-DLA's two limits: LUT-DLA "still requires non-trivial large storage for
  LLMs", and "its single-pipeline centroid search creates bottlenecks in the decode stage" (§II-C).
- There is no hardware comparison between them.

**What is the same.**
- Activations are vector-quantized at run time by a nearest-centroid search in a chain of distance PEs.
- Codebooks are learned offline and need (re)training.
- The products against the codebook are precomputed.
- At run time an index selects a table entry, and the selected entries are accumulated.
- Both hold **learned** values, which is why LUT-DLA sits in §T3a.

**Where they differ.**

| | LUT-DLA (HPCA'25) | LUT-LLM (FCCM'26) |
|---|---|---|
| What is VQ'd | **activations only**; weights stay FP and are folded into the table | **both**: activations (v = 2, 64 centroids per slice per layer) and weights (16 centroids per group of 512 vectors) |
| What the table holds | centroid × **weight sub-block** partial sums | centroid × **centroid** dot products |
| Table size | c·(K/v)·N per layer, so it **grows with the output width N**: about c/v = 8 entries per weight at c = 32, v = 4 (*inferred*) | 64 × 16 = 1,024 INT8 per (weight group, input slice), **independent of N** within a group: about 1 B per weight (*inferred*) |
| Second index | none: the table row is read whole (Tn partial sums) | the weight's 4-bit code selects a column through multiplexers: a **2-D lookup** |
| Where tables live | off chip, tiled into compiled SRAM/register files in a LUT-stationary order; each index reused across No output tiles | in HBM, streamed per token into a BRAM + URAM + LUTRAM buffer; row registers duplicated to drive multiplexer subsets |
| Search | one distance-PE chain; L2, L1 or Chebyshev; FP32 or BF16 | 4 chains of 16 PEs plus a reduction tree; Chebyshev (L∞); FP32 centroids |
| Precision of entries | FP32 (an INT8 variant in Table IV) | INT8 with per-tensor zero point; FP32 dequantization after |
| Left in FP | softmax, layer norm, pooling (offloaded) | attention (FP32 GEMM/GEMV engines), SwiGLU, LayerNorm |
| Training | multistage retraining (LUTBoost) | QAT of activation codebooks (about 10 GPU-h) + GPTVQ for weights |
| Models | ResNets, VGG, BERT, DistilBERT, OPT-125M | Qwen3-1.7B only |
| Hardware, evidence | 28 nm ASIC, post-synthesis, plus a simulator | AMD V80 FPGA, implemented bitstream; measurement method not described |
| Headline, read carefully | 1.4–7.0× power and 1.5–146× area efficiency, **peak, node-scaled** | 1.21× vs A100 INT8 in **decode only**; about **0.92×** end to end (Fig. 11) |

**The design story in one paragraph** (*inferred*): LUT-DLA's table multiplies a centroid by real weights, so
its size scales with the weight matrix: more table than weights at FP32 entries. That is fine for CNNs and
fatal for an LLM's decode, where every weight is touched once per token. LUT-LLM's fix is to **quantize the
weights too**. The table becomes the Cartesian product of two codebooks, the weights become 4-bit column
indices, and table traffic drops to about 1 B per weight. It is the same move OASIS (ISCA'26) makes on ASIC,
and RapidNN (HPCA'20) before it with scalar codebooks. The price is that decode is still bandwidth-bound:
streaming tables plus indices is about 1.5 B per weight against 0.5 B for INT4. That is consistent with the
decode-only win and the end-to-end loss to an A100.

**▶ S-6.** Move LUT-LLM from §T1a to **§T3a** ("Codebook arithmetic"), into the "both operands, centroid ×
centroid, offline" row of `t3-off-gemm.md` with RapidNN and OASIS, next to LUT-DLA. Path `S3` (both TAXONOMY
tests positive: centroid indices and no GEMM); stage types `S3T3a · S2T3`. §T1a's own definition excludes it:
"Entries are derived from the operands … Nothing is learned. That is what separates this group from every
codebook in §T3a." For §5.1: the draft's `tab:g3:lut-works` already has LUT-DLA. If LUT-LLM is added, put it
next to LUT-DLA: Weight "VQ, 16 centroids per 512 vectors"; Activation "VQ, 64 centroids, v = 2"; Scale-up
"Broadcast row, duplicated row registers"; Table entries "1,024 (64 × 16)". If VQ methods stay out of §5.1 (your
2026-10-23 decision), both go together.

---

## Re-thinking the §T1a membership test

§T1a currently says: *"Entries are derived from the operands — analytically generated, exact, just
precomputed. Nothing is learned."* That catches LUT-LLM, but it does not catch a ROM multiplier or a
single-reader table, because the definition is silent on **reuse**, which is the whole point of the §5.1
argument (saving 1 − 1/μ − 2^μ/(NB) needs NB ≫ 2^μ).

**▶ S-7. Proposed wording:** *§T1a: an exact table of products or partial sums, derived from the operands, whose
entries are each read by more than one product — shared across outputs, positions or tokens. A product table
read once per product is a multiplier (Dense8bitMAC). A table reused only across one operand's own bit planes is
bit-serial MAC (BRAMAC, M4BRAM). Both belong to `S2T5`.*

Applied to the current §T1a rows:

| Stays in §T1a | Leaves | To |
|---|---|---|
| LosslessQCNN, Table-Lookup MAC, Cambricon-C, FIGLUT, Transitive Array, LUT Tensor Core, Slim-Llama, TeLLMe, ViM-Q, Omni-LUT | Dense8bitMAC, BRAMAC, M4BRAM | stage 2 (`S2T5`; M4BRAM also `S2T2`), named once in §5.1 as the single-reader limit |
| | LUT-LLM | §T3a |

The count would go from 14 to 10. The "eight FPGA rows" in the ownership note would become four:
LosslessQCNN, Table-Lookup MAC, TeLLMe, ViM-Q. *Inferred:* LosslessQCNN and ViM-Q pass the test because each
μ = 1 table (x times every weight level) is broadcast to all output lanes, so every entry is reused across
outputs, though it removes multipliers, not additions.

## Cambricon-C and LosslessQCNN, read in full (2026-12-01, from the human's uploads)

Both rows stay in §T1a. Filed as [`Cambricon-C/`](../../survey/papers/Cambricon-C/ANALYSIS.md) and
[`LosslessQCNN/`](../../survey/papers/LosslessQCNN/ANALYSIS.md) (published IEEE PDFs). The corrections are
**flagged, not applied**, in a "Corrections from full reads" note under the §T1a table, and in *Suggested
modifications* sections of `venues/MICRO/notes/cambricon-c.md` and `venues/FPT/notes/losslessly-quantized-cnn.md`.

**Cambricon-C: the paper selects R29, not a 256-product table** (**verified** in the text layer: "we select
R29 as the PE design"; Fig. 5 caption "A 29-counter PMM implementation via QSM").
- **The PE:** each PE counts |x+y| and |x−y| in 15 up-counters and 14 down-counters (16-bit ripple
  counters; two increments per term).
- **The table:** a converter, shared by the 32×32 array by time multiplexing, multiplies Σp₊ − Σp₋ by **15
  quarter squares** Q = [1, 2, 4, …, 64] held in QREG. The identity is xy = ⌊(x+y)²/4⌋ − ⌊(x−y)²/4⌋ (Eqs. 5–6).
- **Rejected designs:** the naive 256-counter design (about 45× a MAC PE's area), S256 and S32 (SRAMs of
  *counts*) and R225 were all evaluated and rejected; on energy, R29 costs 1.274 pJ per term against 3.367 pJ
  for S256 (Table I).
- **Wrong in the team note, the T1 page and the first deck:** "8-bit (x, w) address", "256 products", "product
  SRAM" and "N ≈ 256" (the paper says N ≫ 256).
- **Frames:** 1.95× is the array on an 8192-dimension matrix, and the array loses below 128. On DNNs the array
  gives 1.53×, and the accelerator 1.13–1.25× at 2.01× area. `S2T5` is not supported.
- **Your §5.1 draft** (`latex-draft/sections/stage3/s3-1-into-the-table.tex`, "Enumerating the products") says
  "each pair forms an 8-bit index into 256 counters, one per distinct product". That is the paper's naive
  formulation (Eqs. 1–2), not the implemented design. It is your text, so it was not edited; the suggested fix
  is one clause: "quarter-square multiplication cuts the counters to 29 per PE, and a shared converter
  multiplies the counts by 15 precomputed quarter squares".

**LosslessQCNN: the table is generated per tile, then copied per unit.**
- **Generation:** one shift unit multiplies each feature by every permitted power of two, for each input tile.
- **Storage:** the products are copied into a table memory in each of the 32 compute units ("about 20% more
  BRAM", §IV-B-1). The inner-product units inside one compute unit share that unit's table.
- **Two sentences in the T1 guidelines are therefore wrong:** "the table is constant" (§2.4) and "shared
  across convolution units" (§1).
- **Index:** the 4-bit field of the 5-bit weight code; the sign is applied outside the table.
- **Evaluation:** Table I's accuracy is a PyTorch run; the baseline is "full precision".
- **Authors:** Mankit Sit, Ryosuke Kazami, Hideharu Amano (Keio University); an FPT 2017 Design Competition
  entry.
- **The team note** misreads Table II's flip-flop row: it prints 275K (73%), not 25k (23%).

## Team-note check (for the row owners)

Found while re-reading; numbers in the notes are otherwise right.
- **bramac.md:**
  - `INT16/27/32` are accumulator widths, not operand types.
  - Omits that weights and inputs share one precision, that the table is rebuilt per MAC2 and read n times by
    one reader, and the paper's own inconsistencies ("up to 2.04×" vs an average of 2.05×; a 32- vs 27-bit
    accumulator).
- **m4bram.md:**
  - The shuffler is §IV-D.
  - "32-bit MAC2 state" holds only for 8-bit weights.
  - 2.33× is Table III alone; 2.16× is the mean of three configurations.
  - Omits that the mechanism is inherited from BRAMAC and that N_I is a configuration setting.
- **tlmac.md:**
  - Omits that one array feeds many accumulators, the place-value dependence, the low occupancy (1.01 / 1.30 /
    1.86 of 8 slots) and BRAM use.
  - Contains Chinese text.
- **tellme.md:**
  - ~~Title lacks "v2".~~ Withdrawn: the published FPGA'26 paper is titled "TeLLMe"; only arXiv v2 says "v2".
  - Omits the 16 copies.
  - ~~"Double-buffered URAM" is not in the paper.~~ Not found in the current note either; dropped from the
    suggestions.
  - "Measured" power has no stated method.
  - "12.79 below LLaMAF's 8.89" inverts which perplexity is worse.
  - Omits the G = 4 vs G = 3 inconsistency.
- **lut-llm.md:**
  - 1.21× is presented as the headline without saying it is decode-only; 1.46× is untraceable.
  - "≤ 50%" for every resource is wrong (LUTs 52.7%).
  - The text's 5.6× / 1.9× over Allo / InTAR disagree with Fig. 13 (about 7.9× / 2.8×).
  - Omits the LUT-DLA lineage.
- **lut-dla.md:**
  - FP32+FP32 accuracy ranges take their maxima from the BF16+INT8 columns.
  - Repeats "one-seventh the area of NVDLA-Large", which Table VIII contradicts (about 1/3.2).
- **vim-q.md:** omits that the lane count T is never given, and the table's cost (+9.3k FFs, 848 LUTs over
  the shift-only stage).
- **dense8.md:** correct; its own Comment already says "the cost is spending BRAM capacity … rather than
  obtaining multiplication for free", which supports S-1.

## Corrections to the 2026-11-30 deck found by the re-read

- **M4BRAM:**
  - Overlap with the next tile comes from port A being idle (§IV-H), not port B.
  - The 1.25× peak deficit applies to M4BRAM-S only.
  - N_I is a configuration setting, not per layer.
  - "Every copy recomputes W1+W2" is inferred.
  - "BRAMAC keeps the BRAM busy" is M4BRAM's claim, contradicted by BRAMAC §IV-C.
- **Table-Lookup MAC:** "a LUT-6 holds the 8 sums" → a LUT-6 holds one bit of 64 entries. "Unsigned
  activations" is inferred, not stated.
- **TeLLMe:** "between T-MAC's 2 bits and Platinum's 1.6" was the deck's own comparison, not the paper's.

These are fixed in the deck's speaker notes where they appear.

## Not done

- Dense8bitMAC, LosslessQCNN and Cambricon-C are not in `survey/papers/` (no arXiv version); they are in the
  human-download queue in [`survey/README.md`](../../survey/README.md#needs-a-human-download).
- No suggestion was applied to `QuantArchSurvey/`. S-1 to S-3 and S-6 move FPGA rows owned by Wei; S-7 changes
  §T1a's definition, which is the writer's (yours) to decide.
- The bitnet.cpp table details in §5 were not checked against its paper.
