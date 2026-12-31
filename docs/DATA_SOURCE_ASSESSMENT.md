# Data Source Assessment — NSE MCP Endpoints

Status: Draft v0.1 — **verified by live probing on 2026-12-26** (Saturday;
last trading day 2026-12-24, as 12-25 was a holiday)
Date: 2026-12-26

> Method: tool inventory was enumerated via the MCP gateway; claims below marked
> ✅ were verified with real calls and actual responses are quoted. Claims marked
> 📄 are from server/tool self-descriptions (not independently verified).
> Nothing here is assumed from the endpoint URLs alone.

## 1. Endpoints

| Server | URL | Role |
|---|---|---|
| `nse-bhavcopy` | https://mcp.nseindia.in/bhavcopy/cm/mcp | Historical EOD: OHLCV for ~5k–7k equities, ~150 indices, corporate actions, index valuations |
| `nse-cmmkt` | https://mcp.nseindia.in/cmmkt/mcp | Live cash market: quotes (1-min refresh), gainers/losers (5-min), live indices, market wrap/bells |

Transport/auth ✅ **probed at protocol level on 2026-12-26** (curl, both
endpoints):
- Streamable HTTP, **POST-only** (GET → 405), plain `application/json`
  JSON-RPC 2.0 responses (no SSE observed for initialize/tools-list).
- Protocol version `2025-03-26`; capabilities: tools, prompts, resources,
  completions. Server identities: `nse-bhavcopy-redis-mcp@1.0.0`,
  `cm-market-mcp@1.0.0`.
- **No authentication, no `Mcp-Session-Id`** — stateless request/response. A
  simple HTTP client is sufficient for our `exchange-nse` implementation.
- Edge is Akamai/Apache in front of NSE infra with a browser-oriented CORS
  allowlist (nseindia domains) — server-to-server calls are unaffected, but
  the edge **abruptly resets connections it dislikes** (OpenCode's remote-MCP
  version probe gets ECONNRESET intermittently while curl succeeds). Client
  must implement retries with backoff and treat connection resets as
  transient `UpstreamUnavailable`, not fatal.
- Rate limits: still undocumented; none hit during probing (dozens of calls).

## 2. Verified Facts

### 2.1 Coverage & freshness (✅ `get_cache_status`, 2026-12-26)

```json
{ "total_records": 3458185, "total_symbols": 7210, "total_dates": 1233,
  "cache_from": "2021-12-27", "cache_to": "2026-12-24",
  "retention_years": 5, "hit_rate_pct": 98.28, "est_data_mb": 395.8 }
```

- ✅ **5 full years of daily history** (2021-12-27 → 2026-12-24), 1,233 trading
  days, 7,210 symbols. (Server blurb says "2-year window"; actual is 5 — trust
  the probe, re-check periodically.)
- ✅ Query latency: `"query_ms": 0` on a 2022 history read — in-memory hot tier
  is real.
- ✅ cmmkt live universe: 3,188 EQUITY + 598 SME + 761 CALL_AUCTION + 6,618
  BONDS = 10,404 instruments; crawls run even on weekends
  (`lastCrawled: 2026-12-26T14:28Z`, crawl interval 1 min; gainers 5 min,
  Redis TTL 15 min).
- ✅ Live quotes carry real exchange timestamps: RELIANCE
  `latestTimestamp: "2026-12-24 16:00:28"` with `updatedAt` from the crawl —
  both timestamps available, so live-vs-stale is detectable by us.

### 2.2 Historical data shape (✅ `get_stock_history` RELIANCE, 2022 chunk)

- Daily rows: `open, high, low, close, ltp, prevClose, volume,
  totalTradedValue, ch52WeekHigh/Low, mktType, deliveryQty, date, series`.
- ✅ Chaining works via `next_end_date`; max **3 months/call** for stocks,
  **12 months/call** for indices.
- ⚠️ `deliveryQty: 0` in sampled rows (RELIANCE 2022) — likely unusable.
  **Treat delivery data as unavailable until disproven.**
