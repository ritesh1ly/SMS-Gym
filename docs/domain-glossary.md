# Domain Glossary – Gym, Spa, Sauna & Sports Arena Platform

| Item | Detail |
|---|---|
| Document | Ubiquitous-language glossary (BMAD Phase 1 – Analysis) |
| Date | 30 Nov 2026 · Status: Draft |
| Source | [docs/brd.md](brd.md) BRD v3.0 |

**How to use.** These terms are the shared language for code, APIs, events, UI and tests. Use them exactly. The **Source** column gives the BRD section, or marks the term **NEW** when the analyst added it to fill a gap. NEW terms need PM/Owner confirmation.
**Module** gives the suggested owning bounded context from the build prompt, Part A. The architect will confirm it.

---

## 1. Terms defined in BRD 1.5 (verbatim meaning, clarified)

| Term | Meaning | Source | Module |
|---|---|---|---|
| Member | A customer holding (or having held) a subscription. Identified by a unique Member ID. | BRD 1.5 | member |
| Subscription | An instance of a Plan bought by a member, with start date, end date, status and price. | BRD 1.5 | subscription |
| Plan / Product | A configurable template (duration, price, rules) from which subscriptions are sold. | BRD 1.5 | catalog |
| Leave (Freeze) | A member-requested period during which gym access is blocked. If the plan is eligible, the subscription end date is extended. | BRD 1.5, 7 | leave |
| Extension | Days added to a subscription end date. Types: leave extension (rule-based), goodwill extension (discretionary) and compensation extension (bulk, BRD 8.1). | BRD 1.5, 8.1 | subscription |
| Hard cap | The latest possible end date of a subscription, including all extensions (e.g. yearly plan = start + 15 months − 1 day). See GAP-07 on days vs months. | BRD 1.5, 8.2 | subscription |
| Day voucher | A virtual unit in the Flexi Yearly (day-wallet) plan. One voucher is used per calendar day of attendance. | BRD 1.5, 6.6 | subscription |
| Primary member | The payer and account owner of a Family plan. Receives OTPs for leave and plan changes. | BRD 1.5, 6.3 | member / subscription |
| Dependant | Any member on a Family plan other than the primary member. | BRD 1.5, 6.3 | member |
| FAR / FRR | False Accept Rate / False Reject Rate – biometric accuracy measures. | BRD 1.5 | device-integration |
| PAD / Liveness | Presentation Attack Detection – detecting spoofs such as photos, videos, masks or fake fingers (ISO/IEC 30107-3). | BRD 1.5, 5.1 | device-integration |
| Resource | Anything that must be free for a booking: therapist, treatment room, couples room, equipment, sauna seat. | BRD 1.5 | spa / thermal / arena |
| Buffer time | Configured time before or after a spa service for set-up, cleaning or room turnover. It blocks both the room and the therapist. | BRD 1.5, 9.1 | spa |
| Thermal facility | Sauna, steam room, infrared sauna, ice bath, plunge pool, hot tub or a combined thermal circuit. | BRD 1.5, 10.1 | thermal |
| RevPATH | Revenue per available treatment hour – the standard spa productivity KPI. | BRD 1.5, 14.2 | reporting |
| Bookable unit | The smallest thing a customer can book in the arena: a badminton court, a cricket net, a turf half, a pool lane, a whole pool. | BRD 1.5, 11.1 | arena |
| Parent / child resource | A space that can be booked whole or in parts (full turf vs two halves; full pool vs lanes). Booking one blocks the overlapping others. | BRD 1.5, 11.1 | arena |
| Pay-as-you-go (PAYG) | A non-member who books and pays per slot without a membership. | BRD 1.5, 11.3 | arena / member |
| Rate card | Price table for a bookable unit by customer type, time band and season. | BRD 1.5, 11.3 | catalog / arena |
| Entitlement | What a plan includes: gym access, N sauna sessions per month, spa discount %, service credits, sports hours, guest passes. | BRD 1.5, 6.7 | catalog |
| Anti-passback | Rule that stops a credential from being used to enter twice without an exit in between. | BRD 1.5, 5.2 | access-control |

## 2. Organisation, configuration and access (RBAC)

