# BRAMAC — paper notes

**BRAMAC: Compute-in-BRAM Architectures for Multiply-Accumulate on FPGAs**
Yuzong Chen, Mohamed S. Abdelfattah (Department of Electrical and Computer Engineering, Cornell University)
**FCCM 2023** (31st IEEE International Symposium on Field-Programmable Custom Computing Machines), pp. **52–62** ｜ DOI: **10.1109/FCCM57271.2023.00015**
Publication info checked 2026-12-01. Venue evidence: the arXiv `comments` field, verbatim
"11 pages, 13 figures, 3 tables, FCCM conference 2023" (export.arxiv.org API, read 2026-12-01), and the
same group's M4BRAM paper (FPT'23) citing it as "in 31st IEEE International Symposium on
Field-Programmable Custom Computing Machines (FCCM), 2023" (its ref. [23]). The arXiv PDF prints no
venue, DOI or page numbers, and the team's venue note gives no DOI either. DOI and pages were **not
looked up** (IEEE Xplore returns 403 to scripts, AGENT-GUIDE §3).
Archived here: **arXiv 2304.03974v1** (8 Apr 2023), the only arXiv version (API `updated` = `published`)
and the version the venue note links (`abs/2304.03974v1`). It is the authors' manuscript; it was **not
compared** with the published FCCM version ｜ 11 pages (10 of text and figures, 1 of references).
**Added 2026-12-01: the published IEEE PDF** (`10.1109_FCCM57271.2023.00015.pdf`, 11 pages), downloaded by the
human over the Duke subscription (Xplore banner "Downloaded on December 01,2026") and filed from the top-level
`uploads/`. The DOI and the page range above are read from that PDF (page-1 footer and the printed folios
52–62). It is extracted next to the arXiv text in `extracted/`. The analysis below was done on the arXiv
version; the two were **not compared** line by line.

Status: **analysis ready** ｜ Last updated: 2026-12-01
Tags: `compute-in-BRAM` `bit-serial` `LUT-GEMM` `FPGA` `INT2/4/8` `modeled`
How far it was read: **everything.** All prose (Secs. I–VII) read line by line, including Algorithm 1
and the circuit description of Sec. III-C. Figs. 1–6 (architecture, MAC2 mapping, circuits, the
cycle-by-cycle 4-bit example, pipelines, instruction format) read from the text layer and checked
against the page images; Tables II and III read from 120-dpi page renders. Figs. 7–13 (adder sweep,
area/delay pies, throughput bars, utilization, GEMV heat maps, DLA bars) were **skimmed**: only the
numbers the prose quotes are used. The reference list was checked for refs [17], [18], [26], [27].

