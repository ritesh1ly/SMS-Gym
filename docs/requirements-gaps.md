# Requirements Gaps, Conflicts and Open Questions

| Item | Detail |
|---|---|
| Document | Requirements gap analysis (BMAD Phase 1 – Analysis) |
| Date | 30 Nov 2026 · Status: Draft – needs Owner / PM sign-off |
| Source | [docs/brd.md](brd.md) BRD v3.0; build prompt [docs/bmad-build-prompt.md](bmad-build-prompt.md); external facts from [research/technical-research.md](research/technical-research.md) |

## How to read this

- **Type:** `Conflict` – two sources disagree · `Gap` – the rule is missing · `Ambiguity` – the rule can be read more than one way · `External` – an outside fact (law, vendor) changes a requirement.
- **Severity:** **H** – wrong answer breaks money, access, compliance or data · **M** – rework of a feature · **L** – cosmetic or easily configurable.
- **Decide by:** **PRD** – must be settled before `docs/prd.md` is frozen · **Arch** – before architecture · **Story** – before stories of that epic are marked Ready · **Onboard** – per-tenant data captured during onboarding.
- **Proposed resolution** is the analyst's recommended default, always marked **ASSUMPTION:** until signed off. Where the BRD offers a 17.2 default, that default is used.

## 1. Summary

- **68 gaps / conflicts / ambiguities** found (§2), of which **25 are severity H**. GAP-63 to GAP-68 come from the product owner's packaging and licensing direction (§2.8).
- **21 open questions** from BRD 17.2, with assumed defaults and risk if wrong (§3).
- **8 deltas** between the build prompt and the BRD (§4).
- **Decisions needed before the PRD** (top 10):
  1. GAP-01 Phase cut line (BRD 1.3 vs 17.3).
  2. GAP-07 Hard cap counted in **days** or **months**.
  3. GAP-06 / GAP-08 Date arithmetic for durations and days absent.
  4. GAP-41 GST rate and SAC set-up after the September 2025 change (5%, no ITC, for gyms/spas).
  5. GAP-44 Who is merchant of record (payment aggregator risk).
  6. GAP-31 Biometric-only entry vs the right to decline biometrics.
  7. GAP-36 DPDP erasure vs the 7-year immutable audit.
  8. GAP-40 Card-on-file / no-show fee feasibility under RBI rules.
  9. GAP-03 Pool booking in MVP without pool safety controls.
  10. GAP-37 MFA: optional or mandatory.
  11. GAP-63 / LQ-1 Licence metric and packaging (Gym / Spa / Arena lines, add-ons, per-location licences).

## 2. Gaps, conflicts and ambiguities

### 2.1 Scope and phasing

| ID | Type | Sev | BRD refs | Finding | Proposed resolution | Decide by |
|---|---|---|---|---|---|---|
| GAP-01 | Conflict | H | 1.3, 17.3, US-08, US-11 | 1.3 lists spa, CRM, split payment, academies, events and tournaments as "Phase 1". 17.3 puts spa, CRM, split payment and academies in 1.5, and tournaments in 2. Key user stories US-08 (couples massage) and US-11 (split payment) are therefore not MVP. | ASSUMPTION: 17.3 is authoritative. 1.3 is read as "in programme scope". US-08 and US-11 move to Phase 1.5 acceptance. | PRD |
| GAP-02 | Conflict | M | 12.1, 17.3; build prompt EPIC-09 | The build prompt puts expense entry in MVP (EPIC-09). BRD 17.3 says "profitability with expenses" is 1.5. | ASSUMPTION: basic expense entry in MVP (cheap, and it starts data collection early); P&L report in 1.5. | PRD |
| GAP-03 | Gap | H | 11.5, 11.8, 17.3, Q21 | MVP includes "court / **pool** booking", but lifeguard roster gating and water-quality logs (11.5) are not phased. Opening pool bookings without safety controls is a liability. | ASSUMPTION: pool booking in MVP must include the minimum lifeguard gate and the water-quality log (US-14). Lessons and academies stay in 1.5. | PRD |
| GAP-04 | Conflict | L | Cover sheet, 1.1 | The cover sheet says the target market is "gyms / fitness studios", but the scope covers spa, thermal and arena. | ASSUMPTION: the target market is gym, spa, thermal and sports venues. Update the BRD cover sheet. | PRD |
| GAP-05 | Conflict | M | 5.4, 17.3; build prompt Part A | The build prompt asks for adapters for ZKTeco/eSSL, Suprema and Hikvision. The BRD says one brand in MVP and a second in 1.5, and also names Matrix COSEC (an Indian brand) that the build prompt omits. Hikvision faces sales restrictions in India (research §A3). | ASSUMPTION: MVP = ZKTeco/eSSL adapter + simulator. 1.5 = Suprema **or** Matrix COSEC (decide by customer demand). Hikvision optional / on request only. | PRD |

### 2.2 Subscriptions, leave and extensions

