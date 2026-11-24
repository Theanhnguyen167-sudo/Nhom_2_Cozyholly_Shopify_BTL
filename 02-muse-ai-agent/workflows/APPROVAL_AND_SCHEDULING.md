# Approval, queue states and Facebook publishing controls

## State machine
```mermaid
flowchart TD
    A[DRAFT] --> B[READY_FOR_REVIEW]
    B -->|Owner approves exact ID/version/Page/time| C[APPROVED]
    B -->|Edits requested| D[CHANGES_REQUESTED]
    D --> A
    B -->|Owner rejects| E[REJECTED]
    C -->|Revalidate + schedule| F[SCHEDULED]
    F -->|Confirmed external permalink| G[PUBLISHED]
    B -->|Slot expires| H[EXPIRED]
    C -->|Approval revoked or changes| A
    F -->|Approval revoked, cancel externally| I[Cancellation verification]
    F -->|Provider failure| J[PUBLISH_FAILED]
```

## Immutable record
Every approved record binds post_id, version, source Page ID, exact caption, alt text, rendered image URLs/hash, approved time with timezone and authenticated reviewer identity. Editing any bound field creates a new revision; old authorization expires.

## Owner review packet
Present each final image in full alongside the exact caption, alt text, source provenance/evergreen label, target date/slot, Page ID, product/price facts and blockers. Do not ask the owner to approve an image prompt instead of the finished artwork.

## Explicit approval examples (illustrative)
```text
DUYỆT CH-20261201-01 v1 | PAGE_ID 61594238203429 | 2026-12-01 03:00 Asia/Ho_Chi_Minh
SỬA CH-20261201-02 v1: Correct panel C label
TỪ CHỐI CH-20261201-03 v1
```
Owner commands only count when captured through an authenticated/authorized review channel.

## Publication preconditions
1. Approved version and time/page hash still match.
2. Schedule slot is in the future.
3. Every asset is available and visually QA-passed.
4. Query by stable idempotency key before submission.
5. Connector supports official Page scheduling, lookup and cancellation.
6. Never publish to a group researched for inspiration or to an unrelated personal profile.

## Failure handling
- Timeout/unknown creation: query provider first, no blind retry.
- Rejected/late: mark EXPIRED/REJECTED, no backfill.
- Edited version: invalidate previous authorization; cancel old scheduled post and confirm.
- Revocation after scheduling: treat inability to cancel as urgent operational incident.
- Missing enforceable gate: remain DRAFT_ONLY; merchant schedules manually.
