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

## Four stages, thirteen matched sheets

| Builder stage | Output |
| --- | --- |
| `reference` | Individually generated ImageGen views |
| `grey` | In-engine raw full-resolution mesh with neutral studio lighting, no textures, simplification or LOD switching |
| `red`, `blue`, `green` | Same untextured mesh and cameras, matte overrides with left, right and overhead keys respectively |
| `smooth` | Smooth shading on the same unreduced form with the grey camera and lighting |
| `matcap`, `normals`, `ao`, `wireframe`, `depth`, `ids` | Geometry diagnostics from the same full-resolution cameras |
| `engine` | Final textured in-engine captures |

Each character state or equipment fit has 429 images across thirteen sheets, including 363 geometry captures. Complete the whole reference library across all subjects first. Review and correct all eleven geometry passes before texturing. Finish and review every full-resolution textured model before any LOD work. Review each reduced level and its transitions separately. See the [review ledger](references/stages.md) for the evidence checks. The camera plan records the grey capture requirements. Verify them in the engine, as the builder checks PNG files only.

Each edition opens with two portraits, three full figures and a torso detail. The complete sheet contains nine full views and six angles for each of four detail groups. All oblique views use 54°. Equipment sheets show the items alone.

[The sheet builder](scripts/sheet.py) writes JSON camera plans and assembles linked HTML sheets from PNGs. Planning requires Python 3.9 or later. Assembly also requires Pillow. The agent needs separate access to image generation, modelling tools and the target engine to produce the artwork and captures. See [the workflow](SKILL.md) for commands, camera conventions and review criteria.

## Before LODs

Review every component before dependent work and the whole assembly before texturing and again before reduction. Compare grey, red, blue and green views alongside MatCap, normals, ambient occlusion, wireframe, depth and component IDs. The [comparison tool](scripts/compare.py) uses Pillow, NumPy and SciPy to measure registered views and generate thermal maps. Brighter regions flag larger differences for inspection. See the [review ledger](references/stages.md) for inputs and evidence. Existing reviews need new evidence and fresh approval records.

Aim for 1:1 design fidelity. Document harmless variation and correct conspicuous errors even in small regions. Change method after two ineffective attempts. A fresh independent reviewer must judge the complete textured master against the originals before reduction. A low-poly aesthetic alone sets no triangle budget.

Check the entire silhouette in colour and greyscale for every view. Use matched dark and light backdrops if a single background loses edges. Preserve raw data passes and exclude backgrounds from deviation maps.

## Required surface review

Sculpt and inspect organic forms before deliberately introducing facets. Compare the smooth and intended surfaces under matched cameras. Use [surface.py](scripts/surface.py) for the mesh and every geometry view. Inspect straight lines, grids, repetition and curvature, starting with the normal pass. Review visible patterns against the reference and explain intentional edges. A missing map or unresolved finding blocks texturing and LODs.

The [surface protocol](references/stages.md#mandatory-surface-checks) covers setup, commands, the interactive map viewer and required evidence. Use Python 3.9+, NumPy, SciPy and Pillow. Recheck older geometry approvals before proceeding.
