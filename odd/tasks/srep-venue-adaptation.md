# Scientific Reports adaptation
Objective: adapt the current manuscript to the Scientific Reports format. Branch: adapt/scientific-reports. Strategy: ask-on-risk. Checks: paper_cli recheck, verify, venue diff and build, pdflatex.

## Specs
- S1. The user's request: "luego mira la afinidad del paper para la revista scientific reports y si lo ces viable para dicha revista, descarta la plantilla y ajusta el paper a ese formato"
- S2. The user's choice: "adapta ya el texto actual al formato de scientific reports", meaning the current numbers, before the round-4 data items.
- S3. Follow the approved plan in paper/venues/scientific-reports/plan.md (sha256 929ca05a…): abstract at most 200 words; main text at most 4,500 words with Related Work, Limitations and Conclusions folded in; 8 display items; declarations and the remaining items; then build and compile.
- S4. No new number or claim: every value comes from a record. Cut detail moves to Methods or the supplement.

- S5. Text pass for the round-5 venue corrections. User request: "haz ahora la pasada de texto con esas correcciones".
  - The missing first letter of the abstract in the venue PDF. Fix in smith: under sn-jnl, `\abstract{}` and `\keywords{}` go before `\maketitle`.
  - Results subheadings, and labelled Data availability and Code availability headings. Heading lines outside the blocks; licences stay owed by the operator.
  - The Discussion's "two reported points" made consistent with the Results.
  - The duplicated Introduction sentences removed; tang2025 and one cubic-anisotropy reference restored.
  - results.r-calibration: the energy-slope and Cv-ratio rows restored (compare_fortran.txt lines 115-116).
  - Related coherence items from round 5: M0 refers to the protocol's cooling; M0 in the Discussion's engine summary; "Four families" against "three problems"; the uncited confined-element sentence; Fig. 1a in the Supplementary Note; NumPy aligned with env/cpu.conda-lock.yml (2.5.5).
  - Out of scope: reference volume and pages (smith metadata has no such fields), new citations (not ingested), licences, authors, papersmith version.

- S6. Resolve what is pending after round 6 that text can fix. The user's request: "piedes resolver lo pendiente?"
  - introduction.block-3: mohylna2023 worded to its own model; efron1979 cited at the end of its sentence.
  - The abstract at most 200 words in the rendered count.
  - The Discussion's nanodots2024 sentence narrowed to what its abstract states.
  - Blocked, not in scope:
    - The energy-slope definition: compare_fortran.py is not in any reachable repository.
    - Reference volume and pages: `bib build` refuses un-ingested references and guidance/ is empty.

## Tasks
- [x] T1 S1. Affinity and viability: done by venue-adapter (verdict: viable after the round-4 data items). Route: delegated.
- [x] T2 S3. Store the revised requirements, re-run diff and store the plan; operator approval. Route: inline.
- [x] T3 S3,S4. Block rewrites per plan sections B-E, the heading lines and the supplement. Route: delegated writer (context backstop).
- [x] T4 S3. Abstract to at most 200 words. Route: same writer, last.
- [x] T5 S3. Recheck, verify, venue diff, build, compile, page and display-item count. Route: inline.
- [x] T6 S3. Judge round 5, style audit, commit, push, Pages. Route: inline.

- [x] T7 S5. smith 0.92.6: Springer Nature front matter. Route: inline (smith repo).
- [x] T8 S5. Block corrections, Results and back-matter headings, supplement. Route: delegated writer (parallel with T7, disjoint repos).
- [x] T9 S5. Contract recheck of changed blocks, verify, venue build and compile, judge round 6, style audit. Route: inline plus auditor agents.
- [x] T10 S6. Three text fixes, recheck, build, compile. Route: inline.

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
- L9 (2026-12-18), the user: "haz ahora la pasada de texto con esas correcciones"
- L10: T7-T9 done.
  - T7: smith 0.92.6 released (sn-jnl front matter); the venue abstract now starts "Magnetic skyrmions". Project upgraded to 0.92.6.
  - T8: writer substituted introduction.block-2, block-3, methods.m-observables, m-analysis, results.r-calibration, discussion.d-validity-range and d-implications. It also added the Results subheadings and the labelled back-matter headings, and wrote Fig. 1a/1b out in the supplement.
  - T8 corrections: the parent corrected the Cv ratio direction to reference/engine. The quartile reading was checked against the 108 rows of compare_fortran.txt.
  - T9 recheck: 7 blocks audited; 3 fires in block-2/block-3 got one correction batch. block-2 now clear. block-3 is PARTIAL with two new findings on the same bullets (no second correction allowed): mohylna2023 worded wider than its abstract (triangular-lattice antiferromagnet) and \cite{efron1979} mid-sentence.
  - Judge round 6: Major revision, minor concerns, all criteria limited. It flagged Table 1 overflowing the margin in both builds; fixed with left-aligned p-columns, no overfull hbox left, r-calibration re-audited clear.
  - Style 0.050 (clear), flow 0.402 (uneven).
  - Venue PDF 21 pages, canonical 21 pages, supplement 10, all 0 errors. verify exits 0.
  - Still owed: energy-slope definition (operator question), abstract at 203 words by whitespace count, nanodots2024 in the Discussion cited for size, reference locators (smith metadata), licences, Delta Q analysis, known-value case, convergence.
