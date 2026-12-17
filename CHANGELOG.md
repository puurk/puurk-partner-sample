# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).

## [v0.4.8]

### Changed

- PUU-2962, PUU-2964 (PUU-2961): `listOrgServices` and `listWebhooks` read every page of the paginated `{ data, pagination }` response that `GET /organizations/{oid}/services` and `GET /webhooks` are moving to, through a new `PuurkClient.listAll`. Both still return a plain array, and the bare array the API returned before still works, so the storefront menu, webhook registration and smoke test work on either side of the change.

## [v0.4.7]

### Added

- PUU-1523: The README documents localhost.run as a second tunnel for receiving live webhooks locally, next to ngrok. A new `npm run tunnel:localhost-run` script opens it over `ssh`, with no install or account, and accepts localhost.run's host key on first use so it also runs without a terminal. The README also explains registering the tunnel URL and re-registering when it changes, and notes that localhost.run sends no `X-Forwarded-For`, so deliveries through it share one rate limit.

## [v0.4.6]

### Changed

- PUU-3409: Hardened the GitHub workflows. Every action is pinned to a commit SHA, with Dependabot keeping the pins current. Only the demo site deploy job can request a sign-in token, and its checkout no longer keeps git credentials.

## [v0.4.5]

### Changed

- PUU-3357: The demo site deploy reads its Google Cloud identity from the `WIF_PROVIDER_SANDBOX` and `WIF_SERVICE_ACCOUNT_SANDBOX` repo variables instead of hardcoding it. The identity is now this repository's own deploy account, which admits only `main` by the repository's immutable id and can deploy Firebase Hosting and nothing else.

## [v0.4.4]

### Changed

- PUU-2925: Both storefronts load `@puurk/js` v1.3.2 from `https://js.puurk.com/v1.3.2/puurk.js` (the server storefront's `PUURK_JS_URL` default, `static/config.js` and the demo site config), instead of the vendored v1.2.1 build. The README recommends pinning an exact version, notes that Subresource Integrity hashes are coming, and keeps `npm run vendor-sdk` for testing an unreleased SDK. It also describes the current plan details link: off by default, and "See options" with `planDetails: true`.

## [v0.4.3]

### Changed

- PUU-2899: Claude Code Review now gets the PR's base and head branch, and treats `staging` → `main` and `release/*` → `staging` PRs as release PRs, so their version bump, versioned CHANGELOG section and consumed `.changes/` fragments are no longer reported as breaking feature-PR rules. It also no longer reports concerns it could only confirm by reading another repository.

## [v0.4.2]

### Changed

- PUU-2859: The header cart button shows a shopping cart instead of a bag, and the drawer step reads "Plan & Payment".
- PUU-2859: Vendored @puurk/js v1.2.1: the price blocks and cart summary no longer show the "See plans" link, and plan totals in the checkout are exact to the cent, and Stripe's test-mode developer assistant no longer shows during checkout.

### Fixed

- PUU-2859: "Pay over time with Puurk" wraps in the package cards instead of clipping the end of the Puurk logo.

## [v0.4.1]

### Changed

- PUU-2848: `static/config.demosite.js` has the sandbox demo org (`sandbox-org-demosite`) and its publishable client (`pk_sandbox_demosite`), so the next push to `main` deploys https://demosite.puurk.com.

## [v0.4.0]

### Added

- PUU-2848: The static storefront can be published as Puurk's public demo
  at https://demosite.puurk.com. `static/config.demosite.js` targets the
  sandbox, and `.github/workflows/deploy-demosite.yml` builds and deploys it
  to Firebase Hosting on every push to `main`. It authenticates with a Google
  identity that only `main` of this repository can assume (no stored key),
  skips the deploy while the demo ids are placeholders, and has the kill switch
  `DISABLE_DEMOSITE_DEPLOY`. The site sends `X-Robots-Tag: noindex`.
- PUU-2848: A `demoNotice: true` config option shows a "demo site, use test
  card 4242" notice above the storefront. It is off by default.
- PUU-2848: `npm run build:static` takes `--config <file>` and `--noindex`
  (writes a `robots.txt` that blocks crawlers).
- PUU-2848: Apache-2.0 license (`LICENSE`, `NOTICE`). The vendored `@puurk/js`
  build in `public/vendor/` is excluded and stays Copyright Puurk, Inc., and
  the Puurk name and logo are trademarks.

## [v0.3.0]

### Added

- PUU-2802: Example storefront (`npm run storefront`). A realistic demo
  med-spa website that lists the organization's live service catalog with
  prices and "as low as $X/mo" Puurk pricing, and takes checkout inline on
  the merchant's own page with `@puurk/js` (`Puurk.checkout.mount`), with no
  redirect to a Puurk-hosted page. The server keeps the API credential,
  sends Puurk only the cart's service ids and quantities (Puurk prices
  them from its catalog; browser prices are never used), and creates
  sessions idempotently. Ships with a vendored `@puurk/js` build
  (`npm run vendor-sdk` refreshes it), a responsive design, and a confirmation page.
- PUU-2802: When the embedded checkout reports an error, the storefront checks
  the session's real status on the server (partner
  `GET /checkout/sessions/{id}`) before offering "Start again", and shows
  the confirmation if the checkout actually completed. A confirm can finish
  in Puurk after the browser sees a failure (for example an API gateway
  timeout), and restarting would charge the customer twice.
- PUU-2824: Shopping cart for the storefront. Clients add several treatments
  and packages, adjust quantities, and check out once. The server checks the
  cart against the menu, caps quantities, and creates one Puurk session for
  the whole cart from its items. A new `POST /api/cart/quote`
  endpoint returns the cart's "as low as" plus, for every treatment, how much
  adding it changes the cart's lowest monthly payment, quoted from live terms
  because plan lengths change with the amount.
