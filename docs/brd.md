# Gym, Spa, Sauna & Sports Arena Management Software

Business Requirements Document (BRD) – Refined

Version 3.0 (Draft for review – benchmarked against leading global platforms) · 29 November 2026

| **Item** | **Detail** |
|---|---|
| Document type | Business Requirements Document with functional rules, configuration catalogue and acceptance criteria |
| Target market | Single and multi-branch gyms / fitness studios in India (INR, GST, DPDP Act 2023) |
| Delivery model | Multi-tenant SaaS platform; product behaviour driven by configuration, not code changes |
| Benchmark | Gym/spa: Mindbody, ABC Fitness (Glofox / Ignite), Zenoti, WellnessLiving, Virtuagym, Book4Time, Fresha and leading India products. Sports arena: CourtReserve, ClubSpark, Jonas Club, Skedda, Playo, Hudle, swim-school platforms (see Appendix A) |
| Status | Draft – open questions in Section 17 need business sign-off |

| **Version** | **Date** | **Change** |
|---|---|---|
| 1.0 | 29 Nov 2026 | Initial refined BRD for gym: RBAC, attendance, plans, leave, extensions, reports. |
| 2.0 | 29 Nov 2026 | Added Spa (Section 9), Sauna / thermal facilities (Section 10), CRM and retention (now Section 13), market benchmark (Appendix A); updated roles, configuration, freeze policy, reports, user stories, open questions and phasing. |
| 3.0 | 29 Nov 2026 | Added Sports Arena module (Section 11): configurable sports, courts, pools and lanes; member, guest and pay-as-you-go pricing; split payment; academies and events; pool safety. Later sections renumbered (Billing 12 … Open questions 17). |

# 1. Purpose, Scope and Objectives

## 1.1 Purpose

This document refines the initial request for a Gym Management Software, extended to cover Spa, Sauna / thermal facilities and a multi-sport Arena (courts, pitches and swimming pools), into structured, testable requirements. It defines member registration, role-based access control (RBAC), attendance via biometric and manual methods, subscription plans (including family and day-wallet plans), member leave (freeze) with OTP, extensions and goodwill, billing, reminders and management analytics.

## 1.2 Business objectives

- Remove manual registers: 100% of member and staff entries captured digitally with an audit trail.
- Prevent revenue leakage: block entry for expired, unpaid, on-leave or non-matching members; stop subscription sharing (plans are non-transferable).
- Make leave and extension rules automatic and consistent so front-desk staff cannot grant days arbitrarily.
- Give the owner real-time visibility of revenue, renewals, churn, dues and profitability across gym, spa and sauna.
- Maximise utilisation of therapists, treatment rooms and sauna capacity, and reduce no-shows.
- Increase revenue per member by cross-selling spa and sauna services and bundles to gym members.
- Let the gym launch new plans and change policies (leave days, caps, reminders) through configuration.

## 1.3 In scope (Phase 1)

- Tenant, branch and platform configuration
- Member registration, profile, consent and KYC-lite
- RBAC for owner and staff roles; member self-service app / web portal
- Member and staff attendance: face, fingerprint, RFID/NFC card, dynamic QR, manual
- Biometric device integration layer and device simulator for testing
- Plan catalogue: weekly, monthly, quarterly, half-yearly, yearly, flexi day-pack, flexi yearly (day-wallet), family
- Leave (freeze) module with OTP, automatic extension, goodwill extension, caps
- Billing, payments, GST invoices, dues, renewals, reminders (SMS / WhatsApp / e-mail / push)
- Dashboards and reports, including profitability
- Spa: service catalogue, resource-based appointment booking (therapist + room + equipment), packages, gift cards, deposits, retail
- Sauna / steam / thermal facilities: capacity-based slot booking, session limits, safety declarations, hygiene logs
- CRM and retention: leads, trial passes, at-risk member scoring, automated campaigns, feedback
- Sports arena: configurable sports and courts / pitches / pools / lanes, slot booking for members, members’ guests and pay-as-you-go non-members, rate cards, split payment, coaching academies, events and pool safety

## 1.4 Out of scope / later phases

- Diet and workout plan builder, body-composition device integration (Phase 2)
- Personal-training (PT) session packages and trainer commissions (Phase 2 – data model should allow it)
- Group class scheduling, locker rental, full inventory and purchasing (Phase 2); basic retail sale at spa / front desk is in scope
- Payroll processing (Phase 1 exports staff attendance only)

## 1.5 Glossary

| **Term** | **Meaning** |
|---|---|
| Member | A customer holding (or having held) a subscription. Identified by a unique Member ID. |
| Subscription | An instance of a Plan bought by a member, with start date, end date, status and price. |
| Plan / Product | A configurable template (duration, price, rules) from which subscriptions are sold. |
| Leave (Freeze) | A member-requested period during which gym access is blocked and, if eligible, the subscription end date is extended. |
| Extension | Days added to a subscription end date. Two types: Leave extension (rule-based) and Goodwill extension (discretionary). |
| Hard cap | The latest possible end date of a subscription, including all extensions (e.g. yearly plan = start + 15 months). |
| Day voucher | A virtual unit in the Flexi Yearly (day-wallet) plan; one voucher is consumed per day of attendance. |
| Primary member | The payer and account owner of a Family plan. Dependants are other members on the same plan. |
| FAR / FRR | False Accept Rate / False Reject Rate – biometric accuracy measures. |
| PAD / Liveness | Presentation Attack Detection – detecting spoofs such as photos, videos, masks or fake fingers. |
| Resource | Anything that must be free for a booking: therapist, treatment room, couples room, equipment, sauna seat. |
| Buffer time | Configured time before or after a spa service for set-up, cleaning or room turnover; blocks the room and therapist. |
| Thermal facility | Sauna, steam room, infrared sauna, ice bath, plunge pool, hot tub or a combined thermal circuit. |
| RevPATH | Revenue per available treatment hour – the standard spa productivity KPI. |
| Bookable unit | The smallest thing a customer can book in the arena: a badminton court, a cricket net, a turf half, a pool lane, a whole pool. |
| Parent / child resource | A space that can be booked whole or in parts (full football turf vs two half turfs; full pool vs lanes). Booking one blocks the overlapping others. |
| Pay-as-you-go (PAYG) | A non-member who books and pays per slot without a membership. |
| Rate card | Price table for a bookable unit by customer type, time band (peak / off-peak / weekend / holiday) and season. |
| Entitlement | What a plan includes: gym access, N sauna sessions per month, spa discount %, service credits. |
| Anti-passback | Rule that prevents a credential from being used to enter twice without an exit in between. |

# 2. Stakeholders, Roles and RBAC

## 2.1 Roles

| **Role** | **Description** |
|---|---|
| Platform Admin (SaaS) | Vendor-side. Onboards tenants, manages platform-level defaults, device models, message templates. No access to member personal data unless granted for support (time-boxed, audited). |
| Gym Owner (Tenant Admin) | Full control of own tenant: branches, plans, pricing, policies, staff, approvals, all reports. |
| Branch Manager | Manages one or more branches: members, approvals within limits, goodwill within limits, branch reports. |
| Receptionist / Front Desk | Registers members, sells and renews plans, collects payments, manual check-in with reason, raises leave on behalf of member (OTP still required). |
| Trainer | Views assigned members, attendance and notes; marks own attendance. No financial data. |
| Support Staff | Housekeeping / maintenance. Marks own attendance; views own shift roster only. |
| Accountant (optional) | Payments, invoices, expenses, financial reports. No member biometrics. |
| Spa Manager | Manages spa services, therapists, rooms, schedules, spa pricing and spa reports for assigned branches. |
| Therapist | Views own appointments and client intake forms / contraindications for own clients; adds treatment notes; sees own commission. |
| Arena Manager | Configures sports, courts, pools, slots, rate cards and blocks; manages academies, events and arena reports. |
| Coach | Runs coaching batches and lessons; marks student attendance and progress; sees own schedule. |
| Lifeguard | Pool duty roster; records pool occupancy, water-quality readings, incidents; can close a pool for safety. |
| Groundsman / Maintenance | Maintains courts, pitches, lights; creates maintenance blocks with Arena Manager approval. |
| Facility Attendant | Sauna / steam / pool attendant: checks occupancy, completes cleaning and temperature logs, raises maintenance and safety incidents. |
| Member | Self-service: profile, plan, attendance history, invoices, apply/cancel leave with OTP, dynamic QR entry, renew online. |

## 2.2 RBAC principles (best practice)

- Permission-based RBAC: permissions are atomic (e.g. member.create, leave.approve, goodwill.grant); roles are bundles of permissions. Owner can create custom roles.
- Scope by branch: every staff role assignment is tied to one or more branches.
- Least privilege and segregation of duties: the person who grants a goodwill extension or a discount above a threshold cannot also approve it.
- Approval limits are configurable per role (e.g. Branch Manager may grant up to 15 goodwill days; above that needs Owner).
- Sensitive data masking: mobile number, ID numbers and biometric templates masked for roles without the specific permission. Raw biometric templates are never viewable or exportable by any role.
- All create / update / delete actions, manual check-ins, overrides, refunds and extensions written to an immutable audit log (who, what, when, before/after, device/IP).
- Staff sign-in: unique user per person (no shared logins), optional 2FA for Owner/Manager, session timeout configurable.

## 2.3 Permission matrix (default)

Gym roles:

Legend: F = full, B = own branch(es), L = within configured limit, O = own records only, R = read-only, – = none.

