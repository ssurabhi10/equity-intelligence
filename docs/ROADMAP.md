# Roadmap — Equity Intelligence

Status: Draft v0.1
Date: 2026-12-26
Rule: **no feature implementation until the owner approves the architecture
docs.** Phases are gated by exit criteria, not dates.

---

## Phase 0 — Foundations & Approval (current)

**Goal**: architecture agreed, data sources verified, open questions surfaced.

- [x] Discover and probe both NSE MCP endpoints (no assumptions)
- [x] PRODUCT_REQUIREMENTS, ARCHITECTURE, DOMAIN_MODEL, DATABASE_DESIGN,
      DATA_SOURCE_ASSESSMENT, AI_ARCHITECTURE, PORTFOLIO_INGESTION,
      SECURITY_AND_PRIVACY, ROADMAP, ADR-001
- [ ] **Owner review + approval of architecture** ← gate
- [ ] Resolve P0 open questions (see Consolidated Register below):
  owner’s broker (adapter priority), XIRR vs TWR stance, MCP protocol probe

**Exit**: written approval; P0 questions answered or explicitly deferred.

---

## Phase 1 — Platform Foundation (2–3 weeks equiv.)

**Goal**: repo + plumbing that everything else stands on.

- Turborepo + pnpm workspace; eslint boundaries; CI (typecheck, lint, unit
  tests, secrets scan)
- NestJS skeleton with module layout; Next.js skeleton; shared zod config pkg
- DB + migrations; roles/grants; `raw_ingest_log`; health endpoint
- **MCP protocol probe** (DATA_SOURCE_ASSESSMENT §6.1) → `BhavcopyMcpClient`,
  `CmmktMcpClient` with timeouts, zod response validation, provenance wrapping
- `ExchangeProvider` interface + `NseExchangeProvider` + contract tests with
  synthetic fixtures (no live MCP in CI)
- Instrument catalog sync (from cmmkt segments) + local search (trigram)
- Trading calendar derivation
- Nightly sync job: watchlist/held symbols EOD bars + CAs + index snapshots
  (incremental, resumable via `sync_state`; upstream chunk limits handled:
  3mo stocks / 12mo indices)
- Auth (single-user session), security headers, rate limits

**Exit**: `getStatus`-driven dashboard tile shows real freshness; a symbol’s
5-year history + CA timeline is persisted and queryable; contract tests green.

---

## Phase 2 — Portfolio Core (2–3 weeks equiv.)

**Goal**: import a real portfolio; trust the numbers.

- Ingestion pipeline + `csv-generic` adapter with mapping UI
- Owner's broker adapter (golden-file tested) — *needs real sample export*
- Transactions store with idempotent re-import
- Holdings derivation engine (pure, property-tested): FIFO lots, average cost,
  CA adjustments (split/bonus) as derived transactions, dividend income
- CA coverage check vs earliest trade date; partial-coverage flags
- Valuation snapshots with staleness policy; portfolio dashboard
  (allocation by instrument; **sector allocation blocked** unless a
  classification source is found — see Register R4)
- Realized/unrealized P&L; XIRR (TWR behind flag pending decision)

**Exit**: owner's real file imports end-to-end with zero manual fixes;
dashboard totals independently hand-verified for 3+ positions incl. one with
a bonus/split (BAJFINANCE-type case).

---

## Phase 3 — Research & Screening (2 weeks equiv.)

**Goal**: the research surface.

- Instrument detail page: charts (unadjusted + adjusted toggle, labeled),
  CA overlay, metrics panel (returns, volatility, MAs, 52w, volume, vs-index
  beta/correlation) — all from persisted data with as-of badges
- Index pages: history, valuation percentiles, movers
- Screener: metric catalog, operators, saved presets, reproducible runs
- Live tiles (market hours): quotes, breadth, movers — with timestamp badges
- Full-market EOD sync (opt-in) to power screens

**Exit**: screening "30d volatility > 40% AND 3M return > 15%" runs over
persisted data in < 2s; every number on every page carries as-of.

