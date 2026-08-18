# Niulai strict style contract

Use this file for every generation. The target photo supplies structure only. The seven images embedded in [style-corpus.html](style-corpus.html) supply appearance only.

## Contents

1. Authority split
2. Visual fingerprint
3. Reference selection
4. Compact prompt kernel
5. One-shot preflight and validation

## 1. Authority split

Apply these priorities by attribute; do not use one global “image fidelity” concept.

| Attribute | Authority |
|---|---|
| Subjects, count, pose, interaction, camera, crop, layout, anchors | `CONTENT_TARGET` |
| Hair silhouette, headwear, glasses, clothing colors, body differences | `CONTENT_TARGET` |
| Animal species and body plan for pre-existing animals | `CONTENT_TARGET` |
| Modeling, proportions, face construction, rigging | `STYLE_REFERENCE` |
| Textures, materials, lighting, palette treatment, degradation | `STYLE_REFERENCE` |

Preserve target **structure**, not target pixels. Rebuild the complete image as synthetic 3D. Redraw every person, animal, hair mass, accessory, garment, hand, piece of furniture, architectural surface, plant, ground surface, foreground prop, background prop, material, light, shadow, and capture artifact. Never keep photographic fur, fabric, wood, foliage, skin, glass, reflections, or fine surface detail.

## 2. Visual fingerprint

All five groups must be visible together.

### A. Organic but badly modeled

- Use continuous rounded lumpy shells: swollen ellipsoids, bent tubes, blunt cones, rounded wedges, sagging capsules.
- Use oversized heads, barrel torsos, short thick limbs, rigid joints, awkward neck joins, crude sausage fingers, and accidental bulges.
- Never use cubes, voxels, box anatomy, modular blocks, grids, square pixels, or stepped block terrain.

### B. Assembled animal faces

- Make eyes, eyelids, brows, muzzle, nostrils, lips, ears, and horns separate slightly misplaced pieces.
- Use odd spacing, asymmetry, sleepy or dead eyes, wooden seriousness, and an unintentionally funny expression.
- Make the animal-headed human resemble a performer in a badly made one-piece mascot suit.

### C. Cheap surface treatment

- Print fur, cloth, bark, and foliage as tiny blurry bitmaps directly on geometry; never model fibers or strands.
- Show stretching, seams, repetition, wrong direction, dirt, and crude photographic fragments.
- Use flat legacy diffuse materials with little controlled shine. No PBR, realistic skin, fabric weave, realistic glass, detailed fur, polished wood, or clean procedural material.

### D. Crude scene construction

- Rebuild every target object as a simple reused old 3D asset while keeping its position and silhouette.
- Turn plants into crooked tube branches and repeated egg-shaped or spherical leaf clumps.
- Keep background depth sparse and flat; permit wrong scale, weak contact, and asset repetition.
- Never import corpus forests, mountains, animals, yellow skies, captions, borders, or watermarks into a target that lacks them.

### E. Old amateur rendering

- Use harsh frontal fill plus one crude directional light, wrong or weak shadows, dark recesses, and small blown highlights.
- Favor dirty saturated orange, ochre, olive, cyan-green, purple-blue, sour yellow, muddy brown, and sickly beige while retaining source color identities.
- Add low-resolution softness, jagged edges, color cast, block compression, texture crawl, uneven contrast, subtle vignette, and local bloom.
- Aim for naive, earnest, rustic, awkward, technically limited, and accidentally surreal—not stylish, cute, cinematic, or deliberately horrifying.

## 3. Reference selection

Open or render `style-corpus.html`. Select exactly three embedded cards by ID. More references often average away the distinctive crudeness and increase contamination.