| Term | Meaning | Source | Module |
|---|---|---|---|
| Platform | The SaaS vendor level. Holds defaults, device models, message templates and tax rules. | BRD 3 | tenant-config |
| Tenant | One customer business (e.g. a gym chain) with its own branding, GSTIN, plans, policies and staff. | BRD 3 | tenant-config |
| Branch | A physical site of a tenant, with its own hours, time zone, devices and gate rules. | BRD 3, 16 | tenant-config |
| Configuration level | Where a parameter is set: platform → tenant → branch → plan (→ facility / service / sport). A lower level may override a higher one only where the parameter allows it. | BRD 3, 3.1 | tenant-config |
| Configuration parameter | A named, validated, default-valued setting from the configuration catalogue. | BRD 3.1 | tenant-config |
| Effective-dated value | NEW. A configuration value with a "valid from" date, so a policy change does not rewrite history. | NEW (build prompt EPIC-02) | tenant-config |
| Permission | An atomic right, e.g. `member.create`, `leave.approve`, `goodwill.grant`. | BRD 2.2 | identity-access |
| Role | A named bundle of permissions. The Owner can create custom roles. | BRD 2.2 | identity-access |
| Scope | Where a permission applies: tenant, branch(es) or own records. Legend in BRD 2.3: F, B, L, O, R. | BRD 2.2, 2.3 | identity-access |
| Approval limit | A per-role numeric limit (e.g. goodwill days, discount %, refund amount). Above it, a request needs approval from a higher role. | BRD 2.2, 3.1 | identity-access |
| Segregation of duties (SoD) | The person who raises an above-threshold grant cannot also approve it. | BRD 2.2 | identity-access |
| Masked data | Mobile number, ID numbers and biometrics hidden from roles that lack the specific permission. | BRD 2.2 | identity-access |
| Support access | Time-boxed, audited access by a Platform Admin to tenant data for support. | BRD 2.1 | identity-access / audit |
| Audit log | Immutable record of who, what, when, before/after and device/IP for every create/update/delete, override, refund, manual check-in and extension. Kept 7 years. | BRD 2.2, 16 | audit |

## 3. Member and registration

| Term | Meaning | Source | Module |
|---|---|---|---|
| Customer | NEW. Umbrella term for any person or organisation that buys: member, member's guest, PAYG player, corporate / academy account. Needed because "Member" in BRD 1.5 only means a subscription holder. | NEW (GAP-48) | member |
| Member ID | Unique, system-generated identifier of a member. | BRD 4.1 | member |
| Member status | Prospect → Active → Expired / Inactive → Archived; also Blacklisted (Owner only, with reason). | BRD 4.2 | member |
| PAR-Q | Physical Activity Readiness Questionnaire – health declaration (conditions, injuries, medication, pregnancy, allergies, BP/heart). | BRD 4.1 | member |
| KYC-lite | ID type and last 4 digits only (Aadhaar masked, PAN, DL); optional document image. | BRD 4.1 | member |
| Consent | A recorded, purpose-specific permission: T&C and waiver, biometric, marketing per channel, photo use. | BRD 4.1, 16 | member |
| Guardian | Adult who consents (via OTP) for a minor (age < 18). | BRD 4.1 | member |
| Minor | Member under 18. Needs guardian name, mobile and OTP consent. Minimum joining age defaults to 14. | BRD 4.1, 4.2 | member |
| Duplicate | A possible second record for the same person, found by mobile, name + DOB, or biometric 1:N search. It is flagged, never merged silently. | BRD 4.2 | member |
| Blacklisted | Member barred from entry by the Owner, with a reason. | BRD 4.2 | member |
| Data Principal / Data Fiduciary | NEW. DPDP Act terms: the member (person) and the tenant (business) responsible for the data. The platform vendor acts as Data Processor. | NEW (DPDP Act 2023) | member / audit |

## 4. Catalogue, plans and subscriptions

