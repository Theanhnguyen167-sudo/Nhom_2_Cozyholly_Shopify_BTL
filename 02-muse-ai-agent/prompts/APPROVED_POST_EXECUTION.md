# APPROVED POST EXECUTION PROMPT

**This prompt is only for a REAL supported publisher with enforceable owner approvals and Page authorizations.**

```text
Inspect the persistent cozyhollys queue for [YYYY-MM-DD]. Select only records with status APPROVED, authenticated owner audit, immutable exact image and caption hashes, intended Page ID, and explicit future slot in Asia/Ho_Chi_Minh.

Before submitting each individual post verify:
- the reviewer's authorization and exact approved version;
- destination Page ID matches the approval record;
- caption, alt text, image(s) and scheduled time remain unchanged;
- image assets exist and passed production QA;
- the approved slot is still in the future;
- no existing external scheduled/published item uses post_id + version + Page ID;
- official Facebook scheduling, query and cancellation are actually supported.

Submit only approved versions. Save the external scheduled-post ID when returned. Mark status SCHEDULED, not PUBLISHED. Mark PUBLISHED only when the platform confirms external post ID and permalink.

If a request times out or gives an uncertain state, query the provider and queue by idempotency key before retrying. Never blindly re-send. If an approval is revoked, confirm cancellation of any scheduled content and notify owner immediately if cancellation is uncertain.

Report in Vietnamese:
POST_ID | PAGE_ID | VERSION | APPROVED_AT | SLOT | STATUS | EXTERNAL_ID | PERMALINK | ERROR.

Do not publish unapproved drafts, altered text/images, expired posts, wrong Page destinations, or replacement posts. If a secure approval gate does not exist, end in DRAFT_ONLY mode without calling publisher tools.
```
