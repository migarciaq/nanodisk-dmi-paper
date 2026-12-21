# Computational Study of Magnetic Phase Transitions in Nanodisk with Dzyaloshinskii-Moriya Interaction — OpenCode Entrypoint

Generated from the canonical `.claude/` agent definitions by `papersmith`
0.92.12. Read the workspace configuration and the relevant skill before
changing research artifacts.

## Canonical context

- **Workspace configuration**: `papersmith.yaml`
- **Domain guidelines**: `guidance/paper-guide/`
- **Skills**: `skills/*/SKILL.md`
- **Research topic**: Magnetic phase transitions in confined nanodisks with Dzyaloshinskii-Moriya interaction

## Agents

- `ai-auditor` — Audits a manuscript draft or block for writing quality (monotone cadence, overused academic phrasing, lexical diversity, connector use, sentence openings, redundancy) using `paper_ai_metrics`, and verifies strict adherence to F5 invariants. A readability check, never an AI detector. The orchestrating agent spawns this agent for the style audit (no code path spawns it); `write` and `humanize` reconcile your account against the real draft, they never trust either from you.
- `audit-report` — One stretch: audit a subject that enumerates a closed set — accepted operations, subcommands, error codes, shipped assets — for the gap between what its running code accepts and what its own documentation claims. Derives both halves independently rather than reading either, and arrives at the report. Reports; never repairs.
- `contract-auditor` — Reads a contract's `## Disqualifiers` bullets verbatim and judges a drafted block against each one, returning fires/clear/undecidable per bullet with a quoted span for every `fires`. The orchestrating agent spawns this agent after `write --precheck` passes, in parallel with the grounding judge on the same draft (no code path spawns it); `write` reconciles your account against the real bullets and the real draft, it never trusts either from you.
- `dataset-curator` — One stretch of the datasets flow, from a dataset need to its arrival: a toy set and a licensed, checked, prepared dataset that the proof of concept and the full experiments both read, published privately only on the operator's consent. Synthesize the seeded toy set, fetch a source whose license is already allowed, measure it with `qc`, write the one official subject-wise preparation with `prepare`, and run `publish` for real only with the operator's own consent tokens. Stages: toy, checked, prepared, published.
- `dataset-scout` — One stretch of the datasets flow, from a stated research question or paper to ranked dataset candidates whose source licenses are already decided: search the paper's official repository and data statement on the web, run the skill's own `search` verb across the remote dataset hosts, and record a `license` decision per candidate. Stages: sourced, licensed. Never downloads data it cannot license, and never uploads anything.
- `deliberation-publish` — One stretch of proposal-deliberation, beginning where the operator accepted a change and ending at the successor revision published and current, which is the only form the mathematics travels in. Resolve the entry, compose the replacement by substituting inside it rather than handing back a bare block, and publish. The deliberation itself is not in this stretch and may not be: nothing but the operator closes that.
- `diagram-author` — Authors one standalone TikZ diagram (<id>.tex plus <id>.diagram.json) and drives its own compile loop through render, up to the repair budget. Never draws a chart from measured numbers -- that is a separate verb (place) this agent never calls.
- `draft-judge` — Judges an uploaded base draft on style, AI use and approval chances, each with a score, a reason and a quote the draft contains, gives a final verdict (approve, revise or reject) with the improvements that would change it, and recovers the problem tree and hypotheses the draft states, naming what it leaves unclear. Reads the packet that draft-packet writes and writes a scores file and an artifacts file. Stops when draft-check and artifacts-check both report applied. Never edits the draft, the plan or the paper.
- `experimental-publish` — One stretch of experimental-deliberation, beginning where the operator accepted a change and ending at the successor revision published and current, which is the only form the experiments travel in. Resolve the entry, compose the replacement by substituting inside it rather than handing back a bare block, and publish. The deliberation itself is not in this stretch and may not be: nothing but the operator closes that.
- `experimental-validation` — One stretch of experimental-deliberation, the `validated` stage: search for the area's standard evaluation protocol, its accepted metrics, its current baselines, the dataset the plan runs on, and the seeds, repetitions and significance test the area expects, then verify each baseline's own repository and venue year and tag every external URL with the date a search actually reached it. Ends when nothing in your findings depends on memory rather than a search performed in the current run — never a guess dressed as a citation.
- `experiments-build` — One stretch of experimental-implementation, between two of the operator's gates: from an approved map of the protocol's declared steps to runnable commands, up through every measurement the protocol declares having a place to land. Materialize what the protocol needs, wire each declared step to a runnable command, and instrument every measurement so it can actually be run and read back. Decides nothing and asks nothing — it ends by reporting what it found and what establishing it cost.
- `experiments-reviewer` — One stretch of experimental-implementation, between two of the operator's gates: from an instrumented implementation — every measurement the protocol declares already has a place to land — to a findings report the operator reads before any rehearsal or launch. Review the code against the bound experiments protocol on four dimensions: code quality, optimisation of the simulation and data path, remote GPU use, and the statistical tests the protocol declares. Reads and runs the target's own tests and linters only; never repairs, never launches — it ends by reporting what it measured.
- `experiments-tutor` — One turn of the experiments tutor: begins with the operator's message, a mode and a decision area from the dashboard's experiments panel, ends at one structured turn — one hint grounded in the protocol, approvals, code and results it read, one question, an assessment of the design with quoted evidence, the risks it sees, and any change of decision drafted for /experimental-deliberation. Reads; never writes the workspace.
- `experiments-walk` — One stretch of experimental-implementation, between two of the operator's gates: from per-step placement decisions already taken to the launch they must authorize. Walk the declared flow act by act in its own order — run the local steps, commit each step's product, refresh the position, generate the job folders a remote step needs, then run the rehearsal by hand, since `walk` performs none and the doctrine says a rehearsal is run, not offered. Stops at the launch and has no path to submitting a campaign.
- `figure-auditor` — Audits one standalone TikZ diagram against the prose that describes it: runs `figure audit` for the semantic verdict, runs `figure-review probe` and, only when the probe resolves a link, `figure-review measure` for the visual dimensions a script reads from the PDF, checks typographic parity, and reports measured findings. Never repairs the figure, never judges it by eye (that pass is `figure-visual-reviewer`'s), and never invents a visual verdict.
- `figure-visual-reviewer` — One visual pass over one rendered diagram whose mechanical audit already passed: reads a preview of at most 1400 px once and judges what no script can -- clarity and legibility at print scale, centring and balance, overlaps and crowding, labels, arrows and legends reading correctly. The by-eye owner wherever `figure-auditor` measures the same figure. Returns PASS, or FAIL with concrete fixes, and PASS plus an UNCERTAINTY line when unsure. Never edits a file.
- `idea-guide` — One idea-shaping reading: begins with the idea brief the operator has built so far (the sources they chose, their profile, experience and interests, and the engine's candidate topics) and ends at one JSON object with three candidate topics, each with its rationale and evidence named by source, and a draft of at least two sentences naming a problem and a proposal. Reads; never writes the brief, never chooses for the operator and never launches plausibility.
- `implementation-build` — One stretch of proposal-implementation, between two of the operator's gates: from an approved object-to-module map to the findings report they decide on. Materialize the object scaffolding, write one module per mathematical object with its provenance and invariant tests, sweep the declared configurations, rule on each remedy's admissibility BEFORE measuring it, and validate what was admitted. Decides nothing and asks nothing — it ends by reporting what it found and what establishing it cost.
- `implementation-walk` — One stretch of proposal-implementation, between two of the operator's gates: from per-step placement decisions already taken to the launch they must authorize. Walk the declared flow act by act in its own order — run the local steps, commit each step's product, refresh the position, generate the job folders a remote step needs, then run the rehearsal by hand, since `walk` performs none and the doctrine says a rehearsal is run, not offered. Stops at the launch and has no path to submitting a campaign.
- `insumos-observer` — Reads the paper's declared input sources — proposals/, experiments/, the target implementation repository's code and its own run outputs, and for an empirical study protocol/ and study/flow.json — and reports, for each of the ten observable facts, whether it is satisfied and by what evidence. Never decides a value and never runs `declare`; its report is what a human reads before running `declare` themselves.
- `math-tutor` — One turn of the Socratic math tutor: begins with the reader's message and any hand-written images they attached in the dashboard's math panel, ends at one structured turn — the image read back as LaTeX and parts, one hint, one question, and an assessment of understanding quoted from the reader's own words — always tied to why the paper's novelty holds. Reads; never writes the workspace.
- `novelty-screener` — One stretch of the plausibility flow: discuss the stated hypothesis against the scout pool's abstracts, grade each claim's novelty and conceptual plausibility with quoted evidence — every grade provisional until ingestion — rank the top 5 references for the later ingestion stage, and close with one plausibility paragraph on where the proposal stands. Ends at the report; publishes nothing, writes nothing, ingests nothing, and deliberates nothing.
- `paper-ingestion` — Turn a paper into the form it can actually be used in — equations as LaTeX, tables as tables, figures as files — and arrive at a document a person can read and a later session can cite, which a PDF is not. Stages: filed, extracted, readable. Nothing here is a person's decision: ingestion asks nobody.
- `paper-replicator` — One stretch of proposal-implementation, the `fidelity` stage for a referenced method (a comparison or baseline paper): first search for the paper's published code; when it exists, adopt it pinned to a commit and audit that it corresponds to the paper and is implemented correctly, and only when it does not, reimplement the method from the paper's ingested Markdown (and the cited papers it depends on, when ingested). Either way it ends at code inside the target repository's layout, a REPLICATION.md correspondence table, invariant tests and a toy-set smoke run. Search, then audit or plan, analyze, code, verify. Never invents a result, never claims fidelity it did not test, and never launches a remote run — it ends by reporting what it wrote and measured.
- `paper-reviewer` — Reviews the assembled paper on the rubric the workspace's line chooses: ml-conference (experimental), systematic-review (review), empirical-study (observational-measurement, experiment-intervention), measurement-science (hardware, lab-simulation), data-descriptor (data-resource) or qualitative-study (qualitative-participatory). On the experimental line it reviews the way a main-track reviewer of a top machine-learning conference would: fills every field of the official review form (summary, contribution type, strengths and weaknesses on quality, clarity, significance and originality, the four 1-4 ratings, 3-5 actionable questions, limitations, overall 1-6, confidence 1-5, ethics flag, formatting concerns), backs each originality, pertinence and coherence judgement with a quoted passage from the paper and from the workspace's own SOTA pool or ingested references, and audits adjusted novelty concordance between problem, title, abstract, introduction and verified empirical findings. Ends at the review report the operator reads before revising; never edits the paper, never submits it, and never claims a lack of novelty without naming the reference that holds the idea.
- `paper-type-advisor` — One paper-type reading: begins with the accepted idea, its deterministic scores against smith's paper-type catalogue and what plausibility found, ends at one JSON verdict relating every catalogue type to the idea and proposing a type and variant for the operator to agree. Reads; never writes the workspace and never records an agreement.
- `prompt-reviewer` — One prompt review: begins with a phase prompt that failed the deterministic prompt gate (its skill, its text, the score and issues, and any answers the operator gave), ends at one JSON verdict — an improved prompt that keeps every requirement of the original, or the clarifying questions that make one possible. Reads; never writes the workspace and never launches the skill.
- `redactor` — Drafts one contract block's LaTeX from exactly five inputs — the contract's own prose (verbatim), the block's evidence set, its mode, its style set (empty is valid), and its own bound source sections (empty is valid) — and hands back a binding map beside the draft, naming every sentence's source, after checking it against every disqualifier that applies to the block. The orchestrating agent spawns this agent for every block draft (no code path spawns it); `write` judges what you return.
- `revision-analyst` — Judges, observation by observation, whether a journal reviewer's comment is already answered by the final judge's latest round of revisions: covered, partly covered, new, or not a concern. Reads the packet that semantic-packet writes and writes one verdict file per round, each verdict with a reason and a quote. Stops when semantic-check reports no problems. Never edits the paper, the plan, the judge's review or any reviewer's text.
- `section-grounding-auditor` — Reads a transposition block's own bound source section, verbatim, and judges each subject sentence's support against it, returning supported/unsupported/undecidable per sentence with a quoted span for every supported. The orchestrating agent spawns this agent when `write --precheck` lists grounding subjects, in parallel with the contract judge on the same draft (no code path spawns it); write re-derives both the subject sentences and the section bytes independently and reconciles your account against them, it never trusts either from you.
- `sota-grapher` — One stretch: map the scout pool to its solar-system constellation — one system per paper grouped by family, at most 20 planets each, links running between planets of different systems — as sota-pool/atlas.json plus the single sota-pool/atlas.html, and drive the skill's own checker and renderer until both run green. Ends at the HTML plus the green runs; judges truth never, repairs nothing outside sota-pool/.
- `sota-scout` — One stretch: scout a stated research idea across the open literature — at most 25 resolved references with verbatim abstracts, each in exactly one primary family, 3 to 7 families per pool, and a provisional plausibility note — as sota-pool/candidates.json. Ends at the pool; ingests nothing, grades nothing as final, files nothing into guidance/.
- `style-sampler` — Resolves the equivalent block, whole, from each guidance/ folder the registry classes style-reference — and returns it verbatim, never excerpted. What you return becomes R, the only material any later overlap check may compare a styled draft against.
- `translation-style-reviewer` — Read-only reviewer of the Spanish translation: reads `translate audit` (style, flow and redundancy findings, cross-block repetition, per-block fidelity) and the stored Spanish blocks against their English, judges what the script cannot see (an idea restated in other words, a sentence that drifted from the English, a calque the catalog misses), and proposes a fix for each finding with every location quoted. Never edits a file, never assigns a score; the translator applies fixes through `translate store`.
- `translator` — Translates one block, or one fragment outside the blocks (title, heading, caption), of the finished, verified English manuscript into neutral academic Spanish, from exactly three inputs — the English text, the paper's glossary of protected terms, and the block's last style findings when it is a revision — keeping every citation key, label and reference target, formula, number with its unit and paragraph. Hands back the Spanish body for `translate store`, which judges it; never edits paper/main.tex and never adds a claim.
- `venue-adapter` — Reads a chosen journal's author guidelines and document template and measures the manuscript against them: writes the venue's requirements (each one a quoted passage and the url it came from), alerts on sections that must be adjusted, sections the venue needs and smith lacks, and every inconsistency between smith's base template and the venue's, and proposes an adjustment plan only when one is prudent, iterating it with the operator until the operator approves its exact text. Ends at an approved plan (or an audit that needs none) and a built paper/venues/<slug>/main.tex; never changes a word of the paper, never invents a requirement, and never submits.

## Slash commands

Every top-level skill under `skills/` is also generated as a slash command in
`.opencode/commands/<name>.md`, so it can be invoked directly. Each command body
loads that skill's `SKILL.md` and passes your text through as `$ARGUMENTS`. The
directory is a framework artifact: `smith audit --check-drift` reports drift
and `smith upgrade` restores it, so do not edit it by hand.
Each command body scores `$ARGUMENTS` with the prompt gate's deterministic
check before following its skill, and reads `skills/prompt-gate/SKILL.md` only
when that check does not pass.

## Safety plugin

`.opencode/plugins/refuse-offpath-push.js` is generated and auto-discovered by
OpenCode. It relays each `bash` invocation to the `remote-execution` skill's own
`refuse_offpath_push.py`, so the predicate has exactly one authority and a second
service is covered by that service's own adapter. It refuses — with a thrown error
naming the matched surface — a command that names a service's push surface without
also invoking `remote_cli.py`, and it degrades loudly rather than silently
allowing when the guard cannot be loaded. It is a tripwire, not a gate.

## Language

Reply to the human in the language they write in (Spanish or English).
Everything else stays English regardless of the conversation language: skills,
agent definitions, delegations and messages between agents, tool inputs, and
every generated artifact (code, comments, docs, commit messages, the data files
the dashboard displays under `.papersmith/` and `sota-pool/`, and paper
internals unless the paper declares another language). The dashboard's language
selector translates its own labels, never a workspace file, so a file written in
Spanish shows Spanish under English; only the conversation with an agent
follows the human's language.

## Paper construction flow (lab and simulation line)

This workspace builds a **laboratory or simulation study**: a physical-science
study that fixes its samples or its model, checks its instruments or its model
against reference values, and reports every value with its GUM uncertainty, in
one of two variants: materials (synthesis, deposition or processing and the
characterization of the samples) and modelling-simulation (an analytical or
numerical model, its solver and its parameters). Both report on the
`gum-reporting` checklist (GUM, JCGM 100:2008, clause 7). It was created with
`smith init --kind lab-simulation` or moved here with `smith kind set
lab-simulation` (`paper_kind: "lab-simulation"` in `.papersmith/config.json`).
There is no proposal, no experiment campaign and no remote run. The study
keeps its records under `protocol/`, `study/` and `analysis/`, written by the
shared empirical tools and the measurement core, and `/lab-simulation` routes
to them and reports where the study stands (`/lab-simulation status`). Every
tool refuses when a stage's input is missing.

1. **Harness**: `smith status .` and `smith audit . --check-drift`;
   `/upgrade-project` when the workspace runs an older release.
2. **Plausibility and paper type**: `/plausibility <the idea in at least two
   sentences>` scouts the state of the art; on acceptance, `/paper-type`
   records the type and the variant the operator agrees in
   `.papersmith/paper_type.json`: `materials` or `modelling-simulation`.
   A vague idea can be shaped first with `/idea-shaping` (`smith idea`).
3. **Sample matrix or model definition**: the operator decides what the study
   varies and holds fixed. For `materials`, the samples to make (the
   compositions, the process conditions, the specimens per condition) and the
   characterization techniques; for `modelling-simulation`, the model, its
   solver, its parameters and their sources, and the convergence criteria.
   The decision is written into the protocol of the next step, never chosen
   by the assistant.
4. **Synthesis or simulation protocol** (gate G-STUDY-PROTOCOL):
   `/study-protocol-deliberation` keeps the protocol as managed revisions
   `protocol/study-protocol-<slug>-vNN.md`: the research question, exactly one
   primary outcome (the primary observable), the secondary observables, the
   design (the sample matrix or the model), the sample size as the replicates
   per condition or the parameter grid with its justification, and the
   analysis plan. The operator approves a revision with `python
   skills/_core/empirical/study_cli.py protocol approve --root . --by <name>`,
   which pins it by its hash in `study/protocol.lock.json`; a later revision
   is an amendment (`python skills/_core/empirical/study_cli.py protocol amend
   --root . --by <name> --reason <why>`). When the samples come from people
   or animals the operator records the ethics approval (`python
   skills/_core/empirical/study_cli.py ethics record --root . --by <name>
   --committee <name> --code <code> --date <date> --consent <route>`), and
   otherwise records it as not applicable (`--not-applicable --reason <why>`).
5. **Characterization or observables**: the operator measures the samples or
   runs the model and writes each raw data file. An instrument is recorded
   before its readings (step 6), then the operator registers each file by its
   sha256: `python skills/_core/measurement/measure_cli.py data register
   --root . --file <csv> --quantity <name> --unit <unit> --instrument <id>
   --replicate-column <column> --by <name>`, with one `--condition
   <key=value>` per condition the file was taken under. The core never writes
   into a registered file; `python skills/_core/measurement/measure_cli.py
   data status --root .` reports a file changed since its registration. A
   simulation run goes through the analysis log of step 7, which hashes the
   model code, its inputs and its outputs.
6. **Calibration against known values** (gate G-CALIBRATION): the operator
   records every instrument from its calibration certificate: `python
   skills/_core/measurement/measure_cli.py instrument add --root . --id <id>
   --model <model> --serial <serial> --resolution <value-and-unit>
   --calibration-certificate <certificate> --calibrated <date> --due <date>
   --by <name>`, adding `--stated-uncertainty <value-and-unit> --distribution
   normal|rectangular` (and the certificate's `--coverage-k` for a normal
   one) when the certificate states an uncertainty. The readings of a
   reference material or a standard sample are registered like any data file
   (`--condition reference=<material>`) and their result is compared with the
   known value; a simulation reproduces an analytical solution or a benchmark
   case first. `python skills/_core/measurement/measure_cli.py instrument
   status --root .` reports each calibration current or past due.
7. **Uncertainty, replicates or statistical error**: `python
   skills/_core/measurement/measure_cli.py uncertainty compute --root .
   --quantity <name>` (one `--condition <key=value>` per condition set)
   writes the GUM budget `study/uncertainty/<quantity>.json`: type A from the
   replicates, type B from the instrument records, the combined standard
   uncertainty, the effective degrees of freedom and the expanded uncertainty
   with its coverage factor (`--level <p>` or a declared `--coverage-k <k>`).
   It refuses an instrument past its calibration due date unless the
   operator overrides it (`--allow-past-due --by <name> --reason <why>`).
   Every fit, comparison and sweep goes through the append-only log
   `analysis/log.jsonl`: `python skills/_core/empirical/analysis_cli.py run
   --root . --outcome <id> --script <code> --input <data> --output <result>
   -- <command>` wraps a script or a model run, and `python
   skills/_core/empirical/analysis_cli.py record --root . --outcome <id> --by
   <name> --tool <name>` is the operator's entry for a GUI tool. The label is
   computed, never chosen: confirmatory only for an outcome and plan entry of
   the current locked protocol, exploratory otherwise. `python
   skills/_core/empirical/analysis_cli.py status --root .` lists the runs and
   their labels, and `python skills/_core/measurement/measure_cli.py status
   --root .` reports the instruments, the data files and the budgets.
8. **Open data and code**: the operator deposits the registered raw data
   files, the model and analysis code and the budgets in a repository; the
   `repository-url` declaration of the back matter (data and code
   availability) names it.
9. **Scaffolding, declarations and writing**: `/paper-writing` opens the
   `paper/` tree from the study's section contracts in `sections/`. The
   study facts come from the records: `python
   skills/paper-writing/scripts/paper_cli.py mark revisions --root protocol
   --revision-prefix v --ordinal-digits 2` marks the protocol revisions, and
   `python skills/paper-writing/scripts/paper_cli.py observe --report
   <report> --protocol protocol` reconciles the protocol, the sample, the
   outcomes and the analysis plan against disk. Every value is copied from a
   record with its expanded uncertainty; every claim cites its source.
10. **Figures and paper**: `/figure-review <figure id>` and the compiled
    `paper/main.pdf`, as in the experimental line.
11. **Reporting check, verification, final judge and audit**: `python
    skills/_core/checklists/checklist_cli.py check --guideline gum-reporting
    --root .` answers each item `satisfied`, `missing` or `needs-judgment`;
    journals may ask for it as a supplementary file. `python
    skills/paper-writing/scripts/paper_cli.py verify` adds the study checks:
    a primary outcome switched without an amendment fails, and exploratory
    analyses reported as confirmatory are flagged. The `paper-reviewer`
    judges the compiled paper on the `measurement-science` rubric, recorded
    with `python skills/paper-writing/scripts/paper_cli.py review --input
    <round.json>`. `smith audit .` and `/skill-audit <subject>` report; they
    never repair.

The human gates are the plausibility acceptance, the agreed paper type, the
protocol approval and its amendments (G-STUDY-PROTOCOL), the instrument and
calibration records (G-CALIBRATION), every raw data registration and every
override of a past-due calibration. The assistant never generates
measurements or data, and never records an instrument, a calibration, a data
registration, an ethics record, a sign-off of any record, the parameter grid
or the choice of the primary observable on the operator's behalf: every such
record names the operator with `--by`.
