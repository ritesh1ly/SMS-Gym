---
id: 1
type: story
title: "A Platform Admin licenses a location for Gym and Thermal"
parent: epic-licensing
covers: [R1, R7]
after: ['2.3', '2.5', '3.1']
refined: true
hitl: false
risk: high
---

# A Platform Admin licenses a location for Gym and Thermal

## Description

Vendor staff get the platform console on its own host. There they keep the product catalogue, create tenants and contracts, and assign audited per-location licences. The console also lists support-access requests from story 2.6. This story sets up the shared `licence.changed` analytics event that the later licensing stories reuse.

## Requirements

1. **Licence a location for Gym and Thermal** (R1 / FR-003, LIC-02)
   **Given** tenant FitZone with location Andheri and no licences
   **When** a Platform Admin assigns Gym at tier M and the Thermal add-on, each with start date, end date, price, billing cycle and trial flag, on SCR-PC-03
   **Then** both licences show on Andheri's licence table with their tier, dates, price, cycle and state
   **And** no other location of FitZone gains either licence.

2. **Catalogue maps items to capabilities** (R1 / FR-001, LIC-01)
   **Given** a Platform Admin on SCR-PC-05
   **When** they view or edit a product line, add-on or usage item
   **Then** each item shows the capabilities it unlocks
   **And** a licence can only be assigned for an item that exists in the catalogue.

3. **Create tenant and contract** (R1 / FR-002, LIC-02)
   **Given** a Platform Admin on SCR-PC-01
   **When** they create a tenant with legal name, GSTIN, billing contact and sales owner
   **Then** the tenant and its contract appear on SCR-PC-02
   **And** a missing legal name or an invalid GSTIN is refused with a field-level message.

4. **Add-on needs a line at the same location** (R1 / packaging §2.1, PRD P-03, P-04)
   **Given** Thane is licensed for no product line
   **When** a Platform Admin assigns the Thermal add-on to Thane
   **Then** the assignment is refused with a message that Thermal attaches to Gym, Spa or Arena at that location
   **And** Pool is likewise refused at a location without an Arena licence.

5. **Overlapping licences are rejected** (R1 / FR-003; architecture §4.4)
   **Given** Andheri has Gym from 1 Jan to 31 Dec
   **When** a Platform Admin assigns Gym to Andheri from 1 Jun to 31 May next year
   **Then** the assignment is refused because the dates overlap the existing Gym licence
   **And** a Gym licence starting 1 Jan next year is accepted.

6. **Invalid licence input is refused** (R1 / FR-003)
   **Given** a Platform Admin assigning a licence
   **When** the end date is before the start date, the price is negative, or the tier is not one defined for that line
   **Then** the save is refused with field-level messages and nothing is stored.

7. **Platform Sales proposes, Platform Admin approves** (R1 / FR-003; PRD §7 `platform.licence.assign`)
   **Given** a Platform Sales user
   **When** they assign Gym M to Andheri
   **Then** the licence is stored as a proposal that does not open the licensed gate
   **And** it takes effect only after a Platform Admin approves it, and the Platform Sales user cannot approve it.

8. **Licence changes are audited** (R1 / FR-014, LIC-16, LIC-P4)
   **Given** any licence assignment, change of tier, dates or price, or approval
   **When** it is saved
   **Then** the audit log holds one entry with actor, tenant, location, item, before and after values and time.

9. **`licence.changed` analytics event** (R7 / PRD §10.2)
   **Given** a licence is created or changed
   **When** the change is saved
   **Then** one `licence.changed` event is emitted with line or add-on, tier, from state, to state, tenant id, location id, occurred-at (UTC) and actor role
   **And** the event holds no personal data.

10. **Support-access requests are visible** (R1 / FR-049; ADR-017)
    **Given** a pending support-access request from story 2.6
    **When** a Platform Admin opens SCR-PC-06
    **Then** the request shows with tenant, requester, requested hours and status
    **And** approved, expired and rejected requests show with their status too.

11. **Console is a separate host and session** (R1 / ADR-017)
    **Given** a valid tenant staff session, even an Owner's
    **When** it calls a console page or console API
    **Then** the call is refused
    **And** a console session reaches only the licensing, tenant creation, usage and support-access APIs.