- ✅ Index rows additionally include `pe, pb, divYield, turnoverCr`
  (verified on Nifty 50; ~153 indices in `get_index_snapshot`).

### 2.3 Corporate actions (✅ `get_corporate_actions` BAJFINANCE 2025–26)

```json
[ {"exDate":"2025-06-16","actionType":"BONUS","purpose":"Bonus 4:1","adjustmentFactor":0.2},
  {"exDate":"2025-06-16","actionType":"SPLIT","purpose":"Face Value Split ... Rs 2/- ... Re 1/-","adjustmentFactor":0.5},
  {"exDate":"2025-05-09","actionType":"DIVIDEND","purpose":"Special Dividend - Rs 12 Per Share","adjustmentFactor":1} ]
```

- ✅ Real NSE-sourced CA events with ex-dates and numeric adjustment factors;
  same-day bonus+split both present; dividends included (factor 1).
- ✅ Default lookback is 5 years; range is parameterizable.
- ⚠️ Response distinguishes `error` (lookup failed) from empty list — we must
  propagate that distinction, not treat errors as "no CAs".

### 2.4 Adjustment semantics (✅ `get_stock_vs_index` BAJFINANCE 24mo)

- ✅ Upstream confirms: raw prices are **unadjusted**; returns computed on them
  are distorted by CAs (`unadjusted_return_pct: -84.21` vs adjusted
  `return_pct: 57.9`, combined factor 0.1 across bonus+split).
- ✅ That tool adjusts for SPLIT/BONUS only and lists
  `corporate_actions_applied`; dividends excluded; demerger/rights produce
  `warnings`. This validates our design rule: adjustment is explicit, labeled,
  split/bonus-only in v1.
- ⚠️ Most other tools (compare_stocks, get_price_performance, get_top_movers,
  get_52_week_high_low) return **unadjusted** figures and push CA-checking onto
  the caller. Our layer must therefore do its own CA cross-check on every
  derived metric — we cannot trust any single upstream number without checking
  the CA calendar for its window.

### 2.5 Quirks & failure modes (all ✅ observed)

| Quirk | Evidence | Our handling |
|---|---|---|
| Out-of-range history returns misleading `"Symbol not found: RELIANCE"` | probe: endDate 2021-06-30 (before cache_from) | Provider must map this by checking requested range vs `cache_from`; translate to typed `NoDataForRange`, not NotFound |
| Name search is brittle | `"bajaj fin"` → 0 results; `"BAJAJ"` → 10+ symbols | Local trigram search over synced instrument names; upstream search only as fallback |
| Unknown symbols don't fail bulk calls | `get_bulk_quote([... "FAKESYMBOL123"])` → per-symbol `{"error":"not found"}` | Per-symbol error mapping; partial results served |
| Holiday/weekend dates snap to nearest earlier trading day | `requested_date: 2026-12-26, date: 2026-12-24` | Always surface actual `date` alongside requested date |
| Live data is stale outside market hours | today is Saturday; quotes show 12-24 timestamps | `nseTimestamp` displayed everywhere; staleness badges |
| Tool descriptions embed SEBI disclaimers | every response | We propagate disclaimers to UI/AI outputs |

### 2.6 Live market tools (📄 inventory, shapes spot-checked ✅)

- `cm_get_stock_quote` (✅): LTP, OHLC, change, %change, volume, value,
  52w range, `perChange30d`, series, timestamp. Works across segments.
- `cm_get_equity_stocks` / `sme` / `bonds` / `call_auction` (📄): segmented
  lists, 1-min refresh, prefix filter, ≤500/call.
- `nse_get_market_movers` / `nse_get_gainers|losers` (📄): sorted top-N,
  5-min refresh.
- `cm_get_live_indices` / `cm_get_index_quote` (📄): ~140 live indices in 6
  groups, comparisons vs 1W/1M/1Y ago.
- `cm_get_market_wrap`, `cm_get_open_bell`, `cm_get_closing_bell` (📄):
  pre-computed narrative datasets — useful as AI evidence for "how was the
  market today" answers.
