# PlateBeam OS — Complete Codebase & Database Review Report

**Review Date:** 2026-11-28  
**Workspace:** `/home/syed/Workspace/PlateBeam`  
**Supabase Project:** `platebeam` (`bvvxjghfyckzsayepclu`, `ap-southeast-1`, PostgreSQL `17.12.0.002`, `ACTIVE_HEALTHY`)

---

## 1. What PlateBeam Is All About

**PlateBeam OS** is a multi-tenant, dual-mode **Restaurant Operating System** built on a zero-app web stack. It synchronizes **guests**, **front-of-house (FOH) floor staff**, **back-of-house (BOH) kitchen stations**, **restaurant owners/managers**, and **platform super-admins** around a single live table session—without requiring guests to download a native app or restaurants to lock into proprietary POS hardware.

### Core Value Proposition
- **Zero-App Guest Dining (`/t/[qrToken]`):** Guests scan an HMAC-SHA256 signed table QR code to browse a scheduled, dietary/allergen-filtered menu, customize modifiers, share a collaborative table cart, place multi-round orders, track live KDS cook countdowns, play wait-time mini-games (Spice Quiz), summon waiters, split bills 3 ways (Equal, By Item, Custom), pay via local/global rails, and leave post-meal reviews.
- **FOH Floor & Assisted POS (`/pos/[outletSlug]`):** Waiters, captains, and cashiers manage a live floor map, inspect active table sessions, approve QR orders (when policy requires), claim service requests, run assisted POS, open/close cash shifts with Z-Reports, and preview 80mm thermal receipts.
- **Station-Routed Kitchen Display System (`/kds/[outletSlug]`):** High-contrast dark kitchen console with station columns, live SLA timers (`ON_TIME`, `WARNING` > 75%, `OVERDUE` > 100%), keyboard bump-bar shortcuts (`1–9`, `Space`, `R`), manager-PIN-gated cancellations once cooking starts, and ESC/POS KOT generation.
- **Owner Command Center (`/dashboard`) & SaaS Admin (`/admin`):** Live KPIs, 24-hour revenue buckets, payment mix, Menu Engineering (Star / Plowhorse / Puzzle / Dog), instant 86'ing & dish creation, BOM recipe inventory tracking, 3-layer RBAC overrides, immutable audit logs, QR anti-spoofing policies, and multi-tenant provisioning.
- **Offline & Hardware Resilience:** IndexedDB delta-sync queue (`src/lib/offline/`) keeps FOH POS and KDS operational on unreliable venue Wi-Fi, while a standalone Node/TCP print bridge (`scripts/print-bridge.ts`) drives 58mm/80mm LAN ESC/POS thermal printers and RJ11 cash drawers.

---

## 2. Tech Stack & Runtime Architecture

| Layer | Technology |
| --- | --- |
| **Framework** | Next.js (`latest`, App Router, `cacheComponents: true`, `partialPrefetching: true`) + React (`latest`, 19.2 conventions) |
| **Language & Styling** | TypeScript `5.8.3` (`strict`), Tailwind CSS `4.1.0`, `lucide-react` |
| **Database & ORM** | PostgreSQL 17 (Supabase) + Drizzle ORM `0.43.1` with dual-dialect schemas (`pg` and `mysql`) |
| **Validation** | Zod `3.25.0` (`src/lib/schemas/index.ts`) |
| **Offline Storage** | IndexedDB via `idb` `8.0.3` |
| **Auth / Realtime / Storage** | Pluggable ports: Supabase (`@supabase/ssr`, `@supabase/supabase-js`) or Portable (JWT, SSE, S3) |
| **Testing** | Vitest `3.1.3` (unit tests) + Playwright `1.52.0` (configured in `playwright.config.ts`) |

