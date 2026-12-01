# Product Packaging, Configuration and Licensing

| Item | Detail |
|---|---|
| Document | Platform and product packaging analysis (BMAD Phase 1 – Analysis addendum) |
| Date | 30 Nov 2026 · Status: Draft – needs product owner sign-off |
| Source | **Product owner direction, 30 Nov 2026** (traced as `PO-DIR-01`), plus BRD sections cited inline |
| Related | [project-brief.md](project-brief.md) · [requirements-gaps.md](requirements-gaps.md) · [domain-glossary.md](domain-glossary.md) |

## 1. Product owner direction (source requirement)

> **PO-DIR-01 (30 Nov 2026):** The solution must act as a **platform and a product**. Features must be **configuration driven**. We will sell to **Gym, Spa or Sports Arena separately**. Not every centre has every facility, so we must be able to **configure each client location** with only what it has, and **licences are charged accordingly**.

**Why this is new.** The BRD assumes one tenant runs the whole feature set. It makes behaviour configurable **[BRD 3]**, and it lets plans sell gym, spa, sauna and sports separately to *members* **[BRD 6.7]**. But it never defines how **we** package and sell the software to *businesses*, or how features are switched on per location by licence. This document fills that gap. Every requirement below traces to **PO-DIR-01**, and to the BRD where one applies.

*Recommendation:* add a section "Platform packaging and licensing" to the BRD (v3.1) so the BRD stays the single source of truth.

## 2. Three layers: Platform → Product lines → Add-ons

```mermaid
flowchart TB
  subgraph CORE["Platform Core – included in every licence"]
    C1[Tenant, locations & configuration<br/>BRD 3]
    C2[Identity, RBAC, audit<br/>BRD 2]
    C3[Customer / member registry & consent<br/>BRD 4]
    C4[Access control engine & device integration<br/>BRD 5]
    C5[Billing, payments, GST<br/>BRD 12.1]
    C6[Notifications & OTP<br/>BRD 12.2]
    C7[Member portal PWA – shell<br/>BRD 13.2]
    C8[Core dashboard for licensed lines<br/>BRD 14.1]
  end
  subgraph LINES["Product lines – sold separately per location"]
    G[GYM<br/>plans, leave, extensions,<br/>day-wallet, family, gym floor<br/>BRD 6, 7, 8]
    S[SPA<br/>services, resource booking,<br/>intake, therapists, packages,<br/>gift cards, retail POS<br/>BRD 9, 6.7]
    A[SPORTS ARENA<br/>venue model, booking grid,<br/>rate cards, PAYG, guests<br/>BRD 11.1–11.4, 11.8]
  end
  subgraph ADDONS["Add-ons – attach per location"]
    T[Thermal: sauna / steam / ice bath<br/>BRD 10]
    P[Pool & aquatics<br/>BRD 11.5]
    AC[Academies & events<br/>BRD 11.6]
    CRM[CRM & retention<br/>BRD 13]
    AN[Advanced analytics & P&L<br/>BRD 14.2]
    DV[Extra device brand<br/>BRD 5.4]
    INT[Integrations: channels, PMS, IoT,<br/>accounting – BRD 9.6, 11.7, 16]
  end
  CORE --> LINES --> ADDONS
```

### 2.1 Capability map

