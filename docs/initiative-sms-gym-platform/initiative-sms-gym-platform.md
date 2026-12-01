---
type: initiative
title: "Gyms, spas and sports arenas run their business on one platform, licensed per location"
sources: [docs/prd.md, docs/brd.md, docs/project-brief.md, docs/product-packaging-and-licensing.md, docs/requirements-gaps.md]
companions: [docs/architecture.md, docs/adr/README.md, docs/ux-spec.md, docs/design/DESIGN.md, docs/domain-glossary.md, docs/implementation-readiness.md, docs/bmad-build-prompt.md]
after: []
risk: high
---

# Gyms, spas and sports arenas run their business on one platform, licensed per location

## Description

Deliver the multi-tenant platform defined in the PRD: Platform Core plus the Gym, Sports Arena and Spa product lines and their add-ons. Every capability is configured and licensed per client location. MVP sells the Gym and Arena lines with the Thermal and Pool add-ons; Release 1.5 adds the Spa line and the remaining add-ons; Phase 2 adds integrations. The epic map and build order come from PRD §8.1–8.3.

## Outcome

Owners of gyms, spas and sports venues in India stop revenue leakage at the door, apply leave and extension rules automatically and see their business in real time. The vendor sells each product line per location (PRD G-1 to G-9; success metrics SM-01 to SM-35).

## Requirements

- R1 (PRD EPIC-00): Engineering foundation – monorepo, CI quality and security gates, modulith skeleton with boundary verification, gateway + shell zone, Keycloak, observability and simulator skeleton exist, and spikes S-3/S-4/S-5 are answered.
- R2 (PRD EPIC-01): Staff sign in (MFA where required), act only within permission, location scope and approval limits, and every sensitive action lands in the tamper-evident audit log (FR-040–051).
- R3 (PRD EPIC-02): An Owner sets up tenant, locations, facilities, zones and effective-dated, validated configuration without code (FR-020–030).
- R4 (PRD EPIC-20): The vendor licenses product lines and add-ons per location, and every capability obeys the three-gate rule and licence states (FR-001–015).
- R5 (PRD EPIC-10): OTPs and event-driven messages reach members through WhatsApp/DLT SMS/e-mail/push within consent and throttling rules (FR-260–270).
- R6 (PRD EPIC-03): Customers are registered (at the desk and by online sign-up) with verified mobile, consents, minors' guardian consent, duplicate checks and DPDP self-service (FR-060–072, FR-403).
- R7 (PRD EPIC-04): Owners publish plans, bundles, entitlements, price versions and arena rate cards that are sellable only where licensed (FR-090–106, FR-110).
- R8 (PRD EPIC-09): Sales are paid, invoiced with GST per SAC and GSTIN/FY series, refunded with credit notes and reconciled, with dues and cash closing tracked (FR-220–233, FR-237).
- R9 (PRD EPIC-05): Subscriptions run their full lifecycle with derived end dates, extension ledger, hard cap, goodwill/compensation, family, day-pack and day-wallet rules (FR-120–141).
- R10 (PRD EPIC-06): Branch devices enrol members and feed an edge gateway that works offline for 24 h, proven with the device simulator and spike S-1 (FR-200–211).
- R11 (PRD EPIC-07): Every scan gets an allow/deny/warn decision in the BRD rule order and zone, in < 1 s, with desk resolution and staff attendance (FR-170–186, FR-420–425).
- R12 (PRD EPIC-08): Members apply for and cancel leave by OTP, the gate-on-leave rule applies, and extensions follow days absent (FR-150–166).
- R13 (PRD EPIC-18): Members use the PWA for QR entry, plan status, leave, bookings, payments and their data (FR-470–476, FR-480–481); line-specific booking screens are delivered by epics 15–16.
- R14 (PRD EPIC-17): Owners see the real-time dashboard and the MVP report set, reconciled with source ledgers (FR-435–448, FR-454–455); thermal, arena and pool reports (FR-446–448) are delivered by epics 15–17.
- R15 (PRD EPIC-11): Thermal facilities are booked by seat quota and entered with entitlement, declaration and timers, with hygiene logs and incidents (FR-280–290).
- R16 (PRD EPIC-12): Arena units are configured and booked by members, guests and PAYG players with atomic holds, rate-card pricing and cancellation rules (FR-300–321, FR-326–328).
- R17 (PRD EPIC-14a): Pool lanes and sessions are booked only while lifeguard bands and water quality allow (FR-340–346).
- R18 (PRD EPIC-13): Arena split payment, recurring and block bookings, hour packs, rentals and open play work (FR-107, FR-234, FR-238, FR-322–325) – Release 1.5.
- R19 (PRD EPIC-14b): Swim lessons and coaching academies run on block bookings (FR-347, FR-355–357) – Release 1.5.
- R20 (PRD EPIC-15): The Spa line books therapist + room + equipment atomically, with intake, packages, gift cards, POS and commission (FR-108–109, FR-235, FR-370–387) – Release 1.5.
- R21 (PRD EPIC-16): CRM add-on manages leads, trials, at-risk tiers and campaigns (FR-271, FR-400–402, FR-404–407) – Release 1.5; owns the trial-to-paid target SM-33.
- R22 (PRD EPIC-17b): Advanced analytics add-on gives P&L, cohorts, LTV and cross-sell (FR-449–453, FR-456) – Release 1.5.
- R23 (PRD EPIC-21): A second device brand works through the adapter (FR-202, FR-212) – Release 1.5.
- R24 (PRD EPIC-22): Licence dashboard, self-service upgrade and corporate accounts work (FR-016–017, FR-073, FR-236) – Release 1.5.
- R25 (PRD EPIC-19): Phase 2 integrations and items listed in PRD §8.1 EPIC-19 – Phase 2.

