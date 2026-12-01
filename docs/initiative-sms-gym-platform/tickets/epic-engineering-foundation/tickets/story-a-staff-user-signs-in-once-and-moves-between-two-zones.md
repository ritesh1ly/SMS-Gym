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

Every front-end epic builds on this sign-in and cross-zone path, so it closes spike S-3. On the local stack, Nginx 1.30.5 serves plain HTTP on 127.0.0.1 only, routes paths to the zones and to the backend (`core.war` on the local Tomcat 11.0.27), and checks each zone page request with `auth_request`. There is no separate gateway and, for now, no separate identity provider or shared cache (ADR-021, ADR-023): the backend's `identity-access` module signs staff in with a password stored in PostgreSQL, keeps the session in PostgreSQL, handles CSRF and logout, and signs the user context that each zone validates server-side. The shell zone and one sample zone give single sign-on with one HttpOnly session cookie and an SSE stream. Here "zone" means a front-end Next.js app that owns path prefixes (UX §2.1). The staff user is from the seeded dev tenant of story 4; the versions are those settled by spike 1 (S-5).

## Requirements

1. **An anonymous visit starts the sign-in** (R3)
   **Given** a browser with no session
   **When** it opens `/desk`
   **Then** Nginx's `auth_request` to the backend session endpoint gets 401 and Nginx sends the browser to the sign-in page
   **And** the sign-in page asks for a username and a password.

2. **Sign-in creates one server-side session** (R3)
   **Given** a seeded staff user enters the right username and password
   **When** the backend accepts them
   **Then** the browser holds one session cookie that is HttpOnly and SameSite=Lax, and the session is stored in PostgreSQL
   **And** no token or password is in any cookie, browser storage or response body the browser can read.

3. **A wrong password does not sign anyone in** (R3)
   **Given** a seeded staff user
   **When** they enter a wrong password, or an unknown username is entered
   **Then** sign-in fails with the same message in both cases, which does not say whether the username exists
   **And** no session is created.

4. **Repeated failures lock the account** (R3)
   **Given** a seeded staff user
   **When** a wrong password is entered more times in a row than the lockout threshold allows
   **Then** the account is locked and the next sign-in fails even with the right password
   **And** the failure count is kept in PostgreSQL, so a Tomcat restart does not reset it.

5. **Passwords are stored only as hashes** (R3)
   **Given** seeded staff users and a run of the sign-in tests
   **When** the user table, the backend, Tomcat and Nginx logs and the responses are searched for the test passwords
   **Then** each password is stored only as an Argon2id hash
   **And** no plain-text password is found anywhere.

6. **One sign-in serves both zones** (R3)
   **Given** a signed-in staff user on `/dashboard` (shell zone)
   **When** they follow a link to `/desk` (sample zone), which is a hard navigation
   **Then** the desk page loads without a second sign-in
   **And** following a link back to `/dashboard` also needs no sign-in.

7. **The frame shows in under 1 second after a cross-zone navigation** (R3)
   **Given** a signed-in user whose browser has already loaded the shared fonts and styles
   **When** an automated browser test navigates from `/dashboard` to `/desk` through the local Nginx
   **Then** the app frame and skeleton are visible less than 1 s after the navigation starts
   **And** the shared fonts and styles come from the browser cache, not the network.

8. **Nginx serves zone static assets from disk** (R3)
   **Given** the deployed build of each zone
   **When** the browser requests a file under `/_z/<zone>/_next/static/`
   **Then** Nginx serves it from the build on disk without calling the zone process
   **And** the response carries a long-lived, immutable cache header.

9. **Each zone validates the session server-side** (R3)
   **Given** a page request that passed Nginx's `auth_request`
   **When** the zone renders the page
   **Then** it verifies the backend-signed user context against the backend's published keys and reads identity, tenant, current location and roles from it.

10. **A forged user context is rejected** (R3)
    **Given** a request from outside that carries its own `X-User-Context` header
    **When** it reaches Nginx
    **Then** Nginx strips the header and the zone sees only the one returned by the backend session endpoint
    **And** a zone given a user context with a bad signature, a wrong audience or an age over 60 s refuses to render and sends the user to sign-in.

11. **The API accepts only a valid session** (R3)
    **Given** a zone's server fetches `/api/v1/...` through Nginx with the signed-in user's session cookie
    **When** the backend handles the call
    **Then** it resolves the session to the user and returns only data of the user's tenant
    **And** a call with no session, or with an expired or unknown session cookie, is rejected with 401.

12. **State-changing requests need a CSRF token** (R3)
    **Given** a signed-in browser
    **When** it sends a POST, PUT, PATCH or DELETE without a valid `X-CSRF-Token` issued by the backend
    **Then** the backend rejects it with 403
    **And** the same request with a valid token succeeds.

