# System Architecture

## Premium Fashion E-Commerce Platform (Myntra-style, High-End Focus)

| Field | Detail |
|---|---|
| **Version** | 0.1 (Draft) |
| **Date** | 08 Dec 2026 |
| **Related docs** | `PRD.md`, `TECH_STACK.md` |
| **Status** | Proposed, to be validated with engineering |

---

## 1. Purpose & Scope

This document describes how the platform is structured: its components, how they communicate, how data flows, and how the system stays fast, secure and reliable under heavy load (for example, sale-day traffic spikes).

It covers the MVP architecture and the planned evolution toward a service-oriented system. Implementation details for individual APIs and tables are in `API_SPEC.md` and `DATABASE_SCHEMA.md`.

---

## 2. Architecture Goals

| Goal | Target |
|---|---|
| Availability | 99.9% uptime |
| Latency | p95 API < 300 ms, search < 200 ms |
| Page speed | LCP < 2.5 s on 4G mobile |
| Scalability | 10,000 concurrent users at launch; 10x burst headroom |
| Consistency | Never oversell inventory; never double-charge |
| Security | PCI-DSS (via gateway), DPDP-compliant, OWASP Top 10 |
| Evolvability | Modular monolith that can split into services without a rewrite |
| Recoverability | RPO ≤ 15 min, RTO ≤ 1 hour |

---

## 3. Architectural Principles

1. **Modular monolith first.** One deployable with strict module boundaries; extract services only when there is a clear scaling or team reason.
2. **Stateless compute.** All app servers are stateless so they can scale horizontally and be replaced freely.
3. **Cache aggressively, invalidate precisely.** CDN → edge → Redis → database.
4. **Async by default for non-critical work.** Emails, indexing, analytics and notifications go through queues, never the checkout critical path.
5. **Design for failure.** Timeouts, retries with backoff, circuit breakers and graceful degradation everywhere.
6. **Idempotency on money and stock.** Every payment, order and inventory operation is safe to retry.
7. **Observability built in.** Logs, metrics and traces from day one.
8. **Secure by design.** Least privilege, defence in depth, no secrets in code.

---

## 4. System Context

```
                        ┌────────────────────┐
                        │     Customers      │
                        │ (Web / PWA, mobile)│
                        └─────────┬──────────┘
                                  │ HTTPS
        ┌─────────────────────────┼──────────────────────────┐
        │                         ▼                          │
        │      ┌───────────────────────────────────┐         │
        │      │  Premium Fashion Platform         │         │
        │      │  (Storefront · API · Admin ·      │         │
        │      │   Seller Portal)                  │         │
        │      └───────────────┬───────────────────┘         │
        │                      │                             │
        └──────────────────────┼─────────────────────────────┘
                               │
   ┌───────────┬───────────────┼────────────────┬──────────────┐
   ▼           ▼               ▼                ▼              ▼
 Payment    Logistics     Messaging       KYC / GST        Analytics
 Gateway    Partners   (SMS/WA/Email/Push)  Providers        & Fraud
(Razorpay) (Shiprocket,                                     Services
            Delhivery)

 Other actors:  Sellers/Brands (Seller Portal) · Ops & Support staff (Admin) · Admins
```

---

## 5. High-Level Architecture

