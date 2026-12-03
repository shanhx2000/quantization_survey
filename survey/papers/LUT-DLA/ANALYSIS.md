# LUT-DLA — paper notes

**LUT-DLA: Lookup Table as Efficient Extreme Low-Bit Deep Learning Accelerator**
Guoyu Li (UCAS; Microsoft Research), Shengyu Ye, Yang Wang (corresponding), Fan Yang, Ting Cao, Mao Yang
(Microsoft Research), Chunyun Chen, Mohamed M. Sabry Aly (Nanyang Technological University), Cheng Liu (UCAS)
**HPCA 2025**, pp. 671–684 ｜ DOI: **10.1109/HPCA61900.2025.00057**
Publication info checked 2026-12-01: pages **second-hand** from LUT-LLM's reference [20]; DOI **second-hand**
from the team note `QuantArchSurvey/venues/HPCA/notes/lut-dla.md`. arXiv `comments` gives no venue.
Archived here: **arXiv 2501.10658v1** (the only version; not compared with the IEEE version) ｜ 14 pages

Status: **analysis ready** ｜ Last updated: 2026-12-01
How far it was read: **everything**, by a reading agent on 2026-12-01 (§I–§VIII, Algorithm 1, Tables I–IX,
Figs. 2, 5, 8, 13). Compiled by the coordinating agent from that agent's report. Read to compare it with
[LUT-LLM](../LUT-LLM/ANALYSIS.md), which builds on it.

> Original: https://arxiv.org/abs/2501.10658v1
> The PDF is **not committed** (4.6 MB). Re-download: `curl -sSL -o 2501.10658v1.pdf https://arxiv.org/pdf/2501.10658v1`
> Extract text: `python3 extract.py` → `extracted/` (committed, greppable)
> arXiv `comments`: `12 pages, 14 figures` ｜ `journal_ref`: empty
>
> **Why this paper is in the survey**: filed 2026-12-01 at the human's request as the comparison point for
> LUT-LLM (stage 3 §T1a). It is itself in stage 3 **§T3a** (codebook arithmetic) of
> `QuantArchSurvey/survey/stage3/t3-off-gemm.md`, and it is a row of `tab:g3:lut-works` in the §5.1 draft.

Abbreviations: **VQ** vector quantization; **v** sub-vector length; **c** centroids per codebook; **PSum**
partial sum; **CCM / CCU** centroid computation module / unit (the nearest-centroid search); **IMM** in-memory
matching module (lookup and accumulate); **STE** straight-through estimator; **PQA** product-quantization
accelerator (baseline); **NVDLA** NVIDIA deep learning accelerator.

---

## Conclusions

1. **Only activations are vector-quantized; the weights are folded into the table.** v = 3–9 (Table V;
   v = 4 in Tables I and IX; 3/4/3 for Designs 1/2/3, Table VII), c = 8–64 (Fig. 8; 32 in Tables I and IX),
   one codebook per v-wide slice of K per layer ("Each set undergoes independent clustering", §II-B) —
   **verified**.
2. **The table holds centroid × weight sub-vector partial sums**: PSum LUT ∈ R^{c×Nc×No×Tn} (Algorithm 1),
   i.e. c·(K/v)·N entries per layer — it **grows with the output dimension N**. That is c/v entries per
   weight (8 at c = 32, v = 4; **inferred**, arithmetic). Built "before inference begins" (§II-B step 2),
   kept off chip, loaded tile by tile with ping-pong buffers in a LUT-stationary order into each IMM's
   register files / compiled SRAMs (36.1 / 72.1 / 408.2 KB for Designs 1/2/3, Table VII). FP32 entries in
   the main runs; an INT8 variant in Table IV — **verified**.
3. **The index comes from a run-time nearest-centroid search**: a chain of distance PEs, each holding one
   centroid and passing on the running minimum and its index (Fig. 5); L2, L1 or Chebyshev distance in FP32
   or BF16. The log2(c)-bit index reads a row of Tn partial sums and is reused across the No output tiles —
   **verified**.
4. **Retraining is required** (LUTBoost: K-means → centroid-only training → joint centroid and weight training
   with STE and a reconstruction loss, §V) — **verified**. LUT-LLM later cut this "from over 1,000 … to
   approximately 10 A100 GPU hours" (LUT-LLM §V-A, second-hand).

## Method

GEMM A·B is approximated by VQ of A (activations): each sub-vector is replaced by its nearest centroid, and
the products of every centroid with the matching weight sub-block are precomputed (Fig. 2, after MADDNESS /
LUT-NN). At run time: centroid search (CCM) → index → table row read and scratchpad accumulation (IMM;
accumulator width not stated) → dequantization and activation by polynomial approximation inside the IMM;
batch norm folded into weights; softmax, layer norm and pooling offloaded (§IV-A). Transformer timing covers
the QKV projections and FFN only (§VII-C).