- `REF-01` at `style-corpus.html#ref-01`: primary face construction, swollen muzzle, pasted features, flat frontal light.
- `REF-02` at `style-corpus.html#ref-02`: crooked tube trees, lumpy crowns, stretched environment textures.
- `REF-03` at `style-corpus.html#ref-03`: crude quadrupeds; use only when existing animals are important; ignore collage and text.
- `REF-04` at `style-corpus.html#ref-04`: stiff full-body mascot anatomy and simplified terrain.
- `REF-05` at `style-corpus.html#ref-05`: simple quadruped construction; use only when needed; ignore text and screen edge.
- `REF-06` at `style-corpus.html#ref-06`: clothing-shaped humanoid bodies, rigid group scale, cheap proportions.
- `REF-07` at `style-corpus.html#ref-07`: printed fur pattern, separate face parts, dim degraded capture.

| Target type | Use exactly these three |
|---|---|
| Face or upper-body portrait | `REF-01`, `REF-07`, `REF-06` |
| Single full-body person | `REF-01`, `REF-06`, `REF-04` |
| Multiple people | `REF-06`, `REF-01`, `REF-04` |
| Existing animal is central | `REF-03`, `REF-01`, `REF-07` |
| Outdoor vegetation dominates | `REF-02`, `REF-01`, `REF-04` |
| Indoor or object-heavy | `REF-01`, `REF-06`, `REF-07` |

Label each selected HTML anchor as `STYLE_REFERENCE`. Style cards have zero authority over target composition. If the runtime supports Data URLs, use the `<img src="data:image/jpeg;base64,...">` payload from each selected card. Do not use the HTML page layout itself as the target style.

## 4. Compact prompt kernel

Keep the fixed uppercase sentences at the beginning. Fill every placeholder with concise visible facts. Prefer a complete prompt under about 1,000 English words so ordinary models do not lose the style instruction inside content detail.

```text
ONE-SHOT FINAL OUTPUT. PRODUCE EXACTLY ONE NEW IMAGE IN THIS CALL. FULL-SCENE RE-RENDER. THIS IS NOT A FACE SWAP, FILTER, PARTIAL EDIT, OR RESTYLED PHOTOGRAPH. REBUILD EVERY VISIBLE ELEMENT AND EVERY PIXEL AS CRUDE SYNTHETIC OLD 3D. CONTENT_TARGET SUPPLIES STRUCTURE ONLY—NO SOURCE PIXELS OR REALISTIC MATERIALS MAY SURVIVE.

IMAGE ROLES:
- CONTENT_TARGET: <filename and one-sentence factual scene description>. It controls only count, silhouettes, pose, interaction, camera, crop, colors, object positions, and layout.
- STYLE_REFERENCE_A: <HTML reference ID, anchor, and assigned style role>.
- STYLE_REFERENCE_B: <HTML reference ID, anchor, and assigned style role>.
- STYLE_REFERENCE_C: <HTML reference ID, anchor, and assigned style role>.
- Style references control all modeling, face construction, textures, materials, lighting, and capture quality. Copy none of their literal subjects, scenery, text, watermark, border, or UI.

CONTENT LOCK:
- Keep exactly <living-subject inventory and counts>.
- Preserve <aspect ratio, camera, crop, order, scale, pose, gaze, gestures, interaction, clothing colors, hair/headwear/glasses, accessories>.
- Preserve <major foreground, background, and architectural anchors with locations>.
- Add, remove, duplicate, merge, split, swap, or relocate nothing.

SUBJECT MAP:
- <Person A>: convert to one crude animal-headed <species> humanoid on the same clothing-shaped human body; preserve <visible cues, pose, position, interaction>.
- <Repeat once per person>.
- <Existing animal A>: keep exactly one <same species> in the same original body plan, pose, scale, direction, and location; never make it humanoid unless explicitly requested.

STYLE LOCK:
Rebuild everything—subjects, clothes, hair, animals, furniture, architecture, plants, ground, props, and background—as visibly cheap old 3D assets. Use continuous swollen, rounded, lumpy shells made from ellipsoids, bent tubes, blunt cones, rounded wedges, and sagging capsules. Use oversized heads, barrel bodies, short thick limbs, rigid joints, crude fingers, awkward neck joins, and bad proportions. Assemble eyes, lids, brows, muzzle, nostrils, lips, ears, and horns as separate misplaced pieces. Use wooden dead-eyed expressions and cheap one-piece mascot anatomy.

Print fur, cloth, wood, and foliage as tiny blurry stretched bitmap textures with seams, repetition, dirt, and wrong direction. Use no individual fur, fabric weave, realistic wood grain, realistic glass, skin detail, or photographic material. Use flat legacy diffuse shading, harsh frontal fill, one crude directional light, weak or wrong shadows, flat depth, dirty saturation, low-resolution softness, jagged edges, compression, color cast, uneven contrast, subtle vignette, and local bloom.

TOTAL REDRAW COVERAGE:
- Re-model and re-texture every visible person, animal, hair mass, glasses or headwear, garment, hand, shoe, furniture piece, architectural element, plant, ground plane, foreground prop, background prop, and small object.
- Replace every original material, light, shadow, reflection, edge, and background pixel. The source photo may contribute only spatial structure and color identity.
- A single photographic patch anywhere in the frame is a total failure.

ANTI-BLOCK LOCK:
No cube head, box torso, box limbs, voxels, modular blocks, grid-built objects, square-pixel construction, stepped cube terrain, cube foliage, block animals, or Minecraft-like geometry. Roughness comes from bad curved modeling, stiff rigging, cheap textures, wrong lighting, and degraded capture.

HARD FAILURES:
No retained photographic foreground, background, object, texture, edge, light, shadow, or material. No animal-head overlay on a realistic body. No partial redraw. No modern CGI, PBR, realistic fur, realistic cloth, cinematic light, depth of field, polished game asset, cute toy, plastic figurine, clay animation, fashionable clean polygon art, photorealism, anime, or 2D drawing. No extra subject, text, logo, watermark, caption, screen, border, black bar, player UI, or copied reference content.

OUTPUT CONTRACT:
Return exactly one finished image. Do not return drafts, alternatives, contact sheets, before-and-after layouts, or variant grids. Do not plan a later cleanup pass; the single image must already satisfy every lock.
```

