# BMAD Build Prompt – Gym, Spa, Sauna & Sports Arena Platform

> **How to use this file**
> 1. Create an empty Git repository and install BMAD there: `npx bmad-method install` (choose the BMad Method module and your AI tool, e.g. Claude Code). Requires Node.js 20+.
> 2. Copy the BRD into the repository and convert it to Markdown so agents can read it:
>    `pandoc "C:\Users\user\Downloads\Gym_Spa_Sauna_Sports_Arena_BRD_v3.docx" -t gfm -o docs/brd.md`
> 3. Paste **Part A (Master Context)** at the start of **every** BMAD agent session. Then paste the phase prompt from **Part B** for the agent you are running.
> 4. Start a **fresh chat for each workflow** (BMAD recommendation, avoids context overflow). If a command name differs in your BMAD version, run `/bmad-help` and use the equivalent workflow.
> 5. Do not let any agent start the next phase until the previous phase's output is reviewed and saved in `docs/`.

---

## PART A – MASTER CONTEXT (paste into every agent session)

```text
You are working on a greenfield product using the BMAD Method (Analysis → Planning →
Solutioning → Implementation). Act strictly as the BMAD agent I invoke, produce the
artifacts that agent owns, and save them under docs/.

PRODUCT
A multi-tenant SaaS platform for gyms, spas, saunas and multi-sport arenas
(swimming pools, cricket pitches / nets, tennis, badminton, basketball, etc.), built
for India first (INR, GST, UPI, DPDP Act 2023, TRAI DLT SMS) and usable worldwide.

SOURCE OF TRUTH
docs/brd.md (converted from Gym_Spa_Sauna_Sports_Arena_BRD_v3.docx, 17 sections +
2 appendices). Every requirement, story and test you write MUST trace to a BRD
section (e.g. "BRD 7.5", "BRD 11.3"). Do not invent features. If something is
missing or conflicting, add it to an "Assumptions & Questions" list, use the BRD's
recommended default from Section 17.2, and flag it clearly.

MANDATORY TECHNOLOGY (use the latest GA patch of each; verify before pinning)
Backend
- Java 25 (LTS), Spring Boot 4.x, Spring Framework 7, Spring Modulith 2.x
- Modular monolith ("modulith"): one deployable, strictly isolated modules,
  checked by Spring Modulith ApplicationModules.verify() and ArchUnit in CI
- Gradle (Kotlin DSL) multi-project or Maven, with version catalog / BOM
- PostgreSQL 17+ (one database, one schema per module, no cross-module joins),
  Flyway migrations, Spring Data JPA for writes, jOOQ or SQL views for reports
- Redis for cache, rate limiting, OTP throttling and short-lived slot holds
- Spring Modulith event publication registry (transactional outbox); externalize
  selected events to Kafka or RabbitMQ only when needed
- Virtual threads enabled; Java records for DTOs/value objects; MapStruct
- Keycloak (OIDC/OAuth 2.1) for identity; Spring Security resource server;
  method security; branch/tenant scoping (ABAC on top of RBAC)
- OpenAPI 3.1 contract-first (springdoc), RFC 9457 Problem Details for errors
- Testing: JUnit 5, AssertJ, native test services (embedded/local PostgreSQL, Valkey, Keycloak –
  no Docker for now, ADR-020; Testcontainers later), Spring Modulith @ApplicationModuleTest,
  Scenario API for event tests, ArchUnit, PIT mutation tests for domain rules,
  contract tests (Spring Cloud Contract or Pact), Gatling or k6 for load
Frontend
- Next.js 16 (App Router), React 19, TypeScript strict mode
- Micro-frontends using Next.js MULTI-ZONES (the officially documented approach;
  do not use Module Federation): each zone is an independent Next.js app serving
  its own path prefix, with its own assetPrefix, routed through one domain
- pnpm + Turborepo monorepo; shared packages: design system (Tailwind + shadcn/ui,
  design tokens, Storybook), generated OpenAPI clients, auth helpers, i18n (en, hi)
- Auth across zones (ADR-021): no separate gateway – Nginx reverse-proxies the zones and the backend; the
  backend (identity-access) does OIDC login with Keycloak and holds the session,
  session in httpOnly, Secure, SameSite cookie on the shared domain (no tokens in
  localStorage); every zone validates the session server-side
- TanStack Query, Zod, react-hook-form; Playwright e2e; Vitest + Testing Library
- WCAG 2.2 AA; member experience as an installable PWA
Edge / devices
- "Edge Gateway": a small separate Java 25 service installed at each branch that
  talks to biometric terminals, turnstiles, floodlight / sauna controllers, keeps an
  offline whitelist (24 h) and syncs events with original timestamps (BRD 5.3)
- Vendor-neutral Device Adapter interface (ZKTeco/eSSL PUSH, Suprema BioStar 2,
  Hikvision ISAPI) and a Device SIMULATOR that emits scripted events for every
  biometric edge case in BRD 5.3
Platform
- Deployment (PO-DIR-02, ADR-020): backend WARs on external Tomcat 11, frontend Next.js (Node)
  servers behind Nginx (reverse proxy + static assets), Linux VMs at a local Indian
  provider – no Kubernetes; Ansible (Terraform only if the provider supports it),
  GitHub Actions (or GitLab CI); local dev: Tomcat 11.0.27 + Nginx 1.30.5 on Windows,
  data residency in India, OpenTelemetry + Prometheus + Grafana + Loki + Tempo

BACKEND MODULES (bounded contexts – refine in Architecture, do not merge)
identity-access, tenant-config, member, catalog (plans, entitlements, rate cards),
subscription (lifecycle, extension ledger, day-wallet), leave, access-control
(gate decisions, zones), device-integration, billing-payments (GST invoices,
payments, refunds, wallet, split payment), notification (OTP, SMS-DLT, WhatsApp,
e-mail, push), spa, thermal (sauna/steam), arena (sports, facilities, bookable units,
bookings, pricing), academy-events, crm-retention, staff (rosters, staff attendance,
commission), reporting (read models), audit.
Rules: modules talk only through their public API package or domain events; no
module reads another module's tables; every cross-module side effect is an event.

FRONTEND ZONES (micro-frontends)
shell (login, navigation, owner dashboard), front-desk (registration, sales,
check-in, leave on behalf), members-admin, billing, access-attendance,
spa-sauna, arena (booking grid, rate cards, academies, pool), reports,
settings-config (tenant, branch, plans, RBAC), member-portal PWA (self-service,
QR entry, leave with OTP, bookings, split-payment links).

CRITICAL DOMAIN RULES (must be enforced in the domain layer and tested)
1. Subscriptions are non-transferable (BRD 6.1).
2. Leave: min 14 continuous days (configurable), future start, OTP-confirmed,
   eligible plans only; entry attempt during active leave → deny, then cancel by OTP;
   extension = actual days absent if ≥ minimum; family leave is plan-level and any
   family member's gym entry cancels it (BRD 7, 8).
3. Extensions are ledger entries, never direct end-date edits; hard cap e.g. yearly
   = start + 15 months; goodwill limits per role with approval above limit (BRD 8).
4. Day-wallet: one voucher per calendar day of attendance (branch local time),
   idempotent across offline sync and re-entries; deferred revenue (BRD 6.6).
5. Gate decision order and < 1 s response (BRD 5.2); zone-based access: arena /
   pool entry does NOT cancel gym leave (BRD 7.2, 11.8).
6. Spa booking locks therapist + room + equipment atomically (BRD 9.2).
7. Arena: configurable Branch → Sport → Facility → Bookable unit; parent/child
   resource conflicts; atomic slot holds; member / guest / PAYG rate cards by time
   band; split payment with hold expiry (BRD 11).
8. All money in INR minor units (paise) or BigDecimal with explicit rounding;
   GST split CGST/SGST/IGST; invoices numbered per financial year (BRD 12).
9. Every override, refund, manual check-in, extension and config change is written
   to an append-only audit log (BRD 2.2, 16).

QUALITY BAR
- Follow industry practice: OWASP ASVS Level 2, OWASP Top 10 and API Security
  Top 10, 12-factor, trunk-based development, Conventional Commits, ADRs.
- Write in clear, simple English. Use numbered IDs everywhere (FR-, NFR-, EPIC-,
  STORY-, AC-, EC-, ADR-, RISK-) so artifacts can be traced end to end.
- Mark every assumption with "ASSUMPTION:" and every open item with "QUESTION:".
```

