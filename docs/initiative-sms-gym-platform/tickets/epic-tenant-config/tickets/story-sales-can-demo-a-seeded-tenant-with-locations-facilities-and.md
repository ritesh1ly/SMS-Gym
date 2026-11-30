---
id: 4
type: story
title: "Sales can demo a seeded tenant with locations, facilities and policies"
parent: epic-tenant-config
covers: [R4]
after: [2, 3]
refined: true
hitl: false
risk: low
---

# Sales can demo a seeded tenant with locations, facilities and policies

## Description

A repeatable seed creates a demo tenant with anonymised data: locations, facilities, zones and policy values. Platform Sales use it for demos and the team uses it for tests, so it must give the same result every run and never reach production.

## Requirements

1. **Seed on an empty environment** (R4 / FR-028)
   **Given** an empty dev, test or staging environment
   **When** the demo seed runs
   **Then** a demo tenant exists whose profile, locations, facilities, zones and policy values show correctly on SCR-SE-01, SCR-SE-02, SCR-SE-03 and SCR-SE-07

2. **Locations show different business dates** (R4 / FR-028, FR-021)
   **Given** the seeded demo tenant
   **When** the business calendar is asked for each demo location's business date at one instant near midnight
   **Then** each location answers from its own time zone, opening hours and holidays as seeded

3. **Source levels are visible** (R4 / FR-028, FR-026)
   **Given** the seeded demo tenant
   **When** a user opens SCR-SE-07 for a demo location
   **Then** at least one value shows each of the sources default, tenant and location

4. **Safety capacities are confirmed** (R4 / FR-028, FR-030)
   **Given** the seeded demo tenant has a facility with a safety capacity
   **When** a user opens it on SCR-SE-03
   **Then** its safe capacity shows as confirmed and the facility can be opened

5. **Re-run changes nothing** (R4 / FR-028)
   **Given** the demo seed has already run once
   **When** it runs again
   **Then** it finishes without error
   **And** the number of demo tenants, locations, facilities, zones and policy values is the same as after the first run

6. **Seeded values pass validation** (R4 / FR-028, FR-025)
   **Given** the seed data
   **When** the seed saves each tenant, location, facility and policy value
   **Then** each passes the same validation as the Settings screens
   **And** a seed with one invalid value stops with a message naming the value, leaving no half-built demo tenant

7. **Only anonymised data** (R4 / FR-028)
   **Given** the seeded demo tenant
   **When** its names, addresses, contacts, GSTINs and PAN are checked
   **Then** every value is made up and none belongs to a real person or business
   **And** contact emails and phone numbers cannot reach a real inbox or phone

8. **Never loaded in production** (R4 / FR-028)
   **Given** the production environment
   **When** anyone tries to run the demo seed
   **Then** the seed refuses to run and loads nothing

9. **Other tenants are untouched** (R4 / C4)
   **Given** an environment that already holds another tenant
   **When** the demo seed runs
   **Then** the other tenant's data is unchanged

## Constraints

- Environments where the seed may run: dev, test and staging only (architecture §11.1); staging holds anonymised or synthetic data only.
- Policy values seeded must exist in the PRD §6 catalogue loaded by story 3.

## Boundaries

- Touch point: demo licences and capability enablement for the demo locations — owned by epic-licensing.
- Touch point: demo plans and prices — owned by epic-catalogue-plans.
- Touch point: demo staff users and roles to sign in with — owned by epic-identity-rbac-audit.
- Touch point: demo members, subscriptions and device scenarios — owned by their own epics.
- Must not change: validation and audit behaviour from stories 1–3; the seed uses them, it does not bypass them.

## References

- parent — docs/initiative-sms-gym-platform/tickets/epic-tenant-config/epic-tenant-config.md, Requirements R4
- prd — docs/prd.md, §4.2 FR-028; §6 configuration catalogue
- architecture — docs/architecture.md, §11.1 Environments
- design — docs/ux-spec.md, SCR-SE-01, SCR-SE-02, SCR-SE-03, SCR-SE-07
- glossary — docs/domain-glossary.md, Tenant, Location
- build — docs/bmad-build-prompt.md, Part H (seed data for demo tenant, anonymised test data only)

## Notes

- Open question: what does the demo tenant hold — how many locations, in which time zones, which lines and add-ons, which overrides? Platform Sales to decide.
- Open question: on a re-run after a demo user changed a value, should the seed reset the demo tenant to its seeded state or leave the change?
- Open question: are seed saves written to the audit log, and under which actor?
- Test levels: module (seed run, re-run, refusal in production), E2E smoke (Playwright on the four Settings screens).
- Definition of Done: build prompt Part D (epic constraint C12).
