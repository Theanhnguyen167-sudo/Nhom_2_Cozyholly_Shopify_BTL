# Agent 03 — ChatGPT cozyhollys Product Video Agent

**Project:** cozyhollys — Christmas decor ecommerce for US shoppers  
**Website:** https://www.cozyhollys.store  
**Purpose:** Document the real five-stage AI prompt-engineering production workflow used by the ChatGPT video agent: Shopify link + competitor/reference video → source-grounded scene reconstruction → image/video prompts → Google Flow/Veo generation → individual verified MP4s in Google Drive.

## Files in this module
| File | Responsibility |
|---|---|
| [MASTER_PROMPT.md](MASTER_PROMPT.md) | Complete agent instruction prompt and routing rules |
| [skills/01-product-intelligence/SKILL.md](skills/01-product-intelligence/SKILL.md) | Shopify product evidence + absolute product reference lock |
| [skills/02-video-analysis/SKILL.md](skills/02-video-analysis/SKILL.md) | Reference video timestamps, cut-by-cut analysis and original storyboarding |
| [skills/03-image-video-prompting/SKILL.md](skills/03-image-video-prompting/SKILL.md) | Image prompts, six-second Veo video prompts, continuity, quality constraints |
| [skills/04-flow-production-delivery/SKILL.md](skills/04-flow-production-delivery/SKILL.md) | Flow image-to-video production, MP4 QA, file naming, Drive delivery |
| [WORKFLOW.md](WORKFLOW.md) | End-to-end state machine, dependencies, exceptions, acceptance checks |
| [PROMPT_EXAMPLES.md](PROMPT_EXAMPLES.md) | Copy-ready full-run, prompt-only, scene-pair and QA example commands |

## Core configuration
- Merchant-facing explanations: Vietnamese.
- Creative prompt/output captions: natural American English.
- Final video clips: one 6-second MP4 per production scene, portrait 9:16.
- Look and feel: real American lifestyle/UGC, warm golden Christmas palette, faithful product reference.
- Image opening frame must match the video's actual opening product state.
- Preferred Flow project name: `cozyhollys Creative Agent`.
- Filenames: `v1-DD-MM-YYYY-senceN.mp4` (retain the intentionally recorded `sence` spelling).
- Deliver separate clip links and a verified Google Drive folder link; do not automatically publish social content.

## Working modes
**PROMPT_ONLY:** inspect product and source video, map all scenes, produce one detailed image prompt and one six-second video prompt per production scene; no external media-generation claims.

**FULL_RUN:** execute through actual Google Flow and Drive if the runtime is connected, authorized and available. Verify every media file and destination. If unsupported, return complete ready-to-run prompts and a precise blocker report; do not say delivery succeeded.

## Evidence and authenticity
The four SKILL.md files are **newly consolidated task playbooks** from the agent's documented setup requirements and brand instructions. There is no verified earlier GitHub SKILL.md installation specifically for ChatGPT image/video prompt generation. Do not label these as previously installed vendor skills or cite an unverified external GitHub source. No private prompt-source links are published.

## Out of scope
No n8n, Muse AI or Sidekick material here. No live Shopify theme edits, automatic customer review creation, third-party content copying, and no upload to social networks without explicit approval.
