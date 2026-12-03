# Cambricon-C — paper notes

**Cambricon-C: Efficient 4-bit Matrix Unit via Primitivization**
Yi Chen, Yongwei Zhao, Yifan Hao, Yuanbo Wen, Yuntao Dai, Xiaqing Li, Yang Liu, Rui Zhang, Mo Zou, Xinkai Song,
Xing Hu, Zidong Du, Huaping Chen, Qi Guo (corresponding author), Tianshi Chen (USTC; SKLP, ICT, CAS; UCAS; SHIC;
Cambricon Technologies)
**MICRO 2024** (2024 57th IEEE/ACM International Symposium on Microarchitecture), pp. 538–550 ｜ DOI:
**10.1109/MICRO61859.2024.00047**
Publication info verified 2026-12-01 from the archived PDF itself: the page-1 footer and left-margin stamp carry the
conference name, the line "979-8-3503-5057-9/24/$31.00 ©2024 IEEE" and the DOI; the PDF's XMP metadata gives
`startingPage` 538, `endingPage` 550 and `coverDisplayDate` "2 Nov. 2024"; the printed folios run 538–550. The team
note's Xplore link (document 10764444) is **second-hand, not checked** (IEEE Xplore 403s scripts, see
[`Notes-002`](../../../Claude/notes/Notes-002-paper-source-access.md)).
Archived here: the **published IEEE PDF** (Xplore banner "Authorized licensed use limited to: Duke University.
Downloaded on November 29,2026 at 19:53:04 UTC from IEEE Xplore. Restrictions apply."), 13 pages. Its text layer is
OCR quality: equations, figure labels and Table III come out garbled in `extracted/`, so every table and figure used
below was read from 120–250 dpi renders.

Status: **analysis ready** ｜ Last updated: 2026-12-01
Tags: `INT4` `W4A4` `value redundancy` `counting` `quarter-square multiplication` `systolic array` `post-synthesis`
How far it was read: **everything.** All prose of §§I–VIII (pp. 538–549) read closely; Figs. 1–12 and Tables I–V
read from renders (the numbers used below transcribed by hand); references (pp. 549–550) skimmed. Not done: no
cross-check against code (the paper names none) or against the cited baselines' own papers.

> Publisher record: https://doi.org/10.1109/MICRO61859.2024.00047
> **There is no arXiv version** (arXiv API title searches `ti:"Cambricon-C"` and `ti:Primitivization`, no matching
> paper, 2026-12-01).
> The PDF was downloaded by the human from IEEE Xplore (banner dated 2026-11-29) and handed over in the top-level
> `uploads/` folder; filed here on 2026-12-01 as `10.1109_MICRO61859.2024.00047.pdf`. It is **not committed**
> (7.8 MB) and has no public URL.
> Extract text: `python3 extract.py` → `extracted/` (committed, greppable; OCR quality, see above).
>
> **Why this paper is in the survey**: filed 2026-12-01 at the human's request while reading stage 3 **§T1a** ("The
> table holds products") of `QuantArchSurvey/survey/stage3/t1-into-the-table.md`, where it is route ① ("enumerate
> the products") and the §T1d example of a unit-level gain that shrinks at system level. It is a row in the team
> repo's MICRO venue (reader Feng).

Abbreviations used in this file: **PMM** primitivized matrix multiplication (the paper's algorithm); **QSM** quarter
square multiplication; **SA** systolic array; **PE** processing element; **MAC** multiply-accumulate; **SIP** serial
inner-product unit (Stripes' PE); **PIP** Bit-Pragmatic's PE; **ACC** the full accelerator ("Cambricon-C ACC");
**TPU** the authors' 32×32 MAC-SA baseline accelerator; **SFU** special function unit; **NBin / NBOut / SB**
input-neuron / output-neuron / synapse (weight) buffers; **QREG** the register holding the quarter-square table;
**OS** output-stationary; **LUT** look-up table; **QAT** quantization-aware training; **PTQ** post-training
quantization; **LSQ** learned step size quantization; **KDLSQ** LSQ with knowledge distillation; **rank** (the
paper's term) the reduction length of one output, i.e. K of a GEMM; **μ** the number of weights whose pattern
indexes one table (FIGLUT's notation; `v` in the manuscript).

---

## Brief

### 1. Motivation

At 4 bits an inner product of N ≫ 256 terms contains at most 16 × 16 = 256 distinct products: "no more than
16 × 16 = 256 out of ∼10^4 multiplications are unique" (p. 538, for LLaMA2-7B's 11,008-term FFN products). And at
INT4 the accumulator, not the multiplier, dominates: from INT16 to INT8 to INT4 the PE's Boolean complexity drops
3.3–3.6× per halving but its power only 2.5× ("a 27.5% tax"), and at INT4 the 24-bit accumulator burns 3.07× the
multiplier's power (p. 540, Fig. 3). Earlier lookup and bit-serial designs (UCNN, FuseKNA, Cambricon-P, CARAT,
Bit-Pragmatic) "are hard to achieve net improvements on INT4" (p. 540).

### 2. Overview

PMM writes y = Σ_i x_i·w_i as (Σ_i p_i)·m^T, where p_i is the one-hot vector of the pair (x_i, w_i) and m holds the
256 products (Eqs. 1–2). The reduction becomes **counting** (one increment into one of 256 counters per term) and the
multiply happens once per output against a constant table. A naive PE needs 256 counters (∼45× a MAC PE's area,
p. 539). QSM, xy = ⌊(x+y)²/4⌋ − ⌊(x−y)²/4⌋ (Eq. 5), cuts that to **29 counters** (15 for |x+y|, 14 for |x−y|)
and the table to **15 quarter squares** (Eq. 6). Six PE designs are synthesized and the winner, **R29**, uses ripple
counters. One converter, shared by the array, multiplies the counts by the table once per output. A 32×32 R29 array
sits in a DianNao-style accelerator (Fig. 6).

### 3. Pros and cons

**Pros**

- Turns accumulation, the INT4 energy sink, into increments: a 16-bit increment costs 0.028 pJ against 0.584 pJ for
  a 24-bit add (Fig. 1).
- Exact, and symmetric in its operands, so it applies to any INT4 × INT4 product.
- Reports the whole deflation chain: PE bound 1.97×, SA on synthetic matrices ≈1.95×, SA on DNNs 1.53×,
  accelerator 1.13–1.25×.

**Cons**

- 2× accelerator area, 6.3× PE area, 1.36× peak power.
- Loses below a reduction length of 128 (Fig. 11); needs one scale per output channel along K (p. 545).
- No throughput or latency numbers; stall cycles admitted but not quantified (p. 548).
- The converter's area and power are reported inconsistently (Conclusion 7).

### 4. Where it applies

Stage 3 §T1a, route ① ("enumerate the products, then count"), as a short separate part; and the §T1d model for
reporting unit- versus system-level gains, with the frame corrected (see Survey placement).

---

## Conclusions

1. **The selected design counts sums and differences, not products.** The 256-counter PMM (Fig. 4) is the naive
   form. The paper's design is R29: "Cambricon-C reduced the number of counters from 256 to 29 per PE by using
   quarter square multiplication" (p. 539); "R29 is using 15 up counters and 14 down counters … Since the decoder is
   customized, it can translate x+y and x−y to |x+y|−2 and |x−y|−2 with negligible overhead" (p. 544) —
   **verified**. Each PE has "a 4-bit adder, a 4-bit subtractor, 15 up-counters and 14 down-counters" (Fig. 5
   caption, p. 541), and each term costs two increments ("only one (two if QSM enabled) of these counters acted per
   cycle", p. 542).
2. **The table: 15 quarter squares, constant, one copy, read once per output.** Q = [1, 2, 4, 6, 9, 12, 16, 20, 25,
   30, 36, 42, 49, 56, 64] (Eq. 6, p. 542), 7-bit entries (Fig. 9 label). Converter step ❸: "The result from the
   subtraction is then multiplied by a pre-loaded value stored in QREG, denoted as Q in Equation 6" (p. 545); "PEs
   from different columns share the same converter circuit by time multiplexing" (p. 545) — **verified**. Fig. 6
   draws one converter for the 32×32 SA — **verified from figure**. The table is indexed implicitly by counter
   position, and each entry is read **once per output value**, after the counters have absorbed all N terms.
   **Nothing is looked up per product.** In the naive design the table is m (256 products), used the same way, with
   an 8b × 16b MAC as converter ("For the S256 and S32, the converter is a 8b x 16b MAC unit", p. 548).
3. **SRAM was a rejected option, and its SRAM held counts, not products.** S256: "two 4-bit input values are
   concatenated into the 8-bit address, which is directly addressing the SRAM" (p. 544). The SRAM there is an array
   of "SRAM-based counters" whose word is read, incremented by ripple-carry half adders and written back (p. 542,
   Fig. 7❶) — **verified**. Table I (p. 545): MAC 1,422 µm² / 2.508 pJ / 357 MHz; S256 21,480 / 3.367 / 400; R225
   57,113 / 2.525 / 400; S32 13,045 / 2.439 / 400; **R29 8,914 / 1.274 / 400**; B15 9,821 / 2.734 / 300 —
   **verified**.
4. **Exact, with 16-bit counters.** Eq. 5 holds for all integers. "In MAC, the accumulate register is set to 24 bits
   to guarantee no overflow for matrices up to 65k dimensions, equivalently to 16-bit counters in PMM
   implementations" (p. 544) — **verified**. The 24-bit accumulator is the baseline's; Cambricon-C's counters are
   16-bit, and the converter's output is 24-bit (Fig. 9). The paper reports **no accuracy numbers**; exactness makes
   the accuracy that of the quantizer — **inferred**, consistent with the algebra.
5. **The gain shrinks in three steps, and the paper gives all three.**
   - **PE:** R29 0.510 mW vs MAC 1.003 mW at 400 MHz; "the energy efficiency of R29 can be improved by 1.97x than
     MAC at most" (Table IV, p. 547).
   - **SA, synthetic matrix multiplication:** "R29 achieves performance gains of approximately 1.95x and 1.76x
     compared to MAC and SIP, respectively" (p. 548), at the largest size of Fig. 11 (8192: R29 ≈ 780 vs MAC ≈ 400
     Gops/J, **read from the plot**). R29 loses at 64 and wins from 128 ("When the matrix dimension reaches 128, the
     R29-based Cambricon-C SA surpasses MAC and SIP", p. 547).
   - **SA, the 8 DNNs:** "Beyond the buffer, the Cambricon-C SA achieves 1.53x and 1.51x improvement compared to the
     computational units in TPU and Stripes" (p. 548).
   - **Accelerator:** "In ResNet-18, Cambricon-C ACC shows 1.13x energy improvement on TPU and 1.06x on Stripes. In
     LLaMA2-13B, the improvement increases to 1.25x and 1.15x respectively" (p. 548).

   All four are **verified**.
6. **Part of the accelerator gain is clock frequency, not counting.** "First, Cambricon-C ACC could run at a higher
   clock frequency than TPU, which leads to a lower static power of buffers (i.e. NBIn, NBOut, and SB). Second, the
   dynamic power of the computation array decreases" (p. 548) — **verified**. R29 closes timing at 400 MHz, the MAC
   PE at 357 MHz (Table I).
7. **The converter's cost is reported three inconsistent ways.**
   - **Text:** "the converter occupies an area of 36749 um2"; conversion is "only 1.4% of the total power" for a
     2048-dim square multiplication (p. 545); "The power consumption of the R29 converter is 42.41 mW" (p. 547).
   - **Table III (p. 546):** converter **3.10 mm² (14.44%)** and **940.86 mW**. That power is printed as 42.59% of
     3199.95 mW, although 940.86 / 3199.95 = 29.4%. R29 array + converter = 1463.10 mW, not the SA's printed
     1879.36 mW.

   All **verified as printed; not resolved.** The 3.10 mm² fits a readout network "directly connected to all of the
   counters in Cambricon-C SA through the multiplexer" (p. 545; Fig. 9 input "16 × 29 × 32") better than a
   36,749 µm² datapath — **inferred**.
8. **Scale granularity: one scale per output channel along K.** "For each output or channel, it needs a consistent
   quantization ratio to be applied" (p. 545). QLLM's weight blocks are accepted because "the partitioning is
   conducted along the output dimension, so each weight block still contains all the weights required for a single
   output value" (p. 545) — **verified**. **Inferred:** per-group scales along K (e.g. group size 128) would split
   each output's counting into one count-and-convert pass per group.

---

## Method

**Data type.** W4A4: both operands are INT4 two's complement in [−8, 7] (p. 539). No outlier path in hardware.
Quantizers (Table II, p. 545): LSQ* (VGG-16, ResNet-18), KDLSQ* (BERT-Base, BERT-Large), QLLM (OPT-1.3B, OPT-2.7B,
LLaMA2-7B, LLaMA2-13B); "*" marks QAT. No accuracy is reported for any of them in this paper.

**PE (R29; Figs. 5, 8).** Output-stationary: each PE produces one complete output. Per cycle it receives x and w,
forms x+y and x−y with a 4-bit adder and a 4-bit subtractor, decodes |x+y|−2 (15 values, n ∈ [2, 16]) and |x−y|−2
(14 values, n ∈ [2, 15]), and clocks one up-counter and one down-counter. The counters are 16-bit ripple counters:
16 D flip-flops, each Q̄ fed back to D and Q clocking the next stage (p. 543). |x±y| ≤ 1 contributes Q = 0 and is
dropped. Critical path: "a 4-bit adder/subtractor and a decoder, ending at the first flip-flop of the counter"
(p. 545).

**Converter (Fig. 9, p. 545).**
- ❶ Multiplexer readout of one column's counters per cycle (input 16 × 29 × 32 bits).
- ❷ 16-bit subtraction, up − down, per index.
- ❸ Multiply by the 7-bit Q entry from QREG.
- ❹❺ Adder tree to a 24-bit output.

The converter is time-multiplexed across columns and idle during counting.

**Accelerator (Fig. 6, p. 542).** The 32×32 R29 SA plus its converter; 128 KB NBin, 128 KB NBOut, 256 KB SB; DMA; an
SFU for "activation, normalization, and quantization for the output data"; a controller with an 8 KB instruction
buffer.

**Evaluation (p. 546).**
- **Tools:** Synopsys DC on FreePDK 45 nm; PrimeTime PX with gate-level VCD; OpenRAM for the S256/S32 counter
  SRAMs, CACTI 7 for the buffers; a cycle-level simulator built on ANT. DNN inputs are "sampled from the real neural
  network" (p. 548).
- **Baselines, all built by the authors:**
  - TPU: a 32×32 MAC SA; its PE is labelled "MAC [33]".
  - Stripes: 1024 modified SIPs (24-bit adder and register, pipelined to 400 MHz; Fig. 10).
  - Reproduced PIP, FuseKNA and CARAT PEs (Table V).

## Key numbers, with their frame

All numbers are **post-synthesis** (FreePDK 45 nm, DC + PrimeTime PX), combined with the authors' cycle-level
simulator. No layout, no silicon.

| Setting | Workload | Metric | Baseline | Result | Source |
|---|---|---|---|---|---|
| PE, INT4, output-stationary | per operation | area µm² / energy pJ / MHz | MAC 1,422 / 2.508 / 357 | **R29 8,914 / 1.274 / 400** (6.3× area) | Table I, p. 545 |
| PE power at 400 MHz | — | mW: Reg&SRAM / Comb. / Static / Total | MAC 0.4254 / 0.5680 / 0.0098 / 1.003; SIP total 0.906 | R29 0.2224 / 0.2084 / 0.0790 / **0.510** → "1.97x … at most" | Table IV, p. 547 |
| SA vs reduction length | matrix multiplication, dimension 64 … 8192; data not stated | Gops/J | MAC ≈ 400, SIP ≈ 440 (read from plot) | R29 ≈ 340 at 64, ≈ 475 at 128, ≈ 780 at 8192: **"approximately 1.95x and 1.76x compared to MAC and SIP"** | Fig. 11; p. 548 |
| SA on DNNs | the 8 models of Table II | energy efficiency | TPU's array / Stripes' SIPs | **1.53× / 1.51×** (per-model values not given) | p. 548 |
| Accelerator | ResNet-18 … LLaMA2-13B, W4A4 | Gops/J (breakdown: SRAM + compute; no DRAM bar) | TPU / Stripes | **1.13–1.25× / 1.06–1.15×** (TPU ≈ 200–220, Cambricon-C ≈ 240–250 Gops/J, read from plot) | Fig. 12; p. 548 |
| Area | accelerator | mm² | TPU 10.62, Stripes 10.50 | **21.39** (2.01× TPU); SA 12.23 = R29 array 9.13 + converter 3.10 | p. 546; Table III |
| Peak power | accelerator | mW | TPU 2347.66, Stripes 2248.33 ("normalized to the 400MHz situation") | **3199.96** (text) / 3199.95 (Table III); 1.36× TPU | p. 546 |
| Conversion share | 2048-dim square matrix multiplication | % of total power | — | 1.4% | p. 545 |
| Other INT4 PEs, reproduced | matrix multiplication | pJ (all at 400 MHz) | MAC 2.508 (357 MHz) | SIP 2.265, PIP 2.549, FuseKNA 6.450, CARAT 6.638, R29 1.273 | Table V, p. 549 |
| Motivation | single operators | transistors, energy | 4b Mul 241 T, 0.227 pJ; 24b Add 679 T, 0.584 pJ | 16b Inc 122 T, 0.028 pJ | Fig. 1 |
| Motivation | MAC PE, INT16 → INT8 → INT4 | power | — | complexity ÷3.3–3.6, power ÷2.5 per halving; INT4 accumulator 3.07× the multiplier | p. 540, Fig. 3 |
| Average rank (K per output) | Table II models | MACs per output | — | VGG-16 1141, ResNet-18 730, BERT-Base 789, BERT-Large 1045, OPT-1.3B 2235, OPT-2.7B 2664, LLaMA2-7B 4013, LLaMA2-13B 5002 | Table II |

**Second-hand in this paper:** Fig. 2's LLaMA perplexity-versus-footprint points come from [27] (QLLM) and [41];
the PEs in Table V are the authors' reproductions of [1], [23], [34], [40].

## Fairness

- **Evidence level:** post-synthesis on an open predictive PDK (FreePDK 45 nm) plus cycle-level simulation.
  Iso-node; all baselines built by the authors.
- **Not iso-area:** 2.01× the TPU baseline's area and 1.36× its peak power. The "lower average power" defence
  (p. 546) comes with no average-power number.
- **Not iso-frequency:** MAC PEs close at 357 MHz, R29 at 400 MHz. Baseline power is normalised to 400 MHz, and the
  paper credits part of the accelerator gain to the higher clock (Conclusion 6).
- **1.95× is the best synthetic point** (largest matrix, SA only). On the same DNN workloads the SA gives 1.53×.
  **Quote** 1.53× (SA, DNNs) and 1.13–1.25× (accelerator vs TPU). **Quote 1.95× only** with "SA, 8192-dim matrix
  multiplication".
- **No throughput.** Energy efficiency only. Stall cycles (p. 548) and the converter's readout time are not
  reported.
- **Accuracy is not measured** anywhere. "without any loss in accuracy" (p. 545) is asserted for the QAT methods,
  by citation.

## Cost and requirements

- **Operands:** INT4 × INT4 only. The decoders and the 29 counters are sized for |x±y| ≤ 16 (**inferred** from the
  design; the paper does not state the restriction).
- **Scales:** one per output channel along the reduction (Conclusion 8). Quantizers: QAT (LSQ, KDLSQ) or QLLM; no
  PTQ-from-checkpoint argument is made.
- **Area:** R29 PE 8,914 µm² (6.3× MAC). 29 counters × 16 bits = 464 counter flip-flops per PE (**inferred** from the
  counter description), against the MAC PE's one 24-bit accumulator.
- **Accumulator width:** no accumulator in the PE; 16-bit counters; the converter subtracts at 16 bits, multiplies
  by 7-bit Q and outputs 24 bits. Overflow above 65k terms is not handled.
- **Escape hatch:** the SFU does activation, normalization and quantization; its precision is not stated.

## Limitations and open questions

- How many cycles does conversion take, and does the SA stall during it? "the stall cycles in R29 contribute to
  higher static power" (p. 548) is the only mention.
- Which converter cost is right (36,749 µm² and 42.41 mW, or 3.10 mm² and 940.86 mW)? Does the 3.10 mm² include the
  counter-readout multiplexer?
- Are attention's activation × activation products run on the SA? The rank discussion mentions "KQV matrices … like
  64 or 128" (p. 546), which suggests they are counted (**inferred**). At 64, R29 loses to MAC (Fig. 11).
- Ripple counters are asynchronous (each flip-flop clocks the next). How DC and PrimeTime PX timed and powered them
  is not discussed (**inferred concern**).
- The "∼45×" area of a 256-counter PE (pp. 539, 541) matches neither S256 (15.1×) nor R225 (40.2×) in Table I;
  presumably it is a 256-ripple-counter PE (**inferred**).
- The abstract says "1.95x"; the contributions and conclusion say "up to 1.95x".

## Relation to other entries

- [`LUTTensorCore`](../LUTTensorCore/ANALYSIS.md), [`TransitiveArray`](../TransitiveArray/ANALYSIS.md),
  [`Omni-LUT`](../Omni-LUT/ANALYSIS.md): bit-plane LUT-GEMM, a table of activation sums read once per group per
  output column. Cambricon-C inverts the order: no lookup per term; it counts first and reads the table once per
  output.
- [`Slim-Llama`](../Slim-Llama/ANALYSIS.md): a per-PE register table (class 2), in silicon. Cambricon-C keeps per-PE
  *counters* and one shared constant table.
- [`LosslessQCNN`](../LosslessQCNN/ANALYSIS.md) (FPT'17): a run-time product table for PoT weights, μ = 1. The T1
  guidelines pair it with Cambricon-C as "product enumeration", but its table is rebuilt for every input tile.
- GOBO (MICRO'20, not filed here) hoists the multiply out of the sum with a learned 8-entry dictionary: the same
  "multiply once per distinct value" idea, reached from a codebook.
- Cited competitors, not filed here: UCNN (ISCA'18), FuseKNA (HPCA'21), Cambricon-P (MICRO'22), CARAT (ASPLOS'24),
  Stripes (MICRO'16), Bit-Pragmatic (MICRO'17). ANT (MICRO'22) is the simulator base.
- Our [`hardware/mac_lut_tradeoff/`](../../../hardware/mac_lut_tradeoff/README.md) sweep compares MAC-GEMM and
  LUT-GEMM operation counts. Cambricon-C is a third point (counting), with its own INT4 × INT4 PE energy table
  (Table I).
- Team repo: row in `QuantArchSurvey/venues/MICRO/README.md` (reader Feng); §T1a row and §T1d milestone in
  `QuantArchSurvey/survey/stage3/t1-into-the-table.md`.

## Survey placement (stage 3 T1)

**Current:** §T1a, `Q`, path `S2→S3`, Stage type `S3T1a · S2T5`; §T1d route ① "enumerate the products".

**Verdict: keep it in T1 as route ①, describe the selected design (R29), and drop `S2T5`.**

- **For T1a.** The table is analytic and exact (quarter squares, Eq. 6), nothing is learned, and no per-term multiply
  remains: test (b) holds. Under the pending membership test ("each entry read by more than one product") it is the
  extreme case: one copy of every Q entry serves all the terms counted into its counter, for every output.
- **Against T1a's usual shape.** There is no per-product lookup at all. What scales with N is counting into a per-PE
  histogram; the table is a 15-term constant dot product per output. It is neither class 1 nor class 2: one constant
  table in a shared converter, and the per-PE state is 29 counters. The class-1 wiring cost reappears as the
  counter-readout network (Table III: converter 3.10 mm², 14.4% of the accelerator).
- **`S2T5` is not supported.** Nothing is split into bit planes. QSM is an algebraic identity, and the paper positions
  itself *against* the bit-serial designs (Stripes, Bit-Pragmatic). Proposed Stage type: `S3T1a` alone. The path
  `S2→S3` is defensible by scope (an array plus its converter); there is no Stage-2 mechanism in it.
- **Q vs non-Q (swap to INT8).** |x±y| would reach 256: about 509 counters per PE and a 255-entry Q (**inferred**).
  The paper's own argument (Fig. 3, p. 540) is that the payoff exists only at ≤ 4 bits. Nothing is left → **`Q`**,
  agreeing with the row.

**Claims in `t1-into-the-table.md` checked against the paper:**

| Where | Claim | Paper |
|---|---|---|
| §T1a row | "4b×4b resolved by direct SRAM addressing" | Only S256, which was rejected (Table I), and its SRAM stores counts (p. 542). R29 uses flip-flop ripple counters indexed by \|x±y\|−2 (p. 544). |
| §T1d milestone | "MAC becomes *counting* product occurrences with ripple counters, followed by one weighted reduction. Exact." | Counting product occurrences with ripple counters is R225 (225 counters, rejected). R29 counts \|x+y\| and \|x−y\|. "One weighted reduction" per output and "Exact" are right. |
| §T1d milestone, §T1d limits, Guidelines §4 | "1.95× energy efficiency at the array becomes 1.13–1.25× for the whole accelerator, at about 2× the area (45 nm)" | Numbers verified (pp. 546, 548; Table III); 21.39 / 10.62 mm² = 2.01×. Frame: 1.95× is the SA on an 8192-dim matrix multiplication (Fig. 11); on the same DNNs the SA gives **1.53×** (p. 548). Part of the accelerator gain is the higher clock (p. 548). |
| §T1d route table | indexes "both operands' values"; holds "every distinct product, precomputed" | R29 indexes \|x+y\| and \|x−y\| and holds 15 quarter squares. |
| §T1d design choice 3 | "SRAM addressed directly (Cambricon-C)" | Wrong for R29: there is no SRAM in the PE; the table is in QREG (p. 545). |
| Guidelines §2.4 | "the product table is addressed directly by the concatenated 8-bit (x, w)" | S256 only, and there the address selects a counter, not a product. |
| Guidelines §2.5 row | index 4-bit x, 4-bit w; 256 entries; built offline | R29: \|x±y\| (5-bit results from the 4-bit operands); 15 entries (+ 29 counters per PE); a constant "pre-loaded" in QREG. |
| §T1d limits | "W4A4-only by construction"; "No silicon" | Consistent. The first is inferred, not stated by the paper. |

## Venue note check

`QuantArchSurvey/venues/MICRO/notes/cambricon-c.md` (reader Feng, 2026-09-10):

1. §2: "With N ≈ 256 terms in an inner product" → the paper has **N ≫ 256** (p. 538); its example is 11,008 terms.
2. Stage-type paragraph and §1: the products are "precomputed into a table and multiply-accumulate becomes counting
   product occurrences with ripple counters" → R29 counts |x+y| and |x−y| and holds 15 quarter squares
   (pp. 541–544). Counting product occurrences is the naive / R225 design.
3. §2 "Why `LUT`": "In the S256 design … directly addressing the SRAM — the multiplier is a memory lookup" → S256's
   SRAM holds counters (p. 542, Fig. 7❶). The products enter once per output, through an 8b × 16b MAC converter
   (p. 548), and S256 is rejected (Table I). The same error is in the venue README row (`SRAM lookup multiply`;
   "4b×4b resolved by direct SRAM addressing").
4. §3: "Accumulators are 24-bit, sized so matrices up to 65k dimensions cannot overflow" → that is the MAC baseline.
   Cambricon-C uses 16-bit counters (p. 544) and a 24-bit converter output (Fig. 9).
5. §4: "OpenRAM for the S256/S32 lookup SRAMs" → they are counter SRAMs (p. 546).
6. §4: baselines "both implemented as 32×32 systolic arrays" → Stripes is 1024 SIPs (p. 546).
7. §4 "Unit level: up to 1.95×" and the fairness paragraph → the frame is missing: SA on synthetic 8192-dim matrices
   (Fig. 11). The SA gives 1.53× on the DNN workloads (p. 548). The paper's own reasons for the drop are data
   distribution and R29 stall cycles, and it credits part of the accelerator gain to the higher clock (p. 548) — not
   only "the systolic array is not where most of a DNN accelerator's energy goes".
8. §4 "Models / datasets" → omits the 8 evaluated models and their quantizers (Table II). The LLaMA perplexity plot
   is second-hand ([27], [41]).
9. Stage type `S2T5` → no bit splitting in the paper (see Survey placement).
10. Omissions: the shared converter and its inconsistent costs (Conclusion 7); the crossover at reduction length 128
    (Fig. 11); the per-output-channel scale requirement (p. 545); the absence of throughput and accuracy numbers;
    the 6.3× PE area; Table V's reproduced INT4 PEs.
11. Link (Xplore document 10764444): not checked. The PDF gives DOI 10.1109/MICRO61859.2024.00047.

## For the note

**§1 one-line summary (proposal).** W4A4 matrix unit that replaces multiply-accumulate with counting: each PE
histograms |x+y| and |x−y| in 29 16-bit ripple counters, and one shared converter multiplies the counts by 15 quarter
squares per output. 1.53× SA and 1.13–1.25× accelerator energy efficiency over a MAC systolic array on 8 DNNs, at 2×
area (45 nm, post-synthesis).

| Axis | Proposed | Evidence |
|---|---|---|
| Level | `ARCH` | unchanged |
| Q-oriented | `Q` | swapped to INT8, the counter scheme collapses |
| Data type | `INT4` `LUT` | unchanged; `LUT` here is the 15-entry constant table |
| Stage | `S2` (path `S2→S3`) | unchanged |
| Stage type | `S3T1a` | drop `S2T5` (no bit splitting) |

Proposed changes to the MICRO README row (owner Feng): in Optimization, replace `SRAM lookup multiply` with
`quarter-square multiplication` `ripple counters`; replace the Note with the one-line summary above. **Not tested**
against `QuantArchSurvey/survey/gen`. Keep `LUT` in Data type so the path still derives `S2→S3`.

## Abstract (verbatim, p. 538)

> Deep learning trends to use low precision numeral formats to cope with the ever-growing model sizes. For example,
> the large language model LLaMA2 has been widely deployed in 4-bit precision. With larger models and fewer unique
> values caused by low precision, an increasing proportion of arithmetic in matrix multiplication is repeating.
> Although discussed in prior works, such value redundancy has not been fully exploited, and the cost to leverage the
> value redundancy often offsets any advantages. In this paper, we propose to *primitivize* the matrix
> multiplication, that is decomposing it down to the 1-ary successor function (a.k.a. counting) to merge repeating
> arithmetic. We revisited various techniques to propose Cambricon-C SA, a 4-bit primitive matrix multiplication unit
> that doubles the energy efficiency over conventional systolic arrays. Experimental results show that Cambricon-C SA
> can achieve 1.95× energy efficiency improvement compared with MAC-based systolic array.
