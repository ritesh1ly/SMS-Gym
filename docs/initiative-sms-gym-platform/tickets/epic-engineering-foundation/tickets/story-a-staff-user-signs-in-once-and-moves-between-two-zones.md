---
id: 5
type: story
title: "A staff user signs in once and moves between two zones"
parent: epic-engineering-foundation
covers: [R3]
after: [1, 4]
refined: true
hitl: false
risk: high
---

# A staff user signs in once and moves between two zones

## Description

Every front-end epic builds on this sign-in and cross-zone path, so it closes spike S-3. On the local stack, Nginx 1.30.5 routes paths to the zones and to the backend (`core.war` on the local Tomcat 11.0.27) and checks each zone page request with `auth_request`. There is no separate gateway: the backend's `identity-access` module handles OIDC login with a locally installed Keycloak, the session in Valkey, CSRF and logout, and signs the user context that each zone validates server-side (ADR-020, ADR-021). The shell zone and one sample zone give single sign-on with one httpOnly session cookie and an SSE stream. Here "zone" means a front-end Next.js app that owns path prefixes (UX §2.1). The staff user is from the seeded dev tenant of story 4; the versions are those settled by spike 1 (S-5).

## Requirements

1. **An anonymous visit starts the login** (R3)
   **Given** a browser with no session
   **When** it opens `/desk`
   **Then** Nginx's `auth_request` to the backend session endpoint gets 401 and Nginx sends the browser to `/auth/login`
   **And** the backend redirects to Keycloak with an authorisation-code request that carries PKCE, state and nonce.

2. **Login creates one server-side session** (R3)
   **Given** a seeded staff user signs in at Keycloak
   **When** the browser returns to the backend
   **Then** the browser holds one `__Host-sid` cookie that is HttpOnly, Secure and SameSite=Lax, and the session is stored in Valkey
   **And** no access, refresh or ID token is in any cookie, browser storage or response body the browser can read.

3. **One login serves both zones** (R3)
   **Given** a signed-in staff user on `/dashboard` (shell zone)
   **When** they follow a link to `/desk` (sample zone), which is a hard navigation
   **Then** the desk page loads without a second login
   **And** following a link back to `/dashboard` also needs no login.

4. **The frame shows in under 1 second after a cross-zone navigation** (R3)
   **Given** a signed-in user whose browser has already loaded the shared fonts and styles
   **When** an automated browser test navigates from `/dashboard` to `/desk` through the local Nginx
   **Then** the app frame and skeleton are visible less than 1 s after the navigation starts
   **And** the shared fonts and styles come from the browser cache, not the network.

5. **Nginx serves zone static assets from disk** (R3)
   **Given** the deployed build of each zone
   **When** the browser requests a file under `/_z/<zone>/_next/static/`
   **Then** Nginx serves it from the build on disk without calling the zone process
   **And** the response carries a long-lived, immutable cache header.

6. **Each zone validates the session server-side** (R3)
   **Given** a page request that passed Nginx's `auth_request`
   **When** the zone renders the page
   **Then** it verifies the backend-signed user context against the backend's published keys and reads identity, tenant, current location and roles from it.

7. **A forged user context is rejected** (R3)
   **Given** a request from outside that carries its own `X-User-Context` header
   **When** it reaches Nginx
   **Then** Nginx strips the header and the zone sees only the one returned by the backend session endpoint
   **And** a zone given a user context with a bad signature, a wrong audience or an age over 60 s refuses to render and sends the user to login.

8. **The API accepts only a valid session** (R3)
   **Given** a zone's server fetches `/api/v1/...` through Nginx with the signed-in user's session cookie
   **When** the backend handles the call
   **Then** it resolves the session to the user and returns only data of the user's tenant
   **And** a call with no session, or with an expired or unknown session cookie, is rejected with 401.

9. **State-changing requests need a CSRF token** (R3)
   **Given** a signed-in browser
   **When** it sends a POST, PUT, PATCH or DELETE without a valid `X-CSRF-Token` issued by the backend
   **Then** the backend rejects it with 403
   **And** the same request with a valid token succeeds.

10. **A live stream reaches the browser without buffering** (R3)
    **Given** a signed-in user on `/desk` subscribed to a sample stream under `/api/v1/streams/`
    **When** the backend emits one small event on that stream
    **Then** the browser receives it through Nginx at once, not when the stream closes or a buffer fills
    **And** a stream request without a session is rejected.

