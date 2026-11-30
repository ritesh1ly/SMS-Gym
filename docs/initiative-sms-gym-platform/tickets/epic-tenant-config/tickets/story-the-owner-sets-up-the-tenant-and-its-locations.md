---
id: 1
type: story
title: "The Owner sets up the tenant and its locations"
parent: epic-tenant-config
covers: [R1]
after: ['2.3', '2.5']
refined: true
hitl: false
risk: medium
---

# The Owner sets up the tenant and its locations

## Description

The Owner keeps the tenant profile, branding and GSTINs up to date and creates locations with time zone, opening hours, holidays and the 24×7 flag. Other modules then ask the business calendar for a location's local date and hours instead of computing them. This is the base every later story in the epic builds on: facilities, policies and the demo seed all hang off a tenant and its locations.

## Requirements

1. **Owner saves the tenant profile** (R1 / FR-020)
   **Given** an Owner signed in to their tenant
   **When** they save legal name, brand name, logo, brand colour, one GSTIN per state, PAN, default language and support contact on SCR-SE-01
   **Then** the profile shows the saved values on reload
   **And** currency shows INR and cannot be changed

2. **Brand colour stays readable** (R1 / FR-020)
   **Given** an Owner picks a light brand colour that gives less than 4.5:1 contrast on the surface colour
   **When** they save the profile
   **Then** the product shows the brand colour adjusted to at least 4.5:1 in light and dark mode
   **And** status colours stay the same as for every other tenant

3. **Invalid tenant data is rejected** (R1 / FR-020)
   **Given** an Owner on SCR-SE-01
   **When** they save a malformed GSTIN, a malformed PAN, two GSTINs for the same state, or an empty legal name
   **Then** the save is blocked
   **And** each bad field shows a field-level message and an error summary at the top takes focus

4. **Owner creates a location** (R1 / FR-021)
   **Given** an Owner on SCR-SE-02
   **When** they save a location with address, state, time zone, opening hours per weekday, contact and the 24×7 flag off
   **Then** the location appears in the location list with its time zone and hours
   **And** the location can be edited later with the same fields

5. **Invalid location data is rejected** (R1 / FR-021)
   **Given** an Owner creating or editing a location
   **When** they save with no time zone, an unknown time zone, no state, or a weekday where closing time equals opening time
   **Then** the save is blocked with a field-level message per bad field
   **And** nothing is saved

6. **24×7 location ignores weekday hours** (R1 / FR-021)
   **Given** a location with the 24×7 flag on
   **When** another module asks the business calendar whether the location is open at any instant on a normal day
   **Then** the answer is open
   **And** SCR-SE-02 shows "24×7" in place of weekday hours

7. **Holidays show on the location calendar** (R1 / FR-021)
   **Given** an Owner adds 26 Jan as a holiday to one location
   **When** they open that location's calendar
   **Then** 26 Jan shows as a holiday at that location only
   **And** the business calendar answers "closed" for that location on that local date

8. **Business date follows the location time zone** (R1 / FR-021, NFR-054)
   **Given** location A in Asia/Kolkata and location B in a zone at UTC+4
   **When** the business calendar is asked for the business date of both at 31 Dec 18:45 UTC
   **Then** location A gets 1 Jan and location B gets 31 Dec
   **And** both answers come from the same stored UTC instant

9. **Opening hours use local time at the day boundary** (R1 / FR-021, NFR-054)
   **Given** a location in Asia/Kolkata that opens at 06:00 local
   **When** the business calendar is asked whether it is open at 00:15 UTC and at 00:45 UTC on the same day
   **Then** it answers closed for 00:15 UTC (05:45 local) and open for 00:45 UTC (06:15 local)

10. **Leap day holiday** (R1 / FR-021)
    **Given** an Owner adding holidays
    **When** they add 29 Feb 2028 and then try 29 Feb 2027
    **Then** 29 Feb 2028 is saved and shows on the calendar
    **And** 29 Feb 2027 is rejected as an invalid date

11. **Branch Manager can only read** (R1 / FR-020, FR-021)
    **Given** a Branch Manager assigned to location A
    **When** they open SCR-SE-02 and try to save a change to location A, or open location B
    **Then** location A is shown read-only and the save is refused with a permission message
    **And** location B is not shown

12. **Staff without the permission are refused** (R1 / FR-020, FR-021)
    **Given** a Receptionist without tenant.config.manage
    **When** they call the tenant profile or location save directly
    **Then** the call is refused as forbidden
    **And** no data changes

13. **Tenants never see each other** (R1 / C4)
    **Given** two tenants, each with locations
    **When** the Owner of tenant A lists locations or asks for a location id that belongs to tenant B
    **Then** only tenant A's locations are returned and tenant B's id is answered as not found

14. **Changes are audited** (R1 / C10)
    **Given** an Owner changes a location's opening hours
    **When** the change is saved
    **Then** the audit log has one entry with who, when, the location, and the before and after values

## Constraints

- Permissions from PRD §7.2: tenant.config.manage — Owner (tenant scope), Branch Manager read only (assigned locations).
- Locations are stored and shown with the location time zone; all instants are UTC (NFR-054, ADR-010).

## Boundaries

- Touch point: licences for a location — owned by epic-licensing; this story never creates or changes a licence.
- Touch point: guided onboarding wizard — owned by epic-licensing story 4.6; this story only gives it the tenant and location screens.
- Touch point: plans and prices — owned by epic-catalogue-plans.
- Touch point: facilities and zones — owned by story 2 of this epic.
- Touch point: invoice series per GSTIN — owned by epic-billing-payments; this story only stores GSTINs.
- Must not change: audit log behaviour from epic-identity-rbac-audit story 2.5, and permission checks from story 2.3.

## References

- parent — docs/initiative-sms-gym-platform/tickets/epic-tenant-config/epic-tenant-config.md, Requirements R1
- prd — docs/prd.md, §4.2 FR-020, FR-021; §5.6 NFR-054; §7.2 tenant.config.manage
- brd — docs/brd.md, §3; §16 time zone and dates
- architecture — docs/architecture.md, §4.4 tenant-config row; §5.1 Time; §5.3 licensing + tenant-config ERD
- architecture — docs/adr/ADR-010-money-and-time.md, Decision (Time)
- design — docs/ux-spec.md, SCR-SE-01, SCR-SE-02; §4.1 global state patterns; §5.3 accessibility; §5.4 localisation
- design — docs/design/DESIGN.md, Brand & Style, Colors
- glossary — docs/domain-glossary.md, Tenant, Location, Branch, GSTIN

## Notes

- Open question: can opening hours cross midnight (for example 06:00–01:00), and if so which business date does the time after midnight belong to?
- Open question: must every location's state have a matching GSTIN before the location can be saved?
- Open question: what happens to existing business dates when an Owner changes a location's time zone after go-live — allowed, blocked, or effective-dated?
- Test levels: unit (business calendar, validation), module, contract, E2E (Playwright on SCR-SE-01 and SCR-SE-02 in English and Hindi), security negative tests per role.
- Definition of Done: build prompt Part D (epic constraint C12).
