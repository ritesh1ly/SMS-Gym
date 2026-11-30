---
type: epic
title: "Access control and attendance (EPIC-07)"
parent: initiative-sms-gym-platform
covers: ["R11"]
sources: [docs/initiative-sms-gym-platform/initiative-sms-gym-platform.md, docs/prd.md]
companions: []
after: []
refined: false
risk: high
---

# Access control and attendance (EPIC-07)

## Description

Every scan is decided in the BRD order per zone in under a second, the desk resolves denials, and staff attendance is recorded.

## Outcome

Only entitled people get in, fast, and the desk can resolve every denial.

## Done when

- Decisions follow the BRD 5.2 order per zone with standard reason codes; p95 < 1 s scan to relay (NFR-001, SM-20).
- Manual check-ins need a reason and are reported; SM-01 (100% digital capture) and SM-02 (manual rate) are instrumented.
- Debounce, anti-passback, auto check-out and dynamic QR replay protection work.
- The edge snapshot applies licence and zone capability changes.
- Staff attendance, shifts and payroll export work.

## Boundaries

- Leave cancellation by OTP belongs to epic-leave.
- Thermal and pool zone rules are added by epic-thermal and epic-pool-safety.

## References

- parent — docs/initiative-sms-gym-platform/initiative-sms-gym-platform.md, Requirements R11
- prd — docs/prd.md, PRD §4.8 FR-170–186, §4.18 FR-420–425; architecture §6.1; UX UJ-02
- architecture — docs/architecture.md; docs/adr/README.md
- design — docs/ux-spec.md; docs/design/DESIGN.md

## Notes

- Waits on epic 9 because: subscription status, end dates, vouchers
- Waits on epic 10 because: edge snapshot sync and decision mode from S-1
- Waits on epic 4 because: LicenceChanged events and zone capability flags for the snapshot