| Term | Meaning | Source | Module |
|---|---|---|---|
| Plan type | Weekly, monthly, quarterly, half-yearly, yearly, flexi day-pack, flexi yearly (day-wallet), family. | BRD 6.2 | catalog |
| Plan category | Grouping used for the "one active subscription per member per category" rule (e.g. gym, sauna-only, sports-only). *Undefined in the BRD – see GAP-21.* | BRD 6.1 | catalog |
| Price version | A dated price of a plan. Existing subscriptions keep the price they bought at. | BRD 6.1 | catalog |
| Joining (admission) fee | Optional one-time fee per plan. | BRD 6.1 | catalog |
| Validity | Duration of a plan in calendar months or days. Month-end rule applies (BRD 6.2). | BRD 6.2 | catalog |
| Leave eligible | Plan flag allowing leave. Default: quarterly and above, and family. | BRD 3.1, 7.2 | catalog |
| Max total extension | Cap on leave + goodwill extension days per plan (yearly 90, half-yearly 45, quarterly 21). Defines the hard cap. | BRD 3.1, 6.2 | catalog |
| Subscription status | Draft → Pending payment → Active (or Scheduled if future start) → On leave → Active → Expired; also Grace, Suspended, Cancelled, Refunded. | BRD 6.1 | subscription |
| Scheduled (subscription) | Paid subscription with a future start date (e.g. a stacked renewal). The gate engine calls this "Not started" – see GAP-26. | BRD 5.2, 6.1 | subscription |
| Stacking | Early renewal queued to start the day after the current end date. | BRD 6.1 | subscription |
| Upgrade (pro-rata) | Move to a longer plan with credit for unused days. Downgrade only at renewal. | BRD 6.1 | subscription |
| Grace period | Days after expiry when entry is allowed with a warning and dues are created. Default 0. | BRD 3.1 | subscription |
| Suspended | Subscription blocked by the business (e.g. non-payment). *Trigger not defined – see GAP-27.* | BRD 5.2, 6.1 | subscription |
| Non-transferable | A subscription is bound to one member ID and biometric identity. It is never transferred. | BRD 6.1 | subscription |
| Family plan | Quarterly / half-yearly / yearly plan for a primary member plus dependants (2–4 people). All share one start and end date. | BRD 6.3 | catalog / subscription |
| Member replacement | Removing or adding a family member mid-term. Owner/Manager only, once per term, optional fee. Not a transfer. | BRD 6.3 | subscription |
| Flexi day-pack | N visits within a validity window. One visit is used on the first check-in of a calendar day. | BRD 6.4 | subscription |
| Visit | One unit of a flexi day-pack, used on the first check-in of a calendar day. | BRD 6.4 | subscription |
| Day-wallet (Flexi yearly) | Plan where a prepaid value buys day vouchers (₹18,000 ÷ ₹50 = 360). The plan lasts while vouchers remain, within an outer validity. | BRD 6.6 | subscription |
| Outer validity | Final date after which unused vouchers or visits lapse (day-wallet default 24 months). | BRD 3.1, 6.6 | subscription |
| Top-up | Buying more day vouchers before or after the wallet ends. | BRD 6.6 | subscription / billing |
| Lapsed voucher | A voucher unused at outer validity. Recognised as revenue at expiry. | BRD 6.6 | subscription / billing |
| Family Wallet plan | Shared day-wallet for a family. Mentioned but *not defined* – see GAP-19. | BRD 6.6 | catalog |
| Bundle | A plan combining entitlements across business lines (e.g. "Wellness Gold"). | BRD 6.7 | catalog |
| Service credit | Entitlement to a service (e.g. 1 massage / month). Unused credits expire or roll over one month (configurable). | BRD 6.7 | catalog |
| Paid add-on extension | Extra time sold as a separate product (e.g. +1 month). Outside the hard cap only if the Owner configures it. | BRD 6.5 | catalog / subscription |
| Sport-only / spa-only / sauna-only membership | Plan for non-gym customers (e.g. Badminton Club, Swim Membership). | BRD 6.7 | catalog |

## 5. Leave (freeze) and extensions

