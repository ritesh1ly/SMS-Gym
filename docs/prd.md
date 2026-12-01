# Product Requirements Document (PRD) – Gym, Spa, Sauna & Sports Arena Platform

| Item | Detail |
|---|---|
| Document | PRD (BMAD Phase 2 – Planning) |
| Author | John (BMAD PM agent) |
| Date | 30 Nov 2026 |
| Version | 0.1 – **Approved** by the product owner on 1 Dec 2026 ("I approve PRD v0.1, UX v0.1 and DEV-1 to DEV-3") |
| Status | **Approved v0.1 (1 Dec 2026).** The proposed defaults it uses for open gaps (marked **ASSUMPTION** with their GAP/LQ ID) are accepted with it; open items in §12 stay open. Later directions PO-DIR-02 (ADR-020/021) override any deployment detail. |
| Inputs | [brd.md](brd.md) (BRD v3.0) · [project-brief.md](project-brief.md) · [requirements-gaps.md](requirements-gaps.md) · [product-packaging-and-licensing.md](product-packaging-and-licensing.md) · [domain-glossary.md](domain-glossary.md) · [research/technical-research.md](research/technical-research.md) |
| Next | UX spec (`bmad-agent-ux-designer`) → Architecture (`bmad-agent-architect`) |

---

## 1. Purpose and product summary

We are building a **multi-tenant SaaS platform** that runs on configuration. It serves gyms, spas, thermal facilities (sauna, steam) and sports arenas (courts, pitches, nets, pools). It is built for India first and sold as a **platform with separately licensed product lines** (Gym, Spa, Sports Arena) plus add-ons. Each client **location** is configured and licensed for exactly what it has **[BRD 1.1, 3; PO-DIR-01]**.

The platform solves five problems **[BRD 1.2]**:
- revenue leakage at the door
- arbitrary leave and extensions
- no owner visibility
- idle or double-booked capacity
- policy changes that need code

### 1.1 Goals (from project brief)

| ID | Goal | Trace |
|---|---|---|
| G-1 | 100% digital entry capture with audit trail | BRD 1.2 |
| G-2 | Stop leakage: block expired, unpaid, on-leave and non-matching entries; non-transferable plans | BRD 1.2, 5.2, 6.1 |
| G-3 | Leave and extension rules applied automatically and consistently | BRD 1.2, 7, 8 |
| G-4 | Real-time owner visibility of revenue, renewals, churn, dues, profitability | BRD 1.2, 14 |
| G-5 | Maximise utilisation of therapists, rooms, sauna seats, courts, lanes; reduce no-shows | BRD 1.2, 9–11 |
| G-6 | Grow revenue per member through cross-sell and bundles | BRD 1.2, 6.7 |
| G-7 | New plans and policies through configuration only | BRD 1.2, 3 |
| G-8 | Compliance by design: GST, DPDP, DLT, UIDAI | BRD 4.2, 12, 16 |
| G-9 | Sell Gym, Spa and Sports Arena separately, configured and licensed per location | PO-DIR-01 |

### 1.2 Personas
The personas are defined in [project-brief.md §3](project-brief.md): P-01 Owner to P-18 Platform Sales. They are referred to by ID below.

### 1.3 Conventions
- **Priority:** MoSCoW – **M** Must · **S** Should · **C** Could · **W** Won't (this release).
- **Phase:** **MVP** · **1.5** · **2**, per BRD 17.3 and the adopted decisions in §2.
- **Licence:** the package that unlocks the requirement (see §2.2) – **Core** · **GYM** · **SPA** · **ARENA** · add-ons **+THM** (Thermal), **+POOL**, **+ACAD**, **+CRM**, **+ANL** (analytics), **+DEV** (extra device brand), **+INT** (integrations).
- **Trace:** `BRD x.y`, `GAP-nn`, `Q-nn`, `LQ-nn` or `PO-DIR-01`.
- Every functional requirement is also subject to the **three-gate rule** (licensed → enabled → configured, FR-005). It is not repeated on each line.
- FR IDs are grouped in reserved number ranges per module. Gaps in numbering are intentional.

## 2. Product decisions adopted for this draft

### 2.1 Decisions on gaps (all ASSUMPTION until Owner sign-off)

| Decision | Adopted default | Trace |
|---|---|---|
| D-01 Phasing | BRD 17.3 is authoritative over 1.3. US-08 (spa) and US-11 (split payment) are accepted in Phase 1.5. | GAP-01 |
| D-02 Expenses | Basic expense entry in MVP; branch P&L report in 1.5 | GAP-02 |
| D-03 Pool | Pool booking in MVP **only with** the lifeguard gate and water-quality log. Lessons in 1.5. | GAP-03 |
| D-04 Devices | MVP: ZKTeco/eSSL adapter + simulator. 1.5: Suprema or Matrix (by demand). Hikvision on request only. | GAP-05, Q9 |
| D-05 Durations | End = (start + N months, clamped) − 1 day; a start on the last day of a month ends on the last day of the target month | GAP-06 |
| D-06 Hard cap | Configured in **days** per plan (yearly 90, half-yearly 45, quarterly 21); hard cap = base end + cap days | GAP-07 |
| D-07 Days absent | Inclusive count in branch local dates; the entry/cancel day is not absent; a Scheduled leave cancelled before or on its start day = 0 days | GAP-08 |
| D-08 Short leave | Leave below the minimum is not allowed | GAP-09 |
| D-09 Leave vs cap | Leave allowed beyond the remaining cap, but the credit is capped; the member is warned before OTP | GAP-10 |
| D-10 Stacking | A queued subscription's start is recomputed after every ledger change | GAP-13 |
| D-11 Zones | Only **gym-floor** entry cancels leave and uses visits/vouchers; the zone set is configurable | GAP-15, Q19 |
| D-12 Compensation | Outside the hard cap; extends outer validity; once per family plan | GAP-17 |
| D-13 Biometrics | The default method, never mandatory; card/QR entries are photo-captured | GAP-31 |
| D-14 Aadhaar | No Aadhaar image upload; masked number or DigiLocker only | GAP-32 |
| D-15 Erasure | Audit references a pseudonymous ID; PII erased in the member module | GAP-36 |
| D-16 MFA | Mandatory for Owner, Manager, Accountant, Platform roles | GAP-37 |
| D-17 No-show fees | No card-on-file. Deposit at booking or fee added to dues. | GAP-40, Q15 |
| D-18 Tax | Tax engine data-driven by SAC per tenant (default SAC 999723 at 5%, no ITC); invoice series per GSTIN per FY | GAP-41 |
| D-19 Merchant of record | Tenant is merchant on its own gateway account, or gateway split/Route; the platform never holds tenant funds | GAP-44 |
| D-20 Customer model | **Customer** is the root identity; Member, Guest, PAYG and Lead are roles; Corporate Account is a separate entity | GAP-48 |
| D-21 Worldwide | Architecture-ready only (pluggable currency, tax, providers); India-only launch | GAP-58 |
| D-22 OTP channel | WhatsApp authentication template first, DLT SMS fallback (tenant-configurable) | Research §5 |
| D-23 Open questions Q1–Q21 | BRD 17.2 recommended defaults adopted (see requirements-gaps §3) | BRD 17.2 |

### 2.2 Packaging decisions (ASSUMPTION – PO-DIR-01)

| Decision | Adopted default | Trace |
|---|---|---|
| P-01 Packaging | Platform Core + product lines (Gym, Spa, Arena) + add-ons (Thermal, Pool, Academies, CRM, Analytics, Device, Integrations) + usage (messaging) | PO-DIR-01 |
| P-02 Licence metric | Per location × line, size tiers: Gym by active members, Spa by treatment rooms, Arena by bookable units | LQ-1 |
| P-03 Thermal | Add-on attachable to any line | LQ-2 |
| P-04 Pool | Add-on to Arena | LQ-3 |
| P-05 CRM | Add-on; basic reminders and inactive nudge stay in Core | LQ-4 |
| P-06 Trial | 30 days, 1 location | LQ-5 |
| P-07 Tier limits | Soft enforcement (warn 90%, upgrade next cycle) | LQ-6 |
| P-08 Licence billing | Platform meters usage; an external billing tool issues licence invoices in MVP | LQ-7 |
| P-09 Branding | Tenant branding inside one PWA; no white-label app-store listing | LQ-8 |

## 3. Scope

### 3.1 In scope by phase

| Phase | Scope |
|---|---|
| **MVP** | Platform Core; licensing and per-location configuration; Gym line (all plan types, leave, extensions, day-wallet, family); access control with one device brand + simulator; billing, GST, payments, UPI AutoPay; notifications and OTP; Thermal add-on; Arena line (venue model, booking grid, atomic holds, rate cards, member/guest/PAYG checkout, basic cancellation); Pool add-on (lane/session booking with safety gate); staff attendance; core dashboards and operational reports; member PWA |
| **1.5** | Spa line; Arena split payment, recurring and block bookings, hour packs, equipment rental; swim lessons and coaching academies; CRM and retention add-on; advanced analytics and P&L; second device brand; gift cards, service packages, retail POS, commission; licence dashboard and self-service upgrade |
| **2** | PT packages, group classes, lockers, diet/workout plans, payroll, predictive churn, hotel PMS, sauna/lighting IoT, tournaments and leagues, aggregator channel sync, dynamic pricing, accounting integrations, reseller hierarchy |

### 3.2 Out of scope (all phases unless re-planned)
Body-composition devices; full inventory and purchasing **[BRD 1.4]**; Aadhaar authentication **[GAP-32]**; card storage by the platform **[GAP-40]**; holding tenant funds **[GAP-44]**; non-India tax regimes at launch **[GAP-58]**.

### 3.3 Sellability by milestone (commercial view)

| Milestone | First sellable licence |
|---|---|
| M2 (Gym pilot) | **Gym** line (+ Thermal add-on from M3) |
| M3 (MVP GA) | **Sports Arena** line (+ Pool add-on) |
| R1.5 | **Spa** line; CRM and Analytics add-ons; Academies add-on |

---

## 4. Functional requirements

### 4.1 Platform packaging and licensing (module: `licensing` – NEW) · FR-001 – FR-019

| ID | Requirement | Trace | Pri | Phase | Licence |
|---|---|---|---|---|---|
| FR-001 | Maintain a platform **product catalogue** of product lines, add-ons and usage items. Each item maps to the capabilities (modules, features, zones, reports, permissions) it unlocks. | LIC-01 | M | MVP | Core |
| FR-002 | Platform Admin creates a **tenant account** and **contract** (legal name, GSTIN, billing contact, sales owner). | LIC-02 | M | MVP | Core |
| FR-003 | Platform Admin assigns **licences per location**: line or add-on, tier, start date, end date, price, billing cycle, trial flag. | LIC-02 | M | MVP | Core |
| FR-004 | Licence **lifecycle**: Trial → Active → Grace → Restricted → Suspended → Terminated, with timed transitions and manual override by Platform Admin (audited). | LIC-08 | M | MVP | Core |
| FR-005 | **Three-gate rule:** every API call, UI menu, zone, report, scheduled job and device sync checks that the capability is licensed **and** enabled **and** configured for the location in context. A failure returns problem type `capability-not-available` with the gate that failed. | LIC-03 | M | MVP | Core |
| FR-006 | Owner enables or disables each **licensed** capability per location and sees licences read-only (tier, dates, usage). | LIC-04 | M | MVP | Core |
| FR-007 | Enforcement per licence state follows the table in packaging §4.2. Restricted = back office read-only except payments and renewals. | LIC-08 | M | MVP | Core |
| FR-008 | **Never-block rules:** licence state never blocks gate entry for a member with a valid paid subscription (until Terminated), never disables safety functions (lifeguard gate, sauna timer, incident logs, fail-safe exit), and never deletes data before Terminated + export window. | LIC-P1–P3, BRD 5.3 #8 | M | MVP | Core |
| FR-009 | **Usage metering** per location, daily: active members, treatment rooms, bookable units, devices, messages by channel. | LIC-09 | M | MVP | Core |
| FR-010 | Tier alerts to the Owner and Platform Sales at 90% and 100% of a tier limit; the tier change takes effect from the next billing cycle (soft limit). | LIC-11, LQ-6 | S | MVP | Core |
| FR-011 | Adding a line or add-on takes effect immediately; removing one takes effect at the end of the billing period. Existing member subscriptions and bookings of a removed line run to their end; no new sales; data read-only. | Packaging §4.3 | M | MVP | Core |
| FR-012 | Export of licence, usage and price data to the external billing tool (CSV/API) for licence invoicing. | LIC-10, LQ-7 | M | MVP | Core |
| FR-013 | Feature flags (rollout) are separate from licences; a capability needs both. | LIC-14 | M | MVP | Core |
| FR-014 | All licence, enablement and override changes are written to the audit log. | LIC-16, BRD 2.2 | M | MVP | Core |
| FR-015 | Termination: Owner data export (members, subscriptions, invoices, bookings) for a 30-day window, then deletion except legally retained records. | LQ-11, BRD 4.2, 16 | M | MVP | Core |
| FR-016 | Vendor **licence dashboard**: tenants, locations, lines, MRR, trials, overdue, usage vs tier. | LIC-12 | S | 1.5 | Core |
| FR-017 | Owner **self-service upgrade**: add a line, add-on or tier from the app, with price shown and pro-rata. | LIC-13 | C | 1.5 | Core |
| FR-018 | Native licence invoicing (GST invoice vendor → tenant, pro-rata, e-mandate collection). | LIC-10, GAP-68 | C | 2 | Core |
| FR-019 | Reseller / partner hierarchy with tenant assignment and commission. | LQ-9 | W | 2 | Core |

### 4.2 Tenant, location and configuration (module: `tenant-config`) · FR-020 – FR-039

| ID | Requirement | Trace | Pri | Phase | Licence |
|---|---|---|---|---|---|
| FR-020 | Tenant profile: legal name, brand name, logo and colours, GSTIN(s) per state, PAN, currency (INR), default language, support contact. | BRD 3, LIC-15 | M | MVP | Core |
| FR-021 | Location (branch) set-up: address, state (for GST), time zone, opening hours per weekday, holidays calendar, 24×7 flag, contact. | BRD 3, 16, GAP-28, GAP-59 | M | MVP | Core |
| FR-022 | **Facility** set-up per location, by type: gym floor, spa treatment room, thermal facility, arena facility/unit, pool. Each facility has a zone, capacity and status (open, closed, maintenance). | GAP-64, BRD 10.1, 11.1 | M | MVP | Core |
| FR-023 | **Configuration catalogue** (§6): every parameter has a key, type, default, allowed levels, validation and description. Values are set at platform, tenant, location, plan, facility, service or sport level, and a lower level overrides a higher one only where the parameter allows it. | BRD 3, 3.1 | M | MVP | Core |
| FR-024 | Configuration values are **effective-dated** (valid from). History is kept; changes are audited with before/after values. | BRD 2.2; build prompt EPIC-02 | M | MVP | Core |
| FR-025 | Configuration values are validated on save (type, range, cross-field rules, e.g. "max extension ≥ 0", "sauna occupancy ≤ facility safe capacity"). Invalid values are rejected with field-level messages. | BRD 3.1 | M | MVP | Core |
| FR-026 | **Effective value resolver**: given a context (tenant, location, plan, facility), return the effective value and the level it came from. Shown in the settings UI. | BRD 3 | M | MVP | Core |
| FR-027 | Zones per location (gym floor, thermal, spa, arena, pool) linked to doors/devices, with per-zone entry rules. | GAP-15, BRD 7.2, 11.2 | M | MVP | Core |
| FR-028 | Demo tenant seed (anonymised data) for sales demos and testing. | Build prompt Part H | S | MVP | Core |
| FR-029 | Guided **onboarding wizard**: tenant → locations → facilities → enable capabilities → plans → staff → devices. Steps are hidden where the location is not licensed. | PO-DIR-01, Q13, Q17 | S | MVP | Core |
| FR-030 | Safety capacities (thermal safe occupancy, pool lifeguard bands, water-quality limits) need Owner confirmation, audited, before the facility can open for booking. | Q13, Q21, GAP-03 | M | MVP | +THM / +POOL |

