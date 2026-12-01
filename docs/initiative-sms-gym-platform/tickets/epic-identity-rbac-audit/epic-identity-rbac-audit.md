---
type: epic
title: "Identity, RBAC and audit (EPIC-01)"
parent: initiative-sms-gym-platform
covers: ["R2"]
sources: [docs/initiative-sms-gym-platform/initiative-sms-gym-platform.md, docs/prd.md]
companions: [docs/architecture.md, docs/ux-spec.md, docs/design/DESIGN.md]
after: []
refined: true
risk: high
---

# Identity, RBAC and audit (EPIC-01)

## Description

Staff sign in with MFA where required, act only within their permissions, locations and approval limits, and every sensitive action is in the tamper-evident audit log.

## Outcome

Staff can only do what their role, locations and limits allow, and the Owner can prove who did what.

## Requirements

- R1 (parent R2; FR-040, FR-050 partial; FR-041 MFA deferred by ADR-023): Staff sign in with unique accounts, backend-owned passwords with lockout, and configurable session timeout; member OTP sign-in is completed in epic-members-consent.
- R2 (parent R2; FR-042, FR-043, FR-046): Permissions are atomic, bundled in seeded and custom roles, scoped to locations, default-deny, with PII masked unless permitted.
- R3 (parent R2; FR-044, FR-045): Above-limit requests create approvals for the next role up, and nobody approves their own request.
- R4 (parent R2; FR-047, FR-048, FR-051): Every sensitive action lands in an append-only, hash-chained audit log that Owners search and export, with a tamper alert.
- R5 (parent R2; FR-049): Platform support access is requested, approved by the Owner, time-boxed and fully audited.
- R6 (parent R2; readiness S-2 part 1): Keycloak Organizations are proven at 1,000 organisations / 100k users.

## Constraints

- C4, C10, C12, C13 (parent constraints)
- Permission catalogue and role defaults: PRD §7 (ADR-007: permissions live in identity-access, not Keycloak).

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
- Decision (2026-11-30): no prd-epic needed – PRD FRs, architecture and the system UX spec settle this epic (PRD judgment gate).
- Decision (2026-11-30): stories sized to the build prompt Part D limit (≤ 3 days, vertical slice) rather than BMAD's 1–3 chunky stories; each still verifiable end to end.
- Decision (2026-11-30): entries wait on 1.4 (seeded tenant), 1.5 (gateway login) and 1.6 (dev environment, alerting) for their checks.
- Decision (2026-11-30): approval verification uses a sample approvable action until goodwill (epic 9) exists; the support-access console screen comes from 4.1.
- Decision (2026-11-30): story split approved by the product owner.
- Decision (2026-11-30): epic-level UX (ux-epic) and architecture (arch-epic) passes declined by the product owner; the system UX spec and architecture/ADRs settle this epic.
- Decision (2026-12-01): PO-DIR-04 / ADR-023 – no Keycloak: entry 1 (Keycloak Organizations spike, R6) is parked; entry 2 drops MFA (DEV-4) and now waits on 1.4 and 1.5; it is back to refined: false until re-approved.
- Parked: R6 and entry 1 – Keycloak scale spike – until the identity-provider decision in the end refactor.
- Decision (2026-12-01): entry 2 rewritten without MFA (ADR-023) approved by the product owner ("approve the 4 stories"); lockout, password policy, sign-in name, passkeys and account recovery are open and settled during the build.
