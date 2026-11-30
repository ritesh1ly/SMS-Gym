---
type: epic
title: "Tenant, location, facility and configuration (EPIC-02)"
parent: initiative-sms-gym-platform
covers: ["R3"]
sources: [docs/initiative-sms-gym-platform/initiative-sms-gym-platform.md, docs/prd.md]
companions: []
after: []
refined: false
risk: medium
---

# Tenant, location, facility and configuration (EPIC-02)

## Description

An Owner sets up tenant, locations, facilities and zones, and changes effective-dated, validated configuration with the source level visible.

## Outcome

An Owner can describe each location and its rules in configuration, without a developer.

## Done when

- Tenant, locations (time zone, hours, holidays), facilities and zones can be created and edited with validation.
- Configuration values are effective-dated, validated against the catalogue (PRD §6) and audited; the settings UI shows the effective value and its source level.
- Owner-confirmed safety capacities block facility opening until confirmed (FR-030).
- The onboarding wizard shows only steps for licensed capabilities.

## Boundaries

- Plans and prices belong to epic-catalogue-plans.
- Licences belong to epic-licensing; this epic stores tenant-side enablement only through the licensing API.

## References

- parent — docs/initiative-sms-gym-platform/initiative-sms-gym-platform.md, Requirements R3
- prd — docs/prd.md, PRD §4.2 FR-020–030, §6 configuration catalogue; UX SCR-SE-01–03, 07, 13
- architecture — docs/architecture.md; docs/adr/README.md
- design — docs/ux-spec.md; docs/design/DESIGN.md

## Notes

- Waits on epic 2 because: principal, permissions and audit API
