# AGENTS.md

Instructions for AI coding agents (Claude Code, Codex, Cursor, Copilot, etc.) working in this repository.

**Project:** Premium fashion e-commerce platform (Myntra-style, high-end focus), India-first.
**Read first:** `docs/PRD.md`, `docs/ARCHITECTURE.md`, `docs/TECH_STACK.md`, `docs/IMPLEMENTATION.md`.

---

## 1. Project Snapshot

| Area | Choice |
|---|---|
| Monorepo | pnpm + Turborepo |
| Storefront | Next.js (App Router) + TypeScript + Tailwind + shadcn/ui |
| Backend | NestJS (modular monolith) + TypeScript |
| ORM / DB | Prisma + PostgreSQL |
| Cache / queues | Redis (BullMQ early; SQS/SNS in production) |
| Search | OpenSearch |
| Storage / CDN | S3 + CloudFront |
| Payments | Razorpay (adapter-based) |
| Shipping | Shiprocket (adapter-based) |
| Testing | Vitest/Jest, Playwright, k6 |
| Infra | AWS (ap-south-1), Terraform, GitHub Actions |

---

## 2. Repository Map

```
apps/web/            Customer storefront (Next.js)
apps/seller-portal/  Seller dashboard
apps/admin/          Internal admin console
apps/api/            NestJS backend
  src/modules/       One folder per domain module (auth, catalog, inventory, cart, order, payment, ...)
  prisma/            schema.prisma + migrations
packages/ui/         Shared design-system components
packages/types/      Shared TS types + Zod schemas
packages/api-client/ Generated OpenAPI client
packages/utils/      Shared helpers (money, dates)
infra/               Terraform + Docker
docs/                Product and engineering docs
```

---

## 3. Commands

Run from the repo root unless noted.

```bash
pnpm install                          # install deps
pnpm dev                              # run web + api
pnpm lint                             # ESLint
pnpm typecheck                        # tsc --noEmit across packages
pnpm test                             # unit + integration tests
pnpm --filter api test:e2e            # API end-to-end tests
pnpm --filter web test:e2e            # Playwright
pnpm build                            # production build
pnpm --filter api prisma migrate dev  # create/apply a migration locally
pnpm --filter api prisma generate     # regenerate Prisma client
docker compose -f infra/docker/docker-compose.dev.yml up -d   # local Postgres, Redis, OpenSearch, MinIO, Mailhog
```

**Before declaring any task done, run:** `pnpm lint && pnpm typecheck && pnpm test`.

---

## 4. Golden Rules

1. **Plan before large changes.** For anything touching more than ~3 files or a core flow, outline the approach first.
2. **Make small, focused changes.** One concern per change; avoid unrelated refactors.
3. **Follow existing patterns.** Match the style, naming and structure of nearby code.
4. **Never invent APIs, packages or env vars.** Check the codebase and docs first; if unsure, ask.
5. **Never commit secrets,** real keys, customer data or `.env` files.
6. **Add or update tests** with every behaviour change.
7. **Keep docs in sync** when changing architecture, APIs or flows.
8. **If requirements are ambiguous, ask** rather than guess, especially for payments, inventory and privacy.

---

## 5. Architecture Rules

### 5.1 Module Boundaries (Backend)
- Each folder in `apps/api/src/modules/` is a module with: `controller`, `service`, `repository`, `dto`, `events`, `index.ts`.
- **Import other modules only via their `index.ts`.** Never import another module's internal files.
- **Never query another module's tables directly.** Use its public service or listen to its events.
- Cross-module side effects happen through **domain events** (e.g. `OrderPlaced`, `InventoryChanged`), not direct calls, unless the call is on the critical path.

### 5.2 Layering
`Controller → Service → Repository → Prisma`
- Controllers: parse/validate input, call services, shape responses. No business logic.
- Services: business logic and orchestration.
- Repositories: data access only.

### 5.3 Third-Party Integrations
- Wrap every external provider (payments, shipping, SMS, email, KYC) behind an **adapter interface**.
- Always set timeouts, retries with backoff and circuit breakers.
- Never call providers directly from controllers.

### 5.4 Async Work
- Emails, SMS, WhatsApp, search indexing, shipment booking and analytics go through **queues/workers**, never inline in the checkout request.
- Consumers must be **idempotent**.

---

## 6. Critical Domain Rules (Do Not Violate)

### 6.1 Money
- **Store and compute money as integers in paise.** Never use floats.
- Use helpers from `packages/utils` for formatting and arithmetic.
- **Recalculate prices on the server.** Never trust prices sent by the client.
- Display currency in INR with Indian number formatting (₹1,25,000).

