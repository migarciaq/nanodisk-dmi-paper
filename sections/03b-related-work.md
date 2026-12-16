---
{
  "section": "related-work",
  "position": 3,
  "mode": {
    "value": "argument",
    "source": {
      "file": "sections/03b-related-work.md",
      "quote": "Related work places the study among the families of existing work and says what each family leaves open for a confined, layered disk at finite temperature."
    }
  },
  "blocks": [
    {
      "id": "rw-context",
      "requires_facts": [],
      "requires_declarations": [],
      "citations": "discovery"
    },
    {
      "id": "rw-confined",
      "requires_facts": [],
      "requires_declarations": [],
      "citations": "discovery",
      "after": [
        {
          "target": "related-work.rw-context",
          "source": {
            "file": "sections/03b-related-work.md",
            "quote": "The confined-textures family covers chiral textures stabilized by confinement in nanodots and nanostructures."
          }
        }
      ]
    },
    {
      "id": "rw-finite-temperature",
      "requires_facts": [],
      "requires_declarations": [],
      "citations": "discovery",
      "after": [
        {
          "target": "related-work.rw-confined",
          "source": {
            "file": "sections/03b-related-work.md",
            "quote": "The finite-temperature family covers Monte Carlo studies of spin models with Dzyaloshinskii-Moriya interaction and their thermodynamic signatures."
          }
        }
      ]
    },
    {
      "id": "rw-topological-charge",
      "requires_facts": [],
      "requires_declarations": [],
      "citations": "discovery",
      "after": [
        {
          "target": "related-work.rw-finite-temperature",
          "source": {
            "file": "sections/03b-related-work.md",
            "quote": "The topological-charge family covers the use of the topological charge as a diagnostic of textures and transitions."
          }
        }
      ]
    },
    {
      "id": "rw-cubic-anisotropy",
      "requires_facts": [],
      "requires_declarations": [],
      "citations": "discovery",
      "after": [
        {
          "target": "related-work.rw-topological-charge",
          "source": {
            "file": "sections/03b-related-work.md",
            "quote": "The cubic-anisotropy family covers helical and skyrmion textures under cubic anisotropy."
          }
        }
      ]
    }
  ]
}
---
# Related Work (lab and simulation line)

Related work places the study among the families of existing work and says what each family leaves open for a confined, layered disk at finite temperature.

**Extent** 600–800 words · 4 or 5 paragraphs, no subheadings, no table

## Block `rw-context`

The context paragraph frames the families of related work around the question of the study. One short paragraph naming the four families that follow and the axis that joins them: chiral textures, how temperature and confinement select them, and how they are told apart. It may cite, but it states no result of this study.

## Block `rw-confined`

The confined-textures family covers chiral textures stabilized by confinement in nanodots and nanostructures. For each work: the system, the method (Monte Carlo, micromagnetics, experiment), what it found, and what it leaves open for a confined, layered disk at finite temperature.

## Block `rw-finite-temperature`

The finite-temperature family covers Monte Carlo studies of spin models with Dzyaloshinskii-Moriya interaction and their thermodynamic signatures. For each work: the lattice or system, the sampling method, the thermodynamic quantity it followed (specific heat, susceptibility, entropy, melting), and what it leaves open for a confined element.

## Block `rw-topological-charge`

The topological-charge family covers the use of the topological charge as a diagnostic of textures and transitions. For each work: how the charge or the related topological numbers were computed, across which control parameter, and what that leaves open about temperature maxima of a thermodynamic response.

## Block `rw-cubic-anisotropy`

The cubic-anisotropy family covers helical and skyrmion textures under cubic anisotropy. For each work: the material or model, the anisotropy considered, the textures found, and what it leaves open for an anisotropy restricted to the interior sites of a confined disk.

## LIA house style

No paper of this line has been measured yet: the rules below carry the group's writing rules from the experimental and observational lines to a laboratory or simulation study, and the extent at the top of this contract stays the target. They read the records the line keeps: the locked protocol revision `protocol/study-protocol-<slug>-vNN.md` and `study/protocol.lock.json`, the instrument records `study/instruments.json`, the raw data registrations `study/measurements.json`, the uncertainty budgets `study/uncertainty/<quantity>.json` and the analysis log `analysis/log.jsonl`.

