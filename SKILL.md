---
name: model-characters
description: Design, model and review game characters, body bases, costumes, armour, weapons and wearable equipment. Use for character turnarounds, ImageGen reference sheets, textureless grey mesh reviews, standalone equipment fits, equipped variants and matching in-engine capture sheets. Works with design-3d-models.
---

# Character modelling

Load [design-3d-models](https://github.com/jralph/3d-modeling-skill) by installed name or sibling folder. If already active, reuse that workflow once. Own the shot list, identity, fit and sheet assembly here. Use the companion for construction, independent critique, iterative correction and export checks. If unavailable, follow the loop below and disclose missing review capabilities. Respect narrower requests such as reference only, an existing model review or a single repaired part.

## Mandatory production order

**Full reference library → full-resolution geometry and mandatory surface review → full-resolution textured model → LODs.** Complete one stage across the entire requested asset set before entering the next. Apply this to every agent, automated importer and background job. Disable automatic LOD generation and switching from first import. Keep existing downstream assets inactive. A quick preview, draft label, time pressure or technical success cannot authorise early work.

For character or equipment builds use "sheet" for every subject. Reject generic view lists and single-anchor overrides even if file checks pass. Skipping generation reuses existing inputs only. If views are missing, report the coverage gap without inventing evidence. For a full build, follow [the review ledger](references/stages.md) and run `python3 scripts/gate.py PROJECT STAGE` **before** starting each stage. Use one ledger for both skills. Validate the stage with `--pass-review` after visual review. For a scoped request, stop at the requested depth. Review-only work may inspect existing assets without rebuilding them. Reuse an existing stage only after verifying its evidence against the current brief and revision. Omit genuinely irrelevant deliverables such as LODs for a printed part. Never skip a required predecessor.

### Review loop at every stage

1. Freeze the brief, approved sources, target views, landmarks, style cues, permitted departures and intended viewing distances. Preserve user-approved references unchanged. Repair the model when it diverges. Never weaken the target, replace an approved image with a render, or adjust perspective to hide a mismatch.
2. Open every required image at useful resolution. Pair it with the corresponding original reference and the last accepted stage, where available. Align pose, scale, projection and lighting. Use overlays for silhouettes and landmarks, side-by-side crops for form and finish, and a normal viewing-distance check. Resolve camera differences first. For grey, judge shape independently of colour.
3. Use independent visual and technical reviews for substantial work at **each** stage. Give reviewers the original anchors, current evidence and intended use. Require a verdict with specific observations by subject, view and feature. When unavailable, perform separate visual and technical self-reviews and disclose this. Reproduce disagreements against the source before deciding.
4. **REJECT** if the result reads as a different design, loses a defining feature, materially changes proportions, construction, likeness or style, or fails a required technical check. One failed critical view fails the stage. Never average it away. **BLOCKED** if evidence is missing, unreadable or unresolved. Counts, file checks and a recognisable silhouette alone cannot establish a pass.
5. Record expected versus observed, evidence, severity, cause and intended fix. Correct at source. Recapture identical views, inspect neighbouring views for regressions and repeat the full affected review. After two consecutive attempts without meaningful improvement on the same defect, stop tuning that method. Log the failed hypothesis, switch construction or measurement technique and retest against the same baseline. For example, replace a parametric face with a sculpt followed by deliberate planar simplification. No attempt limit turns a failure into a pass. Continue autonomously while a fix is possible. If blocked, report the failed stage and preserve the last passing revision.
6. **PASS** only with complete evidence, a 1:1 visual match for the features under review and no unresolved blockers. Record imaging differences separately. Never waive visible design drift as stylisation. Any upstream change reopens that stage and invalidates dependent passes. Stop later work, repair and repeat reviews in order. Never silently carry forward stale sheets or LODs.

## 1:1 recreation before reduction

Use the approved original as the target. Check derived studies against it before relying on them. For original designs, freeze the approved design sheet first. Match the visible design at full resolution. Pixel equality across lighting or media is unnecessary. Document unseen details as inferred. Conflicting references or missing evidence needed to judge a feature mean BLOCKED. Never silently narrow the scope or edit the checker to obtain a pass.

At grey, register the neutral view against the reference with a single camera, scale and position adjustment. Inspect overlays and paired crops without local warping. For each required view record the reference ID, observed contours, landmark positions, spacing and construction. At textured repeat against the original at native size including colour, surface finish and style. Aim for 1:1 design fidelity. Allow small, explained variations that preserve identity, proportions, construction and style. Reject large errors and subtle but conspicuous ones, even if hidden at gameplay distance. Preserve the comparisons. A failed form check returns the whole affected revision to grey. Only the accepted 1:1 textured master with a fresh final reconstruction review unlocks LODs.

### Four colour passes and seven diagnostic passes within grey

Recapture every planned view four times on the same unreduced, textureless mesh. Use temporary opaque matte overrides with soft fill and a camera-relative key. Grey uses neutral studio light for the silhouette, red uses a grazing key from the left, blue from the right and green from above for recesses and overlaps. Keep shadow detail and avoid clipped channels. Lock pose, camera, exposure and mesh across passes. Change only the specified override, key and inspection background. Never recolour a screenshot. These are inspection renders. Remove overrides before texturing.

Inspect each quartet together. Trace suspected dents, gaps, floating layers or pinching through opposing light and adjacent views. Verify against grey and the source. Repair geometry, recapture all eleven sets and repeat review before material work.

For every planned camera also capture **smooth** (neutral smooth shading), **MatCap** (curvature), **view-space normals** (orientation and smoothing), **AO** (contacts), **wireframe** (topology), **linear depth** (volume) and **component IDs** (layer boundaries). Use procedural inspection modes on the identical mesh before texturing. Keep depth ranges stable per camera group, normals in one convention and ID colours stable across views. No production maps, UV baking or authored materials. Inspect hidden contacts with sections or isolation as needed. A missing diagnostic blocks grey completion.

### Required organic form and surface review

For organic work, sculpt continuous volumes first. Inspect smooth silhouettes and curvature against the approved design before introducing facets. Record this early decision and its renders. Resolve bone landmarks, muscle transitions, folds, compression and weight. Shape facial loops around the orbits, lips and jaw. Vary density where anatomical complexity changes. Follow the cheek planes through the temples and the neck into the shoulders. Group plait strands and locks according to flow, tension and taper. Reject visible construction rings, rigid cylinders and mechanical repetition unless the reference calls for them.

Only after the underlying form passes, design facet size and direction around that form. Preserve its silhouette. A clean quad layout is valid. Neither random vertex jitter, subdivision alone nor smooth shading excuses a visible grid. For hard surfaces preserve engineered straightness, planar regions and intentional repeats.

**Every grey review requires the [surface checks](references/stages.md#mandatory-surface-checks) before texturing.** Capture smooth shading on the final unreduced mesh alongside its intended grey finish with identical framing and neutral lighting. This diagnostic cannot replace the earlier smooth sculpt review. Run scripts/surface.py on the evaluated mesh and every planned view, including separate equipment fits. Inspect the normal-derived straight-line map first, then vertical, horizontal, oblique, grid, repetition and curvature evidence against the original, smooth, grey and MatCap views. Inspect silhouette curvature separately along the reference overlay, particularly the jaw, calves, fingers and garment edges.

Trace unexpected patterns across adjoining camera angles, topology and the mesh maps. A bright feature calls for inspection. Reject conspicuous grids, abrupt curvature changes or uniform segmentation absent from the reference. Record why intentional features pass. Correct underlying anatomy or topology before shading, regenerate affected evidence and repeat the review. No missing view, unresolved defect or failed surface decision can advance to textures or LODs.

### Background contrast for every capture

Inspect the entire outline at native size and intended viewing size in colour and greyscale, including fine strands, open gaps, straps, fingers and contact edges. Verify **local luminance separation** on both lit and shadowed sides. A complementary hue alone can disappear in greyscale. Treat any lost contour as a capture failure. Check references and LOD transitions too. Preserve approved originals untouched.

Use a flat unlit backdrop independent of illumination, reflections and exposure. Try charcoal behind bright clay, pale neutral behind dark passes and a reserved contrasting colour for IDs. Keep the same background within a pass and across revisions wherever it works. Choose by the actual edge values. If one backdrop loses part of the outline, supply paired dark and light captures with identical camera, pose, lighting and exposure. Check that every contour is clear in at least one. If the same area disappears in both, fix and repeat. Never add artificial outlines or alter the asset to gain contrast.

Preserve raw depth, normals, AO and IDs unchanged. Apply a contrasting background only outside the true coverage mask in a separate inspection view for data passes. Exclude backgrounds and cast shadows from object masks and heatmaps. For native beauty captures keep the intended scene and supply additional contrast evidence where needed. The studio gradient is optional whenever it obscures an edge.

### Component and assembly reviews

Prioritise the master’s shape and finish. Soulbound uses **high-resolution low-poly** art direction. Preserve deliberate planes and faceted light breaks using as much geometry as needed. Never impose an inferred triangle budget or simplify the master to meet a future LOD target. Honour explicit master constraints and flag genuine conflicts.

Freeze components and dependencies in the ledger. After a whole-object blockout, build each component in isolation and in place. Compare, reject, repair and retest before dependent detail. For characters use separate decisions for facial anatomy, hair, body proportions, hands, feet, each garment, armour piece, weapon and accessory. For other assets use functional parts. Inspect gear both empty and fitted to each actual intended body. Record attachment, grip, clearance and movement evidence where applicable. Proxy fits remain provisional.

After all parts pass, review the complete full-resolution assembly at the end of grey and again after texturing, before LOD work. Check proportions, occlusion, layering, connections, shadows, pose, contact and silhouette in the actual use case. Reopen the responsible part and all affected assemblies on failure. A successful part cannot compensate for another failed part. Preserve partial progress honestly.

### Evidence and blind review

Follow [the comparison protocol](references/stages.md) for matched pairs, 50% overlays, silhouette differences, landmark offsets and thermal maps. Inspect bright regions and subtle local defects. Never use a score as approval. Never weaken checks, substitute missing views, pass a proxy fit or label a custom rasteriser as native engine output. Capture native engine frames and logs where required. Treat unsupported evidence as BLOCKED.

Use fresh-context visual subagents from the current harness where possible. Alternatives include authorised vision-capable Gemini via agy or Claude via Claude Code. Use a clean session per reviewer. Supply neutrally labelled current evidence and approved targets. Withhold time, attempt counts, builder opinions, previous verdicts and other reviewers’ findings until independent decisions are recorded. Compare revisions separately afterwards.

Before reduction, a fresh independent reviewer must see the original references and complete textured master without metrics or annotations first. Ask “Is this a faithful 3D recreation or a recognisably similar interpretation?” Require specific evidence and PASS for faithful recreation only. Self-review may guide repairs but cannot certify this final check. If unavailable, preserve the master and report the outstanding review.

## Plan one subject at a time

Infer style, scale, engine, skeleton, proportions and budgets from project material. Use the companion's guidance for user involvement. Keep separate directories for each character, outfit, equipment asset, fit and revision. Record stable asset IDs, dependencies, body measurements, handedness, distinctive features, palette, materials and attachment points. Preserve existing approved work.

Start each new character with the unequipped base. Use a relaxed symmetrical A-pose, separated fingers, feet planted, hair clear of landmarks and neutral expression. Keep minimal opaque modesty underwear throughout, including rear and low views. Use fitted briefs and appropriate chest coverage. A druid might wear an opaque wrap with overlapping leaves. Check coverage through movement. Keep the layer separate from removable gear. Build and validate this base before fitting items. Retain its own sheets when adding equipped variants.

## Plan thirteen sheets across three editions

Run these examples from the skill folder with project output paths. Python 3.9+ produces the plan. Assembly also requires Pillow.

```sh
python3 scripts/sheet.py /project/scout/base reference "Scout · Base"
# Populate the PNGs listed in reference/plan.json before building.
python3 scripts/sheet.py /project/scout/base reference "Scout · Base" --build
```

Use reference for ImageGen, grey, red, blue, green, matcap, normals, ao, wireframe, depth, ids and smooth for the eleven raw mesh sheets and engine for the finished textured asset. Repeat the plan and build steps in that order, keeping the same subject directory, title and detail labels. Link all thirteen sheets, including all eleven passes within the geometry edition. Use --link PATH repeatedly on builds to connect related index.html files. Paths are relative to the working directory or absolute. Keep the directory tree together. Rebuild after changes and check every link. Use a fresh directory for a new revision.

Each sheet has 33 independent images. Keep framing, pose and order fixed. Follow the contrast rules for backgrounds. Match studio lighting across reference, grey and textured sheets. Apply the prescribed key changes only in red, blue and green. Move the camera around a stationary subject. Yaw starts in front, negative towards the subject's anatomical left, positive towards its right. Elevation is measured from horizontal.

- Full subject, nine images. Front, left and right 54°, left and right profiles at 90°, back, directly overhead with forward towards the bottom of the frame, front looking down from +54° and front looking up from −54°.
- Four detail groups, six images each. Shins and feet including soles and knees, legs from hip to ankle, torso from collar to hips including arms and hands, head including hair and neck. For each use front, both 54° angles, both profiles and back. Allow overlap at joints. Check that foreground geometry does not obstruct the intended detail.

Match the example's single-row composition on a cool grey studio gradient where contrast permits with a bold upper-left title, soft contact shadows and short uppercase captions beneath each panel. Lead with large front and profile portraits, front, left 54° and back full figures, then a large frontal torso or loadout detail. Reuse the six corresponding images for this overview. Follow with the complete labelled groups. Keep one character and one state per sheet. Maintain common scale and baseline within each group. Use portrait frames with comfortable margins, neutral orthographic projection where possible and no HUD.

## Stage 1 · Full reference library

Generate each planned image separately with the model's image generation tool. Start with full front, then head front, profile and back. Feed accepted anchors and the same identity description into subsequent generations. Specify one target region, camera and pose per call. Request unlabelled single images. Never split a generated collage, mirror an opposite side or enlarge a full figure to fabricate detail. Save each original under its planned filename and record prompts, inputs and generation IDs where available.

Compare landmarks, proportions, facial planes, seam paths, hair parting, asymmetric details and colour boundaries across views. Treat generated angles as targets, not measured geometry. Regenerate conflicting panels against the anchors. Assemble and visually inspect the complete reference before modelling. Preserve it as the comparison baseline. If generation is unavailable, retain the plan and flag missing images.

Treat the base, each equipped state and each standalone fit as distinct subjects. Require every requested 33-view reference sheet before making any model. A single concept, a base-only sheet or a reused wearer image cannot cover the other subjects. Preserve approved generated studies as anchors. Supplement missing views in the same style. Check every panel against identity, anatomy, pose, outfit construction, handedness and material boundaries. Reject inconsistency, misframing or incomplete coverage. Repair only the affected unapproved panels and review the whole set again.

## Stage 2 · Grey model

1. Use matched references as camera guides. Block out height, skeletal landmarks and silhouette in front, side and back. Resolve depth against oblique, overhead and underside views. Prioritise the head likeness, hands, weight distribution and joint placement before secondary detail.
2. During blockout and detailed modelling, render only the full-resolution work in progress using the four colour passes and seven diagnostics. Disable automatic LOD generation from first import. Repeat the camera checks at the rig and material stages. Compare side by side and overlay silhouettes at common scale. Inspect the close-ups and the actual gameplay distance. Apply the companion's independent review process where available. Record the defect, view, correction and retest. Fix geometry or weights at source, rerender affected and adjacent views and repeat while defects remain fixable.
3. Check topology, normals, rig, sockets and budgets as applicable. Exercise shoulders, elbows, crouch, stride and weapon grips for stretching, gaps and clipping. Reimport the export and repeat checks in the target engine.

## Standalone equipment

Create separate male and female fit sub-sheets per item or set, each with the same 33 views and all thirteen sheets for new designs. Verify the fit on each corresponding body. A scaled variant without fit evidence remains unverified. Start from the corresponding body dimensions. Share geometry where appropriate and document identical fits. Validate worn against each base, then exclude the wearer, mannequin, guides, body shadows and reflections from every standalone image. Preserve worn orientation, internal surfaces, openings, straps and thickness.

For sets, keep pieces in their equipped positions. For isolated items remap the four region keys in order to meaningful details. For a sword use tip, blade, guard and grip. Pass --details Tip Blade Guard Grip during planning and assembly to label the four groups. For an overview use identifying and construction details in the portrait and torso slots. Record the mapping. Link equipped sheets to the exact item revisions and fits and link each fit back to its equipped examples where available.

## Shared in-engine capture rules

Capture every panel anew from the same subject revision within each edition running in the target engine. Drive the camera from plan.json, adapting axes to the engine. Lock exposure, projection, group framing, pose, lighting within each pass and simulation time. Use the unreduced master for all rendered sheets. Remove floor occlusion for underside shots. Record engine and version, asset revision, scene, camera transforms, projection, framing, source and output per shot. Keep raw captures. Never substitute generated art, painted fixes or modelling viewport previews for engine evidence.

## Geometry edition

After modelling and before texturing or generating LODs, capture eleven complete 33-view sheets (363 captures) in the target engine for each base, equipped variant and standalone equipment fit. Apply every shared capture, layout, coverage, linking and review rule. For existing assets use a separate capture scene and preserve the original materials and LODs.

- Render the original full-resolution mesh at every distance. Disable automatic LOD selection, simplification, impostors and adaptive detail. If the engine requires an LOD slot, verify that the selected mesh matches the source. Record the mesh ID and triangle count and flag any unverified substitution.
- Override every visible surface, including eyes, hair, underwear and attachments, with the specified override for each colour pass and the appropriate debug output for each diagnostic. Preserve geometry and skinning. Preserve mesh normals except for the temporary smooth override. Keep real shadows for lit passes and omit lighting from data passes. Disable all texture sampling, vertex colours, decals, normal and displacement maps, baked shading and material effects. Never desaturate textured captures. Show texture-dependent cards as actual geometry and flag limitations.
- Compare each view with the reference. Check silhouettes, proportions, planes, seams, thickness, intersections and fit. Fix geometry at source, repeat the companion review loop and rebuild all eleven geometry sheets before finishing materials. Recheck both rendered editions after any subsequent geometry change.

Judge face, hair, body, clothing, armour and accessories separately wherever applicable. Compare eye spacing and tilt, cheek planes, braid path and taper, limb widths, garment cut, hem angles, fold placement, armour thickness and fastener positions. Each must match independently. Reject a recognisable costume on the wrong face or body. Compare jaw taper, eyelids, gaze, nose and lip profile, hairline, hair volume, strand grouping, hands, joints, posture and garment layering at portrait and full scale. Inspect grip, attachment and clearance on both fits. A crude tube braid, protruding eyes or a generic head fails even when the outfit colours will match. Repeat construction and grey capture until all subjects pass.

## Stage 3 · Full-resolution textured edition

Only after all grey reviews pass, create and apply materials and textures. Keep all LOD work disabled. Capture all 33 engine views per subject at full resolution using the grey cameras. Compare every panel to its corresponding approved reference and grey render. Check facial identity and expression, hair definition, skin tones, palette, edge treatment, surface response, seams, ornament, fabric folds and readability at gameplay scale. Reject a colour match that loses the reference's craftsmanship or likeness. Correct and repeat. Return shape defects to grey and rebuild dependent sheets. Reimport and review the textured master before recording a pass.

## Stage 4 · LODs

Only after every textured subject passes may reduction, automatic generation, impostors or LOD tuning start. Keep all thirteen sheets intact. For each level capture separate matched evidence against the original references and accepted textured master at the intended screen size. Check face and hair silhouette, fingers and grips, straps, weapons, garment edges, contact, shading and animation where applicable. Test transitions in both directions. Reject distracting pops, vanishing identifiers or clipping even when budgets pass. Revise failing levels and repeat adjacent transitions and the full chain review.

## Delivery

Deliver linked sheets for all subjects, individual images, source, requested exports and the stage verdicts with evidence and unresolved limitations. Verify links and exact revisions. Label incomplete work partial. Never present a rejected stage as finished.
