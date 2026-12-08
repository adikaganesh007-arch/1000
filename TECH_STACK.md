# Tech Stack

## Premium Fashion E-Commerce Platform (Myntra-style, High-End Focus)

| Field | Detail |
|---|---|
| **Version** | 0.1 (Draft) |
| **Date** | 08 Dec 2026 |
| **Related doc** | `PRD.md` |
| **Status** | Proposed, to be validated with engineering |

---

## 1. Guiding Principles

1. **Fast by default:** server-rendered pages, CDN-first delivery, aggressive caching.
2. **Start simple, scale later:** begin with a modular monolith and extract services only when load or team size demands it.
3. **Managed over self-hosted:** use managed databases, search and queues to keep the team small and reliable.
4. **One language where possible:** TypeScript across frontend and backend reduces context-switching and speeds up hiring.
5. **Built for sale-day spikes:** stateless services, autoscaling, queues and graceful degradation.
6. **Indian market fit:** UPI-first payments, Indian logistics partners, Mumbai/Hyderabad cloud regions for low latency.

---

## 2. Stack at a Glance

| Layer | Choice | Why |
|---|---|---|
| Frontend framework | **Next.js (React) + TypeScript** | SSR/ISR for speed and SEO, huge ecosystem |
| Styling | **Tailwind CSS + Radix UI / shadcn/ui** | Fast, consistent, accessible components |
| Animation | **Framer Motion** | Smooth premium micro-interactions |
| State / data fetching | **TanStack Query + Zustand** | Server-state caching + light client state |
| Backend | **Node.js + NestJS (TypeScript)** | Structured, modular, scalable |
| API style | **REST (OpenAPI) + optional GraphQL BFF** | Simple contracts; flexible reads for the UI |
| Primary database | **PostgreSQL** | Reliable, relational, great for orders/inventory |
| Cache | **Redis** | Sessions, cart, rate limiting, hot data |
| Search | **OpenSearch / Elasticsearch** (or Typesense/Algolia) | Fast faceted search and autocomplete |
| Queue / events | **Amazon SQS + SNS** (or Kafka at larger scale) | Async jobs, decoupled services |
| Object storage + CDN | **S3 + CloudFront** (or Cloudflare) | Images, static assets, global delivery |
| Image pipeline | **Cloudinary / imgix / Cloudflare Images** | On-the-fly WebP/AVIF, responsive sizes |
| Cloud | **AWS (ap-south-1, Mumbai)** | Mature services, India region |
| Containers | **Docker + ECS Fargate** (Kubernetes later if needed) | Simple, autoscaling deploys |
| IaC | **Terraform** | Repeatable infrastructure |
| CI/CD | **GitHub Actions** | Automated tests, builds, deploys |
| Observability | **Grafana + Prometheus, Sentry, OpenTelemetry** | Metrics, traces, errors |

---

## 3. Frontend

### 3.1 Core
- **Framework:** Next.js (App Router) with React and TypeScript.
- **Rendering strategy:**
  - Home, category and product pages: **ISR** (incremental static regeneration) for speed and SEO.
  - Cart, checkout, account: **client-side + server components** with authenticated APIs.
  - Search results: SSR with edge caching.
- **PWA:** service worker for offline shell, add-to-home-screen and web push.

### 3.2 UI Layer
- **Tailwind CSS** with design tokens for colour, typography, spacing.
- **shadcn/ui + Radix primitives** for accessible components (dialogs, drawers, selects).
- **Framer Motion** for transitions and gestures.
- **Icons:** Lucide.
- **Fonts:** self-hosted variable fonts (e.g., a refined serif for headings, clean sans for body) via `next/font`.
- **Design source:** Figma, with tokens synced to code (Style Dictionary or Tokens Studio).

### 3.3 Data & State
- **TanStack Query** for server state (caching, retries, optimistic updates).
- **Zustand** for small client state (UI toggles, cart drawer).
- **React Hook Form + Zod** for forms and validation shared with the backend.

