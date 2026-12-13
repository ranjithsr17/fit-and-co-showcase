# FIT & CO: System Architecture

This document describes how the FIT & CO platform is put together. It deliberately leaves out secrets, internal hostnames, environment values and infrastructure identifiers.

[← Back to README](../README.md)

---

## 1. High-level view

```mermaid
flowchart TB
    subgraph Clients
        CB[Customer browser]
        SB[Staff browser]
    end

    subgraph Vercel["Vercel (Preview and Production)"]
        MW[Edge middleware<br/>route guards]
        SF[Storefront<br/>Server and Client Components]
        ADM[Admin console<br/>role-gated pages]
        RH[Route handlers<br/>storefront · admin · webhooks · cron]
        SVC[Service layer<br/>business logic]
    end

    subgraph Data
        PG[(PostgreSQL<br/>Prisma ORM)]
        RD[(Redis<br/>rate limits)]
    end

    subgraph External["External services"]
        RZP[Razorpay]
        SR[Shiprocket]
        DL[Delhivery]
        CL[Cloudinary]
        RS[Resend]
        AN[GA4 / Meta<br/>consent-gated]
    end

    subgraph Jobs["Scheduled jobs"]
        GHA[GitHub Actions schedules]
        VC[Vercel Cron]
    end

    CB --> MW --> SF
    SB --> MW --> ADM
    SF --> RH
    ADM --> RH
    RH --> SVC
    SVC --> PG
    RH --> RD
    SVC <--> RZP
    SVC <--> SR
    SVC <--> DL
    ADM --> CL
    SVC --> RS
    SF -.-> AN
    RZP -- signed webhooks --> RH
    SR -- signed webhooks --> RH
    DL -- signed webhooks --> RH
    GHA --> RH
    VC --> RH
```

## 2. Frontend architecture

- **Framework:** Next.js 14 with the App Router, React 18 and TypeScript.
- **Route groups:** the codebase is split into a public `(storefront)` group (home, shop, product pages, cart, checkout, account) and an `(admin)` group for the back office.
- **Rendering:** Server Components handle data-heavy pages such as catalogue, product and collection pages, so they render on the server and are crawlable. Client Components are used where interactivity is needed: variant selection, the cart drawer, filters and checkout.
- **Client state:** React context providers hold the cart, the wishlist and the session.
- **Design system:** a shared set of UI primitives (buttons, inputs, modals, drawers, toasts, tables, skeletons, empty and error states) built on Radix UI and Tailwind CSS, with design tokens kept in configuration.
- **Accessibility:** focus trapping in drawers and modals, visible focus rings, and reduced-motion support, all checked automatically with axe in end-to-end tests.
- **Performance and SEO:** self-hosted fonts through `next/font`, optimised images, per-page metadata (canonical URLs, Open Graph), JSON-LD `Product` and `BreadcrumbList` structured data, and a sitemap generated from live catalogue data. Private routes such as cart, checkout, account and admin are excluded from indexing.

## 3. Backend architecture

- **Route handlers** (Next.js API routes) do three things only: parse and validate input with Zod, check authentication and authorisation, and shape the response. They hold no business rules.
- **The service layer** contains all business logic, independent of the framework. Its main services cover checkout, inventory, payments, orders, refunds, coupons, shipments and shipping rates, cash-on-delivery ledgers, permissions, admin statistics and the store editor.
- **Consistent API envelope:** every route returns errors in a standard shape. Unknown errors become a generic message for the client and are logged in full on the server.
- **Background work:**
  - A **notification outbox** stores outgoing email events in the database and a worker delivers them. A failed email never rolls back an order.
  - **Scheduled jobs** expire abandoned checkouts and release their stock, process the notification outbox, retry stuck payment captures and refunds, sweep deferred webhooks, and sync courier shipment status.

## 4. Database architecture

PostgreSQL accessed through Prisma, with versioned migrations (57 models, 34 enums).

```mermaid
erDiagram
    USER ||--o{ ORDER : places
    USER ||--o{ ADDRESS : has
    USER ||--o| CART : owns
    PRODUCT ||--o{ PRODUCT_VARIANT : has
    PRODUCT ||--o{ PRODUCT_IMAGE : has
    PRODUCT }o--o{ COLLECTION : "belongs to"
    CATEGORY ||--o{ PRODUCT : groups
    PRODUCT_VARIANT ||--|| INVENTORY : "live balance"
    PRODUCT_VARIANT ||--o{ INVENTORY_TRANSACTION : "ledger"
    CART ||--o{ CART_ITEM : contains
    ORDER ||--o{ ORDER_ITEM : contains
    ORDER ||--o{ ORDER_EVENT : timeline
    ORDER ||--o{ PAYMENT : "paid by"
    PAYMENT ||--o{ REFUND : "refunded by"
    ORDER ||--o{ SHIPMENT : "fulfilled by"
    SHIPMENT ||--o{ SHIPMENT_EVENT : tracks
    COUPON ||--o{ COUPON_REDEMPTION : "redeemed as"
```

*The diagram is simplified and shows the main relationships only.*

Principles:
- Money is stored as integers in the smallest currency unit.
- Order line items snapshot the product name, SKU and price.
- Stock and payment history is append-only.
- Webhook events are stored with a unique provider event id, so duplicates can be detected.
- Migrations are additive, and CI checks that the migration history reproduces the schema exactly.