| ID | Type | Sev | BRD refs | Finding | Proposed resolution | Decide by |
|---|---|---|---|---|---|---|
| GAP-06 | Ambiguity | H | 6.2 | The duration rule is not consistent. "15 Jan → 14 Apr" implies end = start + N months − 1 day. But "31 Jan monthly → 28/29 Feb" breaks that formula: start + 1 month clamps to 28 Feb, and −1 day gives 27 Feb. | ASSUMPTION: end = (start + N months, clamped to month end) − 1 day, **except** when start is the last day of its month, then end = last day of the target month. Publish a test table (start dates 28/29/30/31, leap years). | PRD |
| GAP-07 | Conflict | H | 3.1, 6.2, 8.2, 8.4 | The hard cap is defined two ways. In **days** it is "Yearly 90 d, Half-yearly 45 d, Quarterly 21 d". In **months** it is "12 + 3 = 15 months", "start + 15 months − 1 day". These differ: 1 Jan 2026 + 90 d = 31 Mar 2027 (matches), but 1 Oct 2026 + 15 M − 1 d = 31 Dec 2027 = 92 days after the end date. | ASSUMPTION: the cap is configured as **days** (simpler, uniform). Hard cap = base end date + max extension days. Confirm with the Owner, because the 8.4 example only works in non-leap January cases. | PRD |
| GAP-08 | Ambiguity | H | 8.2, 8.4, 16 | It is unclear whether "days between leave start and the earlier of (…)" counts both ends. 8.4 counts inclusively (1–20 Mar = 20 days). It is also unclear which day counts as the "cancellation date" when cancellation is by OTP at 23:50 branch time, and whether a Scheduled leave cancelled on its start day has any days. | ASSUMPTION: inclusive counting in **branch local dates**. Days absent = (last absent date − leave start) + 1. The cancellation/entry day itself is **not** absent. A Scheduled leave cancelled before or on its start date = 0 days. | PRD |
| GAP-09 | Gap | M | 3.1 note, 17 | 3.1 says shorter leave "is not allowed (or allowed without extension – see 17)", but 17.2 has no such question. | ASSUMPTION: leave shorter than the minimum is **not allowed** (BRD 7.2, US-02). A tenant flag "allow short leave without extension" is a Phase 1.5 option. | PRD |
| GAP-10 | Gap | H | 7.2, 8.2 | Rules are missing for: a leave that runs past the current end date; a leave when the remaining cap capacity is smaller than the leave length; the plan expiring during an Active leave. | ASSUMPTION: the leave end must be ≤ the current end date. If the extension would exceed the cap, allow the leave but credit only up to the cap, and show this before OTP (8.2). An Active leave pauses expiry: expiry is evaluated against the ledger-derived end date. | Story |
| GAP-11 | Ambiguity | M | 3.1 | It is unclear whether cancelled or expired (Pending OTP) leaves count toward "max leave requests per subscription = 2". | ASSUMPTION: only leaves that reached Scheduled count. Cancelled-by-member before start does **not** count. Cancelled-by-entry **does** count. | Story |
| GAP-12 | Gap | L | 7.2 | "Medical leave may have a longer maximum" has no parameter, and the document rules are not defined. | ASSUMPTION: add parameters `leave.medical.maxDays` (default = standard max) and `leave.medical.documentRequired` (default false). | PRD |
| GAP-13 | Gap | H | 6.1, 8.2 | Stacking + extensions: when a leave or goodwill extends the current subscription, it is not stated whether a queued (stacked) renewal shifts its start date. | ASSUMPTION: yes. The queued subscription start = current derived end + 1 day, recomputed on every ledger change. The queued plan's own cap is computed from its actual start. | Story |
| GAP-14 | Gap | M | 6.1, 8 | Upgrades are pro-rata, but nothing says what happens to leave extensions, goodwill and an Active/Scheduled leave on upgrade. | ASSUMPTION: unused days are valued on the **derived** end date (including extensions) at the old price per day. A Scheduled leave must be cancelled before an upgrade. The new plan starts with an empty ledger. | Story |
| GAP-15 | Gap | H | 7.2, 10.2, 11.8, 6.4, 6.6 | Zone behaviour is defined for arena/pool only. For **thermal** (sauna) and **spa** zones the BRD does not say: (a) whether entry cancels gym leave; (b) whether entry consumes a day-pack visit or day-wallet voucher. | ASSUMPTION: only **gym-floor** entry cancels leave or consumes visits/vouchers. Sauna/spa entries are governed by their own entitlements. Make the zone set configurable per tenant. | PRD |
| GAP-16 | Gap | M | 7.5, 7.7 | Family leave at the gate: a dependant scans during Active family leave, but the cancellation OTP goes to the **primary** member, who may not be present. | ASSUMPTION: the OTP goes to the primary member (BRD 7.7); the front desk can resend it. If the primary member is unreachable, the dependant is denied. Option: tenant flag to allow an adult dependant's own OTP (Phase 1.5). | Story |
| GAP-17 | Gap | M | 8.1, 17.1 | Compensation extension is not defined for: the hard cap, day-wallet/day-pack outer validity, family plans, and subscriptions on leave during the closure. | ASSUMPTION: compensation is **outside** the cap (the gym's fault, not the member's). It extends outer validity for day-wallet and day-pack. It applies once per family plan. Overlap with leave days is not double-counted. | Story |
| GAP-18 | Gap | M | 2.2, 8.3 | Segregation of duties is unclear: who approves an **Owner's** above-cap goodwill? Is the Manager's 15-day limit per grant or cumulative per subscription? | ASSUMPTION: the Owner self-approves with a mandatory reason, an audit entry and an alert in the weekly summary. The Manager limit is **cumulative per subscription term**. | PRD |
| GAP-19 | Gap | M | 6.6 | Day-wallet gaps: (a) the "Family Wallet plan" is mentioned but not defined; (b) does a top-up reset outer validity?; (c) offline entry with 0 vouchers; (d) "any allowed branch" in different time zones; (e) rounding if the debit is ₹49.32. | ASSUMPTION: (a) Family Wallet → Phase 2, out of MVP; (b) a top-up gets its own outer validity, and the oldest vouchers are used first (FIFO); (c) the whitelist carries the balance, the device denies at 0, and the server reconciles; a negative balance becomes dues; (d) use the time zone of the branch where the entry happened; (e) avoid it: Q1 default keeps ₹50 × 360. | Story |
| GAP-20 | Ambiguity | M | 3.1 | Grace period: "Entry allowed with warning during grace; dues created". It is not stated what amount the dues are, or whether grace days are deducted from the next renewal. | ASSUMPTION: grace days are **not** charged separately. On renewal, the new term starts the day after the old end date (grace days are consumed from the new term). | Story |
| GAP-21 | Gap | M | 6.1, 6.7 | "One active subscription per member per plan category" – plan category is never defined, and bundles cross categories. | ASSUMPTION: categories = Gym, Thermal, Spa, Sports (per sport), Bundle. A bundle occupies every category it includes. | PRD |
| GAP-22 | Conflict | M | 6.7, 11.3, US-12 | Sports free hours are "per month" (6.7) but "2 h/week" in the 11.3 rate card and US-12. | ASSUMPTION: the entitlement period is configurable (week / month); the default follows the 11.3 example (week). Unused hours do not roll over unless configured. | PRD |

