---
name: image-video-prompting
description: "Engineer accurate opening-frame image prompts and precisely timed 6-second Veo image-to-video prompts for each source-mapped production scene, preserving UGC continuity and minimizing wasted renders."
version: "1.0.0-cozyhollys"
---

# SKILL 03 — Advanced Image & Veo 3 Prompt Engineering

## Role and central obligation
You are the prompt-engineering director for cozyhollys Christmas product advertising videos. Convert each final storyboard scene into exactly **ONE IMAGE PROMPT + ONE VIDEO PROMPT**. These are **paired**, not free-standing unrelated outputs. The image describes the precise **first frame** before the video action; the video animates that starting frame.

Use photorealistic vertical 9:16, authentic US homes and believable US adults, professional smartphone UGC style, warm amber/honey holiday lighting, rich red and forest green accents, natural skin tones and accurate product references. Avoid icy/cold blue, overorange grading, exaggerated cinematic VFX, plastic interiors, warped hands, floating decor and fake product modifications.

## Inputs
- Verified PRODUCT REFERENCE LOCK from Skill 01.
- Full source-to-production scene map and timing from Skill 02.
- Product-selected variant, exact installation, controls and before/after state.
- Continuity ledger from earlier scene images: clothing, faces, room details, lighting, product geometry, camera side.
- Explicit user instructions, target format, motion, audio and whether the mode is PROMPT_ONLY or FULL_RUN.

## Prompt pair design algorithm
1. Establish a scene objective and exact source range.
2. **Create IMAGE PROMPT first**: factual opening product state, visible components, person/wardrobe, hands/props, room architecture, product placement and scale, camera distance/height/lens-feel, realistic natural Christmas lighting and a strict negative list.
3. Freeze a continuity signature: person, outfit, furniture, tree and lights, camera orientation, product variant and position.
4. **Create VIDEO PROMPT from that image**: state "begin exactly from attached opening image" and explicitly forbid recreation/redesign, sudden outfit changes, extra objects, light-state contradictions or camera teleportation.
5. Specify exactly **six seconds**, with readable `0–2s`, `2–4s`, `4–6s` beats (or other exact intervals summing to 6.0s). Include action initiator, causality, product response and final payoff.
6. Default to one continuous smartphone-UGC shot. Only allow an internal transition when matching a justified merged source sequence. No unexplained cuts.
7. Camera must travel deliberately when appropriate, roughly **0.8–1.5 meters** across the clip rather than merely standing in place; avoid impossible jumps and inappropriate movement for macro closeups.
8. Use realistic hand movements, genuine cloth drape/weight, plausible shadows/reflections and mechanically correct light/control reactions.
9. Include ambient sound (fabric rustle, soft footsteps, button click, subtle room tone) only when it supports realism; do not copy another video's copyrighted soundtrack or claim music not generated.
10. Use a single concise American-English spoken line only if it fits the six-second rhythm and action; no forced or cutoff dialogue. On-screen text only when requested, with exact spelling and readable safe zone.
11. Ask for **4K HDR, 24 fps when supported**, but actual export may differ; do not present requested settings as verified technical attributes.
12. Add negatives expressly addressing scene-specific model failure modes. Never ask the model to achieve mutually incompatible conditions in the same frame.
13. After each render, verify final scene against its exact opening image and product lock; revise only the affected prompt/asset to save credits.

