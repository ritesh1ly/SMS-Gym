# ADR-021: No separate gateway – the backend hosts login and sessions behind Nginx

| Item | Detail |
|---|---|
| Status | Accepted – product owner direction (1 Dec 2026): "no gateway, Nginx frontend will call backend directly using reverse proxy" |
| Date | 1 Dec 2026 |
| Deciders | Product owner (direction); Architect (design) |
| Supersedes | ADR-006 (Spring Cloud Gateway BFF) |
| Amends | ADR-020 (removes the gateway VM tier and `gateway.war`) |
| Trace | Build prompt Part A (BFF pattern: session in httpOnly cookie, no tokens in localStorage, server-side session check in every zone); NFR-024; architecture §7.2 |

## Context

ADR-006 put a Spring Cloud Gateway in front of the backend as the backend-for-frontend (BFF), and ADR-020 moved it to Tomcat. The product owner now wants **no gateway**: Nginx reverse-proxies the frontend straight to the backend.

The build prompt's security goals still apply:
- an httpOnly session cookie on the shared domain;
- no tokens in browser storage;
- every zone checks the session server-side.

## Decision

1. **Nginx routes directly to the backend.**
   - `/api/**`, `/auth/**` and `/edge/**` go to `core.war` on Tomcat 11.
   - Zone path prefixes go to the Next.js zones.
   - `/_z/<zone>/_next/static/**` is served from disk.
2. **The backend is its own BFF.** The `identity-access` module adds a web-session layer:
   - Spring Security OAuth2 **login** (authorisation code + PKCE) with Keycloak.
   - **Spring Session in Valkey.**
   - A `__Host-sid` cookie (HttpOnly, Secure, SameSite=Lax).
   - CSRF double-submit token.
   - Idle timeout `session.staff.idleMinutes`.
   - RP-initiated and back-channel logout.
   - Keycloak tokens stay in the server-side session and never reach the browser.
3. **Browser API calls are authenticated by the session cookie.** The backend resolves the session to the principal (tenant, location, roles). Method security, the capability gate and RLS are unchanged.
4. **Zone page requests:**
   - Nginx sends an `auth_request` to the backend endpoint `/auth/session`.
   - The endpoint returns `204` with a signed `X-User-Context` (JWS, 60 s, audience = zones), or `401`, in which case Nginx redirects to `/auth/login`.
   - Nginx strips any incoming `X-User-Context` and forwards only the one from `auth_request`.
5. **Zone server-side fetches** go to the backend through the internal Nginx address with the session cookie (or the internal backend address on the app VLAN).
6. **Machine clients are unchanged.** Edge gateways use mTLS on `edge.<domain>`. Integrations (Phase 1.5+) use OAuth client-credentials bearer tokens on `/api/**`.
7. **Platform console:** `admin.<domain>` uses its own cookie (`__Host-psid`) and the `platform` realm client, still through Nginx to the same backend, under platform permissions only (ADR-017).

## Alternatives considered

- **Keep a separate gateway (ADR-006/ADR-020):** isolates auth, but rejected by the product owner.
- **Tokens in the browser (SPA + PKCE, bearer calls):** violates the build prompt ("no tokens in localStorage") and widens the impact of any XSS. Rejected.
- **Next.js zones handle login (Auth.js / Better Auth):** puts auth in 11 apps; Auth.js v5 is not GA (research H-3). Rejected.

## Consequences

- One fewer service, WAR and VM tier (−2 VMs, ≈ −₹16,000/month); simpler deploys.
- The backend now carries web-session concerns. They stay inside `identity-access`, and ArchUnit keeps other modules away from session internals.
- Every browser request reaches Tomcat with a cookie. Session lookups hit Valkey: watch the latency, and cache the principal per request.
- Spike S-5 becomes "the backend handles OIDC login and sessions as a WAR on Tomcat 11 behind Nginx".
- Spike S-3 becomes "Nginx + backend + 2 zones single sign-on".
- Foundation stories 1.1, 1.3, 1.5 and 1.6 are rewritten.
- The build prompt deviation DEV-1 now reads: backend-hosted session instead of Auth.js. It still meets the Part A security goals.