### Next.js 16 Conventions & Network Boundary
- **`next.config.ts`:** Enables `cacheComponents: true` and `partialPrefetching: true`, with custom `cacheLife` profiles (`menuCatalog`: stale 60s / revalidate 300s / expire 3600s; `analyticsLive`: stale 10s / revalidate 30s / expire 120s).
- **`src/server/queries/cached-queries.ts`:** Uses `'use cache'`, `cacheLife(...)`, and `cacheTag(...)` (`menu-catalog`, `inventory`, `analytics-live`) for cached server reads.
- **`src/proxy.ts`:** Implements Next.js 16's `proxy(request: NextRequest)` network boundary (replacing `middleware.ts`). Handles route aliases (`/qr/*` → `/t/*`, `/ops/pos` → `/pos/zaika-bistro`, `/ops/kds` → `/kds/zaika-bistro`, `/ops/dashboard` → `/dashboard`, `/ops/admin` → `/admin`), injects `x-trace-id` and subdomain-derived `x-tenant-slug`, and enforces session cookie / Supabase auth redirects to `/login` for protected prefixes (`/dashboard`, `/pos`, `/kds`, `/admin`).

---

## 3. Hexagonal Backend Architecture (`src/server/`)

PlateBeam separates pure domain logic from infrastructure via **Ports & Adapters** wired in `src/server/container.ts` (`createContainer()` / `getContainer()`).

### 3.1 Ports (`src/server/ports/`)
- `repositories.port.ts` — `RepositoryRegistry` covering `tenantOutlet`, `rbac`, `floor`, `menu`, `sessionOrder`, `serviceRequest`, `billing`, `engagement`, `inventory`, `audit`, and `shift`.
- `auth.port.ts` — Session verification, email/password login, and POS PIN verification.
- `payment.port.ts` — Payment initiation and webhook verification.
- `realtime.port.ts` — Channel broadcasting for floor, KDS, cart, and service requests.
- `storage.port.ts` — Asset/receipt storage abstraction.
- `print.port.ts` — Thermal KOT/Bill/Cash-drawer job queue.

### 3.2 Core Domain Services (`src/server/core/`)
- **`rbac.service.ts`:** Implements the 3-layer RBAC formula `(Role Default Permissions + Per-User Explicit GRANTs) - Per-User Explicit DENYs` where `DENY` always wins (`resolveEffectivePermissions`), wildcard matching (`*`, `domain:*`), and immutable audit logging (`SENSITIVE_AUDIT_ACTIONS`, `writeAuditLog`).
- **`qr-security.service.ts`:** HMAC-SHA256 signed, non-sequential table QR tokens (`generateSignedQrToken`, constant-time `verifySignedQrToken`), one-tap token rotation (`rotateTableQrToken`), and Haversine geofence distance checks (`haversineDistanceMeters`).
- **`menu.service.ts`:** Time-windowed category scheduling (`isCategoryActiveAtTime` supporting overnight windows and outlet timezones), dietary/allergen/spice/search filtering (`getCategorizedMenu`), instant 86'ing, and upsell rule matching.
- **`order-kds.service.ts`:** Multi-round order placement, strict KDS state machine (`validateKdsTransition`: `PENDING -> ACCEPTED -> PREPARING -> READY -> SERVED`, with manager PIN required to cancel `PREPARING`/`READY` items), SLA severity calculation (`getTicketSlaSeverity`), and station-grouped KOT firing (`fireStationKots`).
- **`billing.service.ts`:** Exact integer minor-unit (`*Minor`) arithmetic throughout. Implements Hamilton largest-remainder distribution (`distributeMinorByWeights`, `distributeMinorEqually`) for zero-drift tax component and split-bill allocation, inclusive/exclusive multi-component tax slabs (`calculateSessionBill`), pre-tax tipping (`calculatePreTaxTipMinor`), idempotent payment initiation, and webhook reconciliation.
- **`engagement.service.ts`:** Live cook countdown estimation (`estimateCookCountdown`) from KDS station queue depth and prep times, Spice Quiz mini-game (`SPICE_QUIZ_QUESTIONS`), loyalty points/tiers, and low-rating manager alerts.
- **`analytics.service.ts`:** Owner KPIs (`computeOwnerKpis`), 24-hour revenue buckets (`computeHourlyRevenueBuckets`), menu engineering quadrants (`STAR`, `PLOWHORSE`, `PUZZLE`, `DOG`), and shift register open/close Z-Report variance math.
- **`escpos.service.ts`:** Driverless ESC/POS byte-buffer generator for 58mm (32-col) and 80mm (48-col) thermal printers, RJ11 cash drawer kick (`ESC p`), and monospaced text preview formatters (`formatKotPreviewLines`, `formatBillPreviewLines`).