---

## PART B – PHASE PROMPTS (one BMAD agent per fresh chat)

### Phase 1 – Analysis · Analyst agent (`/analyst`, then the project-brief / research workflows)

```text
Read docs/brd.md fully. Produce:
1. docs/project-brief.md – problem, target users and personas (owner, manager,
   receptionist, trainer, therapist, coach, lifeguard, attendant, member, guest,
   PAYG player, corporate/academy client), goals, success metrics (from BRD 1.2 and
   14), MVP / Phase 1.5 / Phase 2 scope (BRD 17.3), constraints (India compliance).
2. docs/domain-glossary.md – every BRD term (BRD 1.5) plus any new ones.
3. docs/requirements-gaps.md – list every gap, conflict or ambiguity you find in the
   BRD, the 21 open questions (BRD 17.2) with the recommended default you will
   assume, and the risk if the default is wrong.
4. docs/research/technical-research.md – confirm current GA versions and known
   issues for Java 25, Spring Boot 4, Spring Modulith 2, Next.js 16 multi-zones,
   Keycloak, biometric SDKs (ZKTeco/eSSL, Suprema, Hikvision), Indian payment
   gateways (Razorpay/PayU/Cashfree with UPI AutoPay), WhatsApp Business API, DLT SMS.
Do not design the architecture yet.
```

