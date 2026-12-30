# Sintesa Apparel — E-Commerce, 2D Custom Design Studio & Order Operations Platform

> Client project built for **Sintesa Apparel** (an apparel and custom screen-printing retail client). Source code is private; this repository contains the project overview, flow, and screenshots using dummy data.

A full-stack web platform combining a customer storefront, an interactive browser-based **2D Custom Design Studio (DTF)**, online payments & shipping calculation, and a back-office admin portal for order workflows, design quality control, screen-printing cost estimation, and cashflow tracking.

---

## Problem

Before this system existed, day-to-day custom apparel operations faced several bottlenecks:

- **Manual, fragmented order intake:** Orders came in primarily through WhatsApp chats, making it hard to track sizes, color variants, shipping addresses, deadlines, and payment status (DP vs. settled) in one place.
- **Slow, inconsistent price quoting:** Calculating screen-printing (sablon) and DTF quotes depended on manual spreadsheets, which drifted as ink, film, and fabric prices changed over time.
- **Unstructured design revisions:** Customer-submitted artwork lacked a standardized print boundary check and formal review loop, leading to back-and-forth chats and production mistakes when low-resolution files slipped through.
- **Payment & fulfillment blind spots:** Confirming manual transfers, preventing duplicate payment attempts, catching orders past SLA, and keeping cashflow reports aligned with actual paid orders required manual reconciliation.

---

## Role & Scope

**Role:** Full-Stack Engineer *(update this line if you shared specific modules with teammates)*

Areas delivered end-to-end:

- **Backend REST API (Laravel 13):** Designed and implemented `142` route definitions across `61` MySQL migrations covering catalog management, tiered pricing, guest & authenticated carts, checkout, design verification, manual WA orders, refunds, finance ledger, CRM notes, and store settings.
- **Frontend SPA (Vue 3):** Built both the customer storefront (catalog, filters, product detail, checkout, order history, email OTP auth) and the modular back-office admin portal (`14` admin views).
- **Interactive 2D Design Studio:** Built a browser-based canvas editor using Konva (`vue-konva`) with multi-side mockup switching, print-area boundary constraints, layer reordering, undo/redo history, text/image tools, and template persistence.
- **Third-Party Integrations:** Integrated **Midtrans Snap** (with webhook verification & reconciliation command), **RajaOngkir** (live shipping rates & destination lookup), **Brevo Email OTP** (customer auth & password reset), and a **WhatsApp Gateway** (order notifications & admin broadcasts).
- **Security, Testing & Deployment:** Containerized all services with **Docker Compose + Nginx**, added PHPUnit feature/concurrency tests (`33` feature test suites) and frontend Node unit tests, and automated CI/CD deployment to a **Proxmox VM over Tailscale**.

---

## Tech Stack

| Layer | Technology | Why It Was Chosen |
| :--- | :--- | :--- |
| **Backend API** | PHP 8.3+ / Laravel 13 | Rapid REST API development, strong ORM/migration workflow, built-in queues, scheduler, and validation |
| **Authentication** | Laravel Sanctum | Lightweight Bearer token auth for both customer and admin SPAs with clean middleware separation |
| **Database** | MySQL 8.0 | Relational integrity for orders, payments, inventory variants, versioned rates, and row-level locking (`FOR UPDATE`) |
| **Frontend SPA** | Vue 3, Vite 8, Pinia, Vue Router 5 | Fast dev/build tooling, reactive state management, and clean composable-driven modularization |
| **Styling** | Tailwind CSS v4 | Consistent design tokens, accessible contrast utilities, and responsive desktop/mobile layouts |
| **2D Design Editor** | Konva / `vue-konva` | Hardware-accelerated HTML5 canvas with reliable transforms, bounding boxes, and layer control |
| **Payments** | Midtrans Snap | Local Indonesian payment methods (VA, QRIS, e-wallet) with webhook notifications and status lookup |
| **Shipping** | RajaOngkir API | Automated domestic courier cost calculation and regional address resolution |
| **OTP & Messaging** | Brevo Email OTP + WhatsApp Gateway | Reliable email OTP verification alongside WhatsApp order updates for local retail customers |
| **Infra & CI/CD** | Docker Compose, Nginx, GitHub Actions, Tailscale | Reproducible containers, automated test gates before deploy, and private SSH deployment to Proxmox VM |

---

## Architecture & Flow