### 6.2 Inventory
- Stock changes use **atomic conditional updates inside transactions** to prevent overselling.
- Flow: `reserve` (with TTL) → `commit` on payment success → `release` on failure/expiry.
- Any inventory change publishes `InventoryChanged`.
- Concurrency tests are required for inventory changes.

### 6.3 Payments
- Money-moving endpoints (`/payments/*`, `/orders` creation, refunds) **require an `Idempotency-Key`**.
- **The gateway webhook is the source of truth** for payment status, not the client redirect.
- Verify webhook signatures against the **raw request body**.
- Process webhooks idempotently (dedupe by event ID) inside a DB transaction with the outbox pattern.
- Never store raw card data. Use gateway-hosted checkout and tokens only.
- Refunds are idempotent and must never exceed the captured amount.

### 6.4 Orders
- Order status changes **must go through the state machine** (`assertTransition`). Never set status directly.
- Every transition is recorded in `order_events` (actor, time, reason).

### 6.5 Catalogue
- Only products with status `LIVE` are visible on the storefront.
- Any product change publishes `ProductUpdated` (search reindex, cache invalidation, page revalidation).

### 6.6 Privacy & Compliance (India)
- Treat phone, email, address and order data as **PII**: never log it, never expose it in error messages, and restrict access by role.
- Follow DPDP Act principles: collect only what is needed, honour deletion/export workflows.
- Invoices must be GST-compliant. Do not alter invoice logic without finance review.
- SMS uses DLT-registered templates; WhatsApp uses approved templates only.

---

## 7. Code Style & Conventions

### 7.1 General
- **TypeScript strict mode.** No `any` unless justified in a comment; prefer `unknown` + narrowing.
- Validate all external input with **Zod** (or class-validator DTOs on the API).
- Prefer pure functions and small modules; avoid deep nesting.
- Use `async/await`; always handle errors explicitly.
- No dead code, commented-out blocks, or stray `console.log`. Use the logger.

### 7.2 Naming
| Thing | Convention | Example |
|---|---|---|
| Files/folders | kebab-case | `order-state-machine.ts` |
| Classes/components | PascalCase | `OrderService`, `ProductCard` |
| Variables/functions | camelCase | `reserveStock` |
| Constants/enums | UPPER_SNAKE / PascalCase enum | `OUT_OF_STOCK` |
| DB tables/models | PascalCase (Prisma), snake_case columns if mapped | `Order`, `order_events` |
| Events | PastTense PascalCase | `PaymentCaptured` |
| API routes | kebab-case, plural nouns | `/api/v1/return-requests` |

### 7.3 API Conventions
- Versioned under `/api/v1`.
- Cursor-based pagination for lists.
- Consistent error format:
  ```json
  { "error": { "code": "OUT_OF_STOCK", "message": "…", "details": {}, "correlationId": "…" } }
  ```
- Document every endpoint in OpenAPI; regenerate `packages/api-client` after changes.
- Never break an existing endpoint contract; add a new version instead.

### 7.4 Database & Migrations
- Every schema change ships with a Prisma migration.
- Use the **expand → migrate → contract** pattern: no destructive changes in the same release as dependent code.
- Add indexes for new hot query paths and verify with `EXPLAIN ANALYZE`.
- Avoid N+1 queries; select only needed fields.

### 7.5 Commits & PRs
- Conventional Commits: `feat(cart): merge guest cart on login`, `fix(payment): dedupe webhook events`.
- PRs: small, with description, linked issue, test notes and screenshots for UI changes.
- Payments, auth and orders changes need **two human reviewers**.

---

## 8. Frontend Rules (`apps/web`, `packages/ui`)

### 8.1 Rendering & Performance
- Use **ISR** for home, category and product pages; use on-demand revalidation via tags.
- Fetch **live price/stock** in a small client component; never bake them into cached HTML.
- Use `next/image` with the CDN loader, fixed aspect ratios and blur placeholders.
- Keep the initial JS bundle < 200 KB gzipped; use dynamic imports for heavy components.
- Targets: LCP < 2.5 s, INP < 200 ms, CLS < 0.1.

### 8.2 UI & Design
- Use components from `packages/ui` and design tokens; **no hard-coded colours, spacing or fonts**.
- Design language: premium, minimal, generous whitespace, image-first, refined typography.
- Mobile-first; test at 360 px, 768 px and 1280 px widths.
- Every component needs states: default, hover, focus, loading (skeleton), empty, error.

### 8.3 Accessibility
- WCAG 2.1 AA: semantic HTML, labelled controls, keyboard navigation, visible focus, sufficient contrast, alt text.
- Run axe checks for new pages/components.

### 8.4 State & Forms
- Server state with TanStack Query; small client state with Zustand.
- Forms with React Hook Form + Zod, sharing schemas from `packages/types`.

### 8.5 SEO
- Unique titles/meta per page, JSON-LD `Product` structured data, sitemap, canonical URLs.

