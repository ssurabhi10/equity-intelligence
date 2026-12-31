# Data Limitations — NSE MCP Servers

Captured: 2026-12-26. Every item is ✅ verified by a live probe or 📄 from
verbatim tool descriptions. Synthetic samples: `raw/`.

---

## 1. Historical coverage

| Dimension | Verified limit | Evidence |
|---|---|---|
| Price history depth | **5 years** rolling: 2021-12-27 → 2026-12-24 (1,233 trading days) | ✅ `get_cache_status` (`retention_years: 5`) |
| Depth vs instructions | Server *instructions* say "2-year window" — live cache contradicts; re-verify periodically | ✅ both observed |
| Index history | Same window; ~153 indices | ✅ `get_index_snapshot` |
| Corporate actions depth | **Much deeper than prices**: verified 2015-06-15 → 2026-11-03 for INFY (28 events); default lookback is 5y but `fromDate` extends it | ✅ live probe (synthetic sample: `bhav_ca_deep_history.json`) |
| Chunking (pagination) | `get_stock_history` ≤ **3 months**/call; `get_index_history` ≤ **12 months**/call; chain via `next_end_date` | ✅ observed + 📄 |
| Bulk limits | `get_bulk_quote` ≤ 50 symbols; `compare_stocks` ≤ 10; `compare_indices` 2–10; movers ≤ 50; segment lists ≤ 500 | 📄 schema descriptions |
| Volatility/volume windows | 10–252 and 5–252 trading days | 📄 |

**Consequence**: our persist-everything policy (accumulate locally as the
window rolls) is mandatory for >5y analysis. CA coverage is NOT the
bottleneck (10y+ works); price coverage is.

## 2. Unadjusted prices & corporate actions (the critical trap)

- ✅ All price series and all price-derived tools (history, movers, 52-week,
  performance, compare_stocks, volatility, MA) are computed on **raw,
  unadjusted** bhavcopy prices. Verified distortion: BAJFINANCE 24-month
  `unadjusted_return_pct: -84.21` vs CA-adjusted `+57.9`.
- ✅ Only `get_stock_vs_index` adjusts internally — **splits/bonus only**,
  dividends excluded, and it lists `corporate_actions_applied`; demergers/
  rights produce `warnings` instead of adjustment.
- CA data quality: ex-dates, raw `purpose` text, `actionType`
  (SPLIT/BONUS/DIVIDEND/OTHER), numeric `adjustmentFactor` (✅ 4:1 bonus →
  0.2; FV 2→1 split → 0.5). Same-day bonus+split both reported.
- CA response semantics: `error` = lookup failed (≠ "no events"); `warning` =
  incomplete list. Propagate, never swallow.
- **Our rule**: any windowed metric must be cross-checked against the CA
  calendar for that window (own adjustment engine; upstream windowed metrics
  used only as labeled evidence).

## 3. Dead / unreliable fields (✅ verified)

| Field | Observation | Action |
|---|---|---|
| `deliveryQty` (stock history) | Always `0` (RELIANCE 2022, TCS 2026-12 samples) | Treat delivery analytics as **unavailable** |
| `ch52WeekHigh` / `ch52WeekLow` (stock history rows) | Always `0.0` | Ignore; use `get_52_week_high_low` instead |
| `indicativeClosePrice` (live quote) | `0` outside close-auction | Omit when 0 |

## 4. Broken tools (✅ verified 2026-12-26)

- `nse_get_gainers` and `nse_get_losers` (cmmkt) return server-side errors:
  `"Failed to parse cached data: class java.util.ArrayList cannot be cast to
  class java.util.Map"`. **Working alternatives**: `nse_get_market_movers`
  (sorted, primary per its own description), `cm_get_live_market_data`,
  `cm_get_live_gainers/losers` (raw). Re-test periodically; do not depend on
  the broken pair.

## 5. Search brittleness (✅ verified)

- `search_symbols("bajaj fin")` → **0 results**; `search_symbols("BAJAJ")` →
  full BAJAJ* family. Multi-word/space queries fail; symbol-stem queries work.
- `nse_lookup_symbol` is prefix/keyword only, no names.
- **Our rule**: maintain a local instrument catalog with trigram name search;
  upstream search is fallback only.

## 6. Error semantics (✅ verified)

- Errors arrive as HTTP 200 + payload `{error: "..."}` — never as transport
  errors. Client must inspect every payload.
- `get_stock_history` for a date range **before the cache window** returns
  `{"error":"Symbol not found: RELIANCE"}` — misleading; map via `cache_from`
  to a typed `NoDataForRange`, not NotFound.
- `get_bulk_quote` never fails wholesale: unknown symbols get per-symbol
  `{error:"not found"}` entries.
- `force_gc` exists (ops). We never call it.
- Holiday/weekend dates snap to the nearest earlier trading day; responses
  carry both `requested_date` and actual `date`. Quote the actual one.

## 7. Freshness & market-hours behavior (✅ verified)

| Aspect | Behavior |
|---|---|
| Live refresh | All-stocks 1 min; gainers/losers 5 min; Redis TTL 15 min |
| Off-hours | Crawls continue (weekend crawls observed); **values stay at last trading day**. `latestTimestamp`/`nseTimestamp` reveal the true as-of (e.g. Sat crawl → `"2026-12-24 16:00:28"`) |
| Dual timestamps | Always present: exchange-side (`nseTimestamp`, `latestTimestamp`) + crawl-side (`updatedAt`, `lastCrawled`). Display exchange-side; monitor crawl-side for upstream health |
| Narrative tools | `cm_get_market_wrap.final=true` after 15:30 close; `cm_get_open_bell.live=false` outside session — flags are explicit, use them |
| Bhavcopy EOD | `cache_to` advances after daily load; `get_cache_status` is the freshness probe |
| Market hours (📄) | 09:15–15:30 IST, Mon–Fri |

## 8. Rate limits, quotas, SLAs

- **None documented anywhere** (tools, server instructions, headers).
- None hit during discovery (~60 calls in minutes). Akamai edge does reset
  disliked clients (OpenCode probe ECONNRESET) — treat as transient, retry
  with backoff, and cache aggressively to stay a polite client.
- No uptime SLA. Design for upstream-absent degradation (serve persisted
  data + staleness banners).

## 9. Schema quirks

- Every parameter is in `required[]` even where defaults exist — sentinel
  values documented in descriptions (`0`, `""`, `"today"`, `null`). Send all
  keys with sentinels rather than omitting (verified working style).
- Stock history `months`/`endDate` accept `0`/`"today"` defaults.
- `moving_average` and `get_ltp_by_date` return **bare scalars**, not objects.

## 10. Not available at all (gap list)

- Company fundamentals (statements, shareholding), market cap as a stock
  field, ISIN, sector/industry classification per stock, index constituents,
  intraday bars, tick data, historical live quotes, delivery %, adjusted
  historical series as a dataset, options/futures analytics.
- Sector signal exists only at index level (index movers/valuations) and
  inside pre-computed narratives. **Portfolio sector allocation is blocked**
  without an additional classification source (open item Q6 in roadmap).

## 11. Rights reminder

MCP access grants no storage, redistribution, commercial, or AI-training
rights. SEBI educational-use disclaimers must propagate to all outputs. See
`NSE_MCP_OVERVIEW.md` §4.
