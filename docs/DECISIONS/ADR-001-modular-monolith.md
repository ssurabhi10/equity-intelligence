# ADR-001: Adopt a Modular Monolith (Single Deployable API)

- Status: Proposed (pending owner approval)
- Date: 2026-12-26
- Deciders: Principal Engineer, Product Owner
- Context docs: docs/ARCHITECTURE.md, docs/PRODUCT_REQUIREMENTS.md

## Context

Equity Intelligence is a personal-use, single-user NSE research and portfolio
platform with a hybrid AI layer, targeting possible (uncommitted)
commercialization later. Team size is one. The system has clear internal
boundaries: ingestion, portfolio, market data, corporate actions, research,
screening, AI.

We must choose the initial deployment and module architecture such that:
- correctness and auditability (financial numbers) are easy to reason about,
- the hybrid-AI evidence contract is enforceable in-process,
- future extraction into services is possible but not paid for upfront,
- operational burden for a single user on a single machine stays minimal.

## Decision

Adopt a **modular monolith**: one NestJS API process, one Next.js web app, one
PostgreSQL database, in a pnpm/Turborepo monorepo. Internal boundaries are
enforced mechanically (ESLint dependency rules + Turborepo task graph), each
module owns its tables exclusively, and cross-module communication goes through
explicit service contracts. The exchange integration sits behind an
`ExchangeProvider` interface; the AI layer consumes analytics only through the
evidence contract. In-process domain events (persisted to `event_log`) trigger
derivations; no message broker.

## Alternatives Considered

1. **Microservices from day one** — rejected. A single developer would pay
   distributed-systems tax (network failures between our own modules,
   distributed transactions for import→derive→value, deployment orchestration)
   for zero user benefit at single-user scale. Worse: the no-stale/no-invented-
   numbers guarantees are *easier to violate* across service boundaries
   (provenance must traverse the network).
2. **Serverless functions (Vercel/Lambda-style)** — rejected. Long-running sync
   jobs (chunked 3-month history pulls over 7k symbols), stateful schedulers,
   and a relational consistency model fit poorly; cold starts hurt the
   evidence-execution budget for AI answers; local-first self-hosting is a goal.
3. **Single Next.js app doing everything (no separate API)** — rejected.
   Blurs the deterministic plane with the UI host; background jobs and
   provider clients would live in a framework not designed for them; weakens
   the module boundary story that is the point of the portfolio project.
   (Next.js remains the frontend; NestJS owns domain logic.)
4. **Monolith without enforced boundaries** — rejected. A "big ball of mud"
   monolith fails the Staff-portfolio goal and makes later extraction
   hopeless; boundary enforcement is cheap now and expensive later.

## Consequences

### Positive
- Transactions and derivations (import → CA adjustment → holdings → valuation)
  are ACID where it matters; no distributed consistency puzzles.
- Provenance and the AI evidence contract are enforced by direct function
  calls and shared types — auditable in one codebase.
- One process to run, back up, and debug; `docker compose` suffices.
- Module seams (packages + DI + table ownership) keep the extraction path
  open: any module can become a service behind its existing contract.

### Negative / Accepted
- All-or-nothing deployment and scaling (irrelevant at single-user load).
- Boundary discipline is social+tooling, not physical; requires lint rules and
  review vigilance (mitigated: eslint-boundaries enforced in CI).
- In-process scheduled jobs share fate with the API (mitigated: jobs are
  idempotent and resumable via `sync_state`; restart-safe).

### Follow-ups / Reversal Triggers
Revisit (new ADR) if any of: multi-user SaaS is approved; sync workloads
exceed ~5 min and contend with API latency (→ extract worker via BullMQ, per
ARCH §8 gate); a second exchange provider is implemented; team grows beyond 2.
