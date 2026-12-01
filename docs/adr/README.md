# Architecture Decision Records

Format: MADR-style. Status values: Proposed · Accepted · Superseded · Deprecated.

| ADR | Title | Status |
|---|---|---|
| [ADR-001](ADR-001-modular-monolith.md) | Modular monolith (Spring Modulith) instead of microservices | Proposed |
| [ADR-002](ADR-002-module-boundaries.md) | Module boundaries, package layout and verification | Proposed |
| [ADR-003](ADR-003-multi-tenancy-rls.md) | Multi-tenancy: shared database, schema per module, tenant_id + RLS | Proposed |
| [ADR-004](ADR-004-events-outbox-broker.md) | Domain events via the Modulith outbox; no message broker in MVP | Proposed |
| [ADR-005](ADR-005-nextjs-multi-zones.md) | Next.js multi-zones instead of Module Federation | Proposed |
| [ADR-006](ADR-006-bff-auth.md) | BFF on Spring Cloud Gateway instead of Auth.js | Superseded by ADR-021 |
| [ADR-007](ADR-007-keycloak.md) | Keycloak realms, organisations and member OTP login | Deferred (ADR-023) |
| [ADR-008](ADR-008-biometric-matching-on-device.md) | Biometric matching on-device; no templates in the cloud | Proposed |
| [ADR-009](ADR-009-edge-gateway-offline.md) | Edge gateway, access snapshot and decision modes | Proposed – SPIKE S-1 |
| [ADR-010](ADR-010-money-and-time.md) | Money in paise; data-driven tax; business dates per location | Proposed |
| [ADR-011](ADR-011-reporting-store.md) | Reporting: event-fed read models in PostgreSQL | Proposed |
| [ADR-012](ADR-012-api-versioning-contract-first.md) | REST /api/v1, OpenAPI 3.1 contract-first, RFC 9457 errors | Proposed |
| [ADR-013](ADR-013-licensing-capability-gate.md) | Licensing and the three-gate capability check | Accepted |
| [ADR-014](ADR-014-reservations-exclusion-constraints.md) | Reservations via PostgreSQL exclusion constraints | Proposed |
| [ADR-015](ADR-015-valkey.md) | Valkey instead of Redis | Deferred (ADR-023) |
| [ADR-016](ADR-016-cloud-region-residency.md) | Cloud provider, India regions and data residency | Superseded by ADR-020 |
| [ADR-017](ADR-017-platform-console-host.md) | Platform console as a separate zone and host | Accepted |
| [ADR-018](ADR-018-no-shared-server-cache-tenant-data.md) | No Next.js server caching of tenant or user data | Proposed |
| [ADR-020](ADR-020-tomcat-nginx-vm-deployment.md) | Deployment on Tomcat and Nginx VMs at a local Indian provider (no Kubernetes) | Accepted (PO-DIR-02) |
| [ADR-021](ADR-021-backend-hosted-session-no-gateway.md) | No separate gateway – backend hosts login and sessions behind Nginx | Accepted |
| [ADR-022](ADR-022-local-pc-deployment-for-now.md) | Deploy to the product owner's local PC for now – no VMs | Accepted (PO-DIR-03) |
| [ADR-023](ADR-023-no-keycloak-no-tls-for-now.md) | No Keycloak, no TLS and no Valkey for now – backend-owned login on localhost | Accepted (PO-DIR-04) |