| Package | Type | Capabilities (BRD trace) | Can be sold alone? |
|---|---|---|---|
| **Platform Core** | Always included | Tenant/location set-up and configuration catalogue [3]; staff, roles, permissions, approvals, audit [2]; customer registry, consent, DPDP rights [4]; check-in methods, gate decision engine, offline whitelist, device adapter (1 brand), simulator [5]; invoices, payments, dues, refunds, cash closing [12.1]; OTP and reminders [12.2]; member portal shell [13.2]; dashboard tiles for licensed lines [14.1]; staff attendance [5.5] | No – bundled with any line |
| **GYM** | Product line | Gym plans (weekly → yearly, day-pack, day-wallet, family) [6]; entitlements and bundles [6.7]; leave/freeze [7]; extensions and goodwill [8]; gym-floor zone; trainer views; gym reports (membership, renewals, attendance, leave, day-wallet) [14.2] | Yes |
| **SPA** | Product line | Service catalogue [9.1]; therapist + room + equipment booking, couples, itineraries, waitlist [9.2]; intake and contraindications [9.3]; therapist rosters and commission [9.4]; retail POS [9.5]; service packages and gift cards [6.7]; spa memberships [6.7]; spa reports (RevPATH, utilisation, no-show) [14.2] | Yes |
| **SPORTS ARENA** | Product line | Sport → Facility → Bookable unit model, layouts, parent/child [11.1]; booking engine, holds, waitlist, open play [11.2]; customer types and rate cards, PAYG, guests [11.3]; payments, hour packs, cancellations, split payment, rentals [11.4]; arena edge cases [11.8]; sports-only memberships [6.7]; arena reports [14.2] | Yes |
| **Thermal** | Add-on | Facility set-up, seat-quota slots, door entitlement, timers, safety declaration, hygiene logs [10] | No – attaches to Gym, Spa or Arena (QUESTION LQ-2) |
| **Pool & aquatics** | Add-on | Lanes, depth zones, sessions, lifeguard gate, water-quality logs, swim lessons [11.5] | No – attaches to Arena (QUESTION LQ-3) |
| **Academies & events** | Add-on | Coaching batches, tournaments, corporate/party bookings [11.6] | Attaches to Arena (or Gym for group coaching – Phase 2) |
| **CRM & retention** | Add-on | Leads, trials, at-risk tiers, campaigns, call lists, NPS [13.1, 13.2] | Attaches to any line |
| **Advanced analytics** | Add-on | P&L with expenses, cohorts, LTV, cross-sell, scheduled exports [14.2] | Attaches to any line |
| **Extra device brand** | Add-on | Second/third adapter (Suprema, Matrix, Hikvision) [5.4] | Per location |
| **Integrations** | Add-on | Aggregator channel sync [11.7], hotel PMS [9.6], sauna/lighting IoT [10.3, 11.2], accounting export [16] | Per tenant or per location |
| **Usage** | Metered pass-through | SMS (DLT), WhatsApp, e-mail volume; payment gateway fees stay between the tenant and the gateway | Always |

*ASSUMPTION:* the capability map follows BRD module boundaries and build prompt Part A modules, so each package maps cleanly to backend modules and frontend zones.

## 3. The configuration hierarchy with licensing

BRD 3 defines four configuration levels (Platform → Tenant → Branch → Plan). PO-DIR-01 adds a **licence layer** and a **facility layer**:

```mermaid
flowchart LR
  PL[Platform<br/>product catalogue,<br/>price book, defaults] --> TN[Tenant<br/>contract, account,<br/>tenant policies]
  TN --> LOC[Location / Branch<br/>licensed lines & add-ons,<br/>hours, devices]
  LOC --> FAC[Facility<br/>gym floor, spa room,<br/>sauna, court, pool]
  FAC --> OFF[Offering<br/>plan, service, rate card,<br/>slot template]
```

### 3.1 The three-gate rule

A capability is available at a location only when **all three** gates are open:

1. **Licensed** – an active licence covers that product line or add-on **at that location** (vendor-controlled).
2. **Enabled** – the tenant has switched the capability on for that location (tenant-controlled; e.g. licensed for Arena but not yet live).
3. **Configured** – the facilities it needs exist at that location (e.g. Arena is licensed and enabled, but booking only appears once at least one bookable unit exists).

Examples:

| Client | Location | Licences | Facilities configured | What staff and members see |
|---|---|---|---|---|
| FitZone (gym chain) | Andheri | Gym + Thermal | Gym floor, 1 dry sauna | Gym plans, leave, check-in, sauna booking. No spa or arena menus anywhere. |
| FitZone | Thane | Gym | Gym floor | Gym only. A "Gym + Sauna" bundle **cannot be sold** here. |
| Serene Spa | Bandra | Spa + Thermal | 6 rooms, steam room | Spa booking, intake, POS, steam slots. No leave, no gym plans. |
| PlayArena | Pune | Arena + Pool + Academies | 6 badminton courts, 2 turfs, 25 m pool | Booking grid, rate cards, lane booking, coaching batches. No gym. |
| Club One | Bengaluru | Gym + Spa + Arena + Thermal + Pool + CRM | Everything | Full platform, cross-sell reports. |

## 4. Licensing model

### 4.1 Licence metric – options

| Option | How it charges | Pros | Cons |
|---|---|---|---|
| A. Flat per location per line | ₹X per location per month per product line | Simple to sell and bill | A 6-court arena pays the same as a 30-court one |
| **B. Per location per line, tiered by size** (recommended) | Tier per line: Gym by **active members**, Spa by **treatment rooms**, Arena by **bookable units** (courts, nets, lanes) | Fair; grows with the client; maps to things we already count | Needs metering and tier-change rules |
| C. Per facility / unit | ₹ per court, per room, per sauna | Very granular | Complex quotes; punishes adding small facilities |
| D. % of transaction value | Share of bookings/payments | Aligns with client revenue | Raises payment-aggregator questions (GAP-44); clients dislike it |

