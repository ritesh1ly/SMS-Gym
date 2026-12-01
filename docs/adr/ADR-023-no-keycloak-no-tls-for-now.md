# ADR-023: No Keycloak and no TLS for now – backend-owned login on localhost

| Item | Detail |
|---|---|
| Status | Accepted – product owner directions PO-DIR-04 (1 Dec 2026): "no Keycloak, or cert encryption for now, will do refactoring if required at the end" and "no valkey" |
| Date | 1 Dec 2026 |
| Amends | ADR-007 (Keycloak) and ADR-015 (Valkey) – **deferred**; ADR-021 (session layer stays in the backend, without OIDC); ADR-022 (local PC) |
| Trace | PRD FR-040, FR-041, FR-050, NFR-021, NFR-024; build prompt Part A (Keycloak, TLS), Part E |

## Context

The product owner wants no Keycloak and no TLS certificates for now, and plans to refactor at the end if needed. The platform still needs staff and member sign-in, permissions and sessions.

## Decision (for now – designed to be replaced)

1. **The backend owns sign-in**, in the `identity-access` module, behind one interface (`AuthenticationProvider` adapters). Keycloak OIDC can be plugged back in later without changing the other modules.
   - **Staff:** username + password stored in PostgreSQL. Passwords are hashed with Argon2id (BCrypt acceptable); there is a lockout after repeated failures and a password policy.
   - **Members:** mobile OTP through the `notification` OTP service (FR-050).
   - **Principal and tenant:** the tenant comes from the user record. Permissions and location scope are unchanged (identity-access).
2. **Sessions:** Spring Session **JDBC (PostgreSQL)** for now, so no Valkey is needed on Windows. The session cookie is HttpOnly and SameSite=Lax. It has no `Secure` flag and no `__Host-` prefix, because there is no TLS. CSRF tokens stay.
3. **Nginx serves plain HTTP on 127.0.0.1 only.** Nothing is reachable from the network, so passwords and cookies never cross a network in clear. HSTS and TLS settings are removed; the other security headers stay. `auth_request` to `/auth/session` and `X-User-Context` stripping stay.
4. **MFA (FR-041) is deferred.** It is a PRD "Must", recorded as deviation **DEV-4**, and returns with the refactor (Keycloak or built-in TOTP).
5. **Keycloak Organizations (spike S-2) are parked.**

## Consequences

- **This is not production-safe.** Before any network or production use, the end-of-project refactor must restore TLS (NFR-021), MFA (FR-041) and the identity provider decision (ADR-007). Readiness lists this as a go-live blocker.
- **Stories change:**
  - Story 1.1 (login spike), 1.5 (single sign-on) and 1.6 (local deploy, TLS criteria) are rewritten.
  - Story 2.1 (Keycloak scale spike) is parked.
  - Story 2.2 (MFA) is rewritten without MFA.
  - Epic 6's Keycloak member-OTP authenticator becomes backend member OTP login.
- **No Valkey at all** (product owner: "no valkey"). Sessions use PostgreSQL (Spring Session JDBC). Caches and rate limits are in-process (Caffeine, in-memory Bucket4j) on the single PC. Authoritative counters (OTP attempts, lockouts, holds) are in PostgreSQL. Bringing back a shared cache is part of the end refactor, needed before more than one backend instance runs.
- **Fewer local prerequisites:** only PostgreSQL 18 is needed on the PC for stories 1.1, 1.5 and 1.6.
- Build prompt Part A deviations: Keycloak (ADR-007) and TLS (NFR-021) are deferred.
