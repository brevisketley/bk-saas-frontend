# BK Corp Club SaaS — AI Handoff

## Latest session: 2026-12-14 (Claude) — commercial readiness

### What changed (all on main)
- `4c368c9` Terms, Privacy and Refund pages: unique `<title>` and meta description (previously the homepage text, duplicated).
- `997c0bc` Added `COMMERCIAL_READINESS.md` (P0/P1 blocker list, owner actions, sign-off table). `robots.txt` now disallows `/brokers` and `/presets`. CHANGELOG and TASK_QUEUE updated.
- `330e9f4` Recorded automated readiness checks and the checkout gate finding in `COMMERCIAL_READINESS.md`.
- `2fedc1f` Recorded the stale smoke-test failure in `COMMERCIAL_READINESS.md`.
- `ba59112` Sign-off status updated: 0 of 6 P0 blockers complete, sign-off not granted.

### What was verified
- Live `https://www.bkcorpclub.com/terms` shows the new title (WebFetch). The description could not be confirmed live, and the fetch summary disagreed with the repo text.
- Static checks on 11 public pages: `lang`, viewport meta and image alt text all present.
- Live `/buy`: no purchase controls visible in the static fetch. This does not prove the purchase flow works, because the fetch cannot run the app.
- Checkout gate: no feature flag found in the bundles. "Buy now" links to `/buy#education`.
- CI: `pages build and deployment` passes on every push. `Frontend Live Smoke Test` fails (since 2026-12-04, before this session).

### What remains (owner actions — see COMMERCIAL_READINESS.md)
1. Live payment provider (PayFast or Yoco) credentials and live mode.
2. One controlled test purchase through webhook to licence to email.
3. Legal entity, registration, address and privacy contact details.
4. Qualified legal review of Terms, Privacy and Refund pages.
5. Transactional email provider (Resend) API key and verified domain.
6. Browser regression: checkout gate, terms checkbox, sign-in, customer isolation.
7. Recompile each EA in MetaEditor against the branded licence endpoint and re-upload `.ex5`.

### Known issues (not fixed)
- **Checkout not gated.** Storefront source is not in this repo (compiled bundles only). Editing bundles is forbidden by project rules. Owner must decide how checkout is gated until payments are live.
- **Draft notice** on policy pages is in a compiled bundle. Remove after legal items 3 and 4.
- **Smoke test is stale.** It expects `login-v2.js`, `#loginForm`, `#message`, `#submit`, which the React login replaced. Rewriting needs a real browser run to confirm selectors and the invalid-credentials message. Not guessed.
- **Some public pages have no `<h1>` in static HTML.** Could be JS-rendered. Needs browser check.

### Exact next action
Owner supplies items 1, 3 and 5 and decides the checkout gate. Then rebuild storefront source (or confirm source location), run the smoke-test rewrite with a browser, and run item 6.

### Blockers
Items 1–5 and 7 need owner input or tools not available to the agent (MetaEditor, payment credentials, legal review, email API key).
