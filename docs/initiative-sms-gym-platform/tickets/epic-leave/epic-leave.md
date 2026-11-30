---
type: epic
title: "Leave (freeze) (EPIC-08)"
parent: initiative-sms-gym-platform
covers: ["R12"]
sources: [docs/initiative-sms-gym-platform/initiative-sms-gym-platform.md, docs/prd.md]
companions: []
after: []
refined: false
risk: high
---

# Leave (freeze) (EPIC-08)

## Description

Members apply for and cancel leave by OTP, the gate denies and offers cancellation during active leave, and extensions follow days absent.

## Outcome

Members can pause their plan fairly and staff cannot grant days outside the rules.

## Done when

- Leave apply and cancel by OTP from PWA and desk, with all FR-151 validations and the capped end-date preview.
- Gate-on-leave denies and allows cancellation by OTP; family leave cancels for all; arena/pool entry does not cancel leave.
- Leave activates and completes at branch-local midnight and extensions follow days absent (BRD 8.4 examples pass).

## Boundaries

- The ledger and end-date derivation belong to epic-subscriptions.

## References

- parent — docs/initiative-sms-gym-platform/initiative-sms-gym-platform.md, Requirements R12
- prd — docs/prd.md, PRD §4.7 FR-150–166; architecture §6.2; UX UJ-03
- architecture — docs/architecture.md; docs/adr/README.md
- design — docs/ux-spec.md; docs/design/DESIGN.md

## Notes

- Waits on epic 9 because: extension ledger
- Waits on epic 11 because: EntryDeniedOnLeave and zone rules
- Waits on epic 5 because: OTP proof
