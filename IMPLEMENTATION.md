# Implementation Guide

## Premium Fashion E-Commerce Platform (Myntra-style, High-End Focus)

| Field | Detail |
|---|---|
| **Version** | 0.1 (Draft) |
| **Date** | 08 Dec 2026 |
| **Related docs** | `PRD.md`, `TECH_STACK.md`, `ARCHITECTURE.md`, `WORKDIV.md` |
| **Status** | Proposed, adjust to your final stack decisions |

---

## 1. Purpose

This guide turns the PRD, tech stack and architecture into a **step-by-step build plan**: repository layout, environment setup, the order in which to build things, code patterns for the hardest parts (inventory, payments, orders), and the checklists to ship safely.

> Code samples are **illustrative patterns** in TypeScript (NestJS + Prisma). Adapt names and details to your final design.

---

## 2. Implementation Principles

1. **Vertical slices.** Build thin end-to-end flows first (browse → cart → pay → order), then widen.
2. **Contract first.** Define the OpenAPI spec and shared types before writing UI or services.
3. **Money and stock are sacred.** Use transactions, idempotency keys and tests for anything touching payments or inventory.
4. **Automate from day one.** CI, linting, type-checks, migrations and deploys are scripted from the first commit.
5. **Measure early.** Performance budgets, logs and traces exist before launch, not after.
6. **Ship behind flags.** Deploy continuously; release features with feature flags.

---

## 3. Repository Structure

Monorepo using **pnpm + Turborepo**.

```
fashion-platform/
├── apps/
│   ├── web/                  # Next.js storefront (customer)
│   ├── seller-portal/        # Seller/brand dashboard
│   ├── admin/                # Internal admin console
│   └── api/                  # NestJS backend (modular monolith)
│       ├── src/
│       │   ├── main.ts
│       │   ├── app.module.ts
│       │   ├── common/       # guards, filters, interceptors, utils
│       │   ├── config/       # env validation, config service
│       │   ├── infra/        # db, redis, queue, search, storage clients
│       │   └── modules/
│       │       ├── auth/
│       │       ├── user/
│       │       ├── catalog/
│       │       ├── inventory/
│       │       ├── pricing/
│       │       ├── search/
│       │       ├── cart/
│       │       ├── order/
│       │       ├── payment/
│       │       ├── shipping/
│       │       ├── returns/
│       │       ├── seller/
│       │       ├── cms/
│       │       ├── notification/
│       │       └── admin/
│       ├── prisma/
│       │   ├── schema.prisma
│       │   └── migrations/
│       └── test/
├── packages/
│   ├── ui/                   # Shared design-system components
│   ├── types/                # Shared TypeScript types + Zod schemas
│   ├── api-client/           # Generated client from OpenAPI
│   ├── config/               # Shared ESLint, TS, Tailwind configs
│   └── utils/                # Shared helpers (money, dates, formatting)
├── infra/
│   ├── terraform/            # Cloud infrastructure
│   └── docker/               # Dockerfiles, compose files
├── docs/                     # PRD.md, ARCHITECTURE.md, etc.
├── .github/workflows/        # CI/CD pipelines
├── turbo.json
├── pnpm-workspace.yaml
└── package.json
```

**Module rule:** each folder in `modules/` contains `controller`, `service`, `repository`, `dto`, `events`, and `index.ts` (public interface). Other modules may import **only** from a module's `index.ts`.

---

## 4. Local Development Setup

### 4.1 Prerequisites
- Node.js (LTS), pnpm, Docker Desktop, Git
- Accounts (test mode): Razorpay (or chosen gateway), Shiprocket sandbox, email/SMS provider

### 4.2 Bootstrap

