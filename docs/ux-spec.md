# UX Specification – Gym, Spa, Sauna & Sports Arena Platform

| Item | Detail |
|---|---|
| Document | UX / front-end specification (BMAD Phase 2 – Planning) |
| Author | Sally (BMAD UX Designer agent) |
| Date | 30 Nov 2026 · Version 0.1 – **Approved** by the product owner on 1 Dec 2026 ("I approve PRD v0.1, UX v0.1 and DEV-1 to DEV-3"); open questions UXQ-1..7 stay open |
| Inputs | [prd.md](prd.md) v0.1 · [project-brief.md](project-brief.md) · [product-packaging-and-licensing.md](product-packaging-and-licensing.md) · [research/technical-research.md](research/technical-research.md) |
| Design tokens | [design/DESIGN.md](design/DESIGN.md) (machine-readable tokens for the `ui` package) |
| Conventions | Screen IDs `SCR-<zone>-nn`; journeys `UJ-nn`; UX requirements `UXR-nn`. FR/NFR IDs refer to the PRD. **ASSUMPTION** marks anything not settled in the PRD. |

---

## 1. UX principles

| ID | Principle | What it means in practice | Trace |
|---|---|---|---|
| UXR-01 | **The gate is sacred** | Gate and desk screens show the decision, the reason and the next action within 1 s. Never a spinner without a fallback action. | FR-171, NFR-001 |
| UXR-02 | **Three minutes at the desk** | Walk-in registration + sale + payment in < 3 min: keyboard-first, scan-first, only mandatory fields up front, the rest becomes a "complete profile" task. | NFR-005 |
| UXR-03 | **Show only what this location has** | Menus, tiles, zones, reports and settings appear only when the capability is licensed **and** enabled **and** configured for the current location. No greyed-out upsell clutter for staff. | FR-005, FR-481, PO-DIR-01 |
| UXR-04 | **Explain every "no"** | Every deny, block or validation error says why (in plain words), what the rule is, and what the user can do next. | FR-173, FR-174 |
| UXR-05 | **Money and dates are never ambiguous** | ₹ with Indian digit grouping, GST shown as a breakdown, dates as `05 Mar 2027`, the location time zone stated where it matters (leave, vouchers, bookings). | NFR-054, NFR-055 |
| UXR-06 | **Privacy on screens** | Public displays (gate, kiosk, attendant tablet) show first name + last initial and a photo thumbnail only; masked mobile everywhere unless permitted. | FR-046, NFR-033 |
| UXR-07 | **Mobile-first for members and owners** | Member PWA and Owner dashboard are designed at 360 px first; back office is designed at 1280 px with tablet support. | Brief §3 |
| UXR-08 | **Bilingual by default** | Every string in English and Hindi; layouts tolerate +35% text length and Devanagari line height. | NFR-051 |
| UXR-09 | **Accessible by construction** | WCAG 2.2 AA, including the 2.2 criteria: target size, dragging alternatives, accessible authentication, focus not obscured, consistent help, redundant entry. | NFR-050 |
| UXR-10 | **Few hard navigations** | Next.js multi-zones make every cross-zone link a full page load. High-frequency tasks for one persona stay inside one zone. | Research §1.4, RISK-13 |

## 2. Information architecture

### 2.1 Zones and URL ownership

Each zone is an independent Next.js app that owns its path prefixes. All zones are served from one domain. Links **between** zones are plain `<a>` (hard navigation); links **within** a zone are client-side.

| Zone | Path prefixes owned | Primary personas | Licence gate | Notes |
|---|---|---|---|---|
| **shell** | `/` · `/login` · `/select-location` · `/dashboard` · `/approvals` · `/notifications` · `/account` · `/help` | All staff, Owner | Core | Login, location picker, Owner dashboard, approvals inbox, notification centre |
| **front-desk** | `/desk` | Receptionist, Manager | Core (+ line widgets) | **The desk workspace:** check-in console, quick sale, registration, member quick view, leave on behalf, dues, quick thermal/arena booking. See §2.3. |
| **members-admin** | `/members` · `/crm` | Manager, Owner | Core; `/crm` needs +CRM | Member 360, family, consents, biometrics, duplicates, DPDP requests; CRM leads and call lists (1.5) |
| **billing** | `/billing` | Accountant, Manager, Owner | Core | Invoices, payments, credit notes, refunds, dues, cash closing review, expenses, AutoPay mandates |
| **access-attendance** | `/access` | Manager, Owner | Core | Live gate monitor, event log, exceptions, devices, enrolment station, staff attendance, rosters |
| **spa-sauna** | `/spa` · `/thermal` | Spa Manager, Therapist, Attendant | `/spa` SPA · `/thermal` +THM | Spa calendar and appointments (1.5); thermal slots, occupancy, logs, incidents (MVP) |
| **arena** | `/arena` | Arena Manager, Receptionist, Coach, Lifeguard | ARENA; `/arena/pool` +POOL; `/arena/academies` +ACAD | Booking grid, bookings, venue set-up, rate cards, closures, pool, academies |
| **reports** | `/reports` | Owner, Manager, Accountant | Core (+ per-line reports) | Report catalogue, report viewer, exports, schedules |
| **settings-config** | `/settings` | Owner, Manager (read) | Core | Tenant, locations, facilities, capabilities and licences, plans and catalogue, configuration, roles, staff users, message templates |
| **member-portal** (PWA) | `/m` · `/book` · `/pay` · `/k` | Member, Guest, PAYG | Core (+ line features) | `/m` member PWA (manifest scope `/m/`); `/book` public booking widget; `/pay` split-payment page; `/k` self-service kiosk |
| **platform-console** – NEW | `/platform` (ASSUMPTION: served on a separate admin host, e.g. `admin.<domain>`) | Platform Admin, Platform Sales | Vendor only | Tenants, contracts, licences per location, usage, support access. Needed by PO-DIR-01; not in build prompt Part A – **Architect to confirm** |

**ASSUMPTION:** the platform console is a separate zone on a separate host, so vendor sessions never share cookies with tenant sessions.

### 2.2 Navigation model

```mermaid
flowchart LR
  Login[/login/] --> Loc{More than one location?}
  Loc -- yes --> Pick[/select-location/]
  Loc -- no --> Home
  Pick --> Home{Role home}
  Home -- Owner --> Dash[/dashboard/]
  Home -- Manager --> Dash
  Home -- Receptionist --> Desk[/desk/]
  Home -- Accountant --> Bill[/billing/]
  Home -- Spa Manager / Therapist --> Spa[/spa/calendar/]
  Home -- Attendant --> Thermal[/thermal/attendant/]
  Home -- Arena Manager --> Grid[/arena/grid/]
  Home -- Lifeguard --> Pool[/arena/pool/duty/]
  Home -- Coach --> Acad[/arena/academies/my-batches/]
```

**App frame (shared `ui` package, identical in every zone so hard navigations feel seamless):**
- **Top bar:** tenant logo · **location switcher** (current location always visible) · global search (member by name, mobile last 4, member ID, booking ref) · approvals badge · notifications · help (consistent position, WCAG 3.2.6) · user menu.
- **Left rail (desktop) / bottom bar (tablet portrait):** items are built from a **navigation manifest** = permissions ∩ capabilities (licensed + enabled + configured) for the current location. Rail order: Dashboard, Desk, Members, Bookings (Thermal / Arena / Spa sub-items), Billing, Access, Reports, Settings.
- **Licence state banner** (Owner and Manager only) in Grace / Restricted / Suspended states, with a link to the capabilities page.
- **Offline / degraded banner** when the API is unreachable or a device at this location is offline.

