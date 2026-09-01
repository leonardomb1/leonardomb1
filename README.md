# Leonardo Machado Baptista

**Data Platform & AI Engineer** · Indaiatuba, Brazil (UTC-3) · remote, working daily in English

Hi! 👋 I do data analytics at KAEFER and build things at home.

📫 [LinkedIn](https://linkedin.com/in/leombaptista) · lmbaudin2013@gmail.com

---

## Featured projects

### 🤖 [PerguntAI](https://github.com/leonardomb1/perguntai) — talk to your organization's data
Agentic analytics assistant over StarRocks, **in production at KAEFER**. SvelteKit (Svelte 5) + Vercel AI SDK v7 with Claude on Azure AI Foundry: a multi-step tool loop that writes SQL under **each user's own database permissions**, sandboxed Python (pandas/numpy/scikit-learn) in microsandbox microVMs, MCP server connectors, RAG over documents, chart/Excel generation, prompt caching with cost-weighted token accounting, scheduled autonomous runs, and an OpenAI-compatible API. Docker + Kubernetes Helm deployment, audit logging, admin console.

`TypeScript` `Svelte 5` `Claude` `Vercel AI SDK` `MCP` `StarRocks` `Kubernetes`

### 🪨 [Basalt](https://github.com/leonardomb1/basalt) — SQL data movement engine in Zig
A lightweight data movement engine shipped as a **single static binary**: a domain-specific language (`.bsl`) with its own parser and plan-time type checking, executed as a streaming pull pipeline. Connectors for SQL Server, PostgreSQL, MySQL, StarRocks, CSV, and HTTP; batch and HTTP-endpoint modes; upsert/append/overwrite write semantics. **In production at KAEFER**, ingesting HSE and CRM sources.

`Zig` `DSL / compiler` `Streaming` `ETL`

### 🌐 [Pulse](https://github.com/leonardomb1/pulse) — encrypted mesh VPN in Go
Single-binary encrypted mesh network with a Layer-3 TUN interface: QUIC transport with NAT hole punching and WebSocket fallback, routing via **raw netlink syscalls**, delta-gossip state propagation (80–95% bandwidth reduction), weighted multipath, XOR-parity FEC, mTLS with ed25519 certificates, tag-based ACLs, Prometheus metrics, and a TUI dashboard. 15 releases.

`Go` `QUIC` `Netlink` `mTLS` `Networking`

### 🦎 [Chameleon](https://github.com/leonardomb1/chameleon) — SQL Server wire-protocol bridge
A TDS (SQL Server wire protocol) server in Zig that lets Excel Power Query and SSMS query other backends — primarily **StarRocks** through its MySQL interface. TDS 7.x framing, LOGIN7 auth, SQL_BATCH and RPC parsing, streaming responses with bounded memory, query cancellation, pluggable drivers.

`Zig` `TDS` `MySQL protocol` `Wire protocols`

### 📚 [Tabula](https://github.com/leonardomb1/tabula) — self-hosted documentation platform
Markdown documentation platform: content in Postgres, RBAC workspaces, OIDC/LDAP authentication, S3-compatible storage, full-text search, PDF export with branded covers, and built-in **AI chat with citations** via the Anthropic Claude API. SvelteKit + Bun, deployable to Cloudflare Containers.

`TypeScript` `SvelteKit` `Bun` `Postgres` `Claude API`

### 🎼 [Conductor](https://github.com/leonardomb1/Conductor) — data orchestration in C#
ETL platform built from scratch in .NET 9 + Svelte 5: channel-based producer-consumer pipeline with configurable parallelism, connection pooling, REST orchestration API with JWT/LDAP/API-key auth, AES-256 encryption, OpenTelemetry + Serilog observability. The production predecessor of my current platform work — it cut data extraction time by 80%.

`C#` `.NET 9` `Svelte` `Docker` `OpenTelemetry`

### 🏗️ [observatorio-sst](https://github.com/leonardomb1/observatorio-sst) — workplace-safety data observatory
Degree capstone with production-grade engineering: an analytics platform over Brazilian public workplace-safety (SST) data — Python ingestion, **Windmill** orchestration, **dbt** transformations, and a **StarRocks** medallion warehouse (bronze → silver → gold → data mart). Every dbt test stems from a real data defect found during development, including a geographic misalignment affecting 208k+ records.

`dbt` `Python` `Windmill` `StarRocks` `Data quality`

---

## Currently

- 🎓 Finishing my CST in Systems Analysis and Development (Fatec Indaiatuba, Aug 2026)
- 🔭 Evolving PerguntAI, Basalt, and Tabula
- 🌍 English: Fluent · Portuguese: native
