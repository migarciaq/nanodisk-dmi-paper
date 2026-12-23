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
            "quote": "Block 3 carries the whole state of the art, because this paper has no Related Work section"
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
            "quote": "Block 3 carries the whole state of the art, because this paper has no Related Work section"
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

**Extent** 750–1380 words · 7 or 8 paragraphs
**Does not carry** equations, figures, or tables
**Carries** 18–41 distinct references, concentrated in blocks 1 to 3

Adapted from the experimental line's introduction contract to a modelling-simulation
study: the AI context of paragraph 2 becomes the context of atomistic Monte Carlo
simulation, the dataset becomes the system the protocol simulates, and the proposal's
components are the components the methods section defines and names.

## Global structural rule

Six argumentative functions, in fixed order, distributed across seven canonical paragraphs.
Function and paragraph are not the same unit: the state-of-the-art function takes two
or three paragraphs, every other function takes one.

1. why the topic matters
2. which concrete problems must be solved
3. existing studies solve them only in part
4. a study whose contributions answer those problems
5. how each promised property is evaluated
6. how the rest of the article is organized

### Canonical seven-paragraph structure

The introduction has seven paragraphs, or eight when the state of the art takes three.
The block extents below are written to fit it, and no block adds a paragraph of its own.

1. **Paragraph 1 (General context)** — `block-1`, 145–200 words: the physical domain and the motivating phenomenon.
2. **Paragraph 2 (Simulation context and problem statement)** — `block-2`, 130–220 words: how atomistic spin models and Monte Carlo simulation are used for this phenomenon, ending with two or three sentences that declare the technical problem and its causes, in continuous running text (no bullet items, no bold highlights, no numbered questions).
3. **Paragraph 3 (State of the art, first families)** — `block-3`, 130–300 words.
4. **Paragraph 4, and optionally 5 (State of the art, remaining families and joint gap)** — `block-3`, 130–300 words each. The two or three state-of-the-art paragraphs together present the three families of the settled chain; the last one closes on the joint gap.
5. **Paragraph 5 (Study and contributions)** — `block-4a` + `block-4b`, 120–180 words: the presentation of the study ending in a colon, followed by its contributions in 3 to 4 short items. The list continues the paragraph.
6. **Paragraph 6 (Evaluation, results and impact)** — `block-5`, 65–135 words.
7. **Paragraph 7 (Roadmap)** — `block-6`, 32–42 words, in the fixed roadmap formula.

## Settled chain for this paper

Approved by the operator. The property carries the same name through every link: the
problem in block 2, the family limitation in block 3, the contribution
in block 4b, the component of the methods section, and the instrument in block 5.

| Specific problem | State-of-the-art family | Contribution | Evaluation instrument |
|---|---|---|---|
| P1 — edge and confinement effects across the joint parameter space: how the Dzyaloshinskii–Moriya interaction (DMI), the cubic anisotropy and the field together set the textures of a confined, layered disk | F1 — chiral textures in confined nanodots, by micromagnetic or Monte Carlo simulation, mostly at a fixed temperature and with uniaxial anisotropy | C1 — Model and study design: a five-layer disk with open boundaries swept over two grids, DMI against cubic anisotropy at zero field and DMI against field, each point cooled from 20 K to 0.1 K | maps of the final textures over the two grids |
| P2 — finite-size thermodynamic signatures: in a finite system a maximum of the susceptibility does not by itself establish a phase transition | F2 — finite-temperature Monte Carlo of spin models with DMI, in bulk or planar lattices with periodic boundaries | C2 — Observables: the global maximum of the susceptibility and its largest value below 8 K, the magnetization against temperature and its final value | the magnetization and susceptibility curves and the thermal evolution of the patterns |
| P3 — texture identification: under open boundaries the topological charge is not an integer, so a texture must be named by explicit criteria | F3 — diagnosis and classification of chiral textures (topological charge, phase maps) | C3 — Texture classification and analysis: written visual criteria that assign each final state to one of five classes | the class assigned to each final state, in the reference panels and the maps |

The general problem that names the paradigm is how the competition among exchange,
DMI, cubic anisotropy and field sets the chiral textures of a confined, layered nanodisk
and its thermal response, characterized by atomistic Monte Carlo simulation. The disk has
open boundaries, not periodic ones. The requirements an adequate study must satisfy,
stated at the end of block 2 and measured in block 5, are: a joint sweep of the
interactions, a reading of the thermal response that does not take each maximum as a
transition, and a classification by explicit criteria.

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
| `introduction.block-4a` — the presenting prose | `introduction.block-2` — the purpose clause mirrors its specific problems |
| `introduction.block-4a` — the presenting prose | `introduction.block-4b` — the announced count |
| `introduction.block-4a` — the presenting prose | `methods.m-design` — the methods section that defines and names each component |
| `introduction.block-4b` — the list of contributions | `methods.m-design` — the components as the methods section names them |

### Structural decisions

- Block 3 carries the whole state of the art, because this paper has no Related Work section. Its families
  are the three of the settled chain, F1 to F3, in that order.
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

Two or three paragraphs, 130–300 words each, 260–600 in total. Per family: which problem
it addresses → its representative methods walked in progression → its main strength →
what it left unresolved, the limitation that motivates the contribution. This paper has
no Related Work section (it was folded into this block for the Scientific Reports
adaptation), so these paragraphs carry the whole state of the art. Each paragraph, and
each family within a paragraph, opens from the limitation of the previous one, and that
chaining is explicit in the opening sentence. The closing is the joint gap, and the conjunction is what makes it a gap: existing studies resolve the problems separately and not simultaneously, and so do not jointly satisfy the requirements of block 2.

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
- [block: block-3] Block 3 in other than two or three paragraphs, or outside 260–600 words.
- [block: block-3] Block 3 families differing in number or order from the three families of the settled chain.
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
- An introduction deviating from the canonical sequence of seven paragraphs, or eight when the state of the art takes three.
- [block: block-1, block-2, block-3] A claim wider than what its source measured, or a source older than five years cited alone for the present state of a field.