**Location switching:** changing the location reloads the current zone with the new context (hard navigation by design: it clears all cached data from the previous location). Screens with unsaved input warn before switching.

### 2.3 The desk workspace (minimising zone hops)

Receptionists work under time pressure, so the **front-desk zone** hosts everything they do more than a few times a day. Line-specific features are embedded as **feature packages** (e.g. `@feature/arena-quick-book`, `@feature/thermal-quick-book`), owned by the line team and rendered inside `/desk`. **ASSUMPTION – Architect to confirm the package mechanism.** Deep administration (venue set-up, rate cards, full calendars) stays in the line zones.

| Desk task | Where | Cross-zone hop? |
|---|---|---|
| Check-in console, deny resolution | `/desk` | No |
| Register walk-in, sell, enrol | `/desk/new` | No |
| Member quick view, renew, pay dues | `/desk/members/:id` | No (full 360 view = `/members/:id`, hard nav, rarely needed) |
| Raise or cancel leave on behalf | `/desk/members/:id/leave` | No |
| Quick thermal slot booking | `/desk/book/thermal` | No |
| Quick arena booking (single slot) | `/desk/book/arena` | No (full grid = `/arena/grid`) |
| Cash closing | `/desk/cash-closing` | No |

### 2.4 Licence-aware UX rules

| Situation | Staff UX | Owner UX |
|---|---|---|
| Not licensed at this location | Hidden everywhere (nav, search results, report list, dashboard tiles) | Shown only on **Settings → Capabilities** as "Available add-on" with "Contact sales" (self-service upgrade in 1.5, FR-017) |
| Licensed but not enabled | Hidden | Capabilities page: toggle to enable (with set-up checklist) |
| Licensed + enabled but not configured | Nav item shown; screen shows a **set-up empty state** ("Add your first court to start taking bookings") for users with set-up permission, and "Not set up yet – ask your manager" for others | Same, with "Start set-up" button |
| Licence Grace | Normal | Amber banner: "Your Arena licence payment is overdue. Pay by 15 Mar to avoid restrictions." |
| Licence Restricted | Read-only screens with a lock icon on actions, except payments and renewals; tooltip explains why | Red banner with pay action |
| Removed line (data read-only) | Historical records visible read-only; no create actions | Same |
| Member PWA | Only licensed + enabled features at the member's locations appear in tabs | – |

**Never blocked by licence (FR-008):** gate entry for paid members, lifeguard gate, sauna timer, incident logging, fail-safe exit. These screens never show licence locks.

### 2.5 Sitemap per zone (MVP unless marked)

| Zone | Screens (ID → path) |
|---|---|
| shell | SCR-SH-01 Login `/login` · SCR-SH-02 Location picker `/select-location` · SCR-SH-03 Owner dashboard `/dashboard` · SCR-SH-04 Approvals inbox `/approvals` · SCR-SH-05 Notification centre `/notifications` · SCR-SH-06 My account & MFA `/account` · SCR-SH-07 Help `/help` |
| front-desk | SCR-FD-01 Check-in console `/desk` · SCR-FD-02 New walk-in (registration + sale wizard) `/desk/new` · SCR-FD-03 Member quick view `/desk/members/:id` · SCR-FD-04 Renew / sell plan `/desk/members/:id/sell` · SCR-FD-05 Leave on behalf `/desk/members/:id/leave` · SCR-FD-06 Take payment / dues `/desk/members/:id/pay` · SCR-FD-07 Quick thermal booking `/desk/book/thermal` · SCR-FD-08 Quick arena booking `/desk/book/arena` · SCR-FD-09 Follow-up list (expiring, dues) `/desk/follow-ups` · SCR-FD-10 Cash closing `/desk/cash-closing` · SCR-FD-11 Manual check-in dialog (overlay) |
| members-admin | SCR-MA-01 Member list `/members` · SCR-MA-02 Member 360 `/members/:id` · SCR-MA-03 Subscriptions & extension ledger `/members/:id/subscriptions` · SCR-MA-04 Family `/members/:id/family` · SCR-MA-05 Consents & privacy `/members/:id/privacy` · SCR-MA-06 Biometrics & credentials `/members/:id/credentials` · SCR-MA-07 Goodwill / compensation `/members/:id/extensions/new`, `/members/compensation` · SCR-MA-08 Duplicates queue `/members/duplicates` · SCR-MA-09 DPDP requests `/members/privacy-requests` · SCR-MA-10 Leads (1.5) `/crm/leads` · SCR-MA-11 Call list (1.5) `/crm/calls` · SCR-MA-12 At-risk (1.5) `/crm/at-risk` |
| billing | SCR-BI-01 Invoices `/billing/invoices` · SCR-BI-02 Invoice detail `/billing/invoices/:id` · SCR-BI-03 Payments & reconciliation `/billing/payments` · SCR-BI-04 Refunds & credit notes `/billing/refunds` · SCR-BI-05 Dues & ageing `/billing/dues` · SCR-BI-06 Cash closing review `/billing/cash` · SCR-BI-07 Expenses `/billing/expenses` · SCR-BI-08 AutoPay mandates `/billing/mandates` · SCR-BI-09 Exports `/billing/exports` |
| access-attendance | SCR-AC-01 Live gate monitor `/access/live` · SCR-AC-02 Entry event log `/access/events` · SCR-AC-03 Exceptions `/access/exceptions` · SCR-AC-04 Devices `/access/devices` · SCR-AC-05 Device detail `/access/devices/:id` · SCR-AC-06 Enrolment station `/access/enrol/:memberId` · SCR-AC-07 Staff attendance `/access/staff` · SCR-AC-08 Rosters & shifts `/access/rosters` · SCR-AC-09 Gate display (kiosk) `/access/display/:deviceId` |
| spa-sauna | SCR-TH-01 Thermal schedule & occupancy `/thermal` · SCR-TH-02 Attendant tablet `/thermal/attendant` · SCR-TH-03 Logs & checklists `/thermal/logs` · SCR-TH-04 Incidents `/thermal/incidents` · SCR-TH-05 Facility set-up `/thermal/facilities` · SCR-SP-01 Spa calendar (1.5) `/spa/calendar` · SCR-SP-02 New appointment (1.5) `/spa/appointments/new` · SCR-SP-03 Appointment detail (1.5) · SCR-SP-04 Services (1.5) `/spa/services` · SCR-SP-05 Therapists & rooms (1.5) `/spa/resources` · SCR-SP-06 Intake & notes (1.5) |
| arena | SCR-AR-01 Booking grid `/arena/grid` · SCR-AR-02 Booking detail `/arena/bookings/:id` · SCR-AR-03 Bookings list `/arena/bookings` · SCR-AR-04 Venue set-up (sports, facilities, units, layouts) `/arena/venue` · SCR-AR-05 Rate cards `/arena/rates` · SCR-AR-06 Closures & blocks `/arena/closures` · SCR-AR-07 Pool duty (lifeguard) `/arena/pool/duty` · SCR-AR-08 Pool logs `/arena/pool/logs` · SCR-AR-09 Academies (1.5) `/arena/academies` · SCR-AR-10 Corporate accounts (1.5) `/arena/accounts` |
| reports | SCR-RE-01 Report catalogue `/reports` · SCR-RE-02 Report viewer `/reports/:reportId` · SCR-RE-03 Scheduled reports `/reports/schedules` · SCR-RE-04 Export centre `/reports/exports` |
| settings-config | SCR-SE-01 Tenant profile & branding `/settings/tenant` · SCR-SE-02 Locations `/settings/locations` · SCR-SE-03 Facilities `/settings/locations/:id/facilities` · SCR-SE-04 Capabilities & licences `/settings/capabilities` · SCR-SE-05 Plans & catalogue `/settings/plans` · SCR-SE-06 Plan editor `/settings/plans/:id` · SCR-SE-07 Policies (configuration) `/settings/policies` · SCR-SE-08 Roles & permissions `/settings/roles` · SCR-SE-09 Staff users `/settings/staff` · SCR-SE-10 Message templates `/settings/templates` · SCR-SE-11 Tax & invoicing `/settings/tax` · SCR-SE-12 Payment gateway `/settings/payments` · SCR-SE-13 Onboarding wizard `/settings/setup` · SCR-SE-14 Audit log `/settings/audit` |
| member-portal | SCR-MP-01 Sign-in `/m/login` · SCR-MP-02 Home (QR + status) `/m` · SCR-MP-03 Book `/m/book` · SCR-MP-04 My bookings `/m/bookings` · SCR-MP-05 My plan `/m/plan` · SCR-MP-06 Leave `/m/plan/leave` · SCR-MP-07 Pay & invoices `/m/pay` · SCR-MP-08 Profile, consents, my data `/m/profile` · SCR-MP-09 Public booking widget `/book/:tenant/:location` · SCR-MP-10 Split-payment page (1.5) `/pay/:token` · SCR-MP-11 Self-service kiosk `/k/:deviceId` · SCR-MP-12 Guest waiver `/m/waiver/:token` |
| platform-console | SCR-PC-01 Tenants `/platform/tenants` · SCR-PC-02 Tenant & contract `/platform/tenants/:id` · SCR-PC-03 Location licences `/platform/tenants/:id/locations/:locId` · SCR-PC-04 Usage & tiers `/platform/usage` · SCR-PC-05 Product catalogue `/platform/catalogue` · SCR-PC-06 Support access `/platform/support` · SCR-PC-07 Licence dashboard (1.5) `/platform/dashboard` |

