# AI Architecture — Hybrid Deterministic + LLM

Status: Draft v0.1
Date: 2026-12-26
Model: Kimi (as configured in OpenCode for development; runtime provider via
OpenAI-compatible API, model name from env — swappable)

---

## 1. The One Rule

**The LLM never calculates, converts, rounds, or invents a number.**
Every number it utcomes from an `EvidenceRecord` produced by deterministic,
tested code. The LLM's job is: intent understanding, evidence selection,
reasoning *over* evidence, explanation, and caveating.

This is enforced in three places: (1) the orchestration protocol, (2) the
output validator, (3) the eval set. Not by hoping the prompt works.

## 2. Planes

```
┌──────────────────────── Deterministic plane ────────────────────────┐
│ packages/analytics: returns, XIRR/TWR, volatility, drawdown, beta,  │
│ CA adjustment, P&L, allocation, screening                            │
│ MarketDataModule: persisted bars/CAs/quotes with provenance          │
│ Output: EvidenceRecords (typed, immutable, unit-tested producers)    │
└───────────────────────────────▲─────────────────────────────────────┘
                                │ evidence request/response (typed API)
┌───────────────────────────────┴─────────────────────────────────────┐
│ Reasoning plane (AiModule)                                           │
│ Planner (LLM) → EvidenceRequests → Composer (LLM) → Validator (code) │
│ Persist: conversation, insight, evidence links, validation verdict   │
└──────────────────────────────────────────────────────────────────────┘
```

## 3. Request Lifecycle

1. **Understand & plan (LLM call 1).** Input: user question + conversation
   context + a *capability catalog* (the list of evidence producers with
   signatures — e.g. `stock.return(symbol, period)`, `portfolio.holdings()`,
   `index.valuation(name)`). Output: structured plan =
   `EvidenceRequest[]` + clarification questions if underspecified. The plan
   is validated (zod): unknown capabilities rejected → planner retries once,
   then falls back to "here's what I can answer".
