# Validation · 1.0.0

## Release layout

The [core](../SKILL.md) and [nine references](../references/) now live at the repository root. The project symlink `.agents/skills/color-matching-art-consultant` resolves to that root. The upload archive retains the skill name as its top-level directory. Compared with the last development snapshot, only the version field changed in the core. All nine reference files are byte-for-byte identical.

## Checks recorded for development version 3.2.0

The original checks used the nested package layout. All nine references appear in the loading table and metadata, with one primary task row each. Local Markdown paths, section fragments and the cross-file section references in the existing guides resolve. The README diagrams were matched to the actual runtime layout, source roles and workflow in source form. All three diagrams also rendered in a local Mermaid 11 check. Separate Books-to-Skill-Refs scans of the core and reference directory produced no injection-pattern findings.

The generic nested `validate_library.py` check is **not a pass**. It found the nine references and their routes, then reported 27 incompatible heading checks. Its default template requires Mental Model, Frameworks & Structure and Key Takeaways in each book file. This package uses named topical sections, numbered where appropriate, and local contents links. Imposing the generic template would change the established module organization. The native checks above validate this package's actual contract. The source selections and limits are in the [source audit](coverage-audit.md).

## Estimated loading cost

Books-to-Skill-Refs script-density estimates count each file as loaded whole. Navigation includes source credit, contents and trigger rows. Body includes examples and tables. Components are independently rounded. The core costs 2,725 without frontmatter and 3,105 including it. One task reads the core plus the relevant modules. An interactive chart involving emphasis and access would use about 4,931 tokens including metadata.

| Runtime file | Body | Headings | Navigation | Full file | Allocation and reason |
|---|---:|---:|---:|---:|---|
| SKILL.md | 2,043 | 75 | 606 | 3,105 | 2,500–3,500 including metadata for consulting judgment and nine routes |
| reference-interface-color.md | 803 | 45 | 119 | 967 | 700–1,100 for barriers, search and the limits of inspection |
| reference-color-information.md | 775 | 39 | 112 | 927 | 700–1,100 for the four jobs, layers, scale and contour exceptions |
| reference-color-attention.md | 677 | 50 | 131 | 859 | 650–1,100 for shifting emphasis, rank direction and alternate cues |
| reference-design-color.md | 667 | 38 | 105 | 810 | 650–1,100 for palette, tone and process choices |
| reference-perception-interaction.md | 2,000 | 91 | 218 | 2,310 | 2,000–2,400 for controlled comparisons and verification steps |
| reference-pigment-mixing.md | 2,714 | 70 | 177 | 2,962 | 2,600–3,400 for seven media, chart procedures and eight subjects |
| reference-notation-measurement.md | 2,213 | 97 | 291 | 2,601 | Existing module |
| reference-harmony-palette.md | 2,180 | 66 | 234 | 2,481 | Existing module |
| reference-color-histories.md | 3,067 | 32 | 166 | 3,265 | Existing module |

The new modules stay selective so a brand-color or screen-state question can load one relevant source. Detailed procedures stay in the two longer studio guides. Estimates are planning figures, independent of observed model usage.

## Evaluation limits

The [eight-case suite](acceptance-suite.json) was frozen before source extraction. A minimal role prompt for the baseline was added later without changing the cases, criteria or partitions. Development and final cases are separated. The independent baseline, core-only and reference-enabled comparison is **unrun**. No graded predictions, observed model retrievals, comparative gains or verified final acceptance are claimed. No earlier behavioral suite was present. The checks here establish editorial coverage, file relationships and estimated loading cost only.