### Phase 2 – Planning · PM agent (`/pm` → create PRD)

```text
Using docs/project-brief.md, docs/brd.md and docs/requirements-gaps.md, create
docs/prd.md containing:
- Functional requirements FR-001… grouped by module, each with BRD trace, priority
  (MoSCoW) and phase (MVP / 1.5 / 2).
- Non-functional requirements NFR-001… with measurable targets from BRD 16
  (gate decision < 1 s on-device / < 2 s server, dashboards < 3 s at 50k members,
  99.5% availability, offline gate 24 h, RPO 1 h / RTO 4 h, 1,000+ tenants), plus
  security, privacy, accessibility, observability and cost targets.
- Configuration catalogue: every configurable parameter from BRD 3.1 with default,
  level (platform / tenant / branch / plan / facility) and validation rules.
- RBAC: roles and permission matrix from BRD 2.3 converted to atomic permissions
  (e.g. member.create, leave.cancel.onBehalf, goodwill.grant, booking.price.override)
  with scope (tenant, branch, own) and approval limits.
- Epic list (use the epic catalogue in Part C as the starting point), MVP cut line,
  release plan with milestones and dependencies, risks (RISK-…) with mitigations.
- Success metrics and analytics events to instrument.
```

### Phase 2 – Planning · UX Designer agent (`/ux-designer` → create UX / front-end spec)

```text
Create docs/ux-spec.md:
- Information architecture per micro-frontend zone (Part A list) and the URL path
  prefix each zone owns.
- Key user journeys with step-by-step flows (Mermaid): walk-in registration + sale +
  biometric enrolment; gate check-in with each deny reason; member leave apply and
  cancel by OTP; spa couples booking; sauna slot booking; arena booking grid with
  split payment; owner daily dashboard; month-end reports.
- Screen inventory with wireframe descriptions, empty / loading / error states,
  front-desk speed targets (sale + registration < 3 minutes, BRD 16).
- Design system: tokens, components, accessibility (WCAG 2.2 AA), English + Hindi,
  mobile-first member PWA, kiosk mode for the gate / front-desk screen.
```

### Phase 3 – Solutioning · Architect agent (`/architect` → create architecture)

