# BK Corp Club Trader Rewards — Entry Workflow Specification

**Status:** Draft implementation specification. No live campaign-entry endpoint is currently verified.

## Campaign configuration

- Campaign: BK Corp Club Trader Rewards
- Cadence: monthly
- Intended broker partners: Exness, Deriv, ThinkMarkets
- Monthly winner count: 8
- Prize allocation: 1 x 12-month licence; 2 x 6-month licences; 5 x 1-month licences
- Intended EA catalogue: BK Corp Club EA; Brevo Quantum EA; Gold Quantum Sniper EA; BTC Quantum Velocity EA
- Public route: /trader-rewards

## Entry lifecycle

1. Visitor reads the published rules and selects an approved entry method.
2. Visitor submits name, email, phone, country, preferred broker (optional where applicable), entry method and the minimum verification reference required by that route.
3. Server validates campaign status, date window, age declaration, required fields, consent state, rate limits and duplicate-entry policy.
4. Server creates a unique entry reference and stores an immutable timestamped entry record.
5. Status begins as PENDING_VERIFICATION when the selected route requires referral confirmation; otherwise FREE_ENTRY_PENDING_REVIEW.
6. Admin verifies the evidence without requesting passwords, broker login credentials, account access, balances or trading statements.
7. Admin changes status to QUALIFIED or REJECTED with a reason code and audit record.
8. At close, the system freezes the qualified-entry set, exports a hash/checksum snapshot and prevents edits to the draw population.
9. An authorised administrator records the draw event, method, witness/auditor details, timestamp, selected entry IDs and evidence.
10. Winners are marked SELECTED_PENDING_CONTACT; after eligibility and contact verification they become WINNER_CONFIRMED.
11. Prize allocation is recorded. Licence issuance is a separate owner-approved operation and must use the existing licence workflow. No automatic EA file delivery.
12. Retain competition records for the legally prescribed period; apply a documented deletion/anonymisation schedule thereafter.

## Minimum data model

- id (opaque UUID)
- campaign_id
- entry_reference (unique public reference)
- created_at (server timestamp)
- full_name
- email
- phone
- country_code
- age_attestation (minimise sensitive data; collect identity documents only if legally necessary)
- entry_method (FREE_ALTERNATIVE or BROKER_REFERRAL)
- broker_id (nullable; allowlisted values only)
- referral_reference (nullable; never collect broker password or authentication secrets)
- status
- status_reason
- privacy_notice_version
- rules_version
- marketing_consent (separate boolean, default false)
- marketing_consent_timestamp (nullable)
- verification_actor and verification_timestamp
- audit events for every status change

## Required controls

- Server-side validation; client-side validation is supplementary only.
- CSRF protection where cookie sessions are used, rate limiting, spam controls and email verification.
- Encrypt personal information at rest where supported; restrict admin access by role; log access and changes.
- No broker passwords, trading passwords, API keys, one-time passwords, account balances or trading history.
- No required deposit, trade, EA purchase or paid entry. The free alternative route must have equivalent odds and be described in the final rules.
- Separate, optional, unticked marketing consent. Entry must not depend on marketing consent.
- No exposure of entrant data in public APIs, page source, logs or client-side storage.
- Admin-only export and draw controls; immutable draw audit record.
- Licence award remains separate from campaign qualification and requires explicit owner authorisation.

## Integration plan and blockers

1. Reuse the existing Broker administration/referral integration for approved broker records and referral URLs. Do not hardcode or invent affiliate URLs in the public page. Confirm the exact route/schema and ensure the current partner approval status before surfacing each broker CTA.
2. Inspect backend route and database conventions, then implement a dedicated campaign-entry model and public entry endpoint. Existing broker referral tracking is not itself an entry register and must not be treated as proof of a valid competition entry.
3. Implement authenticated admin endpoints and an admin campaign dashboard for review, status changes, draw freeze, auditable draw and winner management.
4. Confirm approved referral links and written affiliate promotion permissions for Exness, Deriv and ThinkMarkets.
5. Finalise the free alternative entry route and competition rules with South African legal counsel before opening.
6. Test duplicate submissions, rate limiting, access control, export integrity, draw reproducibility, privacy deletion and licence-award separation.
7. Deploy and verify on production only after legal and owner release approval.

## Release boundary

The landing page is a draft notice only. Do not accept entries, claim that a visitor has qualified, run a draw, issue an EA licence or release an EA file until the backend workflow, legal rules, partner approvals and owner release gate are complete.