```
┌──────────────────────────────────────────────────────────────────────────┐
│                               CLIENT TIER                                │
│     Next.js Storefront (SSR/ISR, PWA)   Seller Portal   Admin Console   │
└───────────────────────────────────┬──────────────────────────────────────┘
                                    │
┌───────────────────────────────────▼──────────────────────────────────────┐
│                               EDGE TIER                                  │
│        CDN (CloudFront/Cloudflare) · WAF · DDoS · Bot protection         │
│              Image CDN (AVIF/WebP) · Edge caching of HTML/APIs           │
└───────────────────────────────────┬──────────────────────────────────────┘
                                    │
┌───────────────────────────────────▼──────────────────────────────────────┐
│                           GATEWAY / BFF TIER                             │
│     Application Load Balancer → API Gateway / BFF (REST + GraphQL)       │
│       Auth validation · Rate limiting · Request routing · Aggregation    │
└───────────────────────────────────┬──────────────────────────────────────┘
                                    │
┌───────────────────────────────────▼──────────────────────────────────────┐
│                      APPLICATION TIER (NestJS, stateless)                │
│                                                                          │
│  Auth │ User │ Catalog │ Inventory │ Pricing/Promo │ Search │ Cart       │
│  Order │ Payment │ Shipping │ Returns │ Seller │ CMS │ Notification      │
│  Recommendation │ Admin                                                  │
└───────┬─────────────────┬──────────────────────┬─────────────────────────┘
        │                 │                      │
        ▼                 ▼                      ▼
┌──────────────┐  ┌───────────────┐   ┌─────────────────────────────┐
│  DATA TIER   │  │ MESSAGING TIER│   │   INTEGRATION TIER          │
│ PostgreSQL   │  │ Queue / Event │   │ Payment · Logistics · SMS · │
│ Redis        │  │ Bus (SQS/SNS) │   │ WhatsApp · Email · KYC ·    │
│ OpenSearch   │  │ Workers       │   │ Fraud · Analytics           │
│ S3 (media)   │  │ Scheduler     │   │                             │
└──────────────┘  └───────────────┘   └─────────────────────────────┘
        │
        ▼
┌─────────────────────────────────────────────────────────────────────────┐
│  OBSERVABILITY & PLATFORM: Logs · Metrics · Traces · Alerts · Secrets   │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 6. Component Design

### 6.1 Client Tier

| Component | Description |
|---|---|
| **Storefront (Next.js)** | Customer website and PWA. ISR for home, category and product pages; SSR for search; client-side for cart and checkout. |
| **Seller Portal** | Brand/seller dashboard for onboarding, listings, orders and settlements. |
| **Admin Console** | Internal operations: catalogue moderation, CMS, promotions, orders, returns, support. |

All clients talk only to the gateway/BFF, never directly to internal modules or databases.

### 6.2 Edge Tier

- **CDN** serves static assets, images and cacheable HTML close to users (Indian PoPs).
- **WAF** blocks common attacks (SQLi, XSS, bad bots) and applies rate limits.
- **Image service** resizes and converts images on demand (AVIF/WebP) and caches the results.
- **Cache rules:** immutable assets cached for a year (hashed filenames); product/category HTML cached with short TTL plus on-demand revalidation when data changes.

### 6.3 Gateway / BFF Tier

- Terminates TLS, validates JWTs, enforces per-IP and per-user rate limits.
- Routes requests to modules (and later to extracted services).
- **BFF layer** aggregates data for screens (e.g., a product page needs product + inventory + price + reviews in one call).
- Adds correlation IDs for tracing.

### 6.4 Application Tier (Modular Monolith)

Each module owns its **own tables**, exposes a **public interface** and does not read another module's tables directly. Modules communicate through in-process interfaces or domain events.

| Module | Owns | Key responsibilities |
|---|---|---|
| **Auth** | credentials, sessions | OTP/email/social login, tokens, RBAC |
| **User** | profiles, addresses | Preferences, saved addresses, pincode validation |
| **Catalog** | products, variants, brands, categories, media | CRUD, moderation status, attributes |
| **Inventory** | stock, reservations | Stock levels, reservation with TTL, sync |
| **Pricing & Promo** | prices, coupons, campaigns | Price rules, discounts, flash sales |
| **Search** | search index | Indexing pipeline, query API, autocomplete |
| **Cart** | carts, cart items | Guest + user carts, validation, merge on login |
| **Order** | orders, order items, invoices | Order state machine, invoice generation |
| **Payment** | payments, refunds | Gateway integration, webhooks, reconciliation |
| **Shipping** | shipments | Courier booking, tracking, serviceability |
| **Returns** | returns, exchanges | Return workflows, QC, refund triggers |
| **Seller** | sellers, KYC, settlements | Onboarding, payouts, commission |
| **CMS** | banners, collections | Homepage content, lookbooks |
| **Notification** | templates, logs | Email/SMS/WhatsApp/push dispatch |
| **Recommendation** | models, signals | Related items, personalisation (later) |
| **Admin** | audit logs | Back-office actions, reporting |

### 6.5 Data Tier

| Store | Used for | Notes |
|---|---|---|
| **PostgreSQL** | Source of truth (users, catalogue, orders, payments, inventory) | Multi-AZ, read replicas, PITR backups |
| **Redis** | Sessions, carts, rate limits, hot catalogue cache, job queues | Replicated; cache-aside pattern |
| **OpenSearch** | Product search and facets | Rebuilt from Postgres if lost |
| **S3** | Images, videos, invoices, seller documents | Versioned; CDN-fronted |
| **Warehouse (Phase 2)** | Analytics and reporting | Fed via event stream |

### 6.6 Messaging Tier

- **Event bus (SNS) + queues (SQS)** carry domain events such as `OrderPlaced`, `PaymentCaptured`, `InventoryChanged`, `ProductUpdated`.
- **Workers** consume events for: search indexing, notifications, shipment booking, analytics, cache invalidation.
- **Dead-letter queues** capture failed messages for inspection and replay.
- **Scheduler** runs periodic jobs: reservation expiry, abandoned cart reminders, settlement runs, reconciliation.

### 6.7 Integration Tier

Third-party systems are wrapped behind **adapter interfaces** so providers can be swapped (e.g., a second payment gateway) without touching business logic. Every adapter has timeouts, retries, circuit breakers and request/response logging.

---

## 7. Key Flows

### 7.1 Browsing a Product Page

```
Browser → CDN (cache hit?) ──yes──► return cached HTML
              │ no
              ▼
        Next.js server (ISR) → BFF → Catalog + Pricing (Redis cache → Postgres)
                                   → Inventory (Redis)
              │
              ▼
        Render HTML → cache at CDN → return
        Client then fetches live stock/price by pincode (small API call)
