# BK Corp Club EA Licensing Frontend — Release Gate

A frontend gate is GREEN only after the real browser/API flow has been executed successfully against the intended Cloudflare production or isolated test backend. Component presence and static source checks are not sufficient.

## Frontend gates

- [ ] Customer signup/login E2E
- [ ] Admin login and protected-route E2E
- [ ] Checkout initiation, success and cancel handling
- [ ] Checkout remains awaiting approval until the owner releases it
- [ ] Licence display from the real backend
- [ ] EA download entitlement enforcement
- [ ] Renewal flow
- [ ] Admin customer management
- [ ] Admin licence creation and assignment
- [ ] Activation/session visibility
- [ ] Error handling for expired, suspended and revoked licences
- [ ] API authentication, authorization and tenant isolation verified
- [ ] No frontend flow depends on mocked licensing state
- [ ] Production build succeeds
- [ ] Production deployment verified
- [ ] Full frontend regression passes
- [ ] Responsive/mobile and accessibility audit passes

## Required customer, email and licence acceptance tests

- [ ] Manually saving a customer record sends no welcome email.
- [ ] Customer detail/admin view has a separate explicit Send welcome email action.
- [ ] Sending a welcome email records a sent state/audit event and marks it complete.
- [ ] Assigning a temporary licence after the welcome email has been sent does not send another welcome email.
- [ ] A temporary licence can be suspended/revoked by an admin without customer-facing expiry disclosure.
- [ ] Manual temporary licence assignment sends only the licence-details email; no PDF certificate is attached.
- [ ] Manual temporary licence email contains the assigned customer, exact EA/product and licence key, but no expiry date, expiry period or expiry warning.
- [ ] Manual temporary licence assignment activates the assigned licence and sends the licence-details email, while keeping expiry and suspension controls admin-only.
- [ ] Owner-approved purchased EA licence release remains separate and sends its PDF certificate with the applicable expiry details.
- [ ] Purchase payment alone does not activate a licence or unlock an EA download.
- [ ] Owner approval/release creates or activates the purchased EA licence and sends the certificate email.
- [ ] Digital purchases are released only after owner approval.
- [ ] No customer email is sent during automated tests; use an isolated test mailbox and test records.

## Preset and EA download entitlements

- [ ] Every published preset is available to every authenticated customer, independent of EA licence ownership.
- [ ] Preset list and preset download do not require a paid order or EA licence.
- [ ] A customer with an active, unexpired licence can download only the EA binary for that exact licensed product.
- [ ] A customer cannot download another EA's binary.
- [ ] A paid order without owner release does not unlock an EA binary.
- [ ] Suspended, expired, revoked, cancelled or otherwise invalid licences cannot download EA binaries.
- [ ] Customer API responses never expose raw storage URLs or unprotected EA binary locations.
- [ ] Admin-only file upload and product management remain unavailable to customer roles.

## Rules

- Do not mark a gate GREEN because a component exists.
- Execute the real API/browser path and capture pass/fail evidence.
- Backend contract changes require frontend regression.
- Do not run a live payment or send a real customer email as part of automated readiness tests.
- Do not change unrelated layout, branding, assets, brokers, competition, leads or chatbot behavior while closing these release gates.
- Preserve customer records, licence history, activation history, order history and payment records.

## Existing visual, security and onboarding gates

- [ ] Latest storefront bundle/style deployment is live.
- [ ] All four EA cover SVGs load without 404s.
- [ ] Customer Resource Centre requires a valid session and handles expired sessions safely.
- [ ] Admin controls are hidden from customer role and backend enforces admin authorization.
- [ ] Responsive layout, keyboard navigation, contrast and accessible labels tested in browser.
- [ ] Product cards display the correct cover for each EA and preserve pricing/checkout behavior.
- [ ] Protected EA download flow works with backend entitlements; no raw URL leaks to non-admin API responses.
- [ ] Customer/admin authenticated browser tests pass.
- [ ] Presets, broker referrals, support tickets and email templates function end-to-end.
- [ ] Legal entity, registration/address and privacy contact verified and published.
- [ ] Terms, Privacy and Refund pages reviewed by qualified counsel for South Africa and target markets.
- [ ] Required checkout consent checkbox is tested in a browser and records consent where required.
- [ ] All policy links resolve on desktop and mobile.
- [ ] MT5 illustrated guide assets load; written steps and exact URL remain readable when images are blocked.
- [ ] Production payment provider configured and end-to-end tested before treating checkout as commercially verified.
