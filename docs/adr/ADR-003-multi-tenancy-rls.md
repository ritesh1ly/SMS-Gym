# ADR-003: Multi-tenancy: shared database, schema per module, tenant_id + RLS

| Item | Detail |
|---|---|
| Status | Proposed |
| Date | 30 Nov 2026 |
| Deciders | Architect (draft) · to be confirmed by tech lead and product owner |
| Trace | NFR-023, NFR-006, AD-3, QAS-3 |

## Context
1,000+ tenants, most of them small (1–5 locations); a few large chains. A cross-tenant leak is unacceptable.

## Decision
- One PostgreSQL cluster, one schema per module. Every tenant-scoped table has `tenant_id`, with **Row-Level Security** enabled and **forced**; the policy compares against `current_setting('app.tenant_id')`.
- The application role has no `BYPASSRLS`. The tenant context is set per transaction (`SET LOCAL`) by a connection interceptor; a missing context throws.
- Location (branch) scope is enforced in the application layer (ABAC), not in RLS.
- Cross-tenant platform jobs run in the worker with a separate role and audited policies.

## Alternatives considered
- **Database per tenant:** strongest isolation, but 1,000+ databases means operational and migration cost. Kept as a future "cell" option for very large tenants.
- **Schema per tenant:** migration fan-out and catalogue bloat at 1,000 × 19 schemas.
- **Application filter only:** a single missed predicate leaks data.

## Consequences
- Every query needs the tenant context; tests prove isolation (QAS-3).
- Index design leads with `tenant_id`.
- RLS adds small planner overhead (acceptable; measured in load tests).
