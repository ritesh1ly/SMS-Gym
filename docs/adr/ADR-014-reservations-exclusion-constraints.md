# ADR-014: Reservations via PostgreSQL exclusion constraints

| Item | Detail |
|---|---|
| Status | Proposed |
| Date | 30 Nov 2026 |
| Deciders | Architect (draft) · to be confirmed by tech lead and product owner |
| Trace | BRD 9.2, 11.1, 11.2, 11.8; FR-302–306, FR-371; NFR-002 |

## Context
No double booking across channels; whole/part and multi-sport layout conflicts; spa appointments must lock therapist + room + equipment atomically.

## Decision
- Every reservation writes **occupancy rows per atomic resource** (arena: leaf resources derived from the unit/layout map; spa: each therapist, room and equipment, with buffers included in the period).
- A GiST **exclusion constraint** `(tenant_id =, resource_id =, period &&) WHERE status IN ('HELD','CONFIRMED')` guarantees no overlap. All rows of one booking are inserted in one transaction, so it either fully succeeds or fully fails.
- Holds have `hold_expires_at`. They are expired by a 30-second job and lazily released inside the insert transaction.
- Thermal seats use a conditional counter update with a CHECK constraint (capacity, not exclusivity).

## Alternatives considered
- **Valkey locks / Redlock:** fast but not the system of record; risk under failover. Valkey stays an optional fast-fail cache only.
- **SELECT … FOR UPDATE on slot rows:** works for fixed slots, but not for variable periods and parent/child maps.

## Consequences
- Requires the `btree_gist` extension. Conflict errors (SQLSTATE 23P01) map to `409 slot-unavailable`.
- A load test (QAS-2) is part of the EPIC-12 Definition of Done.