```bash
git clone <repo-url> fashion-platform && cd fashion-platform
pnpm install
cp apps/api/.env.example apps/api/.env
cp apps/web/.env.example apps/web/.env.local
docker compose -f infra/docker/docker-compose.dev.yml up -d   # Postgres, Redis, OpenSearch, MinIO, Mailhog
pnpm --filter api prisma migrate dev
pnpm --filter api prisma db seed
pnpm dev                                                       # runs web + api via Turborepo
```

### 4.3 Local Services (docker-compose.dev.yml)

| Service | Purpose | Port |
|---|---|---|
| PostgreSQL | Primary DB | 5432 |
| Redis | Cache, queues, sessions | 6379 |
| OpenSearch | Product search | 9200 |
| MinIO | S3-compatible storage | 9000 |
| Mailhog | Catch outgoing email | 8025 |

### 4.4 Environment Variables (API)

```bash
# App
NODE_ENV=development
PORT=4000
APP_URL=http://localhost:3000

# Database / cache / search
DATABASE_URL=postgresql://app:app@localhost:5432/fashion
REDIS_URL=redis://localhost:6379
OPENSEARCH_URL=http://localhost:9200

# Auth
JWT_ACCESS_SECRET=change-me
JWT_REFRESH_SECRET=change-me-too
ACCESS_TOKEN_TTL=15m
REFRESH_TOKEN_TTL=30d

# Payments
PAYMENT_GATEWAY=razorpay
RAZORPAY_KEY_ID=rzp_test_xxx
RAZORPAY_KEY_SECRET=xxx
RAZORPAY_WEBHOOK_SECRET=xxx

# Storage / CDN
S3_ENDPOINT=http://localhost:9000
S3_BUCKET=fashion-media
CDN_BASE_URL=http://localhost:9000/fashion-media

# Messaging
SMTP_HOST=localhost
SMTP_PORT=1025
SMS_PROVIDER=msg91
SMS_API_KEY=xxx

# Shipping
SHIPPING_PROVIDER=shiprocket
SHIPROCKET_EMAIL=xxx
SHIPROCKET_PASSWORD=xxx
```

Validate all variables at startup with Zod and **fail fast** if any are missing. Never commit real secrets.

---

## 5. Build Order (Vertical Slices)

| Step | Slice | Outcome |
|---|---|---|
| **1** | Foundation | Monorepo, CI, lint/test, base NestJS and Next.js apps, DB migrations, health checks |
| **2** | Auth & users | OTP/email login, JWT + refresh, RBAC, addresses |
| **3** | Catalogue | Brands, categories, products, variants, media upload, admin CRUD |
| **4** | Storefront browse | Home, listing, PDP with ISR, image pipeline |
| **5** | Search | Indexing pipeline, autocomplete, filters, search page |
| **6** | Inventory & pricing | Stock, reservations, price rules, coupons |
| **7** | Cart & wishlist | Guest + user carts, merge on login, validation |
| **8** | Checkout & payments | Address, delivery, gateway integration, webhooks |
| **9** | Orders | State machine, invoices, order history, tracking |
| **10** | Notifications | Email, SMS, WhatsApp, push via queue workers |
| **11** | Shipping | Serviceability, booking, tracking webhooks |
| **12** | Returns & refunds | Return flow, QC, refunds, restock |
| **13** | Seller portal | Onboarding, KYC, uploads, order handling, settlements |
| **14** | Admin & CMS | Moderation, banners, collections, promotions, consoles |
| **15** | Hardening | Load tests, security audit, caching tune, DR drill |

---

## 6. Step-by-Step Implementation Details

### 6.1 Foundation

**Tasks**
- Initialise monorepo, shared TS/ESLint/Prettier configs.
- Create NestJS app with config module, logger (pino), global validation pipe, exception filter, correlation-ID middleware.
- Create Next.js app with Tailwind, `next/font`, base layout.
- Add `/health` (liveness) and `/ready` (readiness: DB, Redis) endpoints.
- CI pipeline: install → lint → type-check → test → build.

**Done when:** a pull request runs CI and a "hello" page and `/health` deploy to staging automatically.

