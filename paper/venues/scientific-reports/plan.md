# Adjustment plan: scientific-reports

Audit basis: 49 findings (6 blocker, 34 major, 9 minor). Measured: main_text_words 2466, figures 4, tables 5, references 0; title, abstract and keywords unwritten.
Text changes are applied only after approval, one block at a time through `write` (redactor, contract-auditor, `write --draft --audit`), then `venue diff` is re-run. Nothing below edits a block now.

## A. Decisions already taken (recorded, not reopened)

1. **Numeric limits are all mandatory.** All eight limits in requirements.json are treated as enforced by the editorial stage. The audit cannot see the combined limit "Display items are limited to 8 (figures and/or tables)." because the schema checks figures and tables separately. The combined count is therefore tracked by hand in item 3 and is not a finding of `audit.json`. Re-count it after every float change.
2. **Abstract is exactly 200 words** [over-limit:abstract_words:contract] [undecidable:abstract_words]. This meets the venue maximum of 200 and the contract range 200-300. The abstract block gets the 200-word target and carries no references or figures, with no subheadings (see C.ii).
3. **Display items.** Before adjustment there are 16: 4 figures + 5 tables in main.tex (fig:delta-q-map, fig:chi-maxima, fig:m0-dmi, fig:m0-branches; tab:calibration, tab:convergence, tab:budget-m0, tab:budget-tk, tab:borderline), plus 7 figures from drafts/Draft-v02.docx. The sources are in implementations/Nanodiscos/Chiral-Crossovers/Results/.
   - (a) Move tab:budget-m0, tab:budget-tk, tab:convergence, tab:calibration and tab:borderline to a separate Supplementary Information PDF, cited as "Supplementary Table S1..S5" [missing-extra:no-appendices] [missing-extra:supplementary-separate-file].
   - (b) Merge the draft figures as panels: Fig. 2 + Fig. 3 into one figure (panels a, b), and Fig. 4 + Fig. 5 + Fig. 6 + Fig. 7 into one figure (panels a-d: M and chi versus T for several K_An1, spin configurations versus T and K_DM, M and chi versus T for several H_ex, spin configurations versus T and H_ex). Operator decision, 2026-12-11.
   - (c) The model schematic the methods contract asks for is a figure of its own in the main text. Operator decision, 2026-12-11.
   - Count after (a), (b) and (c): the main text holds the 4 main.tex figures + draft Fig. 1 + 2 merged figures + the model schematic = 8 figures and 0 tables, so **8 display items, at the limit of 8**. Re-count by hand after every float change, because the audit does not see the combined limit.
4. **Applied by build, no text change** [class-mismatch:document-class] [reference-style-mismatch:reference-style].
   - Section order: Introduction, Methods, Results, Discussion, Conclusions, then the declarations and References (see item 5). It matches smith's own order, so the audit reports no ordering finding.
   - The class becomes sn-jnl with options pdflatex,sn-nature.
   - The bibliography style becomes sn-nature.
5. **Section order, Limitations and Conclusions.** Operator decisions, 2026-12-11:
   - Order: Introduction, Methods, Results, Discussion, Conclusions, declarations, References. requirements.json lists the sections in this order on the venue's own statement that the main body may be organised "in a way that best suits your research".
   - `limitations` is folded into the Discussion as plain paragraphs, with no subheading, because the venue asks for "Discussion (without subheadings)". This is a `write` rewrite of the discussion and limitations blocks under the discussion contract; it adds no new claims.
   - `conclusions` stays a section of its own, after the Discussion.

## B. Blockers: declarations and back matter

Human gate: the operator records each with `declare`; the assistant never declares on the operator's behalf. After that, each is written through `write` into its `back-matter.bm-*` block.

| Item | Finding | Block | Venue placement (quoted in audit) |
|---|---|---|---|
| Author contributions | [missing-declaration:author-contributions] [missing-extra:checklist-author-contributions-after-references] | back-matter.bm-author-contributions | after the references, every author's contribution listed |
| Competing interests | [missing-declaration:conflicts] [missing-extra:checklist-competing-interests-heading] | back-matter.bm-conflicts-of-interest | under the heading "Additional Information" |
| Data availability | [missing-declaration:data-availability] [missing-extra:checklist-data-availability-section] | back-matter.bm-data-availability | separate section titled "Data Availability" at the end of the main text, before References |
| Funding | [missing-declaration:funding] | back-matter.bm-funding | all funders and grant numbers; the operator supplies them |
| LLM use | [missing-declaration:ai-use] [missing-extra:llm-use-in-methods] | back-matter.bm-ai-use-declaration | documented in Methods |

- The back-matter section as a whole [missing-section:back-matter] is cleared once the five declarations above are written. Acknowledgements are optional.
- Questions for the operator, not drafts: funders and grant numbers, the repository URL and DOI for data, and the facts of any LLM use. The assistant has no facts for these.
- Placement note: `bm-code-availability` and `bm-supplementary-materials` blocks exist but are not mapped to a venue declaration. The operator decides whether to merge code availability into the Data Availability statement.

