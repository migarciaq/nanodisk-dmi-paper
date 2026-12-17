---
{
  "section": "introduction",
  "position": 3,
  "mode": {
    "value": "argument",
    "source": {
      "file": "sections/03-introduction.md",
      "quote": "Six argumentative functions, in fixed order, distributed across seven canonical paragraphs"
    }
  },
  "blocks": [
    {
      "id": "block-1",
      "requires_facts": [
        {
          "value": "protocol",
          "source": {
            "file": "sections/03-introduction.md",
            "quote": "Anchor the context in the system the protocol simulates, not in the simulation method"
          }
        }
      ],
      "requires_declarations": [],
      "citations": "discovery"
    },
    {
      "id": "block-2",
      "requires_facts": [
        {
          "value": "contributions",
          "source": {
            "file": "sections/03-introduction.md",
            "quote": "this block is derived from the contributions, read backwards"
          }
        }
      ],
      "requires_declarations": [],
      "citations": "discovery",
      "produces_facts": [
        {
          "value": "problem-statement",
          "source": {
            "file": "sections/03-introduction.md",
            "quote": "Turn the general need into a concrete technical problem, and decompose it into the specific problems the study resolves"
          }
        }
      ],
      "after": [
        {
          "target": "introduction.block-4b",
          "source": {
            "file": "sections/03-introduction.md",
            "quote": "this block is derived from the contributions, read backwards"
          }
        }
      ]
    },
    {
      "id": "block-3",
      "requires_facts": [
        {
          "value": "problem-statement",
          "source": {
            "file": "sections/03-introduction.md",
            "quote": "Block 3 summarizes the Related Work section, which is written first"
          }
        }
      ],
      "requires_declarations": [],
      "citations": "discovery",
      "produces_facts": [
        {
          "value": "gap",
          "source": {
            "file": "sections/03-introduction.md",
            "quote": "The closing is the joint gap, and the conjunction is what makes it a gap"
          }
        }
      ],
      "after": [
        {
          "target": "introduction.block-2",
          "source": {
            "file": "sections/03-introduction.md",
            "quote": "Block 3 summarizes the Related Work section, which is written first"
          }
        },
        {
          "target": "related-work.rw-closing",
          "source": {
            "file": "sections/03-introduction.md",
            "quote": "Block 3 summarizes the Related Work section, which is written first"
          }
        }
      ]
    },
    {
      "id": "block-4a",
      "requires_facts": [
        {
          "value": "contributions",
          "source": {
            "file": "sections/03-introduction.md",
            "quote": "the core idea comes from the methods section, where each component is defined and named"
          }
        }
      ],
      "requires_declarations": [],
      "citations": "resolution",
      "after": [
        {
          "target": "introduction.block-2",
          "source": {
            "file": "sections/03-introduction.md",
            "quote": "the presentation and the purpose clause come from block 2, mirroring its specific problems in the same order"
          }
        },
        {
          "target": "introduction.block-4b",
          "source": {
            "file": "sections/03-introduction.md",
            "quote": "the announcement of the count comes from `introduction.block-4b`"
          }
        },
        {
          "target": "methods.m-design",
          "source": {
            "file": "sections/03-introduction.md",
            "quote": "the core idea comes from the methods section, where each component is defined and named"
          }
        }
      ]
    },
    {
      "id": "block-4b",
      "requires_facts": [
        {
          "value": "protocol",
          "source": {
            "file": "sections/03-introduction.md",
            "quote": "The contributions are read from the locked protocol and the methods section that implements it"
          }
        },
        {
          "value": "outcomes",
          "source": {
            "file": "sections/03-introduction.md",
            "quote": "The contributions are read from the locked protocol and the methods section that implements it"
          }
        }
      ],
      "requires_declarations": [],
      "citations": "none",
      "produces_facts": [
        {
          "value": "contributions",
          "source": {
            "file": "sections/03-introduction.md",
            "quote": "The contributions are read from the locked protocol and the methods section that implements it"
          }
        }
      ],
      "after": [
        {
          "target": "methods.m-design",
          "source": {
            "file": "sections/03-introduction.md",
            "quote": "The contributions are read from the locked protocol and the methods section that implements it"
          }
        }
      ]
    },
    {
      "id": "block-5",
      "requires_facts": [
        {
          "value": "analysis-plan",
          "source": {
            "file": "sections/03-introduction.md",
            "quote": "The evaluation is read from the analysis plan and the outcomes of the locked protocol"
          }
        },
        {
          "value": "outcomes",
          "source": {
            "file": "sections/03-introduction.md",
            "quote": "The evaluation is read from the analysis plan and the outcomes of the locked protocol"
          }
        }
      ],
      "requires_declarations": [],
      "citations": "none"
    },
    {
      "id": "block-6",
      "requires_facts": [
        {
          "value": "skeleton",
          "source": {
            "file": "sections/03-introduction.md",
            "quote": "The section skeleton of the manuscript"
          }
        }
      ],
      "requires_declarations": [],
      "citations": "none"
    }
  ]
}
---
# Introduction (lab and simulation line)

