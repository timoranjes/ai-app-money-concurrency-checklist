# AI-App Money & Concurrency Checklist (`CLAUDE.md` Guardrails)

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

A zero-signup, drop-in `CLAUDE.md` guardrail template and pre-launch checklist for founders and engineers building POS, booking, ERP, or Stripe apps with **Claude Code, Cursor, Lovable, or Replit**.

Generic linters and secret scanners catch leaked API keys and syntax errors. They routinely miss the four bug classes that silently break production ledgers:

1. **DB Transaction Locking & Concurrency Races** (`LOCK-*`)
2. **Stripe & Webhook Idempotency / Replay** (`HOOK-*`)
3. **Integer-Cent Money & Tax/GST Rounding** (`MONEY-*`)
4. **Auth / RBAC & Tenant Isolation** (`AUTH-*`)

Drop the `CLAUDE.md` block below (or copy [`CLAUDE.md`](CLAUDE.md)) into your repository root so your AI coding assistant stops writing these patterns in the first place.

---

## Why Local Tests Pass While Production Breaks (`WORK SAMPLE · SYNTHETIC DATA`)

On a synthetic 4-file (`105` LOC) **Kestrel POS** test fixture (`WORK SAMPLE · SYNTHETIC DATA`, zero real client or account data), standard happy-path single-request tests pass, yet deterministic stress checks expose three immediate ledger breaks:

| Defect Class | Synthetic Repro Scenario | Broken Outcome | Patched Outcome |
| --- | --- | --- | --- |
| **Inventory Race** (`LOCK-APP-001`) | `stock = 1`, 2 parallel checkout requests | Both requests pass `SELECT stock`, overselling inventory to **`-1`** | Atomic `UPDATE ... WHERE stock >= 1`: 1 accepted, 1 rejected (`409`) |
| **Stripe Replay** (`HOOK-APP-002`) | `evt_syn_checkout_001` delivered twice (`$125.00`) | No deduplication store credits **`$250.00`** (**`+$125.00` overcredit**) | `INSERT ... ON CONFLICT DO NOTHING`: credits **`$125.00`**, blocks replay |
| **Tax Penny-Drift** (`MONEY-APP-002`) | 8.25% tax on 3-item `$36.96` ticket (`LATTE-12`, `PASTRY-03`, `BEANS-1LB`) | Per-line float tax sums to `$3.04` (`$40.00` total) vs Stripe `$3.05` (`$40.01`) = **`-$0.01` drift** | Order-level integer cents match Stripe **`$40.01`** exactly |

---

## Quick Start (60 Seconds)

1. Copy [`CLAUDE.md`](CLAUDE.md) (or the **Drop-In `CLAUDE.md` Guardrail Template** section below) into your project's `CLAUDE.md` (or `.cursorrules` / system rules file).
2. Run through the 4-class pre-launch checklist before enabling live Stripe keys or onboarding paying tenants.
3. Add at least one parallel-request test and one duplicate-webhook test to your CI suite.

---

## Pre-Launch Checklist (4 Classes · 12 Core Rules)

### 1. DB Transaction Locking & Concurrency Races
- [ ] **`LOCK-SQL-001`**: Every idempotency key, Stripe `event_id`, payment intent ID, and reservation slot has a database-level `UNIQUE` constraint (not just an application `if exists` check).
- [ ] **`LOCK-APP-001`**: No read-modify-write races (`SELECT stock` -> `if stock >= qty` -> `UPDATE stock = stock - qty`) in application code. Use atomic conditional updates (`UPDATE inventory_items SET stock = stock - $1 WHERE id = $2 AND stock >= $1 RETURNING stock`) or `SELECT ... FOR UPDATE` inside a single DB transaction.

### 2. Stripe & Webhook Idempotency / Replay
- [ ] **`HOOK-APP-001`**: Every Stripe webhook route reads the **raw request body** and verifies `stripe.webhooks.constructEvent(rawBody, sig, webhookSecret)` before inspecting `event.type` or `event.data`.
- [ ] **`HOOK-APP-002`**: Every webhook handler records `event.id` in a `UNIQUE`-constrained table via `INSERT ... ON CONFLICT DO NOTHING` inside the **same DB transaction** as the balance/order update, returning `200` on duplicates without re-applying side effects.
- [ ] **`HOOK-APP-003`**: Every outbound mutating Stripe API call (`paymentIntents.create`, `refunds.create`, `transfers.create`, `checkout.sessions.create`) passes a deterministic `idempotencyKey` / `idempotency_key` derived from your internal order or attempt ID.
- [ ] **`HOOK-APP-004`**: No external side effects (Stripe charges, emails, third-party API calls) are fired inside an open DB transaction before `COMMIT`. Commit state first (or use an outbox table) so a rollback cannot leave an orphaned charge.

