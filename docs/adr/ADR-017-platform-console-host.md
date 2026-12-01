# ADR-017: Platform console as a separate zone and host

| Item | Detail |
|---|---|
| Status | Accepted – product owner, 1 Dec 2026 ("I approve PRD v0.1, UX v0.1 and DEV-1 to DEV-3") |
| Date | 30 Nov 2026 |
| Deciders | Architect (draft) · to be confirmed by tech lead and product owner |
| Trace | PO-DIR-01; UX §2.1 (UXQ-5); FR-001–019, FR-049 |

## Context
Vendor staff manage tenants, licences and support access. A vendor session must never mix with tenant sessions, and vendor staff must not see member PII by default.

## Decision
- `platform-console` is an 11th Next.js app served on `admin.<domain>`, with its own gateway route, Keycloak realm `platform`, cookie and WAF IP allow-listing (office/VPN).
- It calls only `licensing`, `tenant-config` (tenant creation), usage and support-access APIs, under platform permissions.
- Support access to tenant data uses time-boxed, Owner-approved impersonation tokens, fully audited (FR-049).

## Consequences
- Separate deployment and monitoring.
- The `platform` permissions are never assignable to tenant roles.
