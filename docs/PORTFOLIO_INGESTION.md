# Portfolio Ingestion — Design

Status: Draft v0.1
Date: 2026-12-26
Scope: CSV/Excel import of holdings and transactions. **No broker API access
assumed.** Provider-independent interface so future broker APIs slot in.

---

## 1. Interface

```ts
// packages/ingestion
interface IngestionProvider {
  readonly id: string;                    // 'csv-generic', 'xlsx-zerodha-tradebook', ...
  readonly kind: 'file' | 'api';          // only 'file' implemented in MVP
  detect(input: IngestionInput): DetectionResult;   // can I parse this? confidence?
  parse(input: IngestionInput): AsyncIterable<RawRow>;
  normalize(row: RawRow): CanonicalTransaction | RowError;
}

interface IngestionInput {
  fileName: string;                       // extension used for routing, not trust
  mimeSniffed: string;                    // from content sniffing, not the header
  stream: ReadableStream;                 // parsed streaming, never fully buffered blindly
  sizeBytes: number;                      // pre-validated ≤ limit
}
```

`CanonicalTransaction` and `dedupHash` are defined in DOMAIN_MODEL §1.6.
Detection uses **content sniffing + header-row signature matching**, never the
uploaded filename or client-supplied MIME (see SECURITY §4).

## 2. Pipeline

```
Upload (POST /ingestion/uploads)
  → 1. Validate container: size ≤ 10 MB, extension ∈ {.csv,.xlsx},
       magic-byte sniff (ZIP for xlsx / text for csv), row cap 50k
  → 2. Store encrypted at rest outside web root (see SECURITY)
  → 3. Create ingestion_run (kind=file_import)
  → 4. Detect provider (scored header-signature match; ambiguity → user picks)
  → 5. Stream-parse rows
  → 6. Per row: normalize → validate (zod schema, strict: unknown columns
       tolerated but logged; known columns strictly typed) → classify
       ok | warning | error
  → 7. Dedupe: dedup_hash = sha256(portfolio + date + symbol + series +
       type + qty + price + amount); existing hash → skipped (counted)
  → 8. Symbol resolution: symbol string → instrument (local catalog first;
       unresolved rows held as `needs_mapping`, user maps via UI; mappings
       persisted per portfolio for future imports)
  → 9. Persist transactions (bulk insert, transaction-wrapped per 1k rows)
  → 10. Trigger holdings derivation (incl. corporate-action adjustments)
  → 11. Report: per-row outcomes downloadable as CSV; run status
       success | partial | failed — never silent drops
```

**Idempotency**: re-importing the same file is a no-op by content hash (file
hash fast-path) and row hash (safe path). Retries are safe at every stage;
stages 5–9 are resumable from the stored raw file.

## 3. Adapters (MVP)

| Adapter | Priority | Notes |
|---|---|---|
| `csv-generic` | P0 | User maps columns in a one-time mapping UI (date, symbol, side, qty, price, fees); mapping saved per portfolio |
| Broker-specific (Zerodha tradebook / Groww / ICICI / Upstox) | P1, by owner's actual broker | Golden-file tested against real exported samples (sanitized) — **need sample files from owner** |
| Holdings snapshot (qty + avg cost, no history) | P0 fallback | Creates `TRANSFER_IN` opening positions at declared cost; clearly labeled as approximations |

Open: owner's broker determines P1 adapter order (PRODUCT_REQUIREMENTS §8 Q3).

## 4. Corporate Actions & Historical Depth

- On import, for each imported symbol we ensure CA coverage back to the
  earliest trade date: `get_corporate_actions(symbol, earliestTradeDate)`.
  **Verified risk**: upstream CA default lookback is 5 years; parameterized
  range exists but depth beyond 5y is unverified (DATA_SOURCE_ASSESSMENT §6.5).
  Holdings older than CA coverage → split/bonus adjustments may be missing →
  cost basis wrong. Handling: detect pre-coverage trades, flag the holding
  `ca_coverage: 'partial'`, disclose in UI, allow manual `SPLIT_ADJ/BONUS_ADJ`
  entries.
- Adjustments are system-generated transactions (`generated_by: derived:<ca>`),
  never edits to imported rows (DOMAIN_MODEL §1.6 invariant).

## 5. Validation Rules (per row)

- date parseable, not in future, on/before today; symbol non-empty ≤ 20 chars;
- quantity > 0 for BUY/TRANSFER_IN; quantity > 0 for SELL only if resulting
  position ≥ 0 (checked post-resolution, warning-level with user confirm);
- price > 0 and within sanity bounds (0.01–10,000,000 ₹); amount ≈ qty×price±fees
  within 1% → warning if violated;
- duplicate-within-file detection;
- strict unknown-field handling per SECURITY policy (reject rows with
  conflicting duplicate headers; tolerate but log extra columns).

## 6. Errors & UX

- Row errors are explicit: row number, raw values, reason, suggested fix.
- Import summary: imported / deduped / warnings / errors / needs-mapping.
- Partial imports allowed (errors quarantined, not blocking); the run record
  and report make the omission visible forever.
- File retention: encrypted original kept 90 days for re-parse support, then
  purged (configurable); transactions persist independently.

## 7. Testing

- Golden files per adapter (real exports, sanitized), including: delimiter
  variants, DD/MM/YYYY vs ISO dates, ₹ symbols/commas in numbers, negative qty
  conventions, multi-currency absence (INR only), weekend trade dates
  (reject), symbol with series suffix.
- Property tests: dedup hash stability; normalize∘parse round-trips.
- Fuzz: malformed CSVs must not crash the worker; all failures classified.

## 8. Risky Assumptions / Open Questions

1. Broker export schemas change without notice → golden-file tests + adapter
   `detect()` confidence scoring; a broken adapter degrades to `csv-generic`
   + manual mapping rather than failing hard.
2. Excel parsing library choice (SheetJS `xlsx` has had vulnerability history
   and is CDN-distributed; alternatives: `exceljs`). **Decision at P1** —
   whichever is chosen: pinned version, no formulae evaluation, shared-strings
   limits, zip-bomb protections (entry count/size caps).
3. Historical trades predating instrument listing in our catalog (symbol
   reuse/renames) — manual mapping is the escape hatch; rename chains not
   modeled in v1.
4. Corporate-action coverage depth (§4) is the single biggest correctness risk
   for long-held portfolios.
