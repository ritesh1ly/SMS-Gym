---
type: epic
title: "Subscription lifecycle and extension ledger (EPIC-05)"
parent: initiative-sms-gym-platform
covers: ["R9"]
sources: [docs/initiative-sms-gym-platform/initiative-sms-gym-platform.md, docs/prd.md]
companions: []
after: []
refined: false
risk: high
---

# Subscription lifecycle and extension ledger (EPIC-05)

## Description

A sold plan becomes a subscription whose end date is always derived from its ledger and hard cap, covering stacking, upgrades, goodwill, compensation, family, day-pack and day-wallet.

## Outcome

A member's plan always shows the right end date and rights, and staff cannot bend the rules.

## Done when

- The end date is always derived from the ledger and hard cap; there is no direct edit (property-based tests for month-end and leap year).
- Stacking, upgrade, grace, suspend, cancel/refund, family, day-pack and day-wallet rules pass the BRD 8.4 worked examples.
- Goodwill within limits is immediate and above limits needs approval; SM-04 (zero above-limit goodwill without approval) is instrumented.
- Walk-in sale + registration completes in < 3 min in usability test (SM-21, with epic 6).
- Voucher and visit consumption is idempotent per business date.

## Boundaries

- Leave itself belongs to epic-leave; this epic applies the extension it reports.
- Gate decisions belong to epic-access-control.

## References

- parent — docs/initiative-sms-gym-platform/initiative-sms-gym-platform.md, Requirements R9
- prd — docs/prd.md, PRD §4.6 FR-120–141; architecture §5.3, §6.3
- architecture — docs/architecture.md; docs/adr/README.md
- design — docs/ux-spec.md; docs/design/DESIGN.md

## Notes

- Waits on epic 7 because: plans and entitlements
- Waits on epic 8 because: PaymentCaptured event and orders
