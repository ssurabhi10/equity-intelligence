# Database Design — Equity Intelligence

Status: Draft v0.1
Date: 2026-12-26
Engine: PostgreSQL 16. Single database `equity_intel`. Migrations via the chosen
ORM (Drizzle/Prisma — decision deferred, ADR to follow). No TimescaleDB for MVP.

---

## 1. Conventions

- Snake_case table/column names; every table has `created_at timestamptz not
  null default now()`.
- Money/prices: `numeric(19,4)` (paise-precision; no float columns for money).
- Quantities: `numeric(19,6)` (post-split fractional shares).
- Dates: `date` for trading days; `timestamptz` for instants. Never `timestamp`.
- Provenance columns on every externally-sourced table:
  `source text not null`, `source_as_of timestamptz`, `fetched_at timestamptz
  not null`, `ingestion_run_id uuid not null references ingestion_runs(id)`.
- Natural unique constraints everywhere (defense against duplicate syncs);
  surrogate `uuid` PKs for entities, composite natural keys for market data.
- Raw payloads preserved: every sync writes to `raw_ingest_log` before
  normalization (replay/audit/debugging).

## 2. Schema Diagram (text)

```
ingestion_runs ─┬─< raw_ingest_log
                ├─< price_bars            instruments ─< corporate_actions
                ├─< index_bars            instruments ─< transactions >─ portfolios
                └─< import_rows           instruments ─< holdings
screen_runs ─< screen_results             valuations
evidence_records ─< insights ─ ai_conversations
event_log
trading_calendar
```

## 3. Tables

### 3.1 Reference & provenance

**ingestion_runs** — every sync or import job
| col | type | notes |
|---|---|---|
| id | uuid pk | |
| kind | text | `mcp_sync`, `file_import`, `ca_refresh`, `index_sync` |
| started_at / finished_at | timestamptz | |
| status | text | `running`, `success`, `partial`, `failed` |
| stats | jsonb | counts: fetched, inserted, quarantined, errors |

**raw_ingest_log** — append-only raw upstream payloads
| col | type | notes |
|---|---|---|
| id | bigserial pk | |
| ingestion_run_id | uuid fk | |
| provider | text | `nse-bhavcopy` / `nse-cmmkt` |
| request | jsonb | tool name + args (no secrets) |
| response | jsonb | verbatim payload |
| http_status / error | | null on success |
- Index: `(provider, created_at)`. Retention: 90 days rolling (configurable).

**trading_calendar**
| date pk | is_trading_day bool | source |
Derived from observed Nifty 50 index trading days; rebuilt by index sync.

### 3.2 Instruments

**instruments**
| col | type | notes |
|---|---|---|
| id | uuid pk | |
| exchange | text not null | `NSE` |
| symbol | text not null | uppercase |
| series | text not null | `EQ`, `BE`, `SM`, … |
| segment | text not null | `EQUITY`/`SME`/`CALL_AUCTION`/`BOND` |
| name | text | best available |
| status | text not null default 'UNKNOWN' | |
| first_seen_date / last_seen_date | date | from price data |
- Unique: `(exchange, symbol, series)`.
- Index: `lower(symbol)` prefix for search; trigram index on `name` for
  fuzzy search (mitigates verified upstream search brittleness).

### 3.3 Market data

**price_bars** — UNADJUSTED daily bars (append-mostly)
| col | type |
|---|---|
| instrument_id | uuid fk |
| date | date |
| open/high/low/close/prev_close | numeric(19,4) |
| volume | bigint |
| traded_value | numeric(20,2) null |
| delivery_qty | bigint null |
| + provenance cols |
- PK `(instrument_id, date)`.
- Validation at insert (`high>=low`, `close>0`, …); failures → `quarantine` table
  with raw row + reason (never silent drop, never crash sync).
- Scale estimate: ~7,210 symbols × ~1,233 days ≈ 8.9M rows — fine as a plain
  table with the composite PK; add range partitioning by year only if query
  plans degrade.

**corporate_actions**
| instrument_id fk | ex_date date | type text | purpose text |
| ratio_num int | ratio_den int | adjustment_factor numeric(12,8) |
| amount numeric(19,4) | + provenance |
- Unique `(instrument_id, ex_date, type, purpose)`.

**index_bars** — as `price_bars` plus `pe/pb/dividend_yield numeric(10,4) null`,
`turnover_cr numeric(18,2) null`; keyed `(index_name, date)`. Index names stored
verbatim as published (they are the upstream key; no index registry table in v1,
a `known_indexes` table is generated from `get_index_snapshot` syncs).

**quarantine** — `id, ingestion_run_id, table_target, payload jsonb, reason text`.

### 3.4 Portfolio

**portfolios** — `id uuid pk, owner_id uuid not null, name text, base_currency
char(3) default 'INR'`.

