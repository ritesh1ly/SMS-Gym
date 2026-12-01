# ADR-004: Domain events via the Modulith outbox; no message broker in MVP

| Item | Detail |
|---|---|
| Status | Proposed |
| Date | 30 Nov 2026 |
| Deciders | Architect (draft) · to be confirmed by tech lead and product owner |
| Trace | Build prompt Part A; AD-8; architecture §4.5 |

## Context
Cross-module side effects must be events. Delivery must survive crashes. Part A allows Kafka/RabbitMQ only when needed.

## Decision
- Use the **Spring Modulith event publication registry (JDBC)** as a transactional outbox. Listeners are `@ApplicationModuleListener` (async, after commit); incomplete publications are resubmitted on restart and by a scheduled retry.
- Completion mode **ARCHIVE**: completed events move to an archive table (2-year retention) that is used to rebuild read models (ADR-011).
- **No broker in MVP.** The edge gateway syncs over HTTPS/mTLS, not a broker.
- Externalisation (Kafka on a managed service) is introduced only when a consumer outside the modulith needs a stream (e.g. data platform, extracted module). It needs a new ADR.

## Consequences
- Every listener is idempotent (at-least-once delivery).
- Monitor the event publication backlog (alert if incomplete for more than 10 min).
- Event schemas are versioned per architecture §4.5.
