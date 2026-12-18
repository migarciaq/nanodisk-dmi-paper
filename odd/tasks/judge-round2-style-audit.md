# Audit report: whole-manuscript style, flow and redundancy (`paper/main.tex`)

## did

### 1. Verdict

- **Style is clear.** `style_score` is 0.153. Cadence CV is 0.587 (mean 25.71 words, sd 15.09, 456 sentences), well above the 0.38 floor. The catalog found only 2 hits.
- **Flow needs revision.** `flow_score` is 0.554. Three families are maxed (openings 1.0, clauses 1.0, redundancy 1.0); templates are 0.02 and connectors 0.0.
- **Two causes drive the flow score:**
  - The Introduction (block-2, block-3) repeats Related Work sentence for sentence.
  - The main result, and the "edge charge is not an integer" premise, are restated across 4–8 blocks.
- **Only one block fails on its own:** `results.r-reference-states` (flow 0.55, 19 findings). The penalty comes mostly from repetition across blocks.

### 2. Redundancy

**R1. block-3 repeats Related Work verbatim (Jaccard 1.0):**
- *"In a confined element, however, a maximum of the susceptibility does not by itself establish a phase transition."* appears in `introduction.block-3` and `related-work.rw-finite-temperature`. `introduction.block-2` has it too: *"in a confined element, a maximum of the susceptibility does not by itself establish a phase transition"*.
- *"Monte Carlo of small thin plates attributes confinement to zero DMI on the boundary surfaces, which stabilizes skyrmions at low field~\cite{confinement2023}."* appears in block-3 and `rw-confined`.
- *"In Monte Carlo simulations of nanodots, the size of the dot changes which confined textures appear~\cite{nanodots2024}."* appears in block-3 and `rw-confined`. Variants of it are in `limitations.lim-reported`, `conclusions.concl-future` (*"the size of a nanodot changes which confined textures appear"*) and `discussion.d-validity-range` (*"the dot size alone can change which confined textures appear"*).
- *"Those simulations, however, fix the temperature at a single low value~\cite{nanodots2024}."* appears in block-3 and `rw-confined`.
- *"Critical temperatures … evaluated from the topological susceptibility~\cite{bottcher2018}"* appears in block-2, block-3 and `rw-topological-charge`.

**R2. "The edge charge is not an integer" is said 8 times:**
- block-2: *"since near the edge of a confined element the charge is not an integer"*
- block-3, three times: *"Moreover, near the edge of a confined element the topological charge is not an integer."*, *"Because the charge is not an integer near the edge"* and *"where it is not an integer"*
- `rw-confined`: *"Near the edge of a confined element, however, the topological charge is not an integer"*
- `rw-topological-charge`, three times in one block: *"Because the charge is not an integer near the edge"*, *"Under open boundaries, however, the charge near the edge of a confined element is not an integer."* and *"…near the edge of a confined element, where it is not an integer."*

**R3. The list of the three problems.** *"quantification of Monte Carlo estimates"* appears in 11 sentences: block-2, block-3 (×3), block-4a, block-4b (×2), `rw-gpu-uncertainty` (×2) and `rw-closing`.
- In block-4b, the first and the fourth bullet both end *"which resolves the uncertainty quantification of Monte Carlo estimates."*
- All three problem names are chain links in `/home/andresmarino/Documents/PaperNanodisk/paper/couplings.json`. Keep the exact term wherever the chain needs it, and cut only the extra repeats inside a block.

**R4. The same gap closes every Related Work subsection.** *"None of these studies resolved …"* plus *"a confined, layered disk followed across temperature"* ends `rw-finite-temperature`, `rw-confined`, `rw-topological-charge` and `rw-gpu-uncertainty`. `rw-closing` says it twice more.

**R5. The main result appears in up to five places:**
- *"123 were texture rearrangements and 13 were topological changes"*: abs-results, `r-observables`, `d-key-results`, `concl-answers`.
- *"$-1.34$ (95\,\% … $-1.67$ to $-0.99$) to $+0.56$ (0.21 to 0.91)"*: abs-results, `r-observables`, `d-key-results`.
- *"$0.05237 \pm 0.00077$ to $0.6189 \pm 0.0012$"*: `r-observables`, `d-key-results`, `concl-answers`.
- *"a susceptibility maximum alone does not mark a topological transition"*: abs-conclusions, block-5, `d-implications`.
- *"charge stayed constant across most maxima"*: block-5, `d-key-results`, `concl-answers`.
- Taken together, `d-key-results` and `concl-answers` are near-duplicate paragraphs.

