---
type: epic
title: "Spa line (EPIC-15)"
parent: initiative-sms-gym-platform
covers: ["R20"]
sources: [docs/initiative-sms-gym-platform/initiative-sms-gym-platform.md, docs/prd.md]
companions: []
after: []
refined: false
risk: medium
---

# Spa line (EPIC-15)

## Description

Spa clients book therapist, room and equipment atomically, including couples and itineraries, with intake, deposits, packages, gift cards, POS and commission (Release 1.5).

## Outcome

Spa clients book therapist, room and equipment atomically, including couples and itineraries, with intake, deposits, packages, gift cards, POS and commission (Release 1.5).

## Done when

- Defined when this epic is refined, from its PRD requirements and the release 1.5 / phase 2 plan.

## Boundaries

- Scope is limited to the PRD functional requirements cited in References; nothing is pulled into MVP.

## References

- parent — docs/initiative-sms-gym-platform/initiative-sms-gym-platform.md, Requirements R20
- prd — docs/prd.md, PRD §4.16 FR-370–387, FR-108–109, FR-235
- architecture — docs/architecture.md; docs/adr/README.md
- design — docs/ux-spec.md; docs/design/DESIGN.md

## Notes

- Waits on epic 9 because: packages and entitlements
- Waits on epic 8 because: deposits, POS checkout
- Waits on epic 15 because: thermal seats for itineraries
