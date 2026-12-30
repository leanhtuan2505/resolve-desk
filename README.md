# ResolveDesk Core

**A multi-tenant omnichannel customer support, business-hours SLA, and bounded-autonomy AI control plane — engineered to survive 40,000-ticket/hour outage storms on a 6-engineer team and `~$1,400–$2,400/mo`.**

> **Repository Status:** Architecture specification, agent constitution, and use-case baseline (`README.md`, [`AGENTS.md`](AGENTS.md), [`docs/use-cases.md`](docs/use-cases.md)). Application code (`.NET 10` modular monolith + `Python FastAPI` AI copilot), PostgreSQL DDL migrations, and Testcontainers invariant suites (`TST-01`–`TST-08`) are specified below and tracked for upcoming implementation phases.

---

## 1. Executive Thesis

Most teams building B2B AI customer support make two expensive mistakes in Month 1:

1. **Premature distributed sprawl:** Splitting into 12 Kubernetes microservices and Kafka for a 6-engineer team, burning `~$900k+` in SRE overhead before hitting 50 RPS.
2. **Unbounded LLM authority:** Wiring an LLM directly to PostgreSQL writes, SMTP/WhatsApp credentials, or refund APIs and hoping a system prompt stops indirect prompt injection.

**ResolveDesk Core** separates the **deterministic system of record** from the **probabilistic AI plane** with hard infrastructure boundaries:

- **Deterministic Core (`.NET 10` Modular Monolith + Managed Multi-AZ `PostgreSQL 16` + `RabbitMQ` + `Redis 7`):** Single authoritative writer for omnichannel threading, Ticket Finite State Machine (FSM), optimistic `ETag` collision locks, pause-aware IANA business-hours SLA clocks (`NodaTime`), transactional outbox, and idempotent outbound channel dispatch (Email/SES, Live Web Chat, WhatsApp, Zalo, Slack).
- **Zero-Credential AI Plane (`Python FastAPI` + `ONNX` + `Qdrant`):** Holds **zero database write permissions, zero SMTP/WhatsApp send tokens, and zero payment/refund keys**. Consumes DLP-scrubbed events from RabbitMQ, skips frontier LLMs on `>=55%` of routine intents via a `12 ms` local CPU ONNX classifier, pre-filters Qdrant by `(tenant_id AND visibility = 'PUBLIC')`, and emits strictly typed JSON `DraftProposal` objects gated by `.NET` deterministic policy and human-in-the-loop (HITL) review.

### Target Scale, Team & FinOps Envelope

| Dimension | Target Envelope |
| --- | --- |
| **Multi-Tenant Load** | `450` mid-market B2B tenants · `18,000` support agents · `~1.8M` tickets/mo (`~9M` messages/mo) |
| **Burst Reality** | `~0.7` steady tickets/sec (`~3.5` msgs/sec), absorbing **`40,000` tickets/hr** (`11.1+` tickets/sec, `50x` spike) single-tenant outage storms |
| **Team Footprint** | **6 engineers** (`2-person` on-call rotation; `0` dedicated 24/7 SRE org) |
| **Platform + AI Budget** | **`~$1,400–$2,400/mo`** total infrastructure + AI COGS (`<= $0.0013` / ticket, preserving `>80%` SaaS gross margin) |
| **Reliability & Recovery** | `99.95%` Core API SLO (`21.6 min`/30d budget) · `RPO <= 5 min` · `RTO <= 20 min` |

---

## 2. Five Production Failures — and the Deterministic Controls That Eliminate Them