11. **Nginx sends each path to its owner** (R3)
    **Given** the local Nginx route configuration
    **When** requests arrive for `/`, `/login`, `/dashboard`, `/desk`, `/_z/<zone>/...`, `/api/...` and `/auth/...`
    **Then** shell paths go to the shell zone, `/desk` to the sample zone, `/_z/<zone>` to that zone's assets, and `/api` and `/auth` to the backend
    **And** an unknown path goes to the shell zone.

12. **The backend runs as a WAR on a hardened Tomcat 11** (R3)
    **Given** the local Tomcat 11.0.27 running `core.war`
    **When** its deployed applications and connectors are checked
    **Then** the backend is the only application, the manager, host-manager, examples, docs and ROOT apps are absent, the AJP connector and the shutdown port are off, and server information is hidden
    **And** requests are served on the virtual-thread executor.

13. **The user lands on their role home** (R3)
    **Given** a seeded Owner and a seeded Receptionist
    **When** each signs in
    **Then** the Owner lands on `/dashboard` and the Receptionist on `/desk` (UX §2.2).

14. **Both zones show the same app frame** (R3)
    **Given** a signed-in user
    **When** they view `/dashboard` and then `/desk`
    **Then** both show the same top bar and left rail from the shared design-system package, built from DESIGN.md tokens
    **And** the current location name is visible in the top bar on both.

15. **The access token is short-lived and refresh rotates** (R3)
    **Given** a signed-in user whose Keycloak access token in the server-side session has expired
    **When** the zone calls the API
    **Then** the backend refreshes the token without a login prompt, the access token lifetime is 5 minutes or less, and a used refresh token cannot be used again.

16. **Logout ends the session everywhere** (R3)
    **Given** a signed-in user
    **When** they log out from either zone, or the session is ended in Keycloak
    **Then** the backend session is gone and the next request to any zone redirects to login.

17. **An idle session expires** (R3)
    **Given** a signed-in user idle longer than `session.staff.idleMinutes`
    **When** they make the next request
    **Then** they are sent to login.

18. **A backend restart does not log users out** (R3)
    **Given** a signed-in user and two backend instances, each on its own Tomcat behind the Nginx upstream
    **When** the instance that created the session restarts
    **Then** the next request still has a valid session, because sessions live in Valkey.

19. **Tenant data is never cached by a zone** (R3)
    **Given** pages rendered for a user of tenant T1 and then a user of tenant T2
    **When** the CI isolation test compares them
    **Then** no T1 data appears for T2
    **And** a lint rule fails any use of Next.js server caching outside the allow-listed public folder.

20. **Cross-zone links are hard navigations** (R3)
    **Given** a client-side link from one zone to a path owned by another zone
    **When** lint runs in CI
    **Then** it fails.

21. **Security headers are present** (R3)
    **Given** any page served through Nginx
    **When** the response headers are checked
    **Then** they include HSTS and the other security headers set by Nginx, and a strict content security policy with nonces set by the zone.

22. **The S-3 result is recorded** (R3)
    **Given** criteria 3, 4, 7, 9 and 10 have run
    **When** the story is done
    **Then** ADR-021 Notes record S-3 as passed with the measured navigation time, or as failed with the cause named for the product owner to decide.

## Constraints

- Versions per the spike 1 result in ADR-021 Notes (Boot 4.2, or the Boot 4.1 fallback); Keycloak 26.8.x; Next.js 16.4.x ≥ 16.4.5 with standalone output and the `/_z/<zone>` asset prefix; Valkey 9.x (technical research §1).
- Local stack per architecture §11.1: Tomcat 11.0.27 at C:\Users\user\apache-tomcat-11.0.27, Nginx 1.30.5 at C:\Users\user\nginx-1.30.5; Keycloak and Valkey installed natively.
- ADR-021: no separate gateway; the `identity-access` module holds login and session; Nginx routes `/api` and `/auth` to the backend, uses `auth_request` on `/auth/session` for zone pages, strips incoming `X-User-Context`; proxy buffering is off for SSE paths (ADR-020).
- Tomcat per architecture §11.2: one application per Tomcat, default apps removed, AJP and shutdown port off, virtual-thread executor.
- NFR-024: no tokens in browser storage; access token ≤ 5 min; refresh rotation.
- Session cookie `__Host-sid`: HttpOnly, Secure, SameSite=Lax; user context signed by the backend, lifetime 60 s, audience zones (ADR-021).
- UX §6: frame and skeleton visible < 1 s after a cross-zone hard navigation.
- ADR-018: tenant and user data fetched with no-store; no Next.js server caching of tenant data.
- `session.staff.idleMinutes`: default 30, tenant level, range 5–480 (PRD §6.2).