**R6. Literature sentences in Results recur in Discussion (Jaccard 1.0):**
- *"Helical states have been observed in confined FeGe lamellae~\cite{birch2020}."* is in `r-reference-states` and `d-interpretation`; `rw-confined` has a variant.
- *"Confined geometries are known to host clusters containing multiple skyrmions~\cite{wan2025}."* is in `r-reference-states` and `d-interpretation`. `rw-confined` and `concl-future` have variants.

**R7. Methods repeat themselves:**
- *"The engine departs from that code in two respects"* (`m-design`) and *"The engine differs from the Fortran code in two respects"* (`m-protocol`). `lim-protocol-deviations` gives the same list as "three respects".
- The 3,380-sweep / 10,000 × 2,205 schedule equivalence is in both `m-design` and `m-protocol`.
- *"starts from its own random spin state with its own seed"* appears 4 times (`m-design` ×2, `m-replicates-grid`, `m-protocol`).
- *"disk of input radius 20.3 lattice units over five layers"* is in `m-design`, `m-model-definition` and `d-validity-range`.

### 3. Openings and clause density

**Openings, all in `r-reference-states`:**
- **Zero-field map paragraph:** 6 of 7 sentences open "At": *"At $K_{\mathrm{DM}}=0.05$ every disc…"*, *"At $K_{\mathrm{An1}}=0$…"*, *"At $K_{\mathrm{DM}}=0.10$…"*, *"At $K_{\mathrm{DM}}=0.15$ and 0.20…"*, *"At $K_{\mathrm{DM}}=0.45$ and 0.60…"*, *"At $K_{\mathrm{DM}}=0.80$ and 1.00…"*.
- **Field-map paragraph:** 5 of 6 open the same way, from *"At $K_{\mathrm{DM}}=0.33$"* to *"At $K_{\mathrm{DM}}=1.00$ it shows"*.
- **Repeated figure citation:** all 7 sentences of the first curves paragraph end *"(Fig.~\ref{fig:ref-curves-kan})"*, and all 5 of the next end *"(Fig.~\ref{fig:ref-curves-hex})"*.
- **Panel paragraph:** *"Panel (i) shows … Panel (j) shows … Panel (k) shows … Panel (l) shows"*. *"At the contour"* appears 3 times.

**Openings elsewhere:**
- `concl-future`: 4 of 6 sentences open "Because": *"Because every run used one disk"*, *"Because the number of sweeps per temperature…"*, *"Because most maxima of $\chi(T)$ were unresolved"*, *"Because the reference database rests on…"*.
- The Related Work subsections all open from one template: *"Finite-temperature Monte Carlo of chiral spin models answers the first specific problem"*, *"…answers the second specific problem"*, *"…is the second route to the same specific problem"*, *"…answers the third specific problem"*.
- *This/These* + noun: 10 openers, below the threshold, with no series.

**Clauses:**
- **", which" tails** (24 in total, 2.05 per 1000 words, below the 3.0 limit, but clustered):
  - All 4 bullets of block-4b end ", which resolves …". The first also has the evaluative tail *", which makes the replicate campaign affordable"*.
  - `r-reference-states`: *"the exchange, which favours collinear spins, and the DMI, which does not"* and *"polarized by the field, which overcomes the DMI"*.
- **Prose "where"** (14, 1.19 per 1000):
  - block-4b: *"within days where the earlier CPU Fortran code needed months"*. This is a contrast and wants *whereas*.
  - `d-implications`: *"a firm map of where the topology changes"* and *"where cooling ends in more than one state"*.
  - block-3: *"the setting where that ambiguity arises"*.
- **"because"** (13, 1.11 per 1000): stacked in `concl-future`, as above.

**Templates:**
- block-1: *"surface anisotropy also plays a key role in the magnetic properties of nanoparticles~\cite{batlle2022}"*.
- block-4a: *"To address these limitations"*.
- *"A DMI landscape"* in `rw-confined` is probably a term of the field, so likely a false positive.

