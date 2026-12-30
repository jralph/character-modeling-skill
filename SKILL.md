---
name: model-characters
description: Design, model and review game characters, body bases, costumes, armour, weapons and wearable equipment. Use for character turnarounds, ImageGen reference sheets, textureless grey mesh reviews, standalone equipment fits, equipped variants and matching in-engine capture sheets. Works with design-3d-models.
---

# Character modelling

Load [design-3d-models](https://github.com/jralph/3d-modeling-skill) by installed name or sibling folder. If already active, reuse that workflow once. Own the shot list, identity, fit and sheet assembly here. Use the companion for construction, independent critique, iterative correction and export checks. If unavailable, follow the loop below and disclose missing review capabilities. Respect narrower requests such as reference only, an existing model review or a single repaired part.

## Plan one subject at a time

Infer style, scale, engine, skeleton, proportions and budgets from project material. Use the companion's guidance for user involvement. Keep separate directories for each character, outfit, equipment asset, fit and revision. Record stable asset IDs, dependencies, body measurements, handedness, distinctive features, palette, materials and attachment points. Preserve existing approved work.

Start each new character with the unequipped base. Use a relaxed symmetrical A-pose, separated fingers, feet planted, hair clear of landmarks and neutral expression. Keep minimal opaque modesty underwear throughout, including rear and low views. Use fitted briefs and appropriate chest coverage. A druid might wear an opaque wrap with overlapping leaves. Check coverage through movement. Keep the layer separate from removable gear. Build and validate this base before fitting items. Retain its own sheets when adding equipped variants.

## Plan and assemble three editions

Run these examples from the skill folder with project output paths. Python 3.9+ produces the plan. Assembly also requires Pillow.

```sh
python3 scripts/sheet.py /project/scout/base reference "Scout · Base"
# Populate the PNGs listed in reference/plan.json before building.
python3 scripts/sheet.py /project/scout/base reference "Scout · Base" --build
```

Use reference for ImageGen, grey for the raw mesh and engine for the finished textured asset. Repeat the plan and build steps in that order, keeping the same subject directory, title and detail labels. Link each edition to the other two. Use --link PATH repeatedly on builds to connect related index.html files. Paths are relative to the working directory or absolute. Keep the directory tree together. Rebuild after changes and check every link. Use a fresh directory for a new revision.

Each edition has 33 independent images. Use identical framing, pose, world lighting, background and order across editions. Move the camera around a stationary subject. Yaw starts in front, negative towards the subject's anatomical left, positive towards its right. Elevation is measured from horizontal.

- Full subject, nine images. Front, left and right 54°, left and right profiles at 90°, back, directly overhead with forward towards the bottom of the frame, front looking down from +54° and front looking up from −54°.
- Four detail groups, six images each. Shins and feet including soles and knees, legs from hip to ankle, torso from collar to hips including arms and hands, head including hair and neck. For each use front, both 54° angles, both profiles and back. Allow overlap at joints. Check that foreground geometry does not obstruct the intended detail.

Match the example's single-row composition on a cool grey studio gradient with a bold upper-left title, soft contact shadows and short uppercase captions beneath each panel. Lead with large front and profile portraits, front, left 54° and back full figures, then a large frontal torso or loadout detail. Reuse the six corresponding images for this overview. Follow with the complete labelled groups. Keep one character and one state per sheet. Maintain common scale and baseline within each group. Use portrait frames with comfortable margins, neutral orthographic projection where possible and no HUD.

## Reference edition

Generate each planned image separately with the model's image generation tool. Start with full front, then head front, profile and back. Feed accepted anchors and the same identity description into subsequent generations. Specify one target region, camera and pose per call. Request unlabelled single images. Never split a generated collage, mirror an opposite side or enlarge a full figure to fabricate detail. Save each original under its planned filename and record prompts, inputs and generation IDs where available.

Compare landmarks, proportions, facial planes, seam paths, hair parting, asymmetric details and colour boundaries across views. Treat generated angles as targets, not measured geometry. Regenerate conflicting panels against the anchors. Assemble and visually inspect the complete reference before modelling. Preserve it as the comparison baseline. If generation is unavailable, retain the plan and flag missing images.

## Build and review

1. Use matched references as camera guides. Block out height, skeletal landmarks and silhouette in front, side and back. Resolve depth against oblique, overhead and underside views. Prioritise the head likeness, hands, weight distribution and joint placement before secondary detail.
2. During blockout and detailed modelling, render only the full-resolution work in progress in neutral grey. Disable automatic LOD generation from first import. Repeat the camera checks at the rig and material stages. Compare side by side and overlay silhouettes at common scale. Inspect the close-ups and the actual gameplay distance. Apply the companion's independent review process where available. Record the defect, view, correction and retest. Fix geometry, materials or weights at source, rerender affected and adjacent views and repeat while material issues remain fixable.
3. Finish and review the grey edition below before starting any LOD or texture work. Apply this sequence even when working without the companion.
4. Check topology, UVs, normals, texture seams, rig, sockets and budgets as applicable. Exercise shoulders, elbows, crouch, stride and weapon grips for stretching, gaps and clipping. Reimport the export and repeat checks in the target engine.

## Standalone equipment

Create separate male and female fit sub-sheets per item or set, each with the same 33 views and all three editions for new designs. Existing validated equipment can go straight to engine capture if requested. Start from the corresponding body dimensions. Share geometry where appropriate and document identical fits. Validate worn against each base, then exclude the wearer, mannequin, guides, body shadows and reflections from every standalone image. Preserve worn orientation, internal surfaces, openings, straps and thickness.

For sets, keep pieces in their equipped positions. For isolated items remap the four region keys in order to meaningful details. For a sword use tip, blade, guard and grip. Pass --details Tip Blade Guard Grip during planning and assembly to label the four groups. For an overview use identifying and construction details in the portrait and torso slots. Record the mapping. Link equipped sheets to the exact item revisions and fits and link each fit back to its equipped examples where available.

## Shared in-engine capture rules

Capture every panel anew from the same subject revision within each edition running in the target engine. Drive the camera from plan.json, adapting axes to the engine. Lock exposure, projection, group framing, pose, lighting, simulation time and LOD. Remove floor occlusion for underside shots. Record engine and version, asset revision, scene, camera transforms, projection, framing, source and output per shot. Keep raw captures. Never substitute generated art, painted fixes or modelling viewport previews for engine evidence.

## Grey edition

After modelling and before texturing or generating LODs, capture a complete 33-view sheet in the target engine for each base, equipped variant and standalone equipment fit. Apply every shared capture, layout, coverage, linking and review rule. For existing assets use a separate capture scene and preserve the original materials and LODs.

- Render the original full-resolution mesh at every distance. Disable automatic LOD selection, simplification, impostors and adaptive detail. If the engine requires an LOD slot, verify that the selected mesh matches the source. Record the mesh ID and triangle count and flag any unverified substitution.
- Override every visible surface, including eyes, hair, underwear and attachments, with one opaque, matte, neutral grey lit material. Preserve mesh normals, geometry, skinning and real shadows. Disable all texture sampling, vertex colours, decals, normal and displacement maps, baked shading and material effects. Never desaturate textured captures. Show texture-dependent cards as actual geometry and flag limitations.
- Compare each view with the reference. Check silhouettes, proportions, planes, seams, thickness, intersections and fit. Fix geometry at source, repeat the companion review loop and rebuild the full grey sheet before finishing materials. Recheck both rendered editions after any subsequent geometry change.

## After grey review

Start LOD creation and texturing only once the full-resolution model and its complete grey sheet have passed review. Neither may begin before or during grey modelling, including background generation, reduction, texture painting, baking, procedural materials or texture application. Record the passing mesh revision for each character state and equipment fit. If that geometry changes, pause both workflows, repeat the grey sheet and review, then rebuild or revalidate dependent LODs and textures.

## Final edition

Restore production materials and the chosen fixed final LOD. Reuse the grey camera transforms and framing. Build the engine sheet and compare every panel with both the grey mesh and its reference. Check missing, duplicate, mirrored, stale, cropped or mislabelled views manually alongside the file checks. If the asset changes, refresh the full affected edition. Deliver all three linked sheets, individual images, source, requested exports and verification notes. If engine access or evidence is missing, label the work partial and identify the outstanding shots.