```text
Create docs/architecture.md and docs/adr/ADR-*.md. Include:
1. C4 diagrams (Mermaid): context, containers (modulith, edge gateway, device
   simulator, Keycloak, PostgreSQL, Redis, broker, Next.js zones, BFF, payment /
   SMS / WhatsApp providers), and component view of every module.
2. Module design: public API package, events published / consumed (event catalogue
   with payload schemas and versioning), owned tables, invariants. Show the
   Spring Modulith package layout and the verify() / ArchUnit rules.
3. Data model: ERD per module, multi-tenancy strategy (tenant_id on every row +
   PostgreSQL Row-Level Security, branch scoping), audit columns, soft delete policy,
   money and time handling (UTC storage, branch time zone for "calendar day").
4. Key designs with sequence diagrams: gate decision path and offline sync;
   leave lifecycle and extension ledger; day-wallet voucher idempotency;
   spa multi-resource locking; arena atomic slot hold, parent/child conflicts,
   split-payment hold expiry; payment webhooks (idempotency keys, out-of-order
   events, reconciliation); OTP service (rate limits, replay protection).
5. Frontend architecture: Next.js multi-zones routing, shared design system,
   BFF and session sharing across zones, generated API clients, caching strategy,
   feature flags, error boundaries, performance budgets.
6. Security architecture (see Part E), observability (Part F), performance and
   profiling approach (Part F), reporting architecture (CQRS read models fed by
   module events, materialized views, exports) (Part G).
7. Deployment: environments (dev, test, staging, prod), Tomcat/Nginx VM topology (ADR-020),
   blue-green / canary, database migration strategy (expand → migrate → contract),
   backup / DR, cost estimate.
8. Required ADRs at minimum: modulith vs microservices; module boundaries; multi-
   tenancy + RLS; event outbox and broker choice; Next.js multi-zones vs Module
   Federation; BFF auth; Keycloak; biometric matching on-device vs server; edge
   gateway offline design; money representation; reporting store; API versioning.
9. Source tree for the monorepo (Part H) and coding standards.
Then run the implementation-readiness check and list anything blocking.
```

### Phase 4 – Implementation · Scrum Master / Product Owner (`/sm` → sprint planning, create stories)

```text
Shard the PRD and architecture, then create docs/epics/EPIC-xx.md and
docs/stories/STORY-xx.yy.md for the MVP epics first. Every story MUST use the story
template in Part D and be a thin vertical slice (backend + API + UI + tests)
deliverable in ≤ 3 days. Produce docs/sprint-plan.md: 2-week sprints, capacity
assumptions, dependency order (foundation → identity/RBAC → config → member →
catalog → subscription → access-control → billing → leave → reports → spa/sauna →
arena), and a traceability matrix BRD section → FR → STORY → test cases.
```

### Phase 4 – Implementation · Developer agent (`/dev` → dev-story, one story per chat)

```text
Implement only the story I give you. Rules:
- Read the story, architecture and coding standards first. If the story is not
  "Ready" (Part D Definition of Ready), stop and say what is missing.
- Test-first: write failing tests for every acceptance criterion and edge case,
  then implement. Domain rules live in the domain layer, not controllers or UI.
- Respect module boundaries; publish events instead of calling other modules'
  internals; run ApplicationModules.verify() and ArchUnit.
- Flyway migration per change (backward compatible), OpenAPI updated, generated
  client regenerated, UI built from the design system, i18n keys added.
- Security: authorization check on every endpoint and every query (tenant + branch
  scope), input validation, no secrets or PII in logs.
- Observability: structured logs with correlation ID, metrics and trace spans for
  the new path.
- Update the story's Dev Notes, file list and change log. Do not mark it Done;
  hand over to QA.
```

### Phase 4 – Implementation · QA / Test Architect agent (`/qa` → review story)

