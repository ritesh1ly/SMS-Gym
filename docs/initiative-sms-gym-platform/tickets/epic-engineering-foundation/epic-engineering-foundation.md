---
type: epic
title: "Engineering foundation (EPIC-00)"
parent: initiative-sms-gym-platform
covers: ["R1"]
sources: [docs/initiative-sms-gym-platform/initiative-sms-gym-platform.md, docs/prd.md]
companions: [docs/architecture.md, docs/ux-spec.md, docs/design/DESIGN.md]
after: []
refined: true
risk: high
---

# Engineering foundation (EPIC-00)

## Description

A trunk-based monorepo builds, tests, scans and deploys the modulith, gateway and one zone to dev, and spikes S-3, S-4 and S-5 have answers.

## Outcome

Every later epic builds on a working pipeline, skeleton and decided stack instead of re-inventing it.

## Requirements

- R1 (parent R1; PRD Part H, arch §12.1): The monorepo builds backend, gateway, edge, simulator and zones, and CI blocks a merge on any failed build, test, Modulith verify, ArchUnit, Sonar gate or Part E security scan.
- R2 (parent R1; arch §4.2–4.3, §5.2, ADR-001–003): The modulith skeleton enforces module boundaries, domain purity and tenant isolation (RLS + tenant context) with automated tests.
- R3 (parent R1; arch §7.1–7.2, ADR-005, ADR-021, ADR-023, readiness S-3, S-5): A staff user signs in once through Nginx and the backend-owned sign-in and session (no Keycloak for now) and moves between two zones with the session validated server-side.
- R4 (parent R1; arch §9, §11, ADR-022): Main deploys core.war to the local PC's Tomcat 11 and the zones behind its Nginx with local scripts, with logs and metrics viewable locally.
- R5 (parent R1; arch §8.1, §12.2): A threat model and coding standards exist and are referenced by the PR template.
- R6 (parent R1 Done when; NFR-012, NFR-027): Before GA an external pen test passes and a DR drill meets RPO ≤ 1 h / RTO ≤ 4 h.

## Constraints

- C4, C5, C12 (parent constraints)
- Pins per docs/research/technical-research.md §1 (JDK ≥ 25.0.5.1 equivalent, Boot 4.2, Modulith 2.2, Next 16.4.x ≥ 16.4.5, Keycloak 26.8, PostgreSQL 18 or fallback 17, Valkey 9).

## Done when

- CI runs build, tests, Modulith verify, ArchUnit, contract tests, Sonar gate and all Part E security scans on every PR, and blocks merge on failure.
- The modulith skeleton, gateway (BFF) and shell zone deploy to dev with OIDC login against Keycloak and a cross-zone navigation working.
- Spikes S-3 (Nginx + backend session + 2 zones + SSE), S-4 (self-managed PostgreSQL 18 HA, Valkey, storage and Vault on the Indian provider) and S-5 (backend OIDC login and sessions as a WAR on Tomcat 11 behind Nginx) have recorded results and any ADR updates.
- Threat model (docs/security/threat-model.md) and coding standards (docs/standards/) exist.
- Before GA: external pen test passed and DR drill meets RPO ≤ 1 h / RTO ≤ 4 h (owned here as the platform hardening gate).

## Boundaries

- Business modules beyond skeletons belong to their epics.
- Edge gateway and simulator code beyond the empty project skeleton belong to epic-devices-edge.

## References

- parent — docs/initiative-sms-gym-platform/initiative-sms-gym-platform.md, Requirements R1
- prd — docs/prd.md, PRD §8.1 EPIC-00; architecture §4, §7, §11, §12; readiness §3 (S-3, S-4, S-5)
- architecture — docs/architecture.md; docs/adr/README.md
- design — docs/ux-spec.md; docs/design/DESIGN.md

## Notes

- None yet.
- Decision (2026-11-30): no prd-epic needed – PRD FRs, architecture and the system UX spec settle this epic (PRD judgment gate).
- Decision (2026-11-30): stories sized to the build prompt Part D limit (≤ 3 days, vertical slice) rather than BMAD's 1–3 chunky stories; each still verifiable end to end.
- Parked: R6 (pen test + DR drill) – becomes the final MVP story once epic-pool-safety is planned; a story here would wait on a later epic (order conflict).
- Decision (2026-11-30): 1.4 ships a seeded dev tenant with two locations so epics 2–3 can run before real provisioning (tenant-config 3.1, platform console 4.1).
- Decision (2026-11-30): story split approved by the product owner.
- Decision (2026-11-30): epic-level UX (ux-epic) and architecture (arch-epic) passes declined by the product owner; the system UX spec and architecture/ADRs settle this epic.
- Decision (2026-12-01): REPLAN for PO-DIR-02 / ADR-020 before any story started – entries 1, 2, 3, 5 and 6 rewritten for Tomcat WARs, Nginx routing and VMs; their stories are back to refined: false until the product owner re-approves.
- Decision (2026-12-01): no Docker/Kubernetes and PostgreSQL + pgvector (ADR-020) – entry 4 is also rewritten and back to refined: false.
- Decision (2026-12-01): no separate gateway (ADR-021) and plain PostgreSQL (pgvector removed) – entries 1, 3, 5 and 6 rewritten again.
- Decision (2026-12-01): the six rewritten foundation stories (ADR-020/021, no Docker/Kubernetes, plain PostgreSQL) approved by the product owner ("approve foundation stories").
- Decision (2026-12-01): PO-DIR-03 / ADR-022 – no VMs. Entry 2 (provider spike S-4) is parked until production hosting is chosen; entry 6 is re-targeted to the local PC and back to refined: false until re-approved.
- Parked: entry 2 – spike S-4 on provider VMs – waits for a production-hosting decision (ADR-020 deferred).
- Decision (2026-12-01): story 6 re-targeted to the local PC (ADR-022) approved by the product owner ("approve 1.6").
- Decision (2026-12-01): PO-DIR-04 / ADR-023 – no Keycloak, no TLS, no Valkey; entries 1, 5 and 6 rewritten again and back to refined: false until re-approved.
- Decision (2026-12-01): entries 1, 5 and 6 rewritten for ADR-023 approved by the product owner ("approve the 4 stories"); lockout, password-policy and sign-in-name values stay placeholders until settled during the build.