### High-Level System Architecture

```mermaid
flowchart LR
    C[Customer Browser / Mobile] --> FE[Vue 3 SPA + Pinia + Konva]
    A[Admin / Owner Staff] --> FE
    FE --> NG[Nginx Reverse Proxy]
    NG --> API[Laravel 13 REST API]

    API --> DB[(MySQL 8.0)]
    API --> ST[(File Storage: Mockups & Designs)]
    API --> MT[Midtrans Snap & Webhook]
    API --> RO[RajaOngkir Shipping API]
    API --> BR[Brevo Email OTP]
    API --> WA[WhatsApp Gateway]
```

### Order Lifecycle State Machine

Every order status change passes through a centralized workflow service backed by database transactions and row-level locking:

```mermaid
stateDiagram-v2
    [*] --> menunggu_pembayaran : Web Checkout / Manual WA Order
    menunggu_pembayaran --> dibayar : Payment Settled (Midtrans / Manual)
    menunggu_pembayaran --> menunggu_bayar_kadaluarsa : Payment Window Expired
    menunggu_pembayaran --> dibatalkan : Cancelled

    menunggu_bayar_kadaluarsa --> dibayar : Late Webhook Settled
    menunggu_bayar_kadaluarsa --> dibatalkan : Closed

    dibayar --> perlu_revisi_desain : Design QC Rejected
    perlu_revisi_desain --> diproduksi : Revision Approved
    dibayar --> diproduksi : Design Approved / Plain Apparel
    dibayar --> dibatalkan : Cancelled (Auto Refund Request)

    diproduksi --> qc_selesai : Production Complete
    qc_selesai --> siap_diambil : Store Pickup
    qc_selesai --> dikirim : Courier Shipped
    siap_diambil --> selesai : Picked Up
    dikirim --> selesai : Delivered

    dibatalkan --> direfund : Refund Processed
    selesai --> [*]
    direfund --> [*]
```

---

## Key Features & Technical Challenges

All explanations below are conceptual summaries — no proprietary client source code is included.

### 1. Idempotent Payments & Anti Double-Charge Protection
- **Problem:** Customers clicking "Pay" repeatedly or unstable network retries can create multiple active Midtrans Snap transactions for the same order, risking double payments or conflicting webhook updates.
- **Approach:** Added a nullable unique `active_order_id` constraint on the `payments` table to enforce **at most one active payment attempt per order** at the database level. Active Snap sessions are safely reused inside a `DB::transaction` with `lockForUpdate()`. Outbound reconciliation calls to Midtrans happen **outside** the database transaction (preventing long-held locks), and any ambiguous or mismatched state is flagged with `needs_reconciliation` for manual review instead of silently changing order state. Midtrans endpoints are also checked against an explicit HTTPS host allow-list to mitigate SSRF risks.

### 2. Strict Order State Machine & Automatic Refund Triggers
- **Problem:** Allowing arbitrary status updates from the UI lets staff accidentally jump orders forward (e.g., skipping design QC or shipping an unpaid order) and creates race conditions when webhooks fire simultaneously with admin edits.
- **Approach:** Modeled allowed transitions in a dedicated `OrderStatus` enum and routed every mutation through a single `OrderWorkflowService`. Each transition acquires a pessimistic row lock (`SELECT ... FOR UPDATE`), validates legality against the latest database state (including safely recovering late webhooks from `menunggu_bayar_kadaluarsa` back to `dibayar`), appends an immutable `order_status_logs` audit entry, and automatically creates a refund request if an already-paid order is cancelled.

### 3. Hybrid Web + Manual Order Numbering & DP/Pelunasan Tracking
- **Problem:** Retail apparel clients receive both self-service website orders and bulk community orders negotiated on WhatsApp with down payments (DP) and later final settlement.
- **Approach:** Unified both channels under a single `orders` and `payments` schema with source-prefixed unique invoice numbers (`WEB-` for online checkouts, `WA-` for admin-recorded orders) verified against collisions inside the order-creation transaction. Admin orders support split payment stages (`dp` and `pelunasan`), automatically computing remaining balance, payment status badge, and cashflow ledger entries once each stage is settled.