### 4.3 Identity, RBAC and audit (modules: `identity-access`, `audit`) · FR-040 – FR-059

| ID | Requirement | Trace | Pri | Phase | Licence |
|---|---|---|---|---|---|
| FR-040 | Staff sign-in with a unique user per person (no shared logins), OIDC, configurable session timeout (default idle 30 min). | BRD 2.2, GAP-39 | M | MVP | Core |
| FR-041 | MFA mandatory for Owner, Manager, Accountant, Platform Admin and Platform Sales; optional for other staff. | GAP-37 | M | MVP | Core |
| FR-042 | Permission-based RBAC: atomic permissions (§7) bundled into roles. Default roles are seeded per BRD 2.3; the Owner can clone and create custom roles. | BRD 2.2 | M | MVP | Core |
| FR-043 | Every role assignment is scoped to one or more locations; permissions carry a scope (tenant / location / own). | BRD 2.2 | M | MVP | Core |
| FR-044 | Approval limits per role (goodwill days, discount %, refund amount, price override %, fee waiver). Requests above the limit create an approval task for the next role up. | BRD 2.2, 3.1, GAP-38 | M | MVP | Core |
| FR-045 | Segregation of duties: the requester cannot approve their own above-limit request. Owner self-approval needs a mandatory reason and appears in the weekly summary. | BRD 2.2, GAP-18 | M | MVP | Core |
| FR-046 | PII masking: mobile, ID numbers and health fields are masked unless the user holds the specific `*.pii.view` permission. Biometric templates are never viewable or exportable. | BRD 2.2 | M | MVP | Core |
| FR-047 | Append-only, tamper-evident (hash-chained) **audit log**: who, what, when, before/after, location, device/IP, reason. Covers all create/update/delete actions, overrides, refunds, manual check-ins, extensions, configuration changes and licence changes. | BRD 2.2, 16 | M | MVP | Core |
| FR-048 | Audit search and export (Owner: all; Manager: own locations, read-only). Retention 7 years. Entries reference a pseudonymous customer ID. | BRD 2.3, 16, GAP-36 | M | MVP | Core |
| FR-049 | Platform Admin **support access**: requested, approved by the tenant Owner (or emergency break-glass), time-boxed (≤ 24 h), fully audited and visible to the Owner. | BRD 2.1, GAP-39 | M | MVP | Core |
| FR-050 | Member sign-in to the PWA by mobile OTP; optional passkey. | BRD 4.2, 13.2 | M | MVP | Core |
| FR-051 | Tamper alerts when the audit hash chain fails verification. | Build prompt Part E | S | MVP | Core |

### 4.4 Customer and member (module: `member`) · FR-060 – FR-089

| ID | Requirement | Trace | Pri | Phase | Licence |
|---|---|---|---|---|---|
| FR-060 | **Customer** record as the root identity, with roles Member, Guest, PAYG, Lead. One person = one customer per tenant. | GAP-48 | M | MVP | Core |
| FR-061 | Register a member with the mandatory fields of BRD 4.1 (identity, contact, emergency contact, PAR-Q declaration, T&C and waiver). A unique Member ID is created once the mobile is verified by OTP. | BRD 4.1, 4.2, US-01 | M | MVP | Core |
| FR-062 | Consents captured separately with version, timestamp and channel: T&C/waiver, biometric, marketing (SMS / WhatsApp / e-mail), photo use. Consents can be withdrawn at any time. | BRD 4.1, 16 | M | MVP | Core |
| FR-063 | Duplicate detection on mobile, name + DOB, and biometric 1:N at enrolment; duplicates flagged to the Manager, never merged silently. | BRD 4.2, 5.3 #5 | M | MVP | Core |
| FR-064 | Minors (< 18): guardian name, mobile and guardian OTP consent; guardian–child link; minimum joining age configurable (default 14). | BRD 4.1, 4.2, GAP-34 | M | MVP | Core |
| FR-065 | Marketing, at-risk campaigns and birthday messages are blocked for customers under 18. | GAP-34 | M | MVP | Core |
| FR-066 | KYC-lite: ID type + last 4 digits; no Aadhaar image; optional DigiLocker-verified document; other ID images encrypted with a retention limit. | BRD 4.1, 4.2, GAP-32 | S | MVP | Core |
| FR-067 | Health data (PAR-Q, safety declaration, intake) stored with field-level encryption and accessible only by permission. Medical-clearance flag set from positive answers. | BRD 4.1, 10.3, GAP-35 | M | MVP | Core |
| FR-068 | Member statuses: Prospect → Active → Expired / Inactive → Archived; Blacklisted (Owner only, with reason). Archive happens automatically 24 months after the last subscription. | BRD 4.2, GAP-57 | M | MVP | Core |
| FR-069 | DPDP self-service: the member views and downloads their data (JSON/PDF) and requests deletion. Deletion removes biometric templates immediately, including on devices (FR-207). Financial records are kept as legally required; other PII is anonymised. | BRD 4.2, 16, GAP-36 | M | MVP | Core |
| FR-070 | Automatic biometric deletion N days (default 90) after the last subscription ends. | BRD 16, GAP-33 | M | MVP | Core |
| FR-071 | Member profile timeline: subscriptions, attendance, leave, payments, bookings, notes (by permission). | BRD 13.2, 14 | S | MVP | Core |
| FR-072 | Guest and PAYG lightweight registration by mobile OTP (name, mobile, waiver consent); upgrade to Member on first subscription. | BRD 11.3, GAP-48 | M | MVP | ARENA |
| FR-073 | **Corporate / academy / school account**: organisation, GSTIN, billing contact, credit limit, payment terms, contract rate cards; linked customers. | BRD 11.3, 11.6, GAP-49 | S | 1.5 | ARENA |
| FR-074 | Swim-competency flag and concession eligibility (junior / senior / student) with proof recorded at the first visit. | BRD 11.3, 11.5 | S | MVP | ARENA / +POOL |

### 4.5 Catalogue, plans and entitlements (module: `catalog`) · FR-090 – FR-119

| ID | Requirement | Trace | Pri | Phase | Licence |
|---|---|---|---|---|---|
| FR-090 | Owner creates plans with no code change: name, code, type, category, duration, price, GST/SAC, joining fee, locations, access hours, leave eligibility, extension cap (days), family size, sale window, active flag. | BRD 6.1 | M | MVP | GYM (Core engine) |
| FR-091 | Plan types: weekly, monthly, quarterly, half-yearly, yearly, flexi day-pack, flexi yearly (day-wallet), family. Sport-only, spa-only and sauna-only memberships use the same engine. | BRD 6.2, 6.7 | M | MVP | GYM / SPA / ARENA |
| FR-092 | **Price versioning:** a price change applies only to new sales and renewals; existing subscriptions keep their purchase price. | BRD 6.1 | M | MVP | Core |
| FR-093 | Plan **categories** (Gym, Thermal, Spa, Sports-per-sport, Bundle) enforce one active subscription per member per category. | BRD 6.1, GAP-21 | M | MVP | Core |
| FR-094 | **Entitlement set** per plan: gym access, thermal sessions per week/month or unlimited, spa discount %, service credits, sports free hours per week/month, member rate, guest passes. | BRD 6.7, GAP-22 | M | MVP | Core |
| FR-095 | Entitlement credit period (week / month) and rollover (expire or roll over 1 period) are configurable. | BRD 6.7, GAP-22 | M | MVP | Core |
| FR-096 | **Bundles** combine entitlements across lines; a bundle can be sold only at locations licensed for every included line. | BRD 6.7, LIC-06, GAP-65 | M | MVP | Core |
| FR-097 | Day-wallet plan parameters: wallet value, daily debit, vouchers = value ÷ debit (must be a whole number; validation), outer validity, low-balance alert thresholds, refund policy. | BRD 6.6, Q1, Q2 | M | MVP | GYM |
| FR-098 | Flexi day-pack parameters: visits N, validity days. | BRD 6.4 | M | MVP | GYM |
| FR-099 | Family plan parameters: base duration, min/max members (2–4), allowed relations, replacements per term, replacement fee. | BRD 6.3, Q7 | M | MVP | GYM |
| FR-100 | Paid add-on extension product (e.g. +1 month), with a flag for whether it counts toward the hard cap. | BRD 6.5 | S | MVP | GYM |
| FR-101 | Discounts and coupons: %, flat, validity, usage limits, eligible plans/services; referral credits. | BRD 12.1 | M | MVP | Core |
| FR-102 | **Rate cards** (arena): absolute price per bookable unit or unit group × customer type × time band × season. Optional multiplier generator to fill the matrix. | BRD 11.3, GAP-23 | M | MVP | ARENA |
| FR-103 | Time bands (off-peak, peak, weekend, public holiday) and seasons per facility/sport; holiday calendar per location. | BRD 11.3, GAP-59 | M | MVP | ARENA |
| FR-104 | Customer types: member with sports entitlement, member without, member's guest, PAYG, concession, corporate. | BRD 11.3 | M | MVP | ARENA |
| FR-105 | Rate card changes by the Arena Manager need Owner approval before publishing. | BRD 2.3 | M | MVP | ARENA |
| FR-106 | Add-ons on bookings (floodlights, equipment, coach, bowling machine) priced per slot or unit; lighting surcharge after a configured time. | BRD 11.3, 3.1 | S | MVP | ARENA |
| FR-107 | Hour packs (e.g. 10 h badminton, 20 net sessions) with validity, for members and non-members. | BRD 11.4 | S | 1.5 | ARENA |
| FR-108 | Spa service packages (N sessions of a service at a discount, with validity). | BRD 6.7 | S | 1.5 | SPA |
| FR-109 | Gift cards and vouchers: fixed value or service-specific, code, validity, partial redemption; sold online and at the desk. | BRD 6.7 | S | 1.5 | SPA (Core engine) |
| FR-110 | Thermal pay-per-session product and thermal add-on for plans. | BRD 10.2, Q14 | M | MVP | +THM |

### 4.6 Subscription lifecycle (module: `subscription`) · FR-120 – FR-149

| ID | Requirement | Trace | Pri | Phase | Licence |
|---|---|---|---|---|---|
| FR-120 | Sell a plan to a member: price snapshot, start date (today or future), payment(s), invoice. The subscription becomes Active (or Scheduled) on full payment, or per the part-payment policy. | BRD 6.1, 12.1 | M | MVP | GYM (Core engine) |
| FR-121 | Subscription statuses: Draft, Pending payment, Scheduled, Active, On leave, Grace, Suspended, Expired, Cancelled, Refunded, with defined transitions. Names follow the glossary. | BRD 6.1, GAP-26 | M | MVP | Core |
| FR-122 | **Non-transferable:** a subscription is bound to one customer. No transfer function exists; cancel + refund per policy only. | BRD 6.1 | M | MVP | Core |
| FR-123 | End-date calculation per decision D-05, covering month-end and leap-year rules. | BRD 6.2, GAP-06 | M | MVP | Core |
| FR-124 | **Stacking:** an early renewal is queued to start the day after the derived end date of the current subscription, and is recomputed on every ledger change. | BRD 6.1, GAP-13 | M | MVP | Core |
| FR-125 | **Upgrade** with pro-rata credit of unused days, valued on the derived end date; a Scheduled leave must be cancelled first; downgrade only at renewal. | BRD 6.1, GAP-14 | M | MVP | GYM |
| FR-126 | **Extension ledger:** every extension is an append-only entry (type: leave / goodwill / compensation / paid; days; source; reason; approved by). The end date is always derived as base end + ledger, capped. Direct end-date edits are not possible. | BRD 8.2 | M | MVP | Core |
| FR-127 | **Hard cap** = base end + plan max extension days. Leave and goodwill count toward it; compensation does not; paid extensions count per configuration. Remaining capacity is shown before any extension. | BRD 8.2, 8.3, 8.4, GAP-07, GAP-17 | M | MVP | GYM |
| FR-128 | **Goodwill extension:** grant days with a mandatory reason code (medical, relocation, complaint, promotional, other + note) and optional document; within the role limit (cumulative per term) it is immediate, above it an approval task goes to the Owner. | BRD 8.1, 8.3, US-04 | M | MVP | GYM |
| FR-129 | Owner override to exceed the hard cap with goodwill (audited). | BRD 8.3 | M | MVP | GYM |
| FR-130 | **Compensation extension:** Owner applies bulk days to all active subscriptions of a location for a closure date range. It also extends day-wallet and day-pack outer validity, applies once per family plan, and never double-counts days already on leave. | BRD 8.1, GAP-17 | M | MVP | GYM |
| FR-131 | **Grace period:** entry with a warning for N days (default 0, max 7); on renewal the new term starts the day after the old end date. | BRD 3.1, Q8, GAP-20 | M | MVP | GYM |
| FR-132 | Suspend / reactivate a subscription (Manager/Owner, with reason): entry denied, end date unchanged, audited. | BRD 6.1, GAP-27 | S | MVP | Core |
| FR-133 | Cancel and refund per the plan refund policy (default: no refund after 7 days; pro-rata minus admin fee within 7 days) with a credit note. | BRD 12.1, Q10 | M | MVP | Core |
| FR-134 | **Family plan:** primary member + dependants share one start and end date; individual profile, consent and biometrics; replacement by Owner/Manager once per term (fee if configured); a removed member loses access immediately; adult-dependant reassignment of the primary role (audited). | BRD 6.3, Q7 | M | MVP | GYM |
| FR-135 | **Flexi day-pack:** one visit used on the first gym-floor check-in of a calendar day (branch local time); repeat entries free; unused visits expire at the end of validity. | BRD 6.4, GAP-15 | M | MVP | GYM |
| FR-136 | **Day-wallet:** one voucher used on the first successful gym-floor check-in of a calendar day at any allowed location (time zone of the entry location). Idempotent across re-entries, offline replay and duplicate events. | BRD 6.6, US-05, US-07, GAP-19 | M | MVP | GYM |
| FR-137 | Day-wallet balance, estimated end date, low-balance alerts at 30/15/5 vouchers; top-ups get their own outer validity; FIFO consumption. | BRD 6.6, GAP-19 | M | MVP | GYM |
| FR-138 | Day-wallet zero balance: deny with a top-up message. Offline over-use is reconciled into dues. | BRD 6.6, US-05, GAP-19 | M | MVP | GYM |
| FR-139 | Unused vouchers and visits lapse at outer validity, with revenue recognised at lapse. | BRD 6.6, Q2 | M | MVP | GYM |
| FR-140 | **Auto-renewal** with UPI AutoPay / e-mandate: renewal created as Pending payment at T-2; pre-debit notice at T-1 (≥ 24 h); debit in the off-peak window; failure → retries, then dues and Grace/Expired per policy. | BRD 12.1, GAP-45 | S | MVP | Core |
| FR-141 | Entitlement balance tracking per period (thermal sessions, service credits, sports hours, guest passes), paused during leave. | BRD 6.7, 7.2 | M | MVP | Core |