| Term | Meaning | Source | Module |
|---|---|---|---|
| Leave request | A member's request for a continuous leave period, confirmed by OTP. | BRD 7.2 | leave |
| Minimum continuous leave | Shortest allowed leave and shortest absence that earns an extension (default 14 days). | BRD 3.1, 7.2 | leave |
| Leave status | Pending OTP, Scheduled, Active, Completed, Cancelled by member, Cancelled by entry, Cancelled by staff. | BRD 7.4 | leave |
| Leave channel | Member app/portal, front desk (OTP to member), kiosk (optional). | BRD 7.3 | leave |
| Leave reason | Medical, travel, work, personal (configurable). Medical may need a document. | BRD 3.1, 7.2 | leave |
| Freeze fee | Optional fee per leave or per month (default ₹0). | BRD 3.1, 7.2 | leave / billing |
| Gate-on-leave rule | On a gym scan during Active leave: deny, show a message, cancel the leave only after OTP confirmation (default). Alternative: auto-cancel on the first scan. | BRD 7.5, Q3 | access-control / leave |
| Cancelled by entry | Leave cancelled because the member (or any family member) chose to enter the gym. | BRD 7.4, 7.7 | leave |
| Days absent | Calendar days from leave start to the earliest of: leave end, cancellation date − 1, or the day before any family entry. | BRD 8.2 | leave |
| Leave extension | System extension equal to days absent, if ≥ the minimum continuous leave. | BRD 8.1, 8.2 | subscription |
| Goodwill extension | Discretionary extension with a mandatory reason code, within the role limit; Owner approval above it. | BRD 8.1, 8.3 | subscription |
| Compensation extension | Bulk extension by the Owner for gym-side closures, applied to all active subscriptions of a branch. | BRD 8.1 | subscription |
| Extension ledger | Append-only list of extension entries (type, days, source, approved by). The end date is derived from it, never edited directly. | BRD 8.2 | subscription |
| Remaining extension capacity | Hard cap minus current end date (in days). Shown before each approval. | BRD 8.4 | subscription |
| Cap override | Owner-only, audited permission to exceed the hard cap with goodwill. | BRD 8.3 | subscription |

## 6. Attendance, access control and devices

| Term | Meaning | Source | Module |
|---|---|---|---|
| Check-in method | Face, fingerprint, RFID/NFC card or band, dynamic QR, manual. | BRD 5.1 | access-control |
| Gate decision | Allow / Deny / Allow-with-warning for a scan, made in < 1 s by a fixed rule order (identify → staff/member → subscription → leave → plan rules → flags → anti-passback/debounce → actuate). | BRD 5.2 | access-control |
| Reason code | Machine-readable cause of a decision (e.g. `ON_LEAVE`, `EXPIRED`, `DUES`, `NO_MATCH`). | BRD 5.2, 5.3 | access-control |
| Zone | NEW (named in BRD 7.2 as "zone-based access"). An area with its own door/turnstile and entry rules: gym floor, thermal area, arena, pool, spa. Entry to arena or pool zones does not cancel gym leave. | BRD 7.2, 11.2, 11.8 | access-control |
| Manual check-in | Staff-entered entry with a reason code, staff ID and optional photo. Reported as an exception KPI. | BRD 5.1 | access-control |
| Debounce | Window (default 2 min) in which repeat scans are ignored. | BRD 3.1, 5.3 #10 | access-control |
| Auto check-out | System check-out at branch closing time when no exit punch exists, flagged "system closed". | BRD 3.1, 5.3 #11 | access-control |
| Tailgating | Two people passing on one scan. | BRD 5.3 #12 | access-control |
| Buddy punching | One person using another's credential or subscription. | BRD 5.3 #6 | access-control |
| Dynamic QR | Signed QR in the member app that rotates every 30 s, so screenshots cannot be reused. | BRD 5.1 | access-control |
| Biometric template | Encoded features of a face or fingerprint (not the raw image). Encrypted and never exportable. Clashes with "message template" – see §10. | BRD 2.2, 5.3 #18 | device-integration |
| Enrolment | Capturing a person's biometrics (2 fingers + face), with quality check and 1:N de-duplication. | BRD 5.1, 5.3 #5, US-01 | device-integration |
| 1:1 / 1:N matching | Verification against one claimed identity vs identification against all enrolled people. | BRD 5.3, 5.4 | device-integration |
| Match score / threshold | Similarity score from the matcher and the configured accept level. Can be raised for flagged look-alikes. | BRD 5.2, 5.3 #4 | device-integration |
| NFIQ 2 | NIST fingerprint image quality score used at enrolment. | BRD 5.1, 5.4 | device-integration |
| Adaptive enrolment | Refreshing face templates from successful matches (configurable). | BRD 5.3 #2 | device-integration |
| Device adapter | Vendor-neutral layer that maps vendor events to one internal event: {device_id, person_id, method, match_score, liveness, timestamp, direction}. | BRD 5.4 | device-integration |
| Device simulator | Software device that speaks an adapter protocol and emits scripted events for every BRD 5.3 edge case. | BRD 5.4 | device-simulator |
| Offline whitelist | Local list on the device or edge of who may enter, with status and validity. Used when offline (default max 24 h). | BRD 5.3 #7 | device-integration |
| Event replay / sync | Upload of queued offline events with their original timestamps. | BRD 5.3 #7, US-07 | device-integration |
| Clock drift | Device time differs from server time. Above 60 s, server time is used and the event is flagged. | BRD 5.3 #9 | device-integration |
| Edge gateway | NEW (build prompt). Branch-side service that talks to devices, holds the whitelist and syncs with the cloud. | Build prompt Part A | device-integration |
| PUSH / ADMS | ZKTeco/eSSL HTTP protocol in which devices push events to a server. | BRD 5.4 | device-integration |
| ISAPI | Hikvision HTTP API for devices. | BRD 5.4 | device-integration |
| Staff shift / roster | Planned working time per branch. Lateness, early leaving and overtime are measured against it (tolerance default 10 min). | BRD 5.5 | staff |