### 4. Guest Session Hardening & Atomic Cart/Design Merging
- **Problem:** Shoppers should be able to design custom apparel and fill carts before creating an account, without exposing raw guest tokens if database backups leak or losing work upon login.
- **Approach:** Guest `session_token` values are hashed with **SHA-256** (64-char indexed digest) before storage in `carts` and `designs`. When the guest signs in or registers, `MergeGuestCartService` locks the guest designs and active cart inside a database transaction, transfers ownership to the authenticated customer, merges items into any existing active cart, and clears the guest token.

### 5. Role-Based Access Control (RBAC) & Scoped Payloads
- **Problem:** Operational staff need to monitor orders, production queues, and design QC without exposing sensitive monthly revenue and cashflow totals.
- **Approach:** Separated customer and admin authentication tokens under Laravel Sanctum, enforced `admin` vs. `owner` roles via middleware (`EnsureAdminRole`), and applied payload whitelisting in API responses (e.g., omitting `keuangan_bulan_ini` and pending refund counts on the dashboard endpoint unless the caller's role permits viewing financial data).

### 6. Versioned Screen-Printing Cost Calculator (HPP & Quotes)
- **Problem:** Updating ink, polyfilm, operator, or fabric rates in place retroactively distorts historical quotes and makes pricing disputes hard to audit.
- **Approach:** Built `SablonCalculatorService` with **immutable rate versioning** (`rate_versions` and `rate_items`). Every tariff update writes a new active version inside a transaction while preserving prior snapshots. The calculator computes full-package (`kaos_sablon`) and print-only (`sablon_saja` / maklon) breakdowns simultaneously across 7 print positions, warns about zero-value tariff entries, and converts simulations directly into stored customer quotes.

### 7. Query Optimization & Production Proxy Hardening
- **Problem:** Operational dashboards slow down quickly when every KPI badge runs a separate `COUNT(*)` query, and large design uploads fail behind reverse proxies when timeouts or DNS caching are misconfigured.
- **Approach:** Consolidated all dashboard order/DTF KPI counts into a **single conditional `SUM(...)` SQL query**, added composite MySQL indexes on `(customer_id, status)`, `payments.midtrans_transaction_id`, `payments.needs_reconciliation`, and `carts.expires_at`, fixed eager-loading in cart endpoints, configured dynamic Docker DNS resolution with aligned 120s upload timeouts in Nginx, and scoped trusted proxy headers for real client IP logging behind Docker and Tailscale.

---

## Screenshots

All screenshots below are real captures from the built Vue 3 frontend populated exclusively with **dummy data** (fictional customers, orders, banners, and demo figures).

### Storefront & Catalog (Desktop)
![Storefront homepage showing hero banner and product categories](screenshots/01-storefront-desktop.png)

### 2D Custom Design Studio (Desktop)
![Interactive 2D custom design studio using Konva canvas with print boundary and text controls](screenshots/02-design-studio-desktop.png)

### Admin Operational Dashboard (Desktop)
![Admin dashboard with SLA alerts, order KPIs, 7-day order trend chart, and monthly cashflow summary](screenshots/03-admin-dashboard-desktop.png)

### Admin Order Management (Desktop)
![Admin order list with status tabs, SLA indicators, and web plus manual WhatsApp DP orders](screenshots/04-admin-orders-desktop.png)

### Screen-Printing Cost Calculator (Desktop)
![Admin screen-printing calculator with live HPP breakdown, ink selection, and rate version tracking](screenshots/05-admin-calculator-desktop.png)

### Mobile Storefront (Responsive)
<img src="screenshots/06-storefront-mobile.png" alt="Mobile responsive storefront view" width="320" />

---

## Outcome & Status

- **Status:** Built and deployed via **Docker Compose** and **GitHub Actions CI/CD** to a **Proxmox VM over Tailscale** (private client deployment).
- **Engineering Scope Delivered:**
  - `357` git commits covering customer e-commerce, 2D design studio, and back-office ERP features
  - `142` REST API route definitions backed by `61` MySQL migrations
  - `33` backend PHPUnit feature test suites (including MySQL 8.0 concurrency tests) plus frontend unit tests running in CI before every deploy
  - Dedicated security hardening pass (hashed guest tokens, SSRF endpoint allow-listing, RBAC payload scoping, trusted proxy IP validation, and upload size/timeout enforcement)
- **Business Metrics:** Client revenue, conversion, and order-volume figures are confidential and intentionally omitted.

---

## Notice

This repository is a portfolio case study only and does not include client source code, database dumps, environment credentials, or real customer data.
