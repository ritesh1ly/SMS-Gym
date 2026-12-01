# Implementation Readiness Check

| Item | Detail |
|---|---|
| Document | Implementation readiness check (BMAD Phase 3 gate, build prompt Part B + Part I) |
| Author | Winston (Architect agent) |
| Date | 30 Nov 2026 |
| Scope | MVP (PRD §8.2): EPIC-00, 01, 02, 20, 03, 10, 04, 09, 05, 06, 07, 08, 18, 17, 11, 12, 14a |

## Verdict: **CONCERNS – not ready for Phase 4 yet**

The planning set is complete and consistent enough to start story writing. **No code may start (Part I guardrail 1)** until:
1. the PRD and UX spec are **approved** (both are v0.1 drafts), and
2. the three build-prompt deviations in §5 are acknowledged.

After that, **EPIC-00 (foundation) can start immediately**. Later epics are gated by the spikes (§3) and business dependencies (§4) listed below.

---

## 1. Artifact completeness

| Artifact | Present | Status | Result |
|---|---|---|---|
| BRD (`docs/brd.md`) | ✔ | v3.0 draft – BRD itself says "open questions need business sign-off" | CONCERN |
| Project brief, glossary, gaps, research | ✔ | Drafts (Phase 1) | OK (inputs) |
| Packaging & licensing (PO-DIR-01) | ✔ | Draft; LQ-1..11 open | CONCERN |
| PRD | ✔ | **v0.1 draft – not approved**; §12 open items | **BLOCKER for code** |
| UX spec + DESIGN.md | ✔ | **v0.1 draft – not approved**; UXQ-1..7 open | **BLOCKER for code** |
| Architecture + ADR-001..018 | ✔ | v0.1; ADRs "Proposed" | CONCERN (accept ADRs at the EPIC-00 kick-off) |
| Threat model (`docs/security/threat-model.md`) | ✘ | Planned as the first EPIC-00 story (architecture §8.1) | OK – scheduled |
| Coding standards (`docs/standards/`) | ✘ (summary in architecture §12.2) | Full version is an EPIC-00 story | OK – scheduled |
| Epics / stories / sprint plan / traceability matrix | ✘ | Phase 4 (PO) output | Expected |

## 2. Coverage checks

### 2.1 Requirements → architecture

| Check | Result | Notes |
|---|---|---|
| Every MVP FR group has an owning module | PASS | PRD §4 module headings ↔ architecture §4.4; `licensing` added for FR-001–019 |
| Every MVP epic maps to modules / zones | PASS | PRD §8.1 ↔ architecture §3.3, §7 |
| Critical domain rules 1–9 (Part A) have a design | PASS | Non-transferable (no transfer API); leave/extension (§6.2); ledger + cap (§5.3, §6.2); day-wallet idempotency (§6.3); gate order + zones (§6.1); spa atomic locks (§6.4); arena holds/parent-child/split (§6.5); money/GST (ADR-010); audit (§8.2) |
| PO-DIR-01 three-gate rule enforced in API, UI, jobs, edge | PASS | ADR-013, §6.8 |
| ERDs for every module | PARTIAL | Core ERDs done (licensing, tenant-config, subscription, leave, arena, billing). Others are listed by table in §4.4 and detailed in each epic's first story. **Accepted** – the PO must add a "data model" task to the first story of each such epic. |
| Notification provider adapters (WhatsApp BSP vs direct, SMS aggregator) | PARTIAL | Pattern defined (§6.7); provider selection open → decide in EPIC-10 story 1 |

### 2.2 NFR → design response

