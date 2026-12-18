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
- [ ] T3 S3,S4. Block rewrites per plan sections B-E, the heading lines and the supplement. Route: delegated writer (context backstop).
- [ ] T4 S3. Abstract to at most 200 words. Route: same writer, last.
- [ ] T5 S3. Recheck, verify, venue diff, build, compile, page and display-item count. Route: inline.
- [ ] T6 S3. Judge round 5, style audit, commit, push, Pages. Route: inline.

## Log
- L1 (2026-12-18), the user: "luego mira la afinidad del paper para la revista scientific reports y si lo ces viable para dicha revista, descarta la plantilla y ajusta el paper a ese formato"
- L2 (2026-12-18), the user: "adapta ya el texto actual al formato de scientific reports"
- L3: Revised requirements stored (sha256 71ff2f16…). The diff gave 46 findings, 1 of them a blocker. Plan revision 2 stored (929ca05a…). Waiting for the operator's approval.
- L4 (2026-12-18), the user: "sí, apruebo el plan". Recorded with venue approve, bound to 929ca05a….