| **Capability** | **Owner** | **Manager** | **Reception** | **Trainer** | **Support** | **Member** |
|---|---|---|---|---|---|---|
| Branch & platform configuration | F | R | – | – | – | – |
| Plan catalogue & pricing | F | R | R | – | – | R |
| Staff & role management | F | B | – | – | – | – |
| Register / edit member | F | B | B | – | – | O |
| Enrol biometrics | F | B | B | – | – | – |
| Sell / renew subscription | F | B | B | – | – | O (online) |
| Discount | F | L | L | – | – | – |
| Refund / cancel subscription | F | L | – | – | – | – |
| Manual check-in (with reason) | F | B | B | – | – | – |
| Apply / cancel leave (OTP) | F | B | B (OTP to member) | – | – | O |
| Goodwill extension | F | L | – | – | – | – |
| View assigned member attendance | F | B | B | Assigned | – | O |
| Own staff attendance | F | O | O | O | O | – |
| Financial reports & profitability | F | B (no P&L) | – | – | – | – |
| Audit log | F | R (B) | – | – | – | – |

Spa and sauna roles (Owner has full access to all):

| **Capability** | **Spa Mgr** | **Therapist** | **Attendant** | **Reception** | **Member** |
|---|---|---|---|---|---|
| Spa service catalogue, pricing, rooms | B | – | – | R | R |
| Therapist schedules and leave | B | O (request) | – | R | – |
| Book / move / cancel appointment | B | O (own diary) | – | B | O |
| Waive cancellation / no-show fee | L | – | – | – | – |
| View intake form & contraindications | B | Own clients | Sauna declaration only | Flag only | O |
| Treatment notes | R | Own clients | – | – | – |
| Sauna slot booking & capacity override | B | – | Occupancy only | B | O |
| Cleaning / temperature logs, incidents | R | – | F | R | – |
| Close facility for maintenance | B | – | Request | – | – |
| Commission report | B | O | – | – | – |

Sports arena roles (Owner has full access to all; Reception = booking desk):

| **Capability** | **Arena Mgr** | **Coach** | **Lifeguard** | **Grounds** | **Reception** | **Member / PAYG** |
|---|---|---|---|---|---|---|
| Sports, courts, pools, slots configuration | B | – | – | – | R | – |
| Rate cards and pricing rules | B (Owner approves) | – | – | – | R | R |
| Create / cancel booking | B | Own batches | – | – | B | O |
| Override price / waive fee | L | – | – | – | L | – |
| Block bookings (academy, event, corporate) | B | Request | – | – | – | – |
| Maintenance / weather closure | B | – | Pool safety close | Request | – | – |
| Coaching attendance and progress | R | Own batches | – | – | R | O (own / child) |
| Pool logs and incidents | R | – | F | – | R | – |
| Arena reports | B | Own batches | – | – | – | – |

# 3. Platform and Product Configuration

All business rules are driven by configuration at three levels. A lower level may override a higher level only where the parameter allows it.

| **Level** | **Examples** |
|---|---|
| Platform (SaaS defaults) | Supported device models, OTP provider, message templates, tax rules, default policy values |
| Tenant (Gym) | Branding, currency, GST number, plans, leave and extension policy, reminder schedule, approval limits, roles |
| Branch | Opening hours, devices, gate rules (anti-passback, debounce), plan availability per branch, manual check-in allowed |
| Plan | Duration, price, eligibility for leave, extension caps, family size, access hours, branch access |

## 3.1 Configuration catalogue (key parameters)

| **Parameter** | **Default** | **Level** | **Notes** |
|---|---|---|---|
| Minimum continuous leave days | 14 | Tenant / Plan | Leave shorter than this is not allowed (or allowed without extension – see 17). |
| Maximum days per single leave | 60 | Plan |  |
| Maximum leave requests per subscription | 2 | Plan |  |
| Leave notice period | 1 day (no back-dating) | Tenant | Leave must start on a future date. |
| Leave eligible plans | Quarterly and above, Family | Plan | Weekly, Monthly, Flexi day-pack, Day-wallet: not eligible. |
| Max total extension (leave + goodwill) | Yearly 90 d; Half-yearly 45 d; Quarterly 21 d | Plan | Defines the hard cap. Yearly = 12 + 3 months = 15 months. |
| Goodwill counts toward hard cap | Yes | Tenant | Owner may set to No (see 17). |
| Goodwill limit per role | Manager 15 d; Owner up to cap | Tenant |  |
| OTP length / validity / attempts | 6 digits / 5 min / 3 attempts | Platform | Resend after 30 s, max 3 resends per hour. |
| Grace period after expiry | 0 days | Tenant | Entry allowed with warning during grace; dues created. |
| Duplicate punch debounce | 2 min | Branch | Repeat scans within window ignored. |
| Auto check-out | At branch closing time | Branch | If no exit punch. |
| Inactive (at-risk) threshold | 10 days without visit | Tenant | Triggers retention reminder. |
| Expiry reminder schedule | T-15, T-7, T-3, T-1, T0, T+3, T+7 | Tenant | Channels configurable. |
| Family plan size | Min 2, max 4 | Plan |  |
| Day-wallet value / daily debit | ₹18,000 / ₹50 | Plan | Vouchers = value ÷ debit (see 6.6). |
| Day-wallet outer validity | 24 months | Plan | Unused vouchers lapse after this (needs policy decision). |
| Freeze (leave) fee | ₹0 | Plan | Optional nominal fee per leave or per month; benchmark practice (Section 7.2). |
| Leave reasons | Medical, travel, work, personal | Tenant | Medical leave may require document upload. |
| Spa cancellation window | 24 hours | Tenant / Service | Late cancel inside window incurs fee. |
| Spa deposit | 0–50% (default 0 for members, 25% for guests) | Service | Collected at online booking. |
| Spa no-show fee | 50% of service price | Service | Or forfeit one session from a package. |
| Service buffer time | 10 min after | Service | Room turnover / cleaning. |
| Sauna slot length / frequency | 30 min every 30 min | Facility |  |
| Sauna max occupancy per slot | As per facility (e.g. 6) | Facility | Cannot exceed safe capacity set by Owner. |
| Max continuous sauna / steam session | 15 / 12 minutes | Facility | Timer alert to member and attendant. |
| Sauna minimum age | 16 years | Facility |  |
| Cleaning log interval | Every 2 hours | Facility | Missed log raises alert to Spa Manager. |
| Arena booking window | Members 14 days, PAYG 7 days ahead | Tenant / Sport | Priority window for members (benchmark practice). |
| Arena slot length | Badminton / tennis / nets 60 min; turf 60 or 90 min; pool session 45 min | Facility | Plus optional changeover buffer. |
| Max arena bookings per customer | 2 per day, 6 per week; max 1 prime-time slot per day | Tenant / Sport | Prevents hoarding of peak slots. |
| Arena cancellation window | Free up to 24 h; 50% between 24 h and 6 h; none after | Sport | Refund to source or wallet credit. |
| Weather / venue cancellation | Full credit or refund | Tenant | Outdoor facilities. |
| Late arrival release | 15 min after start | Sport | Unclaimed booking marked no-show; slot can be resold. |
| Split-payment hold | 2 hours | Tenant | Booking released if shares not paid in time (organiser can pay the rest). |
| Guests per member booking | Up to court capacity; guest fee per head | Sport |  |
| Lighting surcharge | After 18:30 for floodlit outdoor courts | Facility |  |
| Pool lane capacity | Lap swim 6 per lane; open swim by pool capacity | Facility |  |
| Lifeguards on duty | Minimum per pool and per occupancy band (per local regulation) | Facility | Pool cannot open below minimum. |
| Water-quality log interval | Every 2 hours (pH, free chlorine, temperature) | Facility | Out-of-range reading alerts and can close pool. |
| At-risk member rule | Visits down ≥ 50% vs previous 4 weeks, or 10 days no visit, or failed payment | Tenant | Three tiers: Low / Medium / High. |

# 4. Member Registration and Profile

## 4.1 Data captured

| **Group** | **Fields** | **Mandatory** |
|---|---|---|
| Identity | Member ID (system), full name, photo, gender, date of birth (age derived) | Yes |
| Contact | Mobile (verified by OTP), e-mail, address, city, PIN code | Mobile yes |
| Emergency | Emergency contact name, relation, mobile | Yes |
| Health (PAR-Q) | Medical conditions, injuries, medication, pregnancy, allergies (spa products), blood pressure / heart condition (sauna), doctor clearance flag, fitness goal | Declaration yes |
| Demographic / marketing | Occupation, lead source (walk-in, referral, online, campaign), referred-by member | No |
| KYC-lite | ID type and last 4 digits only (e.g. Aadhaar masked, PAN, DL); optional document image | Configurable |
| Consents | Terms & waiver, biometric consent, marketing consent (SMS / WhatsApp / e-mail), photo usage | T&C and waiver yes |
| Minor | Guardian name, guardian mobile, guardian consent (OTP) | If age < 18 |

## 4.2 Rules

- Mobile number is verified by OTP at registration; it is the channel for leave OTPs and reminders.
- Duplicate detection on mobile number, name + DOB, and biometric de-duplication (1:N search) at enrolment. Duplicates are flagged, not silently merged.
- Minimum age is configurable (default 14, with guardian consent below 18).
- Aadhaar numbers must not be stored in full; store only masked form per UIDAI guidance.
- Member can see and download their own data and request deletion (DPDP Act). Deletion removes biometric templates immediately; financial records retained as legally required.
- Member statuses: Prospect → Active → Expired / Inactive → Archived; Blacklisted (with reason, Owner only).