### 4.7 Leave / freeze (module: `leave`) · FR-150 – FR-169

| ID | Requirement | Trace | Pri | Phase | Licence |
|---|---|---|---|---|---|
| FR-150 | Apply for leave on leave-eligible plans only (default quarterly and above, family). | BRD 7.2, Q5 | M | MVP | GYM |
| FR-151 | Validation: continuous period ≥ minimum (default 14 days); start in the future (notice ≥ 1 day); start ≥ subscription start; end ≤ derived end date; no overlap; max days per leave (60); max leaves per subscription (2; Scheduled-or-later count, cancelled-by-member before start does not). | BRD 3.1, 7.2, GAP-09, GAP-10, GAP-11 | M | MVP | GYM |
| FR-152 | Leave reason (configurable list); medical leave may have its own maximum and document requirement. | BRD 7.2, GAP-12 | S | MVP | GYM |
| FR-153 | Before OTP, show the expected new end date. If the hard cap limits it, show the capped date and require explicit confirmation. | BRD 8.2, US-02 | M | MVP | GYM |
| FR-154 | **OTP confirmation** to the member's registered mobile (primary member for family plans): Pending OTP → Scheduled. A Pending OTP request expires with the OTP. | BRD 7.2, 7.4 | M | MVP | GYM |
| FR-155 | Channels: member PWA, front desk on behalf (OTP still to the member), kiosk (optional). | BRD 7.3 | M | MVP | GYM |
| FR-156 | Status lifecycle: Pending OTP, Scheduled, Active, Completed, Cancelled by member, Cancelled by entry, Cancelled by staff; scheduled activation and completion at branch-local midnight. | BRD 7.4 | M | MVP | GYM |
| FR-157 | On completion, calculate the extension (days absent per D-07; ≥ minimum → credit, else none), write a ledger entry and notify the member with the new end date. | BRD 8.2, 8.4 | M | MVP | GYM |
| FR-158 | **Cancel by OTP** (member, via app/portal/front desk): Scheduled → no extension; Active → extension on days already absent if ≥ minimum (Q4: credit actual days). | BRD 7.6, Q4 | M | MVP | GYM |
| FR-159 | **Gate-on-leave rule** (default deny-and-confirm): an Active-leave scan on the gym floor is denied with message and reason `ON_LEAVE`; cancellation needs OTP via app/kiosk or a front-desk-triggered OTP; once cancelled → Cancelled by entry, entry allowed. Alternative mode (auto-cancel on first scan) is configurable. | BRD 7.5, Q3 | M | MVP | GYM |
| FR-160 | A Scheduled leave is not affected by entry before its start date. | BRD 7.5 | M | MVP | GYM |
| FR-161 | **Family leave:** applied to the whole plan by the primary member; any family member's gym-floor entry (after OTP to the primary member) cancels it for all; extension only for the continuous period with no family attendance. | BRD 7.7, GAP-16 | M | MVP | GYM |
| FR-162 | Zone rule: arena, pool, thermal and spa zone entries do **not** cancel gym leave (configurable per zone). | BRD 7.2, 11.8, Q19, GAP-15 | M | MVP | GYM |
| FR-163 | During leave, entitlements pause and do not accrue. Future spa/sauna/arena bookings inside the leave are flagged and the member chooses to keep or cancel them. Arena bookings during leave use the member-without-entitlement or PAYG rate (configurable). | BRD 7.2, 11.8 | M | MVP | GYM |
| FR-164 | Cancel by staff (Manager/Owner) with reason, audited. | BRD 7.4 | M | MVP | GYM |
| FR-165 | Optional freeze fee per leave or per month (default ₹0), invoiced at confirmation. | BRD 7.2, Q12 | S | MVP | GYM |
| FR-166 | Leave confirmation, start, end, cancellation and extension notifications per BRD 12.2. | BRD 7.2, 12.2 | M | MVP | GYM |

### 4.8 Access control and attendance (module: `access-control`) · FR-170 – FR-199

| ID | Requirement | Trace | Pri | Phase | Licence |
|---|---|---|---|---|---|
| FR-170 | Check-in methods: face, fingerprint, RFID/NFC card or band, dynamic QR, manual. Each method is enabled per location and zone. | BRD 5.1 | M | MVP | Core |
| FR-171 | **Gate decision engine**, fixed order: identify → staff/member → subscription status → leave → plan rules (location, hours, vouchers/visits, daily limit) → dues/blacklist/medical flags → anti-passback/debounce → actuate + message + log with reason code. Result: Allow / Deny / Allow-with-warning. | BRD 5.2 | M | MVP | Core |
| FR-172 | **Zone-aware decisions:** gym floor checks the subscription; thermal checks entitlement + slot + declaration + capacity + time band; arena checks a booking within the check-in window; pool checks booking + lifeguard band + competency. | BRD 10.2, 11.2, 11.5, GAP-15 | M | MVP | Core (+line) |
| FR-173 | Standard reason codes: `NO_MATCH`, `LIVENESS_FAIL`, `EXPIRED`, `NOT_STARTED`, `SUSPENDED`, `ON_LEAVE`, `WRONG_LOCATION`, `OUTSIDE_HOURS`, `NO_VOUCHERS`, `DUES`, `BLACKLISTED`, `MEDICAL_CLEARANCE`, `ANTI_PASSBACK`, `CAPACITY_FULL`, `NO_BOOKING`, `LIFEGUARD_LIMIT`, `FACILITY_CLOSED`, `DEVICE_OFFLINE_MANUAL`. | BRD 5.2, 5.3 | M | MVP | Core |
| FR-174 | Gate and front-desk screens show the decision message. On a deny, the front desk gets shortcuts: renew, pay dues, cancel leave (send OTP). | BRD 5.3 #13, 7.5 | M | MVP | Core |
| FR-175 | **Manual check-in** with reason code, staff ID and optional photo; reported as an exception KPI. | BRD 5.1 | M | MVP | Core |
| FR-176 | **Debounce** (default 2 min) and **anti-passback** per location/zone. | BRD 3.1, 5.2, 5.3 #10 | M | MVP | Core |
| FR-177 | **Auto check-out** at closing time ("system closed"); for 24×7 locations, after the max visit length (default 4 h). | BRD 3.1, 5.3 #11, GAP-28 | M | MVP | Core |
| FR-178 | **Dynamic QR:** signed, rotates every 30 s, bound to the member's device session, with replay protection; photo capture at QR/card entries. | BRD 5.1, 5.3 #6, GAP-31 | M | MVP | Core |
| FR-179 | Card/band lifecycle: issue, link, report lost (instant deactivation), replace. | BRD 5.1 | M | MVP | Core |
| FR-180 | Biometric failure handling: 3 retries; offer an alternate method; route to the front desk; FRR events logged per member and device; re-enrolment suggested after 5 failures in 7 days. | BRD 5.3 #1, #2 | M | MVP | Core |
| FR-181 | Spoof/liveness failure: deny, capture image (if consented), alert the front desk, log a security event. | BRD 5.3 #3 | M | MVP | Core |
| FR-182 | Look-alike / twins flag: raised match threshold and fingerprint second factor for flagged members. | BRD 5.3 #4 | S | MVP | Core |
| FR-183 | Member attendance history (date, time, location, zone, method, decision). | BRD 5, 13.2 | M | MVP | Core |
| FR-184 | Live occupancy per location and zone (gym, thermal, pool) for front desk, attendant tablet and member app. | BRD 10.2, 14.1 | M | MVP | Core |
| FR-185 | Gate decision latency ≤ 1 s with on-device match; ≤ 2 s with server match (NFR-001). | BRD 5.2, 16 | M | MVP | Core |
| FR-186 | Turnstile and door actuation through the device adapter; fail-safe exit on power or device failure. | BRD 5.3 #8 | M | MVP | Core |
| FR-187 | Tailgating: link camera events to scans where single-pass sensors exist. | BRD 5.3 #12 | C | 2 | +INT |

### 4.9 Device integration and edge (module: `device-integration`; edge gateway; simulator) · FR-200 – FR-219

| ID | Requirement | Trace | Pri | Phase | Licence |
|---|---|---|---|---|---|
| FR-200 | Vendor-neutral **device adapter** contract mapping vendor events to {device_id, person_id, method, match_score, liveness, timestamp, direction}. | BRD 5.4 | M | MVP | Core |
| FR-201 | **ZKTeco/eSSL adapter** (PUSH/ADMS) through the branch edge gateway (TLS termination, device serial allow-list, replay checks). | BRD 5.4, D-04, Research §2 | M | MVP | Core |
| FR-202 | Second adapter: Suprema (G-SDK) or Matrix COSEC, chosen by pilot demand. | BRD 17.3, Q9 | S | 1.5 | +DEV |
| FR-203 | Hikvision ISAPI adapter on request. | BRD 5.4, GAP-05 | C | 2 | +DEV |
| FR-204 | **Device registry** per location: model, serial, zone, direction, firmware, status (online/offline), last heartbeat; offline alerts. | BRD 5.3 #7, 14.2 | M | MVP | Core |
| FR-205 | **Enrolment:** 2 fingers + face; quality check (NFIQ 2 for fingerprints); re-capture below threshold; 1:N de-dup per brand; biometric consent required first. | BRD 5.1, 5.3 #5, US-01, GAP-30 | M | MVP | Core |
| FR-206 | **Offline whitelist:** each device/edge holds who may enter, with validity dates, status, leave windows and day-wallet balance; max offline window configurable (default 24 h); events queued with original timestamps and synced exactly once on reconnect. | BRD 5.3 #7, US-07, GAP-29 | M | MVP | Core |
| FR-207 | Templates are distributed only to devices at locations the member's plan allows. Deletion (consent withdrawal, DPDP request, retention expiry, member removal) is propagated to every device, with confirmation tracked. | BRD 5.3 #15, #17, 16, GAP-33 | M | MVP | Core |
| FR-208 | Clock sync from the server; when drift > 60 s, use server receipt time and flag the event. | BRD 5.3 #9 | M | MVP | Core |
| FR-209 | Device capacity check: warn when the whitelist or template count approaches the model limit. | GAP-29 | S | MVP | Core |
| FR-210 | **Device simulator** speaking the ZKTeco PUSH protocol, with scripted scenarios for every BRD 5.3 edge case (match, no-match, low score, liveness fail, offline replay, clock drift, duplicate punch, device down, twins, card, QR). Usable in automated tests and sales demos. | BRD 5.4 | M | MVP | Core |
| FR-211 | Synthetic biometric test data only (no real member data in tests). | BRD 5.4 | M | MVP | Core |
| FR-212 | Adaptive face-template refresh (configurable, default off). | BRD 5.3 #2 | C | 1.5 | Core |
| FR-213 | Member-app face check-in and back-office de-dup via an open-source engine (licence-checked). | BRD 5.4 | C | 2 | Core |

### 4.10 Billing and payments (module: `billing-payments`) · FR-220 – FR-259

| ID | Requirement | Trace | Pri | Phase | Licence |
|---|---|---|---|---|---|
| FR-220 | Payment modes: cash, UPI, card, net banking, gateway payment link, UPI AutoPay / e-mandate; split tender in one sale. | BRD 12.1, 9.5 | M | MVP | Core |
| FR-221 | **Gateway adapter** (Razorpay first; PayU and Cashfree later) using hosted checkout / tokenisation; no card data stored. Per-tenant merchant accounts or gateway Route/split; the platform never holds funds. | BRD 12.1, GAP-40, GAP-44 | M | MVP | Core |
| FR-222 | **Webhooks:** signature verified on the raw body; dedupe by event ID; safe against out-of-order delivery (forward-only state transitions); reconciliation job against gateway settlement reports. | Research §3 | M | MVP | Core |
| FR-223 | **Idempotency keys** on every payment, booking and sale write. | Build prompt Part E | M | MVP | Core |
| FR-224 | **GST invoice:** GSTIN, SAC, CGST/SGST or IGST by place of supply, rate per SAC per tenant (effective-dated), invoice series per GSTIN per financial year, B2C GST-inclusive display with breakdown. | BRD 12.1, GAP-41, D-18 | M | MVP | Core |
| FR-225 | **Credit notes** for refunds and cancellations, linked to the original invoice. | BRD 12.1 | M | MVP | Core |
| FR-226 | Part payment and instalments (configurable); dues ledger per customer; dues shown at the gate and front desk. | BRD 12.1 | M | MVP | Core |
| FR-227 | Refunds to source or as credit-wallet balance, within role limits. | BRD 2.3, 11.4 | M | MVP | Core |
| FR-228 | **Credit wallet:** closed-system, non-cash-out, tenant-scoped, with expiry (default 12 months). | BRD 11.4, GAP-43 | S | MVP | Core |
| FR-229 | Daily **cash closing** per receptionist: expected vs counted, with variance. | BRD 12.1 | M | MVP | Core |
| FR-230 | **Expense entry** per location by category (rent, salaries, utilities, equipment, maintenance, marketing). | BRD 12.1, GAP-02 | S | MVP | Core |
| FR-231 | **Deferred revenue:** subscriptions recognised over the term; day-wallet per voucher used and at lapse; packages/hour packs per use; gift cards at redemption. | BRD 6.6, 14.2, GAP-42 | S | MVP | Core |
| FR-232 | GST timing per item type is configurable (on payment for advances; at redemption for gift vouchers). | GAP-42 | S | MVP | Core |
| FR-233 | No-show and late-cancel fees: deducted from the deposit or added to dues and collected at the next visit (no card-on-file). | BRD 9.2, GAP-40 | S | MVP | Core |
| FR-234 | **Split payment** for arena bookings: share links per player; 2-hour split hold; reminder 1 h before expiry; on expiry the organiser pays the balance or the booking is released and paid shares refunded; one invoice per payer. | BRD 11.4, US-11, GAP-24 | S | 1.5 | ARENA |
| FR-235 | **Retail POS:** products with barcode, stock, low-stock alert and GST; single checkout for services, products, gift cards, packages and memberships. | BRD 9.5 | S | 1.5 | SPA (Core POS) |
| FR-236 | Corporate monthly invoice on credit terms; e-invoice (IRN) where the tenant's AATO requires it. | BRD 11.3, GAP-49 | S | 1.5 | ARENA |
| FR-237 | Accounting export (CSV/Excel) of invoices, payments, credit notes and expenses; Tally/Zoho Books connectors in Phase 2. | BRD 16 | S | MVP (CSV) / 2 | Core / +INT |
| FR-238 | Equipment rental deposit held as a liability; damage charge invoiced with GST. | BRD 11.4, GAP-60 | S | 1.5 | ARENA |

