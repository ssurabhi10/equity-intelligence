# Tool Catalog — NSE MCP Servers

Captured: 2026-12-26. Tool names and parameter semantics are verbatim from
`tools/list`; "Returns" describes **observed** response structures from live
read-only probes (synthetic samples in `raw/`). Full input schemas:
`TOOL_SCHEMAS.md`. Limitations: `DATA_LIMITATIONS.md`.

Legend: ✅ probed live on 2026-12-26 · 📄 documented-only (not called; only
`force_gc` falls in this category, deliberately).

---

## Server: nse-bhavcopy — 25 tools

### Instrument lookup
| Tool | Purpose | Returns (observed) |
|---|---|---|
| `search_symbols` ✅ | Search by company name / partial symbol | `{query, count, results:[{symbol, last_close, pct_change, last_date}]}`. Brittle with multi-word queries (see LIMITATIONS §5) |
| `nse_lookup_symbol` ✅ | Lightweight symbol-prefix lookup, no prices | `{symbols: [string]}` |

### Quotes & history
| Tool | Purpose | Returns (observed) |
|---|---|---|
| `get_stock_history` ✅ | Daily OHLCV, ≤3 months/call, chain via `next_end_date` | `{symbol, from_date, to_date, trading_days, source:"in-memory-cache", query_ms, summary:{period_low, period_high, return_pct, first_close, last_close, avg_daily_vol}, data:[{symbol, series, ltp, open, high, low, close, prevClose, volume, totalTradedValue, ch52WeekHigh, ch52WeekLow, mktType, deliveryQty, date}]}` — **unadjusted**; `deliveryQty`/`ch52Week*` observed always 0 |
| `get_bulk_quote` ✅ | Latest EOD snapshot, ≤50 symbols | `{quotes:[{symbol, close, open, high, low, prev_close, pct_change, volume, date} \| {symbol, error:"not found"}], count}` — per-symbol errors, call succeeds |
| `get_ltp_by_date` ✅ | Close on a date (prior trading day if holiday) | **Bare number** (e.g. `1228.8`) |
| `get_cache_status` ✅ | Cache coverage/freshness/heap | `{total_records, total_symbols, total_dates, cache_from, cache_to, retention_years, hit_rate_pct, est_data_mb, jvm_*}` |

### Stock analytics (all computed on **unadjusted** prices)
| Tool | Purpose | Returns (observed) |
|---|---|---|
| `get_price_performance` ✅ | 1W/1M/3M/6M/1Y returns | `{symbol, last_close, last_date, performance:{<period>:{return_pct, start_date, start_price}}}` |
| `get_volatility` ✅ | Historical volatility, 10–252 days | `{symbol, days_analysed, daily_volatility_pct, annualized_volatility_pct, interpretation}` |
| `moving_average` ✅ | SMA of closes, N days | **Bare number** (e.g. `915.062`) |
| `get_volume_analysis` ✅ | Volume stats, 5–252 days | `{symbol, days_analysed, avg_volume, max_volume, min_volume, …spike days, 5-day trend}` |
| `get_52_week_high_low` ✅ | 52w range + position | `{symbol, last_close, "52w_high", "52w_high_date", "52w_low", "52w_low_date", …distance pct}` |
| `get_top_movers` ✅ | Top gainers/losers for a date, ≤50 | `{date, requested_date, direction, count, stocks:[{symbol, …ohlcv, pct_change, prev_close}]}` |
| `get_top_by_volume` ✅ | Most active by volume or value, ≤50 | `{date, requested_date, sort_by, count, stocks:[…]}` |
| `compare_stocks` ✅ | ≤10 stocks, ≤24 months | `{from_date, to_date, months, stocks:[{symbol, start_price, end_price, return_pct, max_drawdown…}]}` ranked |
| `get_stock_vs_index` ✅ | Stock vs index: returns, beta, correlation | `{date, requested_date, base_date, stock:{…return_pct, unadjusted_return_pct, adjustment_factor}, index:{…}, outperformance_pct_points, beta, correlation, daily_observations, corporate_actions_applied[], method}` — **only tool that CA-adjusts (split/bonus)** |