# 5. Attendance and Access Control

## 5.1 Supported check-in methods

| **Method** | **Use** | **Notes** |
|---|---|---|
| Face recognition | Primary for members and staff | Touchless, fast; must have liveness detection (ISO/IEC 30107-3). |
| Fingerprint | Primary or fallback | Enrol 2 fingers per person to handle injuries; capture quality score (NFIQ 2). |
| RFID / NFC card or band | Fallback, or for members who decline biometrics | Card is linked to member; lost cards deactivated instantly. |
| Dynamic QR (member app) | Fallback / no-device branches | QR rotates every 30 s and is signed, so screenshots cannot be reused. |
| Manual by staff | Exceptions only | Requires reason code, staff ID and optional photo capture; reported as an exception KPI. |

## 5.2 Entry decision logic

At every scan the system decides Allow / Deny / Allow-with-warning in under 1 second, in this order:

1. Identify person (match score above configured threshold, liveness passed).
2. Member or staff? Staff: check active employment and shift; record staff attendance.
3. Subscription status: Active, In grace, Expired, Suspended, Not started.
4. Leave status: if an approved leave covers today, apply the gate-on-leave rule (Section 7.5).
5. Plan rules: allowed branch, allowed hours (e.g. off-peak plan), day-wallet vouchers remaining, daily visit limit.
6. Dues / blacklist / medical-clearance flags.
7. Anti-passback and debounce.
8. Open turnstile (if integrated), show a message on device and front-desk screen, log the event with reason code.

## 5.3 Biometric edge cases and required handling

| **#** | **Scenario** | **Required behaviour** |
|---|---|---|
| 1 | Finger not recognised (wet, dry, cut, worn prints, elderly) | Allow 3 retries; offer alternate finger, face, card or QR; then route to front desk. Log FRR events per member; suggest re-enrolment after 5 failures in 7 days. |
| 2 | Face not recognised (lighting, cap, mask, glasses, beard change) | On-device prompt (“remove cap”); fallback methods; periodic template refresh from successful matches (adaptive enrolment, configurable). |
| 3 | Spoof attempt (photo, video, printed or silicone finger) | Liveness / PAD fails → deny, capture image, alert front desk, log security event. |
| 4 | Twins / look-alikes | Raise match threshold for flagged members; require fingerprint as second factor for that pair. |
| 5 | Duplicate enrolment (same person, two IDs) | 1:N de-duplication at enrolment; block and flag to Manager. |
| 6 | Buddy punching / sharing subscription | Biometric-only entry for plan holders; manual and QR entries photo-captured; non-transferable rule enforced. |
| 7 | Device offline (network down) | Device keeps a local whitelist with status and validity; allows entry offline and queues events; sync when back online with original timestamps. Max offline window configurable (default 24 h). |
| 8 | Power failure / device failure | Fail-safe for exit (doors open for safety); entry via staff manual check-in with reason “device down”. |
| 9 | Clock drift on device | Devices time-synced (NTP) from server; server time used when drift above 60 s and the event is flagged. |
| 10 | Double punch / repeated scans | Ignore within debounce window; never consume two day-wallet vouchers on the same day. |
| 11 | Missing check-out | Auto check-out at closing time, flagged “system closed”; staff hours use rules in 5.5. |
| 12 | Tailgating (one scan, two people) | Turnstile with single-pass sensor recommended; camera event linked to scan. |
| 13 | Member expired / unpaid at gate | Deny with reason on screen; front desk sees renewal and payment shortcut. |
| 14 | Member on approved leave at gate | See Section 7.5. |
| 15 | Member declines or withdraws biometric consent | Delete templates; issue card or QR; plan still valid. |
| 16 | Minor or injured member (no fingerprint) | Face or card; mark enrolment exception. |
| 17 | Multi-branch access | Templates synced only to devices of branches the plan allows. |
| 18 | Template security | Templates encrypted at rest and in transit; stored as templates, never as raw images unless consented; not exportable. |

## 5.4 Standards, device integration and simulator

**Industry standards to follow:**

- ISO/IEC 19794 / 39794 – biometric data interchange formats (fingerprint minutiae, face image).
- ISO/IEC 30107-3 – presentation attack (liveness) detection testing.
- ISO/IEC 19795 – biometric performance testing (FAR, FRR, failure-to-enrol).
- NIST NFIQ 2 – fingerprint image quality; NIST FRTE (face recognition technology evaluation) as reference for algorithm accuracy.
- For India: STQC-certified fingerprint devices where Aadhaar-grade capture is needed (e.g. Mantra, Morpho/IDEMIA, Startek).

**Device integration approach:** build a vendor-neutral “Device Adapter” layer so the core product never depends on one hardware brand. Adapters for common gym devices: ZKTeco / eSSL (PUSH / ADMS protocol, very common in India), Suprema BioStar 2 API, Hikvision ISAPI (face terminals), Matrix COSEC. Each adapter maps device events to one internal event format: {device_id, person_id, method, match_score, liveness, timestamp, direction}.

**Biometric simulator (answer to the request):** there is no single official, industry-standard biometric simulator. Best practice is to build one as part of the product, in two layers:

- **Device-protocol simulator:** a software device that speaks the same protocol as the adapters (e.g. ZKTeco PUSH) and emits scripted events. It drives automated tests for every edge case in 5.3: match, no-match, low score, liveness fail, offline queue replay, clock drift, duplicate punch, device down.
- **Biometric engine test data:** synthetic fingerprints (e.g. Anguli, an open-source synthetic fingerprint generator; SFinGe is free but not open source) and consented or public face datasets for accuracy testing. Do not use real member data for testing.

**Open-source components to evaluate (licence must be checked before commercial use):**

| **Need** | **Option** | **Licence / note** |
|---|---|---|
| Face recognition service | CompreFace (Exadel) | Apache 2.0; self-hosted REST service with recognition and verification. |
| Face recognition library | OpenCV (face module, YuNet / SFace) | Apache 2.0. |
| Face recognition library | face_recognition (dlib) | MIT; simpler, lower accuracy than modern models. |
| Face models | InsightFace / ArcFace | Code MIT, but pretrained models are for non-commercial research – needs a commercial licence. |
| Face liveness | Silent-Face-Anti-Spoofing (Minivision) | Apache 2.0; must be validated against ISO 30107-3 style tests. |
| Fingerprint matching | SourceAFIS | Apache 2.0; Java / .NET; 1:1 and 1:N. |
| Fingerprint quality | NIST NFIQ 2 / NBIS | Public domain (US Government work). |
| ZKTeco device protocol | pyzk and community PUSH-protocol servers | Open-source (GPL / MIT varies) – review per library. |

Recommendation: for Phase 1 use certified hardware terminals that do matching on-device (faster, works offline, vendor handles liveness), integrated through the adapter layer. Use open-source engines for the member-app face check-in and back-office de-duplication, and the simulator for testing.

## 5.5 Staff attendance

- Same devices and methods as members; staff records kept separately.
- Shifts and rosters per branch; late arrival, early leaving, overtime and absence calculated against shift with configurable tolerance (default 10 min).
- Staff leave requests and approval by Manager / Owner.
- Monthly attendance export for payroll (CSV / Excel).
- Manual staff attendance only by Manager with reason; flagged in reports.

# 6. Product Catalogue and Subscription Plans

## 6.1 General plan rules

- All plans are configured by the Owner (no code change): name, code, duration, price, GST, branches, access hours, leave eligibility, extension caps, family size, sale window, and active/inactive flag.
- **All subscriptions are non-transferable.** A subscription is bound to the member ID and biometric identity. Transfer to another person is not allowed; Owner may only cancel and refund per policy.
- Price changes apply only to new sales and renewals; existing subscriptions keep their purchase price (price versioning).
- One active subscription per member per plan category; early renewal is queued and starts the day after the current end date (stacking).
- Optional one-time joining / admission fee per plan.
- Upgrade (e.g. quarterly → yearly) allowed with pro-rata credit of unused days; downgrade only at renewal.
- Subscription statuses: Draft → Pending payment → Active (or Scheduled if future start) → On leave → Active → Expired; also Grace, Suspended, Cancelled, Refunded.

## 6.2 Standard plans (default configuration)

| **Plan** | **Validity** | **Leave eligible** | **Max extension (hard cap)** | **Example price** |
|---|---|---|---|---|
| Weekly | 7 days | No | 0 | Configurable |
| Monthly | 1 calendar month | No | 0 | Configurable |
| Quarterly | 3 months | Yes | 21 days | Configurable |
| Half-yearly | 6 months | Yes | 45 days | Configurable |
| Yearly | 12 months | Yes | 90 days (12 + 3 = 15 months) | ₹6,000 |
| Flexi day-pack | N visits (e.g. 12 or 30) within a validity (e.g. 45 or 90 days) | No (visits only used when attending) | 0 | Configurable |
| Flexi yearly (day-wallet) | Until vouchers run out, within outer validity | Not required | N/A | ₹18,000 (3 × yearly) |
| Family | Any of quarterly / half-yearly / yearly | Yes (plan level) | Same as base duration | Configurable |

Duration is calculated in calendar months (e.g. 15 Jan → 14 Apr for quarterly); month-end starts end on the last valid day (31 Jan monthly → 28/29 Feb).

## 6.3 Family plan (best practice)

