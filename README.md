<h1 align="center">Hi, I'm David</h1>
<h3 align="center">Backend Engineer — TypeScript/Node.js · Go · Rust</h3>

<p align="center">
  I build APIs and concurrent systems, and I care about correctness on persistent state.<br/>
  Based in El Salvador (UTC-6) · English C1 · open to remote work.
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/david-galdamez-89b59a359"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white" /></a>
  <a href="mailto:david.galdamez2014@gmail.com"><img src="https://img.shields.io/badge/Email-D14836?style=flat&logo=gmail&logoColor=white" /></a>
</p>

---

### 💼 What I do at work

- 🏥 **Ministry of Health of El Salvador** — lead backend developer on the rebuild of a fixed-asset system (5,000+ assets): a 2009 Visual Basic desktop app replaced by Vue 3 over an Express/TypeScript REST API. Designed the data model, migrated all data from SQL Server to PostgreSQL 16 with the API running on both during cutover, added 2FA, remediated 200+ dependency vulnerabilities, and built unit, integration, database and AI-driven E2E tests with Claude Code. I also mentor a second developer on the project.
- 🩺 Built user management and REST integration APIs for a national patient-tracking system (hundreds of staff, 1M+ patients).
- ⛪ **Volunteer at Fundación San Pablo** — co-develop a community platform for ~600 members (React, TanStack Query, Express, MongoDB, Redis), and designed and delivered **Redil App** solo (Astro, PostgreSQL), replacing spreadsheet attendance tracking with role-based tools and passwordless check-in.

### 🔭 What I build on my own

- 🔎 **[Scout](https://github.com/david-galdamez/scout)** — local file search engine in Rust: hand-written inverted index on `sled` with atomic multi-tree transactions, name-prefix match falling back to BM25 content search (~7 ms per query over 2,800+ files), `(device, inode)` file identity so renames become in-place reindexes, parallel indexing, `notify`-driven reindexing with a hand-written debounce, and a `ratatui` TUI.
- 🗄️ **[storage-engine](https://github.com/david-galdamez/storage-engine/tree/develop)** *(working name, in progress)* — a MongoDB-style document database built from scratch in Rust while studying *Database Internals*. Done so far: an on-disk pager with slotted pages and CRC32 checksums, a persistent B+Tree (splits, rebalancing, overflow pages, range cursors) behind a `StorageEngine` trait, a write-ahead log that makes every operation atomic and crash-recoverable, a CLOCK buffer pool, a binary document format with UUID v7 `_id`s, and a catalog of models with JSON-Schema-style validation. Covered by model-based, property and crash-recovery tests; strict Clippy with panics denied. I plan each phase in ADRs and build it with Claude Code, reviewing every change. Next: query engine, secondary indexes, ACID transactions, a tokio TCP server.
- 🏦 **[pdm-backend](https://github.com/david-galdamez/pdm-backend)** — personal & shared-finance backend in Go: real-time WebSocket sync via a mutex-protected connection map and broadcast channel, each upgrade gated by a JWT ownership check; email moved out of the request path through RabbitMQ and a worker; rate limiting, tests, GitHub Actions CI, Docker, graceful shutdown.
- 🦎 **[Smile Routine](https://github.com/david-galdamez/smile-routine-backend)** — a dependency-light Go backend on `net/http` and `sqlc`: no framework, no ORM.
- 🐒 **[Monkey Interpreter](https://github.com/david-galdamez/monkey-interpreter)** — the Monkey language in Rust, porting Go's interface-based design to Rust's trait system.

### 🛠️ Tech Stack

**Languages:** TypeScript/JavaScript, Go, Rust, SQL

**Backend:** Node.js, Express, Gin, net/http, tokio, REST & OpenAPI, WebSockets, RabbitMQ, JWT, 2FA, RBAC

**Data:** PostgreSQL, SQL Server, MongoDB, Redis, sled · relational modeling & database migration

**Frontend:** Vue 3, React, Next.js, TanStack Query, Astro

**Delivery & Tools:** unit/integration/database testing, Docker, GitHub Actions, Linux, Git, Jira, Claude Code

### 🌱 Currently

- Studying for the AWS Certified Solutions Architect – Associate.
- Studying Computer Engineering (Ingeniería Informática) at UCA, expected December 2028.
- Open to **remote backend roles** in TypeScript/Node.js, Go or Rust.

---
