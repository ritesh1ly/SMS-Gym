---
id: 2
type: story
title: "Staff sign in and see only their locations"
parent: epic-identity-rbac-audit
covers: [R1, R2]
after: ['1.4', '1.5']
refined: true
hitl: false
risk: high
---

# Staff sign in and see only their locations

## Description

Staff of the seeded tenant sign in with their own account and password, held by the backend in PostgreSQL, and pick one of their assigned locations. Repeated wrong passwords lock the account, and an idle session ends after the tenant's configured time. From then on every read is limited to their tenant and their locations, and mobile, ID and health fields stay masked unless the user holds the matching permission. This is the first end-to-end slice of R1 and R2; MFA is deferred for now (ADR-023, DEV-4), and roles and the per-endpoint check are completed in 2.3.

## Requirements

1. **A staff user signs in and picks a location** (R1, R2 / FR-040, FR-043)
   **Given** a Receptionist of the seeded tenant assigned to two locations
   **When** they sign in on the login screen with their username and password
   **Then** the location picker shows exactly those two locations
   **And** after picking one, its name is shown in the top bar on every staff screen
   **And** no token or password is stored in the browser.

2. **A user with one location skips the picker** (R2 / FR-043)
   **Given** a Trainer assigned to one location
   **When** they sign in
   **Then** they land in that location without seeing the picker.

3. **A wrong password does not let anyone in** (R1 / FR-040)
   **Given** a Manager of the seeded tenant
   **When** they enter a wrong password, or someone enters a username that does not exist
   **Then** sign-in fails with the same message in both cases, which does not say whether the username exists
   **And** no session is created.

4. **Repeated wrong passwords lock the account** (R1 / FR-040)
   **Given** a Manager of the seeded tenant
   **When** a wrong password is entered more times in a row than the lockout threshold allows
   **Then** the login screen shows the locked-account state
   **And** sign-in with the right password also fails until the lock ends
   **And** the failure count is kept in PostgreSQL, so a backend restart does not reset it.

5. **Passwords are never kept in plain text** (R1 / FR-040; NFR-035)
   **Given** staff users created for the tests and a run of the sign-in tests, including failed sign-ins
   **When** the user table, the backend, Tomcat and Nginx logs, the audit records and the API responses are searched for the test passwords
   **Then** each password is stored only as an Argon2id hash
   **And** no plain-text password is found anywhere.

6. **A weak password is refused** (R1 / FR-040)
   **Given** a staff user setting a password
   **When** the password does not meet the password policy
   **Then** it is refused with a message that names the rule it breaks
   **And** the old password still works.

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

9. **A backend restart keeps users signed in** (R1 / FR-040)
   **Given** a signed-in staff user with a current location
   **When** the local Tomcat restarts
   **Then** their next request still has the same session and the same current location, because the session lives in PostgreSQL.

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

17. **Each role is refused what it may not see** (R2 / FR-043, FR-046)
    **Given** a signed-in Owner, Manager, Receptionist, Trainer and Platform Admin
    **When** each calls the location, tenant and masking cases of criteria 10–16 that their role must not pass
    **Then** every such call is refused or returns masked data, and the security test suite has at least one negative test per role.

18. **Screens meet the accessibility rules** (R1 / NFR-050, NFR-051; epic C13)
    **Given** the login screen (with its error and locked-account states) and the location picker in English and Hindi
    **When** they are run through the automated accessibility check and used by keyboard only
    **Then** there are no violations, every step works by keyboard, the password field allows paste and autofill, and on a validation error focus moves to the error summary.

## Constraints

| Permission | Roles (scope) | Limit |
|---|---|---|
| `member.pii.view` | OWN (T), MGR (L), REC (L, mobile only) | – |
| `member.health.view` | OWN (T), MGR (L); THR (own clients); ATT (thermal declaration only); REC (flag only) | – |

| Config key | Default | Level | Validation |
|---|---|---|---|
| `session.staff.idleMinutes` | 30 | T | 5–480 |

- ADR-023: the backend owns staff sign-in behind one replaceable interface; passwords hashed with Argon2id; lockout after repeated failures; password policy; sessions in PostgreSQL; authoritative counters such as lockouts in PostgreSQL, not in a cache.
- Platform Admin and Platform Sales are platform accounts, never accounts of a tenant, and platform permissions are never assignable to tenant roles (ADR-017).
- Location scope is checked in the application; tenant isolation is checked in the API and in row-level security (ADR-003).

## Boundaries

- Touch point: backend sign-in and single sign-on across zones from 1.5 — reused, must not change; owner: epic-engineering-foundation.
- Touch point: seeded tenant, locations and users from 1.4 — used as test data; owner: epic-engineering-foundation.
- MFA (FR-041) is deferred as deviation DEV-4 and returns in the end-of-project refactor (ADR-023); this story builds no MFA step.
- Member OTP sign-in to the PWA (FR-050) belongs to epic-members-consent.
- Role editing, staff assignment and the per-endpoint permission check belong to 2.3.
- Audit entries for sign-in, failed sign-in and lockout are checked in 2.5.
- Support access for Platform Admins belongs to 2.6.
- Licence and capability checks belong to epic-licensing.

## References

- parent — docs/initiative-sms-gym-platform/tickets/epic-identity-rbac-audit/epic-identity-rbac-audit.md, Requirements R1, R2
- prd — docs/prd.md, §4.3 FR-040, FR-043, FR-046; §5.3 NFR-023, NFR-024; §5.4 NFR-035; §5.6 NFR-050, NFR-051; §6.2; §7.1, §7.2
- architecture — docs/architecture.md, §5.2 Multi-tenancy and row-level security; §7.2 session and auth; §8.2 Controls mapping
- architecture — docs/adr/ADR-023-no-keycloak-no-tls-for-now.md, Decision 1, 2, 4 and Consequences
- architecture — docs/adr/ADR-021-backend-hosted-session-no-gateway.md
- architecture — docs/adr/ADR-003-multi-tenancy-rls.md
- architecture — docs/adr/ADR-017-platform-console-host.md
- design — docs/ux-spec.md, §2.5 shell sitemap; §4.3 SCR-SH-01, SCR-SH-02; §4.1 Global state patterns; §5.3 Accessibility
- design — docs/design/DESIGN.md, Do's and Don'ts (location name in the top bar)
- glossary — docs/domain-glossary.md, Scope, Masked data
- standards — docs/bmad-build-prompt.md, Part D, Part E

## Notes

- Assumption: masking is checked against member records seeded as test data, since member registration arrives in epic-members-consent.
- Open question: the sources set no lockout threshold, lock duration or password policy for staff passwords (PRD §6.2 covers OTP only). Are they platform defaults or tenant config keys, and with which values?
- Open question: who unlocks a locked account or resets a forgotten password ("Trouble signing in" on SCR-SH-01) — the Owner, a timed unlock, or both?
- Open question: SCR-SH-01 names mobile or e-mail as the sign-in identifier and offers a passkey. Is the username the mobile or the e-mail, and is the passkey also deferred with MFA?
- Open question: how soon a removed location assignment or role takes effect for a user who is already signed in.
- Extra check: run the cross-tenant and cross-location tests with the in-process caches warm, and replay a session cookie after lockout and after logout, to show no cached tenant data leaks and no old session gets in.
- Test levels: unit, module, contract, end to end (sign-in, lockout, idle timeout), security negative tests per role, cross-tenant suite.
- Definition of Done: build prompt Part D (epic constraint C12).