### 2.3 Access control, devices and biometrics

| ID | Type | Sev | BRD refs | Finding | Proposed resolution | Decide by |
|---|---|---|---|---|---|---|
| GAP-26 | Conflict | L | 5.2, 6.1 | Status names differ: the gate uses "Not started" / "In grace"; subscriptions use "Scheduled" / "Grace". | ASSUMPTION: use "Scheduled" and "Grace" everywhere (see glossary §10). | PRD |
| GAP-27 | Gap | M | 5.2, 6.1 | "Suspended" subscription status: the trigger, actor, effect on end date and exit path are not defined. | ASSUMPTION: Manager/Owner suspends with a reason (e.g. failed payment, misconduct). Entry is denied; the end date does **not** move; reactivation is audited. | Story |
| GAP-28 | Gap | L | 3.1, 5.3 #11 | Auto check-out "at branch closing time" does not work for 24×7 branches or hours that cross midnight. | ASSUMPTION: 24×7 branches use a configurable max visit length (default 4 h) for auto check-out. | Story |
| GAP-29 | Gap | H | 5.3 #7, 7.5, US-07 | The offline behaviour is incomplete: (a) leave cancellation by OTP needs the server; (b) members registered or renewed while offline are not on the whitelist; (c) blacklist and expiry propagation delay; (d) device template capacity (e.g. about 10k faces on ZKTeco V5L) vs branch member count. | ASSUMPTION: (a) offline → deny on leave, and manual check-in with reason "device offline – leave" is reviewed later; (b) front-desk manual check-in; (c) the whitelist carries validity dates, so expiry is enforced offline; (d) the architect must size this per device model. | Arch |
| GAP-30 | Conflict | H | 2.2, 5.3 #17/#18, 5.4, 4.2 | Templates are "never exportable", yet they must be **synced to devices** of allowed branches (5.3 #17). On-device matching is recommended (5.4), but 1:N de-duplication at enrolment needs a central gallery. Vendor template formats are proprietary and not portable across brands. | ASSUMPTION: "not exportable" means no user or API export. System-internal, encrypted, device-bound distribution is allowed. De-dup runs per brand on the edge or vendor server. A multi-brand tenant needs re-enrolment per brand. The architect records this in an ADR. | Arch |
| GAP-31 | Conflict | H | 5.3 #6, 5.3 #15, 16 | "Biometric-only entry for plan holders" (anti-sharing) conflicts with the member's right to decline biometrics and use a card/QR (5.3 #15). Under DPDP, consent must be freely given. | ASSUMPTION: biometrics are the **default**, never mandatory. Card/QR entries are photo-captured (5.3 #6) and the dynamic QR is device-bound. Decliners are reported for fraud review. | PRD |
| GAP-32 | Conflict | H | 4.1, 4.2 | KYC allows an "optional document image", which for Aadhaar shows the full number. This conflicts with "never store the full Aadhaar". | ASSUMPTION: no Aadhaar image upload. Accept masked Aadhaar or DigiLocker-verified documents only. Other IDs' images are encrypted, with retention-limited storage. | PRD |
| GAP-33 | Gap | M | 16, 3.1 | The biometric retention period ("delete 90 days after last subscription ends") is not in the configuration catalogue, and deletion must also reach devices and edge whitelists. | ASSUMPTION: add `biometric.retentionDaysAfterLastSubscription` = 90. Deletion is propagated to all devices, with confirmation tracked. | PRD |

