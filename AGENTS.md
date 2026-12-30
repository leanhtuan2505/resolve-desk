# AGENTS.md — ResolveDesk Core Engineering Constitution

> Keep this root constitution **strictly under 150 lines**. It is the mandatory gate for every human engineer and AI coding agent working in `resolve-desk`.

## 1. Source of Truth (Read Before Editing)

| Question | File |
| --- | --- |
| System thesis, 6 planes, TCO, `ADR-01`–`ADR-08`, `NFR-01`–`NFR-08` | [`README.md`](README.md) |
| `UC-01`–`UC-08`, `CAP-01`–`CAP-10`, lifecycles, degradation & traceability | [`docs/use-cases.md`](docs/use-cases.md) |

---

## 2. Four-Question Pre-Code Gate

Answer all four in your plan before writing code. If any question has no answer — or hits a `CAP-10` non-goal — stop.

1. **Capability & Use Case:** Which `CAP-01`–`CAP-09` and `UC-01`–`UC-08` does this serve? (`CAP-10` non-goals — native SIP/WebRTC PBX, autonomous unreviewed refunds, active-active US⇄EU Postgres — are refused.)
2. **Plane & Boundary:** Which of the 6 planes does this touch? Cross-plane changes require explicit contract tests on both sides.
3. **Invariant & Test:** Which `ADR-01`–`ADR-08` / `NFR-01`–`NFR-08` does this protect, and which `TST-01`–`TST-08` test fails if it breaks?
4. **Slice & Autonomy Tier:** Is the PR a `<= 400 LoC` vertical slice, and is it `T0`, `T1`, or `T2`?

---

## 3. Non-Negotiable Architecture Boundaries & Forbidden Zones

### Deterministic Core (`.NET 10` — `src/ResolveDesk.*`)
- **Owns:** Ticket FSM, RFC 5322 threading, `inbound_message_dedupe` PK, `ETag` (`If-Match` → `HTTP 409`) optimistic locks, `NodaTime` pause-aware SLA clocks, `PUBLIC`/`INTERNAL` visibility partitioning, Transactional Outbox, deterministic HITL policy gate, and idempotent `outbound_deliveries` dispatch.
- **FORBIDDEN:** Never import LLM SDKs inside `.NET` Core (enforced by `NetArchTest`).
- **FORBIDDEN:** Never call external HTTP APIs (SES, WhatsApp, Zalo, Slack, Stripe, LLMs) inside an open PostgreSQL transaction.
- **FORBIDDEN:** Never compute SLAs with wall-clock `created_at + 4h` or mutable tenant tables — always use the ticket's immutable `sla_policy_snapshot`, `NodaTime` IANA calendars, and integer `remaining_business_seconds`.

### Zero-Credential AI Plane (`Python FastAPI` — `services/ai-copilot/`)
- **Owns:** `12 ms` CPU ONNX triage (`>=55%` frontier skip), pre-filtered hybrid BM25 + Qdrant RRF retrieval, prefix-cached drafting, citation verification, and `<= 20%` per-tenant worker semaphore.
- **FORBIDDEN:** Never grant `services/ai-copilot` PostgreSQL write permissions, SMTP/WhatsApp/Slack send tokens, or payment/refund keys. It emits typed `DraftProposal` JSON only.
- **FORBIDDEN:** Never post-filter RAG results in Python or retrieve `visibility = 'INTERNAL'` chunks for customer replies — Qdrant must enforce `must: [tenant_id = $t, visibility = 'PUBLIC']` **before** scoring.
- **FORBIDDEN:** Never place dynamic timestamps or per-ticket metadata before the static Line-1 system prompt prefix, and never send unscrubbed PAN/email/JWT bytes to LLMs or OTel logs.