**Extent** 750–1380 words · 7 paragraphs
**Does not carry** equations, figures, or tables
**Carries** 18–41 distinct references, concentrated in blocks 1 to 3

Adapted from the experimental line's introduction contract to a modelling-simulation
study: the AI context of paragraph 2 becomes the context of atomistic Monte Carlo
simulation, the dataset becomes the system the protocol simulates, and the proposal's
components are the components the methods section defines and names.

## Global structural rule

Six argumentative functions, in fixed order, distributed across seven canonical paragraphs.
Function and paragraph are not the same unit: the state-of-the-art function takes two
paragraphs (3 and 4), every other function takes one.

1. why the topic matters
2. which concrete problems must be solved
3. existing studies solve them only in part
4. a study whose contributions answer those problems
5. how each promised property is evaluated
6. how the rest of the article is organized

### Canonical seven-paragraph structure

The introduction has exactly seven paragraphs. The block extents below are written to
fit it, and no block adds a paragraph of its own.

1. **Paragraph 1 (General context)** — `block-1`, 145–200 words: the physical domain and the motivating phenomenon.
2. **Paragraph 2 (Simulation context and problem statement)** — `block-2`, 130–220 words: how atomistic spin models and Monte Carlo simulation are used for this phenomenon, ending with two or three sentences that declare the technical problem and its causes, in continuous running text (no bullet items, no bold highlights, no numbered questions).
3. **Paragraph 3 (State of the art, first families)** — `block-3`, 130–300 words.
4. **Paragraph 4 (State of the art, remaining families and joint gap)** — `block-3`, 130–300 words. Paragraphs 3 and 4 together present the four families of the settled chain.
5. **Paragraph 5 (Study and contributions)** — `block-4a` + `block-4b`, 120–180 words: the presentation of the study ending in a colon, followed by its contributions in 3 to 4 short items. The list continues the paragraph.
6. **Paragraph 6 (Evaluation, results and impact)** — `block-5`, 65–135 words.
7. **Paragraph 7 (Roadmap)** — `block-6`, 32–42 words, in the fixed roadmap formula.

## Settled chain for this paper

Approved by the operator. The property carries the same name through every link: the
problem in block 2, the family limitation in block 3 and Related Work, the contribution
in block 4b, the component of the methods section, and the instrument in block 5.

| Specific problem | State-of-the-art family | Contribution | Evaluation instrument |
|---|---|---|---|
| P1 — finite-size thermodynamic signatures: in a confined element a maximum of the susceptibility does not by itself establish a phase transition | F1 — finite-temperature Monte Carlo of spin models with Dzyaloshinskii–Moriya interaction, bulk or planar | C1 — prespecified classification of the susceptibility maxima, fixed in the protocol before any run | the change of the interior topological charge across each maximum, over the parameter grid |
| P2 — topological charge under open boundaries: near the edge of a confined element the charge is not an integer | F2 — chiral textures in confined nanodots, including anisotropy; F3 — the topological charge as a diagnostic | C2 — interior topological charge, the Berg–Lüscher charge restricted to sites at most R − 3 from the axis and averaged over layers and runs | number and temperatures of the maxima; textures of the exploratory reference database as a complementary analysis |
| P3 — uncertainty quantification of Monte Carlo estimates | F4 — GPU-accelerated atomistic spin simulation and statistical error | C3 — GUM uncertainty budget with bootstrap resampling; C4 — GPU-accelerated Monte Carlo engine that makes the replicate campaign affordable | expanded uncertainty of every reported value |

