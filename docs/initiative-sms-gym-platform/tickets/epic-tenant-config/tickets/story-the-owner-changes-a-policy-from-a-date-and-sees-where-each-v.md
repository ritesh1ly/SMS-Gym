---
id: 3
type: story
title: "The Owner changes a policy from a date and sees where each value comes from"
parent: epic-tenant-config
covers: [R3]
after: [1, 2]
refined: true
hitl: false
risk: medium
---

# The Owner changes a policy from a date and sees where each value comes from

## Description

The PRD §6 configuration catalogue is loaded, so every parameter has a key, type, default, allowed levels and validation. The Owner sets values at the levels a parameter allows, from a chosen date, and SCR-SE-07 shows the effective value and the level it comes from. Every other module reads policy through the effective value resolver, so this story is what makes business rules configuration rather than code.

## Requirements

1. **Catalogue is loaded with defaults** (R3 / FR-023)
   **Given** a new tenant with no values of its own
   **When** the Owner opens SCR-SE-07
   **Then** every parameter in scope (see Constraints) shows its default from PRD §6 with the source "default"
   **And** each parameter shows the levels where it may be set

2. **Value from a future date** (R3 / FR-024, FR-026)
   **Given** `leave.minContinuousDays` is 14 at tenant level
   **When** the Owner sets it to 21 for one plan, effective from the 1st of next month
   **Then** for that plan the resolver returns 14 with source "tenant" today
   **And** returns 21 with source "plan" from the 1st of next month, while other plans keep 14 from "tenant"

3. **Lower level only where allowed** (R3 / FR-023)
   **Given** `otp.length` may be set at platform level only
   **When** the Owner tries to set it at tenant level
   **Then** the save is refused with a field-level message that the parameter cannot be set at this level

4. **Out-of-range value is rejected** (R3 / FR-025)
   **Given** `leave.minContinuousDays` allows 1–60
   **When** the Owner saves 0, 61 or "ten"
   **Then** each save is blocked with a field-level message giving the allowed range
   **And** the error summary at the top takes focus and nothing is saved

5. **Cross-field rule is enforced** (R3 / FR-025)
   **Given** the effective `leave.minContinuousDays` for a plan is 14
   **When** the Owner sets `leave.maxDaysPerLeave` to 10 for that plan
   **Then** the save is blocked with a message that the maximum must be at least the minimum

6. **Sauna occupancy within the confirmed safe capacity** (R3 / FR-025)
   **Given** a sauna whose Owner-confirmed safe capacity is 6
   **When** the Owner sets `thermal.maxOccupancy` to 7 for that facility
   **Then** the save is blocked with a message naming the safe capacity

7. **Resolver answers for any context** (R3 / FR-026)
   **Given** `gate.debounceMinutes` is 2 by default and 5 at location A
   **When** the resolver is asked for location A and for location B
   **Then** it returns 5 from "location" for A and 2 from "default" for B
   **And** SCR-SE-07 shows the same value and source level for each location

8. **Effective date starts at the local day boundary** (R3 / FR-024, NFR-054)
   **Given** a location in Asia/Kolkata and a location-level value effective from 1 Mar
   **When** the resolver is asked at 28 Feb 18:15 UTC and at 28 Feb 18:45 UTC
   **Then** it returns the old value at 18:15 UTC (23:45 local) and the new value at 18:45 UTC (00:15 local on 1 Mar)

9. **Leap-year effective date** (R3 / FR-024)
   **Given** the Owner sets a tenant-level value effective from 29 Feb 2028
   **When** the resolver is asked for 28 Feb 2028 and 29 Feb 2028 local dates
   **Then** it returns the old value for 28 Feb and the new value for 29 Feb
   **And** an effective date of 29 Feb 2027 is rejected as an invalid date

10. **History is kept** (R3 / FR-024)
    **Given** a parameter changed twice with different effective dates
    **When** the Owner opens its history on SCR-SE-07
    **Then** all three values show with their effective dates, levels and who set them
    **And** the resolver asked for a past date returns the value that was effective then