| NFR | Design response | Verified by | Result |
|---|---|---|---|
| NFR-001 gate < 1 s | Edge decision Mode E (ADR-009) | **SPIKE S-1**, load + field test | CONCERN until S-1 |
| NFR-002 hold p95 < 300 ms, no double booking | Exclusion constraints (ADR-014) | Gatling QAS-2 | PASS (design) |
| NFR-004 dashboards < 3 s | Read models + MV + cache + replica (ADR-011) | Load test with 50k-member seed | PASS (design) |
| NFR-010/012 availability, RPO/RTO | Multi-AZ, PITR, cross-region copies, pilot-light DR | DR drill before GA | PASS (design) |
| NFR-011 offline 24 h | Edge snapshot + queue | Simulator offline scenarios | PASS (design) |
| NFR-020–029 security | §8; ADR-003, 006, 007, 008 | Threat model, scans, pen test | PASS (design) |
| NFR-023 tenant isolation | RLS + scoping + ADR-018 | Cross-tenant test suite | PASS (design) |
| NFR-030 residency | ADR-020 (Indian provider VMs) | **SPIKE S-4** (self-managed services on the chosen provider) | CONCERN |
| NFR-064 licence freshness ≤ 5 min | Event-evicted caches (ADR-013) | Integration test | PASS (design) |
| NFR-080 cost ≤ 15% of the lowest tier | ≈ ₹600/location/month at 300 locations (§11.5) | Needs LQ-1 pricing | CONCERN |

### 2.3 Cross-document consistency findings

| # | Finding | Documents | Resolution / owner |
|---|---|---|---|
| C-1 | **Offline dynamic QR** is under-specified. PRD FR-178 says the QR rotates every 30 s with replay protection; UX (UXQ-4) assumes an offline QR valid ≤ 24 h; architecture §6.1/§8.1 mentions a "device-bound key" and verification at the edge, but does not define key enrolment or how the edge learns the member's public key. | PRD, UX, Arch | Architect writes ADR-019 "Dynamic QR scheme" in EPIC-07 story 1 (proposal: per-member device keypair registered at PWA login; public key in the edge snapshot; TOTP-style signed payload; the edge keeps a replay cache). |
| C-2 | Build prompt Part A names **Auth.js** for the BFF; the architecture uses Spring Cloud Gateway (ADR-006). | Prompt, Arch | Product owner acknowledgement (§5). |
| C-3 | Build prompt names **Redis**; the architecture uses Valkey (ADR-015). | Prompt, Arch | Product owner / legal acknowledgement (§5). |
| C-4 | Build prompt Part A has no **platform-console** zone or **licensing** module; they were added for PO-DIR-01. | Prompt, PRD, UX, Arch | Acknowledge; update Part A of the build prompt so later agents see them (§5). |
| C-5 | PRD release plan starts EPIC-06 early, but EPIC-07 depends on SPIKE S-1 results (decision mode). | PRD §8.3, ADR-009 | PO schedules S-1 inside EPIC-06 sprint 1. |
| C-6 | The architecture adds **Argo CD + Argo Rollouts** (not in Part A). | Arch §11.2 | Optional; the tech lead decides at EPIC-00 (ASSUMPTION flagged). |
| C-7 | The PRD lists ~25 analytics events (§10.2); the architecture's event catalogue covers the domain events, but **UI events** (`frontdesk.sale_completed`, `pwa.*`) need a front-end analytics sink. | PRD, Arch | Use the OTel browser SDK → collector → Loki/metrics. Detail in an EPIC-17 story. |
| C-8 | UX `/k` self-service kiosk with leave-cancel OTP needs a device-bound kiosk session (not a staff login). | UX §5.6, Arch §7.2 | Add a Keycloak client "kiosk" with device credentials – story in EPIC-07. |

No contradictions were found in domain rules between the BRD-derived decisions (PRD §2.1) and the architecture.

## 3. Technical spikes (must complete before the dependent epic)