### Indices
| Tool | Purpose | Returns (observed) |
|---|---|---|
| `get_index_snapshot` ✅ | All ~153 indices EOD for a date | `{date, requested_date, total_indices, count, indices:[{indexName, open, high, low, close, pointsChange, pctChange, volume, turnoverCr, pe, pb, divYield, date}]}` |
| `get_index_history` ✅ | One index, ≤12 months/call | `{index, from_date, to_date, trading_days, summary, data:[indexSnapshot rows]}` |
| `get_index_performance` ✅ | Multi-period returns + 52w | `{index, date, close, returns:{1D…2Y}, high_low_52w…, unavailable_periods[]}` |
| `get_index_valuation` ✅ | P/E, P/B, div yield + percentile in window | `{index, date, close, pe:{current, min, min_date, max, max_date, median, mean, percentile}, pb:{…}, …}` |
| `get_index_movers` ✅ | Gaining/losing indices, 1D–1Y | `{date, period, basis, scope, indices_ranked, indices_excluded, gainers[], losers[]}` |
| `compare_indices` ✅ | 2–10 indices side-by-side | `{date, base_date, months, indices:[{index, base_close, close, return_pct, volatility, max_drawdown, pe/pb/divYield?}], not_compared[]}` |

### Market-wide & corporate actions
| Tool | Purpose | Returns (observed) |
|---|---|---|
| `get_market_breadth` ✅ | Advances/declines for a date | `{date, total_stocks, advances, declines, unchanged, ad_ratio, total_volume}` |
| `get_market_mood` ✅ | VIX + breadth + benchmarks composite | `{date, benchmarks{…}, vix{…}, indices{…}, breadth{…}, reading, method}` |
| `get_corporate_actions` ✅ | Splits/bonus/dividends with ex-dates + adjustment factors | `{symbol, from, to, count, actions:[{exDate, actionType(SPLIT/BONUS/DIVIDEND/OTHER), purpose, adjustmentFactor}]}` — ✅ depth verified to 2015 |

### Operations
| Tool | Purpose | Note |
|---|---|---|
| `force_gc` 📄 | Evict expired cache entries, hint JVM GC | **Ops/mutation — never called by us; excluded from app client surface** |

---

## Server: nse-cmmkt — 18 tools

### Status
| Tool | Purpose | Returns (observed) |
|---|---|---|
| `cm_get_data_status` ✅ | Gainers/losers crawl freshness | `{indices:{gainers:{available,lastCrawled}, loosers:{…}}, crawlIntervalMinutes:5, redisTtlMinutes:15}` |
| `cm_get_allstocks_status` ✅ | All-stocks crawl freshness + segment counts | `{available, lastCrawled, crawlIntervalMinutes:1, segmentCounts:{EQUITY,SME,CALL_AUCTION,BONDS,TOTAL}}` |

### Live quotes
| Tool | Purpose | Returns (observed) |
|---|---|---|
| `cm_get_stock_quote` ✅ | Live quote, any segment | `{updatedAt, stock:{type, symbol, series, openPrice, highPrice, lowPrice, preClosePrice, lastTradedPrice, indicativeClosePrice, change, perChange, volume, value, fiftyTwoWeekHigh, fiftyTwoWeekLow, perChange30d, latestTimestamp}}` |
| `cm_get_equity_stocks` ✅ | Segment list (EQ, BE, BL, BT, IL, IQ), ≤500 | `{segment:"EQUITY", updatedAt, returned, stocks:[quote-ish rows incl. 52w range]}` |
| `cm_get_sme_stocks` ✅ | SME segment (SM, ST), ≤500 | same shape, `segment:"SME"` |
| `cm_get_bond_stocks` ✅ | Debt instruments, ≤500 | same shape, `segment:"BONDS"` |
| `cm_get_call_auction_stocks` ✅ | Call-auction series (CA, CB), ≤500 | same shape, `segment:"CALL_AUCTION"` |

