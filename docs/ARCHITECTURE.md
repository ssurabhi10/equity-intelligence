# Architecture — Equity Intelligence

Status: Draft v0.1 (pre-implementation, awaiting approval)
Date: 2026-12-26
Companion ADR: docs/DECISIONS/ADR-001-modular-monolith.md

---

## 1. Architectural Style

**Modular monolith.** One deployable API process (NestJS), one web frontend
(Next.js), one PostgreSQL database. Internal module boundaries are enforced
mechanically (module dependency rules + lint), so modules can later be extracted
into services if the product ever justifies it. Rationale and rejected
alternatives: see ADR-001.

**Hybrid AI** is a first-class architectural concern, not a feature: the system
is split into a *deterministic plane* (all numbers) and a *reasoning plane*
(LLM), with a strict evidence contract between them (see AI_ARCHITECTURE).

---

## 2. Repository Layout (pnpm + Turborepo)

```
equity-intelligence/
├── apps/
│   ├── web/                      # Next.js (App Router) — UI only, no business logic
│   └── api/                      # NestJS — the modular monolith
├── packages/
│   ├── domain/                   # Pure domain model: entities, value objects, invariants
│   ├── analytics/                # Pure deterministic metrics: returns, XIRR, volatility,
│   │                             #   drawdown, beta, corporate-action adjustment math
│   ├── exchange-provider/        # ExchangeProvider interface + types
│   ├── exchange-nse/             # NSE implementation (MCP clients for bhavcopy + cmmkt)
│   ├── ingestion/                # IngestionProvider interface, canonical import model
│   ├── ingestion-broker-csv/     # CSV/XLSX adapters (generic + per-broker)
│   ├── ai/                       # LLM client, evidence contract, prompt/output validation
│   ├── db/                       # Drizzle/Prisma schema + migrations + repositories
│   └── config/                   # Shared tsconfig, eslint, env schema (zod-validated)
├── docs/
└── turbo.json, pnpm-workspace.yaml
```

Dependency direction (enforced by eslint boundaries + Turborepo graph):

```
apps/* → packages/* (never app→app)
exchange-nse → exchange-provider (interface), never the reverse
analytics, domain → (nothing; zero runtime deps beyond stdlib/date lib)
api modules → domain, analytics, db, exchange-provider (interface only)
ai module → analytics outputs (evidence), never raw price math
```

The API **never imports `exchange-nse` directly at call sites** — it receives
an `ExchangeProvider` via NestJS DI. This keeps the swap seam real, not
aspirational.

---

## 3. API Internal Modules (NestJS)

| Module | Responsibility | Depends on |
|---|---|---|
| `IdentityModule` | Single-user auth (session), future multi-user seam | db |
| `IngestionModule` | Upload, parse, validate, normalize broker files; ingestion jobs | ingestion, domain, db |
| `PortfolioModule` | Holdings derivation, cost basis, P&L, valuations | domain, analytics, db, MarketDataModule |
| `MarketDataModule` | Price/index/CA reads via ExchangeProvider; local persistence; freshness tracking | exchange-provider (iface), db |
| `CorporateActionsModule` | CA ingestion, adjustment engine, audit trail | domain, analytics, db |
| `ResearchModule` | Instrument search/detail, comparisons | MarketDataModule |
| `ScreeningModule` | Deterministic screens over persisted metrics | analytics, db |
| `AiModule` | Research assistant: orchestrates evidence → LLM → validated answer | ai, analytics, MarketDataModule, PortfolioModule |
| `HealthModule` | Liveness, upstream status, cache freshness | — |

