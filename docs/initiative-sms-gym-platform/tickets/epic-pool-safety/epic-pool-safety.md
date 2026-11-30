---
type: epic
title: "Pool booking with safety gate (EPIC-14a)"
parent: initiative-sms-gym-platform
covers: ["R17", "R14"]
sources: [docs/initiative-sms-gym-platform/initiative-sms-gym-platform.md, docs/prd.md]
companions: []
after: []
refined: false
risk: high
---

# Pool booking with safety gate (EPIC-14a)

## Description

Pool lanes and sessions are bookable only while lifeguard bands and water quality allow, and the lifeguard can stop entries or close the pool; it also delivers the pool report slice (R14, FR-448).

## Outcome

Swimmers book pools only when it is safe to swim.

## Done when

- Lane/session booking with capacity; pool cannot open without Owner-confirmed lifeguard bands and water ranges.
- Entries stop at the lifeguard band limit; out-of-range water readings alert and can close the pool with credits (US-14).
- Pool report slice delivered (shared R14).

## Boundaries

- Swim lessons belong to epic-lessons-academies (1.5).

## References

- parent — docs/initiative-sms-gym-platform/initiative-sms-gym-platform.md, Requirements R17, R14
- prd — docs/prd.md, PRD §4.14 FR-340–346, FR-448
- architecture — docs/architecture.md; docs/adr/README.md
- design — docs/ux-spec.md; docs/design/DESIGN.md

## Notes

- Waits on epic 16 because: unit/leaf booking engine
- Waits on epic 11 because: pool-zone decisions