```text
For the story given: build a risk profile, check that every AC and edge case has an
automated test at the right level (unit / module / contract / e2e / load), run a
requirements-trace (BRD → FR → AC → test), assess NFRs (security, performance,
reliability, maintainability), review code quality and module boundaries, and give
a gate decision PASS / CONCERNS / FAIL with reasons in docs/qa/gates/.
For high-risk stories (gate, leave/extension, day-wallet, payments, bookings, RBAC)
also require: concurrency tests, idempotency tests, mutation score ≥ 70% on domain
rules, and a negative security test per role.
```

---

## PART C – EPIC CATALOGUE (starting point for the PM and SM)

| Epic | Name | BRD | Phase | Example stories (titles only – SM expands them) |
|---|---|---|---|---|
| EPIC-00 | Engineering foundation | 16, Part H | MVP | Monorepo + CI pipeline; modulith skeleton with verify(); Next.js shell + one zone; Keycloak realm; native test services (no Docker) base; observability stack; security scanning in CI |
| EPIC-01 | Identity, RBAC & audit | 2 | MVP | Staff sign-in with MFA for owner; permission model & custom roles; branch scoping; approval limits; append-only audit log; masked PII |
| EPIC-02 | Tenant, branch & configuration | 3 | MVP | Tenant onboarding; branch hours/time zone; configuration catalogue with validation and effective-dated values |
| EPIC-03 | Member registration & consent | 4 | MVP | Register with mobile OTP; duplicate detection; PAR-Q and consents; minor with guardian OTP; data export & deletion (DPDP) |
| EPIC-04 | Catalogue, plans & entitlements | 6 | MVP | Create plan with versioned price; family plan; flexi day-pack; day-wallet plan; entitlements and bundles |
| EPIC-05 | Subscription lifecycle | 6, 8 | MVP | Sell & activate; stacking renewal; upgrade pro-rata; extension ledger & hard cap; goodwill with approval; compensation bulk extension |
| EPIC-06 | Biometric & device integration | 5.3–5.4 | MVP | Device adapter SPI; ZKTeco/eSSL adapter; edge gateway offline whitelist + sync; device simulator with all edge cases; enrolment with quality + de-dup |
| EPIC-07 | Access control & attendance | 5 | MVP | Gate decision engine; zones; manual check-in with reason; debounce & anti-passback; auto check-out; staff attendance & shifts |
| EPIC-08 | Leave (freeze) | 7 | MVP | Apply leave with OTP; schedule/activate/complete; gate-on-leave rule; cancel by OTP; family leave; leave fee & reasons |
| EPIC-09 | Billing & payments | 12 | MVP | GST invoice & numbering; payment gateway + UPI AutoPay; part payment & dues; refunds & credit notes; cash closing; expenses |
| EPIC-10 | Notifications & reminders | 12.2 | MVP | Template management (DLT / WhatsApp); expiry reminder scheduler; OTP service with throttling |
| EPIC-11 | Thermal facilities (sauna) | 10 | MVP | Facility set-up; capacity slot booking; door entitlement check; session timer; safety declaration; hygiene & temperature logs |
| EPIC-12 | Sports arena – set-up & booking | 11.1–11.3 | MVP | Sport/facility/bookable-unit config; parent/child resources; booking grid; atomic hold; rate cards; member/guest/PAYG checkout |
| EPIC-13 | Arena – payments, packages, policies | 11.4, 11.8 | 1.5 | Split payment with hold expiry; hour packs; cancellation tiers; weather closure credit; recurring & block bookings; equipment rental |
| EPIC-14 | Pool & academies | 11.5–11.6 | 1.5 | Lanes & sessions; lifeguard roster gate; water-quality logs; swim lessons & make-ups; coaching batches; tournaments (Phase 2) |
| EPIC-15 | Spa | 9 | 1.5 | Service catalogue; multi-resource booking; couples booking; deposits & no-show; intake forms; therapist commission; retail POS; gift cards |
| EPIC-16 | CRM & retention | 13 | 1.5 | Leads & trial passes; at-risk tiers; automated triggers; staff call list; NPS |
| EPIC-17 | Reporting & dashboards | 14 | MVP→1.5 | Read-model pipeline; owner dashboard; membership, revenue, deferred revenue, P&L, attendance, leave, access exceptions, spa, sauna, arena, pool reports; exports & scheduled e-mails |
| EPIC-18 | Member portal (PWA) | 13.2 | MVP→1.5 | Dynamic QR entry; plan & wallet balance; leave; bookings; invoices; split-payment pay page |
| EPIC-19 | Integrations (Phase 2) | 9.6, 11.7 | 2 | Hotel PMS; aggregator channel sync; sauna / lighting IoT; accounting export |