> Original: https://arxiv.org/abs/2304.03974v1
> The PDF is **not committed** (1.3 MB). Re-download: `curl -sSL -o 2304.03974v1.pdf https://arxiv.org/pdf/2304.03974v1`
> Extract text: `python3 extract.py` → `extracted/` (committed, greppable)
> Code (stated in the abstract, **not inspected**): https://github.com/abdelfattah-lab/BRAMAC
>
> **Why this paper is in the survey**: filed 2026-12-01 at the human's request while reading stage 3 T1
> of `QuantArchSurvey/survey/stage3/t1-into-the-table.md`, subsection **§T1a** ("The table holds
> products"). It is a row there (FCCM venue, owner Wei), and the T1 writing guidelines (§2.3, §2.5, §3)
> cite it as the FPGA example of a table kept beside the adder ("class 2").

Abbreviations used in this file: **BRAM** block RAM (FPGA on-chip SRAM block); **M20K** Intel's 20-kb
BRAM; **CIM** compute-in-memory; **MAC** multiply-accumulate; **MAC2** the paper's two-term MAC,
`P = W1·I1 + W2·I2`; **eFSM** embedded finite-state machine; **2SA** variant with two synchronous dummy
arrays; **1DA** variant with one double-pumped dummy array; **SIMD** single instruction, multiple data;
**DSP** the FPGA's hard multiplier block; **LB** logic block; **ALM** adaptive logic module; **DLA**
Intel's Deep Learning Accelerator overlay; **GEMV** matrix-vector multiplication; **CCB**
Compute-Capable BRAM (FCCM'21); **CoMeFa** Compute-in-Memory Blocks for FPGAs (FCCM'22); **CLA / RCA /
CBA** carry-lookahead / ripple-carry / carry-bypass adder; **COFFE** an automatic FPGA transistor-sizing
and area/delay modelling tool; **μ** the number of operands whose bits form one table index (the
manuscript's `v`); **PE** processing element.

---

## Brief

### 1. Motivation

FPGA DSP multipliers are at least 18 bits wide, so 2–8-bit MACs waste them. Earlier compute-in-BRAM
designs (CCB, CoMeFa) compute bit-serially **on the main BRAM array**: they need a bit-transposed data
layout, support only unsigned multiplication, and keep the BRAM ports busy for the whole computation,
which rules out tiling, i.e. loading the next tile while computing (Sec. II-C, verified).

### 2. Overview

An M20K-like block (128 × 160 main array) gains a **7-row × 160-column dual-port "dummy" SRAM array**,
two configurable sign-extension muxes, a 160-bit precision-configurable SIMD adder, and an eFSM
(Fig. 1). A CIM instruction, written to the reserved port-A address `0xfff`, names two weight vectors
and carries two inputs `I1`, `I2`. The two weight vectors are copied into dummy rows `W1`, `W2`, one
SIMD add writes `W1+W2`, and the inputs are then streamed **one bit pair per cycle, MSB first**: the
pair `{I2[i], I1[i]}` selects one of the rows `{0, W1, W2, W1+W2}`, which is added into the `P` row
with a one-bit left shift; the MSB step subtracts (two's complement). `P` is finally added into an
`Accumulator` row. Every 160-bit row is split into 20 / 10 / 5 lanes at 2 / 4 / 8 bits, one lane per
output. **2SA** has two dummy arrays holding the same weights for two different input pairs; **1DA**
has one array clocked at twice the BRAM clock.

### 3. Pros and cons

**Pros**

- Two's-complement MAC in BRAM, which CCB and CoMeFa do not support (Table II).
- No bit-transposed layout; the main array is busy only 2 (2SA) or 1 (1DA) cycles per MAC2, so it can
  keep feeding logic and DSPs and load the next tile (Sec. IV-C).
- Small modeled cost: +16.9% per dummy array over an M20K, +3.4% (1DA) / +6.8% (2SA) FPGA core area.

**Cons**

- **Everything is modeled** (COFFE/HSPICE 22 nm, cycle-level and analytical simulators). No silicon,
  no board.
- **One table per lane, rebuilt every MAC2 and read only `n` times** (once per input bit). It never
  serves more than one output or more than one input pair.
- Weights and inputs share one precision (2, 4 or 8 bits).
- Gains per utilized area are small: 1.01–1.25× on the DLA case study, because the speedups use 2–3×
  more BRAMs (Table III).

### 4. Where it applies

Stage 3 §T1a, as the FPGA row whose table sits inside the memory block. Read closely, it is a
**bit-serial MAC with a 2-bit lookup** (μ = 2): the table holds weight sums and is indexed by
activation bits, the opposite assignment to LUT Tensor Core or FIGLUT. See
[Survey placement](#survey-placement-stage-3-t1).

---

## Conclusions

1. **The stored set `{0, W1, W2, W1+W2}` is built at run time, per MAC2, by the dummy array and its
   SIMD adder.** Row 1 "is hard-coded to always store 0. The 2nd and 3rd rows store the W1 and W2
   vectors, respectively that are copied from the main BRAM array. The 4th row stores a (W1 + W2)
   vector" (Sec. III-C1, **verified**). In the 4-bit 2SA example: "In Cycle 1 and Cycle 2, W1 and W2 are
   sign-extended and copied to the dummy array … In Cycle 3, W1 and W2 are read out and added. The sum is
   written back to the 4th row to store (W1 + W2)" (Sec. IV-A, Fig. 4, **verified**). The copy path is
   main-array read port → configurable sign-extension mux (8→32, 4→16 or 2→8 bits per element) →
   dummy-array write driver (write-back mux `M1` selects `ramA`, `M2` selects `ramB`, Sec. III-C3); the
   sum is made by the 160-bit SIMD adder; the eFSM sequences both after receiving the CIM instruction
   (Sec. IV-C). **Unit of work: one MAC2 for one input pair**, across all lanes of a 40-bit weight
   vector. `W1` and `W2` of one lane are two weights of the **same output** at two consecutive reduction
   indices: in Fig. 2 the dummy rows hold matrix columns 1 and 2 (`W1,1 … W8,1` and `W1,2 … W8,2`), so
   lane `k` holds `(W_k,1, W_k,2)` (**verified** from Fig. 2). This needs the weight matrix transposed
   offline: "Copying a matrix column requires the weight matrix to be transposed so that matrix columns
   correspond to a BRAM row. This can be easily done offline for DNNs" (Sec. III-B, **verified**).

2. **Reuse: each stored set is read `n` times (once per input bit) by one lane, for one input pair,
   then overwritten.** Counted by axis:
   - *Across activation bits:* `n` = 2, 4 or 8 lookups, one per bit of `I1`/`I2` (Algorithm 1 loop,
     lines 2–11, **verified**).
   - *Across input vectors:* **none.** In a single array the next MAC2 copies new weights over the old
     ones ("these two cycles can also be used to copy the next two weights W3 and W4", Sec. IV-A,
     **verified**). 2SA does serve a second input vector, but by **duplicating** the weights: "in each
     MAC2 iteration, the two dummy arrays copy the same weights but process different inputs. The first
     dummy array receives two inputs I1, I2 and calculates W1I1 + W2I2, while the second dummy array
     receives another two inputs I3, I4 and calculates W1I3 + W2I4" (Sec. IV-A, **verified**). Each array
     builds its own `W1+W2` (**inferred**: each array has its own adder and runs the Fig. 4 flow).
   - *Across output columns:* **none.** One 2-bit index drives the whole 160-bit row, i.e. all
     20 / 10 / 5 lanes at once, but each lane reads **its own** table for **its own** output: Fig. 4
     shows lane 1 `{0, −5, +7, +2}` giving +56 and lane 2 `{0, +4, −3, +1}` giving −37 from the same
     index stream (**verified**). The index is shared; the table is not.
   - **No stored set is ever read by more than one MAC or output** (**verified** from the dataflow
     above). Throughput comes from SIMD lanes and from the 2SA duplication, not from table reuse.

3. **One lookup is an inner product of length 2 between a lane's two weights and two 1-bit
   activations; nothing larger is reduced per lookup.** Algorithm 1, line 3:
   `psum = W1 ∗ I1[i] + W2 ∗ I2[i]` (**verified**). "This allows calculating psum (line 3 of Algorithm 1)
   using a look-up table [27]. If {I2[i], I1[i]} is 2'b00, then the 1st zero row will be read out and
   added to the 6th row P. If {I2[i], I1[i]} is 2'b11, then the 4th row (W1 + W2) will be read out and
   added to P" (Sec. III-C1, **verified**). **The sum across bits** happens in the `P` row: each looked-up
   row is added to `P` by the SIMD adder and `P` is shifted left one bit, MSB first; at the MSB the
   selected row is first written inverted into the `Inverter` row and then added with a +1 (two's
   complement subtraction; Algorithm 1 lines 4–6, Fig. 4 cycles 4–5, **verified**; unsigned inputs skip
   the inverting cycle, Sec. IV-C). **The sum across the dot-product length** happens in the
   `Accumulator` row, one add per MAC2: "The 7th row is a wide Accumulator to accumulate multiple MAC2
   results that form a large dot product" (Sec. III-C1, **verified**). The accumulator lane is
   8 / 16 / 32 bits for 2 / 4 / 8-bit MACs, so "it can process a maximum dot product size of
   16/256/2048 before being read out" (Sec. IV-C, **verified**); reduction beyond that happens outside
   the block and is not described.

4. **The "dummy array" is a 7 × 160 true dual-port SRAM next to the main array, and the BRAM keeps
   working as memory while it computes, within limits.** "BRAMAC first copies the data from the main
   BRAM array to an additional, separate memory array and then computes on this 'dummy' array, which is a
   true dual-port BRAM with the same number of columns as the main BRAM array but only 7 rows"
   (Sec. I, **verified**). Rows: `0`, `W1`, `W2`, `W1+W2`, `Inverter`, `P`, `Accumulator` (Fig. 3a). The
   block has two modes chosen by one added SRAM cell, `MEM` (identical to an M20K) and `CIM`
   (Sec. III-A, **verified**); being a configuration cell, the mode is presumably set when the FPGA is
   configured (**inferred**, not stated). In `CIM` mode the main array is "automatically configured as a
   simple dual-port memory with a maximum data width of 40-bit, and a depth of 512", port-A address
   `0xfff` is reserved for instructions, the main array is "busy for 2 cycles in BRAMAC-2SA and 1 cycle
   in BRAMAC-1DA" per MAC2, and "When the main BRAM is idle, it can perform normal read operations to
   feed LBs/DSPs or write operations to load the next tile of weights from off-chip DRAM" (Secs. III-A,
   IV-C, **verified**). Reading out the accumulator costs another 8 (2SA) / 4 (1DA) busy cycles per dot
   product (Sec. IV-C). Coherence between the main array and the dummy copy is left to the programmer
   (Sec. III-C1).

5. **The headline numbers are modeled, and the per-area gains are small.** Peak MAC throughput rises
   2.6×/2.1× (2-bit), 2.3×/2.0× (4-bit), 1.9×/1.7× (8-bit) for 2SA/1DA over an Arria-10 GX900, at
   +6.8%/+3.4% core area (abstract, **verified**). On the DLA case study, "employing BRAMAC-2SA/BRAMAC-1DA
   achieves 2.05×/1.7× speedup at the cost of 2.01×/1.52× DSP-plus-BRAM area, giving 1.01×/1.12×
   performance gains per utilized area" for AlexNet, and 1.11×/1.25× for ResNet-34 (Sec. VI-D,
   **verified**).

6. **Internal inconsistencies, recorded and not resolved.** (a) Contribution 4 says "up to 2.04× and
   1.52×" for AlexNet / ResNet-34; the abstract and Sec. VI-D give an **average** of 2.05× for AlexNet.
   (b) The 8-bit-MAC accumulator is 32 bits in Secs. III-C2 and IV-C but 27 bits in Table II's footnote
   and in Sec. VI-A ("8-bit multiply (with a 27-bit accumulator)"); the 27-bit figure is the one used to
   compare architectures.

---

## Method

**Arithmetic.** MAC2 `P = W1·I1 + W2·I2` with weights and inputs in two's complement, both at one
precision `n` ∈ {2, 4, 8}: Algorithm 1 has a single `n`, and the CIM instruction's 2-bit `prec` field
selects "one of the three supported MAC2 precisions"; an `inType` flag allows unsigned inputs
(Sec. IV-C). Bit-serial over the input, bit-parallel over the weight ("hybrid bit-serial &
bit-parallel", after Stripes, ref. [26]). No quantization method is proposed and no model accuracy is
reported.

**Circuits (Fig. 3).** Dummy array: 7 rows × 160 columns, the same SRAM cell as the main array, two
sense amplifiers and two write drivers per column. Sign-extension mux: five identical blocks per mux,
each turning one 8-bit element into 32 bits, two 4-bit into 16, or four 2-bit into 8, because "a
2/4/8-bit MAC2 only requires a maximum bit-width of 5/9/17 bits" and the extra width lets the
`Accumulator` row absorb many MAC2 results. SIMD adder: 160 one-bit full adders, configured as twenty
8-bit, ten 16-bit or five 32-bit adders; write-back muxes implement shift-left (`S_Right`), copy (`ramA`,
`ramB`), invert (`B̄`) and clear (`1'b0`). Carry-lookahead chosen over ripple-carry and carry-bypass
(Fig. 7: at 32 bits CLA 157.6 ps, RCA 393.6 ps, CBA 139.6 ps but 50.2 µW against CLA's 17.6 µW).

**Variants (Sec. IV).** 2SA: two synchronous dummy arrays, each fed by one main-array port during the
copy, same weights, different input pairs; a 4-bit MAC2 takes 9 cycles, 7 when the next copy overlaps
the last two cycles; 2/4/8-bit = 5/7/11 cycles. 1DA: one array at twice the BRAM clock; 2/4/8-bit =
3/4/6 cycles. Table II: MACs in parallel / latency = 80/5, 40/7, 20/11 (2SA) and 40/3, 20/4, 10/6 (1DA).

**Control (Sec. IV-C, Fig. 6).** The eFSM receives a CIM instruction (written to address `0xfff`)
carrying `prec`, `inType`, `reset`, `start`, `copy`, (2SA only) `w1_w2`, `done`, the BRAM row/column
address(es) and two 8-bit inputs. `done` reads the accumulator row out 40 bits per cycle through the
main array's output path.

**Evaluation (Secs. V–VI).** COFFE with 22-nm PTM HSPICE for area and delay; eFSM in SystemVerilog,
synthesized at TSMC 28 nm and scaled to 22 nm; baseline Arria-10 GX900 (Table I). Peak throughput by
optimistic resource filling; GEMV against CCB/CoMeFa with an analytical model on a single BRAM; DLA
case study with a cycle-accurate simulator and DLA's area model, ALMs ignored, design-space exploration
optimising `perf × (perf/area)`; the BRAMAC part of DLA computes extra output features along `Qvec`
(Table III, Fig. 12).

## Key numbers, with their frame

All numbers are **modeled** (COFFE/HSPICE 22 nm, Quartus Fmax for the baseline blocks, analytical or
cycle-accurate simulation). Baseline FPGA: Arria-10 GX900, fastest speed grade (Table I). No model
accuracy is reported anywhere in the paper.

| Setting | Workload | Metric | Baseline | Result | Source |
|---|---|---|---|---|---|
| Dummy array area | — | µm², % of M20K | M20K | 975.6 µm², +16.9% per array | Sec. V-C, Fig. 8a |
| Core area | — | % FPGA core | Arria-10 GX900 | +3.4% (1DA), +6.8% (2SA); eFSM (137 / 81 µm² for 2SA / 1DA, 1.4% / 2.4% of an M20K) **excluded** | Table II; Sec. V-C |
| Fmax in CIM mode | — | MHz | M20K 645 MHz (Quartus, simple dual-port) | 586 (2SA), 500 (1DA) | Sec. VI-A |
| Peak MAC throughput, W = A = 2/4/8 bits, accumulators 8/16/27 bits | — | × baseline device | Arria-10 GX900 (LB + DSP + BRAM) | 2SA 2.6 / 2.3 / 1.9×; 1DA 2.1 / 2.0 / 1.7× | abstract; Fig. 9 |
| BRAM utilization for weight storage | 2–8-bit weights | effective capacity | CCB, CoMeFa | 1.3× / 1.1× better (100% at 2/4/8 bits) | Sec. VI-B, Fig. 10 |
| GEMV, one BRAM, 1DA | matrix sizes swept | cycles, speedup | CCB / CoMeFa (unsigned only) | up to 3.3 / 2.8 / 2.4× persistent, 4.1 / 3.4 / 2.8× non-persistent at 2 / 4 / 8 bits | Sec. VI-C, Fig. 11 |
| DLA case study | AlexNet, W = A = 2/4/8, averaged | speedup; DSP+BRAM area; perf/area | DLA without BRAMAC | 2SA 2.05× / 2.01× / 1.01×; 1DA 1.7× / 1.52× / 1.12× | Sec. VI-D, Fig. 13 |
| DLA case study | ResNet-34, same | same | same | 2SA 1.33× / 1.2× / 1.11×; 1DA 1.52× / 1.22× / 1.25× | Sec. VI-D, Fig. 13 |
| BRAM count | AlexNet, 2-bit | BRAMs used | DLA: 352 | 1,128 (2SA), 816 (1DA) | Table III |

## Fairness

- **Evidence level: circuit model plus simulation.** Nothing is measured on silicon or a board.
- **Iso-device, not iso-area.** Every enhanced FPGA replaces all M20Ks with BRAMAC on the same Arria-10
  floorplan; the area cost is reported separately, and the per-area numbers (1.01–1.25×) are the ones
  to quote.
- **Area left out:** the eFSM (1.4–2.4% of an M20K) and, in the DLA study, all ALMs.
- **Baselines flattered or penalised:** the CCB/CoMeFa latencies are for **unsigned** multiplication
  ("It's expected that they require much higher latency when supporting 2's complement MAC",
  Sec. VI-C), which favours them. The peak-throughput method assumes every logic block runs at a single
  MAC unit's Fmax, which favours the soft-logic baseline.
- **Quote:** 3.4–6.8% core area; 1.01–1.25× performance per utilized area. **Do not quote** the 2.6×
  peak without the per-area figure.

## Cost and requirements

- **A new FPGA block.** Requires a vendor to change the M20K; not deployable on any existing device.
- **Offline weight transpose** so that matrix columns map to BRAM rows (Sec. III-B).
- **Precision coupling:** one `n` for weights and inputs; other widths are stored by sign-extending to
  4 or 8 bits (Sec. VI-B).
- **Accumulator bitwidth:** 8 / 16 / 32 bits per lane for 2 / 4 / 8-bit MACs (Sec. IV-C), forcing a
  readout every 16 / 256 / 2048 terms; the comparison tables use 8 / 16 / 27 bits. Where the read-out
  partial sums are reduced further is not described.
- **Table cost:** 3 of the 7 dummy rows hold the table (the zero row is hard-coded), i.e. 3 × 160 bits
  rebuilt every MAC2 with 2 copy cycles and 1 add.
- **No retraining requirement stated;** the paper never runs a model for accuracy.

## Limitations and open questions

- The table is reused only across `n` input bits. **Inferred:** against a bit-serial MAC that adds
  `W1·I1[i]` and `W2·I2[i]` separately, the `W1+W2` row saves at most one add per input bit per lane, at
  the price of one add per MAC2 to build it; at `n = 2` that is at most one add saved per MAC2.
- Coherence between the main array and the dummy copy is left to software (Sec. III-C1).
- **The two papers of this group disagree about BRAMAC.** M4BRAM (same authors) says that in CIM mode
  BRAMAC's "two BRAM ports are both occupied by the in-BRAM MAC unit" (M4BRAM Sec. III-B), and its
  Table II marks BRAMAC "Allow DSP access during CIM: ✗". BRAMAC's own Sec. IV-C says the main array is
  busy only 1–2 cycles per MAC2 and can otherwise "feed LBs/DSPs". Recorded, not resolved; see
  [`../M4BRAM/ANALYSIS.md`](../M4BRAM/ANALYSIS.md).
- Transformers are named as future work; only CNNs and GEMV are evaluated.

## Relation to other entries

- [`M4BRAM`](../M4BRAM/ANALYSIS.md) (FPT'23, same group): **the same MAC2 table** (`{0, W1, W2, W1+W2}`
  selected by two activation bits), split into four 7 × 32 (or 7 × 64) engines behind a duplication
  shuffler, with weight and activation precision decoupled and only one main-array port used.
- [`TableLookupMAC`](../TableLookupMAC/ANALYSIS.md) (FPGA'24): the same "activation bits index sums of
  weights" orientation, but the table is fixed at compile time in LUT-6 soft logic, holds 3-weight sums
  (μ = 3) and is shared by every output that uses the same weight group.
- [`LUTTensorCore`](../LUTTensorCore/ANALYSIS.md), [`TransitiveArray`](../TransitiveArray/ANALYSIS.md),
  [`Omni-LUT`](../Omni-LUT/ANALYSIS.md): the ASIC §T1a rows put **weight** bits in the index and
  **activation** sums in the table, and amortise each table over many output columns. BRAMAC is the
  transposed case, amortised over input bits only.
- [`Slim-Llama`](../Slim-Llama/ANALYSIS.md) (ISSCC'25): also a private table next to its adder, but
  μ = 3 and activation sums indexed by binary weights.
- [`ViM-Q`](../ViM-Q/ANALYSIS.md) (FCCM'26): the opposite sharing pattern, one activation-derived table
  broadcast to many output lanes.
- CCB (FCCM'21) and CoMeFa (FCCM'22) are the compute-in-BRAM baselines; neither is filed here. The
  lookup idea is credited to a 12-nm all-digital SRAM CIM macro (ref. [27], VLSI 2022), not filed.

## Survey placement (stage 3 T1)

**Current row** in `QuantArchSurvey/survey/stage3/t1-into-the-table.md` §T1a: Q? **non-Q**, Path
**`S2→S3`**, Stage type **`S2T5 · S2T2 · S3T1`**, mechanism "Input-bit pairs select {0,W1,W2,W1+W2},
then shift/add reconstruction; configurable SIMD adder lanes support native 2/4/8-bit MAC
configurations".

**Table lens.** Holds `{0, W1, W2, W1+W2}` per lane (4 entries, μ = 2), one table per output lane.
Built at run time per MAC2 (2 copy cycles + 1 SIMD add). Indexed by two activation bits, one from each
input. Lives in dummy-array SRAM rows inside the BRAM. Arithmetic remaining: the SIMD adder does every
add (table build, bit accumulation with shift, two's-complement correction, accumulation).

**Subsection: §T1a is defensible but weak.**
- *For:* the paper itself calls the selection a look-up table (Sec. III-C1); the entries are exact
  operand-derived sums, nothing learned, which is §T1a's definition; it is bit splitting pushed to a
  lookup, the `S2T5 → S3T1` route.
- *Against:* μ = 2 and reuse only over `n` bits make this a bit-serial MAC with a precomputed
  `W1+W2`, i.e. a radix-4 step of an ordinary shift-add multiplier. The table removes at most one add
  per bit (inferred, see Limitations), against the 87.5%-of-additions argument the T1 guidelines open
  with (μ = 8, many columns per table). Under TAXONOMY test (b), "the product comes from … a table", it
  passes only because a 4:1 row select counts as a table.
- **Verdict:** keep it in §T1a as the minimal, transposed case (activation bits index weight sums,
  μ = 2, one reader per table), and say so; do not cite it as evidence for table sharing. `S2→S3` is
  right in direction; the `S2T5` part carries most of the mechanism.

**`S2T2` (mixed precision): the evidence is thin.** Precision is selectable per CIM instruction
(2/4/8), but weights and inputs must match and every experiment runs one precision per model. M4BRAM's
summary of BRAMAC: "BRAMAC requires weights and activations to have the same precision in 2-/4-/8-bit,
limiting its applicability to only uniform-precision DNNs" (M4BRAM Sec. II-B). Layer-wise switching
among 2/4/8 at W = A is possible in principle through the `prec` field (**inferred**). Narrow operands
with wider accumulators alone is not `T2` by the survey's own rulings on TeLLMe and Table-Lookup MAC.

**Q vs non-Q.** Swap test: at plain INT8 the dummy array, lookup, eFSM and port freeing all still work
(1.9× / 1.7× peak at 8 bits), so the venue note's **non-Q** passes the test. But the near-identical
M4BRAM row is tagged **Q**, which can rest only on M4BRAM's decoupled weight/activation precision; the
asymmetry is consistent only if that decoupling is the reason. Worth one line in the survey.

**Class 1 vs class 2 (T1 guidelines §2.2–2.3).** Class 2, as the guidelines say: each table sits next
to its own adder lane, one reader per table. But it is a *transposed* class 2: the operand that is
broadcast is the 2-bit **index** (one row select for all lanes), not the table, so the class-2 cost
argument (table storage replicated per PE) applies to a 3-row, μ = 2 table.

## Venue note check

`QuantArchSurvey/venues/FCCM/notes/bramac.md` (reader Wei, 2026-09-25). Its numbers and section
references check out against the paper. To fix or add:

- **Imprecision, Data type tags:** `INT16 INT27 INT32` are accumulator widths, and the 27-bit one is a
  comparison requirement (Table II footnote, Sec. VI-A), not a lane width. The note's Sec. 2 says so; the
  tag list still reads as operand types.
- **Omission:** weights and inputs must share one precision (Algorithm 1's single `n`; one `prec`
  field). This is the limitation M4BRAM was written to remove.
- **Omission:** the table is **rebuilt every MAC2 and read only `n` times by one lane**; the 2SA variant
  duplicates the weights rather than sharing a table (Sec. IV-A). Relevant because the T1 guidelines
  cite BRAMAC as a class-2 example.
- **Omission:** a lane's `W1`, `W2` are the same output's weights at consecutive reduction indices, and
  the weight matrix must be transposed offline (Sec. III-B, Fig. 2).
- **Omission:** in `CIM` mode the main array is restricted to simple dual-port, 40 bits wide, 512 deep,
  with address `0xfff` reserved; the mode is a separate SRAM cell (`MEM` / `CIM`), Sec. III-A.
- **Omission:** the GEMV comparison against CCB/CoMeFa (up to 3.3× persistent / 4.1× non-persistent,
  single BRAM, analytical, unsigned baselines), Sec. VI-C.
- **Omission:** the paper's own inconsistencies (2.04× "up to" vs 2.05× average; 32- vs 27-bit
  accumulator).

## Abstract (verbatim)

> Deep neural network (DNN) inference using reduced integer precision has been shown to achieve
> significant improvements in memory utilization and compute throughput with little or no accuracy loss
> compared to full-precision floating-point. Modern FPGA-based DNN inference relies heavily on the
> on-chip block RAM (BRAM) for model storage and the digital signal processing (DSP) unit for
> implementing the multiply-accumulate (MAC) operation, a fundamental DNN primitive. In this paper, we
> enhance the existing BRAM to also compute MAC by proposing BRAMAC (Compute-in-BRAM Architectures for
> Multiply-Accumulate). BRAMAC supports 2's complement 2- to 8-bit MAC in a small dummy BRAM array using
> a hybrid bit-serial & bit-parallel data flow. Unlike previous compute-in-BRAM architectures, BRAMAC
> allows read/write access to the main BRAM array while computing in the dummy BRAM array, enabling both
> persistent and tiling-based DNN inference. We explore two BRAMAC variants: BRAMAC-2SA (with 2
> synchronous dummy arrays) and BRAMAC-1DA (with 1 double-pumped dummy array). BRAMAC-2SA/BRAMAC-1DA can
> boost the peak MAC throughput of a large Arria-10 FPGA by 2.6×/2.1×, 2.3×/2.0×, and 1.9×/1.7× for
> 2-bit, 4-bit, and 8-bit precisions, respectively at the cost of 6.8%/3.4% increase in the FPGA core
> area. By adding BRAMAC-2SA/BRAMAC-1DA to a state-of-the-art tiling-based DNN accelerator, an average
> speedup of 2.05×/1.7× and 1.33×/1.52× can be achieved for AlexNet and ResNet-34, respectively across
> different model precisions. Our code is available at: https://github.com/abdelfattah-lab/BRAMAC.
