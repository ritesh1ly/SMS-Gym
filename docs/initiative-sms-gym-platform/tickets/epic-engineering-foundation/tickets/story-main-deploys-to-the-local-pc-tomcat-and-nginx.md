---
id: 6
type: story
title: "Main deploys to the local PC Tomcat and Nginx"
parent: epic-engineering-foundation
covers: [R4]
after: [5]
refined: true
hitl: false
risk: medium
---

# Main deploys to the local PC Tomcat and Nginx

## Description

Later epics integrate on main, so main must deploy to one place the product owner can open and check. For now that place is the product owner's Windows PC, not VMs (ADR-022, PO-DIR-03), with the backend owning sign-in and PostgreSQL 18 as the only supporting service (ADR-023, PO-DIR-04). A local PowerShell deploy builds `core.war` and the zone builds from main, runs the Flyway migrations against the local PostgreSQL 18, installs the WAR into the local Tomcat 11.0.27 and runs the Next.js zones as local Node processes behind the local Nginx 1.30.5 on plain HTTP at 127.0.0.1. It takes the Nginx and Tomcat templates and the sign-in path from story 5 and makes them a repeatable deploy with hardening, automatic rollback, and health, logs and metrics the product owner can see on the PC. There is no gateway tier: Nginx proxies straight to the backend (ADR-021).

## Requirements

1. **One run deploys main to the PC** (R4)
   **Given** a checkout of main on the PC, with the local PostgreSQL 18 running
   **When** the product owner runs the deploy script
   **Then** it builds `core.war` and each zone, runs the migrations, installs the WAR into the local Tomcat, starts the zones and applies the Nginx configuration
   **And** `http://127.0.0.1` serves the shell zone and the backend health through Nginx.

2. **A busy port stops the deploy before anything changes** (R4)
   **Given** another process holds the port the local Tomcat needs, or a port a zone or Nginx needs
   **When** the deploy script runs
   **Then** it stops before it replaces any file or stops any running service, names the port and the process holding it, and exits with a failure
   **And** the version that was running before still serves.

3. **Only verified artefacts are installed** (R4)
   **Given** the built `core.war` and zone builds
   **When** the deploy script installs them
   **Then** it first checks each artefact's cosign signature if story 3 signed it, or else its checksum recorded at build time
   **And** an artefact with a missing or wrong signature or checksum is not installed and the script exits with a failure.

4. **Migrations run before the application** (R4)
   **Given** main contains a new Flyway migration
   **When** the deploy script runs
   **Then** the migration runs against the local PostgreSQL 18 as a step before the new WAR is installed, with the `app_owner` role
   **And** if the migration fails, the new WAR is not installed, the previous version still serves and the script exits with a failure.

5. **The local Tomcat is hardened** (R4)
   **Given** the local Tomcat after a deploy
   **When** its applications, connectors and settings are checked
   **Then** `core.war` is the only application, the manager, host-manager, examples, docs and ROOT apps are absent, the AJP connector and the shutdown port are off, server information is hidden in responses and error pages, and requests run on the virtual-thread executor.

6. **Nginx runs the configuration from the templates** (R4)
   **Given** the Nginx configuration rendered from the story 5 templates by the deploy script
   **When** requests arrive at `http://127.0.0.1`
   **Then** Nginx routes paths to the zones and `/api` and `/auth` to the backend as in UX §2.1, checks zone pages with `auth_request` to `/auth/session`, strips any incoming `X-User-Context`, serves zone static assets from disk, relays SSE without buffering and adds the security headers, as in story 5.

7. **A bad Nginx configuration does not replace the working one** (R4)
   **Given** a change that makes the rendered Nginx configuration fail Nginx's own configuration test
   **When** the deploy script runs
   **Then** the old configuration stays in place and Nginx keeps serving with it
   **And** the script reports the test error and exits with a failure.

