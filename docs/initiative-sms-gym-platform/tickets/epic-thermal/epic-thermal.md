---
type: epic
title: "Thermal facilities (EPIC-11)"
parent: initiative-sms-gym-platform
covers: ["R15", "R13", "R14"]
sources: [docs/initiative-sms-gym-platform/initiative-sms-gym-platform.md, docs/prd.md]
companions: []
after: []
refined: false
risk: medium
---

# Thermal facilities (EPIC-11)

## Description

Members book sauna and steam seats, enter with entitlement and a valid declaration, timers alert at the limit, and attendants keep hygiene logs and incidents; it also delivers the thermal slices of the member PWA (R13, FR-474) and of reports (R14, FR-446).

## Outcome

Sauna and steam are used safely, at capacity, by entitled members.

## Done when

- Seat-quota booking with walk-in hold-back; door entry checks entitlement, declaration, age, band and capacity.
- Session timers alert member and attendant; missed or out-of-range logs alert managers; incidents reach the Owner.
- Thermal PWA booking screens and thermal reports are delivered (shared R13/R14 slice).

## Boundaries

- Spa itineraries using thermal seats belong to epic-spa (1.5).

## References

- parent — docs/initiative-sms-gym-platform/initiative-sms-gym-platform.md, Requirements R15, R13, R14
- prd — docs/prd.md, PRD §4.12 FR-280–290, FR-446, FR-474; UX UJ-05
- architecture — docs/architecture.md; docs/adr/README.md
- design — docs/ux-spec.md; docs/design/DESIGN.md

## Notes

- Waits on epic 11 because: thermal zone decisions
- Waits on epic 9 because: thermal entitlements
- Waits on epic 12 because: LeaveActivated to flag bookings inside leave
