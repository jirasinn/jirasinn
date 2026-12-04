# Hi, I'm Jirasin Khamlap 👋

**Backend Engineer (Go) · Microservices & APIs**  
Based in Thailand (Open to Khon Kaen / Bangkok / Remote) · ✉️ `jirasin.k.work@gmail.com`

---

### About Me

I'm a Backend Engineer with **2+ years of full-time experience** (PHP/Laravel from 2024, **Go microservices since mid-2025**) plus 1+ year of part-time PHP development, working on a Thai PropTech platform.

- **Go services:** Primary developer on the listings/search service; contributed to the product service and both BFF layers (**1,060+ non-merge commits across 8 Go repos**, 300+ Go test files authored).
- **Platform Migration:** Maintained legacy PHP/Laravel v1 APIs (**740+ commits**) and moved core features to the Go v2 services on MongoDB/DocumentDB.
- **Performance & Reliability:** Replaced full-collection in-memory scans with MongoDB `$facet` aggregation pipelines, compound indexes, and a Redis/Valkey cache-aside layer (TTL + delete-on-write invalidation).
- **Observability & Pragmatism (Production @ NaYoo):** Production debugging with OpenTelemetry traces, Prometheus and Grafana; prefer simple, testable, low-ops designs.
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

- **[`gold-quant-terminal`](https://github.com/jirasinn/gold-quant-terminal)** — Personal FinTech Gold (`XAU/PAXG`) deterministic paper-trading engine built with **NestJS 11, TypeScript, PostgreSQL 16 (Prisma SQL Migrations), Redis 7, Decimal.js & Socket.IO**. Double-entry ledger where every money transaction row-locks the account (`SELECT ... FOR UPDATE`) and a DB trigger rejects unbalanced journals; Binance bid/ask execution; API-key auth that fails fast in production; H1 replay with a randomisation test whose fill model was checked against 1-minute data; CI integration tests on real PostgreSQL + Redis (e.g. 5 concurrent closes → exactly 1 settles).
- **[`line-webhook-bot-go`](https://github.com/jirasinn/line-webhook-bot-go)** — Clean-architecture Go LINE webhook & 2-way control microservice featuring constant-time raw-body HMAC-SHA256 verification, non-blocking goroutine processing, Redis idempotency deduplication, fail-closed internal push isolation (`:8080` public `/webhook` vs `:8081` internal `/api/notify`), pluggable MongoDB/in-memory stores, Flex Message cards (~93% coverage on `internal/line` & `internal/notify`), and containerized `-race` integration tests on GitHub Actions CI.

*(Most production PropTech work lives in private company repositories; the public repositories above demonstrate my backend architecture, concurrency safety, and testing practices.)*

---

### Engineering Principles I Work By

1. **Verify Before Assert** — Read the code, check the write path, and back architectural decisions with traces and benchmarks.
2. **In-Process Simplicity** — Prefer clean, maintainable in-service solutions over premature operational complexity.
3. **Contract-First Reliability** — Treat cross-service headers, schemas, idempotency keys, and timezone boundaries as strict contracts backed by automated tests.

---

📫 **Connect:** [jirasin.k.work@gmail.com](mailto:jirasin.k.work@gmail.com)