The general problem that names the paradigm is the finite-temperature thermodynamic
characterization of chiral textures in confined, layered nanomagnets by atomistic Monte
Carlo simulation. The requirements an adequate study must satisfy, stated at the end of
block 2 and measured in block 5, are: a topological criterion for each maximum, a charge
defined away from the open boundary, and a quantified uncertainty from enough replicates.

## Inputs per block

### External inputs

| Input | Unblocks |
|---|---|
| The locked protocol — the simulated system, its parameters and its outcomes | 1, 4b |
| The analysis plan and outcomes of the locked protocol | 5 |
| The section skeleton of the manuscript | 6 |

### Internal chain

| Block | Depends on |
|---|---|
| `introduction.block-2` — the general problem and the specific ones | `introduction.block-4b` — each contribution is read backwards as the deficiency it resolves |
| `introduction.block-3` — state of the art and gap | `introduction.block-2` — the problem statement, decomposed there |
| `introduction.block-3` — state of the art and gap | `related-work.rw-closing` — the written Related Work section that block 3 summarizes |
| `introduction.block-4a` — the presenting prose | `introduction.block-2` — the purpose clause mirrors its specific problems |
| `introduction.block-4a` — the presenting prose | `introduction.block-4b` — the announced count |
| `introduction.block-4a` — the presenting prose | `methods.m-design` — the methods section that defines and names each component |
| `introduction.block-4b` — the list of contributions | `methods.m-design` — the components as the methods section names them |

### Structural decisions

- Block 3 summarizes the Related Work section, which is written first. Its families
  are the Related Work subsections, in the same order.
- `block-4a` and `block-4b` share paragraph 5 and are separate ids because they are
  drafted from different inputs: the presentation and the purpose clause come from block 2, mirroring its specific problems in the same order; the core idea comes from the methods section, where each component is defined and named; the announcement of the count comes from `introduction.block-4b`.
- The contributions are read from the locked protocol and the methods section that implements it.
  Their names are the names of the methods subsections; when the methods section does
  not yet carry those subsections, it is restructured, never this list.
- The evaluation is read from the analysis plan and the outcomes of the locked protocol.

### The loop that must be closed by hand

The results rule. When a result contradicts the effect a contribution promised, the
text is corrected to match the result. On completing 4b, walk the chain backwards and
verify that every stated problem still has an answer and that no contribution is left
without a problem motivating it.

## Block 1 — Contextualization

Domain → phenomenon of interest → relevance → general need, in one paragraph of
145–200 words. Anchor the context in the system the protocol simulates, not in the simulation method: chiral magnetic textures in confined, layered nanomagnets, their technological stakes, and why their stability at finite temperature matters. Do not name the study, its engine or any parameter value here.

## Block 2 — Problem statement

Simulation context, then general problem → specific 1 → specific 2 → specific 3 →
requirements. One paragraph, 130–220 words, continuous prose. Name the problems with
the field's own terminology (finite-size effects, topological charge, uncertainty
quantification), because those names are the search keys block 3 uses. Each specific
problem corresponds to a contribution of the study, which is why this block is derived from the contributions, read backwards. Close on the requirements an adequate study must satisfy, in the words block 5 will use. Turn the general need into a concrete technical problem, and decompose it into the specific problems the study resolves.

## Block 3 — State of the art and gap

Always two paragraphs, 130–300 words each, 260–600 in total. Per family: which problem
it addresses → its primary methods → its main strength → the limitation that motivates
the contribution. Because a Related Work section exists, the two paragraphs summarize
it: variants and alternative strategies are not named here. Each family opens from the
limitation of the previous one. The closing is the joint gap, and the conjunction is what makes it a gap: existing studies resolve the problems separately and not simultaneously, and so do not jointly satisfy the requirements of block 2. This gap and the Related Work closing state one claim at two depths and must agree.