### 4.11 Notifications and OTP (module: `notification`) · FR-260 – FR-279

| ID | Requirement | Trace | Pri | Phase | Licence |
|---|---|---|---|---|---|
| FR-260 | **OTP service:** 6 digits, 5-min validity, 3 attempts, resend after 30 s, max 3 resends per hour, 15-min lock after 3 failures (per purpose + mobile), audit event; purpose-bound and single-use. | BRD 3.1, GAP-62 | M | MVP | Core |
| FR-261 | OTP channel order configurable (default: WhatsApp authentication template → DLT SMS fallback). | BRD 12.2, D-22 | M | MVP | Core |
| FR-262 | **Template management:** DLT templates (entity ID, header, template ID, variables) and WhatsApp templates (category, approval status) per tenant; platform defaults in English and Hindi. | BRD 12.2 | M | MVP | Core |
| FR-263 | **Event-driven notifications** per BRD 12.2: welcome, receipt/invoice, leave events, extension applied, day-wallet low balance, sauna timer, arena confirmation/reminder, closures, dues, waitlist. | BRD 12.2 | M | MVP | Core (+line) |
| FR-264 | **Expiry reminder scheduler:** T-15, T-7, T-3, T-1, T0, T+3, T+7 (configurable); stops on renewal; adds to the front-desk follow-up list. | BRD 12.2, US-06 | M | MVP | Core |
| FR-265 | Inactive-member nudge after N days without a visit (default 10). | BRD 3.1, 12.2 | S | MVP | Core |
| FR-266 | Consent and age checks before marketing messages; opt-out honoured on all channels within 24 h. | BRD 12.2, GAP-34 | M | MVP | Core |
| FR-267 | Delivery tracking (sent, delivered, failed) and channel fallback for critical messages (OTP, sauna timer, closures). | GAP-47 | M | MVP | Core |
| FR-268 | Web push for the installed PWA; best-effort, with WhatsApp/SMS fallback. | BRD 12.2, GAP-47 | S | MVP | Core |
| FR-269 | Message usage metering per location (feeds FR-009), with cost visible to the Owner. | GAP-46, LIC-09 | M | MVP | Core |
| FR-270 | Quiet hours for non-urgent messages (default 21:00–08:00). | ASSUMPTION (TRAI good practice) | S | MVP | Core |
| FR-271 | Birthday/anniversary messages (marketing consent, adults only). | BRD 12.2 | C | 1.5 | +CRM |

### 4.12 Thermal facilities – sauna, steam, ice bath (module: `thermal`) · FR-280 – FR-299

| ID | Requirement | Trace | Pri | Phase | Licence |
|---|---|---|---|---|---|
| FR-280 | Facility set-up: type, location, gender policy by time band, opening hours, safe max occupancy (Owner-confirmed), slot length and frequency, walk-in hold-back %, max session minutes, minimum age. | BRD 10.1, 3.1, Q13 | M | MVP | +THM |
| FR-281 | Temporary capacity reduction or closure (cleaning, maintenance, fault); affected bookings are notified and offered another slot. | BRD 10.1 | M | MVP | +THM |
| FR-282 | **Capacity slot booking:** seat quota per slot, minus walk-in hold-back; max slots per member per day (default 2). | BRD 10.2 | M | MVP | +THM |
| FR-283 | Entitlement check at booking and at the door: plan includes thermal, sessions left this period, add-on purchased, or pay-per-session. | BRD 10.2, US-09 | M | MVP | +THM |
| FR-284 | Door decision: deny on no entitlement, wrong time band, facility full, closed, under minimum age, or no valid safety declaration / medical clearance. | BRD 10.2, 10.3, US-09 | M | MVP | +THM |
| FR-285 | **Session timer:** entry and exit logged; alert to member (push/display) and attendant at max session time (sauna 15, steam 12 min). | BRD 10.2, US-09 | M | MVP | +THM |
| FR-286 | **Safety declaration:** one-time, renewed yearly, with a "consult your doctor" acknowledgement; flagged members need medical clearance. | BRD 10.3 | M | MVP | +THM |
| FR-287 | **Attendant checklists:** cleaning at an interval (default 2 h), temperature/humidity readings with ranges, heater and emergency-button checks. A missed or out-of-range entry alerts the Spa/Facility Manager and can close the facility. | BRD 10.3, US-10 | M | MVP | +THM |
| FR-288 | **Incident log:** time, people, action taken, photos; immediate alert to the Owner. | BRD 10.3 | M | MVP | +THM (Core engine) |
| FR-289 | Live occupancy counter on the attendant tablet and member app. | BRD 10.2 | M | MVP | +THM |
| FR-290 | Safety rules shown before the first booking and on displays. | BRD 10.3 | S | MVP | +THM |
| FR-291 | Sauna controller IoT temperature feed. | BRD 10.3 | C | 2 | +INT |

### 4.13 Sports arena (module: `arena`) · FR-300 – FR-339

| ID | Requirement | Trace | Pri | Phase | Licence |
|---|---|---|---|---|---|
| FR-300 | **Venue model:** Location → Sport → Facility → Bookable unit, configurable without code; sport catalogue editable by the Owner/Arena Manager. | BRD 11.1, US-13 | M | MVP | ARENA |
| FR-301 | Facility attributes: sports, indoor/outdoor, surface, floodlights, covered, capacity, min/max players, gender/age restriction, photos, rules, seasonal on/off. | BRD 11.1 | M | MVP | ARENA |
| FR-302 | **Parent/child units** (turf → halves, court → half courts, pool → lanes): booking the whole blocks the parts, and booking a part blocks the whole. | BRD 11.1, 11.8, US-13 | M | MVP | ARENA |
| FR-303 | **Layouts** for multi-sport halls (1 basketball court or 4 badminton courts); booking one layout blocks the others. | BRD 11.1 | M | MVP | ARENA |
| FR-304 | Opening hours, holidays, seasons and slot templates per facility (slot length, changeover buffer). | BRD 11.1, 3.1 | M | MVP | ARENA |
| FR-305 | **Availability grid** by sport, facility and time (day/week) for staff, member PWA and public website widget. | BRD 11.2 | M | MVP | ARENA |
| FR-306 | **Atomic slot hold:** no double booking across desk, app, web and (later) aggregators; unpaid hold expires after 10 min; the loser of a race sees "just booked" and alternatives. | BRD 11.2, 11.8 | M | MVP | ARENA |
| FR-307 | Booking types in MVP: single slot and consecutive slots; maintenance and weather blocks. | BRD 11.2 | M | MVP | ARENA |
| FR-308 | **Booking window** by customer type (members 14 days, PAYG 7 days) and per-organiser limits (2/day, 6/week, 1 prime-time/day per sport); staff block bookings are exempt. | BRD 3.1, 11.2, GAP-25 | M | MVP | ARENA |
| FR-309 | **Pricing:** rate card lookup by unit, customer type, time band and season, plus add-ons and lighting surcharge, less entitlements (free hours), package hours or coupons, plus GST. The final price is always shown before payment. | BRD 11.3, US-11, US-12 | M | MVP | ARENA |
| FR-310 | Member entitlement use: free off-peak hours are consumed per hour booked; the member rate applies after that; guests add a guest fee per head. | BRD 11.3, US-12 | M | MVP | ARENA |
| FR-311 | **Player list:** organiser plus members, guests and non-members; capacity checked; guest waiver signed via an OTP link. | BRD 11.2, 11.3 | M | MVP | ARENA |
| FR-312 | **PAYG checkout:** register by mobile OTP, choose a slot, prepay in full online. | BRD 11.3, US-11 | M | MVP | ARENA |
| FR-313 | Payment options per customer type: full prepayment (default), deposit, pay at venue (members only by default), credit wallet. | BRD 11.4 | M | MVP | ARENA |
| FR-314 | **Booking check-in:** booking QR or member biometric, valid from 15 min before start; no-show if not checked in 15 min after start, and the slot can be released and resold. | BRD 11.2, 3.1 | M | MVP | ARENA |
| FR-315 | Guest check-in with the organiser's shared booking QR once the waiver is signed. | BRD 11.8 | S | MVP | ARENA |
| FR-316 | **Cancellation tiers** (free > 24 h, 50% 24–6 h, none < 6 h – configurable per sport); refund to source or credit wallet. | BRD 3.1, 11.4 | M | MVP | ARENA |
| FR-317 | **Weather / venue closure:** staff marks the closure; unused time credited pro rata or refunded; all players notified. | BRD 11.4, 11.8 | S | MVP | ARENA |
| FR-318 | Repeated no-show penalty (e.g. 3 in 30 days → online booking blocked for 14 days). | BRD 11.4 | S | MVP | ARENA |
| FR-319 | Waitlist per slot; automatic offer on cancellation; first to pay wins. | BRD 11.2, GAP-54 | S | MVP | ARENA |
| FR-320 | Facility closed for maintenance after booking: notify players, offer a move or credit. | BRD 11.8 | M | MVP | ARENA |
| FR-321 | Hold expiry during payment: if payment succeeds after expiry, re-hold if the slot is still free, otherwise auto-refund. | Build prompt STORY-12.5 | M | MVP | ARENA |
| FR-322 | **Recurring weekly** bookings (e.g. every Tuesday for 12 weeks) with conflict preview. | BRD 11.2 | S | 1.5 | ARENA |
| FR-323 | **Block bookings** (academy, tournament, corporate, school) by the Arena Manager; coach requests. | BRD 11.2, 2.3 | S | 1.5 | ARENA |
| FR-324 | **Open play / find players:** organiser opens a booking to others by skill level, each paying their share. | BRD 11.2 | C | 1.5 | ARENA |
| FR-325 | **Equipment rental** (rackets, balls, bowling machine) with stock, deposit and damage charges. | BRD 11.4 | S | 1.5 | ARENA |
| FR-326 | Manual **channel blocks** to reserve inventory sold on aggregator apps until sync exists. | Q20 | S | MVP | ARENA |
| FR-327 | Floodlight failure: move or credit the booking; raise a maintenance ticket. | BRD 11.8 | S | MVP | ARENA |
| FR-328 | Maintenance requests by groundsman, with Arena Manager approval creating a maintenance block. | BRD 2.3 | S | MVP | ARENA |
| FR-329 | Aggregator channel sync (Playo, Hudle) with commission tracking. | BRD 11.7, Q20 | C | 2 | +INT |
| FR-330 | Dynamic (demand-based) pricing. | BRD 11.3, 17.3 | W | 2 | ARENA |
| FR-331 | Court lighting controller integration (lights only for paid bookings). | BRD 11.2 | C | 2 | +INT |

### 4.14 Pool and aquatics (module: `arena`, pool sub-domain) · FR-340 – FR-354

| ID | Requirement | Trace | Pri | Phase | Licence |
|---|---|---|---|---|---|
| FR-340 | Pools with lanes and depth zones; session types (lap swim, open swim, women-only, kids, family, aqua aerobics, lessons, private hire). | BRD 11.5 | M | MVP | +POOL |
| FR-341 | Capacity per lane (default 6 lap swim) and per session; lane allocation by speed class. | BRD 11.5, 3.1 | M | MVP | +POOL |
| FR-342 | **Lifeguard gate:** minimum lifeguards per pool and per occupancy band (from local regulation, Owner-confirmed). The pool cannot open for booking if the roster is short; new entries stop when the band limit is reached until another lifeguard checks in. | BRD 11.5, 11.8, US-14, Q21 | M | MVP | +POOL |
| FR-343 | **Water-quality log** (pH, free chlorine, temperature, clarity) at an interval (default 2 h); out-of-range readings alert the Arena Manager, who can close the pool; closure cancels affected sessions with credit. | BRD 11.5, US-14 | M | MVP | +POOL |
| FR-344 | Swim-competency flag required for deep water; children under the configured age (default 12) must be accompanied. | BRD 11.5 | M | MVP | +POOL |
| FR-345 | Hygiene rules shown on booking and at entry. | BRD 11.5 | S | MVP | +POOL |
| FR-346 | Lifeguard may close the pool for safety (audited). | BRD 2.3 | M | MVP | +POOL |
| FR-347 | **Swim lessons:** levels, terms, recurring batches, instructor qualification check, waitlist, make-up lessons, progress reports to parents. | BRD 11.5 | S | 1.5 | +POOL / +ACAD |

### 4.15 Academies and events (module: `academy-events`) · FR-355 – FR-369

| ID | Requirement | Trace | Pri | Phase | Licence |
|---|---|---|---|---|---|
| FR-355 | Coaching batches: sport, schedule, coach, court allocation via block booking, capacity, monthly or term fees, sibling discount. | BRD 11.6 | S | 1.5 | +ACAD |
| FR-356 | Student attendance and progress marked by the coach; parents see their own child's records. | BRD 11.6, 2.3, GAP-34 | S | 1.5 | +ACAD |
| FR-357 | Corporate, school and party bookings: enquiry → quote → deposit → confirmation, with GST invoice and add-ons. | BRD 11.6 | S | 1.5 | +ACAD |
| FR-358 | Tournaments and leagues: registration, fees, teams, fixtures, automatic court allocation, results, leaderboards. | BRD 11.6, 17.3 | C | 2 | +ACAD |

### 4.16 Spa (module: `spa`) · FR-370 – FR-399

| ID | Requirement | Trace | Pri | Phase | Licence |
|---|---|---|---|---|---|
| FR-370 | **Service catalogue:** category, description, duration options with price per duration, GST/SAC, buffer before/after, add-ons, required resources (therapist skill + optional gender preference, room type, equipment), member/non-member price, online visibility. | BRD 9.1 | M | 1.5 | SPA |
| FR-371 | **Resource booking:** offer only times where therapist, room and equipment are all free including buffers; lock all of them atomically in one step. | BRD 9.2, US-08 | M | 1.5 | SPA |
| FR-372 | "Any therapist" or chosen therapist; respects skills, working hours, breaks and leave. | BRD 9.2 | M | 1.5 | SPA |
| FR-373 | **Couples / group booking:** 2+ therapists in a couples room at the same start time, booked as one linked appointment. | BRD 9.2, US-08 | M | 1.5 | SPA |
| FR-374 | **Itineraries:** back-to-back multi-service sequences across resources (may reserve a thermal seat through the thermal module). | BRD 9.2, GAP-53 | S | 1.5 | SPA (+THM) |
| FR-375 | Alternative suggestions and gap reduction when a slot is not available. | BRD 9.2 | S | 1.5 | SPA |
| FR-376 | Online booking 24×7 (PWA, website widget); front-desk drag-and-drop calendar by therapist and by room. | BRD 9.2 | M | 1.5 | SPA |
| FR-377 | Waitlist: notify matching clients on cancellation; first to confirm wins. | BRD 9.2, GAP-54 | S | 1.5 | SPA |
| FR-378 | Deposits by service and client type (members 0%, guests 25% default); late-cancel window 24 h; no-show fee 50% or package-session forfeit; fee waiver within the Spa Manager limit. | BRD 3.1, 9.2, Q15, GAP-40 | M | 1.5 | SPA |
| FR-379 | Reminders 24 h and 2 h before, with confirm/reschedule link. | BRD 9.2 | M | 1.5 | SPA |
| FR-380 | Appointment status: Booked → Confirmed → Checked-in → In service → Completed → Paid; or Cancelled / Late cancel / No-show. Check-in by biometric or QR. | BRD 9.2 | M | 1.5 | SPA |
| FR-381 | **Intake form:** digital, e-signed, refreshed every 12 months; contraindication flags shown to the therapist; blocking rules for specific services until a manager overrides. | BRD 9.3 | M | 1.5 | SPA |
| FR-382 | **Treatment notes** (SOAP), visible to therapists and the Spa Manager only; the member sees a summary. | BRD 9.3 | S | 1.5 | SPA |
| FR-383 | Therapist rosters, skills, certifications with expiry alerts, preferred rooms, breaks, leave requests. | BRD 9.4 | M | 1.5 | SPA |
| FR-384 | **Commission rules:** % of service, flat per service, retail %, tiered targets; tips recorded separately; own commission report. | BRD 9.4, Q16 | S | 1.5 | SPA |
| FR-385 | Therapist and room utilisation daily (booked ÷ available hours). | BRD 9.4 | S | 1.5 | SPA |
| FR-386 | Post-treatment feedback and rebook prompt 2 h after service. | BRD 12.2 | S | 1.5 | SPA |
| FR-387 | Home-care product recommendation on the appointment; retail-to-service ratio. | BRD 9.5 | C | 1.5 | SPA |
| FR-388 | Hotel PMS integration (room posting, in-house guests). | BRD 9.6 | C | 2 | +INT |