**CI example (`.github/workflows/ci.yml`)**

```yaml
name: CI
on: [pull_request]
jobs:
  build-test:
    runs-on: ubuntu-latest
    services:
      postgres:
        image: postgres:16
        env: { POSTGRES_PASSWORD: app, POSTGRES_USER: app, POSTGRES_DB: fashion }
        ports: ["5432:5432"]
      redis:
        image: redis:7
        ports: ["6379:6379"]
    steps:
      - uses: actions/checkout@v4
      - uses: pnpm/action-setup@v4
      - uses: actions/setup-node@v4
        with: { node-version: lts/*, cache: pnpm }
      - run: pnpm install --frozen-lockfile
      - run: pnpm lint
      - run: pnpm typecheck
      - run: pnpm --filter api prisma migrate deploy
      - run: pnpm test
      - run: pnpm build
```

### 6.2 Auth & Users

**Design**
- OTP login (primary), email/password, Google/Apple sign-in.
- Access token (15 min) + rotating refresh token stored hashed in DB; revoke on reuse.
- OTP rate limits: e.g., 5 per hour per number/IP; lock after repeated failures.
- RBAC roles: `customer`, `seller`, `support`, `ops`, `admin`.

**Guard sketch**

```ts
@Injectable()
export class RolesGuard implements CanActivate {
  constructor(private reflector: Reflector) {}
  canActivate(ctx: ExecutionContext): boolean {
    const required = this.reflector.get<Role[]>('roles', ctx.getHandler());
    if (!required?.length) return true;
    const { user } = ctx.switchToHttp().getRequest();
    return required.some((r) => user?.roles?.includes(r));
  }
}
```

**Tests:** token expiry, refresh rotation and reuse detection, OTP throttling, role enforcement.

### 6.3 Catalogue

**Prisma schema (core excerpt)**

```prisma
model Product {
  id          String    @id @default(cuid())
  brandId     String
  sellerId    String
  categoryId  String
  title       String
  slug        String    @unique
  description String
  status      ProductStatus @default(PENDING_REVIEW)
  attributes  Json
  variants    Variant[]
  media       Media[]
  createdAt   DateTime  @default(now())
  updatedAt   DateTime  @updatedAt
  @@index([brandId])
  @@index([categoryId, status])
}

model Variant {
  id         String   @id @default(cuid())
  productId  String
  sku        String   @unique
  size       String?
  color      String?
  mrp        Int      // paise
  price      Int      // paise
  product    Product  @relation(fields: [productId], references: [id])
  inventory  Inventory?
}

model Inventory {
  variantId  String  @id
  onHand     Int
  reserved   Int     @default(0)
  variant    Variant @relation(fields: [variantId], references: [id])
}

enum ProductStatus { DRAFT PENDING_REVIEW LIVE REJECTED ARCHIVED }
```

**Rules**
- **Store money as integers in paise**, never floats.
- Only `LIVE` products appear on the storefront.
- On any product change, publish `ProductUpdated` to trigger search indexing, cache invalidation and page revalidation.
- Images: upload to S3 via pre-signed URLs; process variants (thumb, card, zoom) through the image service; enforce minimum resolution and aspect ratio.

### 6.4 Storefront Browse (Next.js)

- **Home / category / PDP:** ISR with revalidation tags; example:

```tsx
// app/p/[slug]/page.tsx
export const revalidate = 300; // safety-net TTL
export async function generateStaticParams() { /* top products */ return []; }

export default async function ProductPage({ params }: { params: { slug: string } }) {
  const product = await api.catalog.getProduct(params.slug, { next: { tags: [`product:${params.slug}`] } });
  return (
    <>
      <Gallery media={product.media} />
      <ProductInfo product={product} />
      <LiveStockAndPrice variantIds={product.variants.map(v => v.id)} /> {/* client component, live data */}
    </>
  );
}
```

