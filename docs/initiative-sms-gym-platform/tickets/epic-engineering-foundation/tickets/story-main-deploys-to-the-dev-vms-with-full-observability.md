---
id: 6
type: story
title: "Main deploys to the dev VMs with full observability"
parent: epic-engineering-foundation
covers: [R4]
after: [2, 5]
refined: true
hitl: true
risk: medium
---

# Main deploys to the dev VMs with full observability

## Description

Later epics integrate on trunk in a shared dev environment, so every merge must reach it and be observable from the first day. Ansible installs the dev VMs natively at the Indian provider chosen by spike 2 (S-4) — Nginx, Tomcat, the Node zones, PostgreSQL, Valkey, Keycloak, Vault and the observability stack — and every merge to main deploys the signed `core.war` and zone builds with traces, metrics, logs and dashboards (ADR-020). There is no gateway tier: Nginx proxies straight to the backend (ADR-021). A person — the product owner or the provider account owner — provides the provider account, VM access and deploy credentials before the first run.

## Requirements

1. **A person provides the provider access** (R4)
   **Given** the provider and sites recorded in ADR-020 Notes by spike 2
   **When** the account owner provides the dev VMs, their access and the deploy credentials to the CI secret store and the deploy runner
   **Then** the pipeline can run the dev playbooks with no credentials in Git.

2. **Ansible installs dev natively** (R4)
   **Given** the dev inventory and the Ansible roles
   **When** the playbooks run
   **Then** the dev VMs have Nginx, Tomcat 11 for the modulith, the Node zones under systemd, PostgreSQL 18 (or 17 per spike 2), Valkey 9, Keycloak 26.8, Vault and the observability stack installed as native services
   **And** a second run with no changes reports no changes.

3. **All dev data stays in India** (R4)
   **Given** the dev VMs and storage
   **When** they are listed
   **Then** every data store is in the provider's Indian primary site named in ADR-020 Notes.

4. **Tomcat is hardened on every dev VM that runs it** (R4)
   **Given** a dev Tomcat VM after the playbook
   **When** its applications, connectors and service are checked
   **Then** it runs one application as a non-root systemd service, the manager, host-manager, examples, docs and ROOT apps are absent, the AJP connector and the shutdown port are off, server information is hidden, and the virtual-thread executor is in use.

5. **Nginx is the only public entry** (R4)
   **Given** the dev Nginx after the playbook
   **When** requests arrive over the internet
   **Then** Nginx serves TLS 1.3 with HSTS, routes `/api` and `/auth` to the backend and other paths to the zones, checks zone pages with `auth_request` to the backend session endpoint, strips incoming `X-User-Context`, serves zone static assets from disk and relays SSE without buffering, as in story 5
   **And** no other dev VM answers from the internet.

6. **Zones and the backend are reachable only from Nginx** (R4)
   **Given** the dev VLAN firewall rules
   **When** a request reaches a zone or the modulith directly, not through Nginx
   **Then** the firewall blocks it.

7. **A merge to main reaches dev within 30 minutes** (R4)
   **Given** a pull request merged to main
   **When** the pipeline finishes
   **Then** dev serves the new versions of the modulith and both zones within 30 minutes of the merge
   **And** the deployed version of each is visible, so the measurement can be checked.

8. **Only signed artefacts are installed** (R4)
   **Given** `core.war` and the zone tarballs built from main, with their SBOMs and cosign blob signatures, in the artefact repository
   **When** the deploy playbook runs
   **Then** it verifies each signature before installing the artefact
   **And** an artefact with a missing or bad signature is not installed and the pipeline is red.

9. **Migrations run before the application** (R4)
    **Given** a merge that adds a Flyway migration
    **When** it deploys
    **Then** the migration runs as a pre-deploy step with the `app_owner` role before the new WAR is installed
    **And** if the migration fails, the new version is not installed and the pipeline is red.

10. **A broken release does not replace a working one** (R4)
    **Given** a merge whose WAR or zone fails its health check on a dev VM
    **When** it deploys
    **Then** the VM is drained from the Nginx upstream before the change, the pipeline is red, and the previous version is put back and serving
    **And** a VM is added back to the upstream only after its health check passes.

11. **Secrets come from Vault** (R4)
    **Given** the deployed services
    **When** their configuration is inspected
    **Then** database, Keycloak client and user-context signing secrets come from Vault, and no secret is in Git, in an artefact or in plain text in the Ansible inventory.

12. **Sign-in works in dev** (R4)
    **Given** the seeded dev tenant from story 4
    **When** a seeded staff user signs in through the dev Nginx and backend and opens `/dashboard` and then `/desk`
    **Then** no second login is asked and the frame shows in under 1 s, as in story 5.

13. **One request is visible end to end in tracing** (R4)
    **Given** a signed-in user opens `/desk` and the zone calls the API
    **When** an engineer searches for that request in Tempo
    **Then** one trace shows the zone and the modulith spans with the same trace ID.

