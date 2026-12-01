# ADR-006: BFF on Spring Cloud Gateway instead of Auth.js

| Item | Detail |
|---|---|
| Status | Superseded by ADR-021 (1 Dec 2026: no separate gateway – the backend hosts login and sessions). Earlier: amended by ADR-020: gateway is Spring Cloud Gateway **Server MVC** as a WAR on Tomcat 11, and Nginx does zone routing with `auth_request` |
| Date | 30 Nov 2026 |
| Deciders | Architect (draft) · to be confirmed by tech lead and product owner |
| Trace | Build prompt Part A; research H-3; NFR-024 |

## Context
The build prompt asks for a BFF using Auth.js/OIDC with an httpOnly session cookie on the shared domain and server-side validation in every zone. Research (30 Nov 2026) found that **Auth.js / next-auth v5 never reached GA**, and the project is now maintenance-only under Better Auth (acquired by Vercel). Running an auth library inside each of 11 zones also multiplies configuration and attack surface.

## Decision
- One **web gateway** built on **Spring Cloud Gateway** (Spring Security OAuth2 client, Spring Session in Valkey) acts as the BFF and edge router:
  - OIDC authorisation-code flow + PKCE with Keycloak; tokens stay server-side.
  - A single `__Host-sid` cookie (HttpOnly, Secure, SameSite=Lax) on the shared domain.
  - `TokenRelay` to the API; CSRF tokens; rate limiting; security headers.
- Zones validate the session server-side by verifying a short-lived, gateway-signed `X-User-Context` header (stripped from external requests; zones reachable only from the gateway).

## Alternatives considered
- **Auth.js (next-auth v5 beta) in each zone:** not GA; maintenance mode; duplicated per zone. Rejected.
- **Better Auth in a dedicated Next.js auth zone:** viable, but its Keycloak OIDC fit (refresh, back-channel logout, organisation claims) is unverified and ownership has changed. Kept as plan B after a spike.
- **Direct tokens in the browser (SPA style):** violates the build prompt (no tokens in localStorage) and widens XSS impact.

## Consequences
- One place for auth, routing and headers; zones stay thin.
- **SPIKE S-5:** confirm the Spring Cloud Gateway release that supports Spring Boot 4.2. Fallback: Gateway on Boot 4.1 (supported to Jul 2027) as a separate deployable.
- **SPIKE S-3:** end-to-end prototype (gateway + 2 zones + Keycloak + SSE) in EPIC-00.
- The build-prompt deviation must be acknowledged by the product owner (readiness item).