- On `ProductUpdated`, the API calls the web app's revalidation endpoint (`revalidateTag('product:<slug>')`).
- Use `next/image` with CDN loader, AVIF/WebP, blur placeholders, and fixed aspect ratios to avoid layout shift.
- Add structured data (JSON-LD `Product`) and sitemaps for SEO.

### 6.5 Search

**Pipeline**
1. `ProductUpdated` / `InventoryChanged` event → indexer worker.
2. Worker builds a denormalised document (title, brand, category path, attributes, price, in-stock flag, popularity score) and upserts to OpenSearch.
3. Search API queries OpenSearch, then **enriches with live price/stock from Redis**.

**Index mapping highlights**
- `title` and `brand` with edge-n-gram analyser for autocomplete.
- `keyword` fields for facets (brand, colour, size, category).
- Synonyms file (e.g., "sneakers/trainers", "kurta/kurti").
- Boosting: availability, popularity, recency, margin (tunable).

**Operations**
- Zero-downtime reindex via **index aliases** (`products_v1` → `products_v2`).
- Nightly consistency check comparing DB counts with index counts.

### 6.6 Inventory & Reservations (Critical)

**Atomic reservation**

```ts
async reserve(variantId: string, qty: number, orderRef: string, ttlSec = 600) {
  return this.prisma.$transaction(async (tx) => {
    const updated = await tx.$executeRaw`
      UPDATE "Inventory"
      SET reserved = reserved + ${qty}
      WHERE "variantId" = ${variantId}
        AND ("onHand" - reserved) >= ${qty}`;
    if (updated === 0) throw new ConflictException('OUT_OF_STOCK');

    await tx.reservation.create({
      data: { variantId, qty, orderRef, expiresAt: new Date(Date.now() + ttlSec * 1000) },
    });
  });
}
```

**Lifecycle**
- `reserve` at checkout start → `commit` on payment success (decrement `onHand` and `reserved`) → `release` on failure/expiry.
- A scheduled job releases expired reservations every minute.
- Publish `InventoryChanged` after commits to refresh cache and search flags.
- **Test with concurrency:** 100 parallel reservations against stock of 10 must succeed exactly 10 times.

### 6.7 Pricing & Promotions

- Price resolution order: variant price → active campaign → coupon → bundle rules.
- Represent discounts as composable rules with priorities and exclusivity flags.
- **Recalculate totals on the server** at cart view and checkout; never trust client-sent prices.
- Coupons: validate eligibility, usage limits (per user and global), expiry, min cart value.
- Cache computed prices briefly in Redis; bust on campaign or price changes.

### 6.8 Cart & Wishlist

- **Guest cart:** keyed by a signed cart cookie → Redis (with DB persistence when logged in).
- **Merge on login:** combine guest and user carts, preferring the higher quantity capped by stock.
- Re-validate stock and price on every cart read; return `warnings[]` (e.g., "price changed", "only 2 left").
- Wishlist stored in Postgres per user, with a local fallback for guests that syncs on login.

### 6.9 Checkout & Payments (Critical)

**Flow (matches `ARCHITECTURE.md` §7.3)**
1. `POST /checkout/start` → validate cart, reserve stock, create order `PENDING_PAYMENT`.
2. `POST /payments/intent` (with `Idempotency-Key`) → create gateway order, return client params.
3. Customer pays on the hosted gateway checkout.
4. Gateway webhook → verify signature → mark payment captured → mark order `PAID` → commit stock → publish `OrderPlaced`.
5. Client redirect only shows status; **the webhook is the source of truth.**

**Idempotency middleware (sketch)**

```ts
async handle(key: string, userId: string, exec: () => Promise<any>) {
  const cacheKey = `idem:${userId}:${key}`;
  const existing = await this.redis.get(cacheKey);
  if (existing) return JSON.parse(existing);          // replay stored response

  const lock = await this.redis.set(`${cacheKey}:lock`, '1', 'EX', 30, 'NX');
  if (!lock) throw new ConflictException('REQUEST_IN_PROGRESS');

  const result = await exec();
  await this.redis.set(cacheKey, JSON.stringify(result), 'EX', 24 * 3600);
  return result;
}
```