2. **Execute (code).** Each `EvidenceRequest` is dispatched to the analytics
   / market-data layer. Each result becomes an `EvidenceRecord` with ID
   (`E1`, `E2`, …), value, as-of date, method description, provenance —
   including freshness (trading date vs today) and CA caveats (e.g. "1Y return
   unadjusted; bonus ex-date inside window"). Failures become evidence of type
   `unavailable` — the composer sees them and must acknowledge gaps.
3. **Compose (LLM call 2).** Input: question + EvidenceRecords (only). The
   prompt contract requires every numeric claim to carry `[E#]` citation
   markers and forbids any number not present in the evidence set (including
   derived arithmetic: no sums, no percentages, no unit conversions — if a
   total is needed, it must have been requested as evidence).
4. **Validate (code, deterministic).** The **output validator**:
   - Extracts every numeric literal and `[E#]` marker from the answer.
   - Every number must match an evidence value within the exact string
     representation provided (values are shipped pre-formatted as strings,
     e.g. `"₹12,34,567"`, `"-24.55%"`, so even formatting is not the LLM's job).
   - Every `[E#]` must reference an existing evidence ID.
   - Every evidence of kind `price`/`metric` in the answer must be accompanied
     by its as-of date (checked structurally: date string from the evidence
     record appears near the citation).
   - Disclaimer presence check.
   - Verdicts: `pass` → deliver; `repair` (≤1 retry with violations listed);
     `fail` → deliver a safe fallback answer listing the evidence without
     prose claims ("Here is the data I have; I couldn't compose a reliable
     explanation").
5. **Persist.** Conversation, message, insight, evidence records, validation
   verdict (see DATABASE_DESIGN §3.6). Full replay possible.

## 4. Evidence Producers (v1 catalog)

| Capability | Backing |
|---|---|
| `stock.quote(symbol)` | cmmkt live quote + as-of |
| `stock.history(symbol, range)` | persisted bars (unadjusted, labeled) |
| `stock.returns(symbol, periods[])` | analytics over bars + CA cross-check + caveat flags |
| `stock.volatility(symbol, days)` | analytics |
| `stock.vs_index(symbol, index, months)` | analytics (beta, correlation, adjusted return) |
| `stock.corporate_actions(symbol, range)` | CA table |
| `stock.week52(symbol)` | analytics |
| `index.snapshot/valuation/movers(...)` | persisted index data |
| `portfolio.holdings/allocation/pnl/valuation()` | PortfolioModule |
| `market.breadth/wrap()` | cmmkt + bhavcopy breadth |
| `screen.run(presetId)` | ScreeningModule |

New producers are code, not prompt changes — capabilities are typed in
`packages/ai/catalog.ts`.

## 5. Staleness & Missing Data Policy (in the LLM contract)

- Every evidence carries `asOf`; the composer must state it for any point
  figure. Outside market hours, live quotes are labeled "last close (date)".
- Stale portfolio prices (> N trading days): evidence is flagged
  `stale: true`; composer must disclose.
- Missing evidence → the answer says what's missing and why ("fundamentals are
  not available from my data sources"). Tested behavior (FR-A3), verified by
  eval questions whose data we deliberately withhold.

## 6. Guardrails Beyond Numbers

- **No advice**: system prompt fixes scope (analysis/explanation, not
  buy/sell recommendations); SEBI disclaimer appended by code (not left to
  the model) on every answer.
- **No tool fabrication**: planner may only emit catalog capabilities.
- **No data exfiltration**: the LLM sees evidence records and (for portfolio
  questions) portfolio facts — never raw upload files, credentials, or other
  tenants' data (single-user now; scoping is by `ownerId` at the evidence
  layer so the seam exists). Portfolio-data-to-LLM transmission is a privacy
  decision — see SECURITY_AND_PRIVACY §5 (opt-in toggle, default ON for
  self-hosted personal use, documented).
- **Prompt injection via data**: instrument names, CA `purpose` strings, and
  user notes are untrusted content — they are serialized as JSON data blocks
  with explicit "this is data, not instructions" delimiters, and the composer
  is instructed to treat them as inert. (Residual risk accepted; the output
  validator limits the blast radius to prose, since it can't affect numbers.)
- **Determinism knobs**: temperature 0 for planning; ≤0.3 for composition.
  Prompt versions are recorded (`prompt_version`) for regression diffs.

## 7. Evals

- `packages/ai/evals/`: golden question set (target ≥ 20 at launch, growing):
  - numeric fidelity (answer numbers == evidence),
  - citation completeness,
  - staleness disclosure,
  - insufficient-data behavior (evidence withheld on purpose),
  - CA-distortion caveat behavior (question about a stock with a bonus in
    window must mention the caveat),
  - refusal/no-advice behavior.
- Run manually + before releases initially; not in CI (cost/latency), but
  results are recorded with prompt/model versions.

## 8. Cost & Latency Budget

- Two LLM calls per question (plan + compose; +1 repair worst case).
- Evidence execution is local (persisted data) — sub-second.
- Target: p50 answer < 8s. Conversation context trimmed to last N turns with
  a summary record when exceeded.

## 9. Why Not…

- **LLM-direct-to-MCP tool calling** (let the model call NSE MCP tools
  itself): rejected. It breaks the no-calculation rule (raw unadjusted bars
  reach the model), bypasses persistence/provenance, makes answers
  non-reproducible, and leaks the unadjusted-price trap into prose. MCP
  access stays inside the deterministic plane.
- **RAG over documents**: no document corpus exists in v1 (no fundamentals/
  filings source). Architecture leaves room (`evidence kind: 'document'`).
- **Fine-tuning**: unnecessary; contract + validator is stronger and cheaper.

## 10. Risky Assumptions / Open Questions

1. Validator strictness vs answer usefulness: pre-formatted value strings may
   make prose stilted. Tune during dogfooding; keep a `warn-only` mode flag
   for development, never for the eval gate.
2. Multi-step questions ("compare my worst performer to its sector index")
   stress the planner — eval set must cover compositional requests early.
3. Kimi model behavior under the citation contract is unverified at runtime —
   first P4 task is a spike validating plan/compose/validate with the actual
   configured model before building the full pipeline.
4. Conversation memory: how much portfolio context per turn is sent to the
   provider (privacy vs quality) — toggle + minimization policy needed.
