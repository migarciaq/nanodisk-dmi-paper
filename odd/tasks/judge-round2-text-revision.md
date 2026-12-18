# Feature: text-only revision after final-judge round 2
Objective: raise the final-judge rating and the style/flow scores of paper/main.tex with text-only revisions; no new data or simulation.
Branch: revise/judge-round2-text. Delivery: ask-on-risk. Checks: paper_cli.py (recheck, humanize, verify, ai_audit), paper-reviewer round 3.

## Specs

- S1. The user's request, verbatim: "ajustemos e iteremos con el juez para mejorar calificaciom del paper y de estilo y redundancia". The authorized scope is the option the user chose: "Solo texto ahora (Recomendado)". That option covers style and redundancy plus the judge corrections that need no new data, including softening the main conclusion. Each block goes through smith's checks (recheck, humanize). After that, rerun the judge and the style audit and report before and after. List the analyses and simulations María Isabel owes.
- S2. Redundancy and flow. Act on the findings of the style audit (`odd/tasks/judge-round2-style-audit.md`): R1–R7, the runs of repeated openings and clauses, and the ranked blocks of section 4. Baseline: `flow_score` 0.554 (`needs_revision`), `style_score` 0.153 (`clear`). Target: lower `flow_score` and `style_score` that stays `clear`.
- S3. Judge round 2 (`.papersmith/paper_review.json`, round 2). Act on the revisions that need no new data:
  - rev 6: the Introduction claims ("resolves the uncertainty quantification", "needed months", "every reported value carries ...", "classified as"), plus citing Berg–Lüscher and the engine repository and commit.
  - rev 3 (part): correct "this matches the Fortran schedule of 10,000 steps" to say which points it covers.
  - rev 4: state that the engine-bias component is excluded and bound it with the Table 3 numbers.
  - rev 7 (paper wording only): call the Fortran check a comparison with a reference code, and call the 0.1 K value a grid step, not a resolution.
  - rev 8: Results wording ("The results of this block", "this subsection"), and put the confirmatory outcomes first if the contracts allow it.
  - rev 9 (part): the reference metadata [2], [5], [6], [7], [20], [27], and cite Holm (1979) directly.
  - rev 1 (alternative): soften the main conclusion.
- S4. No number, statistic or result is invented. Every new fact comes from a record already on disk.
- S5. Out of scope; these go to María Isabel:
  - the convergence study (rev 1);
  - ⟨Q⟩(T) and dQ/dT against ΔQ (rev 2);
  - schedule-matched reruns and a benchmark (rev 3);
  - the smoothing and peak rule, if the code is only in `implementations/` (rev 5);
  - licences, `instruments.json` and the T_k budgets (rev 7 and rev 9).

- S6. Second text pass. The user's request, verbatim: "haz la segunda pasada de texto". It covers the text-only items of judge round 3 (`.papersmith/paper_review.json`, round 3):
  - the coherence items (1)-(5);
  - the schedule caveat stated once, with the Abstract not repeating it;
  - paragraph breaks between blocks;
  - k in the Table 6 caption, and 0.6665 ± 0.0058 from M0.json;
  - "50.7 h", which has no record;
  - the M0 engine-reference difference from compare_fortran.txt (rev 4);
  - stating that the eight χ outliers are 12,000-step points (rev 2);
  - the 3 `fired` blocks.
  S4 still holds: no number without a record.

## Tasks

- [x] T1 S2,S3,S4. Draft and apply the block revisions and the bibliography fixes. Route: delegated (one bounded writer, by the context backstop; sequential, because every write goes through `main.tex`).
- [x] T2 S3. `recheck` every changed block with the contract-auditor, then run `verify` and compile the PDF. Route: inline, with the auditor agents.
- [x] T3 S1,S2. Judge round 3, the style audit, and the before/after report. Route: delegated (the paper-reviewer and ai-auditor agents).
- [x] T4 S5. Commit; list the owed items. Route: inline.
- [x] T5 S6,S4. Second-pass block revisions. Route: delegated (one bounded writer; context backstop).
- [x] T6 S6. Contract-auditor recheck of the changed blocks (record before any fix; one correction), then verify and compile. Route: inline + auditors.
- [x] T7 S6. Judge round 4 and style audit; commit. Route: delegated (paper-reviewer).

