# Hi, I'm Jirasin Khamlap 👋

**Backend Engineer · Go & Microservices · Distributed APIs · Node.js (TypeScript)**  
Based in Thailand (Open to Khon Kaen / Bangkok / Remote) · ✉️ `jirasin.k.work@gmail.com`

---

### About Me

I'm a Backend Engineer with **2+ years of full-time production experience** (plus 1+ year of part-time backend development) building and scaling high-traffic **Go microservices**, **Backend-for-Frontend (BFF) layers**, search pipelines, and caching architectures for a nationwide PropTech platform (**100K+ listings across 77 provinces**).

- **Architecture & Ownership:** Owned 2 core Go microservices + 2 BFF layers spanning 1,900+ platform routes (**1,060+ non-merge commits across 8 Go repos**, **300+ automated test files**).
- **Platform Migration:** Maintained legacy PHP/Laravel v1 APIs (**740+ commits**) while migrating core domains to Go v2 microservices and MongoDB/DocumentDB without downtime.
- **Performance & Reliability:** Replaced full-collection in-memory scans with MongoDB `$facet` aggregation pipelines, compound indexes, and Redis/Valkey cache-aside layers (tiered TTL + delete-on-write invalidation).
- **Observability & Pragmatism (Production @ NaYoo):** Daily production debugging and tracing with **OpenTelemetry (OTLP/gRPC)**, Prometheus, and Grafana — favoring clean, testable, low-ops-overhead designs.
- **AI-Augmented Engineering:** Daily practitioner of AI-assisted engineering workflows (Claude Code, custom review/testing skills, deterministic verification hooks).

---

### Core Tech Stack

| Domain | Technologies |
| :--- | :--- |
| **Languages & Frameworks** | Go (`gin`, `net/http`), TypeScript / JavaScript (`Node.js`, `NestJS`, `Next.js`), PHP (`Laravel`), Python, SQL |
| **Databases & Search** | PostgreSQL (Prisma, `Decimal`), MongoDB / AWS DocumentDB (Aggregations, Indexing), Redis / Valkey Cluster, Meilisearch, MySQL / MariaDB |
| **Infrastructure & Observability** | Docker, Docker Compose, AWS (`DocumentDB`, `ElastiCache`, `S3`), OpenTelemetry (`OTLP/gRPC`), Prometheus, Grafana, Elastic APM, Keycloak SSO, CI/CD |
| **Engineering Practices** | Microservices, BFF, Clean Architecture, Table-Driven Unit & Integration Tests (`testify`), Cross-Service Contract Design, Swagger/OpenAPI |

---

### Featured Open-Source Work

- **[`gold-quant-terminal`](https://github.com/jirasinn/gold-quant-terminal)** — Personal FinTech Gold (`XAU/PAXG`) deterministic paper-trading engine built with **NestJS 11, TypeScript, PostgreSQL 16 (Prisma SQL Migrations), Redis 7, Decimal.js & Socket.IO**. Features a True Double-Entry Dual-Wallet ledger (`Σ = 0` invariant enforced across `VAULT`/`BOT_FREE`/`BOT_MARGIN`/`MARKET_PNL`/`FEES`/`EXTERNAL` with `SELECT ... FOR UPDATE`), tokenized Lua Redis close locks, live Binance `miniTicker`+`bookTicker` Bid/Ask execution & auto-exits, 100-seed Monte Carlo 60-day H1 replay, LINE Flex Card bridge, non-root Docker + `X-API-Key` guard, and GitHub Actions CI running real PostgreSQL + Redis concurrency integration tests (**22/22 Jest tests**).
- **[`line-webhook-bot-go`](https://github.com/jirasinn/line-webhook-bot-go)** — Clean-architecture Go LINE webhook & 2-way control microservice featuring constant-time raw-body HMAC-SHA256 verification, non-blocking goroutine processing, Redis idempotency deduplication, fail-closed internal push isolation (`:8080` public `/webhook` vs `:8081` internal `/api/notify`), pluggable MongoDB/in-memory stores, Flex Message cards (93%+ `internal/line` & `internal/notify` coverage), and containerized `-race` integration tests on GitHub Actions CI.

*(Most production PropTech work lives in private company repositories; the public repositories above demonstrate my backend architecture, concurrency safety, and testing practices.)*

---

### Engineering Principles I Work By

1. **Verify Before Assert** — Read the code, check the write path, and back architectural decisions with traces and benchmarks.
2. **In-Process Simplicity** — Prefer clean, maintainable in-service solutions over premature operational complexity.
3. **Contract-First Reliability** — Treat cross-service headers, schemas, idempotency keys, and timezone boundaries as strict contracts backed by automated tests.

---

📫 **Connect:** [jirasin.k.work@gmail.com](mailto:jirasin.k.work@gmail.com)
