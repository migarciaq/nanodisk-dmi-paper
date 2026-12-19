# Adjustment plan: scientific-reports (revision 3; revision 2 replaced the plan approved 2026-12-11)

Audit basis: audit.json from the `venue diff` run on 2026-12-18 after the revised requirements (Methods after Discussion, no Conclusions entry) were stored. It holds 46 findings: 1 blocker, 35 major, 10 minor.
Measured: abstract_words 217, title_words 20, keywords 6, figures 8, tables 6, references 41.
main_text_words 10679 includes Methods. By the venue rule ("not including Abstract, Methods, References and figure legends") the main text is about 7,600 words, counted by hand per section.
The plan approved on 2026-12-11 was judged against a manuscript of 2,466 words with no abstract. It no longer applies.

Operator choice, 2026-12-18: adapt the current text now, before the round-4 data items. The numbers stay as the records give them today, so a second pass follows when the new analyses arrive.

## Revision 3 (2026-12-18): structure

Operator request, 2026-12-18: "agrega la seccion de conclusiones con tu recomendacion, pon metodos antes de resultados y junta resultados y discusion".
Basis: "For the main body of the text, there are no specific requirements. You can organise it in a way that best suits your research." (https://www.nature.com/srep/author-instructions/submission-guidelines); 17 of 19 Scientific Reports articles of 2026 checked carry a Conclusion(s) section.

- BUILD order: Introduction, Methods, Results and discussion (Discussion nested as a subsection, `level: subsection`, papersmith 0.92.9), Conclusions, declarations, References. This replaces item B.1.
- WRITE: conclusions.concl-answers and conclusions.concl-future written; the next steps of discussion.d-implications moved into concl-future; the Discussion trimmed so the main text stays at most 4,500 words. This replaces the folding of the conclusions blocks in item B.4.
- PRODUCTION: `\section{Conclusions}\label{sec:conclusions}` restored in paper/main.tex. This reverses that heading's removal in item B.6.

Labels:
- WRITE: a text change applied one block at a time through `substitute`, then the contract recheck (`recheck --audit`) of every changed block.
- BUILD: applied by `venue build`.
- PRODUCTION: an edit outside the blocks (heading lines, the supplement, figure files).
- OPERATOR: a fact only the authors can give.

The canonical paper itself takes the Scientific Reports structure ("descarta la plantilla"). The work is on a branch, so `git` can restore the smith-template version.

## A. Abstract at most 200 words [over-limit:abstract_words] [over-limit:abstract_words:contract]
WRITE in the four abstract blocks:
- Cut to at most 200 words by the audit's counter. The contract's 200-300 range then holds only at exactly 200; the venue maximum wins.
- Keep one unstructured paragraph with no citations and no figures [missing-extra:abstract-unstructured] [missing-extra:abstract-no-references] [missing-extra:checklist-abstract-no-citations].
- Replace "Most susceptibility maxima came with no change of the interior charge" with the calibrated wording of round 4: no change of the interior charge detectable under the decision rule.
- Write the abstract last.

## B. Main text at most 4,500 words, in the venue's order [over-limit:main_text_words] [over-limit:main_text_words:contract] [out-of-order:section-order] [extra-section:related-work] [extra-section:limitations] [extra-section:conclusions]

| Venue section | Blocks | Now (about) | Target |
|---|---|---|---|
| Introduction, with Related Work folded in | introduction.*, related-work.* | 2,525 | at most 1,000 |
| Results | results.* | 2,777 | at most 1,950 |
| Discussion, with Limitations and Conclusions folded in, no subheadings | discussion.*, limitations.*, conclusions.* | 1,898 | at most 1,100 |
| Back matter | back-matter.* | 425 | at most 300 |
| Counted total | | about 7,600 | at most 4,350 |
| Methods (not counted, no limit) | methods.* | 2,629 | receives the detail moved out of Results |

1. **Order.** BUILD places Introduction, Results, Discussion, Methods, back matter, References.
2. **Related Work into the Introduction.** WRITE.
   - introduction.block-3 becomes the state of the art: one load-bearing comparison per family, with its citations.
   - introduction.block-6, the roadmap, is emptied, because it names sections that no longer exist.
   - The related-work blocks are emptied.
   - The synthesis table moves to the supplement.
   - Citations that only Related Work carried stay when block-3 keeps the claim. Every key that leaves the paper is listed in the feature log.
3. **Results at most 1,950.** WRITE.
   - r-reference-states at most 250: a summary with fig:ref-maps. The panel-by-panel reading moves to a Supplementary Note.
   - r-calibration at most 350; r-model-verification at most 250; r-observables at most 600 (the primary outcome, cut least); r-uncertainty-budgets at most 200; r-parameter-sweeps at most 300.
   - Detail that is cut goes to Methods or the supplement, never removed from the record.
4. **Discussion at most 1,100, no subheadings.** WRITE.
   - d-key-results and concl-answers become one opening paragraph.
   - d-validity-range and lim-reported merge; lim-protocol-deviations is folded in briefly.
   - d-implications and concl-future merge.
   - The limitations and conclusions blocks are emptied.
5. **Methods.** WRITE. Receives the LLM-use statement, the software versions with URLs, and what ± means.
6. **Heading lines.** PRODUCTION. Remove `\section{Related Work}` with its four `\subsection` lines, `\section{Limitations}` and `\section{Conclusions}` from paper/main.tex. Every `\ref` to them is repointed in the blocks.

## C. Display items: 14 to 8 [missing-extra:no-appendices] [missing-extra:supplementary-separate-file]
Rule: "Display items are limited to 8 (figures and/or tables)."
- Kept in the main text: fig:delta-q-map, fig:chi-maxima, fig:m0-dmi, fig:m0-branches, fig:ref-maps, tab:grid, tab:calibration, and tab:budget-m0 merged with tab:budget-tk into one table. That makes 5 figures and 3 tables.
- Moved to the supplement (PRODUCTION in paper/supplementary/supplementary.tex): fig:ref-states, fig:ref-curves-kan, fig:ref-curves-hex, tab:rw-synthesis, tab:borderline.
- Every `\ref` to a moved item becomes "Supplementary Fig. Sn" or "Supplementary Table Sn" (WRITE).

## D. Declarations [missing-extra:llm-use-in-methods] [missing-extra:checklist-data-availability-section] [missing-extra:checklist-competing-interests-heading] [missing-extra:checklist-author-contributions-after-references]
- The LLM use is also stated in methods.m-design, as the venue requires. The back-matter declaration stays.
- Data Availability and Competing interests keep their blocks; BUILD places them before the References.
- Author contributions and figure legends after the references [missing-extra:checklist-legends-after-references]: the template's layout is accepted for the initial submission.

## E. Remaining items
- WRITE: say once in Methods, and in each legend or table note that carries ±, that ± is the GUM expanded uncertainty U with its k at the 95 % level [missing-extra:plus-minus-meaning]. Add the name, version and URL of the software [missing-extra:software-version]. Add the test name, n, comparisons and the multiplicity statement [missing-extra:statistical-reporting] [missing-extra:multiple-comparisons]. Give P values only where the analysis record holds them [missing-extra:exact-p-values]. Add n and the interval or U to each kept legend [missing-extra:figure-legend-statistics] [missing-extra:tables-statistics-legend]. Use bold a, b panel labels in the captions [missing-extra:figure-panel-labels].
- BUILD: [class-mismatch:document-class] (sn-jnl), [reference-style-mismatch:reference-style] (sn-nature), [missing-extra:checklist-numbered-references]; compile and read the log [missing-extra:latex-compiles-clean]; measure the pages [undecidable:pages].
- OPERATOR, still pending; the build proceeds without them:
  - the author block with affiliations, city and country, and the corresponding author [missing-extra:title-page] [missing-extra:affiliations-city-country];
  - the cover letter [missing-extra:cover-letter];
  - the data and code licences;
  - the papersmith version to declare.
- Title: it stays at 20 words, the venue maximum [undecidable:extent:title-and-keywords].
- Already satisfied, kept as they are: [missing-extra:no-footnotes], [missing-extra:significant-needs-p], [missing-extra:equation-references], [missing-extra:no-graphical-abstract], [missing-extra:no-schemes], [missing-extra:tables-no-colour], [missing-extra:checklist-tables-editable], [missing-extra:table-max-size], [missing-extra:figure-legend-length], [missing-extra:figure-lettering] (checked in the build's figure_print), [missing-extra:line-page-numbers] (optional; not added).

## F. Order of work
1. Approve this exact text.
2. Apply B2-B6, C, D and E block by block, then A.
3. Recheck every changed block; `verify`; `venue diff`.
4. `venue build`, compile, count pages and display items.
5. Final judge round 5 and the style audit; commit and push.