12. **Platform permissions stay with vendor staff** (R1 / ADR-017; PRD §7)
    **Given** an Owner editing a custom role
    **When** they try to add any `platform.*` permission
    **Then** the permission is not offered and an API attempt is refused.

13. **Permission denied per role** (R1 / PRD §7)
    **Given** a Platform Sales user, and separately a tenant Owner
    **When** the Platform Sales user creates a tenant, edits the catalogue or requests support access, and the Owner calls any console API
    **Then** each call is refused with a permission error and nothing changes.

14. **No member PII in the console** (R1 / PRD §7.1; ADR-017)
    **Given** a Platform Admin without approved support access
    **When** they open any console screen for FitZone
    **Then** no member names, mobile numbers or IDs are shown or returned.

15. **Tenant isolation** (R1 / initiative C4)
    **Given** FitZone and Serene Spa both have licences
    **When** the licence list for FitZone's Andheri is read
    **Then** only FitZone licences are returned.

## Constraints

| Permission | Roles | Use here |
|---|---|---|
| `platform.tenant.manage` | Platform Admin | Tenants and contracts |
| `platform.licence.assign` | Platform Admin; Platform Sales proposes, Platform Admin approves | Licences per location |
| `platform.catalogue.manage` | Platform Admin | Product catalogue |
| `platform.supportAccess.request` | Platform Admin | Support-access list |

| Config key | Default | Use here |
|---|---|---|
| `licence.trial.days` | 30 | Default trial length when the trial flag is set |
| `platform.supportAccess.maxHours` | 24 | Shown on support-access requests |

- Money is held in paise and shown with ₹ and Indian grouping.

## Boundaries

- Licence states, timed transitions and overrides belong to story 3; this story only creates licences in their first state.
- The three-gate check and the Owner's Capabilities page belong to story 2.
- Usage and tiers (SCR-PC-04) belong to story 4.
- Support-access request, approval and expiry rules stay in epic-identity-rbac-audit (story 2.6); this story only lists them.
- Edge snapshot licence flags are applied in epic-access-control.
- The licence dashboard (SCR-PC-07) and Owner self-service upgrade belong to epic-licence-ops-corporate.
- Native licence invoicing is Phase 2 (FR-018).
- Must not change: tenant staff sign-in and sessions from epic-identity-rbac-audit.

## References

- parent — docs/initiative-sms-gym-platform/tickets/epic-licensing/epic-licensing.md, Requirements R1, R7
- prd — docs/prd.md, §4.1 FR-001–FR-004, FR-014; §6.1; §7.2 platform permissions; §10.2 `licence.changed`
- prd — docs/product-packaging-and-licensing.md, §2.1 capability map, §4.1, §4.2 LIC-P4, §5 LIC-01, LIC-02, LIC-16
- architecture — docs/adr/ADR-017-platform-console-host.md
- architecture — docs/adr/ADR-013-licensing-capability-gate.md
- architecture — docs/architecture.md, §4.4 licensing row, §5.3 licensing ERD, §7.1
- design — docs/ux-spec.md, §2.1 platform-console zone, UJ-09, SCR-PC-01, SCR-PC-02, SCR-PC-03, SCR-PC-05, SCR-PC-06, §4.1 state patterns
- design — docs/design/DESIGN.md
- glossary — docs/domain-glossary.md, §9a

## Notes

- Open question: LQ-1 licence metric and price bands; the S/M/L bands are illustrative, so tiers come from the catalogue, not fixed values.
- Open question: LQ-7 which external billing tool issues licence invoices; this story stores price and cycle only.
- Open question: LQ-10 billing cycles allowed (monthly, annual) and INR only.
- Open question: UJ-09 has Platform Sales add the location and invite the Owner; story 3.1 has the Owner set up locations. Who creates the first location and sends the Owner invite?
- Open question: which state a newly approved licence starts in when the trial flag is off (Active is assumed).
- Test levels: unit (overlap and add-on rules), module (licence assignment, audit, event), contract (console APIs), E2E Playwright on the console, security negative tests per role (PA, PS, OWN, MGR).
- Definition of Done: build prompt Part D (epic constraint C12).
- Extra check: try to reach the console host from a tenant session and a tenant host from a console session in staging; both are refused.