### 3.3 Adapters (`src/server/adapters/`)
- **Database:** `drizzle/repositories.adapter.ts` (PostgreSQL or MySQL via `DB_DIALECT`) and `supabase/rest-repositories.adapter.ts` (fallback when `DATABASE_URL` is absent and Supabase secret env vars are present).
- **Auth / Realtime / Storage / Print:** `supabase/{auth,realtime,storage}.adapter.ts` vs. `portable/{jwt-auth,sse-realtime,s3-storage,print}.adapter.ts`.
- **Payments (`src/server/adapters/payments/`):** `sslcommerz.adapter.ts`, `razorpay.adapter.ts`, `stripe.adapter.ts`, `cash-edc.adapter.ts`, and `sandbox.adapter.ts`.

---

## 4. Database Architecture & Live Supabase Review

### 4.1 Live Supabase Project State
- **Project:** `platebeam` (`bvvxjghfyckzsayepclu`), Region: `ap-southeast-1`, Status: `ACTIVE_HEALTHY`, Engine: PostgreSQL `17.12.0.002`.
- **Applied Migrations (`supabase_migrations`):**
  1. `20261125190007` — `0001_schema` (26 tables)
  2. `20261125190022` — `0002_rls_policies` (multi-tenant RLS + `app_runtime_role`)
- **Installed Extensions:** `pg_stat_statements` (`1.11`), `pgcrypto` (`1.3`), `plpgsql` (`1.0`), `supabase_vault` (`0.3.2`), `uuid-ossp` (`1.1`).

### 4.2 Schema Inventory & Live Row Counts (26 Tables)
All 26 tables use UUID primary keys, `BIGINT` minor currency units (`*_minor`), and `tenant_id` foreign keys (`ON DELETE RESTRICT` on core entities). Live seeded data represents **Zaika Bistro & Bar** (`slug: zaika-bistro`, `PRO`, `ACTIVE`, `BDT`) with 2 outlets (`zaika-bistro` Downtown Flagship and `downtown` Downtown Express).

| Domain | Table | Live Rows | Key Purpose |
| --- | --- | ---: | --- |
| **Tenancy & Auth** | `tenants` | 1 | SaaS tenant root, plan, status, currency |
| | `outlets` | 2 | Venue locations, timezone, Wi-Fi, geofence & QR policy JSONB |
| | `roles` | 4 | `OWNER`, `CAPTAIN`, `CASHIER`, `CHEF` permission arrays |
| | `users` | 4 | Staff accounts, `password_hash`, `pos_pin_hash` |
| | `user_permission_overrides` | 0 | Per-user `GRANT` / `DENY` RBAC overrides |
| **Floor & Kitchen** | `floor_zones` | 4 | Dining zones (`Main Dining`, `Garden Patio`, `VIP Lounge`, `Bar Counter`) |
| | `dining_tables` | 6 | Coordinates (`pos_x`, `pos_y`), `qr_token`, `active_session_id` |
| | `kitchen_stations` | 4 | KDS stations (`Hot Grill`, `Tandoor`, `Cold & Salads`, `Bar & Beverages`), SLA |
| **Menu & Pricing** | `menu_categories` | 4 | Scheduled categories (`schedule_rules` JSONB) |
| | `tax_slabs` | 2 | Basis-point (`rate_bps`) inclusive/exclusive multi-component slabs |
| | `menu_items` | 12 | Dish catalog, `base_price_minor`, dietary, allergens, 86 flag |
| | `item_variants_modifiers` | 4 | Modifier groups, `price_delta_minor`, `max_select` |
| | `upsell_rules` | 2 | Trigger item/category → suggested item + promo price |
| **Orders & Service** | `guests` | 0 | Guest profiles, loyalty points & tier |
| | `table_sessions` | 1 | Dine-in/takeaway session totals (`*_minor`), status |
| | `orders` | 6 | Multi-round orders (`round_number`, `source`, `status`) |
| | `order_items` | 6 | Item snapshots, station routing, `kds_status`, prep timestamps |
| | `service_requests` | 5 | Waiter/Water/Napkins/Cutlery/Bill/Help alerts |
| **Billing & Shifts** | `invoices` | 0 | Statutory invoices with `tax_breakdown` JSONB |
| | `payments` | 3 | Idempotent payment records, provider/method, webhook payload |
| | `shift_registers` | 0 | Cashier opening float, sales by method, petty cash, Z-Report variance |
| **Engagement & Ops** | `reviews` | 0 | 1–5 star ratings, tags, `manager_notified` |
| | `mini_game_sessions` | 1 | Wait-time mini-game scores & reward coupons |
| | `inventory_items` | 6 | SKU stock (`NUMERIC(12,3)`), reorder level, unit cost |
| | `menu_item_recipes` | 8 | BOM mapping menu items → inventory deductions |
| | `audit_logs` | 0 | Immutable before/after JSONB audit trail |