**Plain reading:**
- block-1: *"the general need that motivates a thermodynamic characterization"* → "the reason we characterize these textures across temperature".
- `rw-closing`: *"the open front is a matter of scope rather than mechanism"* → "no reviewed study covered this setting; the gap is not a missing mechanism".
- `rw-gpu-uncertainty`: *"the family of GPU-accelerated atomistic simulation and statistical error answers the third specific problem"*. The subject is an abstraction.

### 4. Blocks to revise first

1. **`introduction.block-3`.** Cut the copied Related Work sentences (R1, R2). State each gap once, from its logical relation (*"Yet none follows the charge across temperature"*), and point to Section~\ref{sec:related-work}.
2. **`results.r-reference-states`.** Restructure the map paragraphs around the trend ("as $K_{\mathrm{DM}}$ grows, stripes multiply, then branch into labyrinths") and put the parameter values mid-sentence. Cite each figure once per paragraph. Move the literature comparisons (R6) out to `d-interpretation`.
3. **`related-work.rw-topological-charge`, plus the closers of its sibling subsections.** Keep one "not an integer" sentence. End each subsection on what its own studies leave out, such as *"fix the temperature at a single low value"*, and state the shared gap once, in `rw-closing` (R4). Replace the "answers the Nth specific problem" openers with what the family does.
4. **`introduction.block-4b`.** Turn the ", which resolves X" tails into main verbs (e.g. *"…computes the Berg–Lüscher charge on interior sites, so the charge is defined under open boundaries"*). Change *"where the earlier"* to *"whereas"*. Assign the uncertainty-quantification problem to one bullet only.
5. **`conclusions.concl-future`.** Lead each sentence with the next step and fold the limitation into it (*"Repeating the analysis on disks of other radii and layer numbers would test…"*). Drop the four opening "Because".
6. **The `discussion.d-key-results` / `conclusions.concl-answers` pair (R5).** Let one carry the numbers and the other the answer. Which copy keeps them is the operator's choice.
7. **`introduction.block-2`.** Remove the overlap with block-3 (*"Critical temperatures…"*, *"does not by itself establish a phase transition"*).
8. **`methods.m-design` vs `methods.m-protocol` (R7).** Give the engine departures and the schedule equivalence one home.

**F5 caveat.** I have not verified this against `humanize`'s code, but under the F5 contract as written, cutting a sentence that carries a `\cite`, a number or a `\ref` changes that block's invariant set. That likely means `F5_INVARIANT_VIOLATION`. So the cuts in R1, R2, R5, R6 and R7, and dropping repeated figure refs, are probably content edits for the `write`/`substitute` path, not prose-pass edits. Wording-only rewrites (openings, which/where/because, templates, plain reading) fit the prose pass.

**F5 verification: not evaluated.** No revised draft exists yet to compare against the current blocks.

## stoppedAt

- I read every prose block from `title` to `concl-future`.
- I did not read the back-matter blocks or the body of the `rw-synthesis` table; their per-block flow is clear or near zero.
- I did not run `humanize` or read the contracts beyond `couplings.json`, because I have no Bash.
- The sentence and paragraph indices in the JSON follow block ids in alphabetical order, not document order. I inferred this from the spans; for example, paragraph 13, sentences 25–28, is `concl-future`.

## state

- **Metrics source:** `/tmp/claude-1000/s/031532017135/scratchpad/ai_audit.json`. Values: `style_score` 0.153, CV 0.587, `flow_score` 0.554, family penalties {connectors 0.0, openings 1.0, clauses 1.0, redundancy 1.0, templates 0.02}, which_tail 2.05, where_prose 1.19, because 1.11 (all per 1000 words), 10 demonstrative openers. Per-block flow: `r-reference-states` 0.55, `introduction.block-4b` 0.278, `concl-future` 0.15 with 7 findings.
- **Manuscript audited:** `/home/andresmarino/Documents/PaperNanodisk/paper/main.tex`.
- **Digest mismatch:** `couplings.json` lists digests for `r-reference-states` (509cab…), `r-model-verification` (f8bd53…) and `rw-synthesis` (8a7608…). These differ from the current markers in `main.tex` (d577e4…, 28452618…, f02d88…).

## owed

- **Cuts that change invariants (R1, R2, R5, R6, R7):** these need a content redraft, not the prose pass, and someone must decide which copy to keep.
- **Digest mismatch:** whether `couplings.json` is stale for the three blocks above.