| Production Failure | What Happens in a Naive Helpdesk | ResolveDesk Core Control | Verification Gate |
| --- | --- | --- | --- |
| **Email loop storms & duplicate retries** | One broken customer out-of-office bot spawns `10,000` tickets in 4 minutes; 36h webhook retries miss a 24h Redis TTL and duplicate tickets. | Edge RFC 3834 `Auto-Submitted` + self-domain + `>10 msgs/min/sender` loop-breaker; narrow unpartitioned `inbound_message_dedupe` PK `(tenant_id, channel, external_message_id)` + RFC 5322 `References` threading in one ACID TX. | `TST-01` |
| **VIP agent double-reply collisions** | Two agents reply simultaneously with conflicting refund promises (`$40` credit vs. `$180` refund), or hard UI locks orphan VIP tickets when a tab crashes. | 30s-TTL Redis soft presence over SignalR (`typing`/`viewing`) paired with Postgres optimistic locking (`If-Match: W/"v12"` → `WHERE version = $expected`, returning `HTTP 409 Conflict` with live message diff). | `TST-02` |
| **Contractual SLA clock drift** | Wall-clock `created_at + 4h` ignores IANA timezones, DST spring-forward/fall-back, tenant holidays, and `PENDING_CUSTOMER` waits, triggering SLA fee credits. | Immutable `sla_policy_snapshot` pinned at ticket open; `NodaTime` IANA calendar math; exact integer `remaining_business_seconds` frozen on `PENDING_CUSTOMER`; partial-index `FOR UPDATE SKIP LOCKED` sweeper (`<=30s` escalation). | `TST-03` |
| **Cross-tenant leaks, internal whisper leaks & OWASP ASI01** | Pooled PgBouncer sessions leak Tenant A rows to Tenant B; post-filtered RAG exposes `visibility = 'INTERNAL'` agent notes; hostile emails trick LLMs into issuing refunds. | Non-owner `NOBYPASSRLS` role + `FORCE ROW LEVEL SECURITY` + transaction-local `SET LOCAL app.tenant_id`; mandatory Qdrant pre-filter `(tenant_id AND visibility = 'PUBLIC')`; in-memory DLP scrubber; zero-credential Python AI plane + mandatory HITL on monetary actions. | `TST-05` |
| **40k/hr noisy-neighbor storms & OLTP BI locks** | One merchant's Black Friday checkout outage starves 449 sibling tenants; 90-day executive CSAT exports lock live PostgreSQL tables. | RabbitMQ priority bulkheads (`support.vip` / `support.standard` / `support.bulk`) + `<=20%` per-tenant AI worker semaphore + P2 CSV export shedding (`503 + Retry-After`) + `Debezium WAL CDC → Apache Iceberg` OLAP isolation. | `TST-06` |

---

## 3. Six-Plane Architecture Overview

```mermaid
flowchart LR
  subgraph Edge["1–2. Channels, Edge & Stateless DLP"]
    CH["Email (SES) · Live Chat (SignalR)<br/>WhatsApp / Zalo · Slack · Agent Desk"]
    GW["API Gateway + HMAC/DKIM<br/>RFC 3834 Loop-Breaker + In-Memory DLP"]
  end

  subgraph Core["3. Deterministic Core (.NET 10 Monolith)"]
    API["Ticket FSM · ETag Lock<br/>NodaTime SLA · Policy & HITL Gate"]
    PG[("PostgreSQL 16 (Multi-AZ)<br/>FORCE RLS · Dedupe PK · Outbox")]
    RD[("Redis 7<br/>30s Presence + Rate Windows")]
  end

  subgraph Async["5. Fair-Share Async & Dispatch"]
    MQ["RabbitMQ Priority Lanes<br/>support.vip | support.standard | support.bulk"]
    DISP["Idempotent Outbound Dispatch<br/>+ Indexed SLA Sweeper"]
  end

  subgraph AI["4. Zero-Credential AI Plane (Python FastAPI)"]
    CLS["12ms ONNX Triage<br/>(>=55% Frontier Skip · <=20% Cap)"]
    RAG["Hybrid BM25 + Pre-Filtered Qdrant<br/>(tenant_id AND visibility='PUBLIC')"]
    LLM["Prefix-Cached Frontier LLM<br/>(DraftProposal JSON Only)"]
  end

  subgraph Data["6. OLAP CDC & Regional Scale"]
    CDC["Debezium WAL CDC → Apache Iceberg BI<br/>(0 BI Queries on OLTP Primary)"]
  end

  CH --> GW --> API
  API --> PG
  API --> RD
  PG -- "Transactional Outbox" --> MQ
  PG -- "WAL Stream" --> CDC
  MQ --> DISP --> CH
  MQ --> CLS --> RAG --> LLM
  LLM -- "Typed DraftProposal Event" --> API
```