```

- Page shell and static content are cached; **price and stock are fetched live** to stay accurate.
- When a product changes, an event triggers **on-demand revalidation** of that page.

### 7.2 Search

```
User types → Autocomplete API → OpenSearch (suggesters)  [< 100 ms]
User submits → Search API → OpenSearch (query + facets) → enrich with live price/stock (Redis) → results
```

Indexing: `ProductUpdated` event → indexer worker → OpenSearch (near real-time, typically < 5 s).

### 7.3 Checkout & Order Placement (Critical Path)

```mermaid
sequenceDiagram
    participant C as Customer
    participant API as API / BFF
    participant Cart
    participant Inv as Inventory
    participant Ord as Order
    participant Pay as Payment
    participant PG as Payment Gateway
    participant Q as Event Bus

    C->>API: Start checkout
    API->>Cart: Validate cart (price, stock)
    API->>Inv: Reserve stock (TTL 10 min)
    API->>Ord: Create order (status = PENDING_PAYMENT)
    API->>Pay: Create payment intent (idempotency key)
    Pay->>PG: Create gateway order
    PG-->>C: Hosted checkout / UPI / card
    C->>PG: Pay
    PG-->>Pay: Webhook (payment captured)
    Pay->>Ord: Mark PAID (idempotent)
    Ord->>Inv: Confirm reservation → deduct stock
    Ord->>Q: Publish OrderPlaced
    Q-->>Q: Workers: notify, invoice, book shipment, index, analytics
    API-->>C: Order confirmation
```

Key safeguards:
- **Reservation with TTL:** stock is held during payment and released if payment fails or times out.
- **Idempotency keys:** retrying a request never creates a second order or charge.
- **Webhook is the source of truth** for payment status, with client redirect used only for UX; a reconciliation job catches missed webhooks.
- **Everything after payment** (emails, invoice, shipment) is asynchronous so slow third parties never block the customer.

### 7.4 Order State Machine

```
PENDING_PAYMENT ──► PAID ──► CONFIRMED ──► PACKED ──► SHIPPED ──► DELIVERED
      │               │                                              │
      ▼               ▼                                              ▼
  EXPIRED/FAILED   CANCELLED                              RETURN_REQUESTED ──► RETURNED ──► REFUNDED