### 4.3 Multi-Tenant Security & RLS
- **All 26 tables** in `public` have `ENABLE ROW LEVEL SECURITY` and `FORCE ROW LEVEL SECURITY` enabled (`rowsecurity = true` verified on `pg_tables`).
- **`0002_rls_policies.sql`** creates:
  - Non-privileged `app_runtime_role` (`NOLOGIN NOINHERIT`, no `BYPASSRLS`).
  - `SECURITY INVOKER` helper `public.current_app_tenant_id()` with `SET search_path = ''` reading `NULLIF(current_setting('app.tenant_id', true), '')::uuid`.
  - `RESTRICTIVE` `tenant_isolation_policy` on `public` + `PERMISSIVE` `authenticated_tenant_access` for `authenticated, app_runtime_role`, blocking `anon` from direct table access.
- **`withTenantTx()` (`src/server/db/client.ts`):** Executes `SELECT set_config('app.tenant_id', ${tenantId}, true)` inside every PostgreSQL transaction so PgBouncer transaction pooling (`prepare: false`) never leaks tenant context across requests.

### 4.4 Supabase Advisors & Schema Drift Findings
- **Security Advisor:** `0` lints (clean).
- **Health Advisor:** `0` lints (clean).
- **Performance Advisor:**
  - `unindexed_foreign_keys` (INFO): **51** foreign key constraints across tables lack covering single-column indexes (e.g., `order_items_menu_item_id_fkey`, `payments_invoice_id_fkey`, `audit_logs_actor_user_id_fkey`). Low impact at current seed volume, but worth indexing before high-concurrency production load.
  - `unused_index` (INFO): **5** indexes have 0 scans so far (`idx_guests_tenant_phone`, `idx_guests_tenant_email`, `idx_sessions_tenant_outlet_status`, `idx_orders_tenant_outlet_created`, `idx_invoices_tenant_session`), expected on a lightly exercised seed database.
- **Schema vs. Application Enum Drift (Important Finding):**
  Comparing live PostgreSQL `CHECK` constraints (`pg_constraint`) against `src/server/db/types.ts`:
  1. **`dining_tables.status` & `order_items.kds_status`:** The live DB has already been widened beyond `0001_schema.sql` to accept both legacy (`AVAILABLE`/`OCCUPIED`, `NEW`) and application (`VACANT`/`ORDERING`/`EATING`/`CALLING_WAITER`, `PENDING`) values.
  2. **`orders.status`:** Live DB `orders_status_check` allows `DRAFT, PENDING, CONFIRMED, IN_KITCHEN, COMPLETED, CANCELLED`, whereas `src/server/db/types.ts` defines `PENDING_APPROVAL, CONFIRMED, IN_PROGRESS, COMPLETED, CANCELLED`.
  3. **`service_requests.status`:** Live DB `service_requests_status_check` allows `OPEN, ACKNOWLEDGED, RESOLVED`, whereas `types.ts` defines `OPEN, CLAIMED, RESOLVED, CANCELLED`.
  4. **`payments.status`:** Live DB `payments_status_check` allows `PENDING, SUCCEEDED, FAILED, REFUNDED`, whereas `types.ts` defines `PENDING, AUTHORIZED, CAPTURED, FAILED, REFUNDED, DUPLICATE_FLAGGED`.
  - *Impact:* Inserting `PENDING_APPROVAL`, `IN_PROGRESS`, `CLAIMED`, `AUTHORIZED`, `CAPTURED`, or `DUPLICATE_FLAGGED` directly into PostgreSQL will fail `CHECK` constraints unless a migration aligns those three `CHECK` constraints (and `0001_schema.sql` / `supabase` migrations are updated to match `types.ts`).