## Block 4 — Study and contributions (`block-4a`, `block-4b`)

One paragraph, 120–180 words. 4a: the presentation with the purpose clause mirroring
the problems of block 2, introduced by the paper's single hinge (*To address these
limitations, this work …*, used once in the whole introduction); one sentence with the
core idea, without symbols; the announcement of the count, ending in a colon. 4a may
carry one citation, for the prior work the study extends. 4b: 3 to 4 items, each opening
with the component's name in plain text followed by a colon, and one sentence saying
what it does and which stated problem it resolves. The achieved effect comes from the
results. No concession inside an item.

## Block 5 — Evaluation

One paragraph, 65–135 words: the simulated scenario → the parameter grid and replicates
→ the comparisons made → the criteria → the complementary analyses → the general
evidence → the potential impact. Every property declared in block 4 has its instrument
here, under the same name. Close in evidence, not in values: no figure, percentage or
number. No citation.

## Block 6 — Organization of the article

One paragraph, 32–42 words, in the fixed formula: `The remainder of this paper is
organized as follows: Section [N] [verb] the [content]. … Finally, Section [N] [verb]
the concluding remarks.` One clause per section, in order; the verb varies; no new
argument.

## LIA house style

Sentences average 21–27 words. One voice for the whole paper. Transitions come from the
relation between claims; a stock connector is the exception, never the same one twice
within five sentences. Present and present perfect for the field. Novelty is stated by
contrast, not by priority. Citations close the sentence they support and are never its
subject.

## Cross-cutting conventions

- One citation every one or two sentences in blocks 1 to 3; none from block 4 onward,
  except 4a's citation of the prior work the study extends.
- Every assertion about the field carries a citation; assertions about this study carry none.
- Expand acronyms on first appearance.
- State the count before enumerating.
- No equations, figures, or tables.

## Disqualifiers

- An equation, a figure, or a table.
- [block: block-1] A context written about the simulation method instead of the physical system the protocol simulates.
- More than one paragraph of contextualization.
- A specific problem answered by neither a contribution nor an analysis in the evaluation.
- A problem named in private vocabulary instead of the accepted terminology of the field.
- [block: block-2] Block 2 without its closing statement of requirements.
- [block: block-2] Bullet items, lists, bold text highlighting, or numbered questions in block 2.
- [block: block-3] A paragraph of block 3 that does not end in a limitation.
- [block: block-3] Block 3 without a joint-gap closing, or with a gap stated as a sum of separate limitations.
- [block: block-3] Block 3 in other than two paragraphs, or outside 260–600 words.
- [block: block-3] A variant or alternative strategy named in block 3: those belong to the Related Work section.
- [block: block-3] Block 3 families differing in number or order from the Related Work subsections.
- This section's gap and the Related Work section's closing gap disagreeing.
- A panorama paragraph added to the introduction.
- [block: block-4a, block-4b] The count announced in 4a not matching the number of items in 4b.
- [block: block-4a, block-4b] Block 4 presenting fewer than 3 or more than 4 contribution items.
- [block: block-4b] The list in 4b differing in count, order, or naming from the components of the methods section.
- [block: block-2, block-4a, block-4b] A contribution motivated by no problem in block 2.
- [block: block-4a, block-4b, block-5] A property declared in block 4 with no evaluation named in block 5.
- [block: block-2, block-4a, block-4b, block-5] A property named differently in blocks 2, 4 and 5.
- A contribution item that opens in bold or as a description label.
- [block: block-4a, block-4b] A contribution stated with a concession about its result.
- [block: block-5] A figure, percentage, or value in block 5.
- [block: block-5] Block 5 omitting the comparisons, the criteria, or the potential impact.
- [block: block-4a, block-4b, block-5, block-6] A citation anywhere from block 4 onward, other than 4a's citation of the prior work the study extends.
- A citation placed anywhere but at the end of the sentence it supports.
- A citation used as a noun phrase.
- Block 6 missing, or naming sections that do not exist, or repeating one.
- An introduction deviating from the canonical seven-paragraph sequence.
- [block: block-1, block-2, block-3] A claim wider than what its source measured, or a source older than five years cited alone for the present state of a field.
