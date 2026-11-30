---
type: epic
title: "Engineering foundation (EPIC-00)"
parent: initiative-sms-gym-platform
covers: ["R1"]
sources: [docs/initiative-sms-gym-platform/initiative-sms-gym-platform.md, docs/prd.md]
companions: []
after: []
refined: false
risk: high
---

# Engineering foundation (EPIC-00)

## Description

A trunk-based monorepo builds, tests, scans and deploys the modulith, gateway and one zone to dev, and spikes S-3, S-4 and S-5 have answers.

## Outcome

Every later epic builds on a working pipeline, skeleton and decided stack instead of re-inventing it.

## Done when

- CI runs build, tests, Modulith verify, ArchUnit, contract tests, Sonar gate and all Part E security scans on every PR, and blocks merge on failure.
- The modulith skeleton, gateway (BFF) and shell zone deploy to dev with OIDC login against Keycloak and a cross-zone navigation working.
- Spikes S-3 (gateway + 2 zones + SSE), S-4 (managed PostgreSQL 18/Valkey in India regions) and S-5 (Spring Cloud Gateway on Boot 4.2) have recorded results and any ADR updates.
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
