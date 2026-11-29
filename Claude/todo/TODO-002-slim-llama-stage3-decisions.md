# TODO-002 — Slim-Llama in stage 3: open decisions (2026-11-29)

**A to-do list, not a finding.** On 2026-11-29 Slim-Llama (ISSCC 2025, paper 23.9, KAIST) was
filed in [`survey/papers/Slim-Llama/`](../../survey/papers/Slim-Llama/ANALYSIS.md) and added to the
shared repo's stage 3, §T1a. That was upstream commit `5c97d3a` in `clevercool/QuantArchSurvey`.
The paper contradicts parts of the T1 draft, and its venue row is someone else's. Each item below
is also written as a `TODO` blockquote at the place it concerns. Tick an item when it is done and
say where. Delete the file when every box is ticked.

Abbreviations: PE (processing element), LUT (lookup table), ASIC (application-specific integrated
circuit), T1 / §T1a (stage-3 type "into the non-analytic domain" / its subgroup "the table holds
products").

## Needs the owner's decision (Haoxuan, T1 writer)

All four are in `QuantArchSurvey/survey/stage3/t1-into-the-table.md`. The prose was not changed; only
the TODOs were added.

- [ ] **Reframe class 2.** §2.3 says "No ASIC row in the corpus is clearly class 2", and frames the
      per-PE register table as "the open, more practical point". Slim-Llama is an ASIC with a table
      in an 8×7-bit register file inside every PE, and it is fabricated. The same claim recurs in
      §T1d's storyline note, in §2.5 (no class-2 ASIC row), in §3's class-2 anchors (FPGA only) and
      in §4. *TODO at:* the end of §2.3.
- [ ] **§T1d "No silicon".** This holds for the five rows that §T1d summarises, but not for §T1a
      any more. Decide whether Slim-Llama enters the summary. *TODO at:* §T1d, under "Shared limits
      to report".
- [ ] **§4 guidelines.** Three bullets are contradicted: "FPGA rows only so far", "no ASIC row in
      the corpus does it yet", and the class 1 / class 2 split "follows the ownership line". Also
      decide whether the opening line "87.5% sparsity is a 256-entry LUT" gets its measured
      counterpart. In Slim-Llama's measured trade-off (μ = 3), zero-skipping alone is efficient above
      38% weight sparsity, and both modes are efficient below it. *TODO at:* the end of §4.
- [ ] **Ownership.** §T1a lists "the five non-FPGA rows" as yours. Slim-Llama is a sixth, and its
      venue owner is Yuzhe. *TODO at:* the ownership line at the top of the page.

## Shared repo (`QuantArchSurvey/`): other owners' items, raise with them

- [ ] **Yuzhe: the Slim-Llama venue row** in `venues/JSSC-ISSCC/README.md`. Only `LUT` (Data type)
      and `LUT-GEMM` (Optimization) were changed, so that the row derives `S2→S3`. Still open:
      - "per-block scaling factor" is not in the paper;
      - "8b activations" is incomplete, since the chip runs 4, 8 or 16b;
      - the Stage type is not given (proposed: `S3T1a · S2T5 · S2T2`).

      The proposed Note would change papers.md's Type cell from `T1 · T2` to `T5 · T2`. *TODO at:*
      under the 2025 table. The proposed row is in
      [ANALYSIS.md § For the note](../../survey/papers/Slim-Llama/ANALYSIS.md#proposed-venue-list-row).
- [ ] **Yuzhe: a published note?** Whether
      [`paper-note.md`](../../survey/papers/Slim-Llama/paper-note.md) goes to
      `venues/JSSC-ISSCC/notes/` is the venue owner's call. It waits on the rewrite below.

## This repo

- [ ] **`paper-note.md` is an agent draft.** Rewrite §1–§4 in your own words and write §5 (it is
      empty). Strip §6 (Claude notes) before it is copied anywhere.