## Constraints

- C1 (BRD 6.1): Subscriptions are non-transferable; no transfer function exists.
- C2 (PO-DIR-01, FR-005, FR-008): Every capability passes licensed → enabled → configured; licence state never blocks paid entry, safety functions or data.
- C3 (BRD 3, NFR-072): Every rule the BRD marks configurable is configuration, never code.
- C4 (NFR-023, ADR-003): Tenant isolation in the API and in PostgreSQL RLS; caches keyed by tenant.
- C5 (Part A, ADR-001/002): Modules interact only through public APIs and events; no cross-module table access.
- C6 (BRD 8): Extensions are append-only ledger entries capped by the plan's hard cap.
- C7 (BRD 6.6, 6.4): Voucher/visit consumption is idempotent per subscription per location business date.
- C8 (BRD 5.2, NFR-001, NFR-011): Gate decisions < 1 s on-device and offline for 24 h.
- C9 (Part A rule 8, ADR-010): Money in paise; GST per SAC per tenant; invoice series per GSTIN per financial year.
- C10 (BRD 2.2, 16): Overrides, refunds, manual check-ins, extensions, configuration and licence changes go to the append-only audit log.
- C11 (BRD 4.2, 16): DPDP consent, India data residency, no full Aadhaar, biometric templates never exportable or stored in the cloud.
- C12 (Build prompt Part D): Every story meets the Part D Definition of Done (tests, coverage ≥ 80% new domain code, mutation ≥ 70% on rules, scans clean, audit and metrics in place).
- C13 (NFR-050, NFR-051): WCAG 2.2 AA; English and Hindi.

## Done when

- MVP GA (PRD §8.3 M3): Gym and Sports Arena lines with Thermal and Pool add-ons are sold and enforced per location for real tenants.
- NFR-001 (gate p95 < 1 s), NFR-002 (hold p95 < 300 ms, zero double bookings at 500 contenders) and NFR-004 (dashboard < 3 s at 50k members) pass load tests.
- External pen test passed and DR drill meets RPO ≤ 1 h / RTO ≤ 4 h.
- Pilot measures reached: SM-02 manual check-ins < 3%, SM-21 sale + registration < 3 min, SM-24 zero offline duplicates, SM-04 zero above-limit goodwill without approval.
- Release 1.5: Spa line and the CRM, Analytics, Academies and second-device add-ons are sellable (R18–R24).

## Boundaries

- Out: body-composition devices, full inventory/purchasing, Aadhaar authentication, card storage, holding tenant funds, non-India tax regimes at launch (PRD §3.2).
- Out until Phase 2: everything under R25.
- Touch point: Keycloak 26.8 — identity provider, realm stood up in epic-engineering-foundation and configured in epic-identity-rbac-audit; owner: epic-identity-rbac-audit.
- Touch point: Razorpay (then PayU, Cashfree) — payments consumed via adapter; owner: epic-billing-payments.
- Touch point: WhatsApp Cloud API / BSP and DLT SMS aggregator — messaging consumed; owner: epic-notifications-otp.
- Touch point: eSSL/ZKTeco terminals and turnstiles — devices consumed via ADMS; owner: epic-devices-edge.
- Touch point: external licence billing tool — receives usage export; owner: epic-licensing.
- Tracer path: a vendor licenses a location (R4) → the Owner configures it (R3) → a receptionist registers and sells (R6–R9) → the member enters through the edge gate (R10–R11) and takes leave (R12) → the Owner sees it on the dashboard (R14).

## References

- prd — docs/prd.md, §4 functional requirements, §8 epics and release plan, §2 decisions
- prd — docs/product-packaging-and-licensing.md, §2–5
- architecture — docs/architecture.md, §3–6; docs/adr/README.md (ADR-001–018)
- design — docs/ux-spec.md (zones, journeys UJ-01–UJ-10, screens); docs/design/DESIGN.md
- glossary — docs/domain-glossary.md
- readiness — docs/implementation-readiness.md (spikes S-1–S-5, external dependencies)