**Webhook handler (sketch)**

```ts
@Post('webhooks/razorpay')
async onWebhook(@Req() req: RawBodyRequest<Request>, @Headers('x-razorpay-signature') sig: string) {
  if (!this.gateway.verifySignature(req.rawBody, sig)) throw new UnauthorizedException();

  const event = JSON.parse(req.rawBody.toString());
  const eventId = event.id;
  if (await this.webhooks.alreadyProcessed(eventId)) return { ok: true }; // dedupe

  await this.prisma.$transaction(async (tx) => {
    await this.payments.applyEvent(tx, event);   // update payment + order atomically
    await this.outbox.add(tx, 'PaymentCaptured', event);
    await this.webhooks.markProcessed(tx, eventId);
  });
  return { ok: true };
}
```

**Must-haves**
- Verify webhook signatures on the **raw body**.
- Process webhooks idempotently; return 2xx quickly and do heavy work via the outbox/queue.
- **Reconciliation job** every 15 min: fetch recent gateway payments, compare with DB, fix mismatches.
- COD: apply order-value limits, pincode eligibility and risk scoring; require OTP confirmation for high-risk orders.

### 6.9.1 Order State Machine

```ts
const transitions: Record<OrderStatus, OrderStatus[]> = {
  PENDING_PAYMENT: ['PAID', 'EXPIRED', 'FAILED'],
  PAID: ['CONFIRMED', 'CANCELLED'],
  CONFIRMED: ['PACKED', 'CANCELLED'],
  PACKED: ['SHIPPED'],
  SHIPPED: ['DELIVERED', 'RTO'],
  DELIVERED: ['RETURN_REQUESTED'],
  RETURN_REQUESTED: ['RETURNED', 'DELIVERED'],
  RETURNED: ['REFUNDED'],
  // terminal: EXPIRED, FAILED, CANCELLED, REFUNDED, RTO
} as any;

function assertTransition(from: OrderStatus, to: OrderStatus) {
  if (!transitions[from]?.includes(to)) throw new ConflictException(`INVALID_TRANSITION ${from}→${to}`);
}
```

Log every transition (who, when, why) in `order_events`.

### 6.10 Notifications

- All sends go through a **queue**; the order flow never waits on a provider.
- Template engine with per-channel templates and variables (order ID, ETA, name).
- Provider adapters: `EmailProvider`, `SmsProvider`, `WhatsAppProvider`, `PushProvider`.
- Retry with exponential backoff; move to DLQ after N failures; log delivery status.
- Respect user consent and quiet hours for marketing messages; transactional messages always allowed.
- **India specifics:** SMS requires DLT-registered templates and sender IDs; WhatsApp requires approved templates.

### 6.11 Shipping

- **Serviceability check** by pincode at PDP and checkout (cache results for 24 h).
- On `OrderConfirmed`, a worker books a shipment via the courier adapter and stores AWB and label.
- Tracking: courier webhooks update `shipments`; status changes publish events that notify customers.
- Handle exceptions: failed delivery, RTO (return to origin), address issues.
- Premium options: express and scheduled delivery, signature on delivery for high-value items.

### 6.12 Returns & Refunds

1. Customer selects item and reason (eligibility check: window, category rules, condition).
2. Pickup scheduled via courier adapter.
3. Warehouse QC: approve / reject / partial.
4. On approval → refund via Payment module (original method or store credit) → restock if resellable.
5. Notifications at each step; all steps audit-logged.

Refunds are **idempotent** and tied to a `returnId`; never refund more than the captured amount.

### 6.13 Seller Portal