8. **Nothing is reachable from outside the PC** (R4)
   **Given** the deployed Nginx, zones and Tomcat
   **When** a connection to the Nginx port, a zone port or the Tomcat port arrives from any address other than 127.0.0.1, such as another machine on the network
   **Then** the connection is refused, because each listens only on 127.0.0.1.

9. **A deploy does not sign users out** (R4)
   **Given** a staff user signed in through `http://127.0.0.1`
   **When** a deploy installs a new WAR and restarts Tomcat
   **Then** the user's next request still has a valid session, because the session lives in PostgreSQL.

10. **A broken release is rolled back automatically** (R4)
    **Given** a deploy whose new WAR or zone fails its health check after start
    **When** the deploy script sees the failed health check
    **Then** it puts back the previous WAR, zone builds and Tomcat and Nginx configuration, restarts what it changed and checks health again
    **And** the previous version serves and the script exits with a failure that names the failed check.

11. **A rollback script restores the previous version** (R4)
    **Given** a successful deploy that replaced the WAR, the zone builds or the Tomcat or Nginx configuration
    **When** the product owner runs the rollback script
    **Then** the copies the deploy kept as a backup are put back and the previous version serves with health passing
    **And** the database schema is left as it is, which the previous version can run against (expand, migrate, contract).

12. **A second run with no changes leaves the PC unchanged** (R4)
    **Given** a deploy that has just finished
    **When** the deploy script runs again on the same commit
    **Then** it reports no changes, replaces no file and does not restart Tomcat, Nginx or any zone.

13. **Health and the deployed versions are visible through Nginx** (R4)
    **Given** a finished deploy
    **When** the product owner opens the backend health through `http://127.0.0.1`
    **Then** it shows the application as up, with the database check
    **And** the deployed version of the backend and of each zone is visible, so the product owner can tell which commit runs.

14. **Logs are in a known place, with the IDs and no personal data or passwords** (R4)
    **Given** a signed-in user opens `/desk` and the zone calls the API
    **When** the product owner looks in the log folder the deploy script reports
    **Then** the backend, zone, Tomcat access and Nginx access logs are there, and the backend and zone lines are JSON with the trace, tenant, location and correlation IDs
    **And** no log line contains a mobile number, a name, an OTP, a password or a secret, including the lines written during sign-in and failed sign-in.

15. **Metrics can be read on the PC** (R4)
    **Given** the deployed backend
    **When** the product owner opens its metrics endpoint on the PC
    **Then** RED metrics per endpoint, JVM, Tomcat thread, connection-pool, session-lookup latency and Modulith event publication backlog metrics are present.

16. **Sign-in works on the deployed stack** (R4)
    **Given** the seeded tenant from story 4
    **When** a seeded staff user signs in through `http://127.0.0.1` and opens `/dashboard` and then `/desk`
    **Then** no second sign-in is asked and the frame shows, as in story 5.

17. **No secret is in Git, an artefact or a template** (R4)
    **Given** the repository, the built artefacts and the Nginx and Tomcat templates
    **When** they are scanned and the deployed configuration is compared with them
    **Then** database and user-context signing secrets and seeded staff passwords appear in none of them, and the deploy reads them from a place on the PC outside the repository.

## Constraints

- ADR-022: the only deployment target is the product owner's Windows PC; deployment is by local PowerShell scripts; CI has no deploy job; supporting services run natively on the same PC.
- ADR-023: PostgreSQL 18 is the only supporting service; sessions in PostgreSQL; no shared cache; Nginx on plain HTTP bound to 127.0.0.1 only.
- Local stack per architecture §11 note and §11.1: Tomcat 11.0.27 at C:\Users\user\apache-tomcat-11.0.27, Nginx 1.30.5 at C:\Users\user\nginx-1.30.5, PostgreSQL 18, Node 24 LTS with Next.js standalone builds (technical research §1).
- Tomcat and Nginx standards per architecture §11.2 apply to the local install too, so it behaves like production will (ADR-022 Consequences).
- Migrations per architecture §11.3: Flyway is off at application start and runs as a pre-deploy step with the `app_owner` role; migrations are expand-only and work with the previous version.
- Routing and session per architecture §7.1–7.2, ADR-021 and ADR-023: Nginx routes straight to the backend, `auth_request` on `/auth/session`, incoming `X-User-Context` stripped.
- NFR-061: structured JSON logs with tenant, location and correlation IDs. NFR-062: RED metrics per endpoint. NFR-035: no PII or secrets in logs.
- Local runs prove function, not capacity; availability, DR and load NFRs stay open until production hosting is chosen (ADR-022 Consequences).