---

## 3. Key user journeys

Each journey lists its steps, a flow diagram, the time budget where speed matters, and the failure branches. Screen IDs refer to §2.5.

### UJ-01 Walk-in registration + sale + biometric enrolment (Receptionist) · < 3 min

**Trace:** BRD US-01, FR-061–067, FR-120, FR-205, FR-220, NFR-005 · Screen SCR-FD-02 (single wizard, 4 steps, progress shown)

**Time budget (median, trained receptionist):**

| Step | Budget | Design choices that make it fast |
|---|---|---|
| 1. Lookup | 10 s | Global search by mobile; "no match → Register new" pre-fills the mobile |
| 2. Essentials | 50 s | Only mandatory fields: name, mobile, gender, DOB, emergency contact (name + mobile), photo (webcam, one key). Address, occupation, lead source → "Complete profile" task later. |
| 3. Verify + consent | 30 s | OTP sent to the member's mobile as soon as the mobile field is valid (in parallel with typing). PAR-Q, T&C/waiver and biometric/marketing consents are confirmed by the member on a **customer-facing tablet** or via a link in the OTP message; the receptionist sees live status. |
| 4. Plan + pay | 50 s | Plans filtered to this location; last-sold plan first; price, GST and joining fee are shown; UPI QR on the customer screen, or cash, card or link; split tender |
| 5. Enrol | 40 s | Enrolment station: face then 2 fingers with quality meter; **can be deferred** ("Enrol at first visit"), with a QR issued meanwhile |
| **Total** | **≈ 3:00** | Keyboard-first (Tab/Enter), scanner input accepted anywhere, autosave of the draft |

```mermaid
flowchart TD
  A[Receptionist: search mobile] --> B{Existing customer?}
  B -- yes --> B1[Open quick view → Renew/Sell] --> P
  B -- no --> C[Essentials form]
  C --> D[OTP sent to member mobile<br/>in background]
  D --> E{OTP verified?}
  E -- no, 3 fails --> E1[Locked 15 min · offer: continue as Prospect,<br/>verify later] --> X[Save as Prospect]
  E -- yes --> F[Consents on customer tablet / link]
  F --> G{Age < 18?}
  G -- yes --> G1[Guardian details + guardian OTP] --> H
  G -- no --> H{Duplicate check<br/>mobile / name+DOB}
  H -- possible duplicate --> H1[Show match side-by-side:<br/>use existing / continue + flag to Manager]
  H -- clear --> P[Choose plan]
  H1 --> P
  P --> Q[Payment: UPI QR / cash / card / link / split]
  Q --> R{Paid?}
  R -- failed / pending --> R1[Retry · other mode · part payment if allowed<br/>subscription stays Pending payment]
  R -- yes --> S[Invoice issued · subscription Active or Scheduled]
  S --> T{Biometric consent given?}
  T -- yes --> U[Enrol face + 2 fingers<br/>quality check · 1:N de-dup]
  T -- no --> V[Issue card or QR]
  U -- low quality --> U1[Re-capture prompt · alternate finger]
  U -- duplicate found --> U2[Block enrolment · flag to Manager]
  U -- ok --> W[Welcome message · Done]
  V --> W
```

### UJ-02 Gate check-in with every deny reason (Member, Receptionist)

**Trace:** BRD 5.2, 5.3, 7.5, FR-171–186 · Screens SCR-AC-09 gate display, SCR-FD-01 desk console, SCR-MP-11 kiosk

```mermaid
flowchart TD
  S[Scan: face / finger / card / QR] --> I{Identified?}
  I -- no match --> N1[Retry up to 3 · offer other finger / face / card / QR]
  N1 -- still no --> N2[Deny NO_MATCH → desk: search member, manual check-in with reason]
  I -- liveness fail --> L1[Deny LIVENESS_FAIL · photo captured · desk alerted]
  I -- yes --> ST{Staff?}
  ST -- yes --> ST1[Record staff attendance · Allow<br/>off-shift → Allow + flag]
  ST -- no --> SUB{Subscription}
  SUB -- Expired --> D1[Deny EXPIRED → desk: Renew shortcut]
  SUB -- Scheduled --> D2[Deny NOT_STARTED · show start date]
  SUB -- Suspended --> D3[Deny SUSPENDED → desk: see Manager]
  SUB -- Grace --> W1[Allow-with-warning · dues created]
  SUB -- Active --> LV{Active leave today?<br/>gym-floor zone only}
  LV -- yes --> D4[Deny ON_LEAVE · 'Entering will cancel your leave'<br/>→ OTP to member / primary → UJ-03b]
  LV -- no --> PR{Plan rules}
  PR -- wrong location --> D5[Deny WRONG_LOCATION]
  PR -- outside hours --> D6[Deny OUTSIDE_HOURS · show allowed hours]
  PR -- 0 vouchers / visits --> D7[Deny NO_VOUCHERS → desk: Top-up]
  PR -- ok --> FL{Flags}
  FL -- dues --> D8[Deny or warn DUES per policy → desk: Pay dues]
  FL -- blacklisted --> D9[Deny BLACKLISTED · discreet message · Manager alert]
  FL -- medical clearance needed --> D10[Deny MEDICAL_CLEARANCE]
  FL -- ok --> AP{Anti-passback / debounce}
  AP -- repeat within 2 min --> IG[Ignore · no second voucher]
  AP -- passback --> D11[Deny ANTI_PASSBACK]
  AP -- ok --> OK[Allow · turnstile opens · voucher/visit used once per day]
```

**Display rules per surface:**