13. **A live stream reaches the browser without buffering** (R3)
    **Given** a signed-in user on `/desk` subscribed to a sample stream under `/api/v1/streams/`
    **When** the backend emits one small event on that stream
    **Then** the browser receives it through Nginx at once, not when the stream closes or a buffer fills
    **And** a stream request without a session is rejected.

14. **Nginx sends each path to its owner** (R3)
    **Given** the local Nginx route configuration
    **When** requests arrive for `/`, `/login`, `/dashboard`, `/desk`, `/_z/<zone>/...`, `/api/...` and `/auth/...`
    **Then** shell paths go to the shell zone, `/desk` to the sample zone, `/_z/<zone>` to that zone's assets, and `/api` and `/auth` to the backend
    **And** an unknown path goes to the shell zone.

15. **Nginx answers only on 127.0.0.1** (R3)
    **Given** the local Nginx running
    **When** a connection to its port arrives from any address other than 127.0.0.1, such as the PC's network address or another device on the network
    **Then** the connection is refused.

16. **The backend runs as a WAR on a hardened Tomcat 11** (R3)
    **Given** the local Tomcat 11.0.27 running `core.war`
    **When** its deployed applications and connectors are checked
    **Then** the backend is the only application, the manager, host-manager, examples, docs and ROOT apps are absent, the AJP connector and the shutdown port are off, and server information is hidden
    **And** requests are served on the virtual-thread executor.

17. **The user lands on their role home** (R3)
    **Given** a seeded Owner and a seeded Receptionist
    **When** each signs in
    **Then** the Owner lands on `/dashboard` and the Receptionist on `/desk` (UX §2.2).

18. **Both zones show the same app frame** (R3)
    **Given** a signed-in user
    **When** they view `/dashboard` and then `/desk`
    **Then** both show the same top bar and left rail from the shared design-system package, built from DESIGN.md tokens
    **And** the current location name is visible in the top bar on both.

19. **Logout ends the session everywhere** (R3)
    **Given** a signed-in user
    **When** they log out from either zone
    **Then** the session is removed from PostgreSQL, the old cookie no longer works, and the next request to any zone sends them to sign-in.

20. **An idle session expires** (R3)
    **Given** a signed-in user idle longer than `session.staff.idleMinutes`
    **When** they make the next request
    **Then** they are sent to sign-in.

21. **A Tomcat restart does not sign users out** (R3)
    **Given** a signed-in user
    **When** the local Tomcat restarts
    **Then** the next request with the same cookie still has a valid session, because the session lives in PostgreSQL.

22. **Sign-in can be replaced without touching the rest** (R3)
    **Given** the backend's module tests
    **When** the password sign-in is swapped for a test sign-in provider through configuration
    **Then** criteria 2, 11, 12, 19 and 20 still pass with no change outside the sign-in provider.

23. **Tenant data is never cached by a zone** (R3)
    **Given** pages rendered for a user of tenant T1 and then a user of tenant T2
    **When** the CI isolation test compares them
    **Then** no T1 data appears for T2
    **And** a lint rule fails any use of Next.js server caching outside the allow-listed public folder.

24. **Cross-zone links are hard navigations** (R3)
    **Given** a client-side link from one zone to a path owned by another zone
    **When** lint runs in CI
    **Then** it fails.

25. **Security headers are present** (R3)
    **Given** any page served through Nginx
    **When** the response headers are checked
    **Then** they include the security headers set by Nginx and a strict content security policy with nonces set by the zone.

26. **The S-3 result is recorded** (R3)
    **Given** criteria 6, 7, 10, 12 and 13 have run
    **When** the story is done
    **Then** ADR-023 Notes record S-3 as passed with the measured navigation time, or as failed with the cause named for the product owner to decide.

## Constraints

- Versions per the spike 1 result in ADR-023 Notes (Boot 4.2, or the Boot 4.1 fallback); Spring Session JDBC; Next.js 16.4.x ≥ 16.4.5 with standalone output and the `/_z/<zone>` asset prefix (technical research §1).
- Local stack per architecture §11.1 and ADR-023: Tomcat 11.0.27 at C:\Users\user\apache-tomcat-11.0.27, Nginx 1.30.5 at C:\Users\user\nginx-1.30.5, and PostgreSQL 18 as the only supporting service.
- ADR-021: no separate gateway; the `identity-access` module holds sign-in and session; Nginx routes `/api` and `/auth` to the backend, uses `auth_request` on `/auth/session` for zone pages, strips incoming `X-User-Context`; proxy buffering is off for SSE paths (ADR-020).
- ADR-023: staff passwords hashed with Argon2id, lockout after repeated failures and a password policy; sign-in behind one replaceable interface; Nginx on plain HTTP bound to 127.0.0.1 only.
- ADR-023: no shared cache; any cache or rate limit is in-process, and authoritative counters such as lockouts live in PostgreSQL.
- Tomcat per architecture §11.2: one application per Tomcat, default apps removed, AJP and shutdown port off, virtual-thread executor.
- NFR-024: no tokens in browser storage.
- Session cookie: HttpOnly, SameSite=Lax, no Secure flag; CSRF tokens on state-changing requests; user context signed by the backend, lifetime 60 s, audience zones (ADR-021, ADR-023).
- UX §6: frame and skeleton visible < 1 s after a cross-zone hard navigation.
- ADR-018: tenant and user data fetched with no-store; no Next.js server caching of tenant data.
- `session.staff.idleMinutes`: default 30, tenant level, range 5–480 (PRD §6.2).