- Onboarding: registration → KYC documents (GST, PAN, bank) → verification API → admin approval.
- Bulk product upload via CSV with a **validation report** (row-level errors) before import.
- Authenticity documents required for luxury categories; flagged items require admin review.
- Order handling: accept → pack → hand over; SLA timers with alerts.
- Settlements: commission, returns deductions, payout statements; scheduled payout runs.

### 6.14 Admin & CMS

- Moderation queue for new/edited listings with approve, reject-with-reason.
- CMS blocks for homepage (hero, collections, banners) with scheduling and preview.
- Promotions manager (coupons, flash sales) with audit trail.
- Role-based consoles for ops, support and finance.
- Every admin action writes to an **immutable audit log**.

---

## 7. Cross-Cutting Concerns

### 7.1 Error Handling

```json
{
  "error": {
    "code": "OUT_OF_STOCK",
    "message": "Only 1 item left in size M.",
    "details": { "variantId": "var_123", "available": 1 },
    "correlationId": "c9f1-..."
  }
}
```

Use stable error codes for the frontend to map to friendly messages.

### 7.2 Caching Keys & Invalidation

| Key pattern | Contents | Invalidated by |
|---|---|---|
| `prod:{id}` | Product detail | `ProductUpdated` |
| `price:{variantId}` | Resolved price | `PriceChanged`, `CampaignChanged` |
| `stock:{variantId}` | Available qty | `InventoryChanged` |
| `cat:tree` | Category tree | `CategoryUpdated` |
| `serv:{pincode}` | Serviceability | TTL 24 h |
| `cart:{id}` | Guest cart | TTL 30 d |

Add jitter to TTLs and use request coalescing to avoid cache stampedes.

### 7.3 Security Checklist (Per Feature)
- [ ] Input validated (Zod/DTO) and output encoded
- [ ] AuthN/AuthZ enforced at controller and resource level
- [ ] Rate limits configured
- [ ] No PII in logs
- [ ] Secrets from env/secret manager
- [ ] Audit log for sensitive actions

### 7.4 Observability Hooks
- Correlation ID on every request, propagated to queues and third-party calls.
- Business metrics: `orders_created`, `payments_failed`, `reservations_expired`, `search_zero_results`.
- Trace spans around checkout, payment, inventory and each third-party adapter.

---

## 8. Testing Strategy

| Level | What to cover | Tools |
|---|---|---|
| Unit | Pricing rules, state machine, money maths, validators | Vitest/Jest |
| Integration | Module + DB + Redis + queue (real containers) | Jest + Testcontainers |
| Contract | OpenAPI compliance, third-party mocks | Schemathesis/Pact |
| E2E | Browse → add to cart → pay → order → return | Playwright |
| Concurrency | Overselling, double payment, webhook replays | Custom scripts |
| Load | Home, PDP, search, checkout at 10x peak | k6 |
| Security | OWASP ZAP, dependency scans, pen test | ZAP, Snyk |
| Accessibility | WCAG 2.1 AA | axe-core, manual |

**Critical test cases (must pass before launch)**
1. 100 concurrent buyers, 10 units → exactly 10 orders.
2. Same payment webhook delivered 5 times → one order, one capture.
3. Payment succeeds but customer closes the browser → order still confirmed via webhook.
4. Reservation expires → stock returns and cart revalidates.
5. Refund requested twice → one refund.
6. Price changes between cart and payment → user is warned, order uses validated price.

---

## 9. Deployment & Release

### 9.1 Pipeline

```
PR → CI (lint, types, tests, scan) → merge to main
  → build images → push to registry
  → deploy to staging (auto) → smoke + E2E tests
  → manual approval → production (blue/green or canary)
  → post-deploy checks → auto-rollback on SLO breach
```

### 9.2 Database Migrations (Safe Pattern)
1. **Expand:** add new columns/tables (backward compatible).
2. **Deploy** code that writes both old and new.
3. **Backfill** data in batches.
4. **Switch** reads to new structure.
5. **Contract:** remove old structure in a later release.

