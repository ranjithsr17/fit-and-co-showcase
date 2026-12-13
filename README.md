<div align="center">

# FIT & CO

### A full-stack streetwear e-commerce platform, in production

**[fitandco.in](https://fitandco.in)** · Designed and built by **Ranjith S R**

![Next.js](https://img.shields.io/badge/Next.js_14-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-2D3748?style=flat-square&logo=prisma&logoColor=white)
![Razorpay](https://img.shields.io/badge/Razorpay-0C2451?style=flat-square&logo=razorpay&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white)

</div>

> **About this repository.** This is a public portfolio showcase. The application source code lives in a private repository and is intentionally not included here. Everything below describes the real, deployed system; nothing is a mock-up.

---

## Contents

1. [Introduction](#introduction)
2. [Project objectives](#project-objectives)
3. [Technology stack](#technology-stack)
4. [Key features](#key-features)
5. [Screenshots](#screenshots)
6. [System architecture](#system-architecture)
7. [Database overview](#database-overview)
8. [Payment workflow](#payment-workflow)
9. [Inventory and order management](#inventory-and-order-management)
10. [Security considerations](#security-considerations)
11. [Quality engineering](#quality-engineering)
12. [Engineering challenges](#engineering-challenges)
13. [Developer contribution](#developer-contribution)
14. [Future improvements](#future-improvements)

Further reading: [Architecture](documentation/architecture.md) · [Feature inventory](documentation/features.md)

---

## Introduction

FIT & CO is a direct-to-consumer streetwear brand based in Chennai, India, selling oversized 240 GSM graphic T-shirts. Instead of using a hosted store builder, the brand runs on a custom platform: a Next.js storefront and a role-gated admin console on one TypeScript codebase, backed by PostgreSQL.

The platform handles the whole commerce loop: catalogue browsing, variant selection, cart and bundle pricing, guest and passwordless checkout, online payments through Razorpay, cash on delivery with an online advance, courier shipping, refunds, and back-office operations for staff.

## Project objectives

- **Own the commerce stack.** Control the checkout, pricing rules and data model instead of working within the limits of a SaaS store builder.
- **Correct money and stock handling.** Never oversell a size, never double-charge or double-commit an order, and keep the books consistent even when payment webhooks arrive late, twice or out of order.
- **Built for the Indian market.** UPI, cards and netbanking through Razorpay, cash on delivery on eligible PIN codes, and PIN-code serviceability checks with domestic couriers.
- **Operable by a small team.** A permissioned admin console that lets staff handle orders, inventory, shipments and content without touching code.
- **Production discipline.** CI quality gates, automated tests at several levels, safe database migrations, and security controls appropriate for handling payments and customer data.

## Technology stack

| Layer | Technologies |
|---|---|
| Frontend | Next.js 14 (App Router), React 18, TypeScript, Tailwind CSS, Radix UI primitives, Framer Motion, Embla Carousel |
| Backend | Next.js Route Handlers, a framework-agnostic service layer, Zod validation |
| Database | PostgreSQL, Prisma ORM (versioned migrations) |
| Authentication | NextAuth.js (JWT sessions), passwordless email codes for customers, password + TOTP two-factor authentication for staff |
| Payments | Razorpay (Checkout.js, signed webhooks, refunds) |
| Shipping | Shiprocket and Delhivery courier integrations, plus self-delivery |
| Media | Cloudinary (signed direct uploads, optimised delivery) |
| Email | Resend (transactional email via a notification outbox) |
| Infrastructure | Vercel (hosting, Preview and Production environments), managed PostgreSQL, Upstash Redis (rate limiting), GitHub Actions (CI and scheduled jobs) |
| Analytics and SEO | GA4 and Meta Pixel behind a consent banner, JSON-LD structured data, dynamic sitemap, product feed for Google Merchant Center |
| Testing | Vitest (unit and PostgreSQL integration), Playwright (end-to-end at three viewports), axe-core (accessibility) |

## Key features

**Storefront**
- Men's and women's collections, themed edits and curated sections, all managed from a database-driven homepage editor
- Shop page with size, colour, price, on-sale and in-stock filters, plus sorting and search
- Product pages with colour and size variants, a size chart, an image gallery with zoom, delivery and serviceability checks, and reviews
- Wishlist, recently viewed items, and a cart drawer with live bundle progress ("Buy 2 for ₹1,099")
- Order tracking and a custom-design flow

**Checkout and payments**
- Guest checkout and passwordless customer accounts (email one-time code)
- Online payment with Razorpay (UPI, cards, netbanking, wallets)
- Cash on delivery with a 10% online advance and the balance collected on delivery
- Automatic bundle pricing and coupon codes with eligibility rules

**Operations (admin console)**
- Four-tier role-based access (Staff, Manager, Admin, Super Admin) with two-factor authentication for all staff
- Order management with an event timeline, notes, cancellation and refunds
- Inventory with an append-only stock ledger
- Shipment booking, cancellation and reassignment across couriers, plus self-delivery
- Product, collection, discount, media, navigation and homepage content management with draft and publish
- Staff invitations, audit logging and store settings

A complete inventory, marked as implemented, tested or in production, is in **[documentation/features.md](documentation/features.md)**.

## Screenshots

All screenshots were captured from the live production site at a desktop viewport.

### Homepage
![FIT & CO homepage](screenshots/homepage.png)

### Product catalogue
Filters for size, colour, price, sale status and stock, with sorting.
![Shop page with filters](screenshots/product-catalogue.png)

### Product details
Colour and size variants, a size chart, the cash-on-delivery advance, and offer messaging.
![Product detail page](screenshots/product-details.png)

### Cart
Live "Buy 2" bundle progress, order summary and coupon entry.
![Cart page](screenshots/cart.png)

### Checkout
Guest checkout with shipping details, offer eligibility and a choice of payment method.
![Checkout page](screenshots/checkout.png)

## System architecture

```mermaid
flowchart LR
    C[Customer browser] -->|HTTPS| SF[Next.js storefront<br/>App Router]
    S[Staff browser] -->|HTTPS + 2FA| AD[Admin console<br/>role-gated]
    SF --> API[Route handlers]
    AD --> API
    API --> SVC[Service layer<br/>checkout · inventory · payment<br/>order · shipment · coupon]
    SVC --> DB[(PostgreSQL<br/>via Prisma)]
    API --> RL[(Redis<br/>rate limits)]
    SVC <--> RZP[Razorpay]
    SVC <--> SHIP[Couriers<br/>Shiprocket · Delhivery]
    SVC --> OUT[Notification outbox] --> MAIL[Resend email]
    AD --> CDN[Cloudinary]
    RZP -->|signed webhooks| API
    SHIP -->|signed webhooks| API
    CRON[Scheduled jobs<br/>GitHub Actions / Vercel Cron] --> API
```

The codebase follows a **thin route, thick service** pattern. Route handlers parse and validate input with Zod, check authorisation and shape responses. All business rules live in a framework-agnostic service layer, which keeps the core logic testable without HTTP or a browser.

More detail, including the authentication flow, the order lifecycle and external integrations, is in **[documentation/architecture.md](documentation/architecture.md)**.

## Database overview

PostgreSQL, modelled with Prisma: **57 models and 34 enums**, evolved through versioned migrations. The main domains are:

| Domain | Examples |
|---|---|
| Identity and access | Users, sessions, staff invitations, two-factor recovery codes, customer login codes |
| Catalogue | Categories, collections (manual and rule-based), products, variants, images |
| Inventory | Live inventory balances, inventory reservations, an append-only inventory transaction ledger |
| Commerce | Carts, wishlists, orders, order items, order events and notes, coupons and redemptions |
| Payments | Payments, refunds, webhook events (idempotency), cash-on-delivery collections and settlements |
| Fulfilment | Shipments, shipment events and webhook records |
| Content and engagement | Homepage sections (draft and live), navigation, media assets, reviews, FAQ articles, support tickets |
| Platform | Notification outbox, audit log, consent records, store settings |

Design principles:
- **All money is stored as integers** in the smallest currency unit, never as floats, so rounding never drifts.
- **Order items snapshot** product name, SKU and price at purchase time, so historical orders stay accurate when the catalogue changes.
- **Ledgers are append-only.** Stock movements and payment events are recorded, never overwritten.

## Payment workflow

```mermaid
sequenceDiagram
    participant B as Browser
    participant A as Checkout API
    participant I as Inventory service
    participant R as Razorpay
    participant W as Webhook handler
    B->>A: Submit cart + address
    A->>A: Recompute totals server-side
    A->>I: Reserve stock (atomic)
    A->>R: Create Razorpay order
    A-->>B: Order summary + Razorpay order id
    B->>R: Pay (UPI / card / netbanking)
    R-->>B: Signed success response
    B->>A: Verify signature (fast path)
    R->>W: payment.captured (signed webhook)
    W->>W: Verify HMAC on raw body, de-duplicate by event id
    W->>I: Commit sale (idempotent)
    I-->>W: Stock committed, order confirmed
```

- **The server is the source of truth for prices.** The checkout recomputes every total; the client is never trusted.
- **Two confirmation paths, one outcome.** The browser's signature check gives quick feedback, and the signed webhook is authoritative. Both go through one idempotent confirmation routine, so a redelivered webhook or a repeated call can't double-commit stock or double-confirm an order.
- **Cash on delivery** collects a 10% advance online through Razorpay, with the balance recorded on delivery through dedicated cash-on-delivery ledger records.

## Inventory and order management

**Inventory** uses a two-track model:
1. A **live balance** per variant (on hand, reserved, sold), changed only through conditional atomic updates that enforce non-negative invariants. This is what prevents overselling when two customers race for the last unit.
2. An **append-only ledger** of every movement (restock, reserve, release, sale, adjustment), written in the same database transaction as the balance change, so the two can always be reconciled.

**Orders** move through a tracked lifecycle: stock is reserved at checkout, committed when payment is confirmed (or immediately for cash on delivery), then the order is shipped through a courier and delivered. Every transition is written to an order event timeline. Abandoned checkouts release their reservations automatically through a scheduled expiry job. Cancelling a paid order triggers a Razorpay refund and is limited to Admin-level staff.

## Security considerations

- **Role-based access control:** a four-tier role hierarchy is enforced server-side on every admin API route and admin page, and the role is re-read from the database on each request.
- **Staff two-factor authentication:** TOTP (RFC 6238) with encrypted secrets, one-time recovery codes and replay protection.
- **Payment integrity:** HMAC signature verification on the raw webhook body with constant-time comparison, plus idempotent event processing.
- **Rate limiting:** shared Redis-backed limits on login, checkout, coupon, payment and webhook endpoints. These fail closed in production.
- **Data minimisation:** customer-facing APIs return explicit, minimal field sets, so internal identifiers, signatures and tokens never reach the browser.
- **Input handling:** Zod validation on every input, plus HTML stripping on free-text fields before storage.
- **HTTP hardening:** Content Security Policy, HSTS, X-Frame-Options, Referrer-Policy and Permissions-Policy headers.
- **Secrets management:** credentials live only in environment variables, separated between Preview and Production.
- **Privacy:** analytics and advertising pixels load only after consent, and consent is recorded.
- **Error handling:** central logging with sensitive-field redaction, and generic error messages to clients.

## Quality engineering

| Layer | What it covers |
|---|---|
| Continuous integration | Every pull request runs ESLint, TypeScript checks, unit tests, a production build against an isolated, throwaway PostgreSQL database with a migration-drift check, and the PostgreSQL integration suite |
| Unit tests (Vitest) | Pricing, coupons, shipping, permissions, payments, two-factor authentication, API response shapes and more: 3,362 tests passing in the 1 December 2026 readiness review |
| Integration tests | Service behaviour against a real PostgreSQL database: 92 of 92 passing in the same review |
| End-to-end tests (Playwright) | 61 specs at 390, 768 and 1280 px viewports, covering guest checkout (prepaid and cash on delivery), passwordless accounts, product pages, discovery and admin flows, with axe accessibility checks |

End-to-end and integration runs use mocked payment and courier providers. Live-provider behaviour is checked separately with manual verification procedures.

## Engineering challenges

1. **Preventing overselling under concurrency.** Stock reservations use conditional atomic updates with non-negative guards and a consistent lock order, so of two simultaneous checkouts for the last unit, exactly one succeeds.
2. **Making payments idempotent.** Payment gateways retry webhooks and browsers retry requests. The webhook claim table and the idempotent confirmation routine make every path safe to repeat.
3. **Signature verification that actually holds.** HMAC is computed over the exact raw request body; re-serialising the JSON can change bytes and silently break verification.
4. **Reconciling an inventory ledger.** Reservations and physical stock movements follow separate accounting paths. A naive sum of ledger rows double-counts sales, so reconciliation uses dual-track formulas.
5. **Cash on delivery as a first-class payment method.** Partial online advances, balances collected by couriers, settlements and refunds each needed their own ledger entities.
6. **Safe schema evolution in production.** Additive migrations, a CI drift check that compares migration history with the schema, and a seed guard that refuses to run against any non-local database.
7. **Draft and publish content.** The homepage editor writes drafts separately from live content, so the storefront changes only when staff publish.

## Developer contribution

Ranjith S R conceived, designed, built and operates FIT & CO end to end:

- Product and system design for the storefront, checkout, payments and back-office
- Data modelling and database migrations
- Payment, shipping, media and email integrations
- Security hardening, including access control, two-factor authentication and rate limiting
- The test strategy and CI pipeline
- Deployment and production operations on Vercel

## Future improvements

- Wire rule-based automated collections into the storefront collection pages
- Forward the central logger to an error-monitoring service
- Broaden end-to-end coverage to refunds and webhook-driven flows with provider sandboxes
- Roll out Razorpay Magic Checkout, which is built behind a feature flag

---

<div align="center">

**Live site:** [fitandco.in](https://fitandco.in) · **Developer:** Ranjith S R · [GitHub @ranjithsr17](https://github.com/ranjithsr17)

<sub>Source code is private. This repository contains documentation and screenshots only.</sub>

</div>