## 7. Spa and thermal

| Term | Meaning | Source | Module |
|---|---|---|---|
| Service | A spa treatment with category, duration options, price per duration, GST, buffers, add-ons and required resources. | BRD 9.1 | spa |
| Add-on | Optional extra on a service (hot stones, aromatherapy) or on a booking (lights, equipment). | BRD 9.1, 11.3 | spa / arena |
| Appointment | A booking that locks therapist + room + equipment together. Statuses: Booked → Confirmed → Checked-in → In service → Completed → Paid; or Cancelled / Late cancel / No-show. | BRD 9.2 | spa |
| Couples / group booking | Linked appointment for 2+ clients with 2+ therapists in one room at the same start time. | BRD 9.2 | spa |
| Itinerary | Multi-service sequence scheduled back to back across resources (e.g. sauna → massage → facial). | BRD 9.2 | spa |
| Gap reduction | Offering nearby times to avoid unsellable gaps in diaries. | BRD 9.2 | spa |
| Waitlist | Queue for a full slot. On cancellation, waitlisted clients are notified and the first to confirm/pay wins. | BRD 9.2, 11.2 | spa / arena |
| Deposit | Part payment at online booking (0–50% by service and client type). | BRD 3.1, 9.2 | spa / billing |
| Card on file | Stored payment method used to charge fees. *Feasibility under RBI rules is a QUESTION – see GAP-40.* | BRD 9.2, Q15 | billing |
| Late cancel / No-show | Cancellation inside the window (default 24 h) / not arriving. Incurs a fee or package-session forfeit. | BRD 3.1, 9.2 | spa |
| Intake form | Digital consultation form, e-signed, refreshed every 12 months. | BRD 9.3 | spa |
| Contraindication | Health flag that warns about, or blocks, a service until a manager overrides. | BRD 9.3 | spa |
| Treatment notes (SOAP) | Clinical-style notes visible to therapists and the Spa Manager; the member sees a summary. | BRD 9.3 | spa |
| Commission | Therapist earnings rule: % of service, flat, retail %, tiered targets. Tips are recorded separately. | BRD 9.4 | staff |
| Utilisation | Booked hours ÷ available hours (therapist, room, court). | BRD 9.4, 14.2 | reporting |
| Package / series | N sessions of a service sold at a discount with a validity; one session used per completed appointment. | BRD 6.7 | catalog |
| Gift card / voucher | Fixed-value or service-specific code with validity and partial redemption. Different from a day voucher – see §10. | BRD 6.7 | billing |
| Retail product | Physical product sold with barcode, stock and GST. | BRD 9.5 | billing (POS) |
| Seat quota | Capacity per thermal slot; members book a seat, not a room. | BRD 10.2 | thermal |
| Walk-in hold-back | Share of thermal capacity kept for members without a booking (e.g. 30%). | BRD 10.2 | thermal |
| Gender policy / time band (thermal) | Male, female or mixed time bands per facility. | BRD 10.1 | thermal |
| Session timer | Maximum continuous session (sauna 15 min, steam 12 min). Alerts the member and attendant. | BRD 3.1, 10.2 | thermal |
| Safety declaration | Yearly sauna health declaration with a "consult your doctor" acknowledgement. | BRD 10.3 | thermal |
| Medical clearance | Flag needed before access when a declaration or PAR-Q item is positive. | BRD 5.2, 10.3 | member / thermal |
| Cleaning / temperature log | Attendant checklist at an interval (default 2 h). Missed or out-of-range entries raise alerts. | BRD 10.3 | thermal |
| Incident | Recorded safety event (fainting, burns, slips) with people, action and photos. Reported to the Owner. | BRD 10.3, 11.5 | thermal / arena |