---

## 5. API v1 Surface (`src/app/api/v1/`)

45 Next.js Route Handlers expose a documented OpenAPI 3.1 REST API (`/api/v1/openapi.json`):
- **System:** `GET /health` (DB dialect, connectivity, active adapters), `GET /openapi.json`.
- **Auth & Staff:** `/auth/session`, `/auth/pin`, `/staff/pin/verify`.
- **Guest QR & Session:** `/public/qr/[qrToken]/bootstrap`, `/sessions/[sessionId]/cart`, `/sessions/[sessionId]/orders`, `/sessions/[sessionId]/service-requests`, `/sessions/[sessionId]/split-bill/calculate`, `/sessions/[sessionId]/payments/initiate`, `/sessions/[sessionId]/loyalty/redeem`, `/sessions/[sessionId]/games`, `/sessions/[sessionId]/reviews`, `/invoices/[invoiceId]/receipt`.
- **FOH & KDS:** `/pos/[outletSlug]/bootstrap`, `/floor/tables/[tableId]/operations`, `/orders/[orderId]/approve`, `/service-requests/[id]/claim`, `/kds/[outletSlug]/tickets`, `/kds/[outletSlug]/tickets/[orderId]/kot-preview`, `/kds/order-items/[itemId]/status`, `/kds/tickets/[orderId]/recall`.
- **Offline & Print:** `/sync/delta`, `/realtime/stream`, `/print-bridge/jobs`.
- **Analytics & Shifts:** `/analytics/outlets/[outletId]/live`, `/analytics/outlets/[outletId]/reports`, `/analytics/outlets/[outletId]/shifts`, `/analytics/shifts`, `/analytics/shifts/close`.
- **Admin & Webhooks:** `/admin/{tenants,tenants/[tenantId]/status,outlets,outlets/[outletId]/policy,menu,menu-items/[itemId]/availability,inventory,inventory/adjust,staff,rbac/overrides,tax-slabs,upsells,audit-logs}`, `/webhooks/payments/[provider]`.

---

## 6. Frontend Surfaces & Design System (`src/app/` & `src/components/`)

PlateBeam implements a dual-mode visual identity (`DESIGN.md`, `src/app/globals.css`, `src/app/layout.tsx` with `Inter` + `JetBrains Mono`):
- **Operations Mode (Obsidian `#09090B` / Carbon `#111115` + Beam Orange `#FF5412`):**
  - `/` (`src/app/page.tsx`) — Landing hero & 6-channel launchpad.
  - `/login` (`src/components/auth/LoginClient.tsx`) — Staff email + PIN keypad clearance.
  - `/pos/[outletSlug]` (`src/components/ops/PosFloorClient.tsx`) — Floor map, table inspector, captain approval, assisted POS, Z-Report.
  - `/kds/[outletSlug]` (`src/components/ops/KdsConsoleClient.tsx`) — 3-station KDS, SLA timers, keyboard shortcuts, thermal KOT preview.
  - `/dashboard` (`src/components/ops/OwnerDashboardClient.tsx`) — Owner BI, menu/86 + Add Dish, BOM inventory, RBAC & audit, review recovery (with `loading.tsx` and `error.tsx` boundaries).
  - `/admin` (`src/components/ops/SuperAdminClient.tsx`) — Multi-tenant SaaS provisioning.
  - `/demo` (`src/components/ops/DemoSplitClient.tsx`) — Split-view simulator pairing Ops workspaces with a docked `395px` Guest QR phone frame.
