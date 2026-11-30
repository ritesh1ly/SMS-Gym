---
type: epic
title: "Member portal PWA – MVP scope (EPIC-18)"
parent: initiative-sms-gym-platform
covers: ["R13"]
sources: [docs/initiative-sms-gym-platform/initiative-sms-gym-platform.md, docs/prd.md]
companions: []
after: []
refined: false
risk: medium
---

# Member portal PWA – MVP scope (EPIC-18)

## Description

A member installs the branded PWA and uses dynamic QR entry, plan and wallet status, leave, bookings, payments, invoices and their own data.

## Outcome

Members manage their membership from their phone and enter with it.

## Done when

- Installable, branded PWA in English and Hindi with OTP sign-in.
- Dynamic QR entry, plan/ledger/wallet status, leave, payments, invoices and own-data screens work.
- PWA meets NFR-007 budgets (LCP < 2.5 s, ≤ 170 KB JS).

## Boundaries

- Thermal and arena booking screens are delivered by epic-thermal and epic-arena-booking.

## References

- parent — docs/initiative-sms-gym-platform/initiative-sms-gym-platform.md, Requirements R13
- prd — docs/prd.md, PRD §4.20 FR-470–476, FR-480–481; UX SCR-MP-*
- architecture — docs/architecture.md; docs/adr/README.md
- design — docs/ux-spec.md; docs/design/DESIGN.md

## Notes

- Waits on epic 6 because: customer and consent APIs
- Waits on epic 9 because: plan status
- Waits on epic 8 because: online payment
- Waits on epic 12 because: leave apply/cancel API (FR-473)
- Waits on epic 11 because: dynamic QR verification (FR-471) and attendance history