**transactions** — canonical, immutable after insert (updates forbidden by
revoked UPDATE grant to app role; corrections are reversal rows)
| id uuid pk | portfolio_id fk | instrument_id fk | trade_date date |
| type text | quantity numeric(19,6) | price_per_share numeric(19,4) |
| amount numeric(19,4) | fees numeric(19,4) | notes text |
| source_import_id uuid fk→ingestion_runs | dedup_hash text |
| generated_by text | `user-import` or `derived:<ca_id>` |
- Unique `(portfolio_id, dedup_hash)` → idempotent re-import.
- Index `(instrument_id, trade_date)`, `(portfolio_id, trade_date)`.

**holdings** — materialized derivation (rebuildable; table is a cache of the
pure function `derive(transactions, corporate_actions)`)
| portfolio_id | instrument_id | quantity | average_cost | invested_amount |
| realized_pnl | derived_at | derivation_version int |
- PK `(portfolio_id, instrument_id)`. `derivation_version` bumps when
  adjustment logic changes → triggers full rebuild.

**lots** (FIFO, for future tax views) — `id, portfolio_id, instrument_id,
open_date, quantity_open, quantity_remaining, cost_per_share`.

**valuations** — point-in-time snapshots
| id uuid pk | portfolio_id fk | as_of_date date | computed_at |
| total_value / total_invested / unrealized_pnl numeric(19,4) |
| xirr numeric(10,6) null | twr numeric(10,6) null |
| positions jsonb | per-position breakdown incl. price_as_of + stale flags |
| stale_policy jsonb | provenance jsonb (price sources used) |

### 3.5 Screening

**screen_presets** — `id, owner_id, name, definition jsonb` (validated by zod
schema; unknown fields rejected).
**screen_runs** — `id, preset_id, ran_at, input_snapshot jsonb` (metric inputs —
reproducibility), `result_count`.
**screen_results** — `run_id fk, instrument_id fk, rank int, metrics jsonb`.

### 3.6 AI

**ai_conversations** — `id, owner_id, created_at, title`.
**ai_messages** — `id, conversation_id fk, role text, content text, created_at`.
**insights** (assistant answers) — `id, message_id fk, answer_text text,
citations jsonb, model text, prompt_version text, disclaimer text, validation
jsonb` (output-validator verdict: passed/flagged, per-number evidence match).
**evidence_records** — `id, insight_id fk null, kind, subject jsonb, metric
text, value text, as_of text, method text, provenance jsonb`.
- Evidence records are immutable; insights reference them by ID. This is the
  audit backbone of the no-hallucination contract.

### 3.7 Ops

**event_log** — `id bigserial pk, type text, payload jsonb, occurred_at`.
Used for derivation triggers and audit replay.
**sync_state** — per-instrument/per-index high-water marks:
`subject text pk (e.g. 'instrument:RELIANCE:EQ'), last_synced_date date,
last_attempt_at, last_error text`. Sync jobs use this for incremental,
resumable pulls (important: upstream history calls are chunked at 3 months).

## 4. Access & Grants (defense in depth)

- App connects as role `ei_app`: SELECT/INSERT on all, UPDATE only where
  needed (holdings, sync_state, presets, conversations), **no DELETE** on
  market-data and transaction tables, **no UPDATE** on `transactions`.
- Migrations run as separate role `ei_migrate`.
- No superuser in app config. Connection string from env/secret manager only.

## 5. Retention

| Data | Retention |
|---|---|
| price_bars, corporate_actions, index_bars | Indefinite (our hedge against the upstream rolling 5-year window — see §6 risks) |
| raw_ingest_log | 90 days |
| valuations | Indefinite (small) |
| evidence_records, insights | Indefinite (audit) |
| quarantine | Until reviewed + 30 days |

## 6. Risky Assumptions / Open Questions

1. **Growth**: full-market sync would be ~9M rows/5yr and grows ~1.8M/yr —
   fine. But MVP sync scope is held + watchlisted symbols (~hundreds), not the
   full market; full-market sync is opt-in for screening. **Decision needed:
   screening over full market requires bulk sync — acceptable sync time?
   (Verified: upstream hot-cache reads are <5ms, so a full 7k-symbol nightly
   EOD sync is minutes, not hours — feasible.)**
2. `positions jsonb` in valuations trades queryability for snapshot fidelity —
   accepted; holdings table serves queries.
3. Index names as keys are upstream strings; NSE renaming an index would split
   history. Mitigation: `known_indexes` captures aliases when observed;
   accepted risk, documented.
4. Partitioning: deferred; revisit at >30M price_bars rows or slow plans.
5. No DB-level encryption beyond disk encryption for MVP (single-user,
   self-hosted); file-upload encryption-at-rest decision in SECURITY doc.