### PostgreSQL 16, Multi-Tenancy & Migrations (`infra/postgres/`)
- **FORBIDDEN:** Never execute a query outside `TenantUnitOfWork` (`SET LOCAL app.tenant_id = $1` under non-owner `NOBYPASSRLS` role + `FORCE ROW LEVEL SECURITY`). Never use session-scoped `SET app.tenant_id` behind PgBouncer.
- **FORBIDDEN:** Never deduplicate webhooks with Redis TTLs alone or a partitioned `UNIQUE(..., created_at)` key — claim `PRIMARY KEY (tenant_id, channel, external_message_id)` in unpartitioned `support.inbound_message_dedupe` inside the ingestion ACID transaction.
- **FORBIDDEN:** Never run analytical/BI/CSAT aggregations on OLTP primary Postgres (serve via Debezium WAL CDC → Iceberg).
- **FORBIDDEN:** Never ship table-locking DDL — every migration must be Expand-Contract (`N-1` pod compatible), set `SET lock_timeout = '2s'`, and use `CREATE INDEX CONCURRENTLY`.

---

## 4. Zoned Autonomy (`T0` / `T1` / `T2`) & Locked Invariant Zone

- **PR Discipline:** Keep changes `<= 400 LoC` vertical slices. Write Red-First failing invariant tests before implementing fixes.
- **Anti-Drift Rule:** Any change to routes, state transitions, schemas, or shipped readiness (`R1 → R2 → R3`) must update `README.md` and `docs/use-cases.md` in the same PR. Never claim a readiness level or metric without a runnable test proving it.
- **Autonomy Tiers:**
  - `T0` — Docs, copy, non-behavioral DTO/formatting updates.
  - `T1` — Standard vertical feature/bug slices verified in isolated worktrees against the fast verify loop.
  - `T2` (**Principal Architect review mandatory**) — Anything touching RLS, PgBouncer pools, `ETag`/FSM locks, `NodaTime` SLA math, DLP/Qdrant ACLs, DDL migrations, or locked invariants.

### Locked Invariant Zone (`T2` — Agents Must Never Weaken, Skip, or Delete)
- `tests/ResolveDesk.ArchTests/` — `NetArchTest` module boundaries & zero-LLM-in-`.NET` rule (`ADR-01`)
- `tests/invariants/CollisionAndDedupeTests.cs` — 20-thread dedupe, RFC 3834 loop-breaker & `HTTP 409` ETag lock (`TST-01`, `TST-02`)
- `tests/invariants/SlaDstPropertyTests.cs` — 1,000 FsCheck DST/holiday pause-resume lifecycles (`TST-03`)
- `tests/invariants/RlsPoolIsolationTests.cs` — 0 cross-tenant rows under pooled PgBouncer (`TST-05`)
- `services/ai-copilot/tests/test_dlp_and_rag_acl.py` & `test_asi01_redteam.py` — DLP, `PUBLIC`-only RAG & 50-case ASI01 block (`TST-04`, `TST-05`)

---

## 5. Verification Loop (Target Commands Once Code Is Scaffolded)

> **Current Repo Stage (`R1`):** Specification & docs only; no `src/` or `services/` code is committed yet. As each module lands, wire and run these exact gates before opening a PR:

```bash
# Fast local agent feedback loop (target: < 35s)
dotnet test tests/ResolveDesk.UnitTests tests/ResolveDesk.ArchTests --verbosity minimal
dotnet test tests/ResolveDesk.IntegrationTests --filter "Category=RLS|Collision|SLA|LoopBreaker"
pytest services/ai-copilot/tests/test_dlp_and_rag_acl.py services/ai-copilot/tests/test_asi01_redteam.py -q

# CI T2 gates (Mutation >= 82% on Domain/SLA/FSM + 25 private Holdout Scenarios)
dotnet stryker --project src/ResolveDesk.Domain/ResolveDesk.Domain.csproj --threshold-break 82
./scripts/ci/run-holdout-scenarios.sh --twin ses-whatsapp-digital-twin --scenarios 25
```