### 2.4 Privacy, security and RBAC

| ID | Type | Sev | BRD refs | Finding | Proposed resolution | Decide by |
|---|---|---|---|---|---|---|
| GAP-34 | External | H | 4.1, 11.3, 11.6, 13 | DPDP treats every under-18 as a child: it requires verifiable parental consent and bans tracking and targeted advertising directed at children. The BRD has guardian OTP but no guardian–child account link (needed for coaching "O own/child" access), and it sends birthday/marketing messages with no age check. | ASSUMPTION: add a guardian–child relationship. Block marketing and at-risk campaigns for under-18s. Guardian OTP counts as verifiable consent, subject to legal confirmation. | PRD |
| GAP-35 | Gap | M | 4.1, 9.3, 10.3 | Health data (PAR-Q, intake forms, safety declaration, SOAP notes) has no access, retention or encryption rules beyond the role matrix. | ASSUMPTION: field-level encryption. Access by permission only. Retention = membership + 3 years (legal to confirm). | PRD |
| GAP-36 | Conflict | H | 2.2, 4.2, 16 | DPDP erasure ("request deletion") conflicts with a 7-year **immutable** audit log and financial records that contain PII. | ASSUMPTION: audit entries reference a member **pseudonym ID**. PII lives in the member module and is erased or anonymised on request. Financial records keep only legally required fields (name and GSTIN on B2B invoices). | Arch |
| GAP-37 | Conflict | M | 2.2, 16; build prompt Part E | MFA is "optional 2FA for Owner/Manager" (2.2) vs "2FA for admins" (16) vs mandatory MFA for owner/manager/admin (build prompt). | ASSUMPTION: **mandatory** MFA for Owner, Manager, Accountant and Platform Admin; optional for other staff. | PRD |
| GAP-38 | Gap | M | 2.3 | The permission matrix omits the Accountant, Platform Admin, Spa/Arena Manager (on gym capabilities) and Groundsman rows. The "L" limits for Reception discounts, Manager refunds and Arena/Reception price overrides have no values. | ASSUMPTION: the PM derives full atomic permissions (Phase 2 prompt). Default limits: Reception discount ≤ 10%; Manager discount ≤ 25%; Manager refund ≤ ₹5,000; price override ≤ 20% – all configurable. | PRD |
| GAP-39 | Gap | L | 2.2 | Session timeout and support-access duration have no defaults. | ASSUMPTION: staff idle timeout 30 min (front desk 8 h shift session with re-auth for sensitive actions); support access ≤ 24 h. | PRD |

### 2.5 Billing, payments and tax