## Key numbers, with their frame

| Setting | Model / task | Metric | Baseline | Result | Source |
|---|---|---|---|---|---|
| Designs 1/2/3, 28 nm FD-SOI, 300 MHz, post-synthesis (Genus) | — | area / power / peak GOPS | — | 0.755 / 1.701 / 3.64 mm²; 219.6 / 315.0 / 496.4 mW; 460.8 / 1228.8 / 2764.8 GOPS | Table VII |
| Efficiency, peak, scaled to one node | — | power / area efficiency | NVDLA, other DLAs | "1.4~7.0×" / "1.5~146.1×" | abstract, Table VIII |
| One GEMM, cycle-accurate simulator, 25.6 GB/s DDR4 | — | cycles | PQA | 1.66× fewer | Table IX |
| Accuracy, FP32 table + FP32 search | ResNet-18/20/32/56, VGG-11, LeNet | top-1 loss | FP32 model | 0.03–2.62 pp (L2), 0.24–2.92 (L1); BF16+INT8 up to 3.10 / 3.37 | Table IV |
| Accuracy | BERT, DistilBERT, OPT-125M on GLUE | average loss | FP model | 1.4–3.0 points | Table VI |

## Cost and requirements

Multistage retraining (ResNets 20 + 300 epochs; BERT 2,000 + 190K/390K iterations; OPT-125M 3 + 10 epochs).
Tables live off chip and stream in; storage grows with N.

## Limitations and open questions

- Peak, node-scaled efficiency comparisons; no end-to-end transformer timing beyond QKV and FFN.
- Chebyshev-distance accuracy appears only in the text.
- The text's "one-seventh the area of NVDLA-Large" contradicts Table VIII (1.701 vs 5.5 mm², about 1/3.2).

## Survey placement (stage 3 T1)

In §T3a (codebook arithmetic): **right**. Learned centroids, the multiply happens against the table, nothing
decodes back. In the §5.1 draft's `tab:g3:lut-works` it is a row ("Folded into the table · VQ, c centroids ·
Duplicated · c"); it is the clearest case of a table that holds learned values.

## Venue note check (`QuantArchSurvey/venues/HPCA/notes/lut-dla.md`)

- Accuracy ranges labelled FP32+FP32 take their maxima (3.10 / 3.38) from the BF16+INT8 columns.
- Repeats "one-seventh the area of NVDLA-Large", which Table VIII contradicts; the 72× is against
  NVDLA-Small, not at equal area (**inferred** from Fig. 13).
- Omits the MADDNESS citation (grouped refs [1], [4], [50], [55]), that the synthesized designs' precision is
  not stated, and that Chebyshev results have no table.

## Relation to other entries

Successor: [LUT-LLM](../LUT-LLM/ANALYSIS.md) (same group; quantizes weights too, so its table is centroid ×
centroid and stops growing with N). Same family: [EVA](../EVA/ANALYSIS.md), [OASIS](../OASIS/ANALYSIS.md).
Cites LUT-NN (accuracy baseline, Table VI), MADDNESS, PQA, PECAN, PIM-DL, Stella Nera.

## Abstract (verbatim)

> The emergence of neural network capabilities invariably leads to a significant surge in
> computational demands due to expanding model sizes and increased computational complexity. To reduce
> model size and lower inference costs, recent research has focused on simplifying models and
> designing hardware accelerators using low-bit quantization. However, due to numerical representation
> limits, scalar quantization cannot reduce bit width lower than 1-bit, diminishing its benefits. To
> break through these limitations, we introduce LUT-DLA, a Look-Up Table (LUT) Deep Learning
> Accelerator Framework that utilizes vector quantization to convert neural network models into LUTs,
> achieving extreme low-bit quantization. The LUT-DLA framework facilitates efficient and cost-
> effective hardware accelerator designs and supports the LUTBoost algorithm, which helps to transform
> various DNN models into LUT-based models via multistage training, drastically cutting both
> computational and hardware overhead. Additionally, through co-design space exploration, LUT-DLA
> assesses the impact of various model and hardware parameters to fine-tune hardware configurations
> for different application scenarios, optimizing performance and efficiency. Our comprehensive
> experiments show that LUT-DLA achieves improvements in power efficiency and area efficiency with
> gains of $1.4$~$7.0\times$ and $1.5$~$146.1\times$, respectively, while maintaining only a modest
> accuracy drop. For CNNs, accuracy decreases by $0.1\%$~$3.1\%$ using the $L_2$ distance similarity,
> $0.1\%$~$3.4\%$ with the $L_1$ distance similarity, and $0.1\%$~$3.8\%$ when employing the Chebyshev
> distance similarity. For transformer-based models, the accuracy drop ranges from $1.4\%$ to $3.0\%$.
