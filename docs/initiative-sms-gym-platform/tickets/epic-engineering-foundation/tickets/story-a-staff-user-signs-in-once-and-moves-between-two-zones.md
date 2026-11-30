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

Every front-end epic builds on this sign-in and cross-zone path, so it closes spike S-3. The gateway (BFF), a Keycloak realm, the shell zone and one sample zone give single sign-on with one httpOnly session cookie, a gateway-signed user context that each zone validates server-side, CSRF protection and a relayed SSE stream. Here "zone" means a front-end Next.js app that owns path prefixes (UX §2.1). The staff user is from the seeded dev tenant of story 4; the gateway uses the version settled by spike S-5.

## Requirements

1. **An anonymous visit starts the login** (R3)
   **Given** a browser with no session
   **When** it opens `/desk`
   **Then** the gateway redirects to Keycloak with an authorisation-code request that carries PKCE, state and nonce.

2. **Login creates one server-side session** (R3)
   **Given** a seeded staff user signs in at Keycloak
   **When** the browser returns to the gateway
   **Then** the browser holds one `__Host-sid` cookie that is HttpOnly, Secure and SameSite=Lax
   **And** no access, refresh or ID token is in any cookie, browser storage or response body the browser can read.

3. **One login serves both zones** (R3)
   **Given** a signed-in staff user on `/dashboard` (shell zone)
   **When** they follow a link to `/desk` (sample zone), which is a hard navigation
   **Then** the desk page loads without a second login
   **And** following a link back to `/dashboard` also needs no login.

4. **The frame shows in under 1 second after a cross-zone navigation** (R3)
   **Given** a signed-in user whose browser has already loaded the shared fonts and styles
   **When** an automated browser test navigates from `/dashboard` to `/desk`
   **Then** the app frame and skeleton are visible less than 1 s after the navigation starts
   **And** the shared fonts and styles come from the browser cache, not the network.

5. **Each zone validates the session server-side** (R3)
   **Given** a request forwarded by the gateway
   **When** the zone renders the page
   **Then** it verifies the gateway-signed user context against the gateway's published keys and reads identity, tenant, current location and roles from it.

6. **A forged user context is rejected** (R3)
   **Given** a request from outside that carries its own `X-User-Context` header
   **When** it reaches the gateway
   **Then** the gateway strips the header and the zone sees only the gateway's own
   **And** a zone given a user context with a bad signature, a wrong audience or an age over 60 s refuses to render and sends the user to login.

7. **The API receives the user's token through the gateway** (R3)
   **Given** a zone's server fetches `/api/v1/...` for the signed-in user
   **When** the gateway relays the call
   **Then** the modulith receives a Keycloak access token as a bearer token and returns only data of the user's tenant
   **And** a call to the modulith without a valid Keycloak token is rejected with 401.

8. **State-changing requests need a CSRF token** (R3)
   **Given** a signed-in browser
   **When** it sends a POST, PUT, PATCH or DELETE without a valid `X-CSRF-Token` issued by the gateway
   **Then** the gateway rejects it with 403
   **And** the same request with a valid token succeeds.

9. **A live stream reaches the browser** (R3)
   **Given** a signed-in user on `/desk` subscribed to a sample stream under `/api/v1/streams/`
   **When** the modulith emits an event on that stream
   **Then** the browser receives it through the gateway
   **And** a stream request without a session is rejected.

10. **Paths go to their owner** (R3)
    **Given** the gateway route table
    **When** requests arrive for `/`, `/login`, `/dashboard`, `/desk`, `/_z/<zone>/...`, `/api/...` and `/auth/...`
    **Then** shell paths go to the shell zone, `/desk` to the sample zone, `/_z/<zone>` to that zone's assets, `/api` to the modulith and `/auth` to the gateway
    **And** an unknown path goes to the shell zone.

11. **The user lands on their role home** (R3)
    **Given** a seeded Owner and a seeded Receptionist
    **When** each signs in
    **Then** the Owner lands on `/dashboard` and the Receptionist on `/desk` (UX §2.2).

12. **Both zones show the same app frame** (R3)
    **Given** a signed-in user
    **When** they view `/dashboard` and then `/desk`
    **Then** both show the same top bar and left rail from the shared design-system package, built from DESIGN.md tokens
    **And** the current location name is visible in the top bar on both.

