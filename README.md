# Character modelling

Pair [model-characters](SKILL.md) with [design-3d-models](https://github.com/jralph/3d-modeling-skill) to take one character from an individually generated set of references through mesh review to a matching set of in-engine captures.

## Install both skills

From the project root, clone any missing skills into your agent's skills directory.

```sh
git clone https://github.com/jralph/3d-modeling-skill.git .agents/skills/design-3d-models
git clone https://github.com/jralph/character-modeling-skill.git .agents/skills/model-characters
```

## Example brief

> Use $model-characters to create a forest ranger in our project's style. Start with the base, fit a separate leather armour set to both body types and link the equipped ranger to the matching armour sheet. Use the project's engine for grey and final captures.

## Four stages, six matched sheets

| Builder stage | Output |
| --- | --- |
| `reference` | Individually generated ImageGen views |
| `grey` | In-engine raw full-resolution mesh with neutral studio lighting, no textures, simplification or LOD switching |
| `red`, `blue`, `green` | Same untextured mesh and cameras, matte overrides with left, right and overhead keys respectively |
| `engine` | Final textured in-engine captures |

Each character state or equipment fit has 198 images across six sheets, including 132 geometry captures. Complete the whole reference library across all subjects first. Review and correct all four geometry passes before texturing. Finish and review every full-resolution textured model before any LOD work. Review each reduced level and its transitions separately. See the [review ledger](references/stages.md) for the evidence checks. The camera plan records the grey capture requirements. Verify them in the engine, as the builder checks PNG files only.

Each edition opens with two portraits, three full figures and a torso detail. The complete sheet contains nine full views and six angles for each of four detail groups. All oblique views use 54°. Equipment sheets show the items alone.

[The sheet builder](scripts/sheet.py) writes JSON camera plans and assembles linked HTML sheets from PNGs. Planning requires Python 3.9 or later. Assembly also requires Pillow. The agent needs separate access to image generation, modelling tools and the target engine to produce the artwork and captures. See [the workflow](SKILL.md) for commands, camera conventions and review criteria.

## Before LODs

Require a 1:1 visual recreation of the approved design in every supported view. Inspect grey, red, blue and green geometry renders together, then compare the full textured master with the original. Document overlays, crops and per-view decisions. Any visible design difference requires correction. The checker validates evidence and decisions. Reviewers judge likeness.
