# Hi, I'm Jirasin Khamlap 👋

**Backend Engineer · Go & Microservices · Distributed APIs · Node.js (TypeScript)**  
Based in Thailand (Open to Khon Kaen / Bangkok / Remote) · ✉️ `jirasin.k.work@gmail.com`

---

### About Me

I'm a Backend Engineer with **2+ years of full-time production experience** (plus 1+ year of part-time backend development) building and scaling high-traffic **Go microservices**, **Backend-for-Frontend (BFF) layers**, search pipelines, and caching architectures for a nationwide PropTech platform (**100K+ listings across 77 provinces**).

- **Architecture & Ownership:** Owned 2 core Go microservices + 2 BFF layers spanning 1,900+ platform routes (**1,060+ non-merge commits across 8 Go repos**, **300+ automated test files**).
- **Platform Migration:** Maintained legacy PHP/Laravel v1 APIs (**740+ commits**) while migrating core domains to Go v2 microservices and MongoDB/DocumentDB without downtime.
- **Performance & Reliability:** Replaced full-collection in-memory scans with MongoDB `$facet` aggregation pipelines, compound indexes, and Redis/Valkey cache-aside layers (tiered TTL + delete-on-write invalidation).
- **Observability & Pragmatism:** Daily debugging and tracing with **OpenTelemetry (OTLP/gRPC)**, Prometheus, and Grafana — favoring clean, testable, low-ops-overhead designs.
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

- **[`gold-quant-terminal`](https://github.com/jirasinn/gold-quant-terminal)** — Personal FinTech Gold (`XAU/PAXG`) deterministic execution engine built with **NestJS 11, TypeScript, PostgreSQL/Prisma, Redis 7, Decimal.js & Socket.IO**. Features a Dual-Wallet double-entry ledger (`Safe Vault` + `Bot Wallet` with `+5%` profit skimming & `-15%` circuit breaker), atomic Redis close locks (`SET NX EX`) + daily state persistence, live Binance `miniTicker`+`bookTicker` Bid/Ask streaming, paired Shadow Random Baseline, 60-day real H1 replay simulator, Discord Embed webhooks, Docker production build, and GitHub Actions CI.
- **[`line-webhook-bot-go`](https://github.com/jirasinn/line-webhook-bot-go)** — Clean-architecture Go LINE webhook service featuring constant-time raw-body HMAC-SHA256 verification, non-blocking goroutine processing, Redis idempotency deduplication, pluggable MongoDB/in-memory stores, Flex Message cards, and containerized `-race` integration tests on GitHub Actions CI.

*(Most production PropTech work lives in private company repositories; the public repositories above demonstrate my backend architecture, concurrency safety, and testing practices.)*

---

### Engineering Principles I Work By

1. **Verify Before Assert** — Read the code, check the write path, and back architectural decisions with traces and benchmarks.
2. **In-Process Simplicity** — Prefer clean, maintainable in-service solutions over premature operational complexity.
3. **Contract-First Reliability** — Treat cross-service headers, schemas, idempotency keys, and timezone boundaries as strict contracts backed by automated tests.

---

📫 **Connect:** [jirasin.k.work@gmail.com](mailto:jirasin.k.work@gmail.com)