### 3.4 Performance Toolkit
- `next/image` with CDN loader, AVIF/WebP, blur placeholders.
- Route-level code splitting and dynamic imports.
- Prefetch on hover/viewport for product links.
- Bundle analyzer and performance budgets enforced in CI.
- Edge caching of HTML and API responses where safe.

### 3.5 Quality
- **Testing:** Vitest + React Testing Library (unit), Playwright (end-to-end).
- **Linting/formatting:** ESLint, Prettier, TypeScript strict mode.
- **Accessibility:** axe-core in CI, manual screen reader checks.
- **Component docs:** Storybook.

---

## 4. Backend

### 4.1 Architecture Approach
Start as a **modular monolith** (single deployable, clear internal modules), then extract high-load modules (search, checkout, notifications) into services as needed.

### 4.2 Core Technology
- **Runtime/framework:** Node.js (LTS) with **NestJS** and TypeScript.
- **API:** REST with OpenAPI spec (auto-generated docs); a thin **GraphQL BFF** can be added for complex storefront queries.
- **Validation:** Zod / class-validator on every input.
- **ORM:** **Prisma** or **Drizzle** with PostgreSQL migrations.
- **Background jobs:** **BullMQ** (Redis) for early stage; move to SQS workers as volume grows.

### 4.3 Modules

| Module | Responsibility |
|---|---|
| Auth | OTP, email, social login, sessions/JWT, RBAC |
| User | Profiles, addresses, preferences |
| Catalog | Products, variants, brands, categories, media |
| Inventory | Stock levels, reservations, sync |
| Pricing & Promotions | Prices, discounts, coupons, flash sales |
| Search | Indexing pipeline, query API |
| Cart | Guest and logged-in carts, validation |
| Order | Order lifecycle, state machine, invoices |
| Payment | Gateway integration, webhooks, refunds |
| Shipping | Courier APIs, tracking, serviceability |
| Returns | Return/exchange workflows, QC, refunds |
| Seller | Onboarding, KYC, listings, settlements |
| Notification | Email, SMS, WhatsApp, push |
| CMS | Banners, collections, lookbooks |
| Recommendation | Related items, personalisation (later) |
| Admin | Moderation, operations, reporting |

### 4.4 Key Backend Patterns
- **Idempotency keys** on payment and order creation to prevent duplicate charges.
- **Inventory reservation** with TTL at checkout to avoid overselling.
- **Order state machine** (placed → paid → packed → shipped → delivered → returned/refunded).
- **Outbox pattern** for reliable event publishing from the database.
- **Webhook handlers** for payments and shipping, with signature verification and retries.
- **Rate limiting and circuit breakers** around third-party calls.
- **Read caching** in Redis for catalogue and pricing; cache invalidation via events.

---

## 5. Data Layer

### 5.1 PostgreSQL (Primary Store)
- Managed via **Amazon RDS / Aurora PostgreSQL**, Multi-AZ.
- Read replicas for reporting and heavy reads.
- Connection pooling with **PgBouncer / RDS Proxy**.
- Partitioning for large tables (orders, events) when volume grows.
- Daily automated backups and point-in-time recovery.

### 5.2 Redis
- **Amazon ElastiCache (Redis)** for sessions, carts, rate limits, hot catalogue data and job queues.

### 5.3 Search
- **OpenSearch** (managed) for faceted search, synonyms, typo tolerance and autocomplete.
- Index updated via events from the Catalog and Inventory modules.
- Alternatives: **Typesense** (simpler, fast) or **Algolia** (fully hosted, higher cost).

### 5.4 Object Storage & Media
- **S3** for original images/videos and invoices.
- CDN plus an image transformation service for responsive formats.
- Strict naming and metadata conventions for product media.

### 5.5 Analytics Warehouse (Phase 2)
- Events streamed to **BigQuery / Redshift / ClickHouse** for funnel, cohort and inventory analytics.
- **dbt** for transformations; **Metabase / Looker Studio** for dashboards.

---

## 6. Third-Party Integrations