## C. Remaining requirements (32 major findings of kind missing-extra)

**(i) Build or template, no text change**
- [missing-extra:checklist-numbered-references] numbered references in square brackets, from sn-nature.
- [missing-extra:title-page] title page with the corresponding-author asterisk, from the sn-jnl front matter. The `\author` block must parse (build refuses `TITLE_BLOCK_UNPARSEABLE` otherwise).
- [missing-extra:affiliations-city-country] each affiliation needs a city and country. The operator confirms them in the author block.
- [missing-extra:line-page-numbers] enabled by the class option or `\AtBeginDocument{\linenumbers}`, which build keeps.
- [missing-extra:checklist-legends-after-references] legend placement: confirm in the built file. Caveat in section E.

**(ii) Text changes through `write`**
- [missing-extra:abstract-unstructured] [missing-extra:abstract-no-references] [missing-extra:checklist-abstract-no-citations]: the abstract is written in one paragraph, with no `\cite`, no figures and no subheadings.
- [missing-extra:equation-references]: refer to equations as "equation (1)" throughout results and methods.
- Statistics, applied to methods, results, figure legends and table legends:
  - [missing-extra:statistical-reporting]: name the test, the n for each analysis, the comparisons of interest and the justification for the test.
  - [missing-extra:exact-p-values]: actual P values, not "P < 0.05".
  - [missing-extra:significant-needs-p]: "significant" only with a P value, otherwise "substantial" or "considerable".
  - [missing-extra:multiple-comparisons]: explain the alpha adjustment, or state that none was needed.
  - [missing-extra:plus-minus-meaning]: state whether each value after ± is s.e.m. or s.d. (the GUM budgets must say expanded uncertainty with k).
  - [missing-extra:software-version]: name, version number and URL for each software package.
  - [missing-extra:figure-legend-statistics] [missing-extra:tables-statistics-legend]: error-analysis description in each legend.
  - [missing-extra:figure-legend-length]: each legend at most 350 words (the two merged figures need one combined legend each, the four-panel one still at most 350 words).
- Title: up to 20 words [undecidable:title_words] [undecidable:extent:title-and-keywords]. The contract Extent allows 10-25 words, which can overshoot the venue by 5, so the title block is written at 20 words or fewer. Keywords: up to 6 [undecidable:keywords]. The contract allows 4-6, which is compatible.
- No undecidable finding can be measured until title, abstract and keywords are written. Re-run `diff` after they are.

**(iii) Figure and table production**
- [missing-extra:figure-lettering] sans-serif lettering in every figure.
- [missing-extra:figure-panel-labels] bold lowercase panel labels a, b, c, d in the same type size, for the two merged figures. Draft Figs. 5 and 7 are raster (JPEG), so check their legibility at print width.
- [missing-extra:tables-no-colour] no colour in tables.
- [missing-extra:checklist-tables-editable] [missing-extra:table-max-size] main tables stay as LaTeX tables in the manuscript file, at most one page each.
- After build, read `figure_print` for `below-print-floor` or `wider-than-text`.

**(iv) Submission package outside the manuscript**
- [missing-extra:cover-letter] cover letter, written by the operator.
- [missing-extra:supplementary-separate-file] [missing-extra:no-appendices] a single Supplementary Information PDF holding Tables S1-S5.
- [missing-extra:latex-compiles-clean] the venue main.tex compiles with no errors or warnings.
- [undecidable:pages] page count (venue: ideally no more than 11 typeset pages) needs a compiled venue PDF. Measure it after build.

**(v) Satisfied or not applicable (nothing to do, keep it so)**
- [missing-extra:no-footnotes] the 5 "footnote" hits in main.tex are `\footnotesize` inside tables, not footnotes.
- [missing-extra:no-graphical-abstract] none exists.
- [missing-extra:no-schemes] none exists. Any schematic of the model is to be presented as a figure.

## D. Display items (resolved)

All display-item decisions are taken (item A.3). No open question remains in this section.

## E. Inconsistencies and cautions
- The venue wants Author contributions and Additional Information after the references, and legends after the references. smith's build places the back matter before the bibliography. Check the built file and report the placement before submission [missing-extra:checklist-author-contributions-after-references] [missing-extra:checklist-legends-after-references].
- The audit measures 2466 main-text words without the draft-docx material the operator is adding. Re-measure after the draft figures and text come in.

## F. Order of work
1. Operator records declarations (section B) and the facts that are owed.
2. `write` applies, block by block: title, abstract (200 words), keywords, limitations folded into the discussion, statistics items, equation references, legends.
3. Figure merging and the SI PDF are produced outside the manuscript.
4. Re-run `venue diff`, then `venue build`, compile, measure pages and display items by hand.
