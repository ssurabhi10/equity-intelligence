# Domain Model — Equity Intelligence

Status: Draft v0.1
Date: 2026-12-26

The domain model is **exchange-agnostic**. NSE-specific field names and quirks
live only in `packages/exchange-nse` adapters. All types below live in
`packages/domain` (pure TypeScript, zero runtime dependencies).

---

## 1. Core Concepts

### 1.1 Instrument

A tradable security, exchange-qualified.

```
Instrument {
  id: InstrumentId            // internal UUID
  exchange: Exchange          // 'NSE' (only value for MVP)
  symbol: string              // NSE ticker, uppercase, e.g. 'RELIANCE'
  series: Series              // 'EQ' | 'BE' | 'SM' | ... (NSE series codes)
  name: string                // company name (best available)
  segment: Segment            // EQUITY | SME | CALL_AUCTION | BOND (from cmmkt classification)
  isin?: string               // optional; not provided by current sources
  status: 'ACTIVE' | 'SUSPENDED' | 'DELISTED' | 'UNKNOWN'
}
```

Invariants:
- `(exchange, symbol, series)` is the natural unique key. Symbol alone is **not**
  sufficient (same symbol can trade in multiple series/segments).
- Instruments are reference data; they are upserted, never hard-deleted.

### 1.2 PriceBar (daily OHLCV, UNADJUSTED)

```
PriceBar {
  instrumentId: InstrumentId
  date: TradingDate           // yyyy-MM-dd, exchange calendar day
  open, high, low, close: Money
  prevClose: Money
  volume: bigint
  tradedValue?: Money         // turnover ₹
  deliveryQty?: bigint        // observed unreliable upstream — see §6
  provenance: Provenance
}
```

Invariants:
- **Always unadjusted.** Any adjusted series is a *view*, computed from
  PriceBar × CorporateAction, never stored as if it were raw data.
- `(instrumentId, date)` unique.
- `close > 0`; `high >= low`; validated at ingest, violations quarantined with
  the raw payload preserved.

### 1.3 CorporateAction

```
CorporateAction {
  instrumentId: InstrumentId
  exDate: TradingDate
  type: 'SPLIT' | 'BONUS' | 'DIVIDEND' | 'RIGHTS' | 'MERGER' | 'DEMERGER' | 'OTHER'
  purpose: string             // raw source text, preserved verbatim
  ratio?: { numerator: number; denominator: number }   // SPLIT/BONUS/RIGHTS
  adjustmentFactor?: Decimal  // e.g. 4:1 bonus → 0.2 ; verified available upstream
  amount?: Money              // DIVIDEND: ₹ per share
  provenance: Provenance
}
```

Invariants:
- `adjustmentFactor` semantics: `preEventPrice × factor = postEventComparablePrice`.
  (Verified upstream: 4:1 bonus → 0.2; FV split 2→1 → 0.5.)
- Dividends do **not** adjust price series in v1 (price-return only, labeled).
  Total-return series is a later, explicitly-labeled addition.
- RIGHTS / DEMERGER / MERGER: recorded and **surfaced as warnings**; automated
  adjustment for these is out of scope for v1 (matches upstream behavior).

### 1.4 AdjustedPriceSeries (derived view, not stored as truth)

```
AdjustedPriceSeries {
  instrumentId, from, to
  method: 'SPLIT_BONUS_ONLY'  // v1 only supported method, always labeled
  points: { date, rawClose, adjustedClose, factorsApplied: CorporateActionRef[] }[]
}
```

### 1.5 Provenance (attached to every externally-sourced datum)

```
Provenance {
  source: 'nse-bhavcopy' | 'nse-cmmkt' | 'user-import' | 'derived'
  sourceAsOf: Instant | TradingDate   // what the source says the data is for
  fetchedAt: Instant                  // when we pulled it
  ingestionRunId: RunId               // traceability to a sync/import job
}
```

### 1.6 Portfolio & Transactions

```
Portfolio {
  id, ownerId, name, baseCurrency: 'INR', createdAt
}

Transaction {                      // canonical, provider-independent
  id, portfolioId, instrumentId
  tradeDate: TradingDate
  type: 'BUY' | 'SELL' | 'DIVIDEND' | 'SPLIT_ADJ' | 'BONUS_ADJ' | 'FEE' | 'TRANSFER_IN' | 'TRANSFER_OUT'
  quantity?: Decimal               // shares; for BUY/SELL/TRANSFER/CA adjustments
  pricePerShare?: Money            // trade price for BUY/SELL
  amount?: Money                   // cash amount for DIVIDEND/FEE
  fees?: Money
  notes?: string
  sourceImportId: ImportId         // which import produced this
  dedupHash: string                // content hash for idempotent re-import
  provenance: Provenance           // source: 'user-import'
}
```

Invariants:
- Original user transactions are **immutable**. Corporate-action effects are
  represented as *separate* `SPLIT_ADJ` / `BONUS_ADJ` transactions (system-generated,
  `source: 'derived'`, linked to the CA), so cost basis is reconstructable and
  auditable rather than rewritten.
- SELL quantity cannot exceed current holding (validated at import; shorts
  unsupported).

### 1.7 Holding / Position (derived)

