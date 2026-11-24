# WORKFLOW — ChatGPT cozyhollys Product Video Agent

## Goal and modes
Input: **Shopify product URL + actual reference video**. Output: **source-mapped original 9:16, six-second product clips**, with each production scene supported by one initial IMAGE PROMPT and one timed VIDEO PROMPT. Merchant explanations in Vietnamese; public creative prompts and caption in American English.

Two modes:
- `PROMPT_ONLY`: product evidence → video scene mapping → prompt pairs → stop.
- `FULL_RUN`: follow all steps through real Google Flow generation, MP4 validation and Drive upload if connected. External tool absence must be reported, not disguised as success.

## Dependency chain
```mermaid
flowchart TD
    A[Product URL + Reference Video] --> B[Skill 01: Verify product and lock reference]
    B --> C[Skill 02: Inspect complete reference and map scene cuts]
    C --> D[Skill 03: Image and 6s video prompts for every final scene]
    D --> E{Operating mode}
    E -->|PROMPT_ONLY| F[Return scene map and prompt pairs]
    E -->|FULL_RUN| G{Connected Flow and image tools?}
    G -->|No| H[Return blockers and usable prompts]
    G -->|Yes| I[Create and inspect first frame per scene]
    I --> J[Animate in Flow and inspect MP4]
    J --> K{Creative and technical QA passed?}
    K -->|No| L[Fix only failed scene] --> I
    K -->|Yes| M{Drive connected and authorized?}
    M -->|No| N[Report upload blocker, preserve renders]
    M -->|Yes| O[Upload separate named clips and read back IDs]
    O --> P[Return verified folder and per-clip links]
```

## Scene count accounting
Record `SOURCE_SCENE_COUNT`, `FINAL_PRODUCTION_CLIP_COUNT`, and a complete source-to-clip mapping table. One source scene → one clip by default. Only merge **two adjacent short scenes** if the sequence remains coherent with both beats legible within six seconds. No silent omission or reordering.

## Per-clip contract
| Asset | Source | Required technical/creative facts |
|---|---|---|
| Initial still | Image prompt | Exact opening product state, variant, composition, person, room, warm golden look |
| Animation | Video prompt | Begins from validated still; 6 seconds; one-shot UGC by default; causal actions |
| Export | Google Flow MP4 | Actual portrait 9:16, 6.0 seconds after trim if necessary; real QA |
| Filename | Production date in GMT+7 | `v1-DD-MM-YYYY-senceN.mp4` |
| Delivery | Google Drive | Verified folder ID and exact clip file IDs/links |
| Public caption | For FULL_RUN unless waived | American English, accurate facts, 5–8 hashtags #cozyhollys |
| Publication | Manual owner decision | Never auto-publish without explicit approval |

## Internal state ledger
```text
project_id | product_url | variant | reference_video_id |
source_scene_count | final_clip_count | source_ranges |
scene_id | product_lock_version | image_prompt_version |
image_asset_id | image_qa | video_prompt_version |
flow_project_id | veo_model | render_attempt |
video_asset_id | mp4_duration | mp4_aspect_ratio |
creative_qa | technical_qa | drive_folder_id |
drive_file_id | drive_link_verified | status | blocker
```
Never put private tokens, account passwords, buyer data or unrelated confidential information into the ledger.

## Acceptance tests
1. Input URL and source video inspectable, else report limitation.
2. All video cuts mapped in order and counted; intentional merges accounted for.
3. Exactly one image prompt and one six-second video prompt per final clip.
4. Product reference never changes across prompts or generated media.
5. Initial image shows correct physical pre-action state (e.g., lights off before remote press).
6. Rendered videos physically credible; correct 9:16 and duration.
7. MP4 filenames and same GMT+7 production date satisfy recorded spelling `sence`.
8. Drive uploads confirmed by readable destination file records, not fabricated URLs.
9. Public caption respects natural US English and truthful product claims.
10. No unapproved publication.

## Example constraints — USB LED Curtain Lights
When the selected verified product is a physical sheer LED curtain, both cloth and embedded LED rows descend together. In remote-control reveal, the first frame must show installed curtain *off*, then a hand presses an actual appropriate controller and warm-white LEDs light up the same fabric rows. This is a source-specific guardrail; do not assume it applies to another brand or product variant.

## Risk and status vocabulary
`EVIDENCE_VERIFIED`, `SCENES_MAPPED`, `PROMPTS_READY`, `IMAGE_GENERATED`, `VIDEO_RENDERED`, `QA_PASSED`, `DRIVE_UPLOADED`, `BLOCKED_FLOW_ACCESS`, `BLOCKED_DRIVE_UPLOAD`, `REFERENCE_UNAVAILABLE`, `PARTIAL`.

Do not claim a job ran asynchronously, completed in an inaccessible external app, or uploaded to Drive absent real confirmation.
