---
id: 6
type: story
title: "The Owner onboards a location with a wizard showing only licensed steps"
parent: epic-licensing
covers: [R6]
after: [2, '3.3']
refined: true
hitl: false
risk: medium
---

# The Owner onboards a location with a wizard showing only licensed steps

## Description

A newly licensed location gets a guided set-up on SCR-SE-13. The Owner walks through hours, facilities, capabilities, plans, staff and devices, and sees only the steps and choices for what that location is licensed for. Each step reuses the existing settings features, so the wizard adds order and focus, not new rules. Finishing marks the location ready.

## Requirements

1. **Gym-only location shows Gym steps only** (R6 / FR-029)
   **Given** Thane is licensed for Gym only
   **When** the Owner opens the onboarding wizard for Thane
   **Then** the steps are hours, facilities, capabilities, plans, staff and devices
   **And** no spa, thermal, arena or pool step, choice or facility type appears anywhere in the wizard.

2. **Gym and Thermal location adds thermal set-up** (R6 / FR-029, FR-030)
   **Given** Andheri is licensed for Gym and Thermal
   **When** the Owner reaches the facilities step
   **Then** gym floor and thermal facility types are offered
   **And** adding a dry sauna asks the Owner to confirm its safe capacity before it can open for booking.

3. **Hours step** (R6 / FR-029, FR-021)
   **Given** the hours step
   **When** the Owner saves opening hours per weekday and holidays
   **Then** they are stored on the location as in location settings
   **And** invalid hours, such as closing before opening, are refused with field-level messages and an error summary.

4. **Capabilities step** (R6 / FR-029, FR-006)
   **Given** Andheri is licensed for Gym and Thermal
   **When** the Owner reaches the capabilities step
   **Then** only Gym and Thermal show with Enabled toggles and their set-up status
   **And** enabling one is audited and emits `capability.enabled`, as on SCR-SE-04.

5. **Plans step is a placeholder** (R6 / FR-029)
   **Given** plans are not yet available in the product
   **When** the Owner reaches the plans step
   **Then** the step says plans are set up later and lets the Owner continue.

6. **Staff step** (R6 / FR-029)
   **Given** the staff step
   **When** the Owner adds a staff user with a role for Andheri
   **Then** the user is created with that role and location as in staff settings.

7. **Licence added during onboarding** (R6 / FR-029; NFR-064)
   **Given** the Owner is part way through Thane's wizard and a Platform Admin then licenses Thermal at Thane
   **When** the Owner returns to the wizard after 5 minutes
   **Then** the thermal facility choice now appears.

8. **Unconfigured steps are flagged** (R6 / FR-029; UX §4.1)
   **Given** Thermal is enabled at Andheri but no thermal facility exists
   **When** the Owner views the wizard's progress
   **Then** the thermal set-up shows as not done with a "Set up sauna" action.

9. **Finishing marks the location ready** (R6 / FR-029; UJ-09)
   **Given** the Owner has completed every shown step for Andheri
   **When** they finish the wizard
   **Then** Andheri is marked ready and the go-live checklist shows every item done.

10. **Wizard is per location** (R6 / FR-029)
    **Given** FitZone has Andheri ready and Thane not started
    **When** the Owner switches to Thane
    **Then** the wizard opens for Thane with Thane's licensed steps, and Andheri stays ready.

11. **Permission denied** (R6 / PRD §7 `tenant.config.manage`)
    **Given** a Branch Manager and a Receptionist at Thane
    **When** either opens the wizard or calls a wizard step to save
    **Then** the Receptionist cannot open it and the Branch Manager sees it read-only; both save attempts are refused with a permission error.

12. **Changes are audited** (R6 / FR-024; initiative C10)
    **Given** any value saved in a wizard step
    **When** it is saved
    **Then** the audit log holds the same before and after entry as when saved from settings.

13. **Accessible and bilingual** (R6 / initiative C13; DESIGN.md)
    **Given** the wizard in Hindi and in English
    **When** the Owner completes it by keyboard only
    **Then** every step, error summary and progress state is reachable and labelled, and no step relies on colour alone.

## Constraints

| Permission | Roles (scope) | Use here |
|---|---|---|
| `tenant.config.manage` | Owner (tenant); Branch Manager read (locations) | Hours, facilities, wizard |
| `config.facility.manage` | Owner (tenant) | Facilities step; safe capacity needs Owner confirmation |
| `tenant.capability.enable` | Owner (tenant) | Capabilities step |
| `staff.manage` | Owner (tenant) | Staff step |
| `device.manage` | Owner (tenant) | Devices step |

## Boundaries

- Touch point: plan templates arrive with epic-catalogue-plans; the plans step stays a placeholder until then.
- Touch point: pairing an edge gateway and testing with the simulator belong to epic-devices-edge.
- Touch point: hours, facilities and policies are saved through epic-tenant-config features (stories 3.1–3.3); staff through epic-identity-rbac-audit.
- Licence dashboard and self-service upgrade belong to epic-licence-ops-corporate.
- Must not change: the rules and validation of each settings screen the wizard reuses.

## References

- parent — docs/initiative-sms-gym-platform/tickets/epic-licensing/epic-licensing.md, Requirements R6
- prd — docs/prd.md, §4.2 FR-021, FR-024, FR-029, FR-030; §4.1 FR-006; §7.2; §10.2 `capability.enabled`
- prd — docs/product-packaging-and-licensing.md, §3.1 three-gate rule, §5 LIC-05
- design — docs/ux-spec.md, UJ-09, SCR-SE-13, SCR-SE-04, §2.4 licence-aware UX rules, §4.1 state patterns, §5.2 SetupChecklist and ErrorSummary
- design — docs/design/DESIGN.md, Do's and Don'ts (hide unlicensed features)
- glossary — docs/domain-glossary.md, §9a

## Notes

- Open question: what "ready" changes for the location (for example, whether anything is held back until it is ready); UJ-09 shows only a go-live checklist.
- Open question: does the wizard keep progress per step, and can the Owner skip a step and come back?
- Open question: what the devices step does before epic-devices-edge exists — placeholder like plans, or skipped?
- Open question: does the wizard also cover tenant and new-location creation (FR-029 starts at tenant), or only an existing location?
- Test levels: unit (step list per licence set), module (wizard step saves through existing settings), E2E Playwright (Gym-only and Gym + Thermal paths, keyboard and Hindi), security negative tests per role.
- Definition of Done: build prompt Part D (epic constraint C12).