| Surface | Allow | Deny |
|---|---|---|
| Device screen (vendor UI) | Green tick + first name | Red cross + short reason (vendor-limited text; reason codes mapped to ≤ 20-character messages in EN/HI) |
| Gate display SCR-AC-09 (kiosk, optional) | Full-width green banner, photo, first name + last initial, "Welcome, Rahul S." + plan days left; tone 1 | Full-width red banner, icon, plain reason ("Your plan ended on 12 Mar"), "Please see the front desk"; tone 2. Never shows amounts owed on a public display. |
| Desk console SCR-FD-01 | Event appears in the live feed | Event pinned at the top with the **resolution action**: Renew · Pay dues · Send leave-cancel OTP · Manual check-in · Top-up · View member |

**Offline mode:** the desk console shows an "Offline – decisions from device whitelist" banner. Leave cancellation by OTP is unavailable offline, so the deny resolution offers "Manual check-in – reason: device offline (leave)", which is flagged for review (GAP-29).

### UJ-03 Member leave: apply (a) and cancel by OTP at the gate (b)

**Trace:** BRD 7, 8, US-02, US-03, FR-150–163 · Screens SCR-MP-06, SCR-FD-05, SCR-FD-01, SCR-MP-11

**(a) Apply in the member PWA**

```mermaid
sequenceDiagram
  actor M as Member (PWA)
  participant UI as Leave screen
  participant S as Platform
  M->>UI: Open My plan → Apply for leave
  UI->>S: Eligibility (plan, remaining cap, leaves used)
  S-->>UI: Eligible · min 14 days · max 60 · cap left 90 days
  M->>UI: Pick start (≥ tomorrow) and end on range calendar
  UI-->>M: Live check: "20 days ✓" or "Minimum is 14 continuous days"
  UI-->>M: Summary: dates, reason, new end date 20 Jan 2027<br/>(if capped: "Your plan can only extend to 31 Mar 2027" + confirm checkbox)
  M->>UI: Confirm → OTP
  S-->>M: OTP via WhatsApp (SMS fallback)
  M->>UI: Enter OTP (autofill, paste allowed)
  alt valid
    S-->>UI: Leave Scheduled
    UI-->>M: Success screen + message with dates, new end date, how to cancel
  else 3 wrong OTPs
    UI-->>M: "Too many attempts. Try again after 10:45" (locked 15 min)
  end
```

The **front-desk on behalf** flow (SCR-FD-05) is identical, except the OTP goes to the member's phone and the receptionist's screen waits with a live status ("OTP sent to ••••3210 · waiting… resend in 0:25").

**(b) Member scans during Active leave**

```mermaid
sequenceDiagram
  actor M as Member
  participant G as Gate / device
  participant D as Desk console or kiosk
  participant S as Platform
  M->>G: Scan (gym floor)
  G-->>M: Deny ON_LEAVE "You are on leave until 30 Jun"
  S-->>D: Deny event with action "Cancel leave & allow entry"
  M->>D: Wants to enter
  D->>S: Send cancel OTP (to primary member if family plan)
  S-->>M: OTP
  M->>D: Reads OTP to desk / types on kiosk
  S-->>D: Leave Cancelled by entry · days absent 19 → extension 19 days<br/>(or "< 14 days – no extension")
  D-->>M: Confirmation screen shows outcome and new end date
  M->>G: Scan again → Allow
```

**Edge UX:** for a family plan, the desk sees "OTP goes to Priya (primary member) – ••••8812". If Priya is unreachable, entry stays denied and the desk shows "Ask Priya to cancel from her app". Arena or pool zone scans during leave never trigger this flow (FR-162).

### UJ-04 Spa couples booking (Member online · Phase 1.5)

**Trace:** BRD 9.2, US-08, FR-371–380 · Screens SCR-MP-03, SCR-SP-02

```mermaid
flowchart TD
  A[Book → Spa → Couples massage 60 min] --> B[Choose date]
  B --> C[Engine returns only times where 2 therapists + couples room<br/>+ buffers are free]
  C -->|no times| C1[Show next 3 available days · join waitlist]
  C --> D[Pick time · optional therapist preference / gender per guest]
  D --> E[Add partner: existing member or guest name + mobile]
  E --> F[Intake forms due? → complete for each person]
  F --> G[Price summary: 2 × service, member discount, deposit 25% for guest]
  G --> H[Pay deposit via UPI/card]
  H -->|paid| I[All resources locked in one step → Confirmed]
  H -->|slot taken meanwhile| H1[Sorry, just booked · 3 nearest alternatives · deposit not charged]
  I --> J[Confirmation + 24 h and 2 h reminders · late-cancel rule shown]
```

### UJ-05 Sauna slot booking and door entry (Member · MVP)

**Trace:** BRD 10.2, 10.3, US-09, FR-280–289 · Screens SCR-MP-03, SCR-TH-02

```mermaid
flowchart TD
  A[Book → Sauna → today] --> B{Safety declaration valid?}
  B -- no --> B1[Declaration form · consult-doctor acknowledgement]
  B1 -->|flag raised| B2[Needs medical clearance – cannot book · explain next step]
  B1 -->|ok| C
  B -- yes --> C[Slot list: seats left per slot · gender band · 'You have 2 of 4 sessions left this month']
  C --> D{Entitlement?}
  D -- included --> E[Book seat · session reserved]
  D -- none --> E1[Pay per session or buy add-on]
  E1 --> E
  E --> F[At the door: scan face/QR during slot]
  F -->|full / closed / wrong band| F1[Deny with reason · next free slot]
  F -->|ok| G[Entry logged · timer starts]
  G --> H[At 15 min: push to member + display + attendant tablet]
```

### UJ-06 Arena booking grid with split payment (PAYG organiser · split = Phase 1.5)

**Trace:** BRD 11.2–11.4, US-11, US-12, FR-305–321, FR-234 · Screens SCR-MP-09 / SCR-MP-03, SCR-AR-01, SCR-MP-10

```mermaid
sequenceDiagram
  actor O as Organiser (PAYG)
  participant W as Booking widget / PWA
  participant S as Platform
  actor P as Players
  O->>W: Badminton · Today · see grid
  W-->>O: Grid: courts × hours, colour + icon per state,<br/>price shown per cell for O's customer type
  O->>W: Tap Court 3 · 19:00
  W->>S: Create hold (atomic)
  alt slot just taken
    S-->>W: Conflict
    W-->>O: "Just booked" + nearest alternatives
  else hold ok
    S-->>W: Hold 10:00 min · price ₹600 + GST breakdown
  end
  O->>W: Sign up with mobile OTP (if new)
  O->>W: Choose "Split with 4 players" (1.5) or "Pay full"
  alt Pay full (MVP)
    O->>S: Pay via UPI → Confirmed · QR to share
  else Split (1.5)
    S-->>O: Hold extended to 2 h · 4 share links
    O->>P: Share links (WhatsApp share sheet)
    P->>S: Each pays share on /pay/:token
    S-->>O: Live tracker "3 of 4 paid · 1h 12m left"
    S-->>O: Reminder at 1 h before expiry
    alt all paid
      S-->>O: Confirmed
    else expiry
      O->>S: Pay remaining balance or let it release
      S-->>P: Released → paid shares refunded
    end
  end
```

**Booking grid design:** see SCR-AR-01. Cell states: free (white, price), held (striped + timer), booked (filled, organiser initials for staff only), blocked by parent/child (hatched + "Full turf booked"), maintenance/weather (grey + icon), past (dimmed). Colour is never the only signal: every state also has a pattern or icon and a text label for screen readers.

### UJ-07 Owner daily dashboard (Owner · mobile first)