### 4.17 CRM and retention (module: `crm-retention`) · FR-400 – FR-419

| ID | Requirement | Trace | Pri | Phase | Licence |
|---|---|---|---|---|---|
| FR-400 | Lead capture (walk-in, website form, social ads, phone, referral), assignment to staff with follow-up tasks and due dates. | BRD 13.1 | S | 1.5 | +CRM |
| FR-401 | Lead stages: New → Contacted → Tour booked → Trial → Converted / Lost (with lost reason). | BRD 13.1 | S | 1.5 | +CRM |
| FR-402 | **Trial passes** (1 or 3 days, one per mobile), QR-only access, automated conversion messages. | BRD 13.1, GAP-56 | S | 1.5 | +CRM |
| FR-403 | Online sign-up and purchase with e-signature of terms and waiver. | BRD 13.1 | M | MVP | Core |
| FR-404 | **At-risk scoring** with three tiers from explainable signals (visit drop ≥ 50% vs previous 4 weeks, 10 days without a visit, failed payment, expiry without renewal, unresolved complaint). | BRD 3.1, 13.2 | S | 1.5 | +CRM |
| FR-405 | Automated triggers: no visit in 7/10 days, payment failed, expiring, no first visit 3 days after joining, package almost used. | BRD 13.2 | S | 1.5 | +CRM |
| FR-406 | Staff call list with outcome recording. | BRD 13.2 | S | 1.5 | +CRM |
| FR-407 | Win-back campaigns, referral programme with rewards, NPS/star feedback. | BRD 13.2 | C | 1.5 | +CRM |
| FR-408 | Google / Meta lead form integration. | BRD 16 | C | 2 | +INT |
| FR-409 | Predictive (ML) churn scoring. | BRD 13.2, 17.3 | W | 2 | +CRM |

### 4.18 Staff (module: `staff`) · FR-420 – FR-434

| ID | Requirement | Trace | Pri | Phase | Licence |
|---|---|---|---|---|---|
| FR-420 | Staff profiles linked to user accounts, roles and locations; staff attendance via the same devices and methods, stored separately from members. | BRD 5.5 | M | MVP | Core |
| FR-421 | Shifts and rosters per location; lateness, early leaving, overtime and absence against the shift, with tolerance (default 10 min); off-shift entries allowed and flagged. | BRD 5.5, GAP-55 | M | MVP | Core |
| FR-422 | Manual staff attendance only by the Manager, with reason; flagged in reports. | BRD 5.5 | M | MVP | Core |
| FR-423 | Staff leave requests and approval by the Manager/Owner. | BRD 5.5 | S | MVP | Core |
| FR-424 | Monthly attendance export for payroll (CSV/Excel). | BRD 5.5 | M | MVP | Core |
| FR-425 | Lifeguard and attendant duty rosters (feed FR-342). | BRD 2.1, 11.5 | M | MVP | +POOL / +THM |
| FR-426 | Payroll processing. | BRD 1.4, 17.3 | W | 2 | Core |

### 4.19 Reporting and dashboards (module: `reporting`) · FR-435 – FR-469

All reports: filter by date range, location, plan and staff; export to Excel/PDF; row-level scoping by tenant, location and permission; shown only when the source line is licensed **[BRD 14.2, PO-DIR-01]**.

| ID | Requirement | Trace | Pri | Phase | Licence |
|---|---|---|---|---|---|
| FR-435 | **Owner dashboard (real-time, ≤ 60 s stale):** today's check-ins, people in now, thermal and pool occupancy, courts booked and free peak slots, spa appointments and utilisation, active members, new joins, renewals, expiring in 7 days, dues, collections vs target. Tiles appear per licensed line. | BRD 14.1, GAP-50 | M | MVP | Core |
| FR-436 | Membership: active by plan/location, new vs renewed, renewal rate, churn, family vs individual mix. | BRD 14.2 | M | MVP | GYM |
| FR-437 | Expiry and renewals: expiring in 7/15/30 days, expired not renewed (win-back list), follow-up status by staff. | BRD 14.2 | M | MVP | GYM |
| FR-438 | Revenue by plan, location, payment mode and staff; discounts; refunds. | BRD 14.2 | M | MVP | Core |
| FR-439 | Deferred revenue: unearned balances (subscriptions, day-wallet, packages, gift cards) and monthly recognition. | BRD 14.2 | S | MVP | Core |
| FR-440 | Collections: dues ageing (0–30, 31–60, 60+), daily cash closing, failed auto-debits. | BRD 14.2 | M | MVP | Core |
| FR-441 | Attendance: peak-hour heatmap, average visits per member per week, attendance by plan, first visit after joining. | BRD 14.2 | M | MVP | GYM |
| FR-442 | Leave and extension: on leave now, leave days, cancelled by entry, extension liability, **goodwill by employee**. | BRD 8.3, 14.2 | M | MVP | GYM |
| FR-443 | Access exceptions: denied by reason, manual check-ins by staff, FRR by device, spoof attempts, offline device events. | BRD 14.2 | M | MVP | Core |
| FR-444 | Day-wallet: vouchers sold, used, remaining, lapsed; average days to consume. | BRD 14.2 | M | MVP | GYM |
| FR-445 | Staff: attendance, lateness, overtime, trainer-assigned members, sales by staff. | BRD 14.2 | S | MVP | Core |
| FR-446 | Sauna/thermal: occupancy by slot and day, sessions vs entitlement, walk-in vs booked, over-time alerts, cleaning-log compliance, incidents. | BRD 14.2 | M | MVP | +THM |
| FR-447 | Arena: utilisation heatmap, revenue per court-hour, peak vs off-peak fill, member/guest/PAYG mix, cancellations and no-shows, floodlight hours, PAYG-to-member conversion. | BRD 14.2 | M | MVP | ARENA |
| FR-448 | Pool: occupancy vs lifeguard bands, water-quality log compliance, incidents and closures; lessons by level (1.5). | BRD 14.2 | S | MVP | +POOL |
| FR-449 | Spa: RevPATH, therapist utilisation, room occupancy, average ticket, rebooking rate, no-show and late-cancel rate, retail-to-service ratio, package and gift-card liability, commission. | BRD 14.2 | M | 1.5 | SPA |
| FR-450 | Leads and retention: enquiries, trials, conversion by source and staff, at-risk by tier, win-back, NPS. | BRD 14.2 | S | 1.5 | +CRM |
| FR-451 | **Profitability:** branch P&L (revenue − expenses), gross margin, cost per member, break-even members. | BRD 14.2, GAP-02 | S | 1.5 | +ANL |
| FR-452 | Membership cohorts (3/6/12 months), LTV, ARPM. | BRD 14.2 | S | 1.5 | +ANL |
| FR-453 | Cross-sell: gym members using spa/thermal/arena, revenue per member across services, bundle uptake (needs ≥ 2 lines). | BRD 14.2, PO-DIR-01 | S | 1.5 | +ANL |
| FR-454 | Scheduled e-mail of the weekly owner summary. | BRD 14.2 | S | MVP | Core |
| FR-455 | Reconciliation checks: report totals match source ledgers (invoices, payments, vouchers, extensions). | Build prompt Part G | M | MVP | Core |
| FR-456 | Academy reports: enrolment and fees. | BRD 14.2 | S | 1.5 | +ACAD |

### 4.20 Member portal – PWA (zone: `member-portal`) · FR-470 – FR-489

| ID | Requirement | Trace | Pri | Phase | Licence |
|---|---|---|---|---|---|
| FR-470 | Installable PWA with tenant branding; English and Hindi; sign-in by mobile OTP. | BRD 13.2, 16, LIC-15 | M | MVP | Core |
| FR-471 | Dynamic QR entry (FR-178). | BRD 5.1, 13.2 | M | MVP | Core |
| FR-472 | View plan, status, derived end date, extension ledger summary, entitlement balances, day-wallet balance. | BRD 6.6, 13.2 | M | MVP | Core |
| FR-473 | Apply for and cancel leave with OTP. | BRD 7.3, 7.6 | M | MVP | GYM |
| FR-474 | Book and cancel thermal slots and arena slots; view bookings; share booking QR with guests. | BRD 10.2, 11.2 | M | MVP | +THM / ARENA |
| FR-475 | Pay and renew online; view and download invoices; pay dues. | BRD 13.2 | M | MVP | Core |
| FR-476 | Attendance history, profile, consents, data download and deletion request. | BRD 4.2, 13.2 | M | MVP | Core |
| FR-477 | Split-payment pay page (no login needed, via a signed link). | BRD 11.4 | S | 1.5 | ARENA |
| FR-478 | Spa booking, intake forms, packages and gift cards. | BRD 9 | M | 1.5 | SPA |
| FR-479 | Feedback, offers and progress. | BRD 13.2 | C | 1.5 | +CRM |
| FR-480 | Public booking widget for the tenant website (arena, later spa). | BRD 9.2, 11.2 | S | MVP | ARENA |
| FR-481 | Navigation shows only the lines licensed and enabled at the member's location(s). | PO-DIR-01 | M | MVP | Core |

### 4.21 Integrations and open API (module: various) · FR-490 – FR-499

| ID | Requirement | Trace | Pri | Phase | Licence |
|---|---|---|---|---|---|
| FR-490 | Open REST API (versioned, OAuth client credentials per tenant) and outbound webhooks for key events. | BRD 16 | S | 1.5 | +INT |
| FR-491 | Accounting connectors (Tally / Zoho Books). | BRD 16 | C | 2 | +INT |
| FR-492 | Hotel PMS, aggregator sync, IoT – see FR-388, FR-329, FR-291, FR-331. | BRD 9.6, 11.7, 10.3 | C | 2 | +INT |

---

## 5. Non-functional requirements

Targets are measurable and verified by the method given. Percentiles are measured at the server unless noted.

### 5.1 Performance and capacity

| ID | Requirement | Target | Verification | Trace |
|---|---|---|---|---|
| NFR-001 | Gate decision latency | p95 < 1 s scan-to-actuation with on-device match; p95 < 2 s with server match | Simulator load test; field test at pilot | BRD 5.2, 16 |
| NFR-002 | Arena slot hold | p95 < 300 ms; zero double bookings under 500 concurrent contenders for the same slot | k6/Gatling burst test + DB invariant check | Build prompt Part F, GAP-51 |
| NFR-003 | API latency | Reads p95 < 300 ms, writes p95 < 800 ms at design load | Load test in staging | Part F |
| NFR-004 | Dashboards and reports | Owner dashboard < 3 s at 50,000 members per tenant; standard reports < 5 s for 12 months of data; exports async beyond 10 s | Load test with seeded data | BRD 16, GAP-50 |
| NFR-005 | Front-desk speed | Walk-in registration + sale + payment completed in < 3 minutes (median, trained receptionist); check-in lookup < 5 s | Usability test at pilot | BRD 16 |
| NFR-006 | Scale | 1,000+ tenants, 100+ locations per tenant, 5,000 check-ins per location per day; peak 25 check-ins/min/location; 500 concurrent booking users per tenant | Capacity model + load test | BRD 16, GAP-51 |
| NFR-007 | Web vitals | LCP < 2.5 s, INP < 200 ms, CLS < 0.1 on a mid-range Android phone over 4G | Lighthouse CI budgets, RUM | Part F |
| NFR-008 | Batch jobs | Nightly jobs (leave activation, expiry, voucher lapse, reminders) complete within 30 min for the largest tenant; reminders sent within 15 min of the scheduled time | Job metrics | BRD 12.2 |

### 5.2 Availability, resilience and DR

| ID | Requirement | Target | Verification | Trace |
|---|---|---|---|---|
| NFR-010 | Cloud availability | 99.5% monthly (excluding announced maintenance ≤ 4 h/month, off-peak) | SLO monitoring | BRD 16 |
| NFR-011 | Offline gate | Entry decisions continue for ≥ 24 h without cloud connectivity; events sync exactly once with original timestamps within 15 min of reconnect | Simulator offline scenarios | BRD 5.3 #7, 16, US-07 |
| NFR-012 | Backup and DR | RPO ≤ 1 h, RTO ≤ 4 h; daily backups + point-in-time recovery; quarterly restore drill | DR drill report | BRD 16 |
| NFR-013 | Graceful degradation | Payment gateway, WhatsApp or SMS outage must not block check-in or offline-capable flows; failed messages are retried and fall back | Chaos tests | Part F |
| NFR-014 | Idempotency | Retried or duplicate requests and webhooks produce no duplicate charges, bookings, vouchers or ledger entries | Contract + concurrency tests | Part E, FR-223 |

### 5.3 Security

| ID | Requirement | Target | Trace |
|---|---|---|---|
| NFR-020 | Standard | OWASP ASVS 4.0.3/5.0 Level 2; OWASP Top 10 and API Security Top 10 covered by tests | BRD 16, Part E |
| NFR-021 | Transport and storage encryption | TLS 1.2+ everywhere; mTLS edge gateway ↔ cloud; AES-256 at rest; field-level encryption for mobile, ID numbers and health data | BRD 16, Part E |
| NFR-022 | Biometric templates | Stored in a separate encrypted store; never exportable by any role or API; deletion propagated to devices within 24 h | BRD 2.2, 5.3 #18, 16 |
| NFR-023 | Tenant isolation | Zero cross-tenant data access: enforced in the API **and** in database row-level security; automated cross-tenant tests in CI, including cache keys | Part E, Research H-4 |
| NFR-024 | Authentication | MFA per FR-041; short-lived access tokens (≤ 5 min); refresh rotation; no tokens in browser storage | GAP-37, Part E |
| NFR-025 | Rate limiting | Login, OTP, booking holds and public endpoints rate-limited per IP, user and tenant | Part E |
| NFR-026 | Vulnerability SLAs | Critical 7 days, High 30 days, Medium 90 days; no new High/Critical at merge (SAST, SCA, secrets, IaC, container scans) | Part E |
| NFR-027 | Pen testing | External penetration test before go-live and yearly | Part E |
| NFR-028 | Payments | PCI DSS scope SAQ-A (hosted checkout; no card data) | GAP-40, Part E |
| NFR-029 | Incident response | CERT-In reporting within 6 h; DPDP breach notification process; forensic log retention | Part E, BRD 16 |

