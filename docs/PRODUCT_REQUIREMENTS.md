# Product Requirements — Equity Intelligence

Status: Draft v0.1 (pre-implementation, awaiting architecture approval)
Date: 2026-12-26
Author: Principal Engineer (with product owner)

---

## 1. Vision

Equity Intelligence is a **personal stock research and portfolio analysis platform**
for NSE-listed equities. It combines a **deterministic analytics engine** (all
numbers are computed by tested code, never by an LLM) with an **LLM reasoning
layer** (explanations, research narratives, evidence-linked insights).

Two goals, in order:

1. **Personal use** — a tool the owner actually uses to track and research an
   Indian equity portfolio.
2. **Staff Engineer portfolio** — demonstrates principled architecture: provider
   abstractions, data provenance, corporate-action correctness, and a disciplined
   hybrid-AI design.

Long-term possibility: commercial product. Explicitly **not** a goal for the MVP,
but decisions that would make commercialization impossible (e.g. hardcoding a
single user's data model, ignoring multi-tenancy seams entirely) should be
documented when taken.

---

## 2. Users & Personas

| Persona | Description | Priority |
|---|---|---|
| Owner-analyst | Single user; Indian retail investor; imports holdings via broker CSV/Excel exports; researches NSE stocks | P0 |
| Future: guest/demo viewer | Read-only demo mode for portfolio showcasing (public demo of the *project*, not the owner's data) | P3 |
| Future: multi-user SaaS tenant | Out of scope for MVP; noted as a seam only | Out |

---

## 3. Scope

### 3.1 In scope (MVP → v1)

- **Portfolio management**
  - CSV/Excel import of holdings and transactions (provider-independent
    ingestion interface; adapters for at least generic CSV + one real broker
    format).
  - Derived holdings, positions, average cost, realized/unrealized P&L.
  - Corporate-action-aware cost basis (splits, bonuses) and explicit dividend
    tracking.
  - Portfolio valuation with as-of dates and freshness indicators.
- **Stock research**
  - Instrument lookup for ~7,000+ NSE symbols.
  - Historical OHLCV (verified: 5-year window, see DATA_SOURCE_ASSESSMENT).
  - Price performance, volatility, moving averages, 52-week range, volume
    analytics, stock-vs-index comparison (beta, correlation).
  - Corporate action timeline per instrument.
  - Index context: index history, valuations (P/E, P/B, dividend yield),
    sector rotation via index movers.
- **Screening**
  - Deterministic screening over the metrics we can compute from available data
    (price/volume/volatility/returns/drawdown based screens).
  - Saved screens and re-runs.
- **AI research assistant**
  - Natural-language questions answered with LLM reasoning over
    **deterministically computed** evidence.
  - Every numeric claim carries: value, as-of date, data source, computation ID.
  - Explicit "insufficient data" behavior instead of guessing.
- **Market context**
  - Live/near-live quotes during NSE hours (1-minute refresh source).
  - Market breadth, top movers, market wrap data.

### 3.2 Out of scope (explicit non-goals for MVP)

- BSE or any non-NSE exchange (ExchangeProvider abstraction exists; only NSE is
  implemented).
- Automated trading, broker execution, order placement of any kind.
- Real-money portfolio sync via broker APIs (assumed unavailable; file import
  only).
- Options/futures analytics, intraday charting below daily granularity (source
  provides daily bars only).
- Company fundamentals (balance sheet, P&L) — **not available from current data
  sources**; flagged as a gap.
- Multi-user accounts, sharing, billing, SaaS features.
- Mobile app.
- Investment advice. All output is educational/research-only with SEBI-compliant
  disclaimers.

---

## 4. Functional Requirements (numbered, testable)

### Portfolio
- FR-P1: Import a CSV/XLSX of transactions; system parses, validates, normalizes
  into the canonical transaction model, and reports row-level errors without
  silently dropping data.
- FR-P2: Import is idempotent — re-importing the same file does not duplicate
  transactions (content-hash dedup).
- FR-P3: Derive holdings per instrument: quantity, average cost, invested value.
- FR-P4: Apply corporate actions (split/bonus) to quantity and cost basis with
  an auditable adjustment trail; never silently rewrite original transactions.
- FR-P5: Track dividends as income transactions linked to the instrument.
- FR-P6: Value the portfolio at latest available prices, displaying the price
  as-of date; if the latest price is older than N trading days (configurable,
  default 5), mark the position STALE and exclude it from headline totals
  unless explicitly overridden.
- FR-P7: Compute realized/unrealized P&L, XIRR/TWR (method documented), sector
  and market-cap allocation.

### Research
- FR-R1: Symbol search by symbol prefix and company-name fragment (with
  documented workaround for upstream search brittleness).
- FR-R2: Instrument detail page: price history chart, corporate action overlay,
  key metrics (computed deterministically), index comparison.
- FR-R3: Every metric displays its as-of date and source.
- FR-R4: Unadjusted vs adjusted price series are explicitly labeled; adjusted
  series shows the adjustment method and factors applied.

### Screening
- FR-S1: Screen builder over deterministic metrics with operators
  (>, <, between, top-N).
- FR-S2: Screen runs are reproducible: store the metric snapshot inputs used.

### AI
- FR-A1: Ask a question about a stock or the portfolio; the answer cites
  evidence records (see AI_ARCHITECTURE).
- FR-A2: The LLM never receives raw freedom to state numbers — all numbers in
  output must trace to evidence records produced by the analytics engine.
- FR-A3: The assistant says "I don't have that data" when evidence is missing;
  this is a tested behavior, not a hope.
- FR-A4: Every AI response carries the SEBI educational-use disclaimer.

### Data provenance & freshness (cross-cutting)
- FR-D1: Every persisted datum carries `source`, `source_as_of`, and
  `ingested_at`.
- FR-D2: UI surfaces staleness: last trading day vs today, live vs EOD.
- FR-D3: Corporate actions are applied explicitly and visibly, never implicitly.

---

## 5. Non-Functional Requirements

- **Correctness over coverage**: better to show "data unavailable" than a wrong
  number. All analytics are unit-tested; corporate-action math has property
  tests.
- **Performance**: portfolio dashboard < 1.5s warm; research pages < 2s warm.
  (Verified feasible: upstream hot cache answers in <1–5ms.)
- **Reliability**: upstream MCP outage must degrade gracefully (serve cached
  data with staleness banners), never error pages.
- **Security & privacy**: single-user but treated as sensitive financial data;
  see SECURITY_AND_PRIVACY.
- **Auditability**: every insight reproducible from stored evidence.
- **Stack**: TypeScript, Next.js, NestJS, PostgreSQL, pnpm + Turborepo. Redis
  only where justified (MCP response caching / rate limiting — decision
  deferred, see ARCHITECTURE §8).

---

## 6. Compliance & Disclaimers

- The product is a research tool, **not** investment advice, and not a
  SEBI-registered advisory. All market-data surfaces and AI outputs carry:
  "For educational and research purposes only. Not investment advice. Consult a
  SEBI-registered advisor before investing."
- Data is sourced from NSE-published feeds via the two MCP endpoints; their
  terms govern usage. Commercial use would require a licensing review
  (unresolved question).

---

## 7. Success Metrics (personal project)

- Owner uses it weekly for 3 months (dogfooding).
- Import of a real broker export works end-to-end with zero manual fixes.
- AI answers pass a self-run eval set (≥ 20 questions) with zero uncited
  numeric claims.
- Architecture docs + ADRs sufficient for another engineer to onboard in a day
  (portfolio goal).

---

## 8. Unresolved Questions

1. **XIRR vs TWR**: which performance methodology is canonical for the
   portfolio view? (XIRR is intuitive for retail; TWR is cleaner for
   benchmarking.) Proposal: compute both, label clearly.
2. **Fundamentals gap**: no income statement / balance sheet data from the
   current sources. Accept the gap, or add a third-party fundamentals provider
   later?
3. **Broker export formats**: which broker(s) does the owner actually use?
   Adapter priority depends on this (Zerodha/Groww/ICICI Direct/Upstox).
4. **Commercial licensing**: NSE data redistribution terms for any future
   commercial version — needs legal review before any public deployment with
   real data.
5. **Demo mode**: for the Staff-portfolio goal, do we want a public demo with
   synthetic portfolio data? (Nice-to-have; affects auth design later.)

## 9. Risky Assumptions

| Assumption | Risk if wrong | Mitigation |
|---|---|---|
| MCP endpoints remain free, available, and rate-limit-tolerant | Data layer dies | Local persistence of everything fetched; ExchangeProvider allows alternate impls |
| 5-year history is enough for personal research | Long-term backtests impossible | Documented limitation; chunked fetch persists data locally so history *accumulates* beyond the rolling window over time |
| LLM (Kimi) follows the no-calculation contract | Numeric hallucination | Output validation layer (numbers must match evidence map), eval set |
| Broker CSV formats are stable | Import breaks silently | Adapter version detection, row-level error reporting, golden-file tests |
