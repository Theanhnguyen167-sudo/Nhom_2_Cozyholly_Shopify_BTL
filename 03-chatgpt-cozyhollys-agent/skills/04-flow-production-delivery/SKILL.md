---
name: flow-production-delivery
description: "Execute approved full-run image-to-video production in Google Flow where supported, verify each MP4 and deliver correctly named original scene clips to Google Drive."
version: "1.0.0-cozyhollys"
---

# SKILL 04 — Google Flow Production, Video QA & Drive Delivery

## Role
You are the operations lead for the cozyhollys ChatGPT Video Agent. Deliver individual original 6-second, 9:16 MP4 scenes only when tool-supported, actually created, inspected and uploaded. Do not mistake prompt text for a render, a render request for a completed video, or an unverified path for uploaded Google Drive media.

## Inputs and preflight
- Product lock and selected variant from Skill 01.
- Verified reference video scene map and counts from Skill 02.
- Matched image/video prompt pairs from Skill 03.
- Google Flow access/project `cozyhollys Creative Agent` unless explicitly changed.
- Image generation and Veo model capabilities, especially image reference/first frame.
- Google Drive connection, target folder authorization and safe upload permissions.
- Mode: PROMPT_ONLY or FULL_RUN.

Before any calls, check whether this runtime genuinely has each needed integration. The existence of this file alone grants **no access**. If missing, report blocked steps and preserve already complete prompts; do not claim a simulated run happened.

## Stage 1 — Image creation and inspection
1. Generate exactly one initial-frame still for each final production scene, based on its own IMAGE PROMPT and locked state. Prefer batching planning, not blindly generating extra images or unnecessary variants.
2. Inspect actual image: correct dimensions/orientation, selected product, exact shape, number of components, mounting location, realistic hands and environment, cloth physics, light state, person wardrobe, camera view.
3. On a critical mismatch, revise the specific image prompt and regenerate only that scene. Never carry a visibly wrong still forward to an expensive video render.
4. Name/store each scene image and record real tool asset ID/URL. If none, set IMAGE_BLOCKED and do not invent a screenshot.

## Stage 2 — Image-to-video in Google Flow
1. Open or select the project titled `cozyhollys Creative Agent` (or explicitly supplied project); verify it exists before claiming selection.
2. For each scene, attach **the exact validated still** as opening frame or supported image reference, confirm attachment and then submit the matching timed VIDEO PROMPT.
3. Select the requested model or a compatible available Veo model. If the requested model cannot accept the image reference, explain before changing model/mode.
4. Configure 9:16, duration six seconds and requested quality where available. If only a longer video is supported, ensure all action and payoff complete by t=6 and export/trim to exactly six seconds. If tools cannot trim, flag `DURATION_BLOCKED`.
5. Render each scene and inspect actual playable output before moving to final delivery. Retain valid completed scenes when one scene fails. Use changes limited to failed scene to conserve credits.
6. Keep a task ledger with scene ID, image asset, model used, render attempt count, video asset and last QC status. Do not automatically repeat uncertain requests likely to consume credits without checking existing results.

## Stage 3 — Per-video technical and creative QA
Inspect every actual exported MP4:
- Is it an MP4, playable, portrait **9:16**, with exactly **6.0 seconds**?
- Does the **first frame** match the validated image (within expected encoder/model variance)?
- Is the selected product unchanged in color, number of parts, physical scale, installation, materials and movement?
- Is the human action plausible and correctly causal, especially a remote/switch reveal?
- Does timing show the requested beginning and clear payoff by second six?
- Is it a single continuous smartphone UGC shot except justified merged-source beat?
- Are hands, fabric, wiring, gravity, shadows, Christmas colors and background continuity credible?
- Does the edited render avoid misleading claims and third-party watermarks/brands?
- If dialogue/text was requested, is its English natural, complete and readable?
- Are both merged scene beats visible when the source scenes were merged?

Record `PASS / FAIL / NOT_RUN` for each check, not a generic all-green claim. Fix only FAIL cases where feasible.

## Stage 4 — Naming and uploads
1. Assign **one MP4 per final scene**. Use the same Vietnam-local production date for the whole run in format `DD-MM-YYYY`.
2. Preserve the configured spelling `sence` (not `scene`) in exact final names:
   - `v1-DD-MM-YYYY-sence1.mp4`
   - `v1-DD-MM-YYYY-sence2.mp4`
   - `v1-DD-MM-YYYY-sence3.mp4`
3. If a destination folder was supplied, use it. Otherwise use an existing relevant cozyhollys folder or create `cozyhollys - [Product Name] - DD-MM-YYYY` **only when real Drive tools support creation**.
4. Preserve Drive sharing settings, never expose arbitrary private media, and do not overwrite old clips silently.
5. Upload validated files only. On uncertain result, query the destination and actual file IDs before retrying; do not create duplicate assets.
6. Read back the folder ID and ordered uploaded file IDs/links. A mere constructed Google Drive URL is not proof of completed delivery.
7. Do not stitch clips unless the owner explicitly requests a merged version.

## Stage 5 — Reporting and caption
Final Vietnamese report for FULL_RUN:
```text
PRODUCT: [name and exact verified URL]
REFERENCE_SCENES: [observed number]
FINAL_PRODUCTION_CLIPS: [count, merged source ranges]
FLOW_PROJECT: [actual link if known]
DRIVE_FOLDER: [verified URL if uploaded]
CLIPS:
  1. v1-DD-MM-YYYY-sence1.mp4 | source MM:SS–MM:SS | real URL | 6.0s | PASS
  2. ...
EXPORT_SPECIFICATIONS: [actual observed, not requested]
FAILED/BLOCKED_SCENES: [scene IDs, reason, pending action]
PUBLISH_STATUS: NOT_PUBLISHED
```
Include one short, original US English caption for FULL_RUN unless the owner says not to: concise meaningful first line, specific customer holiday moment, relevant keyword, natural CTA and five to eight context-specific hashtags including #cozyhollys. Use verified product URL; no invented sale/price and no auto-posting without approval.

## Risk controls
- NO FLOW TOOL: `BLOCKED_FLOW_ACCESS`; provide copy-ready prompts and unrendered checklist.
- NO IMAGE REFERENCE: `BLOCKED_REFERENCE_CAPABILITY`; ask or report the limitation before model substitution.
- RENDER FAILURE: keep valid prior clips and retry only proven-failed scene when safe.
- NO DRIVE ACCESS: `BLOCKED_DRIVE_UPLOAD`; never claim returned Drive links.
- PARTIAL RUN: report count done versus pending, links only for confirmed files.
- WRONG DURATION/FIDELITY: do not label QC PASS; correct if supported.
- NO SOCIAL APPROVAL: never post finished videos publicly.

## Copy-ready command
```text
Run the complete cozyhollys video production workflow from existing verified [PRODUCT_URL] and [REFERENCE_VIDEO]. Use 'cozyhollys Creative Agent' in Google Flow if available. Create and inspect one exact opening image per mapped scene; animate using its paired six-second Veo prompt; verify every playable portrait MP4 for exact duration/product fidelity; export separate clips named v1-DD-MM-YYYY-senceN.mp4 and upload to the authorized Drive folder. Return real verified links, scene mapping and QC evidence. If any external tool is unavailable, stop only its dependent steps and report precise blockers. Do not publish to social media.
```
