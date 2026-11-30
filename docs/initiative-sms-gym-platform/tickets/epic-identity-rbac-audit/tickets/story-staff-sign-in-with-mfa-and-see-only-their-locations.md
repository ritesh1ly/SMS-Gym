---
id: 2
type: story
title: "Staff sign in with MFA and see only their locations"
parent: epic-identity-rbac-audit
covers: [R1, R2]
after: [1, '1.4']
refined: true
hitl: false
risk: high
---

# Staff sign in with MFA and see only their locations

## Description

Staff of the seeded tenant sign in with their own account, enrol MFA where their role needs it, and pick one of their assigned locations. From then on every read is limited to their tenant and their locations, and mobile, ID and health fields stay masked unless the user holds the matching permission. This is the first end-to-end slice of R1 and R2; roles and the per-endpoint check are completed in 2.3.

## Requirements

1. **A staff user signs in and picks a location** (R1, R2 / FR-040, FR-043)
   **Given** a Receptionist of the seeded tenant assigned to two locations
   **When** they sign in on the login screen
   **Then** the location picker shows exactly those two locations
   **And** after picking one, its name is shown in the top bar on every staff screen
   **And** no access or refresh token is stored in the browser.

2. **A user with one location skips the picker** (R2 / FR-043)
   **Given** a Trainer assigned to one location
   **When** they sign in
   **Then** they land in that location without seeing the picker.

3. **An Owner without MFA must enrol** (R1 / FR-041)
   **Given** an Owner with no MFA enrolled
   **When** they sign in with the right password
   **Then** they must enrol MFA before any other screen opens
   **And** they cannot skip or postpone enrolment.

4. **MFA is enforced for every required role** (R1 / FR-041)
   **Given** users with the Owner, Manager, Accountant, Platform Admin and Platform Sales roles, each with MFA enrolled
   **When** each signs in with the right password but no MFA code
   **Then** sign-in does not complete for any of them.

5. **The tenant can add MFA roles but not remove them** (R1 / FR-041)
   **Given** the tenant adds Receptionist to `mfa.requiredRoles`
   **When** a Receptionist without MFA next signs in
   **Then** they must enrol MFA
   **And** a save that removes Owner, Manager or Accountant from `mfa.requiredRoles` is refused with a validation message.

6. **MFA stays optional for other staff** (R1 / FR-041)
   **Given** a Trainer with no MFA and Trainer not in `mfa.requiredRoles`
   **When** they sign in
   **Then** they get in without an MFA step
   **And** they can enrol MFA themselves on My account & MFA.

7. **An idle session ends after the configured time** (R1 / FR-040)
   **Given** `session.staff.idleMinutes` is 30 (the default)
   **When** a signed-in user makes no request for 30 minutes
   **Then** their next request sends them to the login screen
   **And** the old session cookie no longer works.

8. **The tenant changes the idle timeout within limits** (R1 / FR-040)
   **Given** the tenant sets `session.staff.idleMinutes` to 10
   **When** a user is idle for 10 minutes
   **Then** the session ends
   **And** values below 5 or above 480 are refused.

9. **Tokens are short-lived and refresh rotates** (R1 / FR-040, NFR-024)
   **Given** a signed-in staff user
   **When** the access token is inspected and a used refresh token is replayed
   **Then** the access token lives 5 minutes or less
   **And** the replayed refresh token is rejected.

10. **A Manager cannot read another location** (R2 / FR-043)
    **Given** a Manager assigned only to location A
    **When** they request a record of location B by its id
    **Then** the answer is 404, with no hint that the record exists
    **And** list results contain only location A records.

11. **A user cannot pick a location they are not assigned to** (R2 / FR-043)
    **Given** a Receptionist assigned only to location A
    **When** they send a request that names location B as the current location
    **Then** the request is refused and no location B data is returned.

12. **Nobody reads another tenant's data** (R2 / FR-043, NFR-023; epic C4)
    **Given** an Owner of tenant X and a record of tenant Y
    **When** the Owner requests that record by id, through the API and through any list or search
    **Then** the answer is 404 or an empty list
    **And** a database query run under tenant X's context returns no tenant Y rows, even without the API filter.

13. **Masked fields unmask only with the permission** (R2 / FR-046)
    **Given** a member record with mobile, ID number and a health declaration
    **When** an Owner, a Receptionist and a Trainer each open it
    **Then** the Owner sees all three unmasked
    **And** the Receptionist sees the full mobile, a masked ID number and only the health flag
    **And** the Trainer sees mobile and ID masked and no health fields.