- PUU-2824: Every card leads with the monthly price and shows paying in full
  as the secondary price ("or $Y paid in full"). With an empty cart the
  headline is the item's own "As low as $X/mo", with the plan length and
  amount due today. Once the cart has items, the headline becomes what the
  item adds to the cart ("+$X/mo"), with the cart's resulting monthly
  payment beneath it.
- PUU-2824: The embedded checkout is styled with Lumière's brand through the
  `@puurk/js` `appearance` option, and offers pay in full alongside payment
  plans. `STOREFRONT_PAY_IN_FULL=false` passes `payInFull: false` for
  integrators who take full payments elsewhere.
- PUU-2836: Static storefront with no server (`static/config.js`,
  `npm run static`, `npm run build:static`). The same page loads the menu
  from `Puurk.catalog.services()`, prices it with the `@puurk/js` widgets,
  and checks out with `Puurk.checkout.start()` using a publishable client id,
  inline in the drawer or in Puurk's modal (`?checkout=modal`).

### Changed

- PUU-2836: Card, cart and order pricing now come from the `@puurk/js`
  widgets (`priceBlock`, `cartSummary`, "See plans") with a publishable
  client id (`PUURK_PUBLISHABLE_CLIENT_ID`), and the cart is `Puurk.cart()`.
  The server no longer quotes terms or prices the cart: `POST /api/checkout`
  sends the cart's `items` and Puurk prices them, taking each service's down
  payment and term cap from the catalog. `POST /api/cart/quote` and
  `STOREFRONT_DOWN_PAYMENT_PERCENT` are removed, since down payments are set
  on the services.
- `PuurkClient` methods for the service catalog and checkout sessions.
- PUU-2802: The storefront server is built by `createStorefrontApp()` in
  `src/storefront_app.js` (`npm run storefront` behaves the same), with a
  supertest suite for its routes, menu curation, catalog cache, idempotency
  key and error mapping, plus tests for the new `PuurkClient` methods.
- PUU-2802: `POST /api/checkout` requires `attempt_id`, so every session
  create is idempotent and a double submit can't open a second session.
- PUU-2802: The sessions the storefront can look up are kept for 24 hours,
  1,000 at most, instead of in an unbounded set. They're in memory for the
  demo; a real merchant stores the session id with its order.
- PUU-2802: ESLint now also covers the storefront's browser scripts
  (`public/`, `static/`) and `scripts/*.mjs`, skipping the vendored
  `@puurk/js` build.

## [v0.2.2]

### Added

- PUU-2849: Offline unit tests (vitest + supertest) for signature
  verification, the webhook receiver and the API client, plus ESLint
  (`npm run lint`, `npm test`). The webhook receiver is now built by
  `createWebhookApp()` in `src/webhook_app.js` so it can be tested without a
  listener.
- PUU-2849: The webhook receiver rate limits deliveries per client IP with
  `express-rate-limit` (`WEBHOOK_RATE_LIMIT_PER_MINUTE`, default 600), as an
  example for integrators of protecting a public webhook URL. It trusts
  `X-Forwarded-For` only from a loopback proxy such as a local ngrok tunnel.
  The README explains how to size the limit, since Puurk retries a `429`.
- PUU-2849: CI. Every PR runs lint and tests (`unit-tests.yml`). PRs from
  branches in this repository get the Claude Code Review and are approved
  automatically on a clean review with green tests. Because the repository is
  public, fork PRs and PRs from outside authors skip the review, so a run with
  secrets never reads text an outsider controls. There is no `@claude`
  mention workflow here for the same reason.

## [v0.2.1]

### Security

- PUU-2784: Resolve Vanta-reported npm vulnerabilities via `npm audit fix`
  (lockfile only): `qs` 6.15.3 -> 6.16.0 (GHSA-x5fp-wj9c-mxmx,
  GHSA-4mjr-xmp4-gh2g), `express` 4.22.2 -> 4.22.3, `body-parser`
  1.20.6 -> 1.20.8, and `proxy-addr` 2.0.7 -> 2.0.8 (GHSA-jqcg-44mw-7w3h).
  `npm audit` now reports 0 vulnerabilities.

## [v0.2.0]

### Changed

- Getting started now walks through the partner provisioning flow: request a
  bootstrap credential (api@puurk.com), exchange it via `POST /auth/token`,
  provision your own private seeded sandbox organization with a one-time
  `POST /sandbox/organizations` (includes QA portal users and an automated
  Stripe test merchant), then run `npm run smoke` against your own `oid`.
  The Authentication section explains that org scopes are granted onto the
  credential as organizations are provisioned or created and are picked up
  at the next token mint.

## [v0.1.0]

### Added

- Sample partner integration exercising the Puurk REST API: service-token
  auth client, endpoint smoke test with PASS/FAIL report, operational
  "plans needing attention" report, webhook receiver with X-Puurk-Signature
  verification, webhook registration and signed test-event scripts.
- Documented and covered all nine webhook event types:
  `checkout.completed`, `payment.succeeded`/`failed`/`returned`/`refunded`,
  and `contract.created`/`signed`/`fulfilled`/`canceled`.
- Smoke test streams results live and matches the deployed gateway
  parameter/response shapes (free-text client search, paginated contracts
  and offers, authenticated plan-terms calculator).

### Changed

- Default environment is the sandbox: base URL defaults to
  `https://apisandbox.puurk.com` and the README documents the sandbox
  (private seeded orgs, self-service reset, Swagger UI).