### Plane Ownership & Strict Boundaries

| Plane | Planned Module / Runtime | Owns | Must Never Do |
| --- | --- | --- | --- |
| **1. Channels & Workspace** | React Agent Desk + Customer Portal + Channel Connectors | Untrusted customer ingress, OIDC/JWT agent auth, SignalR live presence UI, customer portal reads. | Expose `visibility = 'INTERNAL'` whispers in customer DTOs or bypass ETag headers. |
| **2. Edge & Stateless DLP** | `edge/gateway` + `edge/dlp-proxy` | Constant-time HMAC/DKIM verification, RFC 3834 + `>10/min` sender loop-breaker, per-tenant token buckets, in-memory PAN/JWT scrubbing, pre-signed S3 attachment quarantine. | Persist raw PAN/CVV or unverified binaries to app RAM/disk; connect directly to Postgres or LLM APIs. |
| **3. Deterministic Core** | `src/ResolveDesk.{Ingestion,Tickets,Sla,Routing}` (`.NET 10`) | Ticket FSM, RFC 5322 threading, durable `inbound_message_dedupe` PK, ETag locks, `NodaTime` SLA clocks, visibility split, Transactional Outbox, deterministic HITL policy gate. | Import LLM SDKs (blocked via `NetArchTest`); call SMTP/WhatsApp HTTP APIs inside an open Postgres transaction. |
| **4. Zero-Credential AI Plane** | `services/ai-copilot` (`Python FastAPI`) | `12 ms` ONNX DistilBERT classification, pre-filtered hybrid BM25 + Qdrant RRF retrieval, prefix-cached drafting, citation verification, `<=20%` per-tenant semaphore. | Hold SMTP, WhatsApp, Slack, Stripe/refund keys, or Postgres write credentials; retrieve `visibility = 'INTERNAL'` chunks for customer replies. |
| **5. Fair-Share Async & Dispatch** | `src/ResolveDesk.Dispatch` + `RabbitMQ` | Priority queues (`support.vip` / `standard` / `bulk`), alerted DLQ quarantine, idempotent `outbound_deliveries` dispatch (incl. WhatsApp/Zalo 24h template rule), P2 export load-shedding. | Share one unbounded flat queue across VIP and bulk traffic; silently drop poison-pill `4xx` payloads. |
| **6. Storage, CDC BI & Cells** | `infra/postgres` + `Debezium` + `edge/cell-dir` | Managed Multi-AZ PG16 (`FORCE RLS` + 3 PgBouncer pools), monthly `ticket_messages` partitions, Debezium WAL CDC → Iceberg BI, zero-PII Global Directory with monotonic `routing_epoch`. | Execute BI/CSAT aggregations on OLTP primary; run active-active US⇄EU Postgres or rely on DNS TTLs for cutover fencing. |

---

## 4. Three-Option Architecture & 3-Year TCO Comparison

| Architecture Option | Monthly Infra / License | 3-Year Total TCO (Incl. Ops) | Fits 6-Eng Team? | Primary Trade-Off |
| --- | --- | --- | --- | --- |
| **Option A (Selected):** `.NET 10` Modular Monolith + PG16 + RabbitMQ + Python AI | `~$1,400–$2,400/mo` | `~$68k` infra + existing 6 eng | **Yes** (`2` on-call, `1` Innovation Token) | Shared deploy artifact across core modules; revisit cell split at `>250` burst RPS or `>65%` PG CPU |
| **Option B (Rejected):** 12 Microservices + EKS Kubernetes + Kafka + 3 SREs | `~$6,800–$9,500/mo` | `~$280k` infra + `~$900k` (`3` extra SREs) | **No** (`4+` Innovation Tokens) | Distributed tracing/rebalance toil stalls product delivery with `0` throughput gain |
| **Option C (Rejected):** Buy White-Label SaaS Helpdesk (`18,000` seats) | `$90,000–$180,000/mo` | `$3.2M–$6.5M` | Low ops / severe lock-in | Destroys SaaS gross margin and blocks custom bounded-autonomy AI + `FORCE RLS` |

