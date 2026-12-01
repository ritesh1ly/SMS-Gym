# SMS-Gym – Gym, Spa, Sauna & Sports Arena Platform

Greenfield multi-tenant SaaS built with the BMAD Method (v7, installed as skills under `.claude/skills/`).

## Always read first
- **Master context:** Part A of [docs/bmad-build-prompt.md](docs/bmad-build-prompt.md) applies to every session.
  Treat it as if it were pasted at the start of the chat. Parts C–I (epics, story template,
  security, performance, reporting, repo layout, guardrails) apply as referenced.
- **Source of truth:** [docs/brd.md](docs/brd.md) (converted from `docs/source/Gym_Spa_Sauna_Sports_Arena_BRD_v3.docx`).
  Every requirement, story and test must trace to a BRD section. Do not invent features.

- **Product owner direction PO-DIR-01 (30 Nov 2026):** sold as a platform with separately licensed
  product lines (Gym, Spa, Sports Arena) plus add-ons, configured and licensed **per client location**.
  Every feature obeys the three-gate rule (licensed → enabled → configured). See
  [docs/product-packaging-and-licensing.md](docs/product-packaging-and-licensing.md). Trace these requirements to `PO-DIR-01`.

- **Deployment direction PO-DIR-02 (1 Dec 2026, ADR-020):** backend WARs on external Tomcat 11; frontend Next.js
  (Node) servers behind Nginx; Linux VMs at a local Indian provider; **no Kubernetes and no Docker for now**
  (native installs; native test services instead of Testcontainers). Database: **plain PostgreSQL 18** (no pgvector for now).
  **No separate gateway** (ADR-021): Nginx reverse-proxies the zones and the backend; the backend hosts OIDC login and sessions.
  **PO-DIR-03 (ADR-022): no VMs for now – deploy only to this PC** with local PowerShell scripts.
  **PO-DIR-04 (ADR-023): no Keycloak, no TLS, no Valkey for now** – backend-owned login, sessions in PostgreSQL,
  Nginx HTTP on 127.0.0.1 only, MFA deferred; refactor at the end before any network/production use.
  Local runtime on this machine: Tomcat 11.0.27 at `C:\Users\user\apache-tomcat-11.0.27`,
  Nginx 1.30.5 at `C:\Users\user\nginx-1.30.5`.
- `_bmad*` and `.claude*` are git-ignored (local only): BMAD build agents must run in this working folder, not a separate git worktree.

## Phase → BMAD v7 skill mapping
The build prompt was written for older BMAD command names. Use these instead:

| Phase (build prompt Part B) | Old command | BMAD v7 skill |
|---|---|---|
| 1 Analysis | `/analyst` | `bmad-agent-analyst` (also `bmad-deep-recon` for research) |
| 2 Planning – PRD | `/pm` | `bmad-agent-pm` |
| 2 Planning – UX | `/ux-designer` | `bmad-agent-ux-designer` |
| 3 Solutioning | `/architect` | `bmad-agent-architect` |
| 4 Stories & sprint plan | `/sm` | `bmad-agent-po` (sharding: `bmad-shard-pro`) |
| 4 Implementation | `/dev` | `bmad-agent-dev` / `bmad-build` |
| 4 QA gate | `/qa` | `bmad-review`, `bmad-code-review`, `bmad-qa-generate-e2e-tests` |

If unsure, run the `bmad` skill (help / router).

## Working rules
- One BMAD workflow per fresh chat. Do not start the next phase until the previous phase's
  output is reviewed and saved in `docs/`.
- No application code until PRD, UX spec and architecture are approved and the readiness check passes (Part I).
- Mark assumptions `ASSUMPTION:` and open items `QUESTION:`; use BRD 17.2 defaults when unresolved.

## Current status
- [x] Repo initialised, BMAD 7.1.0 installed (method module, Claude Code)
- [x] BRD converted to `docs/brd.md`
- [x] Phase 1 – Analysis (draft 30 Nov 2026: project-brief, domain-glossary, requirements-gaps,
      research/technical-research, product-packaging-and-licensing) – **awaiting owner sign-off**
- [x] Phase 2a – PRD v0.1 ([docs/prd.md](docs/prd.md)) – **approved 1 Dec 2026**; §12 open items still open
- [x] Phase 2b – UX spec v0.1 ([docs/ux-spec.md](docs/ux-spec.md) + [docs/design/DESIGN.md](docs/design/DESIGN.md)) – **approved 1 Dec 2026**; UXQ-1..7 still open
- [x] Phase 3 – Architecture v0.2 ([docs/architecture.md](docs/architecture.md)), ADR-001..021 ([docs/adr/](docs/adr/)),
      readiness check ([docs/implementation-readiness.md](docs/implementation-readiness.md)): PRD/UX and DEV-1..3 **approved 1 Dec 2026**;
      remaining gates: local toolchain, Indian VM provider (stories 1.2/1.6), spikes
- [x] Phase 4 (started) – BMAD ticket tree docs/initiative-sms-gym-platform: 25 epics; epics 1–4 refined with 22 approved stories. Ready to start: 1.1 (backend login spike) and 1.3 (CI). Build with bmad-build-auto in THIS folder (no worktrees – _bmad is git-ignored), max 4 in parallel