**Measured size.** None yet; the extent above follows the group's method papers, whose introductions run four to six paragraphs.

**Human boundaries (every section of this line).**

- **No generated data.** The assistant never generates measurements or data: every measured value, simulated output, uncertainty and estimate in the paper comes from the operator's records (the raw data files registered in `study/measurements.json`, the budgets under `study/uncertainty/`, the outputs the analysis log hashes, the runs of the operator's model code among them), never from a value typed by hand, a run the operator did not plan, or a simulation presented as a measurement. A value without a record is left out and reported as missing.
- **Human decisions.** The decisions on the sample matrix or the model, the parameter grid, the instruments and their calibration, data collection and the choice of the primary observable stay human: the paper reports the locked protocol and the operator's records and never proposes, changes or completes any of them.

**Writing (every section of this line).**

- **Sentences average 18–27 words.** One claim and its qualifier per sentence.
- **One voice.** First person plural for what the study did (*we deposited*, *we measured*, *we simulated*), past tense for every step that was run, present tense for what the results show.
- **Citations are numeric, in square brackets, and close the claim they support** (`[4]`, `[7,9]`, `[12–15]`). A citation is never the grammatical subject of a sentence.
- **A value carries its uncertainty.** Every measured or computed value is written with its expanded uncertainty, its coverage factor and its unit; the uncertainty keeps at most two significant digits and the value is rounded to the same decimal place.
- **A simulation is not a measurement.** A simulated value is called simulated or computed, never measured, and a model output is compared with a measurement only through both uncertainties.
- **Transitions come from the relation between claims.** A stock connector (*In addition*, *Furthermore*, *Additionally*, *Moreover*) is the exception: never the same one twice within five sentences.
- **No promotional adjectives.** *Revolutionary*, *transformative*, *pivotal*, *comprehensive*, *crucial*, *novel* say nothing a reader can check; state what the data show instead.
- **A table has at least three columns and three rows.** A two-column or two-row table is a grid with nothing to cross: values across conditions become a plot with error bars, and one or two values go in the sentence. The plot is drawn by a script from the study's records, its provenance recorded with `paper_cli.py figure provenance`, and placed with `paper_cli.py place`.
- **Every number comes from a record.** Values and uncertainties from `study/uncertainty/<quantity>.json`, instrument data from `study/instruments.json`, fits and sweeps from the outputs of the analysis log, planned values (replicates, parameter grid, observables, analysis plan) from the locked protocol revision, never recounted or retyped by hand.


## Disqualifiers

- A claim about another work without a citation that holds it.
- A result of this study reported in related work: results belong to the results section.
- A comparison of another work with the values of this study: comparisons belong to the discussion.
- A family with no cited work, or a work cited without the system and method it used.
- A work presented again with the same content that the introduction already gives it.
- A citation used as the subject of a sentence.
- A gap stated as a lack (*few studies have examined*) without naming the works that leave it open.

## Sources

- The ingested papers under `guidance/` and the resolved abstracts of the state-of-the-art pool, each quoted verbatim in its evidence record.

## Inputs

### External inputs

None: every block reads the ingested papers and the resolved abstracts of the pool.

### Internal chain

| Block | Depends on |
|---|---|
| `related-work.rw-confined` — The confined-textures family covers chiral textures stabilized by confinement in nanodots and nanostructures. | `related-work.rw-context` |
| `related-work.rw-finite-temperature` — The finite-temperature family covers Monte Carlo studies of spin models with Dzyaloshinskii-Moriya interaction and their thermodynamic signatures. | `related-work.rw-confined` |
| `related-work.rw-topological-charge` — The topological-charge family covers the use of the topological charge as a diagnostic of textures and transitions. | `related-work.rw-finite-temperature` |
| `related-work.rw-cubic-anisotropy` — The cubic-anisotropy family covers helical and skyrmion textures under cubic anisotropy. | `related-work.rw-topological-charge` |