- One **primary member** (payer, account owner) plus dependants up to the plan maximum (default 4 people in total).
- Eligible relations configurable: spouse, children, parents, siblings. Dependants must be registered individually with their own profile, consent, photo and biometrics; minors need guardian consent.
- Every family member has individual attendance; reports show both per-person and per-family usage.
- All members share one start and end date. Leave and extensions apply to the whole family plan.
- Replace or add a member: allowed only by Owner/Manager, maximum once per term (configurable), with a fee if configured. A removed member loses access immediately. This is not a transfer of the subscription to an outsider.
- The primary member receives OTPs for leave and plan changes. Dependants aged 18+ may get their own app login with view access.
- If the primary member is removed or deceased, Owner can reassign the primary role to an adult dependant (audited).

## 6.4 Flexi day-pack

- Member buys N visits valid within a validity window. One visit is used on the first check-in of a calendar day; repeat entries the same day are free.
- Unused visits expire at the end of validity. Leave is not applicable because visits are only consumed on attendance.

## 6.5 Goodwill and paid extensions

See Section 8 for extension rules. Paid add-on extensions (e.g. buy 1 extra month) are sold as a separate product and are outside the hard cap only if the Owner configures it.

## 6.6 Flexi yearly (day-wallet) plan

The member pays a premium (default 3 × yearly price) and gets a wallet of virtual day vouchers. One voucher is used per day of attendance, so the subscription lasts as long as vouchers remain.

| **Rule** | **Definition** |
|---|---|
| Wallet value | ₹18,000 (configurable; default = 3 × yearly price of ₹6,000) |
| Daily debit | ₹50 per attended day (configurable) |
| Vouchers issued | Wallet value ÷ daily debit = 18,000 ÷ 50 = **360 vouchers**. Note: the original request says 365 vouchers. For 365, set the debit to ₹49.32 or the value to ₹18,250. Decision needed (Section 17). |
| When a voucher is used | On the first successful check-in of a calendar day at any allowed branch. Re-entries on the same day use no voucher. |
| Days not attended | No voucher used. Leave and freeze are therefore not needed for this plan. |
| Outer validity | Unused vouchers lapse after the configured outer validity (default 24 months). Needed for revenue recognition and to avoid open-ended liability. |
| Balance visibility | Member sees remaining vouchers and estimated end date in the app; low-balance alerts at 30, 15 and 5 vouchers. |
| Top-up | Member may top up before or after the wallet ends; top-up vouchers follow the same rules. |
| Refund | Not refundable by default; any refund only on unused vouchers, per Owner policy. |
| Transfer | Not transferable; not shareable with family members unless a Family Wallet plan is configured. |
| Accounting | Collected amount is deferred revenue; ₹50 is recognised as revenue each time a voucher is used; lapsed vouchers recognised at expiry. |

## 6.7 Entitlements and bundles (benchmark practice)

- Each plan carries an entitlement set, so gym, spa and sauna can be sold separately or together: gym access; sauna sessions per week / month (or unlimited); spa discount %; service credits (e.g. 1 massage per month); guest passes.
- Bundles: e.g. “Gym + Sauna Yearly”, “Wellness Gold” (gym + 4 sauna / month + 1 massage / month). Unused monthly credits either expire or roll over one month (configurable).
- Spa packages / series: buy N sessions of a service (e.g. 5 massages) at a discount with validity; sessions are used on check-out of each appointment.
- Spa-only, sauna-only and sports-only memberships (e.g. Badminton Club, Swim Membership) are allowed for non-gym customers; sports entitlements can be free hours per month, member rate, or unlimited off-peak.
- Gift cards and vouchers: fixed value or service-specific, with code, validity and partial redemption; sold online and at the desk.

# 7. Leave (Freeze) Module

## 7.1 Purpose

Lets a member pause their subscription for a continuous period. During leave the member cannot enter the gym, and on completion of an eligible leave the subscription end date is extended by the number of leave days actually taken.

## 7.2 Leave rules

- Leave is available only on leave-eligible plans (default: quarterly, half-yearly, yearly, family).
- **Minimum continuous leave = 14 days (configurable).** Extension is only given for a continuous absence of at least this many days.
- Leave must start on a future date (no back-dating); maximum days per leave and maximum requests per subscription are configurable.
- Leave cannot start before the subscription start date or after its current end date.
- Leave requests cannot overlap each other.
- Leave is confirmed by OTP sent to the member’s registered mobile (primary member for Family plans). A staff member can raise the request at the front desk, but it is only confirmed when the member enters the OTP.
- On confirmation the member gets an SMS / WhatsApp / app message with the leave dates, the expected new end date and the cancellation procedure.
- Leave reason is captured (medical, travel, work, personal). Medical leave may require a document and may have a longer maximum, as many clubs allow.
- Optional freeze fee (configurable, default ₹0). Leading clubs often charge a small fee to discourage casual freezes; the gym decides.
- Arena: during gym leave the member’s sports entitlements pause. Entering only the arena or pool zone for a paid booking does **not** cancel gym leave (zone-based access); entering the gym floor does (configurable).
- Future spa appointments and sauna bookings that fall inside the leave are flagged: member is asked to keep or cancel them. Plan entitlements (sauna sessions, service credits) are paused during leave and do not accrue.

## 7.3 Leave channels

- Member app or web portal (self-service).
- Front desk on behalf of the member (OTP to the member).
- Kiosk at the gym (optional).

## 7.4 Leave statuses

| **Status** | **Meaning** |
|---|---|
| Pending OTP | Request created, OTP not yet verified (expires after OTP validity). |
| Scheduled | Confirmed, start date in the future. Member can still cancel with OTP. |
| Active | Leave period in progress; gym entry blocked. |
| Completed | Leave finished; extension calculated and applied. |
| Cancelled by member | Cancelled using OTP, before or during the leave. |
| Cancelled by entry | Cancelled automatically because the member (or any family member) entered the gym. |
| Cancelled by staff | Cancelled by Manager / Owner with reason (audited). |

## 7.5 Entry attempt during leave (gate rule)

The original request contains two rules that need reconciling: “entry should not be allowed while on leave” and “if a member tries to enter after applying for leave, the leave is cancelled”. The refined rule is:

1. The member scans at the gate while their leave is Active.
2. Entry is **denied** on this scan. The device / front-desk screen shows: “You are on leave until <date>. Entering now will cancel your leave.”
3. The leave is cancelled when the member confirms – either by OTP on the app / kiosk or by the front desk sending an OTP to the member. (Configurable alternative: leave is auto-cancelled on the first scan, and the second scan lets the member in.)
4. Once cancelled, the member can enter immediately. The leave status becomes “Cancelled by entry” with the cancellation date.
5. Extension is calculated on the days actually absent (Section 8.2).

A leave that is only Scheduled (future start) is not affected by gym entry before its start date.

## 7.6 Cancel leave by OTP

- Member can cancel a Scheduled or Active leave from the app / portal / front desk after OTP verification.
- Cancelling a Scheduled leave: no extension. Cancelling an Active leave: extension per Section 8.2 on days already taken.

## 7.7 Family plan leave

- Leave is applied to the whole family plan by the primary member (OTP to the primary member).
- **If any family member enters the gym during the leave, the leave is cancelled for the whole family**; that day and the days after it are not counted as leave.
- Extension applies only to the continuous period in which no family member attended.
- Option for later phase: individual member leave in a family plan (would require per-member end dates – not recommended).

# 8. Extensions and Goodwill

## 8.1 Types

| **Type** | **Who** | **Rule** |
|---|---|---|
| Leave extension | System (automatic) | Days actually absent on an approved leave, if at least the minimum continuous days (14). |
| Goodwill extension | Owner / Manager within limits | Discretionary days (e.g. 2–3 months for a medical case) with a mandatory reason and optional document; approval workflow above the role limit. |
| Compensation extension | Owner (bulk) | For gym-side closures (renovation, festival closure, government restriction); applied to all active subscriptions of a branch. |

## 8.2 Leave extension calculation

- Extension days = number of calendar days between leave start and the earlier of (leave end, cancellation date − 1, the day before any entry by the member or a family member).
- If extension days < minimum continuous leave days (14), **no extension** is given. (Policy option in Section 17: give nothing, or give actual days if ≥ 14 even when cancelled early.)
- Extension is added to the current end date. Final end date is capped at the hard cap (e.g. yearly plan: start date + 15 months − 1 day).
- If the cap is reached, the member is informed that further leave will not extend the plan; the system warns staff and member before the leave is confirmed.
- Extensions are recorded as ledger entries (type, days, source leave, approved by), never by directly editing the end date.

## 8.3 Goodwill rules

- Goodwill days are configurable per role; a request above the limit goes to the Owner for approval.
- Reason code is mandatory (medical, relocation, service complaint, promotional, other + note).
- By default goodwill counts toward the hard cap; Owner can allow goodwill beyond the cap with explicit override (audited).
- Report of goodwill days granted per employee, to detect misuse.

## 8.4 Worked examples (yearly plan, start 1 Jan 2026, end 31 Dec 2026, hard cap 31 Mar 2027)

| **Scenario** | **Outcome** |
|---|---|
| Leave 1–20 Mar 2026 (20 days), no entry | Extension 20 days → end 20 Jan 2027. |
| Leave 1–30 Jun 2026; member enters on 10 Jun | Absent 1–9 Jun = 9 days (< 14) → leave cancelled, no extension. |
| Leave 1–30 Jun 2026; member enters on 20 Jun | Absent 1–19 Jun = 19 days (≥ 14) → leave cancelled, extension 19 days (if policy “credit actual days” is chosen). |
| Leave 1–10 Aug 2026 (10 days requested) | Rejected at request time: below minimum of 14 continuous days. |
| Leaves of 45 + 40 days, then goodwill 30 days | Total 115 days > 90 cap → end date capped at 31 Mar 2027; system shows remaining extension capacity before each approval. |
| Family plan leave 1–31 Oct; child enters on 16 Oct | Absent 1–15 Oct = 15 days → leave cancelled for all members, extension 15 days. |