---

## 5. Key Architectural Decisions (`ADR-01` – `ADR-08`)

| ADR | Decision | Rejected Alternative(s) | Numeric Revisit Trigger |
| --- | --- | --- | --- |
| **ADR-01** | `.NET 10` Modular Monolith (`NetArchTest`-enforced) + isolated Python AI worker via Outbox → RabbitMQ | 12 K8s microservices; white-label SaaS; single Python monolith | Sustained primary PG CPU `> 65%` or peak burst `> 250 RPS` |
| **ADR-02** | Optimistic version locking (`ETag` / `If-Match` → `HTTP 409` diff) + 30s Redis soft presence over SignalR | Hard pessimistic UI/row checkout locks; Last-Write-Wins | Enterprise demand for multi-agent CRDT co-authoring on one reply |
| **ADR-03** | Narrow unpartitioned Postgres `inbound_message_dedupe` PK + Edge RFC 3834 loop-breaker + RabbitMQ priority lanes | 24h Redis TTL dedupe; partitioned `UNIQUE(..., created_at)`; Day-1 Kafka | Sustained throughput `> 5,000 events/sec` or `> 10` independent stream consumers |
| **ADR-04** | Pause-aware `NodaTime` IANA SLA engine with immutable `sla_policy_snapshot` + partial-index `SKIP LOCKED` sweeper | External Temporal cluster for SLA timers; dynamic on-read SLA recomputation | Active open tickets `> 5M` or sweeper CPU `> 10%` |
| **ADR-05** | Cascaded AI ladder: Rules → `12 ms` CPU ONNX (`>=55%` skip) → Hybrid BM25+Qdrant RRF → Prefix-cached frontier LLM (`<300 ms` circuit breaker) | Frontier LLM on every message (`15x` cost); dense-only vector search (misses exact error codes) | Monthly variable LLM API spend `> $3,500/mo` → fine-tune quantized 8B–14B SLM |
| **ADR-06** | PG16 `FORCE RLS` + `SET LOCAL app.tenant_id` (`NOBYPASSRLS`) + `visibility='INTERNAL'` wall + pre-filtered Qdrant + in-memory DLP + zero-credential AI | App `.Where()` discipline alone; session-scoped `SET` behind PgBouncer; RAG post-filtering; prompt-only safety | High volume of raw payment-card screenshots → isolated PCI Ingress VPC |
| **ADR-07** | 3 PgBouncer pools (`Core OLTP 2s`, `AI RO 5s / 25%`, `SLA Sweeper 30s / 4 conns`) + Debezium WAL CDC → Iceberg + monthly `ticket_messages` partitions | Direct BI queries on OLTP primary; dual-writes from C# controllers | Full-text admin search `> 30%` primary CPU → dedicated read replica |
| **ADR-08** | Geo-pinned single-writer regional cells (`us-east-1`, `eu-central-1` + intra-EU DR `eu-west-1`) + zero-PII Global Directory + monotonic `routing_epoch` cutover | Active-active US⇄EU Postgres (GDPR violation + split-brain); global horizontal sharding | Whale tenant `> 15%` cell load → dedicated siloed DB cell |

---

## 6. Falsifiable Non-Functional Requirements & Verification Gates