| ID | Spike | Time-box | Blocks | Pass criteria | Fallback |
|---|---|---|---|---|---|
| **S-1** | eSSL/ZKTeco ADMS real-time push + relay control latency, offline backlog, firmware matrix (2 models + turnstile) | 1 sprint, in EPIC-06 | EPIC-07 | p95 scan → relay < 700 ms in Mode E; backlog replay correct after 24 h offline | Mode D default (ADR-009); PM reduces the gate-message UX |
| **S-2** | Keycloak Organizations at scale + custom mobile-OTP authenticator + organisation claim in tokens | 1 week, EPIC-01 | EPIC-01, EPIC-03 (member login), EPIC-18 | 1,000 orgs / 100k users; login p95 < 1 s; OTP SPI works with the notification API | Realm-per-tenant for large tenants only; or member OTP login handled by the BFF with token exchange |
| **S-3** | Nginx + backend-hosted session + 2 Next.js zones + SSE + `X-User-Context` + CSRF + hard-navigation timing | 1 week, EPIC-00 | All front-end epics | Login once, navigate across zones, session validated server-side; frame visible < 1 s after a cross-zone navigation | Better Auth in a dedicated auth zone (ADR-006 plan B) |
| **S-4** | Self-managed PostgreSQL 18 HA (Patroni, PgBouncer, pgBackRest PITR, `btree_gist`, RLS), Valkey Sentinel, S3-compatible storage with object lock and Vault on the chosen Indian provider, incl. cross-site replication to the DR site (ADR-020) | 3 days, EPIC-00 | EPIC-00 infra | Failover < 60 s, PITR restore proven, DR replica lag < 1 h | PostgreSQL 17; MinIO instead of provider storage |
| **S-5** | The backend (core.war) handles OIDC login and sessions as a WAR on Tomcat 11 behind Nginx `auth_request` (ADR-021) | 2 days, EPIC-00 | S-3, EPIC-00 | Login, session in Valkey, CSRF, logout work; auth_request round trip p95 < 20 ms | Boot 4.1 if a Boot 4.2 incompatibility appears |

## 4. External / business dependencies

| Dependency | Needed by | Blocks | Status |
|---|---|---|---|
| **PRD and UX approval** (incl. decisions D-01..D-23, P-01..P-09) | Before any code | Everything | Open |
| Acknowledge build-prompt deviations (§5) | Before EPIC-00 | EPIC-00 | Open |
| Indian VM provider and account (ADR-020) | EPIC-00 sprint 1 | Infra (S-4, dev environment) | Open |
| Pilot tenants: device brand (Q9), venue layouts (Q17) | EPIC-06 / EPIC-12 | S-1 hardware, arena model validation | Open |
| Test hardware: 2 eSSL/ZKTeco face terminals, turnstile relay or IO module, mini-PC | EPIC-06 sprint 1 | S-1 | Open |
| Razorpay merchant/partner set-up, Route agreement (D-19) | EPIC-09 | Live payments (sandbox OK to start) | Open |
| Tax adviser: SACs and GST timing (GAP-41/42) | EPIC-09 | Invoice rules (data-driven, so build can start) | Open |
| Legal: DPDP consent, minors, erasure vs audit, credit-wallet / PPI, merchant of record | EPIC-03, EPIC-09 | Go-live | Open |
| DLT entity, header and templates; WhatsApp Business verification + INR billing (deadline 31 Dec 2026) | EPIC-10 | Live messaging (sandbox OK to start) | Open – **time-sensitive** |
| Licence price book (LQ-1) and billing tool (LQ-7) | EPIC-20 (pricing data), M2 | Commercial launch | Open |
| Local pool regulation values (Q21) | Pool go-live | Pool opening (build not blocked) | Open |

## 5. Build-prompt deviations needing acknowledgement

| # | Deviation | Why | Decision record |
|---|---|---|---|
| DEV-1 | Backend-hosted session behind Nginx (no gateway) instead of Auth.js | Auth.js v5 never reached GA (research H-3); product owner removed the gateway (1 Dec 2026) | ADR-021 (supersedes ADR-006) |
| DEV-2 | Valkey instead of Redis | Licence risk (Redis 8 AGPL/SSPL/RSAL) | ADR-015 |
| DEV-3 | New `licensing` module, EPIC-20, `platform-console` zone | PO-DIR-01 | ADR-013, ADR-017 |

**Action:** update Part A of [bmad-build-prompt.md](bmad-build-prompt.md) after acknowledgement, so every later agent session works from the corrected stack.

## 6. Readiness by epic (after PRD/UX approval)