# 9. Spa Management

## 9.1 Service catalogue

- Services configured by category (massage, facial, body treatment, beauty, therapy), with name, description, duration options (e.g. 60 / 90 min), price per duration, GST, buffer time before / after, and add-ons (e.g. hot stones, aromatherapy).
- Each service lists the **resources it needs**: therapist skill (and optional gender preference), room type (single, couples, wet room), and equipment (e.g. hydrotherapy bath).
- Member and non-member prices; plan-based discounts and service credits apply automatically.
- Online visibility per service (bookable online, desk only, hidden).

## 9.2 Resource-based appointment booking (core best practice)

A spa appointment uses a licensed therapist **and** a physical room at the same time, so booking is resource allocation, not a simple time slot. The engine shall:

- Offer only times where the therapist, the room and any equipment are all free, including buffer times, and lock all of them in one step so nothing is double-booked.
- Support “any therapist” or a chosen therapist; respect therapist skills, working hours, breaks and leave.
- Support **couples and group bookings**: two or more therapists in one couples room at the same start time, booked as one linked appointment.
- Support multi-service itineraries (e.g. sauna 30 min → massage 60 min → facial 45 min) scheduled back-to-back across resources.
- Suggest alternative times and therapists when the requested slot is not available; fill gaps by offering nearby times (gap reduction).
- Online booking 24×7 from member app and website widget; front-desk drag-and-drop calendar by therapist and by room.
- Waitlist: when a booking is cancelled, matching waitlisted clients are notified automatically and the first to confirm gets the slot.
- Deposits or card-on-file at online booking (configurable by service and client type); cancellation and no-show fees per policy; package session forfeit on no-show.
- Reminders 24 h and 2 h before; confirm / reschedule link.
- Spa check-in by biometric / QR as for the gym; appointment status: Booked → Confirmed → Checked-in → In service → Completed → Paid; or Cancelled / Late cancel / No-show.

## 9.3 Client intake and safety

- Digital intake / consultation form before first treatment (allergies, skin conditions, pregnancy, medical conditions, pressure preference), signed electronically and refreshed every 12 months.
- Contraindication flags are shown to the therapist before the service; the system can block certain services (e.g. some treatments during pregnancy) until a manager overrides.
- Treatment notes (SOAP style) visible only to therapists and Spa Manager; the member can see a summary.

## 9.4 Therapist management

- Rosters, skills, certifications with expiry alerts, preferred rooms, breaks.
- Commission rules per therapist: % of service, flat per service, retail commission, tiered targets; tips recorded separately.
- Utilisation = booked hours ÷ available hours, shown daily.

## 9.5 Retail and POS

- Sell retail products (spa products, supplements, accessories) with barcode, stock level, low-stock alert and GST.
- Recommend home-care products on the appointment (therapist recommendation) and track retail-to-service ratio.
- Single checkout for services, products, gift cards, packages and memberships; split payment.

## 9.6 Hotel / resort spa (optional)

If the spa is inside a hotel, integrate with the hotel property management system (PMS) to post charges to the guest room bill and identify in-house guests.

# 10. Sauna, Steam and Thermal Facilities

## 10.1 Facility set-up

- Each facility (dry sauna, steam room, infrared sauna, ice bath, hot tub, thermal circuit) is set up with branch, gender policy (male / female / mixed time bands), opening hours, safe maximum occupancy, slot length and slot frequency.
- Capacity can be reduced or the facility closed temporarily for cleaning, maintenance or a fault; affected bookings are notified and offered another slot.

## 10.2 Booking and access

- Capacity-based slot booking: each slot has a seat quota; members book a seat, not a room. Walk-in seats can be held back (e.g. 30% of capacity) for members without a booking.
- Entitlement check at booking and at the door: plan includes sauna, sessions left this month, add-on purchased, or pay per session.
- Door / turnstile at the thermal area uses the same biometric / QR; entry denied if no entitlement, wrong time band, facility full, or no valid safety declaration.
- Live occupancy counter on the attendant tablet and member app.
- Session timer: alert to the member (app / display) and attendant when the maximum session time (default 15 min sauna, 12 min steam) is reached; entry and exit are logged.
- Spread bookings across the day by limiting slots per member per day (default 2) to avoid peaks.

## 10.3 Safety and hygiene

- Sauna safety declaration (one-time, renewed yearly): heart condition, blood pressure, pregnancy, epilepsy, recent alcohol, medication. A “consult your doctor” acknowledgement is required; flagged members need medical clearance before access.
- Minimum age (default 16) enforced from date of birth.
- Digital checklists for attendants: cleaning every 2 hours, temperature and humidity reading, water quality for pools / hot tubs, heater and emergency-button check. Missed or out-of-range readings raise alerts.
- Incident log (fainting, burns, slips) with time, people involved, action taken, and photos; reported to Owner immediately.
- Safety rules shown in the app before first booking and on displays: hydrate, time limits, leave immediately if dizzy.
- Optional IoT integration with sauna controllers to read temperature automatically.

# 11. Sports Arena Management

## 11.1 Configurable venue model

Everything in the arena is set up by configuration, so a centre can run any mix of sports and any number of courts without code changes. The model is: **Branch → Sport → Facility → Bookable unit**.

- **Sport catalogue (configurable):** swimming, cricket (full ground, turf pitch, box cricket, practice nets with or without bowling machine), tennis, badminton, basketball, football / futsal, squash, pickleball, table tennis, volleyball, skating and any new sport the Owner adds.
- **Facility attributes:** name, sport(s), indoor / outdoor, surface (synthetic turf, wooden, clay, hard court, grass), floodlights, covered / uncovered, capacity, minimum and maximum players, gender or age restriction, photos, rules.
- **Multi-sport facilities:** one hall can be set up as 1 basketball court or 4 badminton courts. Booking one layout blocks the other.
- **Parent / child (divisible) resources:** a full turf splits into two halves; a pool into lanes; a basketball court into half courts. Booking the whole blocks the parts and booking a part blocks the whole.
- **Opening hours, holidays and seasons** per facility; seasonal facilities (outdoor pool in summer) can be switched on and off.

Example set-up for one centre (illustrative only):

| **Sport** | **Facilities (bookable units)** | **Slot** | **Notes** |
|---|---|---|---|
| Cricket | 2 turf pitches (each divisible into 2 box-cricket halves); 4 practice nets | 60 / 90 min; nets 60 min | Bowling machine as rental add-on; floodlights |
| Badminton | 6 indoor wooden courts | 60 min | Singles or doubles; shuttle rental |
| Tennis | 3 hard courts (2 floodlit) | 60 min | Ball machine add-on |
| Basketball | 2 full courts (each = 2 half courts) | 60 min | Hall shared with badminton layout |
| Swimming | 25 m main pool (6 lanes), learner pool, kids splash pool | 45 min sessions | Lane booking, lessons, lifeguards |

## 11.2 Booking engine

- Live availability grid by sport, facility and time (day / week view) for staff, member app and public website widget.
- Booking types: single slot, multiple consecutive slots, **recurring weekly** booking (e.g. every Tuesday 7–8 pm for 12 weeks), **block bookings** (academy, tournament, corporate, school), maintenance and weather blocks.
- Booking window and priority: members can book further ahead than non-members (default 14 vs 7 days); prime-time limits per person; maximum bookings per day / week.
- Player details: organiser plus optional player list (members, members’ guests, non-members). Court capacity is checked.
- Waitlist per slot with automatic offer on cancellation; first to pay gets it.
- Open play / find players: organiser can mark a booking as open for others to join by skill level and pay their share (community feature popular on India apps).
- All slot holds are atomic (no double-booking even with website, app, desk and aggregator channels booking at the same time); unpaid holds expire after 10 minutes.
- Check-in: QR on the booking or biometric for members, valid from 15 minutes before start; no-show if not checked in 15 minutes after start (slot can then be released).
- Optional integration with court lighting controllers so floodlights switch on only for paid bookings (energy saving), and with arena gates (zone-based access).

## 11.3 Customer types and pricing

| **Customer type** | **How they book** | **Price basis** |
|---|---|---|
| Member with sports entitlement | App / desk, biometric or QR check-in | Included free hours, then member rate; may be free in off-peak |
| Gym / spa member without sports entitlement | App / desk | Member rate (discount on PAYG) |
| Member’s guest | Added by the member to the booking | Guest fee per head (paid by member or guest); guest signs waiver via OTP link |
| Non-member pay-as-you-go | Website / app / desk / aggregator; registers with mobile OTP | PAYG rate, full prepayment by default |
| Junior / senior / student | Proof of age or ID at first visit | Concession rate card |
| Corporate / academy / school | Account with contract; block bookings | Contract rate, monthly invoice (credit terms) |

**Pricing engine (rate cards):** price = base rate of the bookable unit × customer type × time band (off-peak, peak, weekend, public holiday) × season, plus add-ons (lights, equipment, coach, bowling machine), less entitlements, package hours or coupons, plus GST. Optional dynamic pricing (demand-based) can be switched on later. The final price is always shown before payment.

Illustrative rate card for one badminton court, 60 minutes (all values configurable):

