# ADR-002: Module boundaries, package layout and verification

| Item | Detail |
|---|---|
| Status | Proposed |
| Date | 30 Nov 2026 |
| Deciders | Architect (draft) · to be confirmed by tech lead and product owner |
| Trace | Build prompt Part A modules; PO-DIR-01; architecture §4 |

## Context
The build prompt lists 18 contexts. The product owner's packaging direction adds licensing. Boundaries must map to licensable product lines and must not be merged.

## Decision
- Modules (top-level packages): `licensing` (NEW), `identity-access`, `tenant-config`, `audit`, `notification`, `member`, `crm-retention`, `catalog`, `subscription`, `leave`, `billing-payments`, `access-control`, `device-integration`, `staff`, `thermal`, `arena` (includes the pool sub-domain), `academy-events`, `spa`, `reporting`, plus an open `shared` kernel (money, ids, tenancy, time, problem types).
- Each module: `api` (public: interfaces, DTO records, `api.events`) and `internal` (`domain` with no framework imports, `application`, `persistence`, `web`, `jobs`).
- One PostgreSQL schema per module; no cross-schema SQL.
- Pure-Java libraries `libs/access-rules` and `libs/device-protocol` are shared with the edge.

## Alternatives considered
- Pool as its own module: rejected for MVP. Pool shares the arena booking engine and occupancy model; it is an arena sub-domain with its own capability (`pool.*`).
- OTP inside identity-access: rejected. OTP is used for leave, registration and booking (business flows), and it is delivered through messaging channels, so it belongs in `notification` with a consumable proof.

## Consequences
- Verification rules (architecture §4.3) are part of CI from EPIC-00.
- Generated module documentation is published to `docs/generated/modules/`.