## Boundaries

- Production hosting is deferred (ADR-020, amended by ADR-022): VMs, the Indian provider, Ansible, Terraform, Vault on VMs, the DR site, rolling and canary deploys, and the central observability stack (Tempo, Loki, Grafana, alert rules) are out of this story.
- The end-of-project refactor (ADR-023) and any network or production use are out of this story.
- Touch point: CI from story 3 — the deploy uses its build and, when present, its signatures; it adds no deploy job and must not weaken its checks.
- Touch point: Nginx and Tomcat templates, zones and sign-in path from story 5 — the deploy installs them; their behaviour must not change.
- Touch point: seeded tenant and module migrations from story 4 — the deploy runs the migrations; tenant isolation must not change.
- Test, staging and prod environments, the WAF, Nginx rate limits, continuous profiling and load tests are out; they come with production hosting.
- The `edge.<domain>` host belongs to epic-devices-edge; the `admin.<domain>` host belongs to epic-licensing.
- Backups, PITR and the DR drill belong to the parked R6 hardening gate.

## References

- parent — docs/initiative-sms-gym-platform/tickets/epic-engineering-foundation/epic-engineering-foundation.md, Requirements R4; Notes (PO-DIR-03 and PO-DIR-04 decisions, parked R6)
- architecture — docs/adr/ADR-022-local-pc-deployment-for-now.md, Decision and Consequences
- architecture — docs/adr/ADR-023-no-keycloak-no-tls-for-now.md, Decision 1–3 and Consequences
- architecture — docs/adr/ADR-020-tomcat-nginx-vm-deployment.md, amendment note (deferred production design)
- architecture — docs/adr/ADR-021-backend-hosted-session-no-gateway.md, Decision 1 and Consequences (no gateway tier)
- architecture — docs/architecture.md, §7.1 (routing across zones), §7.2 (session and auth across zones), §9 (observability), §11 note and §11.1 (local environment), §11.2 (Tomcat and Nginx standards), §11.3 (artefacts and migrations)
- architecture — docs/research/technical-research.md, §1 (version pins)
- prd — docs/prd.md, §5.4 NFR-035, §5.7 NFR-061, NFR-062
- prd — docs/bmad-build-prompt.md, Part D (Definition of Done), Part E (supply chain, CIS benchmarks), Part F (observability)
- design — docs/ux-spec.md, §2.1 (zones and URL ownership)

## Notes

- Open question: how is PostgreSQL 18 started on the PC — does the deploy script check and start it, or does the product owner start it by hand?
- Open question: do Tomcat, Nginx and the zone Node processes run as Windows services that survive a reboot, or are they started by the deploy script and by hand?
- Open question: where do the secrets live on the PC, with no Vault — environment variables, a file outside the repository, or the Windows credential store?
- Open question: does the deploy build from the local checkout of main, or take the signed artefacts that story 3's CI builds from main, and where are those stored?
- Open question: how are the seeded staff passwords set on the PC so they are not in Git — set once by the product owner, or generated by the deploy and shown once?
- Assumption: the deploy keeps one previous version as its backup, so the rollback script goes back one version.
- Assumption: the metrics endpoint is read on the PC directly, not published through Nginx.
- Test levels: unit · module (@ApplicationModuleTest) · contract · e2e · load as applicable.
- Definition of Done: build prompt Part D (epic constraint C12).
