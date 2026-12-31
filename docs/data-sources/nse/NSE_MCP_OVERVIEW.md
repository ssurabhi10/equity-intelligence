# NSE MCP Overview

Captured: 2026-12-26 (Saturday; last trading day 2026-12-24)
Method: direct JSON-RPC probes against the raw endpoints + live tool calls.
Samples: `raw/` directory beside this file (tool/prompt listings are server
responses; market-data samples are synthetic).
Nothing in these documents is assumed — every claim traces to a probe or to a
verbatim tool description (marked 📄 when only the server's own description
supports it).

---

## 1. Servers

| | nse-bhavcopy | nse-cmmkt |
|---|---|---|
| URL | `https://mcp.nseindia.in/bhavcopy/cm/mcp` | `https://mcp.nseindia.in/cmmkt/mcp` |
| Server identity (✅ `initialize`) | `nse-bhavcopy-redis-mcp` v1.0.0 | `cm-market-mcp` v1.0.0 |
| Role | Historical end-of-day data + derived analytics | Live/near-live cash-market snapshots |
| Tools (✅ `tools/list`) | 25 (24 read-only + `force_gc` ops) | 18 |
| Prompts (✅ `prompts/list`) | 0 | 4 (`market_wrap`, `open_bell`, `closing_bell`, `closing_bell_wrap` — TTS script templates) |
| Resources (✅ `resources/list`) | 0 | 0 |
| Capabilities (✅) | tools, prompts, resources, completions | tools, prompts, resources, completions |
| Data tiering (📄 server instructions) | Hot: JVM in-memory cache. Cold: Redis (ZSet) or H2 | Redis cache, 1-min / 5-min crawls of NSE feeds |

## 2. Transport & Protocol (✅ probed 2026-12-26)

- **Streamable HTTP, POST-only.** GET returns `405`.
- **Plain `application/json` JSON-RPC 2.0 responses** (no SSE observed for
  `initialize`, `tools/list`, `tools/call`).
- Protocol version `2025-03-26`.
- **No authentication. No `Mcp-Session-Id`.** Fully stateless
  request/response — a plain HTTP POST client is sufficient.
- Akamai/Apache edge in front of NSE infrastructure; browser-oriented CORS
  allowlist (nseindia domains) — irrelevant server-to-server.
- ⚠️ The edge **resets some clients abruptly** (OpenCode's remote-MCP probe
  gets `ECONNRESET` while curl works). Any client must retry with backoff and
  classify resets as transient.
- Tool results are returned as MCP `content[0].text` containing a **JSON
  string** (parse the text payload; a few tools return a bare number as text —
  see TOOL_CATALOG).

## 3. Verified Coverage (✅ `get_cache_status`, `cm_get_allstocks_status`, 2026-12-26)

**nse-bhavcopy (historical):**
- 3,458,185 records; **7,210 symbols**; **1,233 trading days**.
- Window: **2021-12-27 → 2026-12-24** (self-reported `retention_years: 5`;
  note the server *instructions* say "2-year window" — the live cache status
  contradicts it; re-check periodically).
- ~153 indices with daily OHLC + P/E, P/B, dividend yield where published
  (✅ `get_index_snapshot` reported `total_indices: 153`).
- Corporate actions: ✅ verified back to **2015** (INFY probe returned 28
  events, earliest ex-date 2015-06-15) — far deeper than the 5-year price
  window.

**nse-cmmkt (live):**
- 10,404 instruments: EQUITY 3,188 · SME 598 · CALL_AUCTION 761 · BONDS 6,618.
- ~140 live indices in 6 groups (derivatives, broad, sectoral, strategy,
  thematic, fixed_income).
- Crawl cadence (✅ status tools): all-stocks every **1 min**, gainers/losers
  every **5 min**, Redis TTL 15 min. Crawls run even on weekends/holidays
  (data stays at last trading day's values).

## 4. Rights & Compliance (non-negotiable reading)

- Every tool response embeds a SEBI disclaimer: *educational and research
  purposes only; not investment advice; consult a SEBI-registered advisor*.
- **MCP access grants no storage, redistribution, commercial, or AI-training
  rights.** No license terms are published by the endpoints. Personal/research
  use with local caching is the assumed operating mode; any commercial use or
  redistribution requires a separate licensing review (open item in
  `docs/ROADMAP.md` Q9).
- We propagate the disclaimer on every UI/AI surface (see
  `docs/SECURITY_AND_PRIVACY.md` §9).

## 5. What Each Server Is For (in our architecture)

| Need | Server | Notes |
|---|---|---|
| Daily OHLCV history (5y) | bhavcopy | Unadjusted; 3-month chunks |
| Index history + valuations | bhavcopy | 12-month chunks; P/E, P/B, div yield |
| Corporate actions (10y+) | bhavcopy | Ex-dates, ratios, adjustment factors |
| EOD screeners (movers, breadth, volume, volatility, MA) | bhavcopy | All unadjusted — CA cross-check required |
| Live quotes during market hours | cmmkt | 1-min refresh; dual timestamps |
| Live index values | cmmkt | `nseTimestamp` + crawl `updatedAt` |
| Market narrative datasets (wrap/bells) | cmmkt | Pre-computed; good AI evidence |
| Instrument universe / segments | cmmkt | 4 segments incl. series codes |

Both servers sit behind our `ExchangeProvider` as one `NseExchangeProvider`
with two MCP clients (`docs/ARCHITECTURE.md` §4).
