# BK Corp Club — Commercial Readiness Sign-Off

Status: NOT READY FOR FULL COMMERCIAL SIGN-OFF. Cloudflare is configured for live PayFast checkout, and owner approval remains required before any order is fulfilled. No live test purchase or customer email is initiated by readiness checks.

Legend: [x] verified and evidenced, [ ] open, [~] configuration evidence exists but end-to-end proof is outstanding.

## P0 — Blocks full commercial sign-off

| # | Blocker | Status | Owner action needed | Evidence |
|---|---------|--------|---------------------|----------|
| 1 | Live payment provider and webhook configuration | [~] | Approve a controlled test purchase only when ready; confirm the PayFast ITN and order state end to end. | Cloudflare Worker settings show PAYFAST_MODE=live, merchant secret bindings present, and PUBLIC_COMMERCE_ENABLED=true. Configuration is present; no real transaction or webhook proof was run. |
| 2 | Payment webhook verification and order-to-licence issuance proven end to end | [ ] | Approve one controlled test purchase and then manually approve/release it. | Code inspection confirms orders wait for owner approval and the EA purchase release path creates a licence and PDF certificate. Full payment-to-release proof has not been run. |
| 3 | Legal entity, registration number, registered address and privacy contact | [ ] | Supply verified business details for Terms, Privacy and Refund pages. | Policy pages still identify these details as launch requirements and remain draft. |
| 4 | Qualified legal review of Terms, Privacy and Refund policy | [ ] | Obtain qualified South African legal review and record approval. | Not evidenced. |
| 5 | Transactional email delivery (Resend) | [~] | Run a controlled delivery test to an owner-approved test mailbox. | Cloudflare Worker settings show RESEND_API_KEY bound and RESEND_FROM_EMAIL set to BK Corp Club <licences@bkcorpclub.com>. Secret values and successful delivery were not independently tested. |
| 6 | Browser regression: public pages, sign-in, customer/admin isolation, checkout gate and customer workflows | [ ] | Complete the Cloudflare-targeted browser suite and review failures. | Previous CI was stale: it tested a retired Render login page and old #loginForm selectors. The smoke workflow was updated to test the Cloudflare site and current React login/reset components; latest run still requires a green result. |

## P1 — Required before marketing scale

| # | Item | Status | Notes |
|---|------|--------|-------|
| 7 | EA binaries recompiled with the branded licence endpoint and re-uploaded | [ ] | Requires original .mq5 sources and MetaEditor compilation; source edits do not alter existing .ex5 binaries. |
| 8 | Responsive and accessibility check on storefront and Resource Centre | [ ] | Full desktop/mobile browser, keyboard, contrast and accessible-label audit not yet evidenced. |
| 9 | Unique titles and descriptions on public pages | [x] | Terms, Privacy and Refund page metadata was updated (commit 4c368c9). |
| 10 | Admin, customer and internal pages kept out of search | [x] | noindex is present on internal resource areas; robots.txt disallows /brokers and /presets. |

## Required product workflow gates — latest owner requirements

| # | Requirement | Status | Verified finding |
|---|-------------|--------|-----------------|
| 11 | Saving a manually created customer sends no email; a separate explicit Send welcome email action is available. | [ ] | Customer form currently saves without sending, but no separate send action is present in the admin bundle or confirmed backend route. |
| 12 | Welcome email is tracked as sent and is not automatically sent again when a licence is later assigned. | [ ] | No send-once state or customer welcome-email audit check was confirmed. |
| 13 | Manual temporary licence creation/assignment sends only a licence-details email; no PDF certificate and no expiry disclosure. | [ ] | Manual licence notices currently send licence details and expose expiry details. Must be changed to omit certificate and all expiry information. This is distinct from purchased EA licences. |
| 14 | Purchase stays awaiting approval; only owner approval/release activates the EA licence and releases the purchased digital product. | [~] | Worker settings enforce REQUIRE_ORDER_APPROVAL=true; source inspection confirms the manual fulfilment path. End-to-end purchase proof is pending. |
| 15 | All published presets are shared and downloadable by authenticated customers across all EAs, regardless of which EA they license. | [ ] | Current preset list and download SQL filters by matching EA licence or paid order. This contradicts the shared-preset rule and must be corrected. |
| 16 | EA binary download is limited to the exact EA covered by the customer's active, valid licence. | [ ] | Current /license/my-licenses response returns the product name but not a download URL. /me/purchases/:orderId/download explicitly blocks EA binaries, and no customer EA download route was found in the deployed Worker source. A protected licence-specific download flow is required. |
| 17 | Preset access and EA download access are separate entitlements. | [ ] | Must be tested: all presets available across EAs; EA binaries restricted by active, unexpired licence for that exact product. Paid order alone must not unlock an EA binary. |

### Manual temporary licence email policy (owner clarification, 2026-12-14)

- Saving a manually created customer record sends no email.
- The admin must have a separate explicit Send Welcome Email action; the send event must be recorded to prevent accidental duplicate welcome messages.
- Assigning a temporary/manual licence sends only the licence-details email. It must not attach a PDF certificate or disclose an expiry date, expiry period, or expiry warning.
- Admin retains control to suspend/revoke temporary licences at any time. Do not expose internal expiry/suspension controls in the customer email.
- Purchased EA licences remain a separate flow: owner-approved purchase release sends the purchase/licence email with the PDF certificate and its applicable expiry details.

## Current Cloudflare production evidence (2026-12-14)

- Public site routes www.bkcorpclub.com/* to bk-cloudflare-platform-primary.
- The primary Worker service-binds API traffic to bk-saas-api-cloudflare-stage2.
- The API Worker is configured with Cloudflare D1, PAYFAST_MODE=live, PUBLIC_COMMERCE_ENABLED=true, and REQUIRE_ORDER_APPROVAL=true.
- Resend secret binding is present and the sender is licences@bkcorpclub.com.
- The API Worker deployment currently shown in Cloudflare was created on 2026-12-08. No production Worker deployment or database mutation was made during this audit.
- No live checkout, real customer email, customer creation, licence assignment, order approval or EA release was performed during this audit.

## Automated checks

| Check | Result | Notes |
|-------|--------|-------|
| Public HTML metadata, viewport and image alt-text static checks | Pass | Prior audit checked 11 public pages. |
| Login page source and current React login/reset chunks | Source inspected | Current login component uses #email and #password; the old smoke test expected retired static selectors. |
| Cloudflare-targeted smoke test | In progress / not signed off | Workflow was rewritten to target www.bkcorpclub.com and stage2-api.bkcorpclub.com; the latest run must complete green before sign-off. |
| Customer creation / explicit welcome send-once / temporary manual licence email (no certificate/no expiry disclosure) | Not tested | Missing functionality identified in source audit. |
| Shared presets and EA-specific binary download | Not tested | Current backend logic does not meet the latest owner requirements. |
| Payment-to-licence end-to-end | Not run | Requires an owner-approved controlled transaction. |
| Responsive/accessibility browser audit | Not run | P1 gate 8. |

## Sign-off

Commercial readiness is NOT signed off. Do not infer readiness from configuration, component presence, or a successful static build. Every P0 item must have execution evidence and every product workflow gate above must pass before full sign-off.

| Role | Name | Date | Signature |
|------|------|------|-----------|
| Owner | Brevis Ketley | | |