## 8. Sports arena and pool

| Term | Meaning | Source | Module |
|---|---|---|---|
| Venue model | Branch → Sport → Facility → Bookable unit. | BRD 11.1 | arena |
| Sport | Configurable activity (cricket, badminton, swimming, pickleball…). | BRD 11.1 | arena |
| Facility | Physical space with attributes (indoor/outdoor, surface, floodlights, capacity, rules). | BRD 11.1 | arena |
| Layout | NEW. One configuration of a multi-sport hall (e.g. 1 basketball court or 4 badminton courts). Booking one layout blocks the others. | BRD 11.1 | arena |
| Slot | A bookable time interval of a unit (length per facility, plus optional changeover buffer). | BRD 3.1, 11.2 | arena |
| Slot hold | Atomic temporary reservation while payment is pending. Unpaid holds expire after 10 min. | BRD 11.2 | arena |
| Booking types | Single, consecutive, recurring weekly, block (academy / tournament / corporate / school), maintenance block, weather block. | BRD 11.2 | arena |
| Booking window | How far ahead a customer type can book (members 14 days, PAYG 7 days). | BRD 3.1, 11.2 | arena |
| Prime time | Peak slots with per-person limits (max 1 per day). | BRD 3.1, 11.2 | arena |
| Organiser | The customer who makes an arena booking and can add players and guests. | BRD 11.2 | arena |
| Player list | Members, members' guests and non-members on a booking; checked against capacity. | BRD 11.2 | arena |
| Member's guest | Person added to a booking by a member. Pays a guest fee per head and signs a waiver via an OTP link. | BRD 11.3 | arena |
| Open play | Booking marked open for others to join by skill level and pay their share. | BRD 11.2 | arena |
| Split payment | Each player pays a share through a link while the slot is held (default 2 h). Unpaid → organiser pays the rest, or the booking is released. | BRD 11.4 | billing / arena |
| Customer type | Member with sports entitlement, member without, member's guest, PAYG, concession (junior/senior/student), corporate/academy/school. | BRD 11.3 | catalog |
| Time band | Off-peak, peak, weekend, public holiday. | BRD 11.3 | catalog |
| Season | Date range with its own pricing or availability (e.g. outdoor pool in summer). | BRD 11.1, 11.3 | catalog |
| Concession | Reduced rate for junior / senior / student, with proof at first visit. | BRD 11.3 | catalog |
| Hour pack | Prepaid package of court hours or net sessions with validity (e.g. 10 h in 90 days). | BRD 11.4 | catalog |
| Lighting surcharge | Extra charge for floodlit outdoor courts after a set time (default 18:30). | BRD 3.1 | catalog |
| Late arrival release | Booking marked no-show if not checked in within 15 min of start; the slot can be resold. | BRD 3.1, 11.2 | arena |
| Weather closure | Staff-declared closure of an outdoor unit; unused time credited pro rata. | BRD 3.1, 11.8 | arena |
| Wallet credit | Stored credit from refunds or weather closures. Different from the day-wallet – see §10. | BRD 3.1, 11.4 | billing |
| Lane | Child unit of a pool, with capacity (default 6 for lap swim) and a speed class. | BRD 3.1, 11.5 | arena |
| Depth zone | Pool area by depth. Deep water needs a swim-competency flag. | BRD 11.5 | arena |
| Swim competency | Flag allowing deep-water access. | BRD 11.5 | member / arena |
| Lifeguard band | Occupancy range that needs a minimum number of lifeguards on duty (e.g. 2 lifeguards → 60 swimmers). | BRD 3.1, 11.5, US-14 | arena |
| Water-quality log | pH, free chlorine, temperature and clarity readings at an interval (default 2 h). | BRD 3.1, 11.5 | arena |
| Coaching batch | Recurring group class for a sport with a coach, a court block, capacity and fees. | BRD 11.6 | academy-events |
| Make-up lesson | Replacement lesson for a missed swim class. | BRD 11.5 | academy-events |
| Tournament / league | Competition with registration, teams, fixtures, court allocation and results (Phase 2). | BRD 11.6 | academy-events |
| Channel / aggregator | Third-party sales channel (Playo, Hudle) that must stay in inventory sync (Phase 2). | BRD 11.7 | arena |

