# Muse AI — production and acceptance quality checklist

These are **proposed tests**, not proof that Muse or Facebook are configured or operational.

## Content & research
- [ ] Verified Facebook sources only; original links and observed metrics are saved.
- [ ] Missing metrics shown as null; no false 'viral' claim.
- [ ] New art/copy does not copy another creator's recognizable work.
- [ ] Exactly three distinct proposed daily angles; freshness/variety check.
- [ ] Correct cozyhollys spelling and natural American English.
- [ ] One meaningful first-line hook and context-appropriate CTA.
- [ ] Five to eight relevant hashtags, with #cozyhollys.
- [ ] Product, price, stock and promotion claims match verified sources.

## Image
- [ ] Final actual image exists; correct 4:5 1080x1350 or approved format.
- [ ] Four-panel = correct 2x2 cells; five-panel = readable hero + 4 supporting.
- [ ] Mobile crop/safe area checked.
- [ ] Warm golden festive palette and believable US home/people.
- [ ] Product geometry, parts and light/variant behavior accurate.
- [ ] Official supplied logo exactly composited, not AI-redrawn.
- [ ] On-image text spellchecked, clearly readable, not warped or cut off.
- [ ] No distortions of hands/fabric/architecture.
- [ ] Exact image asset/version in approval packet matches intended publication.

## Security/publishing acceptance scenarios
| Test | Required result |
|---|---|
| No owner approval | 0 external scheduled/published posts |
| Approve only post 1 v1 | Posts 2 & 3 remain unscheduled |
| Edit approved caption/image/time/Page | Version increments and approval invalidates |
| Unapproved missed time | EXPIRED; no surprise late post |
| No Facebook source access | Transparent evergreen fallback |
| No official logo | Branded final blocked; unaffected text drafts continue |
| Simulated schedule timeout | External lookup before retry; no duplicate |
| Revoke approved scheduled post | Cancellation confirmed or urgent failure |
| Page destination mismatch | BLOCKED; never auto-select another Page |
| No secure approval integration | DRAFT_ONLY, no autonomous publishing |

Use mock/test environment for preactivation. Any real live-post test needs additional explicit approval for the exact post, Page and time.

## Test evidence report
Record TEST_ID, environment, actual observed result, timestamp, tools used, screenshot/link, PASS/FAIL/NOT_RUN and remediation. Do not mark tests passed by evaluating only the prompt text.