### Gainers / losers
| Tool | Purpose | Returns (observed) |
|---|---|---|
| `nse_get_market_movers` ✅ | **Primary** sorted top-N gainers+losers; optional index filter | `{segment, gainersUpdatedAt, losersUpdatedAt, gainers:[{symbol, series, ltp, prev_price, net_price, perChange, trade_quantity, turnover}], losers:[…]}` |
| `cm_get_live_gainers` ✅ | Raw NSE payload grouped by index segment (unsorted) | `{index:"gainers", updatedAt, data:{legends, data:[…segment groups…]}}` |
| `cm_get_live_losers` ✅ | Same for losers | same shape, `index:"loosers"` |
| `cm_get_live_market_data` ✅ | Same raw feed via `index:"gainers"/"loosers"` | same raw shape |
| `nse_get_gainers` ✅ | Flattened sorted top gainers | ⚠️ **BROKEN upstream on 2026-12-26**: returns `{error:"Failed to parse cached data: class java.util.ArrayList cannot be cast to class java.util.Map…"}` |
| `nse_get_losers` ✅ | Flattened sorted top losers | ⚠️ **BROKEN upstream**: same cast error |

### Indices (live)
| Tool | Purpose | Returns (observed) |
|---|---|---|
| `cm_get_live_indices` ✅ | ~140 indices by group | `{nseTimestamp, updatedAt, returned, indices:{<group>:[{indexName, last, previousClose, change, percChange, open?, high?, low?}]}}` |
| `cm_get_index_quote` ✅ | Full quote for one exact-named index | `{nseTimestamp, updatedAt, group, index:{indexName, last, previousClose, change, percChange, open/high/low, fiftyTwoWeek…, comparisons:{oneWeekAgo/oneMonthAgo/oneYearAgo:{baseValue, baseDate, changePct}}}}` |

### Narrative datasets (pre-computed for TTS; excellent AI evidence)
| Tool | Purpose | Returns (observed) |
|---|---|---|
| `cm_get_market_wrap` ✅ | Full EOD wrap: benchmarks, sectors, breadth, movers, most-active, 52w highs/lows, VIX | `{nseTimestamp, updatedAt, final:true, date, time, benchmark{…}, keyBenchmarks[], sectoral{…}, breadth{…}, nifty50{gainers,losers}, mostActive{byValue,byShares}, new52Week{…}, indiaVix{…}, notAvailable[]}` |
| `cm_get_open_bell` ✅ | Morning brief dataset (gap, now, banks, breadth, USD-INR futures) | `{…, live:false (outside session), date, spokenTime, …, notAvailable[]}` |
| `cm_get_closing_bell` ✅ | EOD story dataset + market-wide facts (mkt cap, turnover, investor accounts, IPO stats) | `{…, final:true, …}` |

### MCP prompts (4, cmmkt only)
`market_wrap`, `open_bell`, `closing_bell`, `closing_bell_wrap` — user-message
templates that turn the matching tool's dataset into a spoken script (✅
`prompts/get` on `market_wrap` returned the template text). Useful as
reference patterns for our own AI composition prompts.

---

## Response-shape conventions observed across both servers

1. Tool payload arrives as `result.content[0].text` containing a JSON string
   (parse it), or rarely a **bare scalar** (`moving_average`, `get_ltp_by_date`).
2. Dates echo back: most date-taking tools return both `requested_date` and
   the actual `date` used (holiday snapping). Always display the actual one.
3. Errors are **data, not transport failures**: HTTP 200 with
   `{error: "…"}` in the payload (e.g. unknown symbol, broken gainers cache).
   `get_corporate_actions` distinguishes `error` (lookup failed) from empty
   list (no events) and `warning` (incomplete) — propagate that distinction.
4. `warning` fields appear when data is partial; `notAvailable[]` lists
   sections with no data (never report as zero).
5. Dual timestamps on live data: exchange-side `nseTimestamp`/`latestTimestamp`
   vs server-side crawl `updatedAt`/`lastCrawled`.