| Area | Options | Notes |
|---|---|---|
| Payments | **Razorpay**, Cashfree, PayU | UPI, cards, net banking, wallets, EMI; use one primary and one fallback |
| BNPL / EMI | Razorpay Affordability, Simpl, LazyPay | Important for high-ticket items |
| Logistics | **Shiprocket**, Delhivery, Blue Dart | Aggregator first, direct partners later; premium courier for luxury |
| Email | Amazon SES, SendGrid | Transactional + marketing |
| SMS / OTP | MSG91, Twilio, Gupshup | DLT registration required in India |
| WhatsApp | WhatsApp Business API via Gupshup/Interakt | Order updates and carts |
| Push | Firebase Cloud Messaging, OneSignal | Web push |
| Fraud / risk | Razorpay Magic Checkout risk, Signifyd, custom rules | COD and high-value order screening |
| KYC | Digio, Signzy, Karza | Seller GST/PAN/bank verification |
| Invoicing/GST | ClearTax, Zoho, custom | GST-compliant invoices |
| Customer support | Freshdesk, Zendesk | Ticketing and chat |
| Analytics | GA4, Mixpanel/PostHog | Product and marketing analytics |
| Reviews/UGC | Custom, or Judge.me/Yotpo | Verified-purchase reviews |

---

## 7. Infrastructure & DevOps

### 7.1 Hosting
- **AWS, ap-south-1 (Mumbai)**, with a DR strategy in ap-south-2 (Hyderabad).
- **Frontend:** Vercel (fastest path) or self-hosted Next.js on ECS + CloudFront.
- **Backend:** ECS Fargate services behind an Application Load Balancer, autoscaling on CPU, memory and request count.
- Move to **EKS (Kubernetes)** only when service count and team size justify it.

### 7.2 Networking & Edge
- **CloudFront / Cloudflare** CDN with WAF and DDoS protection.
- Private subnets for databases and services; public only for load balancers.
- Bot management on login, signup and checkout.

### 7.3 CI/CD
- **GitHub Actions** pipeline: lint → type-check → unit tests → build → security scan → deploy.
- Environments: **dev → staging → production**.
- Blue/green or canary deployments with automatic rollback.
- Preview environments per pull request for the frontend.

### 7.4 Infrastructure as Code
- **Terraform** for all cloud resources; changes reviewed via pull requests.
- Secrets in **AWS Secrets Manager / Parameter Store**.

### 7.5 Feature Management
- Feature flags with **Unleash / LaunchDarkly / GrowthBook** for safe rollouts and A/B tests.

---

## 8. Security

| Area | Approach |
|---|---|
| Transport | HTTPS/TLS 1.2+, HSTS, secure cookies |
| Auth | Short-lived JWT + rotating refresh tokens, OTP rate limits |
| Authorisation | RBAC for admin/seller/customer; per-resource checks |
| Payments | Hosted gateway checkout; no raw card data stored (PCI-DSS SAQ A) |
| Data | Encryption at rest (KMS) and in transit; PII field-level encryption where needed |
| App security | OWASP Top 10 controls, input validation, CSRF/XSS protection, CSP headers |
| Dependencies | Dependabot/Renovate, `npm audit`, Snyk/Trivy scans in CI |
| Secrets | Never in code; vault-managed and rotated |
| Monitoring | Audit logs for admin/seller actions; anomaly alerts |
| Testing | Annual penetration test plus pre-launch security audit |
| Privacy | DPDP Act consent, data deletion and export workflows |

---

## 9. Observability & Reliability

- **Logging:** structured JSON logs to CloudWatch / Grafana Loki.
- **Metrics:** Prometheus + Grafana dashboards (latency, error rate, throughput, queue depth).
- **Tracing:** OpenTelemetry with Tempo / Jaeger / Datadog.
- **Error tracking:** Sentry (frontend + backend).
- **Real user monitoring:** Core Web Vitals via Vercel Analytics / SpeedCurve / GA4.
- **Uptime and synthetic checks:** Better Stack / Checkly on login, search, checkout.
- **Alerting:** PagerDuty / Opsgenie on SLO breaches, payment failures and sync lag.
- **Load testing:** k6 before every major sale; target 10x normal traffic.
- **Backups and DR:** RPO ≤ 15 min, RTO ≤ 1 hour; restore drills each quarter.