## 9. Billing, notifications, CRM and reporting

| Term | Meaning | Source | Module |
|---|---|---|---|
| Invoice | GST-compliant bill with GSTIN, SAC, tax split and a per-financial-year number. | BRD 12.1 | billing-payments |
| Credit note | Document reversing all or part of an invoice (e.g. a refund). | BRD 12.1 | billing-payments |
| GSTIN | Goods and Services Tax Identification Number (one per state registration). | BRD 12.1 | tenant-config |
| SAC / HSN | Services Accounting Code / Harmonised System of Nomenclature code on invoice lines. | BRD 12.1 | billing-payments |
| CGST / SGST / IGST | Central + State GST (intra-state) or Integrated GST (inter-state). | BRD 12.1 | billing-payments |
| Financial year (FY) | Indian FY, 1 April – 31 March. Invoice series restart each FY. | BRD 12.1 | billing-payments |
| Dues | Outstanding amount owed by a customer. Shown at the gate and front desk. | BRD 12.1 | billing-payments |
| Dues ageing | Dues grouped by age band (0–30, 31–60, 60+ days). | BRD 14.2 | reporting |
| Part payment / instalment | Paying a sale in more than one payment. | BRD 12.1 | billing-payments |
| UPI AutoPay / e-mandate | Recurring debit authorised once by the customer (UPI or card/NACH). | BRD 12.1 | billing-payments |
| Payment link | Gateway-hosted URL to pay a specific amount. | BRD 12.1 | billing-payments |
| Cash closing | Daily reconciliation of cash per receptionist, with variance. | BRD 12.1 | billing-payments |
| Expense | Branch cost (rent, salary, utilities, equipment, maintenance, marketing) used for the P&L. | BRD 12.1 | billing-payments |
| Deferred revenue | Money collected but not yet earned (active subscriptions, wallet balances, packages, gift cards). Recognised over time or on use. | BRD 6.6, 14.2 | billing / reporting |
| Coupon / discount | Price reduction with validity and usage limits; above-limit discounts need approval. | BRD 12.1, 2.3 | billing-payments |
| OTP | One-time password: 6 digits, valid 5 min, 3 attempts, resend after 30 s, max 3 resends per hour. | BRD 3.1 | notification |
| DLT | TRAI Distributed Ledger Technology platform where SMS entities, headers (sender IDs) and content templates must be registered. | BRD 12.2 | notification |
| Message template | Pre-approved SMS (DLT) or WhatsApp text with variables. Clashes with "biometric template" – see §10. | BRD 12.2 | notification |
| Reminder schedule | Offsets around expiry (T-15 … T+7) at which reminders are sent. | BRD 3.1, 12.2 | notification |
| Lead | Prospect enquiry. Stages: New → Contacted → Tour booked → Trial → Converted / Lost. | BRD 13.1 | crm-retention |
| Trial pass | Short free access (1 or 3 days), one per mobile number. | BRD 13.1 | crm-retention |
| At-risk tier | Low / Medium / High risk of churn from rule-based signals. | BRD 3.1, 13.2 | crm-retention |
| Inactive (at-risk) threshold | Days without a visit that trigger a retention action (default 10). Clashes with the member status "Inactive" – see §10. | BRD 3.1 | crm-retention |
| NPS | Net Promoter Score feedback. | BRD 13.2 | crm-retention |
| LTV / ARPM | Member lifetime value / average revenue per member. | BRD 14.2 | reporting |
| Churn rate / retention cohort | Share of members lost in a period / survival of joiners over 3, 6 and 12 months. | BRD 14.2 | reporting |
| Owner dashboard | Real-time summary of today's operations and finance. | BRD 14.1 | reporting |
| Read model | NEW (build prompt Part G). Report-optimised data built from module events. | Build prompt Part G | reporting |

## 9a. Platform packaging and licensing (PO-DIR-01)