---

## 9. Testing Requirements

| Change type | Required tests |
|---|---|
| Business logic (pricing, state machine, validators) | Unit tests |
| Module + DB/Redis/queue behaviour | Integration tests (real containers) |
| New/changed endpoint | Contract/e2e test and OpenAPI update |
| Checkout, payment, inventory, returns | E2E **and** concurrency/idempotency tests |
| UI flow | Playwright test for the key path |
| New UI component | Storybook story + a11y check |

**Must-pass scenarios for commerce changes:**
1. 100 concurrent buyers on 10 units → exactly 10 orders.
2. Same payment webhook delivered 5× → one capture, one order.
3. Payment succeeds but the browser closes → order still confirmed via webhook.
4. Expired reservation releases stock.
5. Duplicate refund request → one refund.
6. Price changes between cart and payment → user warned, validated price used.

Never delete or weaken a test to make it pass. If a test is wrong, explain why and fix it properly.

---

## 10. Security Checklist (Every Change)

- [ ] Inputs validated; outputs encoded
- [ ] Authentication and **resource-level authorisation** enforced (users can only access their own orders, addresses, etc.)
- [ ] Rate limiting on sensitive endpoints (login, OTP, coupon apply, checkout)
- [ ] No secrets or PII in code, logs, or error messages
- [ ] Dependencies are well-maintained, pinned and scanned
- [ ] Admin/seller actions written to the audit log
- [ ] File uploads validated (type, size) and stored via pre-signed URLs

---

## 11. Observability

- Use the structured logger (pino) with the correlation ID; never `console.log`.
- Add metrics for new business events (e.g. `orders_created`, `payments_failed`).
- Wrap third-party calls and checkout steps in trace spans.
- Add alerts or dashboard updates for new critical flows.

---

## 12. Environment & Configuration

- Config comes from environment variables, validated at startup (fail fast).
- When adding a variable: update `.env.example`, config validation schema and docs.
- Use feature flags for new user-facing flows; default to **off** until verified.
- Never hard-code URLs, keys, or provider IDs.

---

## 13. Things Agents Must NOT Do

- Do not modify `.env*`, secrets, Terraform production state, or CI deploy credentials.
- Do not run destructive commands against shared environments (`prisma migrate reset`, dropping tables, `rm -rf`, force-push to `main`).
- Do not install new dependencies without justification; prefer what's in the stack.
- Do not bypass guards, validation, the state machine or idempotency for convenience.
- Do not edit generated files by hand (`packages/api-client`, Prisma client); regenerate them.
- Do not change pricing, tax (GST), invoicing or refund logic without explicit approval.
- Do not log, print or send PII or payment details to external tools.
- Do not make unrelated "drive-by" refactors in the same change.

---

## 14. Ask a Human First When…

- A change affects payments, refunds, taxes, inventory accounting or settlements.
- You need to alter database structure in a non-backward-compatible way.
- Requirements conflict between docs or are missing.
- A new third-party service or major dependency seems necessary.
- You discover a security issue or possible data exposure.
- Tests reveal failures unrelated to your change.

---

## 15. Workflow for Agents

1. **Understand:** read the task, relevant docs and nearby code.
2. **Plan:** list files to change and the approach (share for larger changes).
3. **Implement:** small, incremental edits following the rules above.
4. **Test:** add/update tests; run `pnpm lint && pnpm typecheck && pnpm test`.
5. **Verify:** for UI, check responsive behaviour and accessibility; for backend, check logs, errors and edge cases.
6. **Document:** update docs, OpenAPI, `.env.example`, changelog where relevant.
7. **Summarise:** report what changed, why, how it was tested, and any follow-ups or risks.

### PR Description Template

```markdown
## What
Short description of the change.

## Why
Link to issue / PRD section.

## How
Key implementation notes and trade-offs.

## Testing
- [ ] Unit
- [ ] Integration / E2E
- [ ] Manual (steps + screenshots for UI)

## Risk & Rollout
Feature flag? Migration? Rollback plan?
```

---

## 16. Glossary

| Term | Meaning |
|---|---|
| **SKU / Variant** | A purchasable product variation (size + colour) |
| **Paise** | 1/100 of a rupee; the unit used to store money |
| **Reservation** | Temporary stock hold during checkout, with TTL |
| **Outbox** | Pattern for reliably publishing events with DB transactions |
| **ISR** | Incremental Static Regeneration (cached pages that refresh) |
| **DLT** | Indian telecom registration required for SMS templates |
| **RTO** | Return to Origin (failed delivery sent back to seller/warehouse) |
| **DPDP** | India's Digital Personal Data Protection Act, 2023 |

---

*Keep this file up to date. If a rule here conflicts with the code or docs, raise it rather than silently choosing one.*