## Boundaries

- Touch point: seeded tenant and staff — from story 4; owner: this epic.
- Touch point: module boundaries — the web-session layer stays inside `identity-access`, and the story 4 ArchUnit rules must stay green (ADR-021 Consequences).
- Touch point: network isolation of zones and Tomcat — story 6 enforces with VLAN firewall rules that zones and the backend are reachable only from Nginx on the dev VMs.
- Touch point: Nginx and Tomcat configuration templates — written here for the local stack; story 6 deploys the same templates to the dev VMs with Ansible.
- Edge-sync mTLS on `edge.<domain>`, integration bearer tokens, the WAF, rate limits and the `admin.<domain>` host are out; they come with story 6, epic-devices-edge and epic-licensing.
- MFA, roles, permissions and the full login screen (SCR-SH-01 MFA step, "Trouble signing in") belong to epic-identity-rbac-audit.
- The Owner dashboard content (SCR-SH-03 tiles and cards) belongs to epic-reports-dashboard; this story shows only the frame and a placeholder.
- The navigation manifest's capability filter belongs to epic-licensing; the member PWA client and `/m` cookie belong to epic-member-pwa; the platform console host belongs to epic-licensing.
- Must not change: the module boundaries and tenant isolation proven in story 4.

## References

- parent — docs/initiative-sms-gym-platform/tickets/epic-engineering-foundation/epic-engineering-foundation.md, Requirements R3
- architecture — docs/adr/ADR-021-backend-hosted-session-no-gateway.md, Decision 1–5 and Consequences (S-3)
- architecture — docs/adr/ADR-020-tomcat-nginx-vm-deployment.md, Decision 1, 3, 4
- architecture — docs/architecture.md, §7.1 (routing across zones), §7.3 (monorepo packages), §7.4 (data fetching and caching), §8.1 (trust boundaries), §11.1 (local environment), §11.2 (Tomcat and Nginx standards)
- architecture — docs/adr/ADR-005-nextjs-multi-zones.md
- architecture — docs/adr/ADR-015-valkey.md
- architecture — docs/adr/ADR-018-no-shared-server-cache-tenant-data.md
- architecture — docs/implementation-readiness.md, §3 (S-3 and S-5 rows), §5 (DEV-1)
- architecture — docs/research/technical-research.md, §1, §1.4 (multi-zones), §1.5 (Keycloak)
- prd — docs/prd.md, §5.3 NFR-024, §6.2 (`session.staff.idleMinutes`)
- design — docs/ux-spec.md, §2.1 (zones and URL ownership), §2.2 (navigation model and app frame), SCR-SH-01, SCR-SH-03, §6 (performance budgets)
- design — docs/design/DESIGN.md

## Notes

- Open question: is `/login` (SCR-SH-01) a shell page that starts the OIDC flow, or is the Keycloak login page themed to DESIGN.md?
- Open question: the seeded tenant has two locations, so the UX navigation model sends staff to the location picker (SCR-SH-02) first. Is the picker in this story, or does each seeded staff user get one location?
- Open question: what does the left rail show before roles and capabilities exist — a fixed list, or only Dashboard and Desk?
- Open question: Valkey has no official Windows build. How does it run on this Windows machine with native installs only — under WSL, or as a shared Valkey on the dev VMs?
- Open question: ADR-021 drops the S-3 fallback of ADR-006 (Better Auth in an auth zone). If S-3 fails, what does the product owner fall back to?
- Assumption: the local Nginx serves HTTPS with a locally trusted certificate, because the `__Host-sid` cookie needs Secure.
- Assumption: the frame timing in criterion 4 is measured on the local stack or CI with production builds; it is re-measured on the dev VMs after story 6.
- Extra check: a security test replays a captured `X-User-Context` header after 60 s, and sends one straight to a zone port that bypasses Nginx, and both are refused.
- Test levels: unit · module (@ApplicationModuleTest) · contract · e2e · load as applicable.
- Definition of Done: build prompt Part D (epic constraint C12).
