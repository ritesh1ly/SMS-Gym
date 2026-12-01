# Project Brief – Gym, Spa, Sauna & Sports Arena Platform

| Item | Detail |
|---|---|
| Document | Project brief (BMAD Phase 1 – Analysis) |
| Author | Mary (BMAD Analyst agent) |
| Date | 30 Nov 2026 |
| Status | Draft for review |
| Source of truth | [docs/brd.md](brd.md) (BRD v3.0, 29 Nov 2026) |
| Related | [domain-glossary.md](domain-glossary.md) · [requirements-gaps.md](requirements-gaps.md) · [research/technical-research.md](research/technical-research.md) |

> Conventions: every statement traces to a BRD section in brackets, e.g. **[BRD 7.5]**.
> Anything not in the BRD is marked **ASSUMPTION:** or **QUESTION:**. Architecture is intentionally out of scope for this document.

---

## 1. Problem

Indian gyms, spas, saunas and multi-sport venues mostly run on paper registers, spreadsheets and disconnected point tools. This causes five business problems **[BRD 1.1, 1.2]**:

1. **Revenue leakage at the door.** Expired, unpaid and on-leave members still get in, and members share subscriptions with friends. Plans are meant to be non-transferable, but nothing enforces it **[BRD 1.2, 5.3 #6, 6.1]**.
2. **Leave and extensions depend on staff judgement.** Front-desk staff grant days without a rule, so policy is applied unevenly and nobody can audit it **[BRD 1.2, 7, 8]**.
3. **Owners cannot see the business.** They lack real-time revenue, renewals, churn, dues and profitability across gym, spa, sauna and arena **[BRD 1.2, 14]**.
4. **Expensive capacity sits idle or is double-booked.** Therapists, treatment rooms, sauna seats, courts, turfs and pool lanes are scheduled by hand. The result is no-shows, clashes and empty prime-time slots **[BRD 1.2, 9.2, 10.2, 11.2]**.
5. **Policy changes need a developer.** New plans, leave rules, caps and reminders should be configuration, not code **[BRD 1.2, 3]**.

**Why now / why us.** Global platforms (Mindbody, ABC Fitness, Zenoti, CourtReserve) are expensive and not built for India. Local gym tools have GST, UPI and eSSL/ZKTeco support but do not cover spa resource booking, thermal capacity or a configurable sports arena. One India-first, multi-tenant platform for all four business lines fills that gap **[BRD Appendix A]**.
*ASSUMPTION:* this positioning comes from the vendor-stated benchmark in Appendix A. It has not been validated with paying customers. See RISK-B1 in §8.

## 2. Product in one paragraph

A multi-tenant SaaS platform, driven by configuration, for single- and multi-branch gyms, spas, saunas/thermal facilities and sports arenas (courts, pitches, nets, pools). It covers member registration with consent, permission-based RBAC scoped by branch, and biometric/QR/card/manual access control that keeps working offline. It also covers flexible plans (including family and day-wallet plans), leave (freeze) confirmed by OTP with an automatic extension ledger, GST billing with UPI, resource-based spa booking, capacity-based sauna booking, an arena booking engine with rate cards and split payment, CRM/retention, and owner dashboards **[BRD 1.1, 1.3]**. It is built for India first (INR, GST, UPI, DPDP Act 2023, TRAI DLT). Tenant-level currency is in the configuration model **[BRD 3]**, which keeps worldwide use possible. *QUESTION:* non-Indian tax regimes are not specified anywhere in the BRD (see GAP-58).

## 2a. Platform and product packaging (product owner direction, 30 Nov 2026)

**PO-DIR-01:** the solution is sold as a **platform** with separately licensed **product lines**: **Gym**, **Spa** and **Sports Arena**. Each client **location** is configured with only the facilities it actually has, and licences are charged per location for what is switched on. Full analysis: [product-packaging-and-licensing.md](product-packaging-and-licensing.md).

- **Platform Core** (always included): configuration, identity/RBAC/audit, customer registry and consent, access control and devices, billing/GST, notifications, member portal, core dashboard.
- **Product lines** (sold separately per location): Gym (plans, leave, extensions) · Spa (resource booking, therapists, POS) · Sports Arena (venue model, booking, rate cards).
- **Add-ons** (per location): Thermal, Pool & aquatics, Academies & events, CRM & retention, Advanced analytics, extra device brand, integrations. Messaging is billed by usage.
- **Three-gate rule:** a feature is available at a location only if it is **licensed**, **enabled** by the tenant and **configured** with facilities.
- *ASSUMPTION:* licence metric = per location × product line, size-tiered (Gym by active members, Spa by treatment rooms, Arena by bookable units). Pricing is open (LQ-1).

This adds a commercial dimension the BRD does not cover. The BRD needs a v3.1 section on packaging and licensing.

## 3. Target users and personas

The BRD defines 15 roles **[BRD 2.1]**. The personas below are the people the product must serve well. Goals and pains are drawn from the BRD rules for that role.

### 3.1 Primary personas (MVP design focus)

| ID | Persona | BRD role | Context | Goals | Key pains / risks | Key BRD rules |
|---|---|---|---|---|---|---|
| P-01 | **Owner** (Gym Owner / Tenant Admin) | Owner | Owns 1–N branches; often non-technical; decides from a phone | Live view of revenue, dues, renewals, utilisation; stop leakage; change policy without a vendor | Staff misuse (goodwill, discounts, manual check-ins); no profitability view | Full tenant control; approval above role limits; MFA **[2.1, 2.2, 14.1]** |
| P-02 | **Branch Manager** | Branch Manager | Runs one or more branches day to day | Approve within limits, follow up renewals, keep the gate honest | Being blocked on owner approval; no branch reports | Goodwill ≤ 15 days; refund/discount within limit; branch scope **[2.3, 3.1, 8.3]** |
| P-03 | **Receptionist / Front Desk** | Reception | Busy desk at peak hours; mixed digital skill | Register and sell in < 3 min; check in fast; raise leave for members | Queues at peak; device failures; members arguing at the gate | Manual check-in needs a reason; leave needs the member's OTP; discounts within limit **[2.3, 5.1, 7.3, 16]** |
| P-04 | **Member** | Member | Gym, spa, sauna or sports customer; uses phone | Walk in without friction; apply for or cancel leave; book sauna, spa and courts; pay online | Being wrongly denied entry; opaque leave and extension rules | Self-service PWA, dynamic QR, OTP leave, invoices **[2.1, 13.2]** |
| P-05 | **PAYG player** | (non-member customer) | Books a court or turf once or now and then, often for a group | Find a free slot, pay by UPI, split the cost | Double-booking; paying for friends who never pay back | Mobile-OTP sign-up; PAYG rate; full prepayment; split payment (Phase 1.5) **[11.3, 11.4]** |
| P-06 | **Facility Attendant** (sauna / steam / pool) | Facility Attendant | On the floor with a tablet | See occupancy; log cleaning and temperature; raise incidents | Missed logs; safety incidents | 2-hour cleaning log; out-of-range readings raise alerts **[2.1, 10.3]** |
| P-07 | **Lifeguard** | Lifeguard | Pool duty roster | Keep the pool within the safe bather load; log water quality; close the pool if unsafe | Over-crowding; unlogged chemistry | Pool closes below the lifeguard minimum; entry stops at the band limit **[2.1, 11.5, 11.8]** |

### 3.2 Secondary personas (MVP support, deeper in Phase 1.5)

| ID | Persona | BRD role | Goals | Key BRD rules |
|---|---|---|---|---|
| P-08 | **Trainer** | Trainer | See assigned members and their attendance; mark own attendance | No financial data **[2.1, 2.3]** |
| P-09 | **Therapist** | Therapist | Own diary, client intake and contraindications, treatment notes, commission | Sees own clients only; SOAP notes **[2.1, 9.3, 9.4]** |
| P-10 | **Coach** | Coach | Run batches, mark student attendance and progress | Own batches only **[2.1, 11.6]** |
| P-11 | **Member's guest** | (guest of member) | Join a member's booking with little friction | Guest fee; waiver signed via an OTP link; can check in with the organiser's QR **[11.3, 11.8]** |
| P-12 | **Corporate / academy / school client** | (account customer) | Block bookings at contract rates; monthly GST invoice on credit terms | Enquiry → quote → deposit → confirmation **[11.3, 11.6]** |
| P-13 | **Spa Manager** | Spa Manager | Utilisation and RevPATH; waive fees within limits | **[2.1, 2.3, 9]** |
| P-14 | **Arena Manager** | Arena Manager | Configure sports, units and rate cards without a developer | Rate cards need Owner approval **[2.3, 11.1, US-13]** |
| P-15 | **Accountant** | Accountant (optional) | Payments, invoices, expenses, financial reports | No biometrics **[2.1]** |
| P-16 | **Platform Admin** (vendor) | Platform Admin | Onboard tenants; assign licences per location; manage device models and templates | No member PII unless support access is granted (time-boxed, audited) **[2.1]**. **Primary persona for licensing (PO-DIR-01)** |
| P-18 | **Platform Sales / Account Manager** (vendor) – NEW | (not in BRD – PO-DIR-01) | Quote and sell lines and add-ons per location; track trials, renewals and usage tiers | Needs a licence dashboard and usage metering (LIC-09, LIC-12) |
| P-17 | Support Staff, Groundsman / Maintenance | Support, Grounds | Own roster and attendance; maintenance requests | **[2.1, 2.3]** |

**Design implications for later phases** (inputs to PM/UX, not decisions):
- Two very different speed profiles: the gate and front desk need sub-second to sub-3-minute flows **[16]**, while owners need at-a-glance dashboards **[14.1]**.
- The member, guest and PAYG flows are phone-first, and many users will be on low-end Android phones. *ASSUMPTION:* based on Indian market norms; validate in UX research.
- Hindi is required alongside English **[16]**.

## 4. Goals

| ID | Goal | BRD source |
|---|---|---|
| G-1 | Capture 100% of member and staff entries digitally with an audit trail; no paper registers | 1.2 |
| G-2 | Stop revenue leakage: block expired, unpaid, on-leave and non-matching entries; enforce non-transferable plans | 1.2, 5.2, 6.1 |
| G-3 | Apply leave and extension rules automatically and consistently; no discretionary days outside approval limits | 1.2, 7, 8 |
| G-4 | Give owners real-time visibility of revenue, renewals, churn, dues and profitability across all business lines | 1.2, 14 |
| G-5 | Maximise utilisation of therapists, rooms, sauna seats, courts and lanes, and reduce no-shows | 1.2, 9.2, 10.2, 11 |
| G-6 | Grow revenue per member through cross-selling spa, sauna and arena, and through bundles | 1.2, 6.7, 14.2 (Cross-sell) |
| G-7 | Let the business launch plans and change policies by configuration, without code changes | 1.2, 3 |
| G-8 | Comply by design with Indian law: GST, DPDP Act 2023, TRAI DLT, UIDAI masking | 4.2, 12, 16 |
| G-9 | Sell Gym, Spa and Sports Arena as separate licensed product lines, configured per client location, with licence charges matching what each location uses | PO-DIR-01 |

## 5. Success metrics

The BRD gives qualitative objectives **[1.2]** and a KPI catalogue **[14]**, but few numeric targets. Targets marked **ASSUMPTION** are proposals that need sign-off by the Owner/PM.

### 5.1 Product outcome metrics (business value)

| ID | Metric | Definition / source report | Target | Trace |
|---|---|---|---|---|
| SM-01 | Digital entry coverage | Entries captured digitally ÷ all entries | 100% | BRD 1.2 |
| SM-02 | Manual check-in rate | Manual check-ins ÷ total check-ins (Access exceptions report) | ASSUMPTION: < 3% after 60 days live | BRD 5.1, 14.2 |
| SM-03 | Denied-entry leakage caught | Denied entries by reason (expired, unpaid, on leave, no match) per month | Trend reported; no target in BRD | BRD 14.2 |
| SM-04 | Goodwill discipline | Goodwill days granted per employee; % granted above limit without approval | 0 grants above limit without approval | BRD 2.2, 8.3, 14.2 |
| SM-05 | Renewal rate | Renewed ÷ due for renewal (Membership report) | ASSUMPTION: +10 pp vs tenant baseline at 6 months | BRD 14.2 |
| SM-06 | Churn / retention cohorts | 3/6/12-month retention cohorts | Baseline in month 1, then tracked | BRD 14.2 |
| SM-07 | Dues ageing | % of dues > 60 days | ASSUMPTION: < 5% of receivables | BRD 14.2 |
| SM-08 | Spa productivity | RevPATH; therapist utilisation %; no-show + late-cancel rate | ASSUMPTION: no-show < 5% (Phase 1.5) | BRD 14.2 |
| SM-09 | Thermal utilisation | Occupancy by slot; cleaning-log compliance % | Cleaning-log compliance ≥ 95% (ASSUMPTION) | BRD 10.3, 14.2 |
| SM-10 | Arena utilisation | Court-hour utilisation; revenue per court-hour; peak fill %; member/guest/PAYG mix | ASSUMPTION: peak fill ≥ 80% | BRD 14.2 |
| SM-11 | Cross-sell | % of gym members using spa/sauna/arena; revenue per member across services | Trend; ASSUMPTION: +15% at 12 months | BRD 1.2, 14.2 |
| SM-12 | PAYG → member conversion | PAYG customers converted to members | Trend reported | BRD 14.2 |

### 5.2 Operational / quality metrics (from NFRs)

| ID | Metric | Target | Trace |
|---|---|---|---|
| SM-20 | Gate decision time | < 1 s on-device match; < 2 s server match | BRD 5.2, 16 |
| SM-21 | Front-desk sale + registration time | < 3 minutes | BRD 16 |
| SM-22 | Dashboard load | < 3 s at 50,000 members | BRD 16 |
| SM-23 | Cloud availability | 99.5% per month | BRD 16 |
| SM-24 | Offline gate operation | Up to 24 h with whitelist; 0 duplicate voucher debits after sync | BRD 5.3 #7, US-07 |
| SM-25 | Biometric FRR per device | Reported per device; re-enrolment suggested after 5 failures in 7 days | BRD 5.3 #1, 14.2 |
| SM-26 | Backup / DR | RPO 1 h, RTO 4 h | BRD 16 |
| SM-27 | Platform scale | 1,000+ tenants; 100+ branches per tenant; 5,000 check-ins per branch per day | BRD 16 |

### 5.3 Platform business metrics (vendor) – from PO-DIR-01
*ASSUMPTION:* targets to be set by the product owner.

| ID | Metric | Definition |
|---|---|---|
| SM-30 | Locations licensed, by product line | Count of active location × line licences (Gym / Spa / Arena) |
| SM-31 | MRR / ARR and ARPL | Licence revenue; average revenue per licensed location |
| SM-32 | Add-on attach rate | % of locations with ≥ 1 add-on (Thermal, Pool, CRM…) |
| SM-33 | Trial-to-paid conversion | Trials converted ÷ trials started |
| SM-34 | Time to onboard a location | Contract signed → first member check-in |
| SM-35 | Net revenue retention / tenant churn | Expansion (new lines, tiers) vs cancellations |

## 6. Scope

Phasing follows **[BRD 17.3]**. Where BRD 1.3 ("In scope, Phase 1") lists items that 17.3 puts in a later phase, **17.3 wins**. This conflict is logged as GAP-01.

### 6.1 MVP (Phase 1)

| Area | In MVP | BRD |
|---|---|---|
| Foundation | Tenant, branch and platform configuration; configuration catalogue | 3 |
| Platform packaging & licensing | Product catalogue (lines, add-ons), per-location licences, three-gate rule, facility configuration per location, licence lifecycle, usage metering (LIC-01–09, 14, 16) | PO-DIR-01 |
| Identity & RBAC | Atomic permissions, roles, branch scope, approval limits, immutable audit log, PII masking | 2 |
| Members | Registration with mobile OTP, profile, PAR-Q, consents, KYC-lite (masked), minors with guardian OTP, duplicate detection, DPDP access/deletion | 4 |
| Plans | All plan types (weekly → yearly, flexi day-pack, day-wallet, family) with entitlements | 6 |
| Subscriptions | Sell, activate, stacking renewal, upgrade pro-rata, price versioning, statuses | 6.1 |
| Access | Face, fingerprint, card, dynamic QR and manual check-in through **one** device brand; gate decision engine; offline whitelist; device simulator | 5 |
| Leave & extensions | Leave with OTP, gate-on-leave rule, family leave, extension ledger, hard cap, goodwill with approvals, compensation extension | 7, 8 |
| Billing | Payments (cash, UPI, cards, gateway links, UPI AutoPay), GST invoices, credit notes, dues, cash closing | 12.1 |
| Notifications | Reminders (SMS-DLT, WhatsApp, e-mail, push), OTP service | 12.2 |
| Sauna / thermal | Facility set-up, capacity slot booking, door entitlement check, timers, safety declaration, hygiene logs | 10 |
| Arena | Venue model set-up (Branch → Sport → Facility → Bookable unit), parent/child conflicts, booking grid, atomic holds, rate cards, booking by members, guests and PAYG with online payment | 11.1–11.3 |
| Pool booking | Court / **pool** booking (17.3). *QUESTION:* pool safety (lifeguard gate, water-quality logs) is in 11.5, which 17.3 does not phase. See GAP-03 | 11.5, 17.3 |
| Reports | Core dashboards | 14.1 |
| Staff | Staff attendance via devices; payroll export | 5.5 |

### 6.2 Phase 1.5

Spa resource booking, packages, gift cards, retail POS, therapist commission; lead management and at-risk scoring; a second device brand; profitability with expenses; arena split payment, recurring and block bookings; swim lessons and coaching academies **[BRD 17.3]**.

### 6.3 Phase 2

PT packages, group classes, lockers, diet and workout plans, payroll processing, predictive churn model, hotel PMS, sauna and lighting IoT integration, tournaments and leagues, aggregator channel sync, dynamic pricing **[BRD 1.4, 17.3]**.

### 6.4 Explicitly out of scope
Body-composition devices, full inventory and purchasing, payroll processing in Phase 1 (export only) **[BRD 1.4]**.

### 6.5 Known scope tensions (detail in requirements-gaps.md)
- BRD 1.3 vs 17.3: spa, CRM, split payment, academies and events are "Phase 1" in 1.3 but Phase 1.5/2 in 17.3 (GAP-01).
- The build prompt's EPIC-09 puts **expenses** in MVP, but BRD 17.3 says "profitability with expenses" is Phase 1.5 (GAP-02).
- Pool booking is MVP, but pool safety controls are not phased (GAP-03).
- BRD US-11 (split payment) is a key user story, yet split payment is Phase 1.5 (GAP-01).

## 7. Constraints

### 7.1 India compliance (mandatory)

| ID | Constraint | Impact | Trace |
|---|---|---|---|
| C-01 | **DPDP Act 2023** (and DPDP Rules): explicit, purpose-specific consent for biometrics; data minimisation; access and erasure rights; breach notification; consent for marketing; data stored in India | Consent ledger, deletion jobs, notice in English + Hindi, breach process | BRD 4.1, 4.2, 16 |
| C-02 | **Biometric retention**: delete templates on request immediately, and 90 days after the last subscription ends; templates never exportable | Deletion must reach edge devices as well | BRD 2.2, 4.2, 5.3 #15/#18, 16 |
| C-03 | **UIDAI / Aadhaar**: never store the full Aadhaar number; masked form only | ID capture rules; document images must be masked | BRD 4.1, 4.2 |
| C-04 | **GST**: GSTIN, SAC, CGST/SGST/IGST split, invoice numbering per financial year, credit notes | Tax engine, invoice series | BRD 12.1 |
| C-05 | **TRAI DLT** for SMS: registered entity, headers and templates; consent for promotional messages | Template management; OTP via a DLT route | BRD 12.2 |
| C-06 | **WhatsApp Business** official API, approved templates only, with opt-out | Template approval lead time | BRD 12.2, 16 |
| C-07 | **RBI payment rules** (e-mandate / UPI AutoPay, card tokenisation): no card data stored by us | Hosted checkout / gateway tokens only | BRD 12.1; build prompt Part E |
| C-08 | **CERT-In** incident reporting (6 h) | Incident runbook | Build prompt Part E (not in BRD – ASSUMPTION it applies) |
| C-09 | **Audit retention 7 years**; immutable trail for financial, override, leave and extension actions | Append-only store; conflicts with erasure, see GAP-36 | BRD 2.2, 16 |
| C-10 | **Data residency in India** | Hosting region; third-party processors (e.g. messaging) must be checked | BRD 16 |
| C-11 | **Local pool / safety regulation**: lifeguard ratios and water-quality limits from local authority | Configurable per facility; blocks pool go-live until known | BRD 11.5, Q21 |

### 7.2 Business and delivery constraints

| ID | Constraint | Trace |
|---|---|---|
| C-20 | Behaviour must be driven by configuration (platform → tenant → branch → plan → facility levels) | BRD 3 |
| C-21 | Vendor-neutral device adapter; MVP integrates **one** brand, a second brand in Phase 1.5 | BRD 5.4, 17.3 |
| C-22 | Gate must work offline up to 24 h | BRD 5.3 #7, 16 |
| C-23 | All dates stored in UTC; day boundaries in branch local time | BRD 16 |
| C-24 | English + Hindi UI | BRD 16 |
| C-25 | Mandatory technology stack (Java 25, Spring Boot 4, Spring Modulith, PostgreSQL, Next.js 16 multi-zones, Keycloak, etc.) | Build prompt Part A – see technical-research.md |

## 8. Key risks (analyst view)

| ID | Risk | Likelihood | Impact | Mitigation (to carry into PRD) |
|---|---|---|---|---|
| RISK-B1 | Product-market fit is assumed from a vendor-stated benchmark only; no customer interviews are recorded | Medium | High | Run 5–8 owner interviews (gym-only, gym+spa, arena) before the PRD is frozen |
| RISK-B2 | Scope breadth (4 business lines) dilutes the MVP | High | High | Hold the 17.3 cut line; gym core first, then sauna and arena set-up |
| RISK-B3 | Biometric hardware integration (protocol quality, offline sync, template sync) is slower than planned | High | High | Simulator first; one brand in MVP; early hardware spike |
| RISK-B4 | Leave/extension/hard-cap rules have unresolved ambiguities (date arithmetic, cap in days vs months) | High | Medium | Resolve GAP-06/07/08 before stories; property-based tests |
| RISK-B5 | DPDP obligations (biometrics, minors, erasure vs 7-year audit) are mis-implemented | Medium | High | Legal review of the consent and retention model before build |
| RISK-B6 | 21 open questions not signed off; defaults may be wrong | High | Medium | Use 17.2 defaults as configuration, not code, so changes need no release |
| RISK-B7 | Licensing is bolted on late, so modules assume "everything is on" and leak features across licences | Medium | High | EPIC-20 licensing foundation right after identity/config; the three-gate check is part of every story's Definition of Done |
| RISK-B8 | Licence enforcement harms members or safety (e.g. gate stops on an unpaid vendor invoice) | Low | High | Principles LIC-P1–P4: paid members and safety functions are never blocked by licence state |

## 9. Next steps

1. Owner/business sign-off on [requirements-gaps.md](requirements-gaps.md), especially the items tagged **Decision needed before PRD**.
2. Review [research/technical-research.md](research/technical-research.md) for version pins and integration risks.
3. Hand over to the PM agent (`bmad-agent-pm`) to create `docs/prd.md` (build prompt Phase 2).