| **Time band** | **Member (sports plan)** | **Member (no sports plan)** | **Member’s guest** | **PAYG non-member** |
|---|---|---|---|---|
| Off-peak (weekday 06:00–17:00) | Included (2 h/week) | ₹200 | +₹100 per guest | ₹400 |
| Peak (weekday 17:00–22:00) | ₹150 | ₹350 | +₹150 per guest | ₹600 |
| Weekend / holiday | ₹150 | ₹400 | +₹150 per guest | ₹700 |

## 11.4 Payments, packages and cancellations

- Payment options per customer type: full prepayment, deposit, pay at venue (members only by default), wallet / credits, package hours, corporate invoice.
- **Split payment:** organiser shares a payment link; each player pays their share by UPI / card. The slot is held for the configured time (default 2 hours); if shares are not paid, the organiser pays the rest or the booking is released.
- Packages: e.g. 10-hour badminton pack, 20 net sessions, valid for 90 days; sold to members and non-members.
- Cancellation and refund by time before start (default: free over 24 h, 50% between 24 h and 6 h, none after); refund to source or as wallet credit; no-show fee for repeated no-shows (e.g. 3 in 30 days blocks online booking for 14 days).
- Weather / venue-side cancellation: full credit or refund and automatic notification to all players.
- Equipment rental (rackets, balls, shuttles, bowling machine) with deposit and damage charges; stock tracked.

## 11.5 Swimming pool specifics

- Multiple pools, each with lanes and depth zones; session types: lap swim (lane booking), open swim, women-only, kids, family, aqua aerobics, lessons, private hire.
- Capacity per lane and per session; lane allocation by speed (slow / medium / fast) where needed.
- Swim-competency flag required for deep water; children under the configured age (default 12) must be accompanied by a guardian.
- Lifeguard roster: minimum lifeguards per pool and per occupancy band are set from local regulations; the pool cannot be opened for booking if the roster is short.
- Water-quality and safety logs (pH, free chlorine, temperature, clarity) at configured intervals; out-of-range readings alert the Arena Manager and can close the pool; closure cancels affected sessions with credit.
- Swim lessons: levels, terms, recurring batches, instructor qualification check, waitlist, make-up lessons, progress reports to parents.
- Hygiene rules (shower, swim cap) shown on booking and on entry displays.

## 11.6 Coaching academies, events and tournaments

- Coaching batches (cricket, tennis, badminton, swimming, basketball): schedule, coach, court allocation via block booking, capacity, monthly or term fees, sibling discount, attendance and progress reports.
- Tournaments and leagues: registration and fees, teams, fixtures, automatic court allocation, results and leaderboards.
- Corporate, school and party bookings: enquiry → quote → deposit → confirmation, with GST invoice and add-ons (catering, equipment).

## 11.7 Third-party booking channels (optional)

Many Indian venues also sell slots on aggregator apps (e.g. Playo, Hudle). If the business wants this, a channel connector should keep inventory in sync so a slot sold on one channel is removed everywhere, and should record each channel’s commission. Availability of partner APIs must be confirmed with each aggregator.

## 11.8 Arena edge cases

| **Scenario** | **Required behaviour** |
|---|---|
| Two customers book the same court at the same moment (app and desk) | Atomic hold; second customer sees “just booked” and alternative slots. |
| Full turf booked while a half turf is already booked | Not allowed; system shows the conflict. |
| Rain on an outdoor court during the booking | Staff marks weather closure; unused time credited pro rata. |
| Member on gym leave books badminton | Allowed at member-without-entitlement or PAYG rate (configurable); gym leave not cancelled for arena-zone entry. |
| Guest arrives without organiser | Guest can check in with the booking QR shared by the organiser once the waiver is signed. |
| Split payment not completed | Reminder at 1 hour; release at hold expiry; organiser notified. |
| Pool occupancy reaches lifeguard band limit | New entries stopped until another lifeguard checks in. |
| Floodlight failure | Booking moved or credited; maintenance ticket raised. |

# 12. Billing, Payments and Notifications

## 12.1 Billing and payments

- Payment modes: cash, UPI, cards, net banking, payment-gateway links (e.g. Razorpay, PayU, Cashfree), UPI AutoPay / e-mandate for recurring monthly plans.
- Part-payment and instalments (configurable); outstanding dues tracked and shown at the gate and front desk.
- GST-compliant invoices (GSTIN, HSN/SAC, CGST/SGST/IGST split), credit notes for refunds, invoice numbering per financial year.
- Discounts and coupons with validity and usage limits; referral credits.
- Refund and cancellation policy configurable per plan (e.g. no refund after 7 days; pro-rata minus fee).
- Daily cash closing per receptionist with variance report.
- Expense entry (rent, salaries, utilities, equipment, maintenance, marketing) per branch – required for profitability.

## 12.2 Notifications and reminders

| **Event** | **Channel** | **Timing** |
|---|---|---|
| Registration / welcome | SMS, WhatsApp, e-mail | Immediate |
| Payment receipt / invoice | WhatsApp, e-mail | Immediate |
| Subscription expiry reminder | SMS, WhatsApp, push | T-15, T-7, T-3, T-1, T0, T+3, T+7 (configurable) |
| OTP (leave apply / cancel, login) | SMS (DLT-registered), WhatsApp fallback | Immediate |
| Leave confirmed / starting / ending / cancelled | SMS, WhatsApp, push | On event and 1 day before start/end |
| Extension applied | SMS, WhatsApp, push | On event, with new end date |
| Day-wallet low balance | WhatsApp, push | 30 / 15 / 5 vouchers left |
| Inactive member nudge | WhatsApp, push | After 10 days without a visit |
| Dues reminder | SMS, WhatsApp | Configurable |
| Spa appointment confirmation / reminder | WhatsApp, SMS, push | On booking, 24 h and 2 h before |
| Waitlist slot available | Push, WhatsApp | Immediate on cancellation |
| Sauna session time limit | Push / facility display | At max session time |
| Post-treatment feedback / rebook | WhatsApp | 2 h after service |
| Arena booking confirmation / reminder, split-payment link | WhatsApp, SMS, push | On booking; 2 h before start; 1 h before hold expiry |
| Weather / pool closure | Push, WhatsApp, SMS | Immediate, to all players |
| Birthday / anniversary | WhatsApp | On date (marketing consent required) |

Compliance: SMS templates must be registered on the TRAI DLT platform; WhatsApp messages use approved templates; marketing messages only with consent and an opt-out.

# 13. CRM, Sales and Member Retention

## 13.1 Leads and trials

- Capture enquiries from walk-in, website form, social ads, phone and referrals; assign to staff with follow-up tasks and due dates.
- Lead stages: New → Contacted → Tour booked → Trial → Converted / Lost (with lost reason).
- Trial passes (e.g. 1 or 3 days, one per mobile number) with biometric or QR access, followed by automated conversion messages.
- Online sign-up and purchase with e-signature of terms and waiver.

## 13.2 Retention and engagement

- At-risk scoring with three tiers (Low / Medium / High) from simple, explainable signals: drop in visit frequency, days since last visit, failed payment, expiry approaching without renewal, unresolved complaint. Predictive (machine learning) scoring is a later option.
- Automated triggers: no visit in 7 / 10 days, payment failed, subscription expiring, first visit not done 3 days after joining, package almost used up.
- Staff task list of members to call personally, with call outcome recording – automation supports, not replaces, personal contact.
- Win-back campaigns for expired members; referral programme with rewards; NPS or star feedback after visits and treatments.
- Member app: bookings, QR entry, plan and wallet balance, invoices, leave, feedback, offers, progress.

# 14. Reports, Dashboards and KPIs

## 14.1 Owner dashboard (real-time)

- Today’s check-ins, current people in gym, sauna and pool occupancy now, courts booked today and free peak slots, spa appointments today and therapist utilisation, active members, new joins, renewals, expiring in 7 days, dues outstanding, collections today vs target.

## 14.2 Report catalogue

| **Area** | **Reports / KPIs** |
|---|---|
| Membership | Active members by plan / branch; new vs renewed; renewal rate; churn rate; retention cohorts (3/6/12 months); member lifetime value (LTV); average revenue per member (ARPM); family vs individual mix |
| Expiry & renewals | Expiring in 7 / 15 / 30 days; expired not renewed (win-back list); renewal follow-up status by staff |
| Revenue | Revenue monthly / quarterly / yearly by plan, branch, payment mode, staff; year-on-year growth; discounts given; refunds |
| Deferred revenue | Unearned revenue for active subscriptions and day-wallet balances; revenue recognised per month (accrual view) |
| Profitability | Branch P&L: revenue − expenses (rent, salary, utilities, equipment, marketing); gross margin; cost per member; break-even members |
| Collections | Dues ageing (0–30, 31–60, 60+); daily cash closing; failed auto-debits |
| Attendance | Peak-hour heatmap (day × hour); average visits per member per week; inactive / at-risk members; attendance by plan; first-visit after joining |
| Leave & extension | Members on leave now; leave days granted; leave cancelled by entry; extension liability (days added); goodwill granted by employee |
| Access exceptions | Denied entries by reason; manual check-ins by staff (fraud indicator); biometric failure rate (FRR) by device; spoof attempts; offline device events |
| Day-wallet | Vouchers sold, used, remaining, lapsed; average days to consume |
| Staff | Staff attendance, lateness, overtime; trainer-assigned members; sales by staff |
| Leads & retention | Enquiries, trial passes, lead-to-member conversion by source and staff; at-risk members by tier; win-back success; NPS |
| Spa | RevPATH (revenue per available treatment hour); therapist utilisation %; room occupancy %; average ticket; rebooking rate; no-show and late-cancel rate; retail-to-service ratio; package and gift-card liability; commission |
| Sauna / thermal | Occupancy by slot and day; sessions used vs entitlement; walk-in vs booked; over-time alerts; cleaning-log compliance %; incidents |
| Sports arena | Court / pitch / lane utilisation by hour and day (heatmap); revenue per court-hour; peak vs off-peak fill; member vs guest vs PAYG mix; cancellations and no-shows; channel mix and commission; floodlight hours; equipment rental revenue; academy enrolment and fees; PAYG customers converted to members |
| Pool | Occupancy vs lifeguard bands; lessons by level; water-quality log compliance; incidents and closures |
| Cross-sell | Gym members using spa / sauna / arena; revenue per member across all services; bundle uptake |

