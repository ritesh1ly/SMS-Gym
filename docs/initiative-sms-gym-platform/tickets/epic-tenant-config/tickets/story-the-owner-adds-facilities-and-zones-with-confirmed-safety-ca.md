---
id: 2
type: story
title: "The Owner adds facilities and zones with confirmed safety capacities"
parent: epic-tenant-config
covers: [R2]
after: [1]
refined: true
hitl: false
risk: medium
---

# The Owner adds facilities and zones with confirmed safety capacities

## Description

The Owner, or a Spa or Arena Manager for their own line, adds facilities and zones to a location. A facility with a safety capacity stays unable to open until the Owner confirms that capacity. This gives later line epics (thermal, arena, pool, spa, access control) the facilities and zones they book and gate against, with safety checked first.

## Requirements

1. **Owner adds a facility** (R2 / FR-022)
   **Given** an Owner on SCR-SE-03 for a location
   **When** they add a facility with a type (gym floor, spa treatment room, thermal facility, arena facility or unit, pool), a zone and a capacity
   **Then** the facility appears in the location's facility list with its type, zone, capacity and status
   **And** a gym floor or spa treatment room with no safety capacity can be set to open at once

2. **Invalid facility data is rejected** (R2 / FR-022)
   **Given** an Owner adding or editing a facility
   **When** they save with no type, no zone, or a capacity of zero, negative or not a whole number
   **Then** the save is blocked with a field-level message per bad field
   **And** nothing is saved

3. **Facility status changes** (R2 / FR-022)
   **Given** a confirmed facility that is open
   **When** the Owner sets it to closed and then to maintenance
   **Then** each status shows on SCR-SE-03 with an icon and a text label, not colour alone
   **And** each status change is in the audit log

4. **New sauna cannot open until confirmed** (R2 / FR-030)
   **Given** an Owner adds a sauna as a thermal facility with a safe occupancy of 6
   **When** they or anyone else try to set it to open
   **Then** the facility stays "unconfirmed – cannot open" and the change is refused with a message naming the missing confirmation

5. **Owner confirms the safety capacity** (R2 / FR-030)
   **Given** an unconfirmed sauna with a safe occupancy of 6
   **When** the Owner confirms the capacity
   **Then** the facility can be set to open
   **And** the audit log has one entry with who, when, the facility and the confirmed value

6. **Pool needs lifeguard bands and water limits** (R2 / FR-030)
   **Given** an Owner adds a pool facility
   **When** they try to open it before lifeguard bands and water-quality limits are set and confirmed by the Owner
   **Then** the pool stays "unconfirmed – cannot open"
   **And** it can open only after the Owner confirms both

7. **Only the Owner confirms** (R2 / FR-030)
   **Given** a Spa Manager or Arena Manager who may set up facilities on their own line at their location
   **When** they add a facility with a safety capacity and try to confirm it
   **Then** the facility is saved but the confirmation is refused with a permission message
   **And** the facility stays unconfirmed

8. **Changed safety capacity needs confirmation again** (R2 / FR-030)
   **Given** a confirmed sauna with a safe occupancy of 6
   **When** a Manager changes the safe occupancy to 8
   **Then** the new value is not used until the Owner confirms it
   **And** both the change and the later confirmation are in the audit log

9. **Owner adds zones** (R2 / FR-027)
   **Given** an Owner on a location
   **When** they add zones of type gym floor, thermal, spa, arena and pool and link facilities to them
   **Then** each zone lists its linked facilities
   **And** a facility can be linked only to a zone of the same location

10. **Manager line and location scope** (R2 / FR-022)
    **Given** an Arena Manager assigned to location A
    **When** they try to add a spa treatment room at location A, or an arena facility at location B
    **Then** both are refused with a permission message
    **And** an arena facility at location A is accepted

11. **Read-only roles are refused** (R2 / FR-022)
    **Given** a Receptionist without config.facility.manage
    **When** they call the facility or zone save directly
    **Then** the call is refused as forbidden and no data changes

12. **Tenants never see each other** (R2 / C4)
    **Given** two tenants, each with facilities
    **When** the Owner of tenant A asks for a facility id that belongs to tenant B
    **Then** it is answered as not found

13. **Facility and zone changes are audited** (R2 / C10)
    **Given** any facility or zone is added, edited or relinked
    **When** the change is saved
    **Then** the audit log has one entry with who, when, what and the before and after values

## Constraints

- Permissions from PRD §7.2: config.facility.manage — Owner (tenant scope); Spa Manager and Arena Manager (assigned locations, own line); safety capacities need Owner confirmation.
- Safety capacities in scope are those named in FR-030: thermal safe occupancy, pool lifeguard bands, pool water-quality limits.

## Boundaries

- Touch point: whether a thermal or pool line may be set up at a location — owned by epic-licensing (licence and capability enablement); this story does not check or change licences.
- Touch point: linking zones to doors and devices — owned by epic-devices-edge; this story only holds the zone.
- Touch point: per-zone entry rules at the gate — owned by epic-access-control.
- Touch point: thermal slots, occupancy and bookings — owned by epic-thermal; pool duty and water logs — owned by epic-pool-safety; arena units and slots — owned by epic-arena-booking.
- Touch point: guided onboarding wizard — owned by epic-licensing story 4.6.
- Touch point: facility-level policy values (for example `thermal.maxOccupancy`) — owned by story 3 of this epic.
- Must not change: location data and business calendar from story 1.

## References

- parent — docs/initiative-sms-gym-platform/tickets/epic-tenant-config/epic-tenant-config.md, Requirements R2
- prd — docs/prd.md, §4.2 FR-022, FR-027, FR-030; §6.8 Thermal; §6.9 Arena and pool; §7.2 config.facility.manage
- architecture — docs/architecture.md, §4.4 tenant-config row; §5.3 licensing + tenant-config ERD
- design — docs/ux-spec.md, SCR-SE-03; §4.1 global state patterns; §5.3 accessibility; §5.4 localisation
- design — docs/design/DESIGN.md, Colors (status colours), Do's and Don'ts
- glossary — docs/domain-glossary.md, Zone, Thermal facility, Facility

## Notes

- Open question: is an Owner confirmation also needed for arena or spa facilities, or only for the FR-030 safety capacities (thermal, pool)?
- Open question: where are pool lifeguard bands and water-quality limits entered — on SCR-SE-03 with the facility, or as facility-level values on SCR-SE-07 (story 3)?
- Open question: may an open facility with a pending capacity change keep running on the last confirmed value, or must it close until the Owner confirms?
- Test levels: unit (open-gate rules), module, contract, E2E (Playwright on SCR-SE-03 in English and Hindi), security negative tests per role and line.
- Definition of Done: build prompt Part D (epic constraint C12).