## Notes

- Assumption: PRD decisions D-01–D-23 and packaging decisions P-01–P-09 are used as defaults until the product owner signs off (PRD §2, §12).
- Assumption: one team of about 8 engineers in 2-week sprints (PRD §8.3).
- Open question: licence price book and tier bands (LQ-1) – product owner; waits: R4 pricing data, NFR-080 check.
- Parked: production hosting (Indian VM provider, ADR-020) – deferred by PO-DIR-03; production-only Done-when checks (99.5%, RPO/RTO, load tests, pen test on production) wait for it.
- Open question: local pool lifeguard ratios and water-quality limits (Q21) – pilot tenant; waits: R17 go-live.
- Open question: legal review (DPDP consent, minors, erasure vs audit, credit wallet/PPI, merchant of record) and tax adviser review (SACs, GST timing) – business; waits: R6, R8 go-live.
- Decision (2026-11-30): epic split adopted from PRD §8.1 and approved by the product owner.
- Decision (2026-11-30): notifications/OTP (epic 5) is built before customer registration (epic 6), because registration needs OTP (PRD EPIC-03 dependency).
- Decision (2026-11-30): arena (epic 16) waits on access control (epic 11) for booking check-in, and on thermal (epic 15) only for the shared zone-rule change in libs/access-rules, to avoid a collision.
- Decision (2026-11-30): lessons/academies (epic 19) waits on arena extras (epic 18) for block bookings; Phase 2 (epic 25) waits on epics 18–21, 23 and 24.
- Decision (2026-11-30): line epics 15–17 deliver their own member-PWA booking screens and reports (shared R13/R14), so epics 13 and 14 are not held back.
- Decision (2026-11-30): spike S-2 is split – organisation scale tested in epic 2 with a stub OTP; the Keycloak mobile-OTP authenticator is proven in epic 6.
- Decision (2026-11-30): online sign-up FR-403 (MVP, Must) moves into epic 6 (R6) from the CRM range; product owner chose "use your picks".
- Decision (2026-11-30): trial-to-paid target SM-33 is deferred to Release 1.5 with trial passes (R21); MVP scope unchanged; product owner chose "use your picks".
- Open question: ADR-019 (dynamic QR scheme) must be written before epic 10 starts, not in epic 11 – architect, fresh chat with bmad-agent-architect.
- Decision (2026-11-30): onboarding wizard FR-029 is delivered by epic-licensing (steps depend on licences); member OTP sign-in FR-050 is completed in epic-members-consent.
- Decision (2026-11-30): until real provisioning exists, a seeded dev tenant from epic-engineering-foundation 1.4 is used; platform tenant creation is in epic-licensing 4.1.
- Decision (2026-11-30): all 22 Refined Stories of epics 1–4 approved as written by the product owner; story Open question lines are answered during each build or in one product session; the behaviour-changing ones (support access 24 h vs 72 h, safety after termination, first-location creator, termination scope, sign-in lockout, hours across midnight, back-dated policies, Argo CD vs Helm, LQ-1, LQ-7) must be settled before the story that holds them starts.
- Decision (2026-12-01): PO-DIR-02 – backend WARs on Tomcat 11, frontend Next.js servers behind Nginx (reverse proxy), Linux VMs at a local Indian provider, no Kubernetes; local dev uses Tomcat 11.0.27 and Nginx 1.30.5 on Windows (ADR-020, supersedes ADR-016).
- Decision (2026-12-01): no Docker and no Kubernetes for now – native installs everywhere, native test services instead of Testcontainers (ADR-020).
- Decision (2026-12-01): database is PostgreSQL with the pgvector extension (ADR-020).
- Decision (2026-12-01): pgvector removed for now – plain PostgreSQL 18 (supersedes the earlier pgvector decision).
- Decision (2026-12-01): no separate gateway – Nginx reverse-proxies the frontend straight to the backend, which hosts OIDC login and sessions (ADR-021, supersedes ADR-006).
- Decision (2026-12-01): the product owner approved PRD v0.1, UX spec v0.1 and build-prompt deviations DEV-1–DEV-3 in their own words: "I approve PRD v0.1, UX v0.1 and DEV-1 to DEV-3".
- Decision (2026-12-01): PO-DIR-03 – no VMs for now; deploy to the product owner's local PC (Tomcat 11.0.27 + Nginx 1.30.5) with local scripts (ADR-022).
- Decision (2026-12-01): PO-DIR-04 – no Keycloak, no TLS certificates and no Valkey for now; backend-owned login (staff passwords, member OTP), sessions in PostgreSQL, Nginx on 127.0.0.1 only; refactor at the end if required (ADR-023).
- Decision (2026-12-01): DEV-4 – MFA (FR-041, PRD Must) deferred with Keycloak; go-live blocker until restored.