### 5.4 Privacy and compliance

| ID | Requirement | Target | Trace |
|---|---|---|---|
| NFR-030 | Data residency | All tenant data stores in India regions; sub-processors listed in the privacy notice | BRD 16, GAP-46 |
| NFR-031 | DPDP | Purpose-specific consent records; notice in English and Hindi; access request fulfilled within 7 days and erasure within 30 days (ASSUMPTION – legal to confirm); children's data rules (FR-064/065) | BRD 4.2, 16, Research H-7 |
| NFR-032 | Retention | Biometrics deleted 90 days after the last subscription; audit 7 years; financial records per law (8 years under GST – ASSUMPTION, CA to confirm); configurable per tenant within legal minimums | BRD 16, GAP-33 |
| NFR-033 | Aadhaar | No full Aadhaar number or image stored anywhere, including logs | BRD 4.2, GAP-32 |
| NFR-034 | Messaging compliance | 100% of SMS sent through DLT-registered templates; WhatsApp only approved templates; marketing only with consent and opt-out | BRD 12.2 |
| NFR-035 | Logs | No PII or secrets in logs (mask mobile, names, OTPs); verified by automated log scanning | Part F |

### 5.5 Audit

| ID | Requirement | Target | Trace |
|---|---|---|---|
| NFR-040 | Immutability | Audit log append-only and hash-chained; daily chain verification; tamper alert within 1 h | BRD 2.2, 16, Part E |
| NFR-041 | Coverage | 100% of actions listed in FR-047 audited (verified by a test per action type) | BRD 2.2 |

### 5.6 Usability, accessibility and localisation

| ID | Requirement | Target | Trace |
|---|---|---|---|
| NFR-050 | Accessibility | WCAG 2.2 AA for all staff and member UIs | Part A |
| NFR-051 | Languages | English and Hindi at launch; other languages addable via translation files without code change | BRD 16 |
| NFR-052 | Devices | Staff: desktop/laptop Chrome/Edge (last 2 versions), tablets for attendants; members: Android 9+ Chrome, iOS 16.4+ Safari (PWA) | ASSUMPTION |
| NFR-053 | Kiosk mode | Gate / front-desk / attendant screens run in a locked kiosk mode with auto-recovery | Part A |
| NFR-054 | Time and dates | All timestamps stored in UTC; shown in the location time zone; day boundaries (vouchers, leave, reports) use location local dates | BRD 16 |
| NFR-055 | Money | Amounts in INR minor units (paise) or exact decimals with explicit half-up rounding per line; GST rounding per invoice line | Part A |

### 5.7 Observability and operability

| ID | Requirement | Target | Trace |
|---|---|---|---|
| NFR-060 | Tracing | Distributed traces BFF → backend → edge gateway with correlation ID on every request | Part F |
| NFR-061 | Logs | Structured JSON with tenant, location and correlation IDs; 30 days hot, 1 year archive | Part F |
| NFR-062 | Metrics | RED metrics per endpoint; business metrics: check-ins/min, denies by reason, FRR per device, offline devices, bookings, holds expired, payments failed, messages failed | Part F |
| NFR-063 | Alerting | Alerts with runbooks for SLO burn, offline devices > 15 min, webhook failures, job failures, audit chain failure | Part F |
| NFR-064 | Licence enforcement freshness | A licence or enablement change takes effect everywhere within 5 min (gate whitelist within the next sync) | PO-DIR-01 |

### 5.8 Maintainability and quality

| ID | Requirement | Target | Trace |
|---|---|---|---|
| NFR-070 | Module boundaries | Modulith verification and architecture tests pass on every build; no cross-module table access | Part A |
| NFR-071 | Test coverage | ≥ 80% line coverage on new domain code; mutation score ≥ 70% on domain rules (leave, extension, gate, day-wallet, pricing, holds, tax) | Part D |
| NFR-072 | Configurability | Every BRD-configurable rule is changeable through configuration (§6) without a release | BRD 3, G-7 |
| NFR-073 | API | Versioned paths (`/api/v1`), RFC 9457 problem details, cursor pagination, ETags | Part H |
| NFR-074 | Migrations | Backward-compatible (expand → migrate → contract); zero-downtime deploys | Part H |

### 5.9 Cost

| ID | Requirement | Target | Trace |
|---|---|---|---|
| NFR-080 | Unit economics | Infrastructure + third-party cost per licensed location ≤ 15% of the lowest-tier licence price (ASSUMPTION – PO to set) | PO-DIR-01 |
| NFR-081 | Messaging pass-through | Message cost metered per location and visible to the Owner; no unbounded platform-paid messaging | GAP-46 |

---

## 6. Configuration catalogue

**Levels:** P = platform, T = tenant, L = location, PL = plan, F = facility, SV = spa service, SP = sport. The **Level** column lists where the value may be set, from default to most specific; a lower level overrides a higher one only where listed. Every value is effective-dated and audited (FR-024).

### 6.1 Licensing and platform

| Key | Default | Level | Validation | Trace |
|---|---|---|---|---|
| `licence.trial.days` | 30 | P | 0–90 | LQ-5 |
| `licence.grace.days` | 15 | P, T (contract) | 0–60 | Packaging §4.2 |
| `licence.restricted.days` | 15 | P, T | 0–60 | Packaging §4.2 |
| `licence.suspendedNotice.days` | 30 | P | ≥ 0 | Packaging §4.2 |
| `licence.exportWindow.days` | 30 | P | 7–90 | LQ-11 |
| `licence.tierAlert.thresholds` | 90%, 100% | P | ascending, ≤ 100% | LQ-6 |
| `platform.supportAccess.maxHours` | 24 | P | 1–72 | GAP-39 |

### 6.2 Security, OTP and identity

| Key | Default | Level | Validation | Trace |
|---|---|---|---|---|
| `otp.length` | 6 | P | 4–8 | BRD 3.1 |
| `otp.validity.minutes` | 5 | P | 1–15 | BRD 3.1 |
| `otp.maxAttempts` | 3 | P | 1–5 | BRD 3.1 |
| `otp.resend.afterSeconds` | 30 | P | 15–120 | BRD 3.1 |
| `otp.resend.maxPerHour` | 3 | P | 1–10 | BRD 3.1 |
| `otp.lockout.minutes` | 15 | P | 5–60 | GAP-62 |
| `otp.channelOrder` | WHATSAPP, SMS | T | non-empty subset of {WHATSAPP, SMS} | D-22 |
| `session.staff.idleMinutes` | 30 | T | 5–480 | GAP-39 |
| `mfa.requiredRoles` | Owner, Manager, Accountant | T (may add, not remove) | superset of platform minimum | GAP-37 |

### 6.3 Member and privacy

| Key | Default | Level | Validation | Trace |
|---|---|---|---|---|
| `member.minAge` | 14 | T | 5–18 | BRD 4.2 |
| `member.guardianRequiredBelowAge` | 18 | P | fixed 18 (DPDP) | BRD 4.1, GAP-34 |
| `member.kyc.required` | false | T | bool | BRD 4.1 |
| `member.archive.afterMonths` | 24 | T | 6–84 | GAP-57 |
| `biometric.retentionDaysAfterLastSubscription` | 90 | T | 0–90 (cannot exceed 90) | BRD 16, GAP-33 |
| `trial.passDays` | 1 | T | 1, 3 | BRD 13.1 |

### 6.4 Subscription, plans and day-wallet

| Key | Default | Level | Validation | Trace |
|---|---|---|---|---|
| `plan.maxExtensionDays` | Yearly 90; Half-yearly 45; Quarterly 21; others 0 | PL | ≥ 0 | BRD 3.1, GAP-07 |
| `plan.leaveEligible` | true for quarterly and above, family | PL | bool | BRD 3.1, Q5 |
| `plan.joiningFee` | 0 | PL | ≥ 0 | BRD 6.1 |
| `plan.refundPolicy` | no refund after 7 days; pro-rata − admin fee within 7 | PL | policy object | BRD 12.1, Q10 |
| `plan.allowedLocations` | home location | PL | licensed locations only | Q11, LIC-07 |
| `plan.accessHours` | location hours | PL | within location hours | BRD 6.1 |
| `subscription.gracePeriodDays` | 0 | T, PL | 0–7 | BRD 3.1, Q8 |
| `goodwill.countsTowardCap` | true | T | bool | BRD 3.1, Q6 |
| `goodwill.limitDays.manager` | 15 (cumulative per term) | T | 0 ≤ x ≤ plan cap | BRD 3.1, GAP-18 |
| `paidExtension.countsTowardCap` | true | T | bool | BRD 6.5 |
| `family.size` | min 2, max 4 | PL | 2 ≤ min ≤ max ≤ 8 | BRD 3.1, Q7 |
| `family.replacementsPerTerm` | 1 | PL | 0–3 | BRD 6.3 |
| `family.replacementFee` | 0 | PL | ≥ 0 | BRD 6.3 |
| `family.allowedRelations` | spouse, child, parent, sibling | T | non-empty | BRD 6.3 |
| `dayWallet.value` | ₹18,000 | PL | > 0 | BRD 3.1, Q1 |
| `dayWallet.dailyDebit` | ₹50 | PL | > 0; value ÷ debit must be an integer | BRD 3.1, Q1 |
| `dayWallet.outerValidityMonths` | 24 | PL | 1–36 | BRD 3.1, Q2 |
| `dayWallet.lowBalanceAlerts` | 30, 15, 5 | PL | descending, ≥ 0 | BRD 6.6 |
| `dayPack.visits` / `dayPack.validityDays` | 12 / 45 | PL | > 0 | BRD 6.2 |
| `entitlement.creditPeriod` | WEEK (sports), MONTH (thermal, services) | PL | WEEK, MONTH | BRD 6.7, GAP-22 |
| `entitlement.rollover` | NONE | PL | NONE, ONE_PERIOD | BRD 6.7 |
| `autopay.debitWindow` | 06:00–09:30 local | P | outside NPCI peak hours | GAP-45 |
| `autopay.renewalLeadDays` | 2 | T | 2–5 | GAP-45 |

### 6.5 Leave

| Key | Default | Level | Validation | Trace |
|---|---|---|---|---|
| `leave.minContinuousDays` | 14 | T, PL | 1–60 | BRD 3.1 |
| `leave.maxDaysPerLeave` | 60 | PL | ≥ min | BRD 3.1 |
| `leave.maxRequestsPerSubscription` | 2 | PL | 0–6 | BRD 3.1 |
| `leave.noticeDays` | 1 | T | 1–30 | BRD 3.1 |
| `leave.reasons` | medical, travel, work, personal | T | non-empty | BRD 3.1 |
| `leave.medical.maxDays` | = `leave.maxDaysPerLeave` | PL | ≥ standard max | GAP-12 |
| `leave.medical.documentRequired` | false | T | bool | GAP-12 |
| `leave.fee` | ₹0 per leave | PL | ≥ 0; per leave or per month | BRD 3.1, Q12 |
| `leave.gateMode` | DENY_AND_CONFIRM_OTP | T | DENY_AND_CONFIRM_OTP, AUTO_CANCEL_FIRST_SCAN | BRD 7.5, Q3 |
| `leave.earlyCancelCredit` | ACTUAL_DAYS_IF_GE_MIN | T | ACTUAL_DAYS_IF_GE_MIN, NONE | BRD 8.2, Q4 |
| `leave.cancellingZones` | GYM_FLOOR | T | subset of zone types | GAP-15, Q19 |

### 6.6 Access control and devices

| Key | Default | Level | Validation | Trace |
|---|---|---|---|---|
| `gate.debounceMinutes` | 2 | L | 0–30 | BRD 3.1 |
| `gate.antiPassback` | off | L, F | bool | BRD 5.2 |
| `gate.autoCheckout` | at closing time | L | time or max visit hours | BRD 3.1, GAP-28 |
| `gate.maxVisitHours` (24×7) | 4 | L | 1–12 | GAP-28 |
| `gate.manualCheckinAllowed` | true | L | bool | BRD 3 |
| `gate.checkinMethods` | face, finger, card, QR, manual | L, F | non-empty | BRD 5.1 |
| `qr.rotationSeconds` | 30 | P | 15–60 | BRD 5.1 |
| `biometric.retriesBeforeFallback` | 3 | L | 1–5 | BRD 5.3 #1 |
| `biometric.reenrolSuggest` | 5 failures in 7 days | T | > 0 | BRD 5.3 #1 |
| `biometric.adaptiveEnrolment` | off | T | bool | BRD 5.3 #2 |
| `device.offlineMaxHours` | 24 | L | 1–72 | BRD 3.1, 5.3 #7 |
| `device.clockDriftMaxSeconds` | 60 | P | 10–300 | BRD 5.3 #9 |
| `staff.shiftToleranceMinutes` | 10 | T | 0–60 | BRD 5.5 |

### 6.7 Billing and notifications

| Key | Default | Level | Validation | Trace |
|---|---|---|---|---|
| `tax.rates` | SAC 999723 → 5%, no ITC (effective 22 Sep 2025) | P (seed), T | rate ≥ 0; effective-dated | GAP-41 |
| `tax.gstTiming` | ON_PAYMENT (subscriptions/wallets); ON_REDEMPTION (gift cards) | T | per item type | GAP-42 |
| `invoice.seriesFormat` | `{GSTIN-state}/{FY}/{seq}` | T | ≤ 16 chars per GST rules | BRD 12.1 |
| `billing.partPaymentAllowed` | false | T, PL | bool | BRD 12.1 |
| `discount.limit.reception` / `.manager` | 10% / 25% | T | 0–100% | GAP-38 |
| `refund.limit.manager` | ₹5,000 | T | ≥ 0 | GAP-38 |
| `creditWallet.expiryMonths` | 12 | T | 3–36 | GAP-43 |
| `reminder.expirySchedule` | T-15, T-7, T-3, T-1, T0, T+3, T+7 | T | offsets −60…+30 | BRD 3.1 |
| `reminder.channels` | SMS, WhatsApp, push | T | subset | BRD 12.2 |
| `retention.inactiveDays` | 10 | T | 3–60 | BRD 3.1 |
| `notification.quietHours` | 21:00–08:00 | T | time range | FR-270 |

### 6.8 Thermal

