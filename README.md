# Equity Intelligence

Personal stock research and portfolio analysis platform for NSE-listed equities.
Hybrid AI architecture: deterministic analytics compute every number; the LLM
only reasons over cited evidence.

**Status**: pre-implementation. Architecture and data-source discovery complete;
awaiting approval before Phase 1 build. See `docs/ROADMAP.md`.

## Documentation

| Doc | Contents |
|---|---|
| `docs/PRODUCT_REQUIREMENTS.md` | Scope, requirements, compliance |
| `docs/ARCHITECTURE.md` | Modular monolith, ExchangeProvider, data flows |
| `docs/DOMAIN_MODEL.md` | Entities, invariants, provenance model |
| `docs/DATABASE_DESIGN.md` | PostgreSQL schema, retention, grants |
| `docs/DATA_SOURCE_ASSESSMENT.md` | NSE MCP endpoints — verified capabilities |
| `docs/AI_ARCHITECTURE.md` | Evidence contract, no-calculation rule, validator |
| `docs/PORTFOLIO_INGESTION.md` | CSV/Excel broker import pipeline |
| `docs/SECURITY_AND_PRIVACY.md` | Threat model, controls, checklist |
| `docs/ROADMAP.md` | Phases, exit criteria, risk register |
| `docs/DECISIONS/` | ADRs |
| `docs/data-sources/nse/` | Full MCP discovery: tool catalog, schemas, limitations, synthetic samples |

## Contributor setup

Install [gitleaks](https://github.com/gitleaks/gitleaks/releases), then enable
the pre-commit secret scan (required once per clone):

```sh
git config core.hooksPath .githooks
```

Never commit credentials, broker exports, or recorded NSE market data. This
repository is public.

## Planned stack

TypeScript · Next.js · NestJS · PostgreSQL · pnpm + Turborepo

## Compliance

Market data sourced from NSE-published feeds via MCP endpoints. For educational
and research purposes only. Not investment advice. Consult a SEBI-registered
advisor before investing. MCP access grants no storage, redistribution,
commercial, or AI-training rights.