---

## Phase 4 — AI Research Assistant (2–3 weeks equiv.)

**Goal**: hybrid AI per AI_ARCHITECTURE, with proof it behaves.

- **Spike first**: validate plan→evidence→compose→validate loop with the
  actual configured Kimi model (10 questions, manual scoring) — *gate for
  continuing the phase*
- Evidence catalog v1 (≥ 15 producers), planner capability contract
- Output validator (number↔evidence matching, citation checks, disclaimer
  injection)
- Conversation persistence; answer/evidence audit trail
- Eval set ≥ 20 golden questions incl. CA-caveat, staleness, and
  insufficient-data cases; evals run before "done"
- UI: chat panel on research + portfolio pages; evidence drawer per answer

**Exit**: eval run passes with **zero uncited numeric claims** and 100%
disclaimer presence; dogfooding begins.

---

## Phase 5 — Hardening & Portfolio Polish (ongoing)

- Backup/restore drill; security checklist (SECURITY §10) executed
- Performance pass (dashboard < 1.5s warm)
- Demo mode with synthetic portfolio (for Staff-portfolio showcasing) —
  decision point
- Docs: onboarding README, runbooks (sync failure, MCP outage), architecture
  walkthrough for portfolio presentation
- Backlog (post-v1, not scheduled): total-return series (dividend-adjusted),
  fundamentals provider evaluation, rights/demerger adjustment support, tax
  lot reports (STCG/LTCG India), alerts, BSE provider (only if ever needed),
  multi-user/SaaS exploration (requires licensing review first)

---

## Consolidated Register — Unresolved Questions & Risky Assumptions

| # | Item | Blocking | Owner | Where discussed |
|---|---|---|---|---|
| Q1 | Owner's broker(s) → adapter priority; need real sample exports | P2 | Owner | PRD §8, INGESTION §3 |
| Q2 | XIRR vs TWR as headline metric (proposal: both, labeled) | P2 | Owner | PRD §8, DOMAIN §1.8 |
| Q3 | ~~MCP transport/auth~~ ✅ resolved 2026-12-26: stateless POST-only JSON-RPC, no auth, plain HTTP client suffices; Akamai edge resets some clients → retry/backoff required | — | Eng | ASSESSMENT §1 |
| Q4 | `deliveryQty` zeros — drop delivery analytics? | P1 | Eng | ASSESSMENT §6.2 |
| Q5 | ~~CA history depth beyond 5 years~~ ✅ resolved 2026-12-26: verified to ≥2015 (INFY, 28 events); cost-basis for old holdings feasible | — | Eng | data-sources/nse/DATA_LIMITATIONS §1 |
| Q6 | Fundamentals/sector classification source (none upstream) | P3 | Owner+Eng | ASSESSMENT §3, PRD §8 |
| Q7 | ORM: Drizzle vs Prisma | P1 | Eng | ARCH §12 |
| Q8 | Redis: only with justification (rate-limit evidence or queue need) | P1+ | Eng | ARCH §8 |
| Q9 | NSE data licensing for any future commercial use | Pre-commercial | Owner/legal | PRD §6 |
| Q10 | Kimi runtime compliance with citation contract | P4 spike | Eng | AI §10 |

| # | Risky assumption | Impact if wrong | Mitigation |
|---|---|---|---|
| R1 | MCP endpoints stay free/stable | Data layer dies | Local persistence; provider seam; runbook |
| R2 | 5y window suffices (grows locally) | Limited backtests | Persist-all-fetch policy (R1 helps) |
| R3 | Broker CSV formats stable | Import breaks | Golden files; detect() fallback to generic |
| R4 | Sector data unavailable | No sector allocation | Accept gap or add classification source (Q6) |
| R5 | LLM honors no-calc contract | Hallucinated numbers | Validator + evals (enforced, not assumed) |
| R6 | Single-user scope holds | Rework auth/data model | ownerId seam kept everywhere cheaply |
