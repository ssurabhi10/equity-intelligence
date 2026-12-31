# Security & Privacy — Equity Intelligence

Status: Draft v0.1
Date: 2026-12-26
Context: single-user, self-hosted MVP containing **financial PII** (holdings,
transactions). Treated as sensitive even though personal. Standards: OWASP Top
10 / ASVS mindset; controls below are requirements, not suggestions.

---

## 1. Threat Model (summary)

| Asset | Threats (top) |
|---|---|
| Portfolio data (PII/financial) | Local compromise, accidental exposure via logs/analytics/LLM provider, weak auth on the app |
| Uploaded broker files | Malicious/crafted files (parser exploits, zip bombs), path traversal, stored-XSS via cell content |
| MCP upstream connection | MITM, rogue responses poisoning analytics, SSRF via config |
| LLM provider traffic | Portfolio data leakage, prompt injection via market data |
| DB backups / raw logs | Data at rest exposure |

Single-user does not mean no-auth: the app may be exposed on a LAN/tailnet.

## 2. Authentication & Access Control

- Session-based auth with a strong password (argon2id hash) even for the single
  owner; secure, httpOnly, SameSite=Lax cookies; CSRF token on mutations.
- All API routes authenticated by default (global guard; explicit `@Public()`
  allowlist: login, health).
- `ownerId` scoping on every query (defense in depth + multi-user seam).
- Failed-login rate limiting (5/min/IP) and audit log entry.
- No third-party OAuth in MVP.

## 3. Input Validation (all external input untrusted)

- **API DTOs**: zod schemas, strict mode — unknown fields rejected; types,
  ranges, lengths enforced (dates, symbols `[A-Z0-9&-]{1,20}`, amounts within
  sane bounds).
- **Uploads** (CWE-434 class controls):
  - Size cap 10 MB (rejected at reverse-proxy and app layers).
  - Extension allowlist + **magic-byte sniffing**; client MIME ignored.
  - XLSX: parsed with formulae evaluation disabled, shared-string and zip-entry
    caps (anti zip-bomb), no external entity resolution (XXE-safe parser
    config).
  - CSV: streaming parse, 50k-row cap, cell length cap, formula-prefix
    sanitization (`=`, `+`, `-`, `@` on re-export to prevent CSV injection in
    reports — CWE-1236).
  - Files stored **outside** any static/web root, random UUID names, served
    never-executed (no direct serving at all; re-download via authenticated
    endpoint with `Content-Disposition: attachment`).
- **Query params / path params**: same zod treatment; symbols resolved against
  the instrument catalog, not passed upstream raw.

## 4. Injection & Query Safety

- ORM/parameterized queries only; no string-concatenated SQL anywhere
  (enforced by lint rule + code review checklist).
- No `eval`, no `new Function`, no dynamic `require` of user-controlled paths.
- Output encoding: React default escaping; any `dangerouslySetInnerHTML`
  banned by lint rule. LLM answers rendered as Markdown through a sanitized
  renderer (rehype-sanitize) — LLM output is untrusted content.
- Shell: no child_process with user input anywhere (none needed).

## 5. Privacy & Data Protection

- **Encryption at rest**: uploaded files encrypted (AES-256-GCM, key from env/
  secret store); DB on encrypted disk (FileVault/LUKS) — acceptable for
  self-hosted MVP; column-level encryption deferred (note: limits search).
- **Secrets**: only via environment/secret manager; `.env*` gitignored
  (`.gitignore` + `gitleaks` hook in `.githooks/`, enabled per clone; see README); no secrets in code,
  fixtures, or docs.
- **Logs**: structured logs exclude portfolio values, file contents, auth
  material; symbol-level market queries may be logged (not PII). Audit log
  (who/when/what action, no amounts) retained for the owner's own review.
- **LLM provider transmission**: portfolio facts are sent to the configured
  LLM API when using AI features. Controls:
  - documented, with a settings toggle `ai.include_portfolio_data`
    (default ON for personal use, explicit),
  - only minimized `EvidenceRecord`s are sent — never raw files, never full
    transaction dumps,
  - provider/data-residency noted in settings; model endpoint configurable.
- **Backups**: encrypted; retention 30 days; restore procedure documented.

## 6. SSRF & Upstream Security

- Outbound destinations are **pinned by config allowlist**: the two NSE MCP
  hosts only. No user-supplied URL is ever fetched (no such feature exists;
  lint + review to keep it that way). MCP base URLs come from env config
  validated at boot against the allowlist (CWE-918 mitigation: config-tamper
  is the only vector).
- TLS verification on (no `rejectUnauthorized:false`, ever); response size
  caps and timeouts on MCP clients; responses validated against zod schemas
  before use — **rogue/malformed upstream data is untrusted input** and must
  not crash or poison the analytics (quarantine path exists, see DB design).
- No server-side rendering of remote images/URLs from data.

## 7. Web Security Headers & Config

- CSP (default-src 'self'; no inline scripts), X-Content-Type-Options,
  Referrer-Policy, frame-ancestors 'none' via Next.js headers config.
- CORS: same-origin only (no wildcard).
- Debug/verbose modes off in production builds; error responses are generic
  (no stack traces, no internal paths — CWE-209); detailed errors go to logs.
- Dependencies: pinned via pnpm lockfile; `pnpm audit` + Dependabot/Renovate
  in CI; no abandoned packages (notably: xlsx parsing choice flagged in
  PORTFOLIO_INGESTION §8).

## 8. Database

- Least-privilege roles (see DATABASE_DESIGN §4): app role cannot UPDATE
  transactions or DELETE market data; migrations via separate role.
- No direct DB exposure (localhost/VPC binding only).

## 9. Compliance & Disclaimers

- SEBI educational-use disclaimer on every market-data and AI surface (FR-A4).
- NSE data terms respected; no redistribution features; commercial use blocked
  pending licensing review (PRODUCT_REQUIREMENTS §8).
- This is not investment advice and must never present as such — enforced in
  AI guardrails (AI_ARCHITECTURE §6).

## 10. Pre-Launch Security Checklist (gate for v1)

- [ ] Auth on all routes; rate limits on login + upload endpoints
- [ ] Upload pipeline: sniffing, caps, encrypted storage, no execution
- [ ] Zod-strict DTOs everywhere; no `any` at boundaries
- [ ] Parameterized queries only (grep audit + lint)
- [ ] Secrets scan clean; `.gitignore` verified
- [ ] Security headers verified (observatory/manual)
- [ ] LLM output rendered sanitized; disclaimer injection by code
- [ ] `pnpm audit` clean or exceptions documented
- [ ] Backup/restore tested once

## 11. Accepted Risks (documented, owner-approved)

1. Single argon2id password is the only factor (no MFA) — acceptable for
   self-hosted single-user; revisit if ever internet-exposed.
2. No column-level DB encryption in MVP — disk encryption + file-level
   encryption for uploads instead.
3. Audit logging is append-style but not tamper-proof (no WORM) — fine for
   personal use.