---

## PART D – STORY TEMPLATE AND QUALITY BAR

```markdown
# STORY-<epic>.<n>: <short title>
Status: Draft | Ready | In Progress | Review | Done
Epic: EPIC-xx · BRD trace: <sections> · FR trace: <FR ids> · Phase: MVP/1.5/2
Priority: Must/Should/Could · Estimate: S/M/L (≤ 3 days)

## User story
As a <role>, I want <capability>, so that <benefit>.

## Business rules
BR-1 … (quote/paraphrase the BRD rule and its configurable parameters with defaults)

## Acceptance criteria (Gherkin – happy, alternate and negative paths)
AC-1 Given … When … Then …
AC-2 …

## Edge cases & scenarios
EC-1 <scenario> → <expected behaviour>   (concurrency, idempotency, offline,
time zone / day boundary, month-end and leap year, limits and caps, invalid input,
permission denied, external provider failure / timeout / duplicate webhook)

## RBAC
| Permission | Roles allowed | Scope (tenant / branch / own) | Approval limit |

## Design notes
API (method, path, request/response, errors as RFC 9457) · Events published /
consumed · Data changes (Flyway) · UI zone and screens · Config parameters used

## Non-functional
Performance target · Security (threats from STRIDE, validation, audit entry) ·
Privacy (PII touched, consent) · Observability (logs, metrics, traces) · A11y

## Test plan
Unit · Module (@ApplicationModuleTest) · Contract · E2E (Playwright) · Load (if on
a critical path) · Security negative tests per role

## Definition of Ready
BRD trace ✔ · ACs testable ✔ · dependencies known ✔ · UX available ✔ · RBAC defined ✔

## Definition of Done
All ACs and ECs automated and green · coverage ≥ 80% lines on new domain code,
mutation ≥ 70% on rules · Modulith verify + ArchUnit pass · SAST/SCA/secret scan
clean (no new High/Critical) · OpenAPI and docs updated · audit + metrics in place ·
peer review + QA gate PASS · deployed to staging · feature flag set
```

### Worked examples (the SM must match this level of detail)

**STORY-08.1 – Member applies for leave with OTP** (BRD 7.2, 7.4, 8.2)
- AC-1 Given an active yearly plan and leave-eligible status, when the member selects 20 continuous days starting tomorrow and enters a valid OTP within 5 minutes, then the leave is `Scheduled`, the expected new end date is shown, and a confirmation message is sent.
- AC-2 Given 10 days selected, then the request is rejected with "Minimum leave is 14 continuous days".
- AC-3 Given the extension would pass the hard cap, then the capped end date is shown and the member must confirm.
- AC-4 Given 3 wrong OTPs, then the request is locked for 15 minutes and an audit event is written.
- EC: back-dated start; overlap with an existing leave; plan expires during the leave; monthly plan (not eligible); OTP resent more than 3 times in an hour; two devices submitting at once (idempotency key); member on a family plan who is not the primary member.

**STORY-07.3 – Gate denies entry during active leave and offers cancellation** (BRD 5.2, 7.5, 7.7)
- AC-1 Given an active leave, when the member scans on the gym gate, then entry is denied in < 1 s with the leave message and reason code `ON_LEAVE`.
- AC-2 When the member confirms cancellation by OTP, then the status is `Cancelled by entry`, the extension is calculated on days absent (≥ 14 → credited, < 14 → none), and the next scan is allowed.
- AC-3 Given a family plan, when a dependant enters the gym, then the leave is cancelled for all members.
- AC-4 Given the scan is at the **arena or pool zone** for a paid booking, then the gym leave is NOT cancelled.
- EC: device offline (whitelist must carry leave status; decision synced later); scan at 23:59 vs 00:01 branch time; duplicate scans inside the debounce window.