All reports filterable by date range, branch, plan, staff; exportable to Excel / PDF; scheduled e-mail of the weekly owner summary.

# 15. Key User Stories and Acceptance Criteria

**US-01** – As a receptionist, I want to register a member and enrol their face and fingerprint so they can enter using biometrics.

- Given a new walk-in, when I submit mandatory fields and the mobile OTP is verified, then a unique Member ID is created.
- Given biometric consent is recorded, when enrolment quality is below threshold, then the system asks for re-capture.
- Given the same face or finger already exists, then enrolment is blocked and flagged as a possible duplicate.

**US-02** – As a member, I want to apply for leave through the app with OTP so that my subscription is extended.

- Given a leave-eligible active plan, when I select dates of at least 14 continuous days starting in the future and enter a valid OTP, then the leave becomes Scheduled and I receive confirmation with the expected new end date.
- Given dates shorter than 14 days, then the request is rejected with a message stating the minimum.
- Given the extension would exceed the hard cap, then I am shown the capped end date before confirming.

**US-03** – As the system, I must block gym entry during active leave and cancel the leave if the member chooses to enter.

- Given an Active leave, when the member scans, then entry is denied with the leave message.
- When the member confirms cancellation by OTP, then the leave status is “Cancelled by entry”, the extension is calculated on days absent, and the next scan allows entry.
- Given a Family plan, when any family member enters during leave, then the leave is cancelled for all members.

**US-04** – As an owner, I want to grant a goodwill extension with a reason.

- Given my role limit, when I grant days within the limit with a reason code, then a ledger entry is created and the member is notified.
- When a Manager requests days above their limit, then it goes to the Owner for approval.
- Given the hard cap, then the system shows remaining capacity and blocks excess unless the Owner overrides.

**US-05** – As a day-wallet member, I want one voucher deducted only on days I attend.

- Given 360 vouchers, when I check in twice on the same day, then only one voucher is used.
- Given 0 vouchers, when I scan, then entry is denied with a top-up message.

**US-06** – As an owner, I want automatic expiry reminders.

- Given the reminder schedule, when a subscription is 7 days from expiry, then the member receives the configured message and the renewal appears in the front-desk follow-up list.
- Reminders stop once the member renews.

**US-07** – As a gym, I need entry to keep working when the internet is down.

- Given a device is offline, when a valid member scans, then entry is allowed from the local whitelist and the event is queued.
- When connectivity returns, then queued events sync with original timestamps and any day-wallet deductions are applied once.

**US-08** – As a member, I want to book a couples massage online.

- Given two therapists and a couples room are free at the same time including buffer, when I choose couples massage, then only those times are shown.
- When I confirm and pay the deposit, then both therapists and the room are locked in one transaction and I receive a confirmation.
- Given I cancel within 24 hours, then the late-cancellation fee is applied per policy.

**US-09** – As a member, I want to book a sauna slot and enter with my face.

- Given my plan includes 4 sauna sessions per month and I have 2 left, when I book a slot with free seats, then one session is reserved.
- When I scan at the sauna door during my slot with a valid safety declaration, then entry is allowed and the session is used.
- Given 15 minutes have passed, then I and the attendant receive a time-limit alert.
- Given the facility is full or closed for cleaning, then entry is denied with the reason.

**US-10** – As a facility attendant, I want to complete cleaning logs on a tablet.

- Given a 2-hour cleaning interval, when a log is not completed on time, then the Spa Manager is alerted.
- When a temperature reading is outside the configured range, then an incident is raised and the facility can be closed.

**US-11** – As a non-member, I want to book a badminton court online and split the cost with friends.

- Given a court is free at 19:00, when I register with mobile OTP and choose the slot, then the peak PAYG price is shown including GST.
- When I choose split payment for 4 players, then each player gets a link for their share and the slot is held for 2 hours.
- Given not all shares are paid within the hold time, then I can pay the balance or the booking is released and paid shares are refunded.

**US-12** – As a member with a sports plan, I want my free hours and member rate applied automatically.

- Given 2 free off-peak hours this week, when I book an off-peak court, then the price is ₹0 and one hour is used.
- Given I add one guest, then only the guest fee is charged.

**US-13** – As an Arena Manager, I want to configure courts without developer help.

- When I add “Pickleball” as a sport and 2 courts with 60-minute slots and a rate card, then they appear for booking on all channels.
- Given a full turf is split into two halves, when one half is booked, then the full turf is unavailable for that time.

**US-14** – As a lifeguard, I want the pool to stop admitting swimmers when it reaches the safe limit.

- Given 2 lifeguards on duty allow up to 60 swimmers, when the 61st person scans, then entry is denied until another lifeguard checks in.
- When a chlorine reading is out of range, then the Arena Manager is alerted and can close the pool, cancelling affected sessions with credit.

# 16. Non-Functional Requirements

| **Category** | **Requirement** |
|---|---|
| Performance | Gate decision < 1 s (on-device match) / < 2 s (server match); dashboards < 3 s for 50,000 members |
| Availability | 99.5% monthly for cloud; gate operation must continue offline for up to 24 h |
| Scalability | Multi-tenant; 1,000+ gyms, 100+ branches per tenant, 5,000 check-ins per branch per day |
| Security | TLS 1.2+, AES-256 at rest, biometric templates in a separate encrypted store, role-based access, 2FA for admins, OWASP ASVS Level 2 |
| Privacy (DPDP Act 2023) | Explicit purpose-specific consent for biometrics; data minimisation; member access and deletion rights; breach notification process; data stored in India; retention policy (e.g. delete biometrics 90 days after last subscription ends) |
| Audit | Immutable audit trail for every financial, access-override, leave and extension action; retained 7 years |
| Usability | Front-desk sale + registration in under 3 minutes; mobile-responsive; English plus Hindi (other languages configurable) |
| Integrations | Payment gateways, SMS (DLT), official WhatsApp Business API, e-mail, biometric devices, turnstiles, accounting export (Tally / Zoho Books), Google / Meta lead forms, hotel PMS (optional), sauna IoT and court-lighting controllers (optional), sports aggregator channels (optional); open REST API and webhooks |
| Backup & DR | Daily backups, point-in-time recovery, RPO 1 h, RTO 4 h |
| Time zone & dates | All dates stored in UTC, shown in branch time zone; day boundaries for vouchers and leave use branch local time |

# 17. Assumptions, Open Questions and Decisions Needed

## 17.1 Assumptions

- Leave and extension apply to the main subscription only, not to add-ons such as PT sessions.
- Gym closures (holidays) do not automatically extend subscriptions unless the Owner applies a compensation extension.
- “2/3 months extension” in the request is interpreted as the configurable maximum total extension per plan (default 90 days for yearly).

## 17.2 Open questions

| **#** | **Question** | **Recommended default** |
|---|---|---|
| Q1 | Day-wallet: 360 vouchers (₹18,000 ÷ ₹50) or 365 vouchers? Which value should change? | Keep ₹50/day and issue 360 vouchers, or price at ₹18,250 for 365. |
| Q2 | Day-wallet: should unused vouchers lapse? After how long? | Yes, after 24 months. |
| Q3 | Gate on leave: deny-and-confirm by OTP, or auto-cancel on first scan? | Deny and confirm by OTP (prevents accidental cancellation). |
| Q4 | Leave cancelled early but already ≥ 14 days: credit actual days or nothing? | Credit actual days absent. |
| Q5 | Do leave extensions apply only to yearly plans, or also quarterly / half-yearly? | Quarterly and above, with plan-specific caps. |
| Q6 | Does goodwill count toward the 15-month hard cap? | Yes, with Owner override. |
| Q7 | Family plan: maximum members and allowed relations? Can members be replaced mid-term? | Max 4; immediate family; one replacement per term. |
| Q8 | Is a grace period after expiry allowed? | 0 days (configurable up to 7). |
| Q9 | Which biometric hardware brand is already installed or preferred? | ZKTeco / eSSL face + fingerprint terminals via adapter. |
| Q10 | Refund policy per plan? | No refund after 7 days; pro-rata minus admin fee within 7 days. |
| Q11 | Multi-branch access: do plans allow all branches by default? | Home branch only; “All-access” as a separate plan. |
| Q12 | Charge a freeze (leave) fee? | ₹0 at launch; review after 6 months. |
| Q13 | Which thermal facilities exist per branch, their safe capacity, and gender policy? | Capture during onboarding. |
| Q14 | Is sauna included in gym plans, sold as an add-on, or both? | Both: included in premium plans, add-on for others. |
| Q15 | Spa deposit and no-show fee for members vs walk-in guests? | Members: card on file, no deposit; guests: 25% deposit. |
| Q16 | Therapist commission model? | % of service price, separate retail %. |
| Q17 | Exact list of sports, courts, pools and lanes per branch, and which are divisible or multi-sport? | Capture during onboarding using the venue model in 11.1. |
| Q18 | Member vs non-member rate cards, peak hours and guest fee? | Use the illustrative rate card in 11.3 as a starting template. |
| Q19 | Should arena-zone entry by a member on gym leave cancel the gym leave? | No – only gym-floor entry cancels leave. |
| Q20 | Will slots also be sold on aggregator apps (Playo, Hudle)? | Phase 2, after own app is live. |
| Q21 | Local lifeguard-to-swimmer ratio and water-quality limits to apply? | Confirm with local authority / pool consultant. |

