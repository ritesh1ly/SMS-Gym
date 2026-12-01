---
id: 4
type: story
title: "The modulith enforces module boundaries and tenant isolation"
parent: epic-engineering-foundation
covers: [R2]
after: [3]
refined: true
hitl: false
risk: high
---

# The modulith enforces module boundaries and tenant isolation

## Description

The Spring Modulith application gets its shared kernel and two sample modules, and CI proves the rules every later module must follow: module boundaries, domain purity, per-module Flyway migrations and tenant isolation through RLS and the tenant context, all tested against a real PostgreSQL 18 (embedded or installed natively, per ADR-020). This fills in the Modulith verify and ArchUnit checks wired in story 3. It also ships a seeded dev tenant with two locations, which epics 2–3 use until real provisioning exists (epic-tenant-config, epic-licensing).

## Requirements

1. **A clean skeleton passes verification** (R2)
   **Given** the shared kernel and two sample modules, each with a public `api` part and a private `internal` part
   **When** CI runs Modulith verify and the ArchUnit rules
   **Then** both pass
   **And** generated module documentation is published under docs/generated/modules/.

2. **A call into another module's internals fails the build** (R2)
   **Given** sample module A calls a class in the `internal` part of sample module B
   **When** CI runs
   **Then** Modulith verify fails and the merge is blocked.

3. **A cycle between modules fails the build** (R2)
   **Given** module A uses module B's API and module B uses module A's API
   **When** CI runs
   **Then** Modulith verify fails.

4. **Framework code in the domain fails the build** (R2)
   **Given** a class in a module's domain package imports Spring or Jakarta Persistence
   **When** CI runs
   **Then** the domain-purity ArchUnit rule fails.

5. **The remaining ArchUnit rules of architecture §4.3 fail on a violation** (R2)
   **Given** one deliberate violation of each rule: a repository outside its module's persistence package, a controller calling a repository, a JPA entity that is not tenant-scoped, a controller method without an authorisation annotation, a controller method in a line module with neither a capability guard nor a recorded exemption, and a framework dependency in the access-rules library
   **When** CI runs
   **Then** each violation fails its rule.

6. **Each module migrates only its own schema** (R2)
   **Given** each sample module has its own Flyway location and its own schema
   **When** a migration of module A creates or alters an object in schema B
   **Then** the migration lint in CI fails.

7. **Migrations and the application use different roles** (R2)
   **Given** the database after migration
   **When** the roles are inspected
   **Then** migrations ran as `app_owner`
   **And** the application connects as `app_rw`, which is not a table owner and has no `BYPASSRLS`.

8. **Every tenant-scoped table has forced RLS** (R2)
   **Given** a new tenant-scoped table added by a module migration
   **When** migrations finish
   **Then** row-level security is enabled and forced on it with the tenant policy, without the migration author writing the policy.

9. **A cross-tenant read returns zero rows** (R2)
   **Given** rows for tenant T1 and tenant T2 in a sample module table, in a real PostgreSQL 18 (embedded or locally installed)
   **When** a transaction with tenant context T1 reads the table, including by a T2 row's ID
   **Then** it returns only T1 rows, and zero rows for the T2 ID.

10. **A cross-tenant write is rejected** (R2)
    **Given** a transaction with tenant context T1
    **When** it inserts or updates a row with tenant ID T2
    **Then** the database rejects the write.

11. **A missing tenant context fails closed** (R2)
    **Given** no tenant context is set
    **When** code reads or writes a tenant-scoped table
    **Then** the call throws and no rows are read or written.

12. **The tenant context does not leak across pooled connections** (R2)
    **Given** a transaction for T1 finishes and its connection returns to the pool
    **When** the next transaction on the same connection runs for T2
    **Then** it sees only T2 rows.

13. **Location scope limits staff to their locations** (R2)
    **Given** a staff user assigned only to location L1 of the seeded tenant
    **When** they read a location-bound sample table holding rows for L1 and L2
    **Then** only L1 rows are returned.

14. **Cache keys always carry the tenant** (R2)
    **Given** the cache key utility
    **When** code builds a cache key without a tenant ID
    **Then** the call fails
    **And** a value cached for T1 is never returned for T2.

15. **Modules talk through events after commit** (R2)
    **Given** sample module A publishes an event in its `api` and module B listens to it
    **When** A's transaction commits
    **Then** B's listener runs after the commit and the publication is recorded in the event publication registry and completed
    **And** when B's listener fails, the publication stays incomplete and can be resubmitted.

16. **One module boots alone in a module test** (R2)
    **Given** a module test for sample module A
    **When** it runs
    **Then** only module A and the shared kernel start, against embedded PostgreSQL 18, not an in-memory database.