**STORY-12.5 – Book an arena slot with an atomic hold and customer-type pricing** (BRD 11.2, 11.3, 11.8)
- AC-1 Given badminton court 3 is free at 19:00, when a PAYG user selects it, then a 10-minute hold is created and the peak PAYG price + GST is shown.
- AC-2 Given two users select the same slot at the same moment, then exactly one hold succeeds; the other sees alternatives.
- AC-3 Given a full turf is booked, then both half-turf units are unavailable for that time, and the reverse.
- AC-4 Given a member with 2 free off-peak hours, then an off-peak booking is priced ₹0 and one hour is used; each guest adds the guest fee.
- EC: hold expires during payment (payment succeeds after expiry → auto-refund or re-hold if still free); payment webhook arrives twice; facility closed for maintenance after booking; booking window rules for members vs PAYG.

---

## PART E – SECURITY & VULNERABILITY MANAGEMENT (mandatory)

- **Standards:** OWASP ASVS 4.0.3/5.0 Level 2, OWASP Top 10, OWASP API Security Top 10, CIS benchmarks for Linux, Tomcat, Nginx and PostgreSQL (ADR-020), India DPDP Act 2023, CERT-In incident reporting (6 hours), PCI DSS scope kept minimal (no card data stored; use gateway tokenization / hosted checkout, SAQ-A).
- **Threat modelling:** STRIDE per epic, kept in `docs/security/threat-model.md`, updated when a story changes trust boundaries (gate, edge gateway, payments, OTP, biometric data, file uploads).
- **Identity & access:** Keycloak with MFA for owner/manager/admin; short-lived access tokens; refresh-token rotation; deny-by-default authorization; RBAC permissions + ABAC tenant/branch scope enforced in the API **and** in PostgreSQL RLS; time-boxed, audited support access for Platform Admin.
- **Data protection:** TLS 1.2+ everywhere (mTLS between edge gateway and cloud); AES-256 at rest; field-level encryption for mobile, ID numbers and health data (Vault transit or pgcrypto); biometric templates in a separate encrypted store, never exported; masked Aadhaar only; data retention and deletion jobs per BRD 4.2 and 16.
- **App security:** input validation (Bean Validation + Zod), output encoding, strict CSP, HSTS, CSRF protection on BFF, SameSite cookies, SSRF protections on webhooks, file-upload type/size checks and malware scan, rate limiting (login, OTP, booking holds), idempotency keys on all payment and booking writes, signed and verified webhooks, replay protection for dynamic QR.
- **Audit:** append-only, hash-chained audit table; tamper alerts; 7-year retention.
- **Supply chain & pipeline (every PR and nightly):** SAST (CodeQL or Semgrep), SCA (OWASP Dependency-Check / Snyk / Grype), secret scanning (gitleaks), IaC scanning (Checkov / tfsec), container scanning (Trivy), DAST (OWASP ZAP baseline on staging), SBOM (CycloneDX) per build, signed images (cosign), Renovate/Dependabot for updates, SLSA level 2 provenance.
- **Vulnerability SLAs:** Critical 7 days, High 30 days, Medium 90 days, Low next planned release; exceptions need a recorded risk acceptance by the Owner. Monthly vulnerability report; external penetration test before go-live and yearly.
- **Incident response:** runbook, on-call, breach notification process (DPDP + CERT-In), forensic log retention.

## PART F – PERFORMANCE, PROFILING & OBSERVABILITY