| ID | Type | Sev | BRD refs | Finding | Proposed resolution | Decide by |
|---|---|---|---|---|---|---|
| GAP-40 | External | H | 3.1, 9.2, Q15 | Q15 assumes "members: card on file". RBI forbids merchants storing cards; charging a stored card later needs a tokenised e-mandate (₹15,000 no-AFA cap, 24 h pre-debit notice). Charging an ad-hoc no-show fee to a stored card without a mandate needs fresh authentication. | ASSUMPTION: replace "card on file" with (a) a deposit at booking or (b) the no-show fee added to **dues** and collected at the next visit; an e-mandate is optional. | PRD |
| GAP-41 | External | H | 12.1 | The BRD has no GST rate or SAC. Since 22 Sep 2025, SAC 999723 (gyms, fitness centres, spas, salons) is **5% without ITC** (was 18%). Arena/turf hire and sauna-only services may fall under other SACs and rates. Multi-state tenants have one GSTIN per state, so they need an invoice series per GSTIN per FY. | ASSUMPTION: tax is configured per SAC per tenant (rate, ITC flag), not hard-coded. Invoice series per GSTIN per FY. A tax advisor must confirm SACs for arena, sauna, retail and rentals. | PRD |
| GAP-42 | Gap | H | 6.6, 6.7, 14.2 | GST timing for advance payments (day-wallet, packages, hour packs, gift cards) is not stated. Revenue recognition (accounting, deferred) and the GST time of supply are different things. Since 2025, vouchers are taxed at redemption. | ASSUMPTION: GST is invoiced at payment for subscriptions and wallet sales (time of supply = advance received). Gift cards are taxed at redemption. A tax advisor confirms. | PRD |
| GAP-43 | Gap | M | 3.1, 11.4 | "Wallet credit" (refunds, weather closures) has no expiry, no cash-out rule and no ownership of balance across branches. A redeemable stored value may fall under RBI rules for prepaid payment instruments. | ASSUMPTION: closed-system credit usable only at the same tenant, non-cash-out, expiry 12 months. Legal confirms the PPI exemption. | PRD |
| GAP-44 | External | H | 12.1 | Merchant of record is undefined. If the platform collects money and pays out to gyms, it risks needing RBI Payment Aggregator authorisation (PA Directions 2025). | ASSUMPTION: each tenant is the merchant on its **own** gateway account, or the platform uses the gateway's split/Route product so the licensed PA holds the funds. The platform never holds tenant funds. | PRD |
| GAP-45 | Gap | M | 12.1 | UPI AutoPay for monthly plans: the auto-renewal flow is not defined (create a renewal subscription before the debit? what on failure?). NPCI rules: 24 h pre-debit notice, execution only outside peak hours (10:00–13:00, 17:00–21:30), 1 attempt + 3 retries. | ASSUMPTION: create the renewal as Pending payment at T-2 days; pre-debit notice at T-1; debit at an off-peak time; on final failure → dues + reminder, and the subscription goes to Grace or Expired per policy. | Story |
| GAP-24 | Conflict | M | 11.2, 11.4, US-11, 3.1 | The unpaid hold expires in 10 min (11.2) but the split-payment hold lasts 2 h (11.4). On non-payment, 11.4 says "organiser pays the rest or released" while US-11 says "paid shares refunded". The invoice recipient for split shares is unclear. | ASSUMPTION: the 10-min hold applies until the organiser starts a split; the split then converts the hold to a 2 h split hold. On expiry, paid shares are refunded to source. One invoice per payer for their share. | Story |
| GAP-60 | Gap | L | 11.4 | Equipment rental deposits (refundable) and damage charges are not covered for accounting and GST. | ASSUMPTION: a deposit is a liability, not revenue; GST applies only to the damage charge. | Story |

### 2.6 Arena, spa, thermal and CRM

| ID | Type | Sev | BRD refs | Finding | Proposed resolution | Decide by |
|---|---|---|---|---|---|---|
| GAP-23 | Ambiguity | M | 11.3 | The pricing formula is multiplicative ("base × customer type × time band × season"), but the illustrative rate card is an absolute price matrix. GST-inclusive vs exclusive display is not stated. | ASSUMPTION: rate card = absolute price per (unit or unit group × customer type × time band × season). Multipliers are optional for generation only. B2C prices are shown GST-inclusive with a breakdown. | PRD |
| GAP-25 | Ambiguity | M | 3.1, 11.2 | Booking limits (2/day, 6/week, 1 prime-time/day) – it is not stated whether they apply to the organiser only, every player, or members and PAYG alike, or whether corporate/academy accounts are exempt. | ASSUMPTION: limits apply to the **organiser**, per sport. Block bookings by staff are exempt. | Story |
| GAP-53 | Gap | L | 9.2 | Spa itineraries include sauna time (thermal capacity) – cross-module booking of a thermal seat plus spa resources is undefined. | ASSUMPTION: Phase 1.5. The itinerary reserves a thermal seat through the thermal module's API. | Story |
| GAP-54 | Conflict | L | 9.2, 11.2 | Waitlist winner: "first to confirm" (spa) vs "first to pay" (arena). | ASSUMPTION: keep both, per module (spa may not need payment). Configurable. | Story |
| GAP-56 | Gap | L | 13.1 | Trial passes with biometric access: storing biometrics for a 1–3 day trial is disproportionate under DPDP. | ASSUMPTION: trials use QR only, no biometric enrolment. | Story |
| GAP-59 | Gap | L | 11.3, 3.1 | The source for the public-holiday time band is not specified (holidays vary by state). | ASSUMPTION: a per-branch holiday calendar, seeded from the national list, edited by the Manager. | Onboard |
| GAP-61 | Gap | L | 11.2, 17.3 | Floodlight control "only for paid bookings" is optional in 11.2, but IoT is Phase 2. | ASSUMPTION: Phase 2; the MVP only computes the lighting surcharge. | PRD |

### 2.7 Data model, notifications, NFRs and configuration