- **Guest Dining Mode (Warm Cream `#FAF7F2` + Zinc `#18181B` + Beam Orange `#FF5412`):**
  - `/t/[qrToken]` (`src/components/guest/GuestPortalClient.tsx` + 10 modular dialogs/cards) — 5-tab mobile flow (Menu, Cart, Wait, Help, Bill) with `MenuBrowser`, `ItemModifierDialog`, `CartDrawer`, `PairingUpsellDialog`, `WaitExperienceCard`, `SpiceQuizDialog`, `CallWaiterDialog`, `OrderTabTracker`, `SplitBillCheckoutDialog`, and `ReceiptReviewDialog`.
- **UI Primitives (`src/components/ui/`):** Native `<dialog>` (`Dialog.tsx`), HTML Popover API toast region (`ToastRegion.tsx`), `ResponsiveTable.tsx`, and `ThemeToggle.tsx`.

---

## 7. Offline Sync & Print Bridge

- **IndexedDB Delta-Sync (`src/lib/offline/db.ts`, `src/lib/offline/sync-manager.ts`):** Stores `mutations` (`PLACE_ORDER`, `KDS_STATUS`, `SERVICE_REQUEST_CLAIM`), `snapshots`, and `meta` (`clientId`) in `platebeam-offline`, requests `navigator.storage.persist()`, and auto-flushes queued idempotent mutations to `/api/v1/sync/delta` when `online` fires.
- **Thermal Print Bridge (`scripts/print-bridge.ts`):** Standalone Node daemon polling `/api/v1/print-bridge/jobs`, streaming raw ESC/POS buffers over TCP port `9100` to LAN printers (or `DRY_RUN=1` stdout), and acknowledging printed jobs.

---

## 8. Verification & Test Results

Executed during this review against `/home/syed/Workspace/PlateBeam`:

| Check | Command | Result |
| --- | --- | --- |
| **TypeScript** | `npm run typecheck` (`tsc --noEmit`) | Passed (0 errors) |
| **ESLint** | `npm run lint` (`eslint src`) | Passed (0 errors) |
| **Unit Tests** | `npm test` (`vitest run`) | Passed: **2 files, 9/9 tests** (`tests/unit/core.test.ts` 6 tests, `tests/unit/backend-api.test.ts` 3 tests) |
| **E2E Suite** | `playwright.config.ts` | Configured (`./tests/e2e`, Chromium + Mobile Chrome); `tests/e2e` directory not yet populated |

---

## 9. Summary of Strengths & Recommended Next Steps

### Strengths
1. **Clean Hexagonal Isolation:** Domain logic in `src/server/core/` is vendor-agnostic, testable, and cleanly separated from Supabase/Drizzle/Stripe/SSLCommerz/Razorpay adapters.
2. **Strong Multi-Tenant Defense-in-Depth:** `FORCE ROW LEVEL SECURITY` + `app_runtime_role` + `withTenantTx()` `set_config('app.tenant_id', ..., true)` + zero Supabase security/health advisor lints.
3. **Exact Money & Hospitality Edge Cases:** Integer minor units, Hamilton largest-remainder split/tax distribution, KDS manager-PIN void protection, and offline IndexedDB mutation queueing.

### Recommended Next Steps
1. **Align PostgreSQL `CHECK` Constraints with `src/server/db/types.ts`:** Add a Supabase migration updating `orders_status_check`, `service_requests_status_check`, and `payments_status_check` (and matching `supabase/migrations/0001_schema.sql`) so application statuses (`PENDING_APPROVAL`, `IN_PROGRESS`, `CLAIMED`, `CAPTURED`, `AUTHORIZED`, `DUPLICATE_FLAGGED`) persist cleanly in Postgres.
2. **Add Covering Foreign-Key Indexes:** Address the 51 `unindexed_foreign_keys` INFO notices on high-traffic tables (`orders`, `order_items`, `payments`, `table_sessions`, `service_requests`) before production scale.
3. **Populate `tests/e2e/`:** Implement Playwright end-to-end tests covering the QR → Order → KDS → Split-Bill → Review flow.