| Key | Default | Level | Validation | Trace |
|---|---|---|---|---|
| `thermal.slotMinutes` / `slotEveryMinutes` | 30 / 30 | F | 10–120 | BRD 3.1 |
| `thermal.maxOccupancy` | per facility (e.g. 6) | F | 1 ≤ x ≤ Owner-confirmed safe capacity | BRD 3.1, Q13 |
| `thermal.maxSessionMinutes` | sauna 15, steam 12 | F | 5–30 | BRD 3.1 |
| `thermal.minAge` | 16 | F | ≥ `member.minAge` | BRD 3.1 |
| `thermal.walkInHoldBackPercent` | 30 | F | 0–100 | BRD 10.2 |
| `thermal.maxSlotsPerMemberPerDay` | 2 | F | 1–6 | BRD 10.2 |
| `thermal.cleaningLogIntervalMinutes` | 120 | F | 30–480 | BRD 3.1 |
| `thermal.declarationValidityMonths` | 12 | T | 1–24 | BRD 10.3 |
| `thermal.readingRanges` | per type (temp, humidity) | F | min < max | BRD 10.3 |

### 6.9 Arena and pool

| Key | Default | Level | Validation | Trace |
|---|---|---|---|---|
| `arena.bookingWindowDays` | member 14, PAYG 7 | T, SP | 1–90; member ≥ PAYG | BRD 3.1 |
| `arena.slotMinutes` | badminton/tennis/nets 60; turf 60/90; pool 45 | F | 15–240 | BRD 3.1 |
| `arena.changeoverMinutes` | 0 | F | 0–30 | BRD 3.1 |
| `arena.maxBookings` | 2/day, 6/week, 1 prime-time/day | T, SP | ≥ 0 | BRD 3.1, GAP-25 |
| `arena.holdMinutes` | 10 | T | 5–30 | BRD 11.2 |
| `arena.cancellationTiers` | > 24 h 100%; 24–6 h 50%; < 6 h 0% | SP | ordered tiers | BRD 3.1 |
| `arena.weatherPolicy` | CREDIT_OR_REFUND | T | CREDIT, REFUND, CREDIT_OR_REFUND | BRD 3.1 |
| `arena.checkinWindowMinutes` | 15 before / 15 after | SP | 0–60 | BRD 3.1, 11.2 |
| `arena.noShowBlock` | 3 in 30 days → 14 days | T | > 0 | BRD 11.4 |
| `arena.splitHoldHours` | 2 | T | 0.5–24 | BRD 3.1 |
| `arena.guestFee` | per rate card | SP | ≥ 0 | BRD 3.1 |
| `arena.lightingSurchargeAfter` | 18:30 | F | time | BRD 3.1 |
| `arena.leaveBookingRate` | MEMBER_NO_ENTITLEMENT | T | MEMBER_NO_ENTITLEMENT, PAYG | BRD 11.8 |
| `pool.laneCapacity` | 6 | F | 1–12 | BRD 3.1 |
| `pool.lifeguardBands` | per local regulation (no default – must be set) | F | ascending bands; required before opening | BRD 3.1, Q21 |
| `pool.waterLogIntervalMinutes` | 120 | F | 30–480 | BRD 3.1 |
| `pool.waterRanges` | pH, free chlorine, temp (must be set) | F | required before opening | BRD 11.5, Q21 |
| `pool.unaccompaniedMinAge` | 12 | F | 0–18 | BRD 11.5 |

### 6.10 Spa (Phase 1.5)

| Key | Default | Level | Validation | Trace |
|---|---|---|---|---|
| `spa.cancellationWindowHours` | 24 | T, SV | 0–72 | BRD 3.1 |
| `spa.depositPercent` | members 0, guests 25 | SV | 0–50 | BRD 3.1, Q15 |
| `spa.noShowFeePercent` | 50 | SV | 0–100 | BRD 3.1 |
| `spa.bufferMinutes` | 10 after | SV | 0–60 | BRD 3.1 |
| `spa.intakeValidityMonths` | 12 | T | 1–24 | BRD 9.3 |
| `spa.reminders` | 24 h, 2 h | T | offsets | BRD 9.2 |

### 6.11 CRM (Phase 1.5)

| Key | Default | Level | Validation | Trace |
|---|---|---|---|---|
| `crm.atRiskRules` | visits −50% vs prior 4 weeks OR 10 days no visit OR failed payment | T | rule set | BRD 3.1 |
| `crm.triggers` | 7 / 10 days no visit; no first visit 3 days after joining | T | > 0 | BRD 13.2 |

---

## 7. RBAC – atomic permissions

### 7.1 Roles (seeded defaults; the Owner can clone or customise them)

| Code | Role | Code | Role |
|---|---|---|---|
| PA | Platform Admin (vendor) | SPM | Spa Manager |
| PS | Platform Sales (vendor) | THR | Therapist |
| OWN | Owner (tenant admin) | ARM | Arena Manager |
| MGR | Branch Manager | COA | Coach |
| REC | Receptionist / Front desk | LG | Lifeguard |
| TRN | Trainer | GRD | Groundsman / Maintenance |
| SUP | Support staff | ATT | Facility Attendant |
| ACC | Accountant | MEM | Member / PAYG / Guest (self) |

**Scope:** T = whole tenant · L = assigned locations · O = own records only. **Limit:** approval limit (config key in §6); above it an approval task goes to the next role (usually OWN). **Platform roles never see member PII** except through FR-049 support access.

### 7.2 Permission matrix

| Permission | Description | Roles (scope) | Limit / note | Trace |
|---|---|---|---|---|
| `platform.tenant.manage` | Create and edit tenants and contracts | PA | – | FR-002 |
| `platform.licence.assign` | Assign or change licences per location | PA, PS (propose; PA approves) | – | FR-003 |
| `platform.licence.override` | Manual licence state override | PA | audited | FR-004 |
| `platform.catalogue.manage` | Product catalogue, price book | PA | – | FR-001 |
| `platform.supportAccess.request` | Request time-boxed tenant access | PA | Owner approval | FR-049 |
| `tenant.licence.view` | View own licences and usage | OWN (T), MGR (L, read) | – | FR-006 |
| `tenant.capability.enable` | Enable or disable licensed capabilities per location | OWN (T) | – | FR-006 |
| `tenant.config.manage` | Tenant, location, facility configuration | OWN (T); MGR read (L) | – | BRD 2.3 |
| `config.facility.manage` | Facility set-up | OWN (T); SPM, ARM (L, own line) | safety capacities need OWN confirmation | FR-022, FR-030 |
| `staff.manage` | Staff users and role assignment | OWN (T); MGR (L) | MGR cannot assign OWN/ACC | BRD 2.3 |
| `role.manage` | Create and edit custom roles | OWN (T) | – | BRD 2.2 |
| `audit.view` | View and export the audit log | OWN (T); MGR (L, read) | – | BRD 2.3 |
| `approval.decide` | Approve or reject above-limit requests | OWN (T); MGR (L, for REC requests) | SoD: not own request | FR-044, FR-045 |
| `member.create` | Register a customer/member | OWN, MGR, REC (L); MEM (self online) | – | BRD 2.3 |
| `member.update` | Edit a profile | OWN, MGR, REC (L); MEM (O) | – | BRD 2.3 |
| `member.pii.view` | View unmasked mobile and ID | OWN (T), MGR (L), REC (L, mobile only) | – | BRD 2.2 |
| `member.health.view` | View PAR-Q / declarations / intake | OWN (T), MGR (L); THR (own clients); ATT (thermal declaration only); REC (flag only) | – | BRD 2.3 |
| `member.blacklist` | Blacklist or unblacklist | OWN (T) | reason mandatory | BRD 4.2 |
| `member.export` | DPDP data export on behalf of a member | OWN (T), MGR (L) | – | FR-069 |
| `member.delete` | Execute a DPDP erasure | OWN (T) | – | FR-069 |
| `biometric.enrol` | Enrol and re-enrol biometrics | OWN, MGR, REC (L) | consent required | BRD 2.3 |
| `biometric.delete` | Delete templates | OWN, MGR (L); MEM (O via consent withdrawal) | – | BRD 5.3 #15 |
| `plan.manage` | Create and edit plans, bundles, prices | OWN (T) | – | BRD 2.3 |
| `plan.view` | View the plan catalogue | OWN, MGR, REC (L); MEM | – | BRD 2.3 |
| `subscription.sell` | Sell or renew | OWN, MGR, REC (L); MEM (O, online) | – | BRD 2.3 |
| `subscription.discount` | Apply a discount at sale | OWN; MGR (L); REC (L) | `discount.limit.*` | BRD 2.3 |
| `subscription.upgrade` | Upgrade pro-rata | OWN, MGR, REC (L) | – | FR-125 |
| `subscription.suspend` | Suspend or reactivate | OWN (T), MGR (L) | reason | FR-132 |
| `subscription.cancelRefund` | Cancel and refund | OWN (T); MGR (L) | `refund.limit.manager` | BRD 2.3 |
| `family.member.replace` | Replace or add a family member | OWN (T), MGR (L) | once per term | BRD 6.3 |
| `goodwill.grant` | Grant a goodwill extension | OWN (T); MGR (L) | `goodwill.limitDays.manager` (cumulative) | BRD 2.3, 8.3 |
| `extension.cap.override` | Exceed the hard cap | OWN (T) | audited | BRD 8.3 |
| `extension.compensation` | Bulk compensation extension | OWN (T) | – | BRD 8.1 |
| `leave.apply.self` | Apply for or cancel own leave (OTP) | MEM (O) | – | BRD 2.3 |
| `leave.apply.onBehalf` | Raise or cancel leave for a member (OTP to member) | OWN, MGR, REC (L) | – | BRD 2.3 |
| `leave.cancel.staff` | Cancel leave as staff with reason | OWN (T), MGR (L) | audited | BRD 7.4 |
| `checkin.manual` | Manual check-in with reason | OWN, MGR, REC (L) | – | BRD 2.3 |
| `attendance.member.view` | View member attendance | OWN (T), MGR, REC (L); TRN (assigned); MEM (O) | – | BRD 2.3 |
| `attendance.staff.self` | Mark own attendance | all staff (O) | – | BRD 2.3 |
| `attendance.staff.manual` | Manual staff attendance | MGR (L) | reason | BRD 5.5 |
| `roster.manage` | Shifts and rosters | OWN (T), MGR (L); SPM (therapists); ARM (coaches, lifeguards) | – | BRD 5.5 |
| `device.manage` | Device registry, enrolment stations | OWN (T), MGR (L) | – | FR-204 |
| `payment.collect` | Collect payments, issue invoices | OWN, MGR, REC, ACC (L) | – | BRD 12.1 |
| `invoice.creditNote` | Issue credit notes | OWN (T), ACC (L), MGR (L) | within refund limit | BRD 12.1 |
| `cash.close` | Daily cash closing | REC (O), MGR (L) | – | BRD 12.1 |
| `expense.manage` | Expense entry | OWN, ACC (L), MGR (L) | – | BRD 12.1 |
| `report.operational.view` | Operational reports | OWN (T), MGR (L) | – | BRD 2.3 |
| `report.financial.view` | Revenue, collections, deferred revenue | OWN (T), ACC (L), MGR (L, no P&L) | – | BRD 2.3 |
| `report.pnl.view` | Profitability | OWN (T), ACC (L) | – | BRD 2.3 |
| `thermal.booking.manage` | Book or cancel thermal slots for others | OWN, SPM, REC (L) | – | BRD 2.3 |
| `thermal.capacity.override` | Capacity override (≤ safe capacity) | OWN, SPM (L) | never above safe capacity | BRD 2.3 |
| `thermal.log.record` | Cleaning, temperature logs, incidents | ATT (L); SPM read | – | BRD 2.3 |
| `facility.close` | Close a facility for maintenance or safety | OWN, SPM, ARM (L); LG (pool safety); ATT/GRD (request) | audited | BRD 2.3 |
| `arena.config.manage` | Sports, facilities, units, slots | OWN (T), ARM (L); REC read | – | BRD 2.3 |
| `arena.rateCard.manage` | Rate cards and pricing rules | ARM (L, draft); OWN (approve) | OWN approves | BRD 2.3 |
| `booking.create` | Create or cancel arena bookings | OWN, ARM, REC (L); COA (own batches); MEM (O) | – | BRD 2.3 |
| `booking.price.override` | Override price or waive fee | OWN; ARM (L); REC (L) | `price override ≤ 20%` (config) | BRD 2.3 |
| `booking.block` | Block bookings (academy, event, corporate) | OWN, ARM (L); COA (request) | – | BRD 2.3 |
| `arena.closure.weather` | Weather / maintenance closure | OWN, ARM (L); GRD (request) | – | BRD 2.3 |
| `pool.log.record` | Pool logs and incidents | LG (L); ARM, REC read | – | BRD 2.3 |
| `pool.safetyClose` | Close the pool for safety | LG, ARM, OWN (L) | – | BRD 2.3 |
| `academy.attendance.mark` | Coaching attendance and progress | COA (own batches); ARM read; MEM (own/child) | – | BRD 2.3 |
| `spa.catalogue.manage` | Services, pricing, rooms | OWN (T), SPM (L); REC read | – | BRD 2.3 |
| `spa.appointment.manage` | Book, move or cancel appointments | OWN, SPM, REC (L); THR (own diary); MEM (O) | – | BRD 2.3 |
| `spa.fee.waive` | Waive cancellation / no-show fee | OWN; SPM (L) | waiver limit (config) | BRD 2.3 |
| `spa.notes.write` | Treatment notes | THR (own clients); SPM read | – | BRD 2.3 |
| `commission.view` | Commission reports | OWN, SPM (L); THR (O) | – | BRD 2.3 |
| `crm.lead.manage` | Leads, tasks, trials | OWN, MGR, REC (L) | – | BRD 13 |
| `crm.campaign.manage` | Campaigns and triggers | OWN (T), MGR (L) | consent rules enforced | BRD 13 |

**Default-deny:** any permission not listed for a role is denied. Every endpoint and every query checks permission **and** scope **[Part A, Part E]**.

---

## 8. Epics, MVP cut line and release plan

### 8.1 Epic list

Based on the build prompt Part C, updated with Phase 1 decisions. **EPIC-20 is new** (PO-DIR-01).