| ID | Type | Sev | BRD refs | Finding | Proposed resolution | Decide by |
|---|---|---|---|---|---|---|
| GAP-46 | External | M | 12.2, 16 | "Data stored in India" vs WhatsApp Cloud API (hosted by Meta) and e-mail/SMS providers, which process message content (name, dates, OTP) outside our control. WhatsApp pricing changed again (utility messages inside the service window billable from 1 Oct 2026; INR billing migration by 31 Dec 2026). | ASSUMPTION: residency applies to our stores. Processors are listed in the privacy notice, with minimal PII in templates. WhatsApp costs are tracked per tenant and passed through. | PRD |
| GAP-47 | Gap | M | 10.2, 12.2, 13.2 | Many alerts rely on **push** (sauna timer, waitlist), but the member app is a PWA. iOS web push works only for an installed PWA (iOS 16.4+). | ASSUMPTION: push is best-effort, with a WhatsApp/SMS fallback for critical alerts. The sauna timer also shows on the facility display / attendant tablet. | PRD |
| GAP-48 | Gap | H | 1.5, 11.3, 13.1 | "Member" = subscription holder, but PAYG players, guests, leads and corporate contacts also need identity, consent, invoices and bookings. No customer model is defined. | ASSUMPTION: introduce **Customer** (person) as the root identity, with roles Member / Guest / PAYG / Lead. A Corporate Account is a separate organisation entity (see glossary). | PRD |
| GAP-49 | Gap | M | 11.3, 11.6 | Corporate / academy / school accounts have contract rates, credit terms and monthly invoices, but no registration data (GSTIN, billing contact, credit limit) is defined. B2B invoices may need e-invoicing (IRN) when the tenant's turnover exceeds ₹5 crore. | ASSUMPTION: an account entity with GSTIN, credit limit and terms. IRN integration is Phase 1.5 per tenant flag. | PRD |
| GAP-50 | Ambiguity | M | 14.1, 16 | "Real-time" dashboard has no freshness target; "< 3 s for 50,000 members" does not say per branch or per tenant. | ASSUMPTION: dashboard data ≤ 60 s stale; < 3 s at tenant level for 50k members. | PRD |
| GAP-51 | Gap | M | 16 | Peak load is unspecified: 5,000 check-ins/branch/day, but the peak per minute, number of branches online at once and the arena slot-release burst size are unknown. | ASSUMPTION: peak = 15% of daily check-ins in the busiest 30 min (≈ 25/min/branch); slot-release burst = 500 concurrent users per tenant. To be validated with pilot data. | PRD |
| GAP-52 | Gap | M | 3.1, 5–13 | The configuration catalogue (3.1) misses parameters defined elsewhere: QR rotation 30 s; re-enrolment after 5 failures in 7 days; clock-drift 60 s; shift tolerance 10 min; walk-in hold-back 30%; sauna slots/member/day 2; low-balance alerts 30/15/5; intake refresh 12 months; no-show block 3 in 30 days → 14 days; child age for pool 12; unpaid hold 10 min; check-in window 15 min; minimum joining age 14; family replacement once per term; credit rollover. | ASSUMPTION: the PM adds all of these to the PRD configuration catalogue with level and validation. | PRD |
| GAP-55 | Gap | L | 5.2, 5.5 | The gate checks staff "active employment and shift", but it is not stated whether staff are denied outside their shift. | ASSUMPTION: allow, and flag as off-shift attendance. | Story |
| GAP-57 | Gap | L | 4.1, 4.2 | The member "Archived" state has no trigger (time after expiry?). | ASSUMPTION: archive 24 months after the last subscription ends; biometrics are deleted earlier per GAP-33. | Story |
| GAP-58 | Gap | M | Build prompt Part A; BRD 1 | The build prompt says "usable worldwide", but the BRD only specifies India (GST, DLT, UPI, INR, Hindi). Non-Indian tax, messaging and payment rules are absent. | ASSUMPTION: worldwide = architecture-ready only (currency, tax and provider as pluggable configuration). India is the only launch market. No non-India features in MVP. | PRD |
| GAP-62 | Gap | M | 3.1 | OTP lockout after 3 wrong attempts: lock duration and scope (request vs mobile) are not defined. The build prompt's STORY-08.1 uses 15 min, which is not in the BRD. | ASSUMPTION: lock that OTP purpose for that mobile for 15 min; audit event. Added as a configuration parameter. | PRD |

> Note: IDs GAP-23/24/25 sit in the sections where they belong by topic; numbering is stable for cross-reference, not order.

### 2.8 Platform packaging and licensing (product owner direction PO-DIR-01, 30 Nov 2026)

The BRD has no commercial packaging. The product owner directed that Gym, Spa and Sports Arena are sold separately, configured per location and licensed accordingly. The full analysis, including open questions LQ-1 to LQ-11, is in [product-packaging-and-licensing.md](product-packaging-and-licensing.md).