---

## 10. Testing Strategy

| Type | Tools | Scope |
|---|---|---|
| Unit | Vitest / Jest | Business logic, utilities |
| Integration | Jest + Testcontainers | API, DB, queues |
| Contract | Pact / OpenAPI validation | Frontend–backend and third-party contracts |
| End-to-end | Playwright | Browse → cart → checkout → order |
| Visual regression | Chromatic / Percy | UI consistency |
| Performance | Lighthouse CI, k6 | Web Vitals and load |
| Security | OWASP ZAP, Snyk | Vulnerability scanning |
| Accessibility | axe-core | WCAG 2.1 AA |

---

## 11. Team Tooling

- **Repo:** monorepo with **Turborepo / Nx** (web, API, shared types, UI library).
- **Package manager:** pnpm.
- **Project management:** Linear / Jira.
- **Docs:** Markdown in repo plus Notion/Confluence.
- **Design:** Figma + Storybook.
- **Communication:** Slack, with deploy and alert channels.

---

## 12. Scaling Roadmap

| Stage | Traffic | Architecture |
|---|---|---|
| **MVP (launch)** | Up to ~10k concurrent | Modular monolith, managed Postgres, Redis, OpenSearch, CDN |
| **Growth** | ~10k–50k concurrent | Read replicas, extract Search, Checkout, Notification services, SQS/Kafka events |
| **Scale** | 50k+ concurrent | Service-oriented architecture, Kubernetes, sharding/partitioning, dedicated recommendation and analytics pipelines |

---

## 13. Alternatives Considered

| Decision | Chosen | Alternative | Reason for choice |
|---|---|---|---|
| Frontend | Next.js | Remix, Nuxt, Astro | Best ecosystem, ISR, easy hiring |
| Backend | NestJS | Spring Boot (Java), Django, Go | Shared TypeScript with the frontend; Java is a strong alternative at larger enterprise scale |
| Database | PostgreSQL | MySQL, MongoDB | Strong transactions and relational integrity for orders/inventory |
| Search | OpenSearch | Algolia, Typesense | Control and cost at scale; Algolia is faster to launch |
| Hosting | AWS | GCP, Azure | Mature India region and services |
| Compute | ECS Fargate | Kubernetes, serverless | Lower ops overhead for a small team |
| Commerce engine | Custom | Medusa, Saleor, Shopify Plus | Custom gives marketplace and luxury flexibility; Medusa/Saleor can speed up MVP |

> **Fast-track option:** if time-to-market matters most, consider building on **Medusa.js** or **Saleor** (headless commerce engines) with a custom Next.js storefront, then customise as needs grow.

---

## 14. Estimated Cost Drivers (Monthly, Early Stage)

*Indicative only; actual costs depend on traffic and vendor negotiations.*

| Item | Approx. range (INR) |
|---|---|
| Cloud compute + load balancers | ₹40,000 – ₹1,50,000 |
| Managed Postgres + Redis | ₹30,000 – ₹1,00,000 |
| Search (OpenSearch/Algolia) | ₹25,000 – ₹1,00,000 |
| CDN + image processing | ₹15,000 – ₹80,000 |
| Monitoring and tooling | ₹15,000 – ₹60,000 |
| Messaging (SMS/WhatsApp/email) | Usage based |
| Payment gateway | ~2% per transaction |

---

## 15. Open Decisions

1. Build a custom commerce backend, or start on Medusa/Saleor?
2. Vercel vs self-hosted Next.js on AWS?
3. OpenSearch vs Algolia/Typesense for search (budget vs control)?
4. Team skills: is the team stronger in Node/TypeScript or Java?
5. Single payment gateway at launch, or two for redundancy?
6. Multi-region or single-region with DR at launch?

---

*End of document.*