## Log

- L1 (2026-12-18), the user: "ajustemos e iteremos con el juez para mejorar calificaciom del paper y de estilo y redundancia"
- L2: scope chosen: "Solo texto ahora (Recomendado)". The raw per-run data (`implementations/.../*.npz`) are only on María Isabel's machine.
- L3: T1 done. 31 blocks were revised with `substitute`. No number is new except 12,000 and 6,001, which come from Table S1 and protocol v02.
  - The bibliography fixes and the new Holm and Berg–Lüscher citations are owed: `bib refresh` refuses `ENTRY_NOT_INGESTED`, because `guidance/reference-papers/` is empty.
  - The Results reorder is owed: the order is fixed by the `sections/` contracts.
- L4: T2 is partial. The contract-auditor recheck judged 48 blocks; 3 are `fired` (`rw-finite-temperature`, `rw-gpu-uncertainty`, `r-observables`).
  - The fires are new findings in sentences the revision did not touch: an uncited closing limitation in paragraph 2, and the T_k range without U. They were left open under the one-correction bound.
  - `verify` exits 0. `ai_audit --all` gives style 0.151 (`clear`) and flow 0.325 (`uneven`), against style 0.153 (`clear`) and flow 0.554 (`needs_revision`) before. The PDF compiled to 30 pages, with no errors and no undefined references.
- L5: T3 done. Judge round 3 was recorded: Major revision, overall minor concerns, all five criteria still limited.
  - Round-2 items: resolved 1 and 4; partly resolved 3, 6, 7, 8 and 9; not resolved 2 and 5.
  - The judge says the ratings now depend on work with the data: ⟨Q⟩(T) against dQ/dT, the schedule-matched comparison of the χ peaks, the convergence study and the coverage check.
  - Text-only items still open:
    - the coherence items "expanded uncertainty of every value", "treated with the uncertainty budgets below", two against three choices, the seed per point against per run, and "met";
    - the schedule caveat said twice in the Abstract;
    - paragraph breaks between blocks;
    - the k in the Table 6 caption, and 0.6665 ± 0.0058;
    - the "50.7 h" figure, which has no record.
- L6: T4. Owed to María Isabel (S5): ⟨Q⟩(T) and dQ/dT; the eight χ outliers compared one by one or rerun at 12,000 steps; a benchmark; a convergence run at 2× sweeps on 13 + 8 points (about 19 GPU-hours); the peak rule and the smoothing script; licences; the `instruments.json` wording; the T_k budgets moved to study/; ingesting the cited PDFs so `bib refresh` and the Holm, Berg–Lüscher and JCGM 101 citations can run; the record that holds the 50.7 h.
- L7 (2026-12-18), the user: "haz la segunda pasada de texto"
- L8 (2026-12-18), the user: "luego actualiza github y smith ui y github pages"
- L9: T5 and T6 done. 25 blocks changed. Unrecorded claims removed: the "50.7 h" and the "T4" GPUs. The writer's derived count "17 of the 108" was removed by the parent, because no analysis-log entry holds it.
  - Recheck: all 51 blocks `judged`, 0 fired. `verify` exits 0. Flow 0.325 (`uneven`), style 0.151 (`clear`). PDF: 31 pages, no errors.
  - Seeds: protocol v02 says "own seed" per run, while model_verification_tables.json records 112 distinct seeds over 112 points. The wording now says only what both support; the judge's Q5 is still for the operator.
- L10: T7 done. Judge round 4: Major revision, minor concerns, all five criteria still limited.
  - Round-3 items: resolved 4; partly resolved 2, 7 and 8; not resolved 1, 3, 5 and 6.
  - The judge verified every number the pass edited against its record.
  - What remains needs new data or analysis (⟨Q⟩(T), the χ peaks compared one by one, the coverage check, a convergence run) or operator records and citations.
  - Text-only items left: the Abstract should say "detectable under the decision rule"; Table 3 needs an M0 row, whose exceedance count requires an analysis-log entry first; the M0 measurand should be tied to the cooling schedule; the papersmith version in the AI-use statement.
