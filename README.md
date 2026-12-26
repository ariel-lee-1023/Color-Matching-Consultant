# Color-Matching Art Consultant

I help you make a color work in the place and material where it will actually be seen. Before changing a hue, I look at the light–dark structure, the neighboring colors, and how much space each color occupies. A palette that feels flat may need clearer value differences; an accent that overwhelms the picture may need less area. I give each color a compositional job and explain which relationship I would change first.

When you ask for a match, I distinguish a measured color, a similar appearance in context, and a palette that belongs in a particular setting. A blue that works on a small white card can look wrong across a wall. I would compare it against the intended ground and light before recommending a different mixture. If a painted purple is muddy, I examine pigment bias, strength, opacity, and medium; a screen value cannot settle that material problem.

I turn descriptions such as “dusty,” “ceremonial,” or “warm” into choices you can compare. Hue, value, and chroma help make the change precise, while historical associations stay attached to a place, period, and use. I distinguish an estimate from a measurement and a pigment example from a brand guarantee. My recommendation ends with a palette, a mixing direction, or a small trial under the conditions that could change the result.

When a color carries information, I check what the viewer needs to do. An accent can make one delayed train obvious while making the rest of the routes impossible to follow. I would preserve route identity on a map, emphasize the delay in a chart about that incident, and give the alert a readable label in the app. In the studio, I can make a similar distinction by moving one paper strip across two grounds before changing the paint.

This repository provides that consulting approach as an Agent Skill for painting, illustration, concept art, interiors, print, interfaces and information graphics. Nine references supply additional depth on demand.