| Term | Meaning | Source | Module |
|---|---|---|---|
| Platform Core | Capabilities included in every licence: configuration, identity/RBAC/audit, customer registry, access control, billing, notifications, member portal, core dashboard. | PO-DIR-01 | (all core modules) |
| Product line | A separately sold package: **Gym**, **Spa** or **Sports Arena**. | PO-DIR-01 | licensing (NEW) |
| Add-on | An optional package attached per location: Thermal, Pool & aquatics, Academies & events, CRM & retention, Advanced analytics, extra device brand, integrations. | PO-DIR-01 | licensing |
| Location | The client site we license. Same as **Branch** in BRD 3; "location" is used in commercial documents, "branch" in operations. | PO-DIR-01, BRD 3 | tenant-config |
| Licence | The right for a tenant to use one product line or add-on at one location, with tier, dates, price and state. | PO-DIR-01 | licensing |
| Licence tier | Size band of a licence (S/M/L) measured by a metric: active members (Gym), treatment rooms (Spa), bookable units (Arena). | PO-DIR-01 (ASSUMPTION) | licensing |
| Licence state | Trial, Active, Grace, Restricted, Suspended, Terminated. | PO-DIR-01 | licensing |
| Three-gate rule | A capability is available at a location only when it is **licensed** (vendor), **enabled** (tenant) and **configured** (facilities exist). | PO-DIR-01 | licensing / all modules |
| Capability | A switchable unit of product behaviour (module, feature, zone, report) that the product catalogue maps to lines and add-ons. | PO-DIR-01 | licensing |
| Product catalogue (platform) | The vendor's list of lines, add-ons and usage items with prices. Not the same as the tenant's **plan catalogue** (BRD 6) – see §10. | PO-DIR-01 | licensing |
| Usage metering | Counting licence metrics and usage items per location (members, rooms, units, devices, messages). | PO-DIR-01 | licensing |
| Feature flag | Technical switch for rollout (e.g. Phase 1.5 features). Separate from licences; both must allow a capability. | Build prompt Part H, LIC-14 | platform |
| Contract | The commercial agreement between the vendor and a tenant that groups that tenant's licences. | PO-DIR-01 | licensing |

## 10. Ambiguous or overloaded terms – use the qualified name

| Overloaded word | Meanings found in BRD | Rule for our artifacts |
|---|---|---|
| **Template** | Biometric template (5.3) vs message template (12.2) | Always write **biometric template** or **message template** |
| **Wallet** | Day-wallet plan (6.6) vs refund / wallet credit (11.4) vs Family Wallet (6.6) | **Day-wallet** for the plan; **credit wallet** for stored refunds |
| **Voucher** | Day voucher (6.6) vs gift voucher (6.7) | **Day voucher** vs **gift card** |
| **Package** | Spa package / series (6.7) vs arena hour pack (11.4) | **Service package** vs **hour pack** |
| **Inactive** | Member status (4.2) vs at-risk "inactive" threshold (3.1) | Member status **Inactive**; CRM signal **days since last visit** |
| **Member** | Subscription holder (1.5) vs any customer incl. PAYG | **Member** only for subscription holders; **Customer** for all |
| **Scheduled / Not started** | Subscription status (6.1) vs gate step 3 term (5.2) | Use **Scheduled** everywhere |
| **Grace / In grace** | 6.1 vs 5.2 | Use **Grace** |
| **Leave** | Member freeze (7) vs staff leave (5.5) vs therapist leave (2.3) | **Member leave (freeze)** vs **staff leave** |
| **Block** | Block booking (11.2) vs blocking entry (5.2) | **Block booking** only for arena reservations |
| **Session** | Sauna session (10.2) vs pool session type (11.5) vs login session | Qualify: **thermal session**, **pool session**, **login session** |
| **Credit** | Service credit (6.7) vs wallet credit (11.4) vs credit note (12.1) vs credit terms (11.3) | Always qualify |
| **Catalogue / Product** | Tenant's plan catalogue and "Plan / Product" (BRD 1.5, 6) vs vendor's product catalogue of lines and add-ons (PO-DIR-01) | **Plan catalogue** (what a gym sells to members) vs **platform product catalogue** (what we sell to gyms) |
| **Subscription** | Member's subscription to a plan (BRD 1.5) vs tenant's licence to our software | **Subscription** only for members; **licence** / **contract** for tenants |
| **Branch / Location** | Same physical site | **Branch** in operational features; **location** in licensing and sales |