## 17.3 Suggested phasing

| **Phase** | **Scope** |
|---|---|
| MVP (Phase 1) | Registration, RBAC, plans (all types) with entitlements, payments & GST invoices, face/fingerprint/QR/manual attendance via one device brand, leave with OTP, extensions & goodwill, reminders, sauna slot booking and access, sports arena set-up, court / pool booking for members, guests and PAYG with rate cards and online payment, core dashboards |
| Phase 1.5 | Spa resource booking, packages, gift cards, retail POS, commission; lead management and at-risk scoring; second device brand; profitability with expenses; split payment, recurring and block bookings, swim lessons and coaching academies |
| Phase 2 | PT packages, group classes, lockers, diet and workout plans, payroll, predictive churn model, hotel PMS, sauna and lighting IoT integration, tournaments and leagues, aggregator channel sync, dynamic pricing |

# Appendix A. Market Benchmark – What We Adopt

Sources are mainly vendor websites and review sites (G2, Capterra), so feature claims are vendor-stated and should be confirmed in demos. The table shows the practice adopted in this BRD, not a copy of any product.

| **Platform** | **Known for** | **Practice adopted in this BRD** |
|---|---|---|
| Mindbody | Broad, enterprise-scale platform for gyms, studios and spas; deep integrations; criticised for cost and complexity | Unified gym + spa + retail in one member record; resource-aware spa booking; open API (Sections 9, 16) |
| ABC Fitness (Glofox, Ignite) | Club membership billing at scale; branded member app (Glofox) for boutique studios; AI churn risk scoring | Branded member app, centralised freeze / cancellation workflow, three-tier at-risk scoring (Sections 7, 13) |
| Zenoti | Spa, salon and fitness; books therapist, room and equipment together; AI retention and automated lead follow-up | Simultaneous resource locking, gap-filling suggestions, automated lead follow-up (Sections 9.2, 12) |
| WellnessLiving | Fitness, spa and wellness; AI client churn-risk predictor | Churn risk as a later ML phase on top of rule-based tiers (Section 13.2) |
| Virtuagym | Multi-location studios; coaching and member app | Multi-branch configuration and member app (Sections 3, 13) |
| Book4Time | Hotel, resort and thermal spa booking | Thermal circuits, hotel PMS posting (Sections 9.6, 10) |
| Fresha | Salon / spa booking with bookable shared resources | Shared-capacity resources for saunas and rooms (Section 10.2) |
| CourtReserve | Court booking for tennis / pickleball / padel clubs; member and guest costs; prime-time rules; guest and drop-in tracking with waivers | Customer-type rate cards, guest fees, prime-time limits, guest waivers (Section 11.3) |
| ClubSpark | Tennis club and court booking | Simple peak / off-peak bands with member and guest pricing on top (Section 11.3) |
| Jonas Club, Skedda, Lemon Booking, Activity Messenger | Club court booking with rules by member status; member / non-member / junior / senior rates; seasonal pricing | Booking rules by membership category, concession rate cards, seasons (Section 11.3) |
| Swim-school and aquatics platforms (Omnify, Shlott, SwimKit, Amilia, Jonas Leisure) | Lane booking, pool zones, capacity per lane, lesson levels, waitlists, make-up lessons, lifeguard rotas | Pool lanes and zones, lessons, lifeguard roster (Section 11.5) |
| Playo, Hudle (India) | Consumer venue booking for turf, cricket, badminton, swimming; split payment; recurring slots; find-players meetups; venue partner app with GST and UPI | Split payment, open play, recurring bookings, optional channel sync (Sections 11.2, 11.4, 11.7) |
| India gym products (e.g. MyGymDesk, Easy Gym Software, Torzil) | GST billing, UPI AutoPay, Razorpay, WhatsApp automation, eSSL / ZKTeco biometrics, QR check-in | GST, UPI AutoPay, official WhatsApp API, eSSL / ZKTeco adapters, QR fallback (Sections 5, 12) |

**Industry practices confirmed by the research and added in v2.0:**

- Spa scheduling is resource allocation: a booking must hold the therapist and the room (and equipment) together.
- Thermal facilities are sold by capacity per slot (seat quota and slot frequency), with capacity reduced for cleaning or repair.
- Waitlists, deposits and cancellation fees are the standard tools against no-shows.
- Freeze policies differ widely: some clubs charge a nominal freeze fee and capture reasons (medical, travel, work). This BRD makes both configurable.
- Retention uses risk tiers from visit-frequency drops and payment failures, plus automated triggers – while keeping personal follow-up by staff.
- Sports venues price by customer type and time band (peak / off-peak / weekend / season) and add guest fees on top; members get a longer booking window.
- India venue apps made split payment, recurring weekly slots and find-players features standard for team sports.
- Pools are managed by lane and zone capacity, with lifeguard rotas and lesson levels; ratios must come from local regulation.
- Common sauna guidance: about 15 minutes per session for healthy adults (shorter for steam), age limits, medical advice for pregnancy and heart conditions, and regular cleaning plans.

# Appendix B. Research Sources (accessed 29 Nov 2026)

- G2 – Best gym management software: https://learn.g2.com/best-gym-management-software
- Capterra – Gym management software: https://www.capterra.com/gym-management-software/
- Gymdesk – Best gym management software 2026: https://gymdesk.com/blog/best-gym-management-software
- Glofox – Best gym management software 2026: https://www.glofox.com/blog/best-gym-management-software/
- Glofox – AI churn prediction: https://www.glofox.com/blog/ai-churn-prediction/
- Virtuagym – Fitness studio software compared: https://business.virtuagym.com/blog/best-fitness-studio-software/
- Zenoti – Spa management software: https://www.zenoti.com/spa-management-software
- Zenoti – Day spa software: https://www.zenoti.com/spa-management-software/day-spa
- Zenoti – AI member retention for gyms: https://www.zenoti.com/thecheckin/ai-member-retention-for-gyms
- Mindbody – Booking and scheduling software for spas: https://www.mindbodyonline.com/business/education/blog/booking-and-scheduling-software-spas
- Book4Time – Thermal spa booking: https://book4time.com/thermal-spas
- Stay – Thermal circuit booking set-up: https://help.stay-app.com/en/knowledge/how-to-set-up-the-pro-booking-system-for-a-thermal-circuit-book-mode
- Fresha – Bookable resources: https://www.fresha.com/blog/fresha-bookable-resources-feature
- SplitForms – Spa booking software: https://splitforms.com/booking/spa-booking-software
- GymMaster – Membership hold policy best practices: https://www.gymmaster.com/blog/club-membership-hold-policies-best-practices/
- Host Merchant Services – Membership freezes and proration: https://hostmerchantservices.com/2026/04/membership-freezes-and-proration/
- WellnessLiving – AI churn risk predictor: https://www.wellnessliving.com/blog/?p=17334
- NCCEH – Rapid review: health and safety hazards in saunas: https://ncceh.ca/resources/evidence-briefs/rapid-review-health-and-safety-hazards-saunas
- Healthline – How long to stay in a sauna: https://www.healthline.com/health/how-long-in-a-sauna
- Human Kinetics – Sauna, steam room and whirlpool operating standards: https://us.humankinetics.com/blogs/excerpt/maintain-health-fitness-facility-sauna-steam-room-and-whirlpool-operating-standards
- TechJockey – MyGymDesk: https://www.techjockey.com/detail/mygymdesk
- Easy Gym Software India: https://easygymsoftware.com/india
- Capterra India – Torzil: https://www.capterra.in/software/1239230/Torzil-Gym-Fitness-Studio-Management-Software
- CourtReserve – Booking settings and costs: https://help.courtreserve.com/en/articles/4437803-booking-settings-costs
- CourtReserve – Features: https://courtreserve.com/features/
- CourtReserve – Prime times: https://intercom.help/courtreserve/en/articles/5138725-booking-settings-prime-times
- ClubSpark (Tennis Australia support): https://support.tennis.com.au/?p=661
- Jonas Club – Court booking: https://jonasclub.com/Software/Modules/Court_Booking
- Skedda – Tennis court booking: https://www.skedda.com/home/tennis-court-booking-system
- Lemon Booking – Sports facility booking: https://lemonbooking.com/en-US/solutions/sports-facility-booking-system
- Activity Messenger – Multi-sport court bookings: https://activitymessenger.com/blog/simplify-court-bookings-for-tennis-pickleball-multi-sport-clubs/
- Omnify – Swimming pools: https://www.getomnify.com/industry/swimming-pools
- Shlott – Swimming clubs: https://www.shlott.com/swimming-clubs
- SchedulingKit – Swim school booking software: https://schedulingkit.com/hub/scheduling/best-swim-school-booking-software
- Playo – Guide: https://blog.playo.co/playo-a-complete-guide-into-how-to-use-it-2020
- Hudle – App Store listing: https://apps.apple.com/app/id1380053168
- Hudle – List your sports venue: https://hudle.in/list-your-sports-venue