Never run destructive migrations in the same release as the code that depends on them.

### 9.3 Release Management
- Feature flags for new flows (e.g., new checkout, new payment method).
- Canary: 5% → 25% → 100% with automated health checks.
- Release notes and rollback plan for every production deploy.
- **Freeze window** 48 hours before major sale events.

---

## 10. Performance Implementation Checklist

**Frontend**
- [ ] ISR for home, category, PDP; edge cache enabled
- [ ] Images via CDN in AVIF/WebP with fixed aspect ratios
- [ ] Route-level code splitting; initial JS < 200 KB gzipped
- [ ] Fonts self-hosted and preloaded; `font-display: swap`
- [ ] Prefetch product links on viewport/hover
- [ ] Lighthouse CI budget enforced (≥ 90 mobile)

**Backend**
- [ ] DB indexes for all hot queries (verified with `EXPLAIN ANALYZE`)
- [ ] N+1 queries eliminated; pagination is cursor-based
- [ ] Redis caching on catalogue, price, stock
- [ ] Connection pooling (PgBouncer / RDS Proxy)
- [ ] Heavy work moved to queues
- [ ] Timeouts, retries and circuit breakers on all third-party calls

---

## 11. Go-Live Checklist

**Product & Content**
- [ ] Launch catalogue loaded and QC'd (images, sizes, descriptions)
- [ ] Policies live: privacy, terms, returns, shipping, grievance officer
- [ ] Support and returns SOPs ready; team trained

**Technical**
- [ ] Load test at 10x passed; autoscaling verified
- [ ] Pen test critical/high issues resolved
- [ ] Backups and restore drill completed (RPO/RTO met)
- [ ] Monitoring dashboards, alerts and on-call rota active
- [ ] Payment gateway in **live mode**, webhooks verified, reconciliation running
- [ ] SMS DLT templates and WhatsApp templates approved
- [ ] SSL, HSTS, CSP, WAF rules enabled
- [ ] Sitemap, robots.txt, analytics and consent banner configured

**Business**
- [ ] Shipping partners live with correct rate cards
- [ ] GST invoicing validated by finance
- [ ] Settlement process tested with a pilot seller
- [ ] Rollback and incident-response plan reviewed

**Launch**
- [ ] Soft launch with limited users/brands
- [ ] 2-week hypercare with daily review of errors, payments, returns and NPS
- [ ] Post-launch retro and backlog reprioritisation

---

## 12. Definition of Done (Per Feature)

- Acceptance criteria met and demoed
- Unit + integration tests added; critical paths covered by E2E
- Accessibility and performance checks passed
- Security checklist completed
- Logs, metrics and alerts added
- Docs updated (API spec, runbooks)
- Deployed behind a flag and verified on staging
- PM and QA sign-off

---

## 13. Suggested First 30 Days

| Week | Focus | Deliverables |
|---|---|---|
| **1** | Setup | Monorepo, CI/CD, environments, design tokens, OpenAPI skeleton |
| **2** | Auth + catalogue base | Login flows, product/variant schema, admin product CRUD |
| **3** | Storefront browse | Home, listing and PDP pages with ISR, image pipeline |
| **4** | Search + cart | Indexing pipeline, search page, cart and wishlist |

By day 30 you should have a **browsable, searchable catalogue with a working cart on staging**, ready for checkout and payments in Phase 2.

---

## 14. Open Questions

1. Final choice: custom commerce backend vs Medusa/Saleor? (changes steps 3, 6–9 significantly)
2. Payment gateway selection and whether a second gateway is needed at launch.
3. Fulfilment model (seller-shipped vs warehouse) which affects shipping and returns steps.
4. Hosting decision for the storefront (Vercel vs AWS) which affects deployment details.
5. Do you want me to convert any section into code scaffolding (e.g., a starter repo, Prisma schema or OpenAPI spec)?

---

*End of document.*