14. **Masking happens on the server** (R2 / FR-046)
    **Given** a Trainer without `member.pii.view`
    **When** they call the API for the member record directly
    **Then** the response already holds the masked values, not the full ones.

15. **Biometric templates are never shown** (R2 / FR-046)
    **Given** an Owner with every tenant permission
    **When** they open or export any member record
    **Then** no biometric template is shown or exported.

16. **Platform staff see no tenant data by default** (R2 / FR-046; epic R5)
    **Given** a signed-in Platform Admin with no approved support access
    **When** they call a tenant staff endpoint for the seeded tenant
    **Then** the request is denied and no member data is returned.

17. **A wrong MFA code does not let anyone in** (R1 / FR-041)
    **Given** a Manager with MFA enrolled
    **When** they enter a wrong MFA code
    **Then** sign-in fails with a message that does not say which factor was wrong
    **And** after repeated failures the login screen shows the locked-account state.

18. **Screens meet the accessibility rules** (R1 / NFR-050, NFR-051; epic C13)
    **Given** the login, MFA enrolment, location picker and My account & MFA screens in English and Hindi
    **When** they are run through the automated accessibility check and used by keyboard only
    **Then** there are no violations, every step works by keyboard, MFA code fields allow paste and autofill, and on a validation error focus moves to the error summary.

## Constraints

| Permission | Roles (scope) | Limit |
|---|---|---|
| `member.pii.view` | OWN (T), MGR (L), REC (L, mobile only) | – |
| `member.health.view` | OWN (T), MGR (L); THR (own clients); ATT (thermal declaration only); REC (flag only) | – |

| Config key | Default | Level | Validation |
|---|---|---|---|
| `session.staff.idleMinutes` | 30 | T | 5–480 |
| `mfa.requiredRoles` | Owner, Manager, Accountant | T (may add, not remove) | superset of platform minimum |

- Platform Admin and Platform Sales always need MFA (FR-041); they sign in to the `platform` realm, never the tenant one (ADR-007, ADR-017).
- Location scope is checked in the application; tenant isolation is checked in the API and in row-level security (ADR-003).

## Boundaries

- Touch point: gateway login and single sign-on across zones from 1.5 — reused, must not change; owner: epic-engineering-foundation.
- Touch point: seeded tenant, locations and users from 1.4 — used as test data; owner: epic-engineering-foundation.
- Member OTP sign-in to the PWA (FR-050) belongs to epic-members-consent.
- Role editing, staff assignment and the per-endpoint permission check belong to 2.3.
- Audit entries for sign-in and MFA changes are checked in 2.5.
- Support access for Platform Admins belongs to 2.6.
- Licence and capability checks belong to epic-licensing.

## References

- parent — docs/initiative-sms-gym-platform/tickets/epic-identity-rbac-audit/epic-identity-rbac-audit.md, Requirements R1, R2
- prd — docs/prd.md, §4.3 FR-040, FR-041, FR-043, FR-046; §5.3 NFR-023, NFR-024; §5.6 NFR-050, NFR-051; §6.2; §7.1, §7.2
- architecture — docs/architecture.md, §5.2 Multi-tenancy and row-level security; §7.2 BFF, session and auth; §8.2 Controls mapping
- architecture — docs/adr/ADR-003-multi-tenancy-rls.md
- architecture — docs/adr/ADR-006-bff-auth.md
- architecture — docs/adr/ADR-007-keycloak.md
- architecture — docs/adr/ADR-017-platform-console-host.md
- design — docs/ux-spec.md, §2.5 shell sitemap (SCR-SH-06); §4.3 SCR-SH-01, SCR-SH-02; §4.1 Global state patterns; §5.3 Accessibility
- design — docs/design/DESIGN.md, Do's and Don'ts (location name in the top bar)
- glossary — docs/domain-glossary.md, Scope, Masked data
- standards — docs/bmad-build-prompt.md, Part D, Part E

## Notes

- Assumption: masking is checked against member records seeded as test data, since member registration arrives in epic-members-consent.
- Open question: the sources set no lockout threshold or lock duration for wrong passwords or MFA codes (PRD §6.2 covers OTP only).
- Open question: how soon a removed location assignment or role takes effect for a user who is already signed in.
- Extra check: run the cross-tenant and cross-location tests with caches warm, to show no cached tenant data leaks between tenants.
- Test levels: unit, module, contract, end to end (sign-in, MFA, idle timeout), security negative tests per role, cross-tenant suite.
- Definition of Done: build prompt Part D (epic constraint C12).