**ASSUMPTION (recommended default): Option B.** Per location, per product line, size-tiered; add-ons priced per location; messaging billed by usage. Tier bands and prices are a commercial decision (LQ-1). Illustrative bands only:

| Line | Tier metric | S | M | L |
|---|---|---|---|---|
| Gym | Active members at the location | ≤ 500 | ≤ 1,500 | > 1,500 |
| Spa | Treatment rooms | ≤ 3 | ≤ 8 | > 8 |
| Arena | Bookable units (child units count; parents do not) | ≤ 5 | ≤ 15 | > 15 |

### 4.2 Licence lifecycle

```mermaid
stateDiagram-v2
  [*] --> Trial
  Trial --> Active: contract signed / first payment
  Trial --> Expired: trial ends unpaid
  Active --> Grace: licence invoice overdue
  Grace --> Active: paid
  Grace --> Restricted: grace ends
  Restricted --> Active: paid
  Restricted --> Suspended: restricted period ends
  Suspended --> Active: paid + reactivation
  Suspended --> Terminated: notice period ends
  Active --> Terminated: client cancels
  Expired --> [*]
  Terminated --> [*]: data export window, then deletion
```

| State | Back office | Members / gate | Data |
|---|---|---|---|
| Trial | Full (time-boxed, e.g. 30 days – LQ-5) | Full | Kept |
| Active | Full | Full | Kept |
| Grace | Full + banner to Owner | Full | Kept |
| Restricted | **Read-only + payments/renewals only** (so the client can earn money to pay us) | **Full** – paid members are never punished | Kept |
| Suspended | Owner can log in to pay and export only | Gate allows already-paid, valid members (offline whitelist keeps working); no new sales or bookings | Kept |
| Terminated | Export window (e.g. 30 days) | Off | Deleted after the window, except legally retained financial and audit records (DPDP, BRD 16) |

