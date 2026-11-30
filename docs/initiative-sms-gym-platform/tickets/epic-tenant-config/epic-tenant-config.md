---
type: epic
title: "Tenant, location, facility and configuration (EPIC-02)"
parent: initiative-sms-gym-platform
covers: ["R3"]
sources: [docs/initiative-sms-gym-platform/initiative-sms-gym-platform.md, docs/prd.md]
companions: [docs/architecture.md, docs/ux-spec.md, docs/design/DESIGN.md]
after: []
refined: true
risk: medium
---

# Tenant, location, facility and configuration (EPIC-02)

## Description

An Owner sets up tenant, locations, facilities and zones, and changes effective-dated, validated configuration with the source level visible.

## Outcome

An Owner can describe each location and its rules in configuration, without a developer.

## Requirements

- R1 (parent R3; FR-020, FR-021): Owners maintain tenant profile, branding, GSTINs and locations with time zone, hours, holidays and the 24×7 flag.
- R2 (parent R3; FR-022, FR-027, FR-030): Owners define facilities and zones per location, and safety capacities need Owner confirmation before a facility can open.
- R3 (parent R3; FR-023–FR-026, PRD §6): Configuration values are effective-dated, validated against the catalogue, audited, and resolved with their source level visible.
- R4 (parent R3; FR-028): A seeded demo tenant with anonymised data exists for demos and tests.

## Constraints

- C3, C4, C10, C13 (parent constraints)
- Onboarding wizard (FR-029) is delivered by epic-licensing because its steps depend on licences.

## Done when

- Tenant, locations (time zone, hours, holidays), facilities and zones can be created and edited with validation.
- Configuration values are effective-dated, validated against the catalogue (PRD §6) and audited; the settings UI shows the effective value and its source level.
- Owner-confirmed safety capacities block facility opening until confirmed (FR-030).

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
- Decision (2026-11-30): no prd-epic needed – PRD FRs, architecture and the system UX spec settle this epic (PRD judgment gate).
- Decision (2026-11-30): stories sized to the build prompt Part D limit (≤ 3 days, vertical slice) rather than BMAD's 1–3 chunky stories; each still verifiable end to end.
- Decision (2026-11-30): epic 3 entries wait on 2.3 (roles) and 2.5 (audit) because configuration changes are permission-checked and audited.
- Decision (2026-11-30): capability enablement storage is built by epic-licensing 4.2, not here.
- Decision (2026-11-30): story split approved by the product owner.
- Decision (2026-11-30): epic-level UX (ux-epic) and architecture (arch-epic) passes declined by the product owner; the system UX spec and architecture/ADRs settle this epic.