```

Transitions are enforced in the Order module; invalid transitions are rejected, and every change is logged with actor and timestamp.

### 7.5 Returns & Refunds

```
Customer requests return → Returns module validates window/eligibility
 → Pickup scheduled via Shipping adapter → Item received → QC check
 → Approved → Payment module issues refund (original method / store credit)
 → Inventory restocked (if resellable) → Notification sent
```

### 7.6 Seller Listing Flow

```
Seller uploads product (single/bulk CSV) → validation + media processing
 → status = PENDING_REVIEW → Admin approves → status = LIVE
 → ProductUpdated event → search index + cache invalidation + CDN revalidation
```

---

## 8. Data Architecture

### 8.1 Data Ownership

Each module owns its data. Cross-module reads happen through module interfaces or events, not direct SQL joins across module boundaries. This keeps extraction into services straightforward later.

### 8.2 Core Entity Relationships (Simplified)

```mermaid
erDiagram
    USER ||--o{ ADDRESS : has
    USER ||--o{ ORDER : places
    USER ||--o| CART : owns
    USER ||--o{ WISHLIST_ITEM : saves
    BRAND ||--o{ PRODUCT : owns
    SELLER ||--o{ PRODUCT : lists
    CATEGORY ||--o{ PRODUCT : groups
    PRODUCT ||--|{ VARIANT : has
    VARIANT ||--|| INVENTORY : tracks
    VARIANT ||--o{ PRICE : priced
    CART ||--o{ CART_ITEM : contains
    ORDER ||--|{ ORDER_ITEM : contains
    ORDER ||--o{ PAYMENT : paid_by
    ORDER ||--o{ SHIPMENT : fulfilled_by
    ORDER_ITEM ||--o{ RETURN : may_have
    PAYMENT ||--o{ REFUND : may_have
    PRODUCT ||--o{ REVIEW : receives
```

### 8.3 Caching Strategy

| Layer | What | TTL / invalidation |
|---|---|---|
| CDN | Static assets, product/category HTML | Assets: 1 year; HTML: short TTL + on-demand revalidation |
| Redis | Product details, category trees, price/stock snapshots, sessions | Event-driven invalidation + TTL safety net |
| Browser | Static assets, API responses where safe | Cache-Control / ETag |
| DB | Query plan cache, read replicas | n/a |

**Cache-aside pattern** is used: read from cache, fall back to DB, then populate cache. Writes update the DB and publish an event that invalidates affected keys.

### 8.4 Inventory Consistency

- Stock count is the **single source of truth in Postgres**, with Redis used for fast reads.
- Reservation uses an **atomic conditional update** (`UPDATE ... SET reserved = reserved + n WHERE available >= n`) to prevent overselling under concurrency.
- Expired reservations are released by a scheduled job.
- External seller inventory syncs via API/CSV with conflict rules and audit trail.

### 8.5 Data Retention & Privacy

- PII encrypted at rest; sensitive fields (phone, address) access-controlled and logged.
- Deletion/export requests handled per DPDP Act via a privacy workflow.
- Logs scrubbed of PII and payment data.
- Backups encrypted, with retention policy (e.g., 35 days PITR + monthly archives).

---

## 9. API Design

- **Style:** REST with OpenAPI spec for all public endpoints; optional GraphQL BFF for complex storefront reads.
- **Versioning:** URL-based (`/api/v1/...`), with deprecation policy.
- **Pagination:** cursor-based for listings.
- **Errors:** consistent JSON error format with machine-readable codes and correlation IDs.
- **Idempotency:** `Idempotency-Key` header required on payment, order and refund endpoints.
- **Rate limiting:** per IP, per user and per endpoint class (stricter on login/OTP).
- **Auth:** short-lived access JWT + rotating refresh token; role claims for RBAC.
- **Webhooks:** signature-verified, replay-protected, processed idempotently.

Representative endpoint groups:

```
/auth/*          /users/*         /catalog/products    /catalog/categories
/search          /cart/*          /wishlist/*          /checkout/*
/orders/*        /payments/*      /shipments/*         /returns/*
/seller/*        /admin/*         /webhooks/*
```

---

## 10. Security Architecture

```
Internet → WAF/CDN → ALB → [Private subnets: App services] → [Isolated subnets: DB/Redis/Search]
                                    │
                                    └──► NAT → third-party APIs (allow-listed)
```

| Layer | Controls |
|---|---|
| **Edge** | WAF rules, DDoS protection, bot detection, geo/IP rate limits |
| **Network** | VPC with public/private/isolated subnets; security groups with least privilege; no public DB access |
| **Identity** | RBAC (customer, seller, support, ops, admin); MFA for admin and seller portals |
| **Application** | Input validation, output encoding, CSRF protection, CSP, secure cookies, dependency scanning |
| **Data** | KMS encryption at rest, TLS in transit, field-level encryption for sensitive PII |
| **Payments** | Hosted checkout/tokenisation; no raw card data touches our systems |
| **Secrets** | Secrets Manager; rotation; no secrets in repos or images |
| **Audit** | Immutable audit log for admin/seller actions; access logs retained |
| **Fraud** | Velocity checks, COD risk scoring, address/device signals, manual review queue |

---

## 11. Scalability & Performance

### 11.1 Scaling Approach

| Component | Strategy |
|---|---|
| Storefront / API | Horizontal autoscaling on CPU, memory and requests per target; pre-warm before planned sales |
| Postgres | Vertical scale + read replicas; PgBouncer/RDS Proxy; partition large tables (orders, events) |
| Redis | Cluster mode with replicas |
| OpenSearch | Multiple data nodes with replica shards |
| Workers | Autoscale on queue depth |
| CDN | Offloads the majority of read traffic |

### 11.2 Sale-Day Playbook

1. Load test at 10x expected peak (k6) at least one week prior.
2. Pre-scale compute, cache and search capacity.
3. Warm caches for hero collections and top products.
4. Enable a **virtual waiting room** (queue) for extreme spikes to protect checkout.
5. Freeze risky deployments; enable feature flags to disable non-essential features (e.g., recommendations) if needed.
6. War-room monitoring with live dashboards and on-call engineers.

### 11.3 Graceful Degradation

| If this fails | The system does this |
|---|---|
| Recommendations | Hide the widget; show static curated list |
| Search (OpenSearch) | Fall back to cached popular results / category browse |
| Notification provider | Queue and retry; order still succeeds |
| Primary payment gateway | Failover to secondary gateway |
| Redis cache | Read through to Postgres with tighter rate limits |
| Analytics pipeline | Buffer events; no customer impact |

---

## 12. Reliability & Disaster Recovery

- **Multi-AZ** deployment for compute, database and cache.
- **Health checks and auto-healing** at the load balancer and container levels.
- **Backups:** automated daily snapshots + point-in-time recovery; quarterly restore drills.
- **DR region:** Hyderabad (ap-south-2) with replicated backups and infrastructure code ready to stand up.
- **Targets:** RPO ≤ 15 minutes, RTO ≤ 1 hour.
- **Runbooks** for common incidents (payment outage, DB failover, search rebuild, cache flush).
- **Chaos/game days** before major sale events.

---

## 13. Observability

| Signal | Tooling | Examples |
|---|---|---|
| **Logs** | Structured JSON → CloudWatch / Loki | Request logs with correlation ID, order events |
| **Metrics** | Prometheus + Grafana | Latency, error rate, throughput, queue depth, conversion funnel |
| **Traces** | OpenTelemetry → Tempo/Jaeger/Datadog | Checkout path across modules and third parties |
| **Errors** | Sentry | Frontend and backend exceptions |
| **RUM** | Web Vitals monitoring | LCP, INP, CLS by page and device |
| **Synthetic** | Checkly / Better Stack | Login, search, add to cart, checkout |

**SLOs & alerts (examples):**
- Checkout success rate ≥ 97% (alert if < 95% for 5 min)
- API p95 latency < 300 ms (alert if > 500 ms for 5 min)
- Payment webhook lag < 30 s
- Search index lag < 10 s
- Queue depth and DLQ growth alerts

---

## 14. Deployment Architecture

```
                 ┌──────────────── GitHub ────────────────┐
                 │  PR → CI (lint, test, scan) → Merge     │
                 └───────────────┬────────────────────────┘
                                 ▼
                   Build Docker image → Registry (ECR)
                                 ▼
        ┌───────────┐   ┌────────────┐   ┌──────────────┐
        │    Dev    │ → │  Staging   │ → │  Production  │
        └───────────┘   └────────────┘   └──────────────┘
                                          Blue/green or canary,
                                          auto-rollback on SLO breach
```

- **Environments:** dev, staging (production-like data shape, masked), production.
- **Infrastructure as Code:** Terraform for all resources.
- **Database migrations:** backward-compatible, applied before app rollout (expand → migrate → contract).
- **Feature flags** decouple deployment from release.
- **Frontend previews** per pull request.

---

## 15. Evolution Roadmap

| Stage | Trigger | Architectural change |
|---|---|---|
| **MVP** | Launch | Modular monolith; managed Postgres, Redis, OpenSearch; CDN; SQS/SNS |
| **Growth** | Sustained high load, larger team | Extract **Search/Indexer**, **Checkout (Cart + Order + Payment)**, **Notification** as independent services; read replicas; richer event streaming |
| **Scale** | Very high traffic, multiple teams | Full service-oriented architecture on Kubernetes; Kafka event backbone; CQRS for read-heavy catalogue; data warehouse + ML recommendation pipeline |
| **Expansion** | New markets/channels | Multi-region, multi-currency, native mobile apps, regional languages, AR try-on |

**Extraction rule of thumb:** extract a module only when (a) it needs to scale independently, (b) a separate team owns it, or (c) its failure must be isolated. Module boundaries and events defined now make this a low-risk change later.

---

## 16. Architecture Decisions (ADR Summary)

| # | Decision | Rationale | Trade-off |
|---|---|---|---|
| ADR-1 | Modular monolith first | Faster delivery, simpler ops, easy refactor to services | Needs discipline to keep module boundaries |
| ADR-2 | PostgreSQL as source of truth | Strong transactions for orders/inventory | Needs replicas/partitioning at large scale |
| ADR-3 | Separate search index (OpenSearch) | Fast faceted search, typo tolerance | Eventual consistency; extra infra |
| ADR-4 | Event-driven side effects | Keeps checkout fast and resilient | Needs idempotent consumers and monitoring |
| ADR-5 | ISR + live price/stock API | Speed + SEO with accurate data | More moving parts than pure SSR |
| ADR-6 | Hosted payment checkout | Reduces PCI scope and risk | Less control over payment UI |
| ADR-7 | Adapter pattern for integrations | Swap providers easily | Slight abstraction overhead |
| ADR-8 | Idempotency keys everywhere money moves | Prevents duplicate charges/orders | Extra storage and client logic |

---

## 17. Risks & Mitigations

| Risk | Mitigation |
|---|---|
| Overselling during flash sales | Atomic reservation, TTL release, waiting room, safety stock |
| Payment webhook failures | Signature verification, retries, reconciliation job |
| Search index drift | Rebuild tooling, lag alerts, periodic full reindex |
| Cache stampede on hot products | Request coalescing, jittered TTLs, pre-warming |
| Module coupling in monolith | Lint rules enforcing boundaries, code ownership, architecture tests |
| Third-party outages | Adapters, circuit breakers, secondary providers, queue-and-retry |
| Data breach | Least privilege, encryption, audit logs, regular pen tests |

---

## 18. Open Questions

1. Is the commerce backend fully custom, or built on Medusa/Saleor (affects module design)?
2. Will sellers fulfil orders themselves, or ship to our warehouse (affects Inventory and Shipping design)?
3. Is a virtual waiting room required at launch, or only for later sale events?
4. Single-region with DR at launch, or active-active multi-region?
5. What are the expected peak concurrent users and orders per minute for the first major sale?

---

*End of document.*