- **SLOs:** gate decision p95 < 1 s (on-device) / < 2 s (server); booking hold p95 < 300 ms; API p95 < 300 ms for reads, < 800 ms for writes; dashboards < 3 s at 50k members; Core Web Vitals LCP < 2.5 s, INP < 200 ms, CLS < 0.1.
- **Load tests (Gatling or k6) in CI on staging:** morning gate rush (5,000 check-ins/branch/day with peaks), slot-release burst (many users booking the same evening courts), month-end report runs, reminder batch jobs, payment webhook storms.
- **Profiling:** Java Flight Recorder always on in staging/prod with continuous profiling (e.g. Pyroscope or async-profiler flame graphs); check virtual-thread pinning, allocation hot spots, Hibernate N+1 (fail tests on N+1), `pg_stat_statements` and query plans for slow queries; connection-pool sizing; frontend bundle analysis and React profiler for heavy grids.
- **Observability:** OpenTelemetry traces across BFF → modulith → edge gateway; structured JSON logs with correlation, tenant and branch IDs (no PII); RED metrics per endpoint; business metrics (check-ins/min, denied by reason, biometric FRR per device, offline devices, bookings, payments failed); alerts with runbooks; error budgets.

## PART G – REPORTING & ANALYTICS

- CQRS read models in a `reporting` schema built from module events (never by querying other modules' tables); rebuildable from the event publication log.
- Implement every report in BRD 14.2: membership, renewals, churn and retention cohorts, revenue by plan/branch/mode/staff, **deferred revenue** (subscriptions, day-wallet, packages, gift cards), branch P&L, dues ageing, attendance heatmaps, leave and extension liability, goodwill by employee, access exceptions, spa (RevPATH, utilisation, no-show), sauna, arena (court-hour utilisation, revenue per court-hour, member/guest/PAYG mix), pool, CRM.
- Filters by date range, branch, plan, staff; Excel/PDF export; scheduled e-mail summaries; row-level security in every report; reconciliation tests that compare report totals with source ledgers.

## PART H – REPOSITORY STRUCTURE & ENGINEERING PRACTICES

```text
/docs            brd.md, project-brief.md, prd.md, ux-spec.md, architecture.md,
                 adr/, epics/, stories/, qa/, security/, runbooks/
/backend         Spring Boot 4 modulith (one Gradle module per bounded context
                 or packages per module), src/test with module tests
/edge-gateway    branch-side Java 25 service + device adapters
/device-simulator scripted biometric/turnstile simulator (all BRD 5.3 cases)
/frontend
  /apps          shell, front-desk, members-admin, billing, access-attendance,
                 spa-sauna, arena, reports, settings-config, member-portal
  /packages      ui (design system), api-client (generated), auth, i18n, config
/infra           ansible (roles + inventories), nginx and tomcat config templates,
                 terraform (only if the provider supports it), observability stack
/tests           e2e (Playwright), load (Gatling/k6), contract
```

- Trunk-based development with short-lived branches, Conventional Commits, PR template linked to STORY ID, mandatory review, protected main.
- Quality gates in CI: build, unit + module + contract tests, Modulith verify, ArchUnit, SonarQube quality gate (no new bugs/vulnerabilities, coverage ≥ 80% on new code), mutation tests on domain modules, Lighthouse CI budgets, all security scans from Part E.
- Feature flags (OpenFeature with Unleash/Flagsmith) for every phased capability; configuration validated at start-up; secrets only from Vault.
- API: versioned paths (`/api/v1`), cursor pagination, ETags for concurrency, idempotency keys, consistent Problem Details error codes.
- Database: backward-compatible migrations, no destructive change without expand/contract, seed data for demo tenant, anonymised test data only.
- Documentation as code: ADRs, generated API docs, Spring Modulith generated module diagrams (Documenter), runbooks.

---

## PART I – GUARDRAILS FOR ALL AGENTS

1. Never write code before the PRD, UX spec and architecture are approved and the readiness check passes.
2. Never invent business rules; trace to the BRD or record an ASSUMPTION/QUESTION.
3. Keep stories small and vertical; one story per dev chat.
4. Security, tests and observability are part of every story, not separate later work.
5. Prefer configuration over code for any rule the BRD marks as configurable.
6. When BRD rules conflict, stop and ask; propose the BRD 17.2 default.
7. Output files in Markdown under `docs/`, with Mermaid for diagrams, and update the traceability matrix after each phase.