| Epic | Name | FR range | Phase | Licence | Depends on |
|---|---|---|---|---|---|
| EPIC-00 | Engineering foundation (monorepo, CI, modulith skeleton, shell + 1 zone, Keycloak, observability, security scans, simulator skeleton) | NFR-0xx, FR-210 | MVP | – | – |
| EPIC-01 | Identity, RBAC and audit | FR-040–051 | MVP | Core | 00 |
| EPIC-02 | Tenant, location, facility and configuration | FR-020–030 | MVP | Core | 01 |
| **EPIC-20** | **Platform packaging and licensing** (catalogue, per-location licences, three-gate check, lifecycle, metering) | FR-001–015 | MVP | Core | 01, 02 |
| EPIC-03 | Customer/member registration and consent | FR-060–072 | MVP | Core | 02, 20, 10 (OTP) |
| EPIC-10 | Notifications and OTP | FR-260–270 | MVP | Core | 02 |
| EPIC-04 | Catalogue, plans and entitlements | FR-090–106, FR-110 | MVP | Core/GYM/ARENA | 02, 20 |
| EPIC-09 | Billing and payments | FR-220–233, FR-237 | MVP | Core | 03, 04 |
| EPIC-05 | Subscription lifecycle and extension ledger | FR-120–141 | MVP | Core/GYM | 04, 09 |
| EPIC-06 | Biometric and device integration (edge, ZKTeco adapter, simulator, enrolment) | FR-200–211 | MVP | Core | 00, 03 |
| EPIC-07 | Access control and attendance | FR-170–186, FR-420–425 | MVP | Core | 05, 06 |
| EPIC-08 | Leave (freeze) | FR-150–166 | MVP | GYM | 05, 07, 10 |
| EPIC-18 | Member portal PWA (MVP scope) | FR-470–476, FR-480–481 | MVP | Core | 03, 05, 09 |
| EPIC-17 | Reporting and dashboards (MVP scope) | FR-435–448, FR-454–455 | MVP | Core/lines | 05, 07, 09 |
| EPIC-11 | Thermal facilities | FR-280–290 | MVP | +THM | 07, 05 |
| EPIC-12 | Sports arena – set-up and booking | FR-300–321, FR-326–328 | MVP | ARENA | 04, 09 |
| EPIC-14a | Pool – booking with safety gate | FR-340–346 | MVP | +POOL | 12, 07 |
| EPIC-13 | Arena – split payment, recurring/block, hour packs, rentals, open play | FR-107, FR-234, FR-238, FR-322–325 | 1.5 | ARENA | 12 |
| EPIC-14b | Swim lessons and academies | FR-347, FR-355–357 | 1.5 | +POOL/+ACAD | 12, 14a |
| EPIC-15 | Spa | FR-108–109, FR-235, FR-370–387 | 1.5 | SPA | 05, 09, 11 |
| EPIC-16 | CRM and retention | FR-271, FR-400–407 | 1.5 | +CRM | 03, 10 |
| EPIC-17b | Advanced analytics and P&L | FR-449–453, FR-456 | 1.5 | +ANL | 17 |
| EPIC-21 | Second device brand | FR-202, FR-212 | 1.5 | +DEV | 06 |
| EPIC-22 | Licence dashboard, self-service upgrade, corporate accounts | FR-016–017, FR-073, FR-236 | 1.5 | Core | 20 |
| EPIC-19 | Integrations and Phase 2 items | FR-018–019, FR-187, FR-203, FR-213, FR-291, FR-329–331, FR-358, FR-388, FR-408–409, FR-426, FR-490–492 | 2 | +INT | various |

### 8.2 MVP cut line

**MVP = EPIC-00, 01, 02, 20, 03, 10, 04, 09, 05, 06, 07, 08, 18, 17, 11, 12, 14a** (all **M** and **S** requirements tagged MVP).

Cut rules if the timeline slips, in this order:
1. **S** items tagged MVP move to 1.5 (e.g. FR-140 AutoPay, FR-231 deferred revenue, FR-319 waitlist).
2. EPIC-14a (pool) moves to 1.5 as a whole. Do not ship pool booking without the safety gate.
3. EPIC-11 (thermal) moves to 1.5.

**Never cut from MVP:** licensing three-gate check, audit, tenant isolation, offline gate, leave/extension rules, GST invoicing, DPDP consent and deletion.

### 8.3 Release plan

*ASSUMPTION:* one cross-functional team of about 8 engineers (4 backend, 2 frontend, 1 QA/automation, 1 DevOps) in 2-week sprints. The Scrum Master/PO will refine this in sprint planning.

```mermaid
gantt
  dateFormat  YYYY-MM-DD
  title Indicative release plan (ASSUMPTION – 2-week sprints from Jan 2027)
  section M0 Foundation
  EPIC-00 Foundation            :m0a, 2027-01-04, 4w
  EPIC-01 Identity/RBAC/audit   :m0b, after m0a, 4w
  EPIC-02 Config + EPIC-20 Licensing :m0c, after m0b, 4w
  section M1 Gym core
  EPIC-03/10 Members + OTP      :m1a, after m0c, 4w
  EPIC-04/09 Catalogue + Billing:m1b, after m1a, 6w
  EPIC-05 Subscriptions         :m1c, after m1a, 6w
  EPIC-06 Devices + simulator   :m1d, after m0b, 10w
  section M2 Gym pilot
  EPIC-07 Access control        :m2a, after m1c, 4w
  EPIC-08 Leave                 :m2b, after m2a, 4w
  EPIC-18/17 Portal + reports   :m2c, after m1c, 8w
  Pilot – Gym line              :milestone, m2m, after m2b, 0d
  section M3 MVP GA
  EPIC-11 Thermal               :m3a, after m2b, 4w
  EPIC-12 Arena                 :m3b, after m2a, 8w
  EPIC-14a Pool                 :m3c, after m3b, 3w
  Hardening, pen test, DR drill :m3d, after m3c, 3w
  MVP GA – Gym, Arena, Thermal, Pool :milestone, m3m, after m3d, 0d
```

| Milestone | Exit criteria | Sellable |
|---|---|---|
| **M0 Foundation** | CI with all quality gates green; modulith verify passing; Keycloak realm; licence three-gate check working end to end on a sample capability; audit log live | – |
| **M1 Gym core** | Register → sell → invoice → pay (UPI) → subscription Active; extension ledger; ZKTeco simulator passes all BRD 5.3 scenarios | Demo only |
| **M2 Gym pilot** | Gate decisions with leave rule at a pilot location on real devices; offline 24 h proven; member PWA; core gym reports; 2 pilot tenants live | **Gym** line |
| **M3 MVP GA** | Thermal, Arena and Pool lines; NFR-001/002/004 load-tested; pen test passed; DR drill passed; DPDP processes ready | **Gym, Arena** + Thermal, Pool add-ons |
| **R1.5** | Spa line, CRM, Analytics, Academies, split payment, second device brand, licence dashboard | **Spa** line + all 1.5 add-ons |
| **R2** | Phase 2 items (EPIC-19) | Integrations add-on |

**Dependencies outside engineering (critical path):**

| Dependency | Needed by | Owner |
|---|---|---|
| Pilot tenants confirmed (device brand Q9, layouts Q17) | M1 | Business |
| Razorpay partner/merchant set-up; Route agreement (D-19) | M1 | Business |
| DLT entity, header and templates registered; WhatsApp Business verified, INR billing | M1 | Business |
| Tax advisor sign-off on SACs, rates, GST timing (GAP-41/42) | M1 | Business |
| Legal sign-off on DPDP consent, minors, erasure, wallet credit (GAP-34/36/43) | M1 | Business |
| ZKTeco/eSSL test hardware (2 face terminals, 1 turnstile relay) | M1 | Business |
| Local pool regulation values (Q21) | M3 | Pilot tenant |
| Licence price book (LQ-1) and billing tool (LQ-7) | M2 | Product owner |

## 9. Risks

| ID | Risk | Likelihood | Impact | Mitigation | Owner |
|---|---|---|---|---|---|
| RISK-01 | Scope breadth across four lines delays the MVP | High | High | Strict cut line (§8.2); sell Gym at M2 before Arena | PM |
| RISK-02 | ZKTeco/eSSL protocol differences across firmware break integration | High | High | Simulator first; firmware matrix; early hardware spike in EPIC-06; edge gateway isolates vendor quirks | Architect |
| RISK-03 | Offline sync creates duplicate vouchers or missed leave cancellations | Medium | High | Idempotent event IDs; property-based and concurrency tests; reconciliation into dues (FR-138) | Architect / QA |
| RISK-04 | Leave/extension date arithmetic disputes | Medium | Medium | Decisions D-05–D-09 signed off; published examples; ledger transparency in PWA | PM |
| RISK-05 | Licensing leaks features or blocks paid members | Medium | High | Three-gate check in every story's DoD; never-block rules (FR-008); cross-licence tests | PM / QA |
| RISK-06 | Cross-tenant data leak (DB, cache, reports) | Low | Critical | RLS + API scoping; tenant-keyed caches; automated cross-tenant tests (NFR-023) | Architect |
| RISK-07 | DPDP non-compliance (biometrics, minors, erasure) | Medium | High | Legal review before M1; consent ledger; deletion propagation tests | PM / Legal |
| RISK-08 | Payment aggregator / merchant-of-record exposure | Medium | High | D-19: tenant merchant accounts or gateway Route only | PM / Legal |
| RISK-09 | Messaging costs grow faster than licence revenue | Medium | Medium | Usage metering and pass-through (FR-269, NFR-081); WhatsApp-first OTP cost check | PM |
| RISK-10 | Pool or thermal safety incident blamed on software | Low | High | Mandatory Owner-confirmed safety values; lifeguard gate; never-block safety functions; incident logs | PM |
| RISK-11 | Framework churn (Keycloak quarterly, Next.js monthly security releases, Boot 4.2 support end Dec 2027) | High | Medium | Renovate; quarterly upgrade budget; pins in technical research | Architect |
| RISK-12 | Next.js multi-zones cross-zone auth not officially documented | Medium | Medium | Architecture spike in EPIC-00; BFF decision ADR | Architect |
| RISK-13 | Hard navigation between zones slows the front desk | Medium | Medium | UX: keep high-frequency desk tasks within one zone | UX |
| RISK-14 | Owner sign-off on open questions comes late and causes rework | High | Medium | Defaults as configuration, not code (NFR-072) | PM |
| RISK-15 | Pricing / licence model rejected by the market | Medium | High | Validate LQ-1 with 5–8 prospects before M2 | Product owner |

## 10. Success metrics and analytics

### 10.1 Success metrics

Defined in [project-brief.md §5](project-brief.md): SM-01 to SM-12 (outcomes), SM-20 to SM-27 (operational) and SM-30 to SM-35 (platform business). Release targets:

| Metric | M2 pilot target | M3 GA + 3 months target |
|---|---|---|
| SM-01 Digital entry coverage | 100% at pilot locations | 100% |
| SM-02 Manual check-in rate | < 5% | < 3% |
| SM-20 Gate decision p95 | < 1 s on-device | < 1 s |
| SM-21 Front-desk sale + registration | < 4 min | < 3 min |
| SM-24 Offline sync duplicates | 0 | 0 |
| SM-04 Goodwill above limit without approval | 0 | 0 |
| SM-30 Licensed locations | 2 pilot tenants | ASSUMPTION: 20 locations |
| SM-33 Trial-to-paid | – | ASSUMPTION: ≥ 30% |

### 10.2 Analytics events to instrument

Events are emitted from domain events (backend, source of truth) or UI (frontend, for funnel/UX). **No PII in event properties.** Use pseudonymous IDs; every event carries `tenant_id`, `location_id`, `occurred_at` (UTC) and `actor_role`.

| Event | Source | Key properties | Used for |
|---|---|---|---|
| `licence.changed` | Backend | line/add-on, tier, from_state, to_state | SM-30–35 |
| `capability.enabled` / `disabled` | Backend | capability | Adoption by location |
| `licence.tier_threshold_reached` | Backend | metric, percent | Upsell (FR-010) |
| `customer.registered` | Backend | role (member/guest/payg), channel (desk/online), minor flag | Funnel |
| `frontdesk.sale_completed` | UI | duration_ms, steps, payment_mode | SM-21 |
| `subscription.sold` / `renewed` / `upgraded` | Backend | plan_type, category, price_band, discount_flag, channel | SM-05, revenue |
| `subscription.expired` / `cancelled` | Backend | plan_type, reason | Churn |
| `gate.decision` | Backend / edge | zone, method, result, reason_code, latency_ms, online/offline | SM-02, SM-03, SM-20 |
| `checkin.manual` | Backend | reason_code, staff_role | SM-02 |
| `biometric.match_failed` / `spoof_detected` | Edge | method, device_model | SM-25 |
| `device.offline` / `device.synced` | Edge | duration_min, events_replayed, duplicates_dropped | SM-24 |
| `leave.requested` / `confirmed` / `cancelled` / `completed` | Backend | channel, days, cancel_type, extension_days, capped | G-3 |
| `extension.granted` | Backend | type, days, within_limit, approver_role | SM-04 |
| `voucher.consumed` / `voucher.lapsed` | Backend | plan, offline_flag | Day-wallet |
| `otp.sent` / `verified` / `failed` / `locked` | Backend | purpose, channel | Security, cost |
| `payment.succeeded` / `failed` / `refunded` | Backend | mode, gateway, amount_band | SM-07 |
| `invoice.issued` / `credit_note.issued` | Backend | tax_type | Finance |
| `reminder.sent` / `renewal.after_reminder` | Backend | offset, channel | US-06 effectiveness |
| `thermal.booked` / `session.overtime` / `log.missed` | Backend | facility_type | SM-09 |
| `arena.hold_created` / `hold_expired` / `booking_confirmed` / `booking_cancelled` / `no_show` | Backend | sport, customer_type, time_band, channel, lead_time_h | SM-10, SM-12 |
| `pool.entry_blocked_lifeguard` / `water_out_of_range` | Backend | pool_id | Safety |
| `message.sent` / `delivered` / `failed` | Backend | channel, category | Cost, NFR-081 |
| `pwa.installed` / `pwa.screen_view` | UI | screen | Adoption |

## 11. Traceability summary

| BRD section | FR ranges |
|---|---|
| 2 Roles, RBAC | FR-040–049, §7 |
| 3 Configuration | FR-020–030, §6 |
| 4 Member | FR-060–074 |
| 5 Access, devices, staff attendance | FR-170–187, FR-200–213, FR-420–425 |
| 6 Plans and subscriptions | FR-090–110, FR-120–141 |
| 7 Leave | FR-150–166 |
| 8 Extensions | FR-126–131 |
| 9 Spa | FR-370–388, FR-108–109, FR-235 |
| 10 Thermal | FR-280–291 |
| 11 Arena, pool, academies | FR-300–358, FR-102–107 |
| 12 Billing, notifications | FR-220–238, FR-260–271 |
| 13 CRM, member app | FR-400–409, FR-470–481 |
| 14 Reports | FR-435–456 |
| 15 User stories US-01 – US-14 | US-01 → FR-061, FR-205; US-02 → FR-151–154; US-03 → FR-159, FR-161; US-04 → FR-128; US-05 → FR-136–138; US-06 → FR-264; US-07 → FR-206; US-08 → FR-371, FR-373, FR-378; US-09 → FR-282–285; US-10 → FR-287; US-11 → FR-312, FR-234; US-12 → FR-310; US-13 → FR-300, FR-302; US-14 → FR-342–343 |
| 16 NFRs | NFR-001–081 |
| 17.2 Open questions | §2.1 D-23, requirements-gaps §3 |
| PO-DIR-01 Packaging | FR-001–019, FR-096, FR-481, NFR-064, NFR-080 |

The full matrix (BRD → FR → STORY → test) will be produced by the PO in Phase 4.

## 12. Open items for sign-off

1. All decisions in §2.1 (D-01 – D-23) and §2.2 (P-01 – P-09).
2. Licence price book and tier bands (LQ-1).
3. Retention periods for health data and financial records (NFR-032), with legal and CA.
4. Release-plan team size assumption (§8.3).
5. Success-metric targets marked ASSUMPTION (§10.1).

---
*Change log:* v0.1 (30 Nov 2026) – first draft by the PM agent from the Phase 1 outputs.