Rules:
- Modules communicate through exported services with explicit contracts;
  no cross-module database table access (each table has exactly one owning
  module; others go through the owner's service).
- Background work (MCP sync, ingestion processing) runs as NestJS
  `Schedule`/queue consumers **in the same process** for the MVP.

---

## 4. ExchangeProvider Abstraction

```ts
// packages/exchange-provider — interface only, no NSE types leak out
interface ExchangeProvider {
  readonly exchange: 'NSE' | string;
  getInstrumentMeta(symbol: string): Promise<InstrumentMeta | NotFound>;
  searchInstruments(query: string): Promise<InstrumentRef[]>;
  getDailyBars(symbol: string, range: DateRange): Promise<PriceBar[]>;      // UNADJUSTED, explicit
  getCorporateActions(symbol: string, range: DateRange): Promise<CorporateAction[]>;
  getQuote(symbol: string): Promise<Quote>;                                  // live or last-close, with asOf
  getBulkQuotes(symbols: string[]): Promise<BulkQuoteResult>;                // per-symbol errors allowed
  getIndexHistory(index: IndexRef, range: DateRange): Promise<IndexBar[]>;
  getIndexValuation(index: IndexRef, opts): Promise<IndexValuation>;
  getMarketBreadth(date: ISODate): Promise<MarketBreadth>;
  getStatus(): Promise<ProviderStatus>;                                      // freshness, coverage window
}
```

Design rules:

1. **Canonical types only.** `PriceBar`, `CorporateAction`, `Quote` are defined
   in `packages/domain`. NSE MCP response shapes are mapped at the edge in
   `exchange-nse`; NSE field names (`ltp`, `perChange`, `prevClose`) never
   cross the boundary.
2. **Unadjusted by default, adjustment is a separate concern.** The provider
   returns raw bhavcopy prices. Adjusted series are computed by
   `CorporateActionsModule` + `analytics` from raw prices + CA events, so the
   method is explicit, testable, and exchange-agnostic. (Verified: upstream
   prices are unadjusted; `get_stock_vs_index` adjusts internally — we treat
   such pre-cooked outputs as *evidence inputs*, not as our adjustment engine.)
3. **Provenance envelope.** Every provider result is wrapped:
   `{ data, source: 'nse-bhavcopy'|'nse-cmmkt', sourceAsOf, fetchedAt, cacheHit }`.
4. **Two MCP clients behind one provider.** `exchange-nse` contains
   `BhavcopyMcpClient` (historical/EOD) and `CmmktMcpClient` (live),
   unified behind `NseExchangeProvider`. Callers see one provider.
5. **Failure semantics.** Provider errors are typed
   (`NotFound | StaleData | UpstreamUnavailable | RateLimited`), never raw
   exceptions. `MarketDataModule` decides degradation policy.

---

## 5. Data Flow

### 5.1 Market data (pull-through persistence)

```
UI request → API module → MarketDataModule
   ├─ local Postgres hit (fresh enough for the use case)? → serve, tagged with asOf
   └─ miss/stale → ExchangeProvider (NSE MCP)
        → persist raw payload + provenance (append-only raw_ingest_log)
        → normalize into typed tables (price_bars, corporate_actions, …)
        → serve with provenance
```

Rationale: (a) the upstream 5-year window **rolls** — persisting what we fetch
lets local history grow beyond it; (b) resilience against MCP outages;
(c) screening needs bulk local data; (d) auditability.

**Freshness tiers** (per use case, configured centrally):
- Live quote tile: cmmkt (1-min refresh) — display `nseTimestamp` always.
- Portfolio EOD valuation: latest bhavcopy close, must state the trading date.
- Screening: last synced EOD snapshot (nightly job + on-demand button).

### 5.2 Portfolio ingestion

```
Upload → IngestionModule: validate (type/size/content) → parse (adapter)
  → normalize to CanonicalTransaction → dedupe (content hash)
  → persist → HoldingsDerivation (apply CAs) → valuation snapshot
```
Details: PORTFOLIO_INGESTION.

### 5.3 AI request

```
Question → AiModule: plan (LLM) → evidence requests → analytics/MarketData
  → EvidenceSet (numbered, immutable) → LLM with contract → output validator
  (every number must reference an evidence ID) → answer + citations + disclaimer
```
Details: AI_ARCHITECTURE.

---

## 6. Web Application (Next.js)

- App Router, React Server Components for read-heavy pages, client components
  for interactive charts/screeners.
- Talks **only** to the NestJS API (typed client generated from API DTOs or
  shared zod schemas). No MCP or DB access from the web app. Ever.
- Charting: lightweight-charts or uPlot (decision deferred to build phase).
- Every page with numbers renders an `AsOf` badge component fed by provenance.

---

## 7. Database

PostgreSQL 16, single database, schema-per-bounded-context naming convention
(see DATABASE_DESIGN). TimescaleDB is **rejected for MVP** (plain partitioned
tables suffice at this scale: ~7k symbols × ~1.2k days ≈ 8.5M rows).

## 8. Caching & Redis (justification gate)

Redis is **not** in the MVP baseline. Candidate justifications, each requiring
its own mini-ADR when introduced:
- MCP response caching with short TTLs to respect upstream rate limits (only if
  observed rate limiting in practice — none observed yet).
- BullMQ job queue if scheduled sync outgrows in-process schedulers.
Postgres `raw_ingest_log` + typed tables already act as the durable cache.

## 9. Deployment (MVP)

- Single VPS or local machine: `docker compose` with `api`, `web`, `postgres`.
- Scheduled jobs in-process (node-cron via NestJS Schedule): nightly EOD sync
  of held + watchlisted symbols; CA refresh; index snapshot sync.
- No Kubernetes, no service mesh, no CDN (single user).

## 10. Observability

- Structured JSON logs (pino), no PII/portfolio values in logs (see SECURITY).
- Metrics: provider call counts/latency/failures, sync lag (latest persisted
  trading date vs latest available), ingestion success rate.
- Health endpoint exposes provider status from `getStatus()`.

## 11. Test Strategy (architectural commitments)

- `packages/analytics`: 100% pure functions; unit + property tests
  (corporate-action round-trip: split then reverse-check quantities).
- `exchange-nse`: contract tests against synthetic MCP fixtures (no recorded
  market data in git; no live MCP dependency in CI).
- Provider-mocked integration tests for modules.
- AI: golden-question eval set run on demand (not in CI initially).

## 12. Risky Assumptions / Open Decisions

| # | Item | Status |
|---|---|---|
| 1 | MCP transport specifics (streamable HTTP? auth? rate limits?) — endpoints given, not yet probed at protocol level | **Open — verify before P1 build** |
| 2 | ORM choice: Drizzle vs Prisma | Deferred to P1 kickoff (lean Drizzle for typed SQL control) |
| 3 | Redis introduction | Deferred, justification gate (§8) |
| 4 | In-process scheduler vs external worker | In-process for MVP; revisit if sync jobs > 5 min |
| 5 | Upstream `deliveryQty` observed as 0 in sampled rows — delivery data unusable? | **Open — verify**; affects any delivery-based screens |
| 6 | XIRR vs TWR canonical method | Open (see PRODUCT_REQUIREMENTS §8) |
