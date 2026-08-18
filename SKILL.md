---
name: niulai-skill-xhs
description: Xiaohongshu-compatible one-shot Niulai photo re-render skill. Produce one final image in one generation call by fully redrawing every visible element of a user photo in the crude organic early-Chinese-3D-animation look embedded in the bundled self-contained HTML style corpus while preserving subject count, visible identity cues, clothing colors, pose, camera, crop, spatial relationships, and layout. Use for requests mentioning niulai, 牛来, 牛来风, 早期国产三维动画, 土味3D, 粗糙动物人偶, amateur folk-made CGI, or animal-headed mascot conversions. Treat the target photo as structure-only evidence and the HTML references as authority over modeling, textures, materials, lighting, and capture quality. Reject retained source pixels, partial redraws, photo-plus-animal-head filters, modern CGI, realistic materials, Minecraft, voxel, cube-built, toy-like, clean faceted, or polished results.
---

# Niulai full-scene re-render

Rebuild one user-designated photo as a completely synthetic old amateur 3D frame. Preserve what is depicted and where it appears. Replace **every visible element and every pixel** in one final generation call.

Read [references/style-guide.md](references/style-guide.md) completely. Open or render [references/style-corpus.html](references/style-corpus.html) and use its embedded reference cards. The HTML is self-contained: all seven JPEG byte streams are embedded as Base64 Data URLs; no external image file is required.

## Apply the central rule

Assign authority by attribute:

- `CONTENT_TARGET` controls only subject inventory, silhouettes, pose, gaze, interaction, camera, crop, colors, object locations, and scene layout.
- Exactly three embedded cards from `references/style-corpus.html` control modeling, proportions, facial assembly, textures, materials, lighting, palette treatment, and image degradation.
- Never preserve photographic pixels, realistic materials, fine detail, or modern rendering from `CONTENT_TARGET`.

The output must be a full-scene re-render, not a face swap, animal-head overlay, filter, or restyled photograph. State this in the first paragraph of every generation prompt.

Generate exactly one final image. Perform all analysis, reference selection, prompt compilation, and checks before the image call. Do not use exploratory drafts or parallel variants.

## Distinguish crude organic modeling from blocks

- Construct continuous curved shells from swollen ellipsoids, lumpy spheres, bent tubes, blunt cones, rounded wedges, and sagging capsules.
- Create roughness through bad proportions, stiff rigging, separate pasted face pieces, tiny stretched UV maps, wrong lighting, and low-resolution capture.
- Never create cube heads, box limbs, modular blocks, voxel grids, square-pixel objects, stepped cube terrain, or Minecraft-like geometry.
- Never use `low-poly` alone as the positive style instruction.

Any block-built result fails. Any smooth modern result also fails.

## Assign image roles

1. Identify exactly one newly uploaded image as `CONTENT_TARGET`.
2. Open or render `references/style-corpus.html`; select exactly three cards by `REF-01` through `REF-07` using the style-guide matrix. Do not condition on all seven at once.
3. Label every selected card by HTML anchor and role. Never allow a style card to control subjects, setting, or composition.
4. When the runtime can resolve Data URLs, pass the selected card images directly to the image generator. When it can render HTML but not extract Data URLs, use the rendered cards as visual references.
5. If the runtime only reads HTML source as text and cannot see or extract its embedded images, do not claim strict visual matching. Ask before using the written style contract alone.

## Inventory only visible structure

Record:

- exact counts of people, existing animals, and other living subjects;
- aspect ratio, camera, crop, subject order, relative scale, pose, gaze, occlusion, and interaction;
- hair silhouette, headwear, glasses, clothing layers and colors, body differences, and accessories;
- major foreground, background, and architectural anchors.

Do not inventory photorealistic texture detail. Do not identify a real person or infer sensitive traits.

## Map subjects one-to-one

- Convert every human into exactly one crude animal-headed humanoid on the same clothing-shaped human body.
- Preserve hair as a separate crude mass and preserve headwear or glasses as awkward attached pieces.
- Preserve clothing colors, build differences, pose, ordering, contact, and interaction.
- Keep each pre-existing non-human animal the same species and original body plan unless explicitly overridden.
- Add, remove, duplicate, merge, split, or swap no living subject.

## Preflight and generate once

1. Complete the target inventory and subject map before calling the generator.
2. Select exactly three embedded HTML reference cards and assign their roles before calling the generator.
3. Fill the compact prompt kernel with concrete target facts. Leave no placeholder.
4. Confirm the prompt explicitly covers people, existing animals, hair, glasses or headwear, clothing, hands, furniture, architecture, vegetation, ground, foreground props, background props, materials, lighting, and capture quality whenever present.
5. Put `ONE-SHOT FINAL OUTPUT`, `FULL-SCENE RE-RENDER`, and `NO SOURCE PIXELS OR REALISTIC MATERIALS` before detailed content constraints.
6. Use the original target plus exactly three selected embedded style references in one generation call.
7. Request one image only. Do not ask for a draft, alternative, comparison, batch, or later cleanup pass.
8. If transport fails and produces no image, resend the identical call; this is transport recovery, not a second creative attempt. If an image was produced, do not generate another.

## Reject recurring failure modes

Treat any of these as noncompliant:

- **Animal-head filter:** the head changed but the body, cat, clothes, wood, plants, glass, or background remain photographic.
- **Modern CGI:** smooth subdivision, clean game assets, realistic fur, fabric weave, PBR shine, cinematic light, depth of field, polished materials, or tasteful retro styling.
- **Block style:** cubes, voxels, box anatomy, grid-built objects, or stepped block terrain.
- **Content drift:** changed subject count, animal species, pose, interaction, crop, clothing colors, or major anchors.
- **Reference contamination:** copied animals, scenery, captions, borders, watermarks, or UI from the corpus.

Deliver only a result that passes the hard gates in the style guide. Do not put explanatory text inside the image.