### 3. Integer-Cent Money & Tax/GST Rounding
- [ ] **`MONEY-SQL-001`**: All SQL money, price, tax, discount, and fee columns use `INTEGER` / `BIGINT` minor units (cents) or exact `NUMERIC(12, 4)` where sub-cent unit rates are legally required. Never `FLOAT`, `DOUBLE PRECISION`, or `REAL`.
- [ ] **`MONEY-APP-001`**: All application money arithmetic runs on integer cents (or an exact decimal library such as `Decimal` in Python / `dinero.js` or integer math in TypeScript). Never JS `number` float multiplication for currency.
- [ ] **`MONEY-APP-002`**: Tax/GST/VAT rounding policy is explicit and matches your payment processor (e.g., order-level integer-cent rounding with half-up / banker's rounding documented), avoiding per-line float drift on multi-item receipts.

### 4. Auth / RBAC & Tenant Isolation
- [ ] **`AUTH-SQL-001`**: Multi-tenant and transactional tables in Postgres/Supabase enable Row-Level Security (`ENABLE ROW LEVEL SECURITY`) with explicit `SELECT`/`INSERT`/`UPDATE`/`DELETE` policies scoped to the authenticated tenant/user.
- [ ] **`AUTH-APP-001`**: Server handlers never trust `price`, `unit_price`, `amount`, `discount`, `role`, or `tenant_id` from the client request body or query params. Always derive identity/tenant from a verified JWT/session and look up prices/discounts from the database.
- [ ] **`AUTH-APP-002`**: Every DB query and mutation on tenant-owned records explicitly scopes `WHERE tenant_id = $verified_tenant_id` (or `owner_id = $verified_user_id`), even when RLS is enabled (defense in depth).

---

## Drop-In `CLAUDE.md` Guardrail Template

Copy everything inside the fenced block below into your repo's `CLAUDE.md`:

````markdown
## Money, Concurrency & Tenant Safety Rules (Mandatory)

When editing SQL schemas, checkout routes, booking flows, inventory updates, Stripe webhooks, or multi-tenant APIs, follow every rule below without exception:

### DB Locking & Concurrency
- [LOCK-SQL-001] Add a DB-level `UNIQUE` constraint to every idempotency key, webhook `event_id`, external payment ID, and unique booking slot. Never rely on app-level existence checks alone.
- [LOCK-APP-001] Never check-then-update stock, balance, credits, or seats in app code. Always use an atomic conditional update (`UPDATE ... SET col = col - $qty WHERE id = $id AND col >= $qty RETURNING col`) or `SELECT ... FOR UPDATE` inside a single DB transaction.

### Stripe & Webhook Idempotency
- [HOOK-APP-001] Every Stripe webhook endpoint must verify the raw request body signature with `constructEvent` before reading `event.type` or `event.data`. Never parse JSON before signature verification.
- [HOOK-APP-002] Deduplicate every webhook by `event.id` using `INSERT INTO processed_webhook_events (event_id) VALUES ($1) ON CONFLICT DO NOTHING` inside the same DB transaction as the state change. If 0 rows are inserted, return `200` and skip side effects.
- [HOOK-APP-003] Pass a deterministic `idempotencyKey` (Node) or `idempotency_key` (Python) on every mutating Stripe API call (charges, PaymentIntents, refunds, transfers, Checkout sessions).
- [HOOK-APP-004] Never invoke external network calls (Stripe, email, SMS, third-party webhooks) inside an open DB transaction before `COMMIT`. Persist intent first or use an outbox pattern.

### Money & Tax Arithmetic
- [MONEY-SQL-001] Store all money, tax, discount, and fee values in SQL as `INTEGER` or `BIGINT` minor units (cents). Never use `FLOAT`, `DOUBLE`, or `REAL`.
- [MONEY-APP-001] Perform all currency arithmetic in integer cents (or exact `Decimal` in Python). Never compute money or tax with IEEE-754 floating-point numbers.
- [MONEY-APP-002] Compute order tax/GST from integer-cent subtotals using one documented rounding rule that matches Stripe totals; never sum independently rounded per-line float taxes.

### Auth, RBAC & Tenant Isolation
- [AUTH-SQL-001] Enable Postgres/Supabase Row-Level Security (`ALTER TABLE ... ENABLE ROW LEVEL SECURITY`) with explicit tenant/owner policies on every multi-tenant and transactional table.
- [AUTH-APP-001] Never trust `price`, `amount`, `discount`, `role`, or `tenant_id` from client request bodies or query strings. Derive user/tenant identity only from verified server-side session/JWT claims and read prices from the database.
- [AUTH-APP-002] Scope every tenant-owned `SELECT`, `UPDATE`, and `DELETE` query with `WHERE tenant_id = $verified_tenant_id` (or verified ownership) in addition to RLS.

### Verification Before Finishing Any Payment/Booking Change
- Write or update a test that sends two concurrent requests against `stock = 1` (or remaining balance) and asserts exactly one succeeds.
- Write or update a test that replays the same webhook `event.id` twice and asserts the ledger balance changes only once.
- Write or update a multi-line tax/total test asserting integer-cent parity with Stripe.
````

---

## License

MIT License. Use, fork, and drop into commercial or open-source repositories freely.

---

Need an independent pre-launch check before turning on live Stripe payments? We run fixed-price, 100% async read-only Money & Concurrency Audits (`$350` <=15k LOC / 48h, `$750` <=40k LOC / 72h) with deterministic repro scripts and a 14-day free re-check (zero calls, no code retention): [ai-app-audit.pages.dev](https://ai-app-audit.pages.dev).  
*(Read-only code-level verification only; not formal penetration testing, legal, or accounting advice.)*