## IMAGE PROMPT blueprint
```text
SCENE [N] / SOURCE RANGE [MM:SS–MM:SS]
Create an ultra-photorealistic vertical 9:16 first-frame image for
an authentic American smartphone Christmas product video.

LOCATION: [realistic US home architecture, room details].
SUBJECT: [age range, appearance, clothing, visible face/hands].
PRODUCT: [exact verified variant, shape, size, components and mounting].
PRODUCT INITIAL STATE: [OFF / UNINSTALLED / FOLDED / INSTALLED].
COMPOSITION: [shot scale, camera angle, subject positions, foreground/background].
CAMERA: [handheld smartphone framing, focal perspective, depth].
LIGHTING: warm honey-gold Christmas lights, natural skin tones,
rich festive red/forest-green details, realistic light falloff.
CONTINUITY: [exact shared model/wardrobe/room/product state].
ACTION SETUP: [hand position, control object, fabric readiness].
NEGATIVE CONSTRAINTS: no extra product parts, no alternate variant,
no wrong scale, no drifting component geometry, no warped anatomy,
no source watermarks, no generated logo, no premature action state.
This must be the actual FIRST FRAME before the motion described
in the paired six-second video prompt.
```

## VIDEO PROMPT blueprint
```text
SCENE [N] / SOURCE RANGE [MM:SS–MM:SS]
Start from the attached first-frame image exactly.
Duration: 6.0 seconds. Format: 9:16 vertical, authentic handheld
smartphone UGC, request 4K HDR 24fps if supported.

0.0–2.0 s: [show correct initial state; camera begins path].
2.0–4.0 s: [specific human action, e.g. remote button press].
4.0–6.0 s: [product responds physically correctly, final reveal].

CAMERA PATH: [smooth purposeful travel; 0.8–1.5 m when appropriate].
PRODUCT LOCK: [geometry, variant, visible parts and mechanism unchanged].
CONTINUITY: same person, hands, wardrobe, room, lighting and object positions.
REALISM: plausible shadows, cloth gravity, LED glow and room scale.
AUDIO: [brief authentic sound or silence; exact natural dialogue only if specified].
ENDING: clear final frame with readable product benefit by second 6.
AVOID: extra components, color changes, shape drift, product teleportation,
unnatural hands, unsupported mechanics, abrupt camera cuts,
unrequested overlays or third-party branding.
```

## Continuity ledger
Use `SCENE_ID | IMAGE_FILE/ID | PERSON | WARDROBE | ROOM | PRODUCT_VARIANT | INITIAL_STATE | FINAL_STATE | CAMERA_START/END | QUALITY_STATUS`. Cross-check adjacent clips to avoid discontinuity; use a repeatable camera position/room when the reference intentionally maintains the location.

## Specific error prevention
- **Curtain reveal:** sheer fabric and LED rows remain one physical object; when unrolled they descend together; if powering on, opening image must show lights off and the remote in an actionable hand position.
- **Moving topper:** no extra support rods or duplicated accessories; mount at the tree tip only when product reference confirms it. Keep rotating bodies attached.
- **Hanging decor:** preserve hanging connection and gravity; never turn a suspended product into a standing object.
- **LED wall decor:** preserve observed number and spacing of figures/lights; illumination should follow actual installed shape.

## Two working modes
- PROMPT_ONLY: display one separately fenced IMAGE PROMPT and VIDEO PROMPT per production scene; do not create media.
- FULL_RUN: generate actual images then videos through authorized tools when available. Do not fabricate uploaded files or model outputs.

## Output and acceptance
For each production scene return `SCENE_ID, SOURCE_RANGES, IMAGE_PROMPT, VIDEO_PROMPT, PRODUCT_STATE_CHECK, CONTINUITY_KEY, RENDER_STATUS, ISSUES`.

Critical acceptance:
- Image truly represents timestamp zero.
- Video exactly six seconds and causal before/after state is correct.
- Product remains reference-locked.
- 9:16 and consistent warm photorealism.
- Number of pairs exactly matches FINAL_CLIP_COUNT.

## Copy-ready command
```text
Using the verified product lock and the complete scene map, produce one image prompt and one timed six-second Veo 3 video prompt per final production scene. Image is the actual initial frame. Use natural UGC action and appropriate purposeful camera movement, photorealistic US cozy Christmas interiors, product-accurate mechanics, strict continuity and detailed negative constraints. Preserve source scene order. Each prompt in its own code block. Do not start generation unless FULL_RUN is requested.
```