**Trace:** BRD 14.1, FR-435 · Screen SCR-SH-03

```mermaid
flowchart LR
  A[Open app 07:30] --> B[Location: All or one]
  B --> C[Today strip: check-ins · in now · collections vs target]
  C --> D[Attention cards ranked:<br/>approvals waiting · dues > 60 d · devices offline ·<br/>missed cleaning logs · pool closed]
  D --> E[Tap a card → focused screen<br/>e.g. approve goodwill in 2 taps]
  C --> F[Line tiles – only licensed lines:<br/>Gym renewals due 7 d · Thermal occupancy · Arena peak slots free · Spa utilisation]
  F --> G[Tap → report with same filters]
```

### UJ-08 Month-end reports (Owner / Accountant)

**Trace:** BRD 14.2, FR-436–455 · Screens SCR-RE-01, SCR-RE-02, SCR-RE-04

```mermaid
flowchart TD
  A[Reports catalogue · grouped: Finance, Membership, Access, Thermal, Arena…<br/>only licensed groups shown] --> B[Pick 'Revenue by plan']
  B --> C[Filters: last month · locations · plans · staff · saved as preset]
  C --> D[Viewer: summary KPIs → chart → table]
  D --> E{Export}
  E -- small --> E1[Excel / PDF download]
  E -- large > 10 s --> E2[Queued in Export centre · notify when ready]
  D --> F[Reconciliation badge: 'Matches invoices ✓' or 'Mismatch – details']
  A --> G[Month-end pack preset: Revenue, Deferred revenue, Dues ageing,<br/>Leave & extension liability, Goodwill by employee, Cash closing]
  G --> H[Schedule monthly e-mail on 1st, 08:00]
```

### UJ-09 Platform Admin onboards a client location with licences (PO-DIR-01)

**Trace:** FR-001–011, FR-029 · Screens SCR-PC-01–03, SCR-SE-13, SCR-SE-04

```mermaid
flowchart TD
  A[Platform Sales: new tenant + contract] --> B[Add location 'Andheri']
  B --> C[Assign licences: Gym M-tier + Thermal add-on · start date · trial?]
  C --> D[Platform Admin approves → Owner invited · MFA set-up]
  D --> E[Owner onboarding wizard: only licensed steps appear]
  E --> E1[Location hours & holidays] --> E2[Facilities: gym floor, 1 dry sauna<br/>safe capacity – Owner confirms]
  E2 --> E3[Enable capabilities] --> E4[Plans from templates] --> E5[Staff & roles] --> E6[Devices: pair edge gateway, test with simulator]
  E6 --> F[Go-live checklist ✓ → first check-in]
```

### UJ-10 Lifeguard pool duty (MVP · safety)

**Trace:** BRD 11.5, US-14, FR-342–346 · Screen SCR-AR-07 (tablet, kiosk mode)

Steps:
1. The lifeguard checks in, and the duty board shows guards on duty, the occupancy band ("2 guards → max 60") and live occupancy.
2. At 90% of the band, an amber banner appears.
3. At 100%, gate entries are denied with `LIFEGUARD_LIMIT`, and the board shows "Entry paused – need 1 more lifeguard".
4. The water-quality log is due every 2 h, with a countdown. An out-of-range value opens a red dialog: "Close pool?", "Re-test", or "Alert manager".
5. The **Close pool** action is always one tap away. It is never hidden by licence state or by sync status.

---

## 4. Screen inventory

### 4.1 Global state patterns (apply to every screen)

| State | Pattern | Copy example (EN) |
|---|---|---|
| **Loading (< 300 ms)** | Nothing shown (avoid flicker) | – |
| **Loading (300 ms – 3 s)** | Skeleton matching the final layout; actions disabled with `aria-busy` | – |
| **Loading (> 3 s)** | Skeleton + progress text; reports switch to async export | "Still working – large report. We'll notify you when it's ready." |
| **Empty – nothing yet** | Illustration-free card: what this is, why it's empty, primary action (if permitted) | "No courts yet. Add your first court to start taking bookings. [Add court]" |
| **Empty – filtered** | Show active filters and a "Clear filters" action | "No invoices match 'March · Andheri · UPI'. [Clear filters]" |
| **Not set up** (licensed, enabled, unconfigured) | Set-up checklist card | "Thermal is enabled but has no facilities. [Set up sauna]" |
| **Error – recoverable** | Inline banner with retry; form input kept | "Couldn't load bookings. Check your connection. [Retry]" |
| **Error – validation** | Field-level message + error summary at the top with links (focus moves to the summary) | "Leave must be at least 14 continuous days." |
| **Error – permission** | Explain and route | "You don't have permission to refund. Ask a Manager. [Request approval]" |
| **Error – licence** | Owner: explain + action; staff: neutral | "This feature isn't part of your plan at Thane." |
| **Conflict** (concurrent edit, slot taken) | Non-destructive message with fresh data and alternatives | "Court 3 at 19:00 was just booked. Here are the nearest free slots." |
| **Offline** | Persistent top banner; read-only cached data with timestamp; queued actions only where safe | "Offline – showing data from 10:42. Check-ins continue on devices." |
| **Success** | Toast for minor actions; confirmation screen for money, leave and bookings (with reference number) | "Leave scheduled: 1–20 Mar. New end date 20 Jan 2027." |
| **Approval pending** | Status chip + who must approve | "Waiting for Owner approval (goodwill 30 days > your 15-day limit)." |

### 4.2 Key screens – wireframe descriptions (MVP-critical)

