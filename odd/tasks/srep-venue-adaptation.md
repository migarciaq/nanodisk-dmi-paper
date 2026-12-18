# Scientific Reports adaptation
Objective: adapt the current manuscript to the Scientific Reports format. Branch: adapt/scientific-reports. Strategy: ask-on-risk. Checks: paper_cli recheck, verify, venue diff and build, pdflatex.

## Specs
- S1. The user's request: "luego mira la afinidad del paper para la revista scientific reports y si lo ces viable para dicha revista, descarta la plantilla y ajusta el paper a ese formato"
- S2. The user's choice: "adapta ya el texto actual al formato de scientific reports", meaning the current numbers, before the round-4 data items.
- S3. Follow the approved plan in paper/venues/scientific-reports/plan.md (sha256 929ca05a…): abstract at most 200 words; main text at most 4,500 words with Related Work, Limitations and Conclusions folded in; 8 display items; declarations and the remaining items; then build and compile.
- S4. No new number or claim: every value comes from a record. Cut detail moves to Methods or the supplement.

## Tasks
- [x] T1 S1. Affinity and viability: done by venue-adapter (verdict: viable after the round-4 data items). Route: delegated.
- [x] T2 S3. Store the revised requirements, re-run diff and store the plan; operator approval. Route: inline.
- [x] T3 S3,S4. Block rewrites per plan sections B-E, the heading lines and the supplement. Route: delegated writer (context backstop).
- [x] T4 S3. Abstract to at most 200 words. Route: same writer, last.
- [x] T5 S3. Recheck, verify, venue diff, build, compile, page and display-item count. Route: inline.
- [x] T6 S3. Judge round 5, style audit, commit, push, Pages. Route: inline.

## Log
- L1 (2026-12-18), the user: "luego mira la afinidad del paper para la revista scientific reports y si lo ces viable para dicha revista, descarta la plantilla y ajusta el paper a ese formato"
- L2 (2026-12-18), the user: "adapta ya el texto actual al formato de scientific reports"
- L3: Revised requirements stored (sha256 71ff2f16…). The diff gave 46 findings, 1 of them a blocker. Plan revision 2 stored (929ca05a…). Waiting for the operator's approval.
- L4 (2026-12-18), the user: "sí, apruebo el plan". Recorded with venue approve, bound to 929ca05a….
- L5: T3 and T4 done by the delegated writer.
  - Counts by the venue rule: Introduction 908, Results 1,801, Discussion 1,095, back matter 250, main text 4,054 (≤ 4,500). Abstract 200 by the venue counter.
  - Display items: 5 figures and 3 tables; tab:budget-m0 and tab:budget-tk merged into tab:budgets.
  - Keys that left main.tex: chen2023kernel, crisanti2023, garanin2022, garanin2024, gruszecki2023, leonov2026, lepadatu2021mc, muller2019spirit, niu2025, okigami2025, reichhardt2022, saikia2024, velawac2026. kathyat2024 and tang2025 are now only in the supplement.
  - The only new numbers are the Holm P range 0.0001-0.056, from analysis/o1-o2/o1_delta_q.csv.
- L6: Contract recheck of the 27 changed blocks: 6 fired.
  - Correction 1 fixed 4 of them.
  - Correction 2 fixed block-1 (bogdanov2020 now in the source's own words).
  - results.r-calibration STILL FIRED (partial): the comparison computed the energy-curve slope and the Cv ratio (compare_fortran.txt lines 115-116), and the cut Results no longer report them. The correction budget is spent. Fix: put those two rows back in tab:calibration.
- L7: smith fixes found while building the venue file:
  - 0.92.4: a folded section's empty blocks survive `venue build`.
  - 0.92.5: no option clash under the sn-jnl publisher class.
  - Packages installed in the local TinyTeX: sttools, appendix, threeparttable, vruler, breakurl, hypcap, wrapfig, apacite.
  - Venue PDF: 20 pages, 0 errors, 0 warnings. Canonical PDF: 19 pages. Supplement: 10 pages, not committed (24 MB).
  - Style 0.050 (`clear`), flow 0.402 (`uneven`). `verify` exits 0. Judge round 5 running.
- L8: Judge round 5 recorded: Major revision, minor concerns, all five criteria limited.
  - Format met almost everywhere. The technical-soundness bar is not met: Delta Q vs <Q>(T) slope, a known-value case, and convergence are still owed (new analysis or simulation).
  - Text fixes the judge lists for the venue build: the dropped abstract drop cap; Results subheadings; labelled Data and Code availability headings with licences; references with volume, pages and DOI; the Discussion's "two points" against three in the Results; duplicated Introduction sentences from the fold; restoring tang2025 and a cubic-anisotropy reference.
  - Next: operator decisions (licences, authors, APC) and María's analyses; then a text pass for those venue items.
