# TODO-003 — follow-ups from the stage 3 T1 paper reading (2026-11-30 / 12-01)

*Created 2026-12-01. Source notes: [Notes-004](../notes/Notes-004-stage3-t1a-owner-reading-checked.md) (§T1a,
the owner's reading checked) and [Notes-005](../notes/Notes-005-stage3-t1b-lut-networks-reading.md) (§T1b,
twelve LUT networks). Deck: "Into the Table: T1 Paper Reading" (claude.ai artifact, private). Delete this file
when every box is ticked.*

## Decisions (the human's; nothing has been applied to `QuantArchSurvey/`)

- [x] **§T1a rows** (Notes-004 S-1 to S-6): applied 2026-12-01 in `QuantArchSurvey/` (uncommitted there).
      Dense8bitMAC, BRAMAC, M4BRAM and LUT-LLM were removed from §T1a. Table-Lookup MAC and TeLLMe were
      updated, and suggestion notes were added to the destination pages and venue notes. See the "Applied" box
      at the top of Notes-004.
- [x] **Commit / push**: QuantArchSurvey 8732604 (upstream main) and this repo c5f35c0, 2026-12-03, at the human's request.
- [ ] **§T1a membership test** (Notes-004 S-7): deferred by the human ("do it later").
- [ ] **Cambricon-C and LosslessQCNN corrections**: flagged under the §T1a table ("Corrections from full
      reads"), not applied to the text. These are the §T1a row, the §T1d route table and milestone, and
      guidelines §1, §2.4 and §2.5. Most of it is your own text; see Notes-004, "Cambricon-C and LosslessQCNN,
      read in full".
- [ ] **§5.1 draft**: the Cambricon-C sentence ("an 8-bit index into 256 counters") describes the rejected
      naive design. Suggested clause in Notes-004; the draft was not edited.
- [ ] **Owners accept the moves:** Wei for the venue notes' tags and the stage 2 pages; the T3 owner for adding
      LUT-LLM's row to §T3a.
- [ ] **§T1b paths**: one rule for the five records that end in an adder (LUTNet, Logic Shrinkage, KANELÉ,
      HGQ-LUT, AmigoLUT): `S3→S2` for all or `S3` for all (Notes-005 S-3).
- [ ] **§T1b count and Q column**: LogicNets-FCCM as a companion row; SparseLUT and LUTSynthDC as tools; Logic
      Shrinkage non-Q like SparseLUT; KANELÉ's Q (Notes-005 S-1, S-2, S-4, S-5).
- [ ] **Text fixes** on the §T1b page, lut.md and fpga.md (Notes-005 S-6 to S-11).

## For other owners

- [x] §T1a team-note errors: written as *Suggested modifications* sections at the end of ten venue notes in
      `QuantArchSurvey/` (2026-12-01): dense8, bramac, m4bram, lut-llm, tlmac, tellme, vim-q, lut-dla,
      cambricon-c, losslessly-quantized-cnn.
- [ ] §T1b team-note errors (Notes-005): waiting for your review of the T1b suggestions.
- [ ] Rows that move (Dense8bitMAC, BRAMAC, M4BRAM, LUT-LLM) belong to Wei: agree with Wei before editing.

## Human downloads

- [x] Five of the six arrived in the top-level `uploads/` on 2026-12-01 and are filed at `analysis ready`:
      LosslessQCNN, Cambricon-C, LogicNets-FCCM, LUTSynthDC, AmigoLUT. The published BRAMAC and TeLLMe PDFs
      were added to their directories. Originals are still in `uploads/` (copied, not moved); delete them when
      you like.
- [ ] Dense8bitMAC (FCCM'20) is still missing. Optional now that it has left §T1a.

## For §5.1 (only if the human asks; suggestions go to `latex/drafts/g3-lut/`)

- [ ] Candidate uses of the reading:
  - TeLLMe's row: 27 entries, μ = 3, duplicated 16 times; its full-vs-half-table measurement.
  - BRAMAC as the single-reader limit of LUT-GEMM: 43.75% at 8-bit activations against the 50% ceiling.
  - HGQ-LUT's "LAT vs LAM" as the field's own T1a / T1b line.
  - LUT-LLM next to LUT-DLA, or both out under the no-VQ decision.