13. **The access token is short-lived and refresh rotates** (R3)
    **Given** a signed-in user whose access token has expired
    **When** the zone calls the API
    **Then** the gateway refreshes the token without a login prompt, the access token lifetime is 5 minutes or less, and a used refresh token cannot be used again.

14. **Logout ends the session everywhere** (R3)
    **Given** a signed-in user
    **When** they log out from either zone, or the session is ended in Keycloak
    **Then** the gateway session is gone and the next request to any zone redirects to login.

15. **An idle session expires** (R3)
    **Given** a signed-in user idle longer than `session.staff.idleMinutes`
    **When** they make the next request
    **Then** they are sent to login.

16. **A gateway restart does not log users out** (R3)
    **Given** a signed-in user and two gateway instances
    **When** the instance that created the session restarts
    **Then** the next request still has a valid session, because sessions live in Valkey.

17. **Tenant data is never cached by a zone** (R3)
    **Given** pages rendered for a user of tenant T1 and then a user of tenant T2
    **When** the CI isolation test compares them
    **Then** no T1 data appears for T2
    **And** a lint rule fails any use of Next.js server caching outside the allow-listed public folder.

18. **Cross-zone links are hard navigations** (R3)
    **Given** a client-side link from one zone to a path owned by another zone
    **When** lint runs in CI
    **Then** it fails.

19. **Security headers are present** (R3)
    **Given** any page served through the gateway
    **When** the response headers are checked
    **Then** they include a strict content security policy with nonces and HSTS.

20. **The S-3 result is recorded** (R3)
    **Given** criteria 3, 4, 6, 8 and 9 have run
    **When** the story is done
    **Then** ADR-006 Notes record S-3 as passed with the measured navigation time, or as failed with the fallback (Better Auth in a dedicated auth zone) named for the product owner to decide.

## Constraints

- Versions: Spring Cloud Gateway per the spike S-5 result in ADR-006 Notes (Boot 4.2, or the Boot 4.1 fallback); Keycloak 26.8.x; Next.js 16.4.x ≥ 16.4.5; Valkey 9.x (technical research §1).
- NFR-024: no tokens in browser storage; access token ≤ 5 min; refresh rotation.
- Session cookie `__Host-sid`: HttpOnly, Secure, SameSite=Lax; user context signed by the gateway, lifetime 60 s, audience zones (architecture §7.2).
- UX §6: frame and skeleton visible < 1 s after a cross-zone hard navigation.
- ADR-018: tenant and user data fetched with no-store; no Next.js server caching of tenant data.
- `session.staff.idleMinutes`: default 30, tenant level, range 5–480 (PRD §6.2).

## Boundaries

- Touch point: seeded tenant and staff — from story 4; owner: this epic.
- Touch point: network isolation of zones — story 6 enforces that zones are reachable only from the gateway in dev.
- MFA, roles, permissions and the full login screen (SCR-SH-01 MFA step, "Trouble signing in") belong to epic-identity-rbac-audit.
- The Owner dashboard content (SCR-SH-03 tiles and cards) belongs to epic-reports-dashboard; this story shows only the frame and a placeholder.
- The navigation manifest's capability filter belongs to epic-licensing; the member PWA client and `/m` cookie belong to epic-member-pwa; the platform console host belongs to epic-licensing.
- Must not change: the module boundaries and tenant isolation proven in story 4.

## References

- parent — docs/initiative-sms-gym-platform/tickets/epic-engineering-foundation/epic-engineering-foundation.md, Requirements R3
- architecture — docs/architecture.md, §7.1 (routing across zones), §7.2 (BFF, session and auth), §7.3 (monorepo packages), §7.4 (data fetching and caching), §8.1 (trust boundaries)
- architecture — docs/adr/ADR-005-nextjs-multi-zones.md
- architecture — docs/adr/ADR-006-bff-auth.md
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
- Assumption: the frame timing in criterion 4 is measured on a local or CI stack with production builds; it is re-measured in dev after story 6.
- Extra check: a security test replays a captured `X-User-Context` header after 60 s and from a request that bypasses the gateway, and both are refused.
- Test levels: unit · module (@ApplicationModuleTest) · contract · e2e · load as applicable.
- Definition of Done: build prompt Part D (epic constraint C12).