- MCP prompts exist (`market_wrap`, `closing_bell`, `open_bell`) — usable as
  reference for our own prompt design.

### 2.7 Bhavcopy analytics tools (📄 inventory, key ones ✅)

Verified working: `get_stock_history`, `get_index_history`,
`get_index_snapshot`, `get_corporate_actions`, `get_bulk_quote`,
`get_price_performance` (1W/1M/3M/6M/1Y with explicit start dates/prices),
`get_stock_vs_index` (beta, correlation, ≥30 common days), `search_symbols`,
`nse_lookup_symbol`, `get_cache_status`.
Inventory (not individually probed): `get_volatility`, `moving_average`,
`get_volume_analysis`, `get_52_week_high_low`, `get_top_movers`,
`get_top_by_volume`, `get_market_breadth`, `get_market_mood`,
`get_index_movers`, `get_index_performance`, `get_index_valuation`,
`compare_stocks`, `compare_indices`, `get_ltp_by_date`, plus ops tools
(`force_gc` — do not call in production paths).

**Design decision:** we use upstream analytics tools as *convenience evidence*
but implement our own metric computations in `packages/analytics` over
persisted raw bars. Reasons: (a) unadjusted-price trap above; (b)
reproducibility of screens; (c) auditability for AI evidence; (d) independence
from upstream tool behavior changes.

## 3. What the Sources Do NOT Provide

- ❌ Company fundamentals (financials, shareholding, market cap as a field —
  market cap only inside pre-computed wrap/bell narratives).
- ❌ Intraday bars (daily granularity only; live quotes are snapshots).
- ❌ Adjusted historical price series as a dataset (only per-query adjusted
  returns in `get_stock_vs_index`).
- ❌ ISIN, sector/industry classification per stock (sector signal only via
  index membership — derivable from index constituents? **Open: no
  constituents tool observed.** Sector allocation of the portfolio is
  therefore blocked unless we add a classification source or map index
  movers manually. **Risky assumption flagged in DOMAIN_MODEL/PRD.**)
- ❌ Delivery percentage (observed zeros).
- ❌ Historical live quotes / tick data.
- ❌ Documented rate limits, SLAs, or uptime guarantees.

## 4. Terms & Compliance

- Tool outputs embed: "For educational and research purposes only. Not
  investment advice… Consult a SEBI-registered advisor…" We must propagate
  this (see PRODUCT_REQUIREMENTS §6).
- Commercial redistribution rights: **unresolved** — legal review needed
  before any public/commercial deployment.

## 5. Implications for Architecture (summary)

1. Persist everything fetched — the 5-year window rolls forward; local
   accumulation is our only long-history strategy.
2. Own the adjustment engine (split/bonus) and CA cross-checks; never trust a
   windowed upstream metric without checking the CA calendar for that window.
3. Dual timestamps everywhere (exchange `asOf` vs our `fetchedAt`); staleness
   is a first-class UI/AI concept.
4. Local instrument search beats upstream name search.
5. Sector classification requires an additional source or manual mapping —
   flagged as a product gap for portfolio allocation features.

## 6. Open Verification Items (before/during P1 build)

| # | Item | Why it matters |
|---|---|---|
| 1 | MCP transport: protocol, auth, headers, rate limits, error codes — call the raw endpoints directly | Client implementation + failure taxonomy |
| 2 | `deliveryQty` zero across more symbols/dates | Drop or keep delivery analytics |
| 3 | Does `retention_years: 5` stay 5, or shrink under memory pressure? (`force_gc` exists) | Sync urgency for held symbols |
| 4 | Index constituents availability (any tool? any feed?) | Sector allocation feature |
| 5 | `get_corporate_actions` depth beyond 5 years (parameterized range) | Cost-basis correctness for old holdings imported from broker files |
| 6 | cmmkt behavior pre-open (09:00–09:15) and during call auction | Live tile UX edge cases |
| 7 | Symbol/series rename behavior over time (e.g., merged entities) | Instrument identity stability |