14. **Logs carry the IDs and no personal data** (R4)
    **Given** the same request
    **When** an engineer searches Loki by its trace ID
    **Then** JSON log lines from the zone and the modulith show the trace, tenant, location and correlation IDs, and the Nginx and Tomcat access logs are in Loki as JSON
    **And** the CI log-scan test fails if a log line contains a mobile number, a name, an OTP or a secret.

15. **Metrics are scraped** (R4)
    **Given** the deployed modulith
    **When** an engineer opens Prometheus
    **Then** RED metrics per endpoint, JVM, Tomcat thread, connection-pool, Valkey session-lookup latency and Modulith event publication backlog metrics are present.

16. **Dashboards are provisioned from the repository** (R4)
    **Given** the dashboard definitions committed with the observability stack
    **When** dev deploys
    **Then** Grafana shows them without manual set-up
    **And** a dashboard changed only in the Grafana UI is overwritten on the next deploy.

17. **Alerts link to runbooks** (R4)
    **Given** the alert rules committed with the observability stack, including the event publication backlog alert (incomplete for more than 10 minutes)
    **When** an alert fires in dev
    **Then** it links to a runbook under docs/runbooks/.

## Constraints

- Provider, sites and versions per the spike 2 result in ADR-020 Notes: PostgreSQL 18 or fallback 17; provider storage or MinIO.
- ADR-020: native installs only; Ansible roles for every service; Terraform only if the provider offers a Terraform provider; the deploy playbooks run from a runner or deploy host inside the data centre.
- Release per architecture §11.3, without the gateway artefact (ADR-021): `core.war` and zone tarballs with CycloneDX SBOM, Trivy filesystem scan and cosign blob signature, verified by the deploy playbook; rolling per VM with a drain from the Nginx upstream; Flyway as a pre-deploy step.
- Tomcat and Nginx standards per architecture §11.2; CIS benchmarks for Linux, Tomcat, Nginx and PostgreSQL (Part E).
- NFR-030: all tenant data stores in India.
- NFR-060: distributed traces from Nginx through the zones to the backend with a correlation ID on every request.
- NFR-061: structured JSON logs with tenant, location and correlation IDs.
- NFR-062: RED metrics per endpoint.
- NFR-035: no PII or secrets in logs, verified by automated log scanning.
- Deploy cadence per architecture §11.1: dev deploys on every merge to main, with synthetic seed data only.

## Boundaries

- Touch point: CI pipeline from story 3 — the deploy job runs only after all required checks pass and uses the artefacts and signatures built there; it must not weaken the checks.
- Touch point: Nginx and Tomcat configuration and the zones from story 5; seeded tenant from story 4.
- Test, staging and prod environments, the canary VM, the WAF and rate limits, continuous profiling (JFR, Pyroscope) and load tests are out; they come with later releases.
- Patroni failover, backups, PITR use, the DR site set-up and the DR drill belong to the parked R6 hardening gate.
- The `edge.<domain>` mTLS host and the device simulator in dev belong to epic-devices-edge; the `admin.<domain>` host belongs to epic-licensing.
- Business metrics (gate decisions, bookings, payments) belong to the epics that own them.

## References

- parent — docs/initiative-sms-gym-platform/tickets/epic-engineering-foundation/epic-engineering-foundation.md, Requirements R4; Notes (parked R6)
- architecture — docs/adr/ADR-020-tomcat-nginx-vm-deployment.md, Decision 1–8, 10 and Consequences
- architecture — docs/adr/ADR-021-backend-hosted-session-no-gateway.md, Decision 1–6 and Consequences (no gateway tier)
- architecture — docs/architecture.md, §3.2 (C4 level 2), §9 (observability), §11.1 (environments), §11.2 (VM topology, Tomcat and Nginx standards, provisioning), §11.3 (release strategy and migrations), §12.1 (source tree)
- architecture — docs/adr/ADR-015-valkey.md
- architecture — docs/implementation-readiness.md, §3 (S-4 row), §4 (Indian VM provider and account)
- architecture — docs/research/technical-research.md, §1 (version pins)
- prd — docs/prd.md, §5.4 NFR-030, NFR-035, §5.7 NFR-060 to NFR-063
- prd — docs/bmad-build-prompt.md, Part E (supply chain, CIS benchmarks), Part F (observability), Part H

## Notes

- Unknown: Which Indian VM provider and account do we use (ADR-020)?
- Open question: which artefact repository holds the signed `core.war` and zone tarballs?
- Open question: do the deploy playbooks run from a self-hosted GitHub runner inside the data centre, or from a separate deploy host (ADR-020 Decision 7)?
- Open question: does dev run one instance per tier, or the prod pairs (two API VMs, Valkey Sentinel, Patroni)?
- Assumption: a failed health check puts the previous version back (criterion 10); the sources set no rollback rule for dev.
- Test levels: unit · module (@ApplicationModuleTest) · contract · e2e · load as applicable.
- Definition of Done: build prompt Part D (epic constraint C12).
