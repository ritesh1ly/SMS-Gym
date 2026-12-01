# ADR-001: Modular monolith (Spring Modulith) instead of microservices

| Item | Detail |
|---|---|
| Status | Proposed |
| Date | 30 Nov 2026 |
| Deciders | Architect (draft) · to be confirmed by tech lead and product owner |
| Trace | Build prompt Part A; AD-8; NFR-070 |

## Context
19 bounded contexts, one small team (about 8 engineers), strong consistency needs (payments ↔ subscriptions ↔ access) and a requirement for strictly isolated modules.

## Decision
Build **one deployable Spring Boot 4.2 application** structured as a **Spring Modulith 2.2** modular monolith. Module boundaries are verified by `ApplicationModules.verify()` and ArchUnit on every build. The branch **edge gateway** and **device simulator** are the only separate runtime services (different deployment location, not a domain split). The web gateway (BFF) is separate infrastructure.

## Alternatives considered
- **Microservices per context:** independent scaling and deploys, but distributed transactions, network failure modes, 19 pipelines and an operational load the team cannot carry at MVP.
- **Unstructured monolith:** fast at first, but boundaries erode; rejected by the build prompt.

## Consequences
- Positive: one transaction boundary when needed, simple local development, refactoring across modules is cheap, and one observability surface.
- Negative: one deployable means one release train; scaling is uniform (mitigated by an `api` and a `worker` profile of the same image).
- Exit path: modules talk only through public APIs and events persisted in the event registry, so a module can later be extracted (e.g. `reporting` or `notification`) by externalising its events (ADR-004).