## Boundaries

- Touch point: seeded tenant and staff — from story 4; owner: this epic.
- Touch point: module boundaries — the web-session layer stays inside `identity-access`, and the story 4 ArchUnit rules must stay green (ADR-021 Consequences).
- Touch point: zones and Tomcat listening only on the PC's loopback address — story 6 enforces it on the deployed stack.
- Touch point: Nginx and Tomcat configuration templates — written here for the local stack; story 6 installs the same templates with the deploy script.
- Edge sync on `edge.<domain>`, integration bearer tokens, the WAF, Nginx rate limits and the `admin.<domain>` host are out; they come with epic-devices-edge, epic-licensing and production hosting.
- The full login screen (SCR-SH-01, "Trouble signing in"), the location picker, the lockout values, roles and permissions belong to epic-identity-rbac-audit.
- Member mobile OTP sign-in belongs to epic-members-consent.
- The end-of-project refactor (ADR-023) is out of this story; sign-in stays behind one replaceable interface for it.
- The Owner dashboard content (SCR-SH-03 tiles and cards) belongs to epic-reports-dashboard; this story shows only the frame and a placeholder.
- The navigation manifest's capability filter belongs to epic-licensing; the member PWA client and `/m` cookie belong to epic-member-pwa; the platform console host belongs to epic-licensing.
- Must not change: the module boundaries and tenant isolation proven in story 4.

## References

- parent — docs/initiative-sms-gym-platform/tickets/epic-engineering-foundation/epic-engineering-foundation.md, Requirements R3
- architecture — docs/adr/ADR-023-no-keycloak-no-tls-for-now.md, Decision 1–3 and Consequences
- architecture — docs/adr/ADR-021-backend-hosted-session-no-gateway.md, Decision 1 and Consequences (S-3)
- architecture — docs/adr/ADR-020-tomcat-nginx-vm-deployment.md, Decision 1, 3, 4
- architecture — docs/adr/ADR-022-local-pc-deployment-for-now.md, Decision
- architecture — docs/architecture.md, §7.1 (routing across zones), §7.3 (monorepo packages), §7.4 (data fetching and caching), §8.1 (trust boundaries), §11.1 (local environment), §11.2 (Tomcat and Nginx standards)
- architecture — docs/adr/ADR-005-nextjs-multi-zones.md
- architecture — docs/adr/ADR-018-no-shared-server-cache-tenant-data.md
- architecture — docs/implementation-readiness.md, §3 (S-3 and S-5 rows)
- architecture — docs/research/technical-research.md, §1, §1.4 (multi-zones)
- prd — docs/prd.md, §5.3 NFR-024, §6.2 (`session.staff.idleMinutes`)
- design — docs/ux-spec.md, §2.1 (zones and URL ownership), §2.2 (navigation model and app frame), SCR-SH-01, SCR-SH-03, §6 (performance budgets)
- design — docs/design/DESIGN.md

## Notes

- Open question: is `/login` here a minimal shell page that posts the username and password to the backend, with the full SCR-SH-01 screen built in identity story 2.2?
- Open question: the seeded tenant has two locations, so the UX navigation model sends staff to the location picker (SCR-SH-02) first. Is the picker in this story, or does each seeded staff user get one location?
- Open question: what does the left rail show before roles and capabilities exist — a fixed list, or only Dashboard and Desk?
- Open question: the sources set no lockout threshold or lock duration for staff passwords. What placeholder does this story use until identity story 2.2 settles them?
- Open question: ADR-021 drops the S-3 fallback of ADR-006 (Better Auth in an auth zone). If S-3 fails, what does the product owner fall back to?
- Assumption: the frame timing in criterion 7 is measured on the local stack or CI with production builds; it is re-measured on the deployed stack after story 6.
- Extra check: a security test replays a captured `X-User-Context` header after 60 s, sends one straight to a zone port that bypasses Nginx, and replays a session cookie after logout, and all three are refused.
- Test levels: unit · module (@ApplicationModuleTest) · contract · e2e · load as applicable.
- Definition of Done: build prompt Part D (epic constraint C12).
