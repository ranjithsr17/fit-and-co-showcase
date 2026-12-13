# FIT & CO: Feature Inventory

[← Back to README](../README.md)

## How to read the status columns

| Column | Meaning | Evidence used |
|---|---|---|
| **Implemented** | The feature exists in the application codebase | Source repository and its engineering documentation |
| **Tested** | Covered by automated tests: **U** = unit, **I** = PostgreSQL integration, **E** = Playwright end-to-end | Test suites and coverage documents in the source repository |
| **Live** | Seen working on the public production site | Direct inspection of [fitandco.in](https://fitandco.in) on 13 December 2026 |

"Deployed" means the code is on the `main` branch, which deploys to Production, but the feature is behind sign-in (for example the admin console) and so could not be checked from the public site. A dash (–) means no specific test was confirmed for that feature while this showcase was being prepared. The unit suite has 184 test files, so coverage may well exist; it just was not individually verified, and nothing is claimed here without evidence.

Note: automated end-to-end and integration tests use mocked Razorpay and stubbed couriers. Live-provider behaviour is checked through separate manual verification procedures.

---

## 1. Customer storefront

| Feature | Implemented | Tested | Live |
|---|:-:|:-:|:-:|
| Homepage built from database-managed sections (hero, category tiles, curated rows) | ✅ | E | ✅ |
| Men's and women's landing pages with themed collections | ✅ | E | ✅ |
| Announcement bar managed from store settings | ✅ | E | ✅ |
| Site search (keyboard shortcut) | ✅ | E | ✅ |
| Wishlist | ✅ | – | ✅ |
| Recently viewed products | ✅ | – | ✅ |
| Order tracking for customers and guests | ✅ | E | ✅ |
| Custom-design and WhatsApp custom order entry point | ✅ | – | ✅ |
| Consent banner gating analytics and advertising pixels | ✅ | E | Deployed |
| Accessibility: focus management, reduced motion, axe-checked pages | ✅ | E | Deployed |
| SEO: metadata, JSON-LD structured data, dynamic sitemap | ✅ | – | Deployed |

## 2. Product catalogue

| Feature | Implemented | Tested | Live |
|---|:-:|:-:|:-:|
| Shop-all listing with item count | ✅ | E | ✅ |
| Filters: size, colour, price, on sale, in stock | ✅ | E (size filter) | ✅ |
| Sorting (newest first, and more) | ✅ | – | ✅ |
| Category and collection pages (manual collections) | ✅ | E | ✅ |
| Rule-based automated collections (admin side) | ✅ | – | Deployed |
| Product page: colour and size variants with consistent size order | ✅ | E | ✅ |
| Size chart (cm and inches) | ✅ | E | ✅ |
| Image gallery with zoom | ✅ | E | ✅ |
| Delivery and PIN-code serviceability check | ✅ | U | ✅ |
| Product reviews and ratings | ✅ | – | ✅ |
| Capped public stock display (exact stock levels not exposed) | ✅ | – | Deployed |

## 3. Cart and checkout

| Feature | Implemented | Tested | Live |
|---|:-:|:-:|:-:|
| Cart drawer and full cart page | ✅ | E | ✅ |
| Automatic "Buy 2 for ₹1,099" bundle pricing with progress indicator | ✅ | – | ✅ |
| Coupon codes with minimum-order and product or collection eligibility | ✅ | U, E | ✅ |
| Offer eligibility messaging at checkout | ✅ | – | ✅ |
| Server-side recomputation of all totals | ✅ | U | Deployed |
| Guest checkout | ✅ | E | ✅ |
| Passwordless customer accounts (email one-time code) with address prefill | ✅ | E | Deployed |
| Free delivery messaging and delivery charge rules | ✅ | U | ✅ |
| Razorpay Magic Checkout | ✅ (behind a feature flag) | E (flagged build) | Not enabled |

## 4. Payments

| Feature | Implemented | Tested | Live |
|---|:-:|:-:|:-:|
| Online payment through Razorpay (UPI, cards, netbanking, wallets) | ✅ | E (mocked), U | ✅ (option shown at checkout) |
| Client-side signature verification | ✅ | U, E (mocked) | Deployed |
| Signed webhook handling with raw-body HMAC and idempotent processing | ✅ | U, I | Deployed |
| Cash on delivery with a 10% online advance | ✅ | E (mocked), U | ✅ |
| Cash-on-delivery collection, settlement and forfeiture ledgers | ✅ | U, I | Deployed |
| Refunds (admin-initiated, idempotent, with retry jobs) | ✅ | U, I | Deployed |
| Clear final order state when the payment window is closed | ✅ | E | Deployed |

## 5. Order management

| Feature | Implemented | Tested | Live |
|---|:-:|:-:|:-:|
| Order list and detail in the admin console | ✅ | – | Deployed |
| Order event timeline and internal notes | ✅ | – | Deployed |
| Customer order history and invoices | ✅ | E (history) | Deployed |
| Cancellation rules by status; paid-order cancellation limited to Admin+ | ✅ | U | Deployed |
| Automatic expiry of abandoned checkouts (scheduled job) | ✅ | U, I | Deployed |
| Test-order flagging, kept out of reporting | ✅ | – | Deployed |
| Transactional emails through a notification outbox | ✅ | U, I | Deployed |

## 6. Inventory

| Feature | Implemented | Tested | Live |
|---|:-:|:-:|:-:|
| Live per-variant balances (on hand, reserved, sold) | ✅ | U, I | Deployed |
| Atomic reservations that prevent overselling | ✅ | I | Deployed |
| Append-only inventory transaction ledger | ✅ | U, I | Deployed |
| Release on cancellation, failure or expiry; restock on reversal | ✅ | – | Deployed |
| Admin inventory screen and stock adjustments | ✅ | – | Deployed |

## 7. Administration

| Feature | Implemented | Tested | Live |
|---|:-:|:-:|:-:|
| Four-tier role hierarchy (Staff, Manager, Admin, Super Admin) | ✅ | U | Deployed |
| Server-side guard on every admin API route and page | ✅ | U | Deployed |
| Dashboard and analytics | ✅ | – | Deployed |
| Product, variant and media management | ✅ | E | Deployed |
| Collections, discounts and navigation management | ✅ | E (discounts) | Deployed |
| Homepage editor with draft and publish | ✅ | E | Deployed |
| Staff invitations and Super Admin email change | ✅ | – | Deployed |
| Audit logging of sensitive actions | ✅ | – | Deployed |
| Store settings (shipping, delivery charges, payments toggles) | ✅ | – | Deployed |
| Responsive admin layout from 1024 to 1440 px | ✅ | E | Deployed |

## 8. Shipping

| Feature | Implemented | Tested | Live |
|---|:-:|:-:|:-:|
| Live courier rates used for delivery charge rules | ✅ | U | Deployed |
| Shiprocket shipment booking and tracking webhooks | ✅ | U, I (webhooks) | Deployed |
| Delhivery direct account: booking, status sync and webhooks | ✅ | U, I (webhooks) | Deployed |
| Cancel and reassign stuck shipments | ✅ | – | Deployed |
| Self-delivery option | ✅ | – | Deployed |
| Shipment status lifecycle, including return to origin | ✅ | – | Deployed |

## 9. Security

| Feature | Implemented | Tested | Live |
|---|:-:|:-:|:-:|
| Staff TOTP two-factor authentication with recovery codes and replay guard | ✅ | U, E | Deployed |
| Customer login-code rate limiting and lockout | ✅ | E | Deployed |
| Redis-backed rate limiting on sensitive endpoints (fails closed in production) | ✅ | – | Deployed |
| Minimal-field API responses (no internal identifiers, signatures or tokens) | ✅ | U | Deployed |
| Open-redirect protection on sign-in redirects | ✅ | U, E | Deployed |
| Input validation (Zod) and HTML stripping on free text | ✅ | U (sanitising) | Deployed |
| Security headers (CSP, HSTS, X-Frame-Options and others) | ✅ | – | ✅ |
| Webhook signature verification (Razorpay HMAC; courier shared-token, constant-time) | ✅ | U, I | Deployed |
| Seed-data guard that refuses non-local databases | ✅ | – | n/a |
| Separate secrets and credentials per environment | ✅ | – | Deployed |

---

## Testing summary (from the source repository's reports)

| Suite | Result | Date and conditions |
|---|---|---|
| Unit (Vitest) | 3,362 / 3,362 passing | 1 December 2026 readiness review, local run |
| Integration (PostgreSQL) | 92 / 92 passing | Same review, fresh test database |
| End-to-end (Playwright) | 143 passed, 0 failed, 40 skipped by design | 18 November 2026 release-candidate run; 61 specs at 390, 768 and 1280 px; Razorpay mocked |

CI runs lint, type-check, unit tests, an isolated production build with a migration-drift check, and integration tests on every pull request.

[← Back to README](../README.md)
