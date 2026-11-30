---
type: epic
title: "Customer/member registration and consent (EPIC-03)"
parent: initiative-sms-gym-platform
covers: ["R6"]
sources: [docs/initiative-sms-gym-platform/initiative-sms-gym-platform.md, docs/prd.md]
companions: []
after: []
refined: false
risk: high
---

# Customer/member registration and consent (EPIC-03)

## Description

A receptionist or the member registers a customer with a verified mobile, consents, guardian consent for minors and duplicate checks, and members can export or erase their data.

## Outcome

Every customer is registered once, legally, with the consents the business needs.

## Done when

- A receptionist registers a walk-in with OTP-verified mobile and consents; online sign-up works with e-signed terms (FR-403).
- Minors need guardian OTP consent; marketing is blocked for under-18s.
- Duplicates (mobile, name + DOB) are flagged, never merged silently.
- Members can download their data and request erasure; erasure anonymises PII and triggers biometric deletion.
- The Keycloak mobile-OTP authenticator (spike S-2 part 2) works for member login.

## Boundaries

- Biometric enrolment belongs to epic-devices-edge.
- Plan sale belongs to epic-subscriptions; this epic ends at a registered customer.

## References

- parent — docs/initiative-sms-gym-platform/initiative-sms-gym-platform.md, Requirements R6
- prd — docs/prd.md, PRD §4.4 FR-060–072, FR-403; UX UJ-01; ADR-007
- architecture — docs/architecture.md; docs/adr/README.md
- design — docs/ux-spec.md; docs/design/DESIGN.md

## Notes

- Waits on epic 4 because: capability gate for member features
- Waits on epic 5 because: OTP issue/verify/consume API