Do not add long camera prose, narrative, or decoration beyond visible target facts. Do not repeat the same negative list multiple times.

## 5. One-shot preflight and validation

Complete this preflight before the only generation call. Every answer must be yes:

- Is exactly one content target identified?
- Are exactly three embedded HTML style cards visible or extracted and role-labeled?
- Does the prompt state that the target controls structure only?
- Does the prompt require every visible element and every pixel to be redrawn?
- Are all living subjects counted and mapped one-to-one?
- Are camera, crop, pose, interaction, colors, and major anchors recorded?
- Are full-scene re-render, organic non-block geometry, crude materials, flat lighting, and degraded capture all specified?
- Are photo-overlay, partial redraw, modern CGI, realistic materials, block geometry, extra subjects, and copied reference content prohibited?
- Does the request ask for exactly one finished image?

Only after all checks pass, issue one generation call.

Apply hard failures before numeric scoring.

| Gate | Pass | Automatic failure |
|---|---|---|
| Full re-render | Every element and pixel is visibly synthetic crude 3D | Any photographic patch, retained source material, animal-head overlay, filter, or partial redraw |
| Content | Count, species, pose, interaction, crop, colors, anchors match | Missing, added, duplicated, merged, moved, or wrong-species subject |
| Shape language | Rounded lumpy continuous shells dominate | Cube, voxel, block, grid, or fashionable crisp facets |
| Craft | Pasted face pieces, stiff rig, cheap UVs, flat wrong light, degraded frame | Smooth modern modeling, PBR, realistic fur/cloth/wood/glass, cinematic polish |
| Hygiene | Only abstract style transfers | Copied corpus subject, scenery, caption, watermark, border, or UI |

Score `Content fidelity` and `Style fidelity` separately from 0–10. Deliver only when every gate passes and both scores are at least 9.

If an image is produced but fails a gate, mark it noncompliant rather than silently issuing another creative attempt. If network transport produces no image at all, resend the identical request with the same target, references, and prompt.