**SCR-FD-01 Check-in console (`/desk`)** – desktop 1280+, tablet landscape
- **Layout:** three columns.
  - Left (40%): **live entry feed** with newest on top. Each row shows photo, name, plan chip, zone, method icon, decision chip and time. Denials are pinned and highlighted until resolved or dismissed.
  - Centre (35%): **selected member card**: photo, status, plan with days left, dues, leave status, family badge, flags. The action bar shows Renew · Pay · Leave · Book · Manual check-in · View 360.
  - Right (25%): **today strip** with check-ins, people in now and thermal occupancy, followed by quick links (New walk-in **F2**, Search **/**, Follow-ups).
- **Keyboard:** `/` search; `F2` new walk-in; `Alt+1…9` actions on the selected member; arrow keys move through the feed.
- **States:** empty feed ("No entries yet today"); device offline banner; licence-restricted (actions limited to payments and renewals); multi-device (filter by gate).
- **Trace:** FR-171–184.

**SCR-FD-02 New walk-in wizard (`/desk/new`)**
- **Layout:** stepper (Essentials → Verify & consent → Plan & pay → Enrol).
  - The right panel always shows the running summary: member, plan, price, GST and total.
  - The customer-facing tablet mirror shows the consents and the UPI QR.
- **Essentials:** 2-column form; the webcam photo capture is a single button; DOB uses a typed date field `DD/MM/YYYY` (not a calendar picker); age is shown next to it and a minor triggers guardian fields.
- **States:**
  - OTP pending, with a resend countdown.
  - OTP locked.
  - Duplicate suspect, shown as a side-by-side compare.
  - Payment pending, failed or partial.
  - Enrolment deferred.
- **A11y:** the stepper is an ordered list with `aria-current`, and there are no time limits on the form.
- **Trace:** UJ-01.

**SCR-FD-05 / SCR-MP-06 Leave apply**
- **Layout:**
  - Eligibility card: "You can take up to 60 days per leave, 2 leaves per plan. Extension left: 90 days."
  - **Range calendar** with disabled past dates, a live day count, and an inline rule hint. A text-entry alternative (start date + number of days) is provided for keyboard users and WCAG 2.5.7.
  - Reason select; document upload if the reason is medical and a document is required.
  - **Outcome preview:** current end date → new end date, with the location time zone noted.
- **States:** not eligible (plan type), max leaves used, overlapping leave, cap reached (warning + confirm), OTP pending, OTP locked, success.
- **Trace:** FR-150–158.

**SCR-MA-03 Subscriptions & extension ledger**
- **Layout:**
  - Timeline bar: base term, leave periods (striped), extensions (coloured by type), hard-cap marker and today marker.
  - Ledger table: date, type, days, source (leave ID or reason), granted by, approved by.
  - Stacked renewal shown queued after the derived end date.
  - "Add goodwill" button (permission-gated) opens a dialog with remaining capacity and the role limit ("You can grant up to 15 days. Above that needs Owner approval.").
- **States:** no extensions; cap reached; pending approval chip.
- **Trace:** FR-124–131.

**SCR-AR-01 Booking grid (`/arena/grid`)**
- **Layout:**
  - Top filters: sport, date (with ‹ › and a day/week toggle), customer type (staff only; pricing preview).
  - Grid: rows = bookable units grouped by facility (parent row expandable to child units), columns = time slots. A sticky header and first column allow horizontal scroll on tablet.
  - Each cell shows its state (§UJ-06) and price; tapping a free cell opens a side panel with hold timer, customer search or new PAYG, player list, add-ons, price breakdown and payment.
  - Staff can create **blocks** (maintenance, weather, channel) by multi-select, which needs a non-drag alternative: select a start cell, then Shift+select an end cell, or use a form.
- **Performance:** virtualised rows and columns; a 30-unit × 17-hour day must render in < 1 s and scroll at 60 fps.
- **States:** no units (set-up empty state); facility closed; season off; hold expiring (countdown, then auto-release with a toast).
- **Trace:** FR-302–321.

**SCR-TH-02 Attendant tablet (`/thermal/attendant`)** – tablet, kiosk mode
- **Layout:**
  - One card per facility: live occupancy meter (n / capacity), people inside with elapsed timers (first name + initial), and over-time rows highlighted with an icon.
  - Next-log-due countdown with a big **Record log** button.
  - Incident button, which is always visible.
- **States:** facility closed; log overdue (red, alert sent); offline (banner, local timer continues).
- **Trace:** FR-285–289.

**SCR-SH-03 Owner dashboard (`/dashboard`)** – mobile first
- **Mobile layout (360 px):**
  - Location selector.
  - Today strip, as 3 KPI tiles: check-ins, in now, collections vs target.
  - **Attention cards** ranked by urgency.
  - Line tiles (only licensed lines).
  - Weekly trend sparkline.
- **Desktop:** a 12-column grid with the same order.
- **States:**
  - New tenant: "Your first check-ins will appear here" with a set-up progress card.
  - Data > 60 s stale: timestamp shown.
- **Trace:** FR-435.

**SCR-SE-04 Capabilities & licences (`/settings/capabilities`)** – Owner
- **Layout:** location tabs. For each product line and add-on, a row shows the licence state chip, tier, usage meter (e.g. "412 / 500 active members"), renewal date, **Enabled** toggle and set-up status (✓ configured / "2 steps left").
  - An "Available for this location" section lists unlicensed items with "Talk to sales".
- **States:** trial (days left), grace/restricted banners, tier at 90% (amber meter).
- **Trace:** FR-005–011.

**SCR-SE-06 Plan editor**
- **Layout:** sectioned form:
  - Basics: type, category, duration, price with version history.
  - Locations, as checkboxes limited to licensed locations.
  - Access hours.
  - Leave and extensions: eligibility, cap days, preview of the hard cap for a sample start date.
  - Family settings.
  - Entitlements builder.
  - Sale window, with a **Preview as member** panel.
  - Validation errors are summarised at the top.
- **Trace:** FR-090–100.

**SCR-MP-02 Member PWA home (`/m`)**
- **Layout:**
  - Header: tenant logo and location.
  - **Dynamic QR**: large, high-contrast, with a rotation progress ring every 30 s and brightness boost on open.
  - Status card: plan, days left or vouchers left, leave status.
  - Quick actions: Book · Leave · Pay · Invoices.
  - Upcoming bookings.
- **Bottom tabs:** Home · Book · Plan · Pay · Profile. Tabs for unlicensed lines are not shown.
- **States:**
  - Expired, with a renew call to action.
  - On leave: "You're on leave until 30 Jun. Scanning at the gym will ask to cancel it."
  - Offline: cached QR shown with an "offline" hint, valid only while the signed window lasts (Architect to confirm).
  - No subscription (PAYG): booking-first home.
- **Trace:** FR-470–476.

**SCR-AC-09 Gate display (kiosk)** – landscape 1080p screen next to the turnstile
- **Layout:** idle = tenant logo + "Scan your face or QR" in EN/HI. Decision = full-screen colour band with icon, first name + initial, short reason or welcome message, shown for 3 s (configurable). Then it returns to idle.
- **Requirements:**
  - No PII beyond the first name and initial.
  - High contrast; audible tones that differ for allow and deny.
  - Auto-reconnect; an offline indicator in the corner.
- **Trace:** UXR-06.

**SCR-AR-07 Pool duty board** – see UJ-10. Large type; the close action is always visible.

**SCR-PC-03 Location licences (platform console)**
- **Layout:** location header; a licence table (line/add-on, tier, start, end, price, cycle, state, actions: change tier / suspend / extend trial); usage history chart; audit trail of licence changes.
- **Trace:** FR-002–004.

### 4.3 Remaining screens – compact inventory

| ID | Purpose / key content | Special states | Trace |
|---|---|---|---|
| SCR-SH-01 Login | Mobile/e-mail + password or passkey; MFA step; "Trouble signing in" | Locked account; MFA reset needs the Owner | FR-040–041 |
| SCR-SH-02 Location picker | Cards of assigned locations, with the licensed-lines icons per location | Only 1 location → skipped | FR-043 |
| SCR-SH-04 Approvals inbox | Requests (goodwill, discount, refund, rate card, price override) with requester, amount vs limit, reason; approve/reject with comment | Own requests listed but not actionable (SoD) | FR-044–045 |
| SCR-SH-05 Notifications | Device offline, log missed, approvals, tier alerts | – | NFR-063 |
| SCR-FD-03 Member quick view | Status, plan, dues, leave, family, last visits; actions | Blacklisted (restricted view) | FR-071 |
| SCR-FD-04 Sell / renew | Plans for this location; stacking preview ("starts 21 Jan 2027"); upgrade pro-rata calculation | Plan not sellable here (licence) | FR-120–125 |
| SCR-FD-06 Payment / dues | Dues list, part payment, modes, receipt | Gateway down → cash/manual UPI reference | FR-220–227 |
| SCR-FD-07/08 Quick booking | Compact slot list for today/tomorrow; book for a member | Full; closed | FR-282, FR-306 |
| SCR-FD-09 Follow-ups | Expiring 7/15/30, dues, reminders sent, call outcome | Empty = "All caught up" | FR-264 |
| SCR-FD-10 Cash closing | Expected by mode, counted denominations, variance with reason | Variance above threshold → Manager review | FR-229 |
| SCR-MA-01 Member list | Table with filters (status, plan, location, expiry); bulk actions limited | Masked mobile | FR-046 |
| SCR-MA-02 Member 360 | Tabs: Overview, Subscriptions, Attendance, Payments, Bookings, Family, Privacy, Notes, Audit | Deleted (anonymised) record | FR-071 |
| SCR-MA-04 Family | Primary + dependants; replace member (count left this term); reassign primary | Max size reached | FR-134 |
| SCR-MA-05 Consents & privacy | Consent history; withdraw; export data; erasure request | Erasure in progress | FR-062, FR-069 |
| SCR-MA-06 Biometrics & credentials | Enrolment status per brand; cards; delete templates; propagation status per device | Deletion pending on offline device | FR-205–207 |
| SCR-MA-07 Goodwill / compensation | Goodwill dialog; bulk compensation with location + date range preview of affected subscriptions | Over cap → Owner override | FR-128–130 |
| SCR-MA-08 Duplicates | Side-by-side compare; keep separate / mark as same (Manager) | – | FR-063 |
| SCR-MA-09 DPDP requests | Access/erasure requests with due dates | Overdue | NFR-031 |
| SCR-BI-01/02 Invoices | List, detail with GST breakdown, PDF, credit-note link | Cancelled | FR-224–225 |
| SCR-BI-03 Payments | Gateway status, webhook events, reconciliation mismatches | Unmatched payment | FR-222 |
| SCR-BI-04 Refunds | Refund request, limit check, approval, credit note | Above limit | FR-227 |
| SCR-BI-05 Dues | Ageing buckets, reminders, collect | – | FR-226 |
| SCR-BI-07 Expenses | Entry by category, receipt upload | – | FR-230 |
| SCR-BI-08 Mandates | AutoPay status, next debit, pre-debit notice sent, failures | Mandate revoked | FR-140 |
| SCR-AC-01 Live gate monitor | Per-device live feed, deny rates, occupancy | Device offline | FR-184 |
| SCR-AC-02/03 Events & exceptions | Searchable log; exceptions grouped (manual, spoof, FRR) | – | FR-443 |
| SCR-AC-04/05 Devices | Registry, heartbeat, firmware, whitelist size vs capacity, sync queue, test with simulator | Near capacity | FR-204, FR-209 |
| SCR-AC-06 Enrolment station | Face capture guide, finger quality meter (NFIQ 2), retries, de-dup result | Consent missing → blocked | FR-205 |
| SCR-AC-07/08 Staff attendance & rosters | Shift grid; lateness/overtime; manual entry with reason | Off-shift flags | FR-420–424 |
| SCR-TH-01 Thermal schedule | Slots × facilities with seats booked/held/walk-in | Closed slot | FR-282 |
| SCR-TH-03/04 Logs & incidents | Checklist history, out-of-range, incident form with photos | Overdue | FR-287–288 |
| SCR-TH-05 Thermal facility set-up | Capacity (Owner confirmation), timers, bands | Unconfirmed capacity blocks booking | FR-280, FR-030 |
| SCR-AR-02/03 Bookings | Detail: players, payments, check-in, cancel with tier preview, move | Weather closure credit | FR-311–320 |
| SCR-AR-04 Venue set-up | Sport → facility → units tree; parent/child and layouts editor with a visual preview | Conflicting layout | FR-300–304 |
| SCR-AR-05 Rate cards | Matrix editor (customer type × time band), seasons, draft → Owner approval | Pending approval | FR-102–105 |
| SCR-AR-06 Closures & blocks | Calendar of maintenance, weather, channel blocks | – | FR-317, FR-326 |
| SCR-AR-08 Pool logs | Water readings with ranges | Out of range | FR-343 |
| SCR-RE-01–04 Reports | Catalogue (licensed only), viewer, schedules, exports | Async export | FR-435–455 |
| SCR-SE-01–03, 07–14 Settings | Tenant, locations, facilities, policies with **effective value + source level** indicator, roles matrix editor, staff, templates (DLT IDs, WhatsApp approval status), tax, gateway, set-up wizard, audit log | Invalid config → blocked save | FR-020–030, FR-042, FR-262 |
| SCR-MP-03/04 Book & bookings | Line chooser (licensed only), slot lists, booking QR share | Booking window closed (PAYG 7 days) | FR-474 |
| SCR-MP-05 My plan | Plan, ledger summary, entitlements, day-wallet balance with estimated end | – | FR-472 |
| SCR-MP-07 Pay & invoices | Dues, renew, AutoPay set-up, invoice PDFs | – | FR-475 |
| SCR-MP-08 Profile & my data | Profile, consents toggles, download my data, delete account | – | FR-476 |
| SCR-MP-09 Public booking widget | Embeddable; PAYG grid + OTP sign-up + payment | – | FR-480 |
| SCR-MP-11 Self-service kiosk | Check-in by QR, leave-cancel OTP, today's bookings; auto-reset after 30 s idle | – | FR-155 |
| SCR-MP-12 Guest waiver | Name, mobile OTP, waiver text, accept | Expired link | FR-311 |

## 5. Design system

The machine-readable tokens live in [design/DESIGN.md](design/DESIGN.md). This section gives the rules.

### 5.1 Foundation

- **Library posture:** shadcn/ui (Base UI primitives, the CLI default since July 2026) + Tailwind CSS v4, wrapped in the shared `ui` package. DESIGN.md specifies only the deltas. Storybook documents every component with EN/HI and light/dark stories.
- **Token tiers:** raw palette → semantic tokens (`surface`, `text`, `primary`, `success`, `danger`, `warning`, `info`, line accents) → component tokens. Components never use raw hex values.
- **Tenant theming:** the tenant sets a brand primary colour and logo. The platform **auto-adjusts** lightness until the colour reaches 4.5:1 contrast on white (and on dark surfaces), and the Owner sees a preview with a contrast badge. Status colours (allow/deny/warning) are **not themeable**.
- **Density modes:** `comfortable` (member PWA, owner mobile), `compact` (back-office tables), `kiosk` (gate display, attendant tablet, lifeguard board: base font 20 px, targets ≥ 56 px).
- **Modes:** light (default) and dark for all apps; kiosk displays default to a dark high-contrast theme.

### 5.2 Domain components (built on top of shadcn primitives)

| Component | Purpose | Key a11y / behaviour notes |
|---|---|---|
| `AppFrame`, `LocationSwitcher`, `NavRail` | Shared frame across zones; nav from the manifest | Same DOM order in every zone; skip link; current location announced |
| `CapabilityGate` | Renders children only when the capability is licensed + enabled + configured; otherwise renders nothing, a set-up card or an Owner hint | Server-checked; the client gate is cosmetic only |
| `LicenceBanner` | Grace / restricted / suspended banner | `role="status"`; not dismissible in restricted state |
| `GateDecisionBanner` | Allow / deny / warning display with icon, reason, action | Colour + icon + text; `aria-live="assertive"` on the desk console |
| `MemberCard` | Photo, name, status chips, plan, dues, leave | Masked fields per permission |
| `StatusChip` | Subscription, leave, booking, licence states | Text label always present |
| `OtpInput` | 6 boxes acting as one field, `autocomplete="one-time-code"`, paste allowed, resend timer | WCAG 3.3.8: no cognitive test; screen reader reads as one field |
| `LeaveRangePicker` | Range calendar with min/max rules + text alternative | WCAG 2.5.7 alternative to drag |
| `ExtensionTimeline` | Term, leave, extensions, cap visual | Data table equivalent for screen readers |
| `MoneyAmount`, `MoneyInput` | ₹ formatting (en-IN grouping), paise precision | Tabular numerals; reads "rupees" |
| `GstBreakdown` | Taxable value, CGST/SGST or IGST, total | Table semantics |
| `PaymentPanel` | Mode selector, UPI QR, status polling, split tender | Status changes announced |
| `BookingGrid`, `SlotCell`, `HoldTimer` | Arena grid with states and holds | Grid role with arrow-key navigation; cell label e.g. "Court 3, 7 pm, free, ₹600" |
| `CapacityMeter` | Occupancy vs capacity (thermal, pool, tier usage) | Value + max as text |
| `SessionTimer` | Thermal session elapsed | Not only colour at overtime |
| `ConsentPanel` | Consent toggles with versioned text | Each consent separate; no pre-ticked boxes |
| `ApprovalTask` | Request vs limit, approve/reject | SoD: own requests disabled with an explanation |
| `AuditTrail` | Before/after diff list | – |
| `KpiTile`, `TrendSparkline`, `Heatmap` | Dashboards and reports | Each chart has a table view toggle |
| `EmptyState`, `SetupChecklist`, `ErrorSummary`, `OfflineBanner` | State patterns in §4.1 | Focus management on error summary |
| `KioskFrame` | Full-screen, idle reset, wake lock, reconnect | No browser chrome; exit needs a staff PIN |

### 5.3 Accessibility (WCAG 2.2 AA) – specific requirements

| Criterion | Requirement in this product |
|---|---|
| 1.4.3 / 1.4.11 Contrast | Text ≥ 4.5:1, UI components ≥ 3:1, including tenant brand colours (auto-adjusted) and grid cell states |
| 1.4.1 Use of colour | Decision, booking, licence and status states always pair colour with icon, pattern or text |
| 1.4.10 Reflow | Back-office screens usable at 320 CSS px except data grids, which scroll in their own region |
| 2.1.1 Keyboard | Every flow (including booking grid and calendars) is fully keyboard-operable; desk shortcuts documented in Help |
| 2.4.11 Focus not obscured | Sticky headers, toasts and the bottom tab bar never cover the focused element |
| 2.5.7 Dragging movements | Drag-and-drop (spa calendar, blocks) always has a click/keyboard alternative |
| 2.5.8 Target size | ≥ 24 × 24 px minimum; ≥ 44 × 44 px in PWA and tablets; ≥ 56 px in kiosk mode |
| 3.2.6 Consistent help | Help entry in the same place in every zone (top bar) and in the PWA (Profile) |
| 3.3.7 Redundant entry | Data entered once in a flow is pre-filled later (e.g. mobile from lookup → registration → OTP) |
| 3.3.8 Accessible authentication | OTP fields allow paste/autofill; passkeys supported; no CAPTCHA puzzles |
| 4.1.3 Status messages | OTP sent, payment status, hold timers, gate decisions announced via live regions |
| Testing | axe in CI for every Storybook story and Playwright page; manual screen-reader pass (NVDA + TalkBack) before each release |

### 5.4 Language and localisation (English + Hindi)

- Every user-facing string comes from message catalogues (ICU MessageFormat, plural rules). **No string concatenation.** The Hindi review is done by a native speaker before release.
- **Fonts:** Inter (Latin) and Noto Sans Devanagari (Hindi), with matching x-height; Devanagari line height +10%.
- **Numbers and money:** `Intl` with `en-IN` / `hi-IN` → ₹1,23,456.00 (Indian grouping). Digits stay Western Arabic in Hindi (ASSUMPTION – common practice in Indian apps).
- **Dates:** `05 Mar 2027` (EN) / `05 मार्च 2027` (HI); times in 12-hour format with am/pm for members, 24-hour as a staff option.
- **Language switch:** in the profile (member) and the user menu (staff); stored per user. Gate display and kiosk show both languages at once on the idle screen.
- **Layout:** components tolerate +35% length; no text in images; no truncation of reason messages on deny.
- **Message templates** (WhatsApp/SMS) are kept separately per language and registered with DLT per language.

### 5.5 Member PWA specifics

- Installable (manifest scope `/m/`), with an install prompt after the second visit. iOS needs install for web push, so the UX explains this on iOS (GAP-47).
- Offline: shell, last plan status and QR (within the signed validity window) are cached; bookings and payments need a connection, with a clear offline message.
- Performance budget: first load ≤ 170 KB JS (gzip) for `/m`; LCP < 2.5 s on a mid-range Android phone over 4G (NFR-007).
- Brightness boost and screen-awake while the QR is shown (where supported).
- Deep links from WhatsApp messages open the right screen (leave confirmation, booking, pay link).

### 5.6 Kiosk mode (gate display, front-desk console, attendant tablet, lifeguard board, self-service kiosk)

| Rule | Detail |
|---|---|
| Device set-up | Chrome kiosk / Android lock-task mode; device registered to a location and zone; staff PIN to exit |
| Session | Device-bound session (no personal staff login on public kiosks); desk console uses the staff login with a 12-h shift session and re-auth for refunds and overrides |
| Idle | Public kiosks reset to idle after 30 s; no data from the previous user remains |
| Privacy | First name + initial only; no amounts, no mobile numbers |
| Resilience | Auto-reconnect; offline indicator; screen wake lock; auto-reload at night |
| Audio | Distinct allow and deny tones (volume configurable); never audio-only |
| Size | Base font 20 px; targets ≥ 56 px; high-contrast dark theme |

## 6. Performance budgets (front end)

| Surface | Budget |
|---|---|
| Desk console (`/desk`) | Interactive < 2 s on desk PC; new entry event visible < 500 ms after the server decision |
| Booking grid | Render 30 units × 17 h in < 1 s; hold response feedback < 300 ms (optimistic "holding…" state) |
| Owner dashboard (mobile) | LCP < 2.5 s; tiles stream in progressively |
| Cross-zone navigation | Frame and skeleton visible < 1 s after the hard navigation (shared cached CSS/fonts via common asset prefix – Architect) |
| Member PWA | JS ≤ 170 KB gzip first load; INP < 200 ms |

## 7. Open UX questions

| # | Question | Proposed default | Owner |
|---|---|---|---|
| UXQ-1 | Do desks have a customer-facing tablet or second screen for consents and the UPI QR? | Supported but optional; fallback = consent link in the OTP message | Product owner / pilot tenants |
| UXQ-2 | Product name and platform brand (for login, PWA install name and default theme)? | Working name; neutral teal theme in DESIGN.md | Product owner |
| UXQ-3 | Feature-package mechanism for embedding line widgets in `/desk` | Shared workspace packages, versioned in the monorepo | Architect |
| UXQ-4 | Offline QR validity in the PWA (signing approach) | Time-boxed signed QR valid ≤ 24 h offline | Architect / Security |
| UXQ-5 | Platform console on a separate host | Yes | Architect |
| UXQ-6 | Gate display hardware (screen next to the turnstile) at pilot sites? | Optional; device screen is enough for MVP | Pilot tenants |
| UXQ-7 | Hindi only, or regional languages in Phase 1.5 (Marathi, Tamil, …)? | EN + HI at launch; catalogue-ready for more | Product owner |

## 8. Hand-off

- **To the Architect:** zone/path ownership (§2.1), the platform-console zone, the desk feature-package approach (§2.3), the navigation manifest from licences and permissions (§2.2), the offline QR (UXQ-4) and the performance budgets (§6).
- **To the PO (stories):** every screen ID and journey is a story source. Each story's acceptance criteria must include its empty, loading, error, licence and offline states from §4.1.
- **Prototype:** the next step is a clickable prototype of UJ-01 (walk-in < 3 min), UJ-02/03 (gate + leave) and UJ-06 (booking grid) for pilot usability testing. NFR-005 is verified at the pilot.

---
*Change log:* v0.1 (30 Nov 2026) – first draft by the UX Designer agent.