| NFR | Target Metric | Verification Test |
| --- | --- | --- |
| **NFR-01** | Webhook/Email ACK `p99 <= 250 ms` at `200 RPS` burst · `0` duplicate tickets · loop-breaker trips at `>10 msgs/min/sender` | `TST-01` (20-thread duplicate race + RFC 3834 storm) |
| **NFR-02** | Queue cursor read `p95 <= 120 ms` · Reply commit `p99 <= 300 ms` · `100%` `HTTP 409` on stale ETag | `TST-02` (concurrent agent double-reply collision) |
| **NFR-03** | `0.00%` calendar/DST calculation error · Escalation emitted `<= 30 s` after `next_breach_at` | `TST-03` (1,000 FsCheck DST/holiday lifecycles) |
| **NFR-04** | ONNX classify `p95 <= 25 ms` (`>=55%` skip) · Draft `p95 <= 3.5 s` · Hybrid Recall@10 `>= 0.90` · AI COGS `<= $0.0013/ticket` | `TST-04` (100-case golden eval + `<300 ms` LLM circuit breaker) |
| **NFR-05** | `0` cross-tenant rows under PgBouncer · `0` internal notes in customer RAG · `0` raw PAN/JWT in prompts · `0` ASI01 autonomous writes | `TST-05` (pooled RLS suite + 50-case OWASP ASI01/06 red-team) |
| **NFR-06** | `40k/hr` single-tenant storm adds `<= 15 ms` p95 to 449 sibling tenants · `0` BI queries on OLTP primary | `TST-06` (synthetic 40k/hr burst + Iceberg CDC check) |
| **NFR-07** | `99.95%` Core API SLO · `RPO <= 5 min` · `RTO <= 20 min` · DDL `lock_timeout <= 2 s` · Change Failure Rate `<= 5%` | `TST-07` (25-scenario Holdout Oracle + Stryker `>=82%` + timed PITR) |
| **NFR-08** | `100%` EU PII/embeddings/logs/backups pinned in `eu-central-1`/`eu-west-1` · `<= 30 s` cohort write freeze · `0` split-brain writes | `TST-08` (SHA-256 parity + stale-DNS `routing_epoch` fence test) |

---

## 7. Explicit Non-Goals (Day 1)

1. **No custom SIP/WebRTC voice PBX stack in v1:** Integrate Twilio/Aircall webhooks as external call-log tickets instead.
2. **No fully autonomous unreviewed monetary or account mutations:** Refunds, credits, and cancellations above Tier-0 FAQ deflection always require deterministic `.NET` policy checks and human agent approval.
3. **No active-active cross-region PostgreSQL or Day-1 Kubernetes/Kafka sprawl:** Scale 10x and satisfy EU GDPR residency via geo-pinned single-writer cells fenced by monotonic `routing_epoch`.

---

## 8. Planned Repository Layout

```text
resolve-desk/
├── README.md                        # System thesis, 6-plane topology, TCO, ADRs & NFR summary
├── AGENTS.md                        # <150-line SDD constitution, pre-code gate, forbidden zones & verify loop
├── docs/
│   └── use-cases.md                 # UC-01..UC-08, worked walkthroughs, degradation matrix & full traceability
├── src/                             # [Planned] .NET 10 Modular Monolith (Ingestion, Tickets, Sla, Routing, Dispatch)
├── services/
│   └── ai-copilot/                  # [Planned] Zero-credential Python FastAPI + ONNX + Pre-filtered Qdrant worker
├── infra/                           # [Planned] PG16 FORCE RLS DDL, PgBouncer 3-pool config, RabbitMQ & Debezium CDC
└── tests/
    └── invariants/                  # [Planned] Locked TST-01..TST-08 suites (Testcontainers, FsCheck, ASI01 red-team)
```

---

## 9. Documentation

- **[`AGENTS.md`](AGENTS.md)** — Engineering constitution for humans and AI coding agents: 4-question pre-code gate, hard `.NET`/Python/Postgres boundaries, `T0`/`T1`/`T2` autonomy tiers, locked invariant zone, and target verification commands.
- **[`docs/use-cases.md`](docs/use-cases.md)** — Complete specification of all 8 end-to-end use cases (`UC-01`–`UC-08`) with concrete production walkthroughs, Ticket FSM & AI Proposal lifecycles, capability roadmap (`CAP-01`–`CAP-10`), dependency failure degradation matrix, and the full `REQ → UC → CON → CHR → NFR → ADR → TST` traceability matrix.