17. **An N+1 query fails the test** (R2)
    **Given** a sample request that loads a list and lazily loads a child per row
    **When** its test runs
    **Then** the query-count check fails the test.

18. **The seeded dev tenant loads in dev** (R2)
    **Given** an empty dev database
    **When** the seed runs
    **Then** one tenant with two locations exists, with synthetic data only
    **And** a second run does not create duplicates.

19. **The seed never reaches production** (R2)
    **Given** the production profile
    **When** the migrations run as the pre-deploy step and the application starts
    **Then** the dev seed does not run.

20. **Migrations do not run at application start-up** (R2)
    **Given** a database with a pending module migration
    **When** the application starts without the migration step
    **Then** the migration is still pending
    **And** the same migrations applied by the separate migration step bring the schema up to date.

21. **Integration tests use the locally installed services** (R2)
    **Given** a developer machine or CI runner with PostgreSQL 18 installed natively
    **When** the RLS and cross-tenant tests of criteria 9–13 run outside a module test
    **Then** they run against that installation, not an in-memory database.

## Constraints

- Pins per technical research §1: Spring Boot 4.2.x, Spring Modulith 2.2.x (JDBC event publication registry, `ARCHIVE` completion mode per architecture §4.1), PostgreSQL 18 (or 17 per spike S-4), Flyway as managed by Boot 4.2 but disabled at start-up (ADR-020), JDK ≥ 25.0.5.1 equivalent.
- NFR-023: zero cross-tenant access, enforced in the API and in RLS, with automated cross-tenant tests in CI that include cache keys.
- NFR-070: Modulith verification and architecture tests pass on every build; no cross-module table access.
- Table conventions per architecture §5.1 for the sample tables: UUIDv7 keys, `tenant_id` not null, indexes lead with `tenant_id`, audit columns, `version` for optimistic locking.
- Real PostgreSQL in every database test: embedded PostgreSQL 18 for module tests, a natively installed PostgreSQL 18 for integration tests; no in-memory database (ADR-020 Decision 10, architecture §12.2).

## Boundaries

- Touch point: CI checks — wired in story 3; this story adds the rules and must keep the pipeline green on a clean build.
- Touch point: seeded tenant — used by story 5 (sign-in) and story 6 (dev deploy); real tenant provisioning belongs to epic-tenant-config, platform console onboarding to epic-licensing.
- The capability guard annotation and its meaning belong to epic-licensing; this story only enforces that every controller method declares one or an exemption.
- Authorisation roles and permissions belong to epic-identity-rbac-audit; the sample modules only need the rule that an annotation is present.
- Business modules beyond the two samples belong to their epics.
- Cross-tenant platform jobs with the `app_platform` role are out; no such job exists yet.
- Touch point: native test services in CI — installed in story 3; this story adds the embedded PostgreSQL base for module tests.

## References

- parent — docs/initiative-sms-gym-platform/tickets/epic-engineering-foundation/epic-engineering-foundation.md, Requirements R2; Notes (seeded dev tenant decision)
- architecture — docs/architecture.md, §4.1 (baseline), §4.2 (module anatomy), §4.3 (boundary verification), §5.1 (table conventions), §5.2 (RLS and tenant context), §9 (N+1 detector), §11.3 (migrations), §12.1 (test-support library), §12.2 (coding standards)
- architecture — docs/adr/ADR-020-tomcat-nginx-vm-deployment.md, Decision 1 (Flyway as a pre-deploy step), 10 (native test services)
- architecture — docs/adr/ADR-001-modular-monolith.md
- architecture — docs/adr/ADR-002-module-boundaries.md
- architecture — docs/adr/ADR-003-multi-tenancy-rls.md
- architecture — docs/adr/ADR-004-events-outbox-broker.md
- prd — docs/prd.md, §5.3 NFR-023, §5.8 NFR-070, NFR-071
- architecture — docs/research/technical-research.md, §1, §1.3 (Modulith 2.x)
- prd — docs/bmad-build-prompt.md, Part D, Part H

## Notes

- Open question: what do the two sample modules model — throwaway samples, or the first slices of real modules (for example tenant-config and audit)?
- Open question: does the seed include staff users with roles and location assignments for story 5, or only the tenant and its two locations?
- Open question: does embedded PostgreSQL 18 run on Windows developer machines and the CI runner, or do module tests also need the local install?
- Extra check: a CI test reads the database catalogue and fails if any table with a `tenant_id` column lacks enabled and forced RLS; it runs against both the embedded and the locally installed PostgreSQL.
- Test levels: unit · module (@ApplicationModuleTest) · contract · e2e · load as applicable.
- Definition of Done: build prompt Part D (epic constraint C12).
