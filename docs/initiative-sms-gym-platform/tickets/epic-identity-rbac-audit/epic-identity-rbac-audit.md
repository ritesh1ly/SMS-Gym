---
type: epic
title: "Identity, RBAC and audit (EPIC-01)"
parent: initiative-sms-gym-platform
covers: ["R2"]
sources: [docs/initiative-sms-gym-platform/initiative-sms-gym-platform.md, docs/prd.md]
companions: []
after: []
refined: false
risk: high
---

# Identity, RBAC and audit (EPIC-01)

## Description

Staff sign in with MFA where required, act only within their permissions, locations and approval limits, and every sensitive action is in the tamper-evident audit log.

## Outcome

Staff can only do what their role, locations and limits allow, and the Owner can prove who did what.

## Done when

- MFA is enforced for Owner, Manager, Accountant and platform roles; staff sessions time out per configuration.
- Every endpoint checks permission + location scope, default deny; a negative security test exists per role.
- Above-limit requests create approvals and the requester cannot approve their own (SoD).
- The audit log is append-only and hash-chained, the daily verification job alerts on a broken chain, and Owners can search and export it.
- Spike S-2 (Keycloak Organizations at 1,000 orgs / 100k users, stub OTP) has a recorded result.

## Boundaries

- Member OTP login authenticator is proven in epic-members-consent.
- Licence/capability checks belong to epic-licensing.

## References

- parent — docs/initiative-sms-gym-platform/initiative-sms-gym-platform.md, Requirements R2
- prd — docs/prd.md, PRD §4.3 FR-040–051, §7 RBAC; ADR-007; readiness S-2
- architecture — docs/architecture.md; docs/adr/README.md
- design — docs/ux-spec.md; docs/design/DESIGN.md

## Notes

- Waits on epic 1 because: monorepo, CI gates, Keycloak realm, modulith skeleton, gateway login (S-3, S-5)
