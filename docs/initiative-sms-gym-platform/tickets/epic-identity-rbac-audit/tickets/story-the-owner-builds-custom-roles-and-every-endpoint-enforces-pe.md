---
id: 3
type: story
title: "The Owner builds custom roles and every endpoint enforces permission"
parent: epic-identity-rbac-audit
covers: [R2]
after: [2]
refined: true
hitl: false
risk: high
---

# The Owner builds custom roles and every endpoint enforces permission

## Description

Every tenant starts with the default roles of PRD §7, and the Owner can clone them into custom roles and assign staff to roles per location. Every endpoint checks permission and scope, and anything not granted is denied. This completes R2 on top of the sign-in and location scope from 2.2.

## Requirements

1. **Default roles are seeded** (R2 / FR-042)
   **Given** the seeded tenant
   **When** the Owner opens Roles & permissions
   **Then** every tenant role of PRD §7.1 is listed with exactly the permissions and scopes of PRD §7.2
   **And** Platform Admin and Platform Sales are not among the tenant's roles.

2. **A new tenant gets the default roles once** (R2 / FR-042)
   **Given** a TenantCreated event for a new tenant
   **When** it is handled, and then delivered a second time
   **Then** the new tenant has the same default roles as the seeded tenant
   **And** no role is created twice.

3. **The Owner clones a role** (R2 / FR-042)
   **Given** the default Receptionist role
   **When** the Owner clones it as "Senior Receptionist", adds `subscription.suspend` with location scope and saves
   **Then** the new role is listed beside the defaults
   **And** a user given this role at location A can suspend at location A and not at location B.

4. **Removing a permission takes it away** (R2 / FR-042)
   **Given** a custom role that holds `checkin.manual` and a user who has only that role
   **When** the Owner removes `checkin.manual` from the role
   **Then** the user's next manual check-in request is denied.

5. **Platform permissions never go into tenant roles** (R2 / FR-042)
   **Given** the Owner editing a custom role
   **When** they try to add any `platform.*` permission, through the screen or the API
   **Then** the save is refused.

6. **Only the Owner manages roles** (R2 / FR-042)
   **Given** a Manager
   **When** they open Roles & permissions or call the role API to change a role
   **Then** the screen shows the permission error state
   **And** the API answers 403 with a problem-details body.

7. **Staff assignment is scoped to locations** (R2 / FR-043)
   **Given** a Manager of location A
   **When** they assign a new staff user the Receptionist role at location A
   **Then** the user can act at location A only
   **And** the same Manager cannot assign anyone to location B.

8. **A Manager cannot hand out Owner or Accountant** (R2 / FR-043)
   **Given** a Manager on Staff users
   **When** they try to assign the Owner or Accountant role
   **Then** the assignment is refused.

9. **The Owner resets a staff user's MFA** (R1, R2 / FR-041)
   **Given** a Manager who has lost their MFA device
   **When** the Owner resets that user's MFA on Staff users
   **Then** the Manager must enrol MFA again at their next sign-in.

10. **Default deny on every endpoint** (R2 / FR-042)
    **Given** a user whose roles do not grant a permission
    **When** they call an endpoint that needs it
    **Then** the answer is 403
    **And** a permission granted only for another location gives 404 for that location's records.

11. **Own scope means own records only** (R2 / FR-043)
    **Given** a staff user holding `attendance.staff.self` (own scope)
    **When** they try to mark attendance for another staff user
    **Then** the request is denied.

12. **The build fails on an unchecked endpoint** (R2 / FR-042)
    **Given** an endpoint added without a permission check
    **When** the build runs
    **Then** the architecture test fails and names that endpoint.

13. **A negative security test exists for every seeded role** (R2 / FR-042, NFR-020)
    **Given** each default role of PRD §7.1
    **When** the test suite calls every endpoint of this epic with a user holding only that role
    **Then** every endpoint the role is not granted is denied
    **And** every granted endpoint returns only records in the role's scope.

14. **Two Owners edit the same role** (R2 / FR-042)
    **Given** two Owner sessions open on the same role
    **When** both save different changes
    **Then** the second save is refused with the conflict message and the current role
    **And** no change is lost silently.

15. **The roles editor meets the accessibility rules** (R2 / NFR-050, NFR-051; epic C13)
    **Given** Roles & permissions and Staff users in English and Hindi
    **When** they are run through the automated accessibility check and used by keyboard only
    **Then** there are no violations, the permission matrix works by keyboard, and granted and denied cells are not shown by colour alone.

## Constraints

| Permission | Roles (scope) | Limit |
|---|---|---|
| `role.manage` | OWN (T) | – |
| `staff.manage` | OWN (T); MGR (L) | MGR cannot assign OWN/ACC |

- Default deny: any permission not listed for a role is denied, and every endpoint and query checks permission and scope (PRD §7.2).
- Permissions and location scope live in identity-access, not in Keycloak (ADR-007).
- Platform permissions are never assignable to tenant roles (ADR-017).

## Boundaries

- Touch point: sign-in, location picker and masking from 2.2 — must not change.
- Touch point: TenantCreated from the tenant-config module — consumed only; owner: epic-tenant-config.
- Audit entries for role, assignment and MFA-reset changes join the 2.5 coverage tests (NFR-041).
- Approval limits per role belong to 2.4.
- Licence and capability checks on endpoints belong to epic-licensing.
- Permissions for later modules are enforced in their own epics, under the same build check.

## References

- parent — docs/initiative-sms-gym-platform/tickets/epic-identity-rbac-audit/epic-identity-rbac-audit.md, Requirements R2
- prd — docs/prd.md, §4.3 FR-041, FR-042, FR-043; §5.3 NFR-020; §5.6 NFR-050, NFR-051; §7.1, §7.2
- architecture — docs/architecture.md, §4.4 identity-access; §8.2 Controls mapping (Authorisation)
- architecture — docs/adr/ADR-007-keycloak.md
- architecture — docs/adr/ADR-017-platform-console-host.md
- design — docs/ux-spec.md, §2.5 settings-config sitemap (SCR-SE-08, SCR-SE-09); §4.3 SCR-SE-01–03, 07–14 Settings; §4.1 Global state patterns; §5.3 Accessibility
- design — docs/design/DESIGN.md, Colors, Components
- glossary — docs/domain-glossary.md, Permission, Role, Scope
- standards — docs/bmad-build-prompt.md, Part D (RBAC table, security negative tests per role)

## Notes

- Open question: can the Owner edit the default roles in place, or only clone them (FR-042 says clone, PRD §7.1 says clone or customise)?
- Open question: what stops the Owner from removing `role.manage` from the last role that holds it?
- Extra check: a penetration-style pass that replays a Manager's request with a forged location and role in the request body, to show the server ignores them.
- Test levels: unit, module, architecture test, contract, end to end (clone and assign), security negative tests per seeded role.
- Definition of Done: build prompt Part D (epic constraint C12).