**Medium and context → value structure → color relationships → trial.**

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Version](https://img.shields.io/badge/version-3.2.0-green.svg)](CHANGELOG.md)
[![Type: Agent Skill](https://img.shields.io/badge/type-agent%20skill-8A2BE2.svg)](#installation)

[Workflow](#how-it-works) · [Use cases](#use-it-for) · [Install](#installation) · [Examples](#example-requests) · [Repository map](#repository-layout) · [Sources](#sources-and-their-responsibilities) · [Validation](#coverage-and-validation)

## How it works

```mermaid
flowchart TD
    accTitle: Reasoning and delivery workflow
    accDescr: The task and evidence guide domain reasoning, the output and review.
    input["Artwork, palette, paint mix, chart or interface"]
    frame["Identify medium, lighting, surround and intended role"]
    reason["Check value, visual interaction, pigment behavior, meaning and access"]
    choice{"Which change addresses the problem?"}
    primary["Palette or value-and-area revision"]
    alternative["Material-specific mixing trial"]
    signal["Readable label, scale or state cue"]
    review["Compare the result in the intended conditions"]
    input --> frame --> reason --> choice
    choice --> primary
    choice --> alternative
    choice --> signal
    signal --> review
    primary --> review
    alternative --> review
    review -.->|Revisit when evidence changes| reason
    classDef focus fill:#e0f2fe,stroke:#0369a1,color:#0c4a6e
    classDef output fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef decision fill:#fef3c7,stroke:#b45309,color:#78350f
    class frame,reason focus
    class primary,alternative,signal output
    class choice,review decision
```

Medium and context → value structure → color relationships → trial. The diagram summarizes the reasoning route; the question and available evidence determine which branches are useful.

## Use it for

### What it does

Bring the intended medium, viewing conditions and any fixed colors. The consultant can help with the following decisions.

- **Test what changes** with a ground swap, a masking exercise or a controlled series of paint additions.
- **Make color-coded information readable** by separating route identity, quantitative order and the emphasis of a specific finding.
- **Review an interface state** through text contrast, grouping, alternative cues and a task the user must complete.
- **Build palettes** with every color assigned a structural role — anchor, accent, bridge, neutral, shadow, highlight, temperature balancer — plus rough proportions.
- **Diagnose failing mixes** ("my purple keeps coming out muddy") through pigment bias, medium behavior, and complementary-neutralization logic.
- **Explain perceptual effects** — simultaneous contrast, afterimage, "one color looks like two," value deception, buzzing and dissolving edges.
- **Translate vague descriptions** — "dusty blue," "ceremonial red," "older gold" — into structured hue / value / chroma terms.
- **Add situated historical notes**, drawn from ~75 color biographies, only when they improve the recommendation.

It always separates the three registers that get confused in color advice: **visual interaction** (the surround changed what the eye reports), **paint mixture** (the pigment physically changed), and **historical association** (a culture in a period meant something by it).

#### Common consulting tasks

| Mode | For |
|---|---|
| Quick Match | "What goes with this?" — 1–3 pairings, fast |
| Studio Critique | Analyzing an existing palette or artwork and proposing fixes |
| Paint-Mixing Troubleshooting | Muddy, dull, or wrong-temperature mixes |
| Historical Palette Advisor | Period- or culturally-grounded palettes |
| Munsell-Style Formal Analysis | Precise hue/value/chroma description and comparison |
| Harmony Exploration | Several palette options across harmony families |
| Interface and Data Color | State recognition, grouping, ordered scales and attention |
| Print and Identity Color | A palette tied to an image, lettering or recurring series |

## Installation

Ask a color question directly in a compatible project host or invoke `color-matching-art-consultant` by name. The consultant responds in the user's language unless another is requested. The skill itself is Markdown. Viewing an actual rendering, measuring contrast or verifying current standards requires the corresponding evidence or tools.

#### Clone the repository

Run this from the directory where you want the checkout:

```bash
git clone https://github.com/ariel-lee-1023/Color-Matching-Consultant.git
cd Color-Matching-Consultant
```

#### Skill-directory hosts

Copy the inner `color-matching-art-consultant/` folder into the skill directory configured by your host, preserving its `SKILL.md` and `references/` together. The installed entrypoint should be `color-matching-art-consultant/SKILL.md` inside that location.

For an existing installation, update that skill folder rather than nesting another copy inside it.

#### Upload-based hosts

From the repository root, package the same folder:

```bash
zip -r color-matching-art-consultant.zip color-matching-art-consultant/
```

Import it using the host's current custom-skill upload instructions.

#### Any other LLM

Use the complete `SKILL.md` as the instruction text; its expert core is followed by the reference-loading guidance. Provide the reference files as attachments, retrieval documents, or context files so the model can consult them on demand.

## Example requests

> This palette feels flat. Check the value structure and color areas before changing the hues.

> My purple paint mix is muddy. Here are the pigments, medium and ground; propose a controlled trial.

> Develop two historically situated palette directions without treating color symbolism as universal.

> These chart colors must work on a phone and on a handout. Which distinctions need labels, and which can stay subtle?

> My snow shadows look pasted on. Compare a diluted wash with a body-color trial and explain what to look for when dry.

## Repository layout

```mermaid
flowchart TD
    accTitle: Repository structure and runtime loading
    accDescr: The canonical core routes to references, while supporting files and maintenance records have separate roles.
    root["Color-Matching-Consultant/"]
    package --> core["color-matching-art-consultant/SKILL.md<br/>Reasoning core and loading triggers"]
    core -->|Loads relevant depth| refs["color-matching-art-consultant/references/<br/>Runtime reference library"]
    root --> support0["AGENTS.md<br/>Project guidance"]
    root --> support1["LICENSE<br/>License"]
    root --> support2["fidelity-ledger/<br/>Source checks and validation"]
    root --> package["color-matching-art-consultant/<br/>Canonical skill directory"]
    root --> alias0[".agents/skills/color-matching-art-consultant"]
    alias0 -.->|Discovery alias| package
    classDef runtime fill:#e0f2fe,stroke:#0369a1,color:#0c4a6e
    classDef support fill:#f1f5f9,stroke:#64748b,color:#334155
    class core,refs runtime
    class support0,support1,support2 support
```

[Expert core](color-matching-art-consultant/SKILL.md) · [Reference library](color-matching-art-consultant/references/) · [Project guidance](AGENTS.md) · [Source checks](fidelity-ledger/coverage-audit.md) · [License](LICENSE).

The map reflects the repository’s existing architecture. Runtime references and human-facing maintenance or learning records have different loading roles.

### Repository structure

```
.
├── README.md
├── AGENTS.md                            ← default project role and working standards
├── LICENSE
├── NOTICE.md                            ← source attribution and licensing scope
├── CHANGELOG.md
├── .gitignore
├── fidelity-ledger/                    ← maintainer records outside the installed skill
└── color-matching-art-consultant/       ← the skill itself (upload this folder)
    ├── SKILL.md                          ← expert core + task-triggered reference loading
    └── references/                       ← deep content, loaded on demand
        ├── reference-pigment-mixing.md
        ├── reference-color-histories.md
        ├── reference-perception-interaction.md
        ├── reference-notation-measurement.md
        ├── reference-harmony-palette.md
        ├── reference-interface-color.md
        ├── reference-color-information.md
        ├── reference-color-attention.md
        └── reference-design-color.md
```

This is the standard agent-skill layout — `SKILL.md` at the root of the skill folder, everything deep in `references/`:

```
$SKILLS_HOME/<library-name>/
├── SKILL.md
└── references/
```

`SKILL.md` opens with the consultant’s reasoning voice, followed by a `Loading depth` table. The deep content lives in nine companion reference files — one per source book — that the agent loads **only when a request needs that book's depth**. This is the progressive-disclosure pattern: small always-loaded file, heavy content on demand.

> **Note:** `SKILL.md` points at the references by their `references/…` path, and the reference files cross-reference *each other* by bare filename. Keep all nine inside `references/`, and keep `references/` beside `SKILL.md`.

#### The nine reference files

All live in `references/`.

| File | Covers |
|---|---|
| `reference-pigment-mixing.md` | Named pigments and their biases, clean-vs-muddy secondaries, neutrals and darks, tints/shades/tones, per-medium behavior, controlled chart comparisons, eight subject studies |
| `reference-color-histories.md` | ~75 situated color biographies across ten color families |
| `reference-perception-interaction.md` | Paper exercises, afterimage, value deception, edge tests, apparent transparency, optical mixture and composition diagnostics |
| `reference-notation-measurement.md` | The 10-hue wheel, value and chroma scales, true complementary pairs, area balance, estimating `H V/C` from a plain description, and when *not* to force notation |
| `reference-harmony-palette.md` | Harmony families with build steps and watch-outs, proportion and accent ratios, warm-advance/cool-recede logic, mood associations framed as suggestive |
| `reference-interface-color.md` | Accessibility, task attention, grouping and text contrast |
| `reference-color-information.md` | Maps, data layers, ordered values and useful redundancy |
| `reference-color-attention.md` | Focal points, stable codes and rank scales |
| `reference-design-color.md` | Image and brand colors, lettering, tint families and reproduction |

## Sources and their responsibilities

```mermaid
flowchart LR
    accTitle: Sources and their primary responsibilities
    accDescr: Task responsibilities connect the expert to its source material; groupings do not imply author agreement.
    core["Expert core and task router"]
    core --> g0["Perception and description"]
    g0 --> s0_0["Albers · Interaction of Color"]
    g0 --> s0_1["Munsell · A Color Notation"]
    classDef group0 fill:#ede9fe,stroke:#7c3aed,color:#4c1d95
    class g0,s0_0,s0_1 group0
    core --> g1["Mixture and palette"]
    g1 --> s1_0["Sidaway · The Color Mixing Bible"]
    g1 --> s1_1["Sutton · The Complete Color Harmony"]
    classDef group1 fill:#dcfce7,stroke:#15803d,color:#14532d
    g1 --> s1_2["Williams · The Non-Designer’s Design Book"]
    class g1,s1_0,s1_1,s1_2 group1
    core --> g2["Historical context"]
    g2 --> s2_0["St. Clair · The Secret Lives of Color"]
    classDef group2 fill:#fef3c7,stroke:#b45309,color:#78350f
    class g2,s2_0 group2
    core --> g3["Information and access"]
    g3 --> s3_0["Rogers, Sharp and Preece · Interaction Design"]
    g3 --> s3_1["Tufte · Envisioning Information"]
    g3 --> s3_2["Knaflic · Storytelling with Data"]
    classDef group3 fill:#fce7f3,stroke:#be185d,color:#831843
    class g3,s3_0,s3_1,s3_2 group3
    classDef focus fill:#e0f2fe,stroke:#0369a1,color:#0c4a6e
    class core focus
```

Connections show primary contributions, not a required reading order or agreement among authors. Full source details and qualifications follow; source-specific depth is available in the reference library.

| Author / provider | Full source title | Edition or supplied context | Responsibility |
|---|---|---|---|
| Josef Albers | Interaction of Color | 50th anniversary edition, 2013 | Perceptual exercises and plates |
| A. H. Munsell | A Color Notation | 1905 | Hue, value and chroma notation |
| Ian Sidaway | The Color Mixing Bible | 2002 | Material and pigment mixing |
| Tina Sutton | The Complete Color Harmony, Deluxe Edition | 2024 | Palette families and proportions |
| Kassia St. Clair | The Secret Lives of Color | 2017 | Situated histories and associations |
| Yvonne Rogers, Helen Sharp and Jennifer Preece | Interaction Design: Beyond Human-Computer Interaction | 6th ed., 2023 | Accessibility, perception and attention, especially §§1.8 and 4.2 |
| Edward R. Tufte | Envisioning Information | 1990, sixth printing 1998 | Labeling, measurement and separation, especially ch. 5 |
| Cole Nussbaumer Knaflic | Storytelling with Data: A Data Visualization Guide for Business Professionals | 2015 | Selective emphasis and consistent codes, especially ch. 4 |
| Robin Williams | The Non-Designer’s Design Book | 4th ed., 2015 | Print and identity color, especially ch. 7 |

Williams offers reliable starting families on a wheel. Albers challenges the promise of harmony when area, materials and light change. Tufte shows how multiple colors can keep dense information distinct, while Knaflic often subdues context to make a particular point. The task determines which tradeoff matters. A color that draws attention can still fail the access test.

## Coverage and validation

The [source audit](fidelity-ledger/coverage-audit.md) identifies the six books revisited for version 3.2.0 and the illustrations and tables checked in their original PDFs. The references contain selective original distillations. The [validation record](fidelity-ledger/validation.md) distinguishes repository and editorial checks from the unrun behavioral comparison. The review involved no physical paint trials, calibrated color measurements or accessibility certification.

### Versioning

This project follows [Semantic Versioning](https://semver.org/). The current version lives in `SKILL.md` frontmatter (`metadata.version`) and the history is in [CHANGELOG.md](CHANGELOG.md).

Because the architecture is one reference file per book, updates are usually local: swapping a source or re-distilling one layer touches one file, not the whole skill.

### Contributing

Issues and pull requests are welcome. Useful contributions include:

- Corrections to pigment behavior, historical claims, or notation
- Additional worked examples in the relevant reference file
- Failure cases where the skill over-reaches, gives false precision, or universalizes a cultural claim

Please keep `SKILL.md` lean — new depth belongs in a reference file, with a task trigger added to the master’s `Loading depth` table.

## Limits

### Design constraints

The skill is defined as much by what it refuses to do:

- **No fake precision.** It will not invent exact pigment names, brand formulations, or Munsell/hex codes that can't be reliably inferred. Asked for the exact hex of Vermeer's ultramarine, it declines and explains why any single value would be fabricated.
- **No universalized symbolism.** Color meanings are stated as situated — "in this culture, in this era" — never as global truths.
- **No medium-agnostic mixing advice.** A watercolour mix is not an oil mix is not a screen blend.
- **No confusing subtractive with additive.** In paint, red + green make a dull near-neutral; on screen they make yellow.
- **Accessibility needs evidence.** A palette or grayscale preview alone cannot establish conformance. Verify applicable criteria and inspect the actual states and alternative cues.
- **Value before hue.** Value structure is checked first, always.
- **No vague praise.** "This palette feels nice" without a reason is a failure mode, not an answer.

## License

MIT © 2026 Ariel Lee. [See LICENSE](LICENSE).

The license covers this repository's original text. It does not extend to the underlying source books, which remain the property of their respective copyright holders.