## 5. Authentication flow

```mermaid
flowchart LR
    subgraph Customer
        E[Enter email] --> CODE[Receive one-time code] --> V[Verify code<br/>rate-limited, lockout] --> JS[JWT session]
    end
    subgraph Staff
        P[Email + password<br/>bcrypt hash] --> T[TOTP code<br/>or recovery code] --> SJ[JWT session<br/>with MFA claim]
    end
    JS --> G1[Account routes]
    SJ --> G2[Admin routes:<br/>role re-checked server-side]
```

- **Customers** sign in without a password, using a one-time code sent by email. Guest checkout needs no account at all; a guest gets a secure link to their order.
- **Staff** sign in with an email and password, then complete TOTP two-factor authentication. Recovery codes cover a lost device, and a Super Admin can reset another staff member's two-factor enrolment.
- **Sessions** are JWT-based through NextAuth. Edge middleware gives a first-line guard for `/account` and `/admin`, and every admin API route and page enforces the required role on the server.
- **Role hierarchy:** Staff → Manager → Admin → Super Admin. Actions that move money (refunds, cancelling paid orders) need Admin or above. Staff management and payment settings need Super Admin.

## 6. Payment workflow

1. The customer submits the cart and address. **The server recomputes every total**: prices, the bundle offer, coupon and delivery charge.
2. Stock is **reserved** atomically for every line.
3. For prepaid orders, a **Razorpay order** is created and its id returned to Razorpay Checkout in the browser.
4. After payment, the browser sends Razorpay's signed response for a quick **signature check**.
5. Razorpay sends a **signed webhook** (`payment.captured` / `order.paid`). The handler verifies the HMAC over the raw body, claims the event id to prevent duplicates, and confirms the payment.
6. Both paths call the same **idempotent confirmation**, which commits the reserved stock and confirms the order exactly once.
7. **Cash on delivery:** a 10% advance is paid online through the same flow, and the balance is recorded against the order on delivery.
8. **Failures and cancellations:** if a payment fails, or the customer closes the payment window, the order ends in a clear final state and the reserved stock is released.

## 7. Order lifecycle

```mermaid
stateDiagram-v2
    [*] --> PENDING: checkout submitted (stock reserved)
    PENDING --> CONFIRMED: payment confirmed / COD advance paid
    PENDING --> CANCELLED: payment failed, cancelled or abandoned (stock released)
    CONFIRMED --> PROCESSING
    PROCESSING --> PACKED
    PACKED --> SHIPPED: courier booked and picked up
    SHIPPED --> OUT_FOR_DELIVERY
    OUT_FOR_DELIVERY --> DELIVERED
    CONFIRMED --> CANCELLED: cancellation (refund if paid)
    PACKED --> CANCELLED: before shipment
    DELIVERED --> RETURNED
    CANCELLED --> REFUNDED
    DELIVERED --> [*]
    REFUNDED --> [*]
```

*The diagram shows the main order statuses and typical transitions; it is not an exhaustive rule set. Orders also carry a separate payment status (unpaid, partially paid, paid, partially refunded, refunded), and shipments have their own lifecycle: booked, picked up, in transit, out for delivery, delivered, delivery failed and return to origin. Every transition is written to an order event timeline in the admin console.*

## 8. Inventory management

Inventory uses a **dual-track** model:

| Track | Purpose | Guarantees |
|---|---|---|
| Live balance (per variant) | On hand, reserved and sold quantities, used to compute what's available | Conditional atomic updates; non-negative invariants (`onHand ≥ reserved ≥ 0`) checked on every change |
| Transaction ledger | An append-only record of every movement: restock, reserve, release, sale, adjustment | Written in the same database transaction as the balance change; never updated or deleted |

Available stock equals on hand minus reserved. Reservations and physical movements are reconciled along separate accounting paths, which avoids double-counting sales. Public pages show capped availability rather than exact stock levels.

## 9. External integrations

| Service | Role in the system |
|---|---|
| Razorpay | Online payments (UPI, cards, netbanking, wallets), the cash-on-delivery advance, refunds and signed webhooks |
| Shiprocket | Shipping rates, shipment booking and tracking webhooks |
| Delhivery | A direct courier account: booking, tracking sync and webhooks |
| Cloudinary | Admin media uploads through short-lived signed upload signatures, and optimised image delivery |
| Resend | Transactional email (order updates, login codes), sent through the notification outbox |
| Upstash Redis | Shared rate-limit counters across serverless instances, with Preview and Production kept apart |
| GA4 / Meta Pixel | Analytics and conversion events, loaded only after consent |
| Google Merchant Center | A product feed generated from catalogue data |
| GitHub Actions / Vercel Cron | CI quality gates and scheduled maintenance jobs |

All provider credentials are held in environment variables and are never stored in the database or sent to the browser. The one exception is the public Razorpay key id, which the server passes to the browser when checkout starts.

## 10. Environments and delivery

- **Preview** deployments for every branch and pull request, using isolated test-mode credentials and a separate database.
- **Production** deploys from `main`. The production build applies pending database migrations automatically.
- **CI** runs on every pull request: lint, type-check, unit tests, an isolated production build with a migration-drift check, integration tests and the end-to-end suite.

[← Back to README](../README.md)
