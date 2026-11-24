# Muse — Persistent Content Queue Data Contract

This document defines a **schema**, not an existing Google Sheet or database. Do not write secrets to the queue.

## Required fields
```text
post_id | target_date | slot_time | timezone | page_id | pillar | format | source_url | source_observed_at | source_evidence_status | source_metrics_json | original_angle | caption | alt_text | text_overlay | image_prompt | image_asset_url | image_asset_hash | logo_asset_url | version | content_hash | status | reviewer_id | reviewed_at | approved_at | approved_slot | scheduled_external_id | published_external_id | permalink | last_error | updated_at
```

## Example record — DRAFT only (fictional demonstration, not a real scheduled post)
```json
{
  "post_id": "CH-20261201-01",
  "target_date": "2026-12-01",
  "slot_time": "03:00",
  "timezone": "Asia/Ho_Chi_Minh",
  "page_id": null,
  "pillar": "community",
  "format": "4-panel single image",
  "source_url": null,
  "source_evidence_status": "evergreen fallback",
  "original_angle": "Which Christmas decorating aesthetic fits your home?",
  "caption": null,
  "image_asset_url": null,
  "image_asset_hash": null,
  "version": 1,
  "content_hash": null,
  "status": "DRAFT",
  "reviewer_id": null,
  "approved_at": null,
  "scheduled_external_id": null,
  "published_external_id": null,
  "permalink": null
}
```

## Integrity rules
- Null means unknown, not 0.
- Persist versions and exact hashes; owner approval attaches to one immutable media/caption/Page/time combination.
- Page ID is required before activating review and publishing.
- Prohibit publication from an editable 'approved' spreadsheet cell unless a verified security gate validates reviewer and hashes.
- Idempotency key: `post_id + version + page_id`.
- Do not overwrite confirmed external IDs or fabricate permalinks.
- Owner reviewer contact details and private customer information must not be included in public content.