| ID | Type | Sev | Refs | Finding | Proposed resolution | Decide by |
|---|---|---|---|---|---|---|
| GAP-63 | Gap | H | PO-DIR-01; BRD 3 | The BRD defines no platform packaging, licences, licence states or enforcement. Every module assumes all features are on. | Add BRD v3.1 section; new EPIC-20 (MVP, foundation); three-gate rule in every story's DoD | PRD |
| GAP-64 | Gap | H | PO-DIR-01; BRD 3, 10.1, 11.1 | BRD 3 has no **facility** configuration level for gym floor, spa rooms or sauna. Facilities exist only for thermal (10.1) and arena (11.1). | Add a Facility level under Location for all lines | PRD |
| GAP-65 | Conflict | M | BRD 6.7; PO-DIR-01 | BRD bundles ("Gym + Sauna", "Wellness Gold") assume every line exists at every branch. | Bundles are only sellable where all included lines are licensed (LIC-06) | PRD |
| GAP-66 | Gap | M | BRD Q11, 5.3 #17; PO-DIR-01 | Multi-branch plans across locations with different licences are undefined. | Valid only at locations licensed for every line used (LIC-07) | PRD |
| GAP-67 | Gap | H | PO-DIR-01; BRD 5.3 #8, 11.5 | Licence enforcement could block paid members or safety functions. | Principles LIC-P1–P4 (never block paid entry or safety; never silently delete) | PRD |
| GAP-68 | Gap | M | PO-DIR-01 | Vendor-to-tenant invoicing (GST on our SaaS licence, pro-rata, collections) is not specified. | QUESTION LQ-7: external billing tool for MVP, platform metering only | PRD |

## 3. BRD 17.2 open questions – assumed defaults and risk

**Configurable?** shows whether the default can change later by configuration alone (low cost to reverse) or needs a design or data change.