```
Holding {
  portfolioId, instrumentId
  quantity: Decimal
  averageCost: Money               // CA-adjusted cost basis / quantity
  investedAmount: Money
  realizedPnl: Money
  lots: Lot[]                      // FIFO lots, retained for tax views later
  derivedAt: Instant
}
```

`Holding` is a materialization of `Transaction` history × `CorporateAction`s.
It can always be rebuilt; the derivation is a pure function in `analytics`.

### 1.8 Valuation

```
Valuation {
  portfolioId, asOfTradingDate
  positions: { instrumentId, quantity, price, priceAsOf, value, stale: boolean }[]
  totalValue, totalInvested, unrealizedPnl, xirr?, twr?
  stalePolicy: { maxAgeTradingDays: number; excluded: InstrumentRef[] }
  provenance: Provenance           // 'derived', references price provenances
}
```

Invariants:
- A position whose latest price is older than the staleness threshold is
  `stale: true`, excluded from headline totals by default, and visibly flagged.
  **Never silently priced with old data.**
- XIRR/TWR, when present, name the method and the cash-flow set used.

### 1.9 Index entities

```
IndexRef { exchange, name }        // official NSE name, e.g. 'Nifty 50'
IndexBar { index, date, open?, high?, low?, close, pointsChange?, pctChange?,
           volume?, turnoverCr?, pe?, pb?, dividendYield?, provenance }
```
(Fields optional where NSE doesn't publish them — verified per-index variation.)

### 1.10 Evidence & Insight (AI contract types — summary; full detail in AI_ARCHITECTURE)

```
EvidenceRecord {
  id: EvidenceId                   // e.g. E1, E2 within an answer
  kind: 'metric' | 'price' | 'corporate_action' | 'portfolio_fact' | 'index_fact'
  instrumentId? | indexRef? | portfolioId?
  metric?: string                  // e.g. 'return_pct_1y', 'volatility_30d_ann'
  value: Decimal | Money | string
  asOf: TradingDate | Instant
  method: string                   // human-readable computation description
  provenance: Provenance           // 'derived' over named sources
}

Insight {
  answerText: string               // LLM-authored prose
  citations: { evidenceId, claim }[]  // every numeric claim maps to an EvidenceRecord
  generatedAt, model, promptVersion
  disclaimer: string               // SEBI educational disclaimer, always present
}
```

---

## 2. Aggregate Boundaries

| Aggregate root | Contains | Consistency rules enforced within |
|---|---|---|
| Portfolio | Transactions, Holdings (derived) | Import atomicity; sell ≤ held; CA adjustments transactional with their CA record |
| InstrumentCatalog | Instruments | Unique (exchange, symbol, series) |
| MarketData | PriceBars, CorporateActions, IndexBars | Append-only; (instrument, date) uniqueness; quarantine on validation failure |
| Evidence/Answer | EvidenceRecords, Insights | Immutable once persisted (audit) |

Cross-aggregate references are by ID only; eventual consistency is acceptable
between MarketData and Portfolio (valuation is explicitly point-in-time).

---

## 3. Domain Events (internal, in-process for MVP)

- `MarketDataSynced(instrumentId, dateRange)`
- `CorporateActionRecorded(instrumentId, exDate, type)` → triggers re-derivation
  of affected Holdings and invalidates cached adjusted series/valuations.
- `TransactionsImported(importId, count)` → triggers Holdings derivation.
- `ValuationComputed(portfolioId, asOf)`

Events are logged to an `event_log` table (audit + replay for derivation
rebuilds). No message broker in MVP.

---

## 4. Money, Quantities, Dates

- **Money**: integer paise or `NUMERIC(19,4)` at the DB layer; a `Money` value
  object (`{ amount: Decimal, currency: 'INR' }`) in code. No floats for money
  or prices anywhere in domain/analytics (verified need: upstream returns
  floats; mapped to Decimal at the provider boundary).
- **Quantities**: `Decimal` (bonuses/splits produce fractional pre-consolidation
  quantities; fractional residual handling documented in analytics).
- **TradingDate**: calendar date on the **NSE trading calendar**. The calendar
  itself is derived from observed index trading days (no separate holiday API
  exists upstream) and stored.
- **Instants**: UTC `timestamptz`; IST (`Asia/Kolkata`) only for display.

## 5. What the Model Deliberately Does NOT Contain (v1)

- No orders/trades/execution entities (no broker integration).
- No fundamental statement entities (no data source).
- No intraday bars (source is daily).
- No user/tenant hierarchy beyond a single `ownerId` field (seam only).

## 6. Risky Assumptions / Open Questions

1. `deliveryQty` observed as `0` in sampled bhavcopy rows — if confirmed zero
   everywhere, drop delivery-based analytics from scope. **Verify in P1.**
2. ISIN not available from current sources — symbol+series is our only stable
   key. Symbol reuse after delisting/relisting is a (low) risk; `status` +
   first/last seen dates mitigate.
3. Rights issues and demergers: flagged but not adjusted. If the owner's
   portfolio contains one, cost basis will need manual override transactions —
   the `TRANSFER_*`/`FEE` types and immutable-transaction design allow this.
4. Series changes over time (e.g. BE→EQ migration) are not modeled as events;
   current series wins. Acceptable for personal use; flag for commercial later.