- L11 (2026-12-18), the user: "piedes resolver lo pendiente?"
- L12: T10 done.
  - introduction.block-3 is now judged: mohylna2023 is named with its own model, and efron1979 and jcgm2008 each end their own sentence.
  - The abstract renders at 197 words.
  - abs-background-objectives fired once on "as a phase transition requires" (a claim the body does not make); one correction, then judged.
  - The Discussion now cites nanodots2024 for the surface effect of small nanodots.
  - All 38 blocks judged; verify 0; venue PDF and canonical PDF 21 pages each, 0 errors, 0 overfull. Style 0.050, flow 0.402.
  - Blocked: the energy-slope definition (María; compare_fortran.py) and the reference locators (`bib build` needs the ingested PDFs).
- L13 (2026-12-18), the user: "podemos resoover lo de las referencias ?" then "sí, publica 0.92.7 y actualiza el proyecto". smith 0.92.7 released (volume, issue, pages; Crossref fallback). Workspace upgraded; `resolve --references --force` gave 25 of 28 cited keys with locators (the other 3: an arXiv preprint, the GUM, the papersmith entry). `bib build` refuses here with ENTRY_NOT_INGESTED: it must run where the ingested PDFs are (Maria), followed by `venue diff` and `venue build`.
- L14 (2026-12-18), the user: "mira los autores de https://www.sciencedirect.com/science/article/pii/S0264127526013912, los autores de este paper serian: maria isabel, Sebastian Mindiola-Garizado, smindiola@unal.edu.co, jorge montes, jose dario y andres marino. maria isabel, mindiola y andres marino comparten misma afiliacion. mira el paper de eficiencia energetica para la afiliacion actualizada de jorge mobtes y mira la del paper del link para la afiliacion de dario". The revealed author block is in title-and-keywords.title (substitute; audit clear). Affiliations: Jorge from Paper_EEIA (LIA-UNAL and Departamento de Informatica y Computacion); Dario from the local LaTeX source of the Materials & Design paper (ScienceDirect blocked the fetch; Crossref has no affiliations); the shared one in its Paper_EEIA wording. author-roles declaration now names Sebastian Mindiola-Garizado. Corresponding author kept as declared (Alvarez-Meza).
- L15 (2026-12-18), the user: "a dario busca tambien su afiliacion a la universidad de caldas y ponle las dos afiliaciones". Source: OpenAlex raw affiliation strings of the published Materials & Design paper (10.1016/j.matdes.2026.116816), Caldas first, then UAM; his ORCID record lists only UAM. Applied as affiliations 3 and 4; audit clear.
- L16 (2026-12-18), the user: "pon de corresponding author a maria isabel, quita los textos en negrita del abstract. pregunta: scientific reports exige metodos al final? tenemos limite de paginas". Corresponding author moved to Garcia-Quimbayo (title block via substitute, audit clear; author-roles declaration updated). The abstract body holds no bold; only the "Abstract" heading and the "Keywords:" label render bold (asked the user which).
- L17 (2026-12-18), the user: "ajusta la esteuctura de la inteoduccion como en ia aplicada cuando no hay related work, incluyendo parrafo de motivacion, luego problema, luego dos o tres de estado del arte, luego propuesta con items luego experimenros y resultados princiaples y luego parrafo de agenda". Done: contract sections/03-introduction.md moved to the no-Related-Work variant (2-3 state-of-the-art paragraphs, 7 or 8 paragraphs); block-3 rewritten as three paragraphs (F1-F4, joint gap), 4a/4b/5 reworded, block-6 roadmap written; contract audit, one correction (paragraph breaks, wan2025 scope), recheck clear, wan2025 first sentence undecidable (second-hand claim). verify 0; both PDFs 0 errors. Main text about 4,471 words.
- L18 (2026-12-18), the user: "hay unos numeros en bold en el abstract, ajustalos". Cause: sn-jnl sets the abstract under \boldmath. Fixed in smith branch fix/springer-abstract-unboldmath (not released).
- L19 (2026-12-18), the user: "aplica el recomendado tanto en paper completo base y en la version sicientific reports". Title shortened to "Topological charge across susceptibility maxima of a Dzyaloshinskii--Moriya nanodisk by Monte Carlo simulation" (13 words); audit clear; both PDFs 0 errors.
- L20 (2026-12-18), the user: "agrega la seccion de conclusiones con tu recomendacion, pon metodos antes de resultados y junta resultados y discusion". Done in the canonical paper: Conclusions section restored (concl-answers, concl-future), next steps moved from d-implications, Discussion trimmed, roadmap updated; audit 45 bullets clear; main text about 4,491 words. Venue order (Introduction, Methods, Results and discussion with Discussion as a subsection, Conclusions) needs smith feat/venue-section-level (level: subsection), tested in scratch; pending release 0.92.9.
- L21 (2026-12-18), the user: "ajusta este texto en un solo parrafo [...] y explora que subsecciones de metoods y results and discussion se pueden fusionar para disminuir la cantidad de subsecciones. evita subsecciones de un o dos parrafos, mejor ajusta y une con otra con conexions de texto apropiadas". Done: m-protocol closing paragraphs joined into one; Methods "Exploratory reference database" (1 paragraph) folded into the engine subsection after m-calibration; Results merged in pairs into three subsections (reference database and Fortran comparison; campaign and outcomes; uncertainty budgets and parameter sweeps), transitions added. Methods keeps its five subsections because introduction.block-4b names its contributions after them.