**Safety and fairness principles (non-negotiable):**
- LIC-P1: Licence enforcement must **never** block entry for a member who has paid for a valid subscription, until termination.
- LIC-P2: Licence enforcement must **never** disable safety functions: pool lifeguard gate, incident logs, sauna timers, fail-safe exit **[BRD 5.3 #8, 10.3, 11.5]**.
- LIC-P3: Licence enforcement must **never** delete or hide data silently. Downgrading a line makes its data read-only, never deleted.
- LIC-P4: Licence changes are audited **[BRD 2.2]**.

### 4.3 Upgrades, downgrades and tier changes

- **Add a line or add-on** at a location: effective immediately (pro-rata invoice). The tenant then enables and configures it.
- **Remove a line** at a location: effective at the end of the billing period. Existing member subscriptions and bookings for that line run to their end. No new sales. Data becomes read-only.
- **Tier overage** (e.g. the gym grows past 500 active members): soft limit. Warn the Owner at 90%; at 100% move to the next tier from the next billing cycle. **Never hard-block** member sales (ASSUMPTION – LQ-6).

## 5. Requirements derived from PO-DIR-01

These are seeds for the PM's FR list (Phase 2). IDs are provisional.

| ID | Requirement | Priority | Phase |
|---|---|---|---|
| LIC-01 | The platform holds a **product catalogue** of product lines, add-ons and usage items, each mapped to the capabilities (modules, features, zones, reports) it unlocks. | Must | MVP |
| LIC-02 | A Platform Admin can create a **tenant account and contract**, and assign licences **per location** (line or add-on, tier, start/end date, price, billing cycle). | Must | MVP |
| LIC-03 | Every module checks the **three-gate rule** (licensed → enabled → configured) for the location in context, on the server for every API call and in the UI for every menu and zone. | Must | MVP |
| LIC-04 | The tenant Owner can **enable or disable** licensed capabilities per location and see what each location is licensed for. | Must | MVP |
| LIC-05 | **Facility configuration per location** with only the facilities that location has: gym floor, spa rooms, thermal facilities, arena units, pools **[BRD 10.1, 11.1]**. | Must | MVP |
| LIC-06 | Plans, bundles, services and rate cards can only include entitlements for lines licensed **at the locations where they are sold** (e.g. a "Gym + Sauna" bundle needs Gym + Thermal at that location) **[BRD 6.7]**. | Must | MVP |
| LIC-07 | Multi-location plans **[BRD Q11]** are valid only at locations licensed for every line the plan uses. Templates sync only to devices at those locations **[BRD 5.3 #17]**. | Must | MVP |
| LIC-08 | **Licence lifecycle** (trial, active, grace, restricted, suspended, terminated) with the enforcement table in §4.2 and principles LIC-P1–P4. | Must | MVP |
| LIC-09 | **Usage metering** per location: active members, treatment rooms, bookable units, devices, messages sent. | Must | MVP |
| LIC-10 | **Licence invoicing** from the vendor to the tenant: GST invoice, pro-rata on changes, payment by UPI AutoPay / e-mandate. | Should | MVP (manual invoicing acceptable at first – LQ-7) |
| LIC-11 | **Tier alerts** to the Owner at 90% and 100% of a tier limit; tier upgrade from the next cycle. | Should | MVP |
| LIC-12 | **Licence dashboard** for the vendor: tenants, locations, lines, MRR, trials, overdue, usage. | Should | 1.5 |
| LIC-13 | **Self-service upgrade** by the tenant Owner (add a line or add-on from the app). | Could | 1.5 |
| LIC-14 | **Feature flags separate from licences:** flags control rollout (MVP vs 1.5 features); licences control commercial entitlement. Both must be satisfied. | Must | MVP |
| LIC-15 | **Tenant branding** (logo, colours, member-app name) per tenant **[BRD 3 "Branding"]**. White-label app per tenant is a QUESTION (LQ-8). | Should | MVP (branding) |
| LIC-16 | All licence and enablement changes are written to the audit log **[BRD 2.2, 16]**. | Must | MVP |

## 6. Effects on other artifacts

| Artifact | Change |
|---|---|
| Project brief | Platform/product positioning; Platform Admin and a new **Platform Sales / Account Manager** persona become primary for onboarding; licensing in MVP scope (see brief §6.1) |
| Epic catalogue (build prompt Part C) | **New EPIC-20 – Platform packaging & licensing (MVP, foundation)** – must land right after EPIC-01/02, because every other module checks entitlements |
| EPIC-02 (tenant, branch & configuration) | Adds the facility layer and per-location enablement |
| Frontend zones | Zones and menus appear only when their line is licensed and enabled at the user's current location (e.g. the `spa-sauna` zone is hidden for a gym-only client) |
| RBAC | New platform permissions: `platform.tenant.manage`, `platform.licence.assign`, `platform.licence.override`, `tenant.capability.enable`; Owner sees licences read-only |
| Reports | Cross-sell reports need ≥ 2 lines; report menus follow licences |
| Architecture (Phase 3 – for the Architect, not decided here) | A central entitlement check that modules consult through a public API; licence state in the offline whitelist so the gate follows LIC-P1/P2 |

## 7. Open questions for the product owner

| # | Question | Proposed default | Risk if wrong |
|---|---|---|---|
| LQ-1 | Licence metric and price bands? | Option B (per location × line, size tiers) + add-ons + usage | Under-pricing large clients, or a model that is too complex to sell |
| LQ-2 | Is **Thermal** an add-on (to any line) or part of Spa? | Add-on attachable to Gym, Spa or Arena | Spa-only clients may expect sauna included |
| LQ-3 | Is **Pool** an Arena add-on or its own product line (swim-only centres)? | Arena add-on; a swim-only centre buys Arena (S) + Pool | Swim schools may find "Arena" naming confusing |
| LQ-4 | Is **CRM** an add-on or part of every line? | Add-on (basic reminders stay in Core) | Lost upsell, or a weaker base product |
| LQ-5 | Trial length and trial limits? | 30 days, 1 location, simulator + 1 device | Abuse or slow conversion |
| LQ-6 | Hard or soft enforcement of tier limits? | Soft (warn, then upgrade next cycle) | Revenue leakage vs client anger |
| LQ-7 | Who invoices licences – our own billing in the platform, or an external billing tool (e.g. Zoho Billing, Chargebee) at first? | Platform metering + external billing tool for MVP | Building SaaS billing delays the client-facing MVP |
| LQ-8 | White-label member app per tenant (own app-store listing)? | No – tenant branding inside one PWA | Large chains may require their own app |
| LQ-9 | Sales model: direct only, or resellers / partners (e.g. device dealers like eSSL distributors)? | Direct for MVP; reseller hierarchy in Phase 2 | Missing a strong Indian channel |
| LQ-10 | Billing cycle and currency for licences: monthly vs annual prepay; INR only? | Monthly or annual (discount); INR | Cash-flow and churn |
| LQ-11 | Data retention after termination: export window length? | 30 days export, then delete (legal records retained) | DPDP and contract disputes |