| Epic | Ready? | Gate |
|---|---|---|
| EPIC-00 Foundation | **Ready** after §5 acknowledgement + VM provider account | S-3, S-4, S-5 run inside it |
| EPIC-01 Identity/RBAC/audit | Ready after S-2 | – |
| EPIC-02 Config | Ready | – |
| EPIC-20 Licensing | Ready (pricing data can be placeholder) | – |
| EPIC-03 Members | Ready after S-2; legal review before go-live | – |
| EPIC-10 Notifications | Ready (sandbox providers) | Live: DLT/WhatsApp registration |
| EPIC-04 Catalogue | Ready | – |
| EPIC-09 Billing | Ready (sandbox gateway, data-driven tax) | Live: Razorpay + tax adviser |
| EPIC-05 Subscriptions | Ready | Decisions D-05..D-12 signed off |
| EPIC-06 Devices | Ready (hardware needed for S-1) | Hardware |
| EPIC-07 Access | **Blocked** until S-1 + ADR-019 (QR) | S-1 |
| EPIC-08 Leave | Ready after EPIC-05/07 | – |
| EPIC-18 Member PWA | Ready after S-2/S-3 | – |
| EPIC-17 Reports | Ready (incremental per source epic) | – |
| EPIC-11 Thermal | Ready | Owner-confirmed capacities at onboarding |
| EPIC-12 Arena | Ready | Pilot venue layout validation (Q17) |
| EPIC-14a Pool | Ready to build | Q21 values before go-live |

## 7. Next steps

1. **Product owner:** approve the PRD and UX spec (or send changes), acknowledge DEV-1..3, choose the Indian VM provider (ADR-020), and start the external registrations (DLT, WhatsApp, Razorpay) now, because they have lead times.
2. **PO agent (`bmad-agent-po`):** shard the PRD and architecture; create EPIC-00, 01, 02 and 20 stories first using the Part D template; produce `docs/sprint-plan.md` and the traceability matrix. Include S-1..S-5 as spike stories, and a "data model" task in the first story of each epic without an ERD.
3. **Architect:** write ADR-019 (dynamic QR) before EPIC-07, and the threat model as EPIC-00 story 1.

> **Update 1 Dec 2026 (PO-DIR-02):** deployment changed to Tomcat 11 + Nginx on Linux VMs at a local Indian provider, no Kubernetes (ADR-020, supersedes ADR-016). Spikes S-4 and S-5 were rewritten; foundation stories 1.1, 1.2, 1.3, 1.5 and 1.6 need re-approval.
> **Update 1 Dec 2026:** no Docker and no Kubernetes for now; tests use native services instead of Testcontainers. Database is plain PostgreSQL 18 (pgvector removed for now). Foundation story 1.4 also needs re-approval.
> **Update 1 Dec 2026 (ADR-021):** no separate gateway; Nginx proxies straight to the backend, which hosts login and sessions. S-3 and S-5 rewritten.
> **Update 1 Dec 2026 – approvals received:** the product owner wrote "I approve PRD v0.1, UX v0.1 and DEV-1 to DEV-3". Guardrail 1 is met for PRD, UX and DEV-1–DEV-3. Remaining gates: local toolchain for 1.1/1.3 (JDK ≥ 25.0.5.1, Keycloak, PostgreSQL 18, Valkey on Windows, trusted local certificate), the Indian VM provider for 1.2/1.6, spikes S-1–S-5, external registrations.
> **Update 1 Dec 2026 (ADR-022, PO-DIR-03):** no VMs for now – deployment target is the local PC's Tomcat and Nginx. The Indian VM provider is no longer a blocker; story 1.2 is parked and 1.6 re-targeted to the local PC. Production-only NFRs (99.5%, RPO/RTO, load) wait for a hosting decision.
> **Update 1 Dec 2026 (ADR-023, PO-DIR-04):** no Keycloak, no TLS and no Valkey for now. The backend owns sign-in; sessions live in PostgreSQL; Nginx serves HTTP on 127.0.0.1 only. MFA (FR-041) is deferred as **DEV-4**. **Go-live blocker:** TLS, MFA, the identity-provider decision and a shared cache must return in the end refactor before any network or production use. Spike S-2 is parked. The only local prerequisite left for 1.1/1.5/1.6 is PostgreSQL 18 (JDK ≥ 25.0.5.1 recommended).