| # | Question | Assumed default (BRD 17.2) | Configurable? | Risk if the default is wrong | Sev | Decide by |
|---|---|---|---|---|---|---|
| Q1 | Day-wallet: 360 or 365 vouchers? | ₹50/day × 360 vouchers (₹18,000) | Yes (value, debit) | Customer disputes ("I was promised 365 days"); marketing mismatch. Changing after sale needs compensation vouchers for existing wallets. | M | PRD |
| Q2 | Unused day-vouchers lapse? When? | Yes, after 24 months | Yes | Without lapse there is an open-ended deferred-revenue liability. If the lapse is too short, complaints and possible consumer-protection challenge. | M | PRD |
| Q3 | Gate on leave: deny-and-confirm by OTP, or auto-cancel? | Deny and confirm by OTP | Yes (BRD 7.5 alt.) | If owners prefer auto-cancel, the extra step slows the gate at peak. If auto-cancel is chosen wrongly, accidental cancellations cause disputes. Offline handling differs (GAP-29). | M | PRD |
| Q4 | Leave cancelled early but ≥ 14 days: credit actual days? | Credit actual days absent | Yes | If the owner wanted "nothing", the platform gives away days (extension liability). The reverse makes members angry. | M | PRD |
| Q5 | Leave extensions for which plans? | Quarterly and above, plan-specific caps | Yes (plan flag) | Low – plan configuration. | L | PRD |
| Q6 | Goodwill counts toward the hard cap? | Yes, with Owner override | Yes | If No, extension liability is unbounded; abuse through goodwill. Mitigated by the per-employee goodwill report. | L | PRD |
| Q7 | Family max size, relations, replacement? | Max 4; immediate family; one replacement per term | Yes | Larger families or "friends" plans would need different pricing and anti-sharing controls; replacement can become a back-door transfer. | M | PRD |
| Q8 | Grace period after expiry? | 0 days (configurable up to 7) | Yes | Low; GAP-20 must define the dues treatment. | L | PRD |
| Q9 | Biometric hardware brand? | ZKTeco / eSSL face + fingerprint via adapter | Partly (adapter per brand) | **High**: if pilot tenants already own Suprema, Matrix or Hikvision devices, the MVP adapter misses them, and re-enrolment is needed (templates are not portable). | H | PRD (ask pilot tenants now) |
| Q10 | Refund policy per plan? | No refund after 7 days; pro-rata minus admin fee within 7 days | Yes | Consumer-protection exposure if the policy is unclear at sale; must be shown on the invoice and in T&C. Credit note and GST reversal flow needed either way. | M | PRD |
| Q11 | Multi-branch access by default? | Home branch only; "All-access" as a separate plan | Yes | Template sync scope (5.3 #17) and device capacity depend on it; changing later means re-syncing templates. | M | PRD |
| Q12 | Freeze (leave) fee? | ₹0 at launch | Yes | Low – fee product exists; review after 6 months. | L | PRD |
| Q13 | Thermal facilities, capacity, gender policy per branch? | Capture at onboarding | Onboarding data | **Safety**: a wrong safe capacity is a physical-safety risk. Owner sign-off on capacity is mandatory and audited. | H | Onboard |
| Q14 | Sauna included, add-on, or both? | Both: included in premium, add-on for others | Yes (entitlements) | Low – entitlement model supports both. | L | PRD |
| Q15 | Spa deposit / no-show for members vs guests? | Members: card on file, no deposit; guests: 25% deposit | Partly | **High**: card-on-file is not feasible as written under RBI rules (GAP-40). No-show fees may be uncollectable. | H | PRD |
| Q16 | Therapist commission model? | % of service, separate retail % | Yes (rule types in 9.4) | Low; payroll disputes if tiered targets are used but not modelled. | L | Phase 1.5 PRD |
| Q17 | Sports, courts, pools, lanes per branch; divisible / multi-sport? | Capture at onboarding using the 11.1 model | Onboarding data | Medium: an unusual layout (e.g. three-way split hall) may not fit the parent/child model. Validate with 2 pilot venues. | M | Onboard |
| Q18 | Member vs non-member rate cards, peak hours, guest fee? | Use the 11.3 illustrative rate card as a template | Yes | Low – configuration; revenue risk if peak bands are wrong. | L | Onboard |
| Q19 | Arena-zone entry cancels gym leave? | No – only gym-floor entry cancels leave | Yes | Low; requires zone-aware gates (GAP-15). | L | PRD |
| Q20 | Aggregator channels (Playo, Hudle)? | Phase 2 | n/a | Medium: venues that already sell on aggregators will double-book until sync exists; the MVP must support manual "channel blocks". Partner API availability is unconfirmed. | M | PRD |
| Q21 | Lifeguard ratio and water-quality limits? | Confirm with local authority / pool consultant | Yes (per facility) | **High (safety/legal)**: pool bookings must not open without these values. Block pool go-live per facility until set (GAP-03). | H | Onboard (blocking for pool) |

## 4. Build prompt vs BRD deltas

The build prompt (Parts A–I) is the delivery brief. These items differ from, or add to, the BRD. Each needs PM acknowledgement so stories trace correctly.

| ID | Build prompt says | BRD says | Treatment |
|---|---|---|---|
| DELTA-1 | EPIC-09 includes expenses in MVP | Profitability with expenses: Phase 1.5 (17.3) | See GAP-02 |
| DELTA-2 | Adapters: ZKTeco/eSSL, Suprema, Hikvision | One brand MVP; second in 1.5; Matrix COSEC listed | See GAP-05 |
| DELTA-3 | Mandatory MFA for owner/manager/admin | Optional 2FA (2.2) / 2FA for admins (16) | See GAP-37 |
| DELTA-4 | STORY-08.1: OTP lockout 15 min | Lockout duration not defined | See GAP-62 |
| DELTA-5 | "Usable worldwide" | India only | See GAP-58 |
| DELTA-6 | Hash-chained audit, CERT-In 6 h, SBOM, cosign, etc. (Part E) | Security NFRs at a higher level (16) | Accept as engineering NFRs; trace to BRD 16 "Security" |
| DELTA-7 | Owner MFA, ABAC + PostgreSQL RLS | Branch scoping (2.2) | Consistent; implementation detail |
| DELTA-8 | EPIC-14 (pool) in 1.5 | Pool booking in MVP (17.3) | See GAP-03 – pool booking + safety gate in MVP, lessons 1.5 |

## 5. External facts that change requirements (from research)

| Fact (verified 30 Nov 2026 – see technical research) | Affects |
|---|---|
| GST for gyms, fitness centres and spas (SAC 999723) is 5% without ITC from 22 Sep 2025 | GAP-41, invoice templates, pricing examples |
| DPDP Rules 2025 notified 13 Nov 2025; core duties (notice, security, breach, children, retention) commence about 13 May 2027 | Compliance timeline – build in from MVP, no waiver |
| Aadhaar authentication not available to private gyms | GAP-32 – masked ID / DigiLocker only |
| UPI AutoPay: ₹15,000 no-AFA cap, 24 h pre-debit notice, execution only off-peak since 1 Aug 2025 | GAP-45, reminder scheduling |
| RBI card tokenisation – no merchant card storage | GAP-40, Q15 |
| RBI Payment Aggregator Directions 2025 | GAP-44 |
| Hikvision sales restricted in India from Apr 2026 (STQC; reported for CCTV) | GAP-05, Q9 |
| WhatsApp: per-message pricing; utility messages in service window billable from 1 Oct 2026; INR billing migration deadline 31 Dec 2026 | GAP-46, notification cost model |
| TRAI DLT: URL whitelisting (Oct 2024), PE→TM chain binding (Dec 2024), TCCCPR amendments 2025–26 | Notification templates, OTP SMS design |

## 6. Next actions

| # | Action | Owner | By |
|---|---|---|---|
| 1 | Owner sign-off on all **PRD**-tagged items and Q1–Q21 | Product owner / business | Before PM phase |
| 2 | Ask pilot tenants for installed device brands (Q9) and venue layouts (Q17) | Business | Before PRD |
| 3 | Tax advisor review: SACs, rates, GST timing on advances/vouchers/deposits (GAP-41/42/60) | Business | Before billing stories |
| 4 | Legal review: DPDP consent model, minors, erasure vs audit, wallet credit/PPI, merchant of record (GAP-34/36/43/44) | Business | Before architecture |
| 5 | PM adds missing configuration parameters (GAP-52) to the PRD catalogue | PM agent | Phase 2 |
