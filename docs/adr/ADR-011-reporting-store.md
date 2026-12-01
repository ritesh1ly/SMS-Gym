# ADR-011: Reporting: event-fed read models in PostgreSQL

| Item | Detail |
|---|---|
| Status | Proposed |
| Date | 30 Nov 2026 |
| Deciders | Architect (draft) · to be confirmed by tech lead and product owner |
| Trace | Build prompt Part G; FR-435–456; NFR-004 |

## Context
Reports must never query other modules' tables, must be rebuildable, and must give dashboards < 3 s at 50k members per tenant.

## Decision
- The `reporting` module consumes domain events into `rm_*` read-model tables in its own schema (same PostgreSQL cluster), plus materialised views for aggregates. Queries use jOOQ with RLS. From M3 reporting runs on a read replica.
- Rebuilds replay the archived event table (ADR-004).
- Nightly reconciliation compares read-model totals with source modules' public query APIs.

## Alternatives considered
- **Separate OLAP store (ClickHouse / warehouse):** better for very large analytics, but adds infrastructure and data-residency scope now. Revisit when the tenant count or predictive analytics (Phase 2) need it.
- **SQL views over module schemas:** breaks module isolation (forbidden).

## Consequences
- Every event a report needs must be published with enough data (event catalogue reviewed per report story).
- Read models are eventually consistent (≤ 60 s for dashboards).