11. **Every change is audited** (R3 / FR-024, C10)
    **Given** the Owner saves a new value
    **When** the save succeeds
    **Then** the audit log has one entry with who, when, key, level, scope, effective date, and the before and after values
    **And** a rejected save leaves no value change

12. **Branch Manager can only read** (R3 / FR-026)
    **Given** a Branch Manager assigned to location A
    **When** they open SCR-SE-07 for location A and try to save a value
    **Then** values and source levels are shown read-only and the save is refused with a permission message

13. **Staff without the permission are refused** (R3 / FR-023)
    **Given** a Receptionist without tenant.config.manage
    **When** they call the configuration save directly
    **Then** the call is refused as forbidden and no value changes

14. **Tenants never share values** (R3 / C4)
    **Given** tenant A sets `retention.inactiveDays` to 20
    **When** the resolver is asked for the same key in tenant B
    **Then** tenant B gets its own value or the default, never 20 from tenant A

15. **Change takes effect without a release** (R3 / FR-024, NFR-072)
    **Given** the resolver has just answered for a key and context
    **When** the Owner saves a value for that key effective today
    **Then** the next resolver call for that context returns the new value with no deploy or restart

## Constraints

- Catalogue in scope: every key in PRD §6.1–§6.9 with the default, levels and validation listed there. §6.10 Spa and §6.11 CRM are Phase 1.5 (see Notes).
- Levels follow PRD §6: platform, tenant, location, plan, facility, spa service, sport. Where no level has a value, the resolver returns the catalogue default and says so.
- Permissions from PRD §7.2: tenant.config.manage — Owner (tenant scope), Branch Manager read only (assigned locations).

## Boundaries

- Touch point: plans that plan-level values attach to — owned by epic-catalogue-plans.
- Touch point: facilities and their confirmed safe capacity — owned by story 2 of this epic.
- Touch point: capability enablement per location — owned by epic-licensing; licence parameters in §6.1 are read here, not acted on.
- Touch point: what each module does with a value (leave, gate, thermal and so on) — owned by that module's epic.
- Must not change: business dates from story 1; the resolver must use them for every effective-date check.

## References

- parent — docs/initiative-sms-gym-platform/tickets/epic-tenant-config/epic-tenant-config.md, Requirements R3
- prd — docs/prd.md, §4.2 FR-023–FR-026; §5.6 NFR-054; §5.8 NFR-072; §6 configuration catalogue; §7.2 tenant.config.manage
- brd — docs/brd.md, §3; §3.1; §16 time zone and dates
- architecture — docs/architecture.md, §4.4 tenant-config row; §4.5 ConfigChangedV1; §5.1 Time; §5.3 licensing + tenant-config ERD
- architecture — docs/adr/ADR-010-money-and-time.md, Decision (Time), Consequences
- design — docs/ux-spec.md, SCR-SE-07; §4.1 global state patterns; §5.3 accessibility; §5.4 localisation
- design — docs/design/DESIGN.md, Components, Do's and Don'ts
- glossary — docs/domain-glossary.md, Configuration level, Configuration parameter, Effective-dated value

## Notes

- Open question: criterion 6 needs a facility with a confirmed safe capacity from story 2, but this story waits only on story 1. Add story 2 to `after`, or move criterion 6 to story 2.
- Open question: plan-level values (criteria 2 and 5) need plans, which epic-catalogue-plans owns and which may not exist yet. Test with a plan stand-in, or wait on that epic?
- Open question: should §6.10 Spa and §6.11 CRM (Phase 1.5) be loaded now or with their epics?
- Open question: may the Owner set a value with an effective date in the past, and may a scheduled future value be edited or withdrawn before it starts?
- Open question: for a tenant-level value, does the effective date start at each location's local midnight, or at one tenant-wide instant?
- Open question: PRD §6 has no description text per key, which FR-023 asks for. Who writes the English and Hindi descriptions?
- Open question: who may change platform-level values after launch, and on which screen?
- Test levels: unit and property-based (resolver, validation, effective dates incl. leap year), module, contract, E2E (Playwright on SCR-SE-07 in English and Hindi), security negative tests per role.
- Definition of Done: build prompt Part D (epic constraint C12).
