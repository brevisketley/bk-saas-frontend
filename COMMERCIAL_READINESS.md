# BK Corp Club — Commercial Readiness Sign-Off

Status: NOT READY. Live checkout must stay disabled until every P0 item below is signed off.

Legend: [x] done and evidenced, [ ] open, Owner = action needed from Brevis.

## P0 — Blocks any paid sale

| # | Blocker | Status | Owner action needed | Evidence |
|---|---------|--------|---------------------|----------|
| 1 | Live payment provider (PayFast or Yoco) | [ ] | Provide merchant credentials and set PAYFAST_MODE=live (or Yoco keys). Confirm the webhook URL. | Backend preflight reports no production rail. Stripe is test mode only. |
| 2 | Payment webhook verification and order-to-licence issuance proven end to end | [ ] | Approve one controlled test purchase after #1 is live. | Not yet run. |
| 3 | Legal entity, registration number, registered address and privacy contact | [ ] | Supply the details for the Terms, Privacy and Refund pages. | Pages are marked draft. |
| 4 | Qualified legal review of Terms, Privacy and Refund policy | [ ] | Engage counsel for the South African jurisdiction. | Not started. |
| 5 | Transactional email delivery (Resend or equivalent) | [ ] | Provide the sending API key and verified domain. | Password recovery reports Resend not configured; CI browser test fails. |
| 6 | Browser regression: checkout gate, terms checkbox, sign-in, customer isolation | [ ] | None (can be run once #1 and #5 are in place). | Not yet run. |

## P1 — Required before marketing

| # | Item | Status | Notes |
|---|------|--------|-------|
| 7 | EA binaries recompiled with the branded licence endpoint and re-uploaded | [ ] | Requires MetaEditor. Source edits do not change existing .ex5 files. |
| 8 | Responsive and accessibility check on storefront and Resource Centre | [ ] | Not run. |
| 9 | Unique titles and descriptions on public pages | [x] | Terms, Privacy and Refund pages fixed (commit 4c368c9). |
| 10 | Admin, customer and internal pages kept out of search | [x] | noindex on brokers, presets, resources; robots.txt now disallows /brokers and /presets. |

## Sign-off

Status as of 2026-12-14: 0 of 6 P0 blockers complete. Items 9 and 10 are complete. Sign-off is NOT granted. The owner signs only after every P0 row has evidence.

| Role | Name | Date | Signature |
|------|------|------|-----------|
| Owner | Brevis Ketley | | |

Sign-off is valid only when every P0 row is [x] with evidence in the Evidence column.

## Automated checks run (2026-12-14)

| Check | Result | Notes |
|-------|--------|-------|
| lang attribute, viewport meta, image alt text on public pages | Pass | 11 public pages checked statically. |
| `<h1>` in static HTML | Inconclusive | Several pages have no h1 in the static HTML; they may render it in JavaScript. Needs a browser check (item 6). |
| Checkout gate in the bundle (feature flag for live checkout) | Not found | Storefront "Buy now" buttons link to `/buy#education`. Nothing in the bundle disables them while payments are unconfigured. Owner decision needed: hide the buttons or show an "unavailable" message until item 1 is done. |
| Launch-draft notice on policy pages | Visible | The live bundle contains a "working draft / before live checkout is enabled" notice. Remove it once item 3 and 4 are complete. |
| Live `/buy` purchase flow | Unverified | The static fetch cannot run the app, so no purchase controls were visible. Needs a browser check. |
| Metadata accuracy | Unverified | The fetch summary and the repo disagree on some meta descriptions. Confirm in a browser before relying on them. |

Next action: owner decides how checkout is gated before payments are live (see the checkout row above).

## CI status (2026-12-14)

- `pages build and deployment`: passing on every push.
- `Frontend Live Smoke Test`: failing since at least 2026-12-04, before the readiness changes.
  - Cause: the test still expects the retired static login page (`login-v2.js`, `#loginForm`, `#message`, `#submit`). The React login has no `#loginForm` and `login-v2.js` no longer exists.
  - The test is stale, not the site. Rewriting it needs a browser run against the live app to confirm the new selectors and the invalid-credentials message. I did not guess them, to avoid a false pass.
  - Owner or next agent: run the rewrite with a browser, then confirm the job is green before sign-off.
