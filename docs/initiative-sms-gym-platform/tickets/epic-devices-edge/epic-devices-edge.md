---
type: epic
title: "Biometric and device integration (EPIC-06)"
parent: initiative-sms-gym-platform
covers: ["R10"]
sources: [docs/initiative-sms-gym-platform/initiative-sms-gym-platform.md, docs/prd.md]
companions: []
after: []
refined: false
risk: high
---

# Biometric and device integration (EPIC-06)

## Description

A branch edge gateway talks ADMS to eSSL/ZKTeco terminals, enrols members, holds the access snapshot offline for 24 h, and the simulator replays every BRD 5.3 case; spike S-1 sets the decision mode.

## Outcome

Branch gates keep working without the internet, and every device edge case is testable without hardware.

## Done when

- Spike S-1 measured on real eSSL/ZKTeco models; decision mode (E or D) recorded in ADR-009.
- Enrolment (face + 2 fingers, quality, de-dup) works with consent; deletion propagates to every device with acknowledgement.
- The edge holds the access snapshot, queues events and syncs exactly once after 24 h offline (SM-24 zero duplicates).
- The simulator replays every BRD 5.3 scenario in CI.

## Boundaries

- The decision rules themselves belong to epic-access-control (libs/access-rules).
- Second brand belongs to epic-second-device-brand (1.5).

## References

- parent — docs/initiative-sms-gym-platform/initiative-sms-gym-platform.md, Requirements R10
- prd — docs/prd.md, PRD §4.9 FR-200–211; ADR-008, ADR-009; readiness S-1; open question ADR-019
- architecture — docs/architecture.md; docs/adr/README.md
- design — docs/ux-spec.md; docs/design/DESIGN.md

## Notes

- Waits on epic 1 because: libs/access-rules and libs/device-protocol modules, edge mTLS ingress
- Waits on epic 6 because: customers and biometric consent
