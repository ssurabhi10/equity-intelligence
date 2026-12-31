# Discovery Report — NSE MCP Servers

Date: 2026-12-26 (Saturday; last trading day 2026-12-24)
Executed by: Principal Engineer (OpenCode, Kimi)
Scope: safe, read-only discovery. No production ingestion was built.
No tools or schemas were invented; every statement traces to a live probe or a
verbatim server description.

---

## 1. Method

1. **Protocol probe** (curl): `initialize`, `tools/list`, `prompts/list`,
   `resources/list`, `prompts/get` against both raw endpoints.
2. **Tool enumeration**: 25 + 18 tools captured verbatim with full input
   schemas (`raw/bhav_tools.json`, `raw/cm_tools.json`).
3. **Live read-only sampling**: 24 bhavcopy tools called (all except
   `force_gc`, an ops/mutation tool we deliberately never call); all 18 cmmkt
   tools called. Small arguments (`n`/`limit` ≤ 5) to stay polite.
4. **Depth probes**: corporate actions back to 2015 (INFY); price history at
   2022 (oldest reachable chunk) and pre-window (2021-06-30, expect-error
   probe); field-quality checks (`deliveryQty`, `ch52Week*`).
5. Responses were reviewed during discovery. Market-data values are not
   published; `raw/` holds synthetic samples with the same structure.

Total calls: ~70 over the session; no rate limiting encountered or documented.

## 2. Inventory Summary

| | nse-bhavcopy | nse-cmmkt |
|---|---|---|
| Tools | 25 (24 usable read-only; `force_gc` excluded) | 18 (16 working; **2 broken**: `nse_get_gainers`, `nse_get_losers`) |
| Prompts | 0 | 4 (TTS script templates) |
| Resources | 0 | 0 |
| Auth / session | none / stateless | none / stateless |
| Verified coverage | 5y prices (7,210 symbols, 1,233 days), ~153 indices, CA to ≥2015 | 10,404 instruments live, ~140 indices, 1-min/5-min crawls |

New findings beyond the earlier assessment (`docs/DATA_SOURCE_ASSESSMENT.md`):

1. ✅ **CA history reaches ≥2015** — resolves roadmap Q5 positively; cost-basis
   correctness for long-held portfolios is feasible.
2. ✅ **`nse_get_gainers`/`nse_get_losers` are broken upstream** (server-side
   cast exception) — use `nse_get_market_movers` / raw variants.
3. ✅ **`moving_average`, `get_ltp_by_date` return bare scalars**, not objects.
4. ✅ JSON-RPC schema marks all params `required` — sentinel-value convention
   (`0`, `""`, `"today"`) is the real contract.
5. ✅ Protocol confirmed: stateless POST-only JSON-RPC 2.0 (2025-03-26), no
   auth, no session header — plain HTTP client suffices (resolves Q3).
6. ✅ Pre-window history errors masquerade as `"Symbol not found"` — must be
   remapped using `cache_from`.
7. ✅ cmmkt exposes 4 MCP prompts — usable as reference for our AI composition
   prompt patterns.
8. ✅ `deliveryQty`, `ch52WeekHigh/Low`, `indicativeClosePrice` are dead/zero
   fields — excluded from the domain model inputs.

## 3. What We Can Reliably Build (evidence-backed)

| Capability | Basis | Confidence |
|---|---|---|
| Instrument catalog (10k+ instruments, segments, series) + local fuzzy search | cmmkt segment lists + bhavcopy symbol universe | High — verified |
| 5-year daily OHLCV store, accumulating locally as window rolls | `get_stock_history` chunk chaining (3mo), 0–5ms reads | High — verified |
| Corporate-action engine (split/bonus adjustment; dividend income; rights/demerger flagging) | `get_corporate_actions` depth ≥2015 with numeric factors | High — verified |
| Portfolio cost basis incl. CA adjustments back to ≥2015 trades | CA depth + our derived-transaction design | High — verified |
| Deterministic analytics: returns, volatility, drawdown, beta/correlation vs index, MAs, 52w, volume | persisted bars + `packages/analytics` (own math; upstream tools as cross-check evidence) | High — verified |
| Index research: history, valuations (P/E, P/B, divYield + percentile), movers, comparisons | index tools family | High — verified |
| Live quotes/indices during market hours with truthful staleness UX | cmmkt dual timestamps + `final`/`live` flags | High — verified |
| Market narrative evidence for AI (wrap/bells) | pre-computed, explicitly "read as given" | High — verified |
| Screening over price/volume/volatility/return metrics | full-market EOD sync feasible (~minutes at observed latencies) | High — verified |
| AI evidence layer per `docs/AI_ARCHITECTURE.md` | all above + provenance fields everywhere | High — design validated against real data shapes |

## 4. What We Cannot Build From These Sources Alone

- Fundamental analysis (financials, ratios per stock, shareholding).
- Sector/industry allocation of a portfolio (no per-stock classification) —
  **the single most product-relevant gap**; needs a third-party source or
  manual mapping (roadmap Q6).
- Total-return series (dividend-adjusted) as a served dataset — computable by
  us from prices + dividend CAs, but it's our derivation, labeled as such.
- Intraday analysis, tick data, historical intraday.
- Delivery-based analytics (field is dead).
- Anything requiring uptime/latency guarantees (no SLA; mitigate with local
  persistence).

## 5. Risks to the Build Plan

| Risk | Severity | Mitigation |
|---|---|---|
| Rolling 5-yr window discards older prices | Medium | Persist everything fetched, starting P1 (held + watchlist first) |
| Upstream tool breakage (gainers pair is broken *today*) | Medium | Never hard-depend on one tool; health checks + alternates; contract tests detect drift |
| Misleading error semantics (Symbol-not-found for out-of-range) | Low-Med | Typed error mapping in `exchange-nse`, using `cache_from` |
| Unadjusted-price trap reaching users/AI | High if ignored | Own adjustment engine + CA cross-check gate in analytics + AI evidence caveats |
| Akamai edge resets (ECONNRESET) | Low | Retry/backoff; caching; single polite client |
| No license for commercial/AI-training use | Blocks commercialization only | Legal review before any commercial step (Q9) |

## 6. Recommended Next Steps (unchanged from roadmap; now de-risked)

1. Owner approval of architecture docs (gate).
2. P1: scaffold + `exchange-nse` HTTP client (stateless JSON-RPC, retries,
   zod validation, provenance wrapping) + instrument catalog sync + first
   persist-everything sync for a small watchlist.
3. Build CI contract-test fixtures from the synthetic samples in `raw/`.
4. Keep Q6 (sector classification) and Q1 (owner's broker) as the top
   owner-facing open questions.

## 7. Rights & Use Statement

This discovery used read-only calls for research purposes. MCP access grants
no storage, redistribution, commercial, or AI-training rights; all outputs
derived from these sources must carry the SEBI educational-use disclaimer.
Recorded market-data responses must not be committed. Samples in `raw/` use
invented symbols, dates, and values.
