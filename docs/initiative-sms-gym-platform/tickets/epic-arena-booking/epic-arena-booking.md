---
type: epic
title: "Sports arena set-up and booking (EPIC-12)"
parent: initiative-sms-gym-platform
covers: ["R16", "R13", "R14"]
sources: [docs/initiative-sms-gym-platform/initiative-sms-gym-platform.md, docs/prd.md]
companions: []
after: []
refined: false
risk: high
---

# Sports arena set-up and booking (EPIC-12)

## Description

Arena managers configure sports, units, layouts and rate cards, and members, guests and PAYG players book with atomic holds, correct prices and cancellation rules; it also delivers the arena slices of the member PWA and booking widget (R13, FR-474, FR-480) and of reports (R14, FR-447).

## Outcome

Courts, nets and turfs are sold to members, guests and PAYG players without double booking.

## Done when

- Venue model with parent/child and layouts; booking grid for staff, PWA and public widget.
- Zero double bookings with 500 concurrent contenders; hold p95 < 300 ms (NFR-002, QAS-2).
- Prices follow rate cards, entitlements and guest fees; cancellation tiers, weather closures and no-show rules work.
- Arena PWA booking, booking widget and arena reports are delivered (shared R13/R14 slice).

## Boundaries

- Split payment, recurring and block bookings belong to epic-arena-advanced (1.5).
- Pool rules belong to epic-pool-safety.

## References

- parent — docs/initiative-sms-gym-platform/initiative-sms-gym-platform.md, Requirements R16, R13, R14
- prd — docs/prd.md, PRD §4.13 FR-300–321, FR-326–328, FR-447, FR-474, FR-480; ADR-014; UX UJ-06
- architecture — docs/architecture.md; docs/adr/README.md
- design — docs/ux-spec.md; docs/design/DESIGN.md

## Notes

- Waits on epic 7 because: rate cards and customer types
- Waits on epic 8 because: checkout and refunds
- Waits on epic 11 because: arena-zone booking check-in
- Waits on epic 15 because: zone-rule extension pattern in libs/access-rules (shared change)
