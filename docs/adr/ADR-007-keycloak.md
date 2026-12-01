# ADR-007: Keycloak realms, organisations and member OTP login

| Item | Detail |
|---|---|
| Status | Deferred by ADR-023 (1 Dec 2026, PO-DIR-04: no Keycloak for now) – revisit in the end refactor |
| Date | 30 Nov 2026 |
| Deciders | Architect (draft) · to be confirmed by tech lead and product owner |
| Trace | Build prompt Part A; FR-040–041, FR-050; research §1.5 |

## Context
Staff of 1,000+ tenants, millions of members, vendor staff. MFA for some roles, passkeys optional, and members sign in with mobile OTP.

## Decision
- Keycloak 26.8.x. Realm `platform` holds vendor staff (Platform Admin/Sales; mandatory MFA). Realm `tenants` holds tenant staff and members, with **one Keycloak Organization per tenant** (organisation ID in a token claim = `tenant_id`). Permissions are **not** stored in Keycloak; it provides identity and coarse roles only. Fine-grained permissions and location scope live in `identity-access` (they change often and are per tenant).
- **Member login:** custom Keycloak authenticator (SPI) "mobile OTP" that calls the platform `notification` OTP API (WhatsApp → SMS). The same OTP rules and limits apply (§6.7).
- Use Fine-Grained Admin Permissions **v2** and Token Exchange **v2** from day one (v1 removed in Keycloak 27).
- Budget a quarterly upgrade (only the latest minor is supported).

## Alternatives considered
- **Realm per tenant:** strong isolation, but 1,000+ realms degrade Keycloak admin and start-up performance.
- **Own identity service:** more control, but security-critical code to build and maintain.

## Consequences
- **SPIKE S-2:** load-test Organizations with 1,000 orgs / 100k users and the custom OTP authenticator; confirm token claims for the organisation.
- The member login UX must be themed per tenant (Keycloak login theme reads tenant branding).
