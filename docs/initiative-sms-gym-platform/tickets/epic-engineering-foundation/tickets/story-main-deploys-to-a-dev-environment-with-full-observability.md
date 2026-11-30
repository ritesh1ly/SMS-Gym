---
id: 6
type: story
title: "Main deploys to a dev environment with full observability"
parent: epic-engineering-foundation
covers: [R4]
after: [2, 5]
refined: true
hitl: true
risk: medium
---

# Main deploys to a dev environment with full observability

## Description

Later epics integrate on trunk in a shared dev environment, so every merge must reach it and be observable from the first day. Infrastructure as code stands up dev in the India primary region chosen by spike S-4, and every merge to main deploys the modulith, gateway, Keycloak and the two zones from story 5, with traces, metrics, logs and dashboards. A person — the product owner or the cloud account owner — provides the cloud account and deploy credentials before the first apply.

## Requirements

1. **A person provides the cloud access** (R4)
   **Given** the provider and regions recorded in ADR-016 Notes by spike S-4
   **When** the account owner provides the dev account and the deploy credentials to the CI secret store
   **Then** the pipeline can plan and apply dev with no credentials in Git.

2. **Infrastructure as code creates dev** (R4)
   **Given** the dev infrastructure definitions
   **When** they are applied
   **Then** dev has a Kubernetes cluster, managed PostgreSQL (version per S-4), Valkey (managed or self-managed per S-4), object storage, a key management service and a secret manager
   **And** a second apply with no changes reports no changes.

3. **All dev data stays in India** (R4)
   **Given** the applied dev infrastructure
   **When** its resources are listed
   **Then** every data store is in the India primary region named in ADR-016.

4. **A merge to main reaches dev within 30 minutes** (R4)
   **Given** a pull request merged to main
   **When** the pipeline finishes
   **Then** dev serves the new versions of the modulith, gateway and both zones within 30 minutes of the merge
   **And** the deployed version of each is visible, so the measurement can be checked.

5. **Migrations run before the application** (R4)
   **Given** a merge that adds a Flyway migration
   **When** it deploys
   **Then** the migration runs as a pre-deploy job with the `app_owner` role before the new application starts
   **And** if the migration fails, the new application version is not rolled out and the pipeline is red.

6. **A broken release does not replace a working one** (R4)
   **Given** a merge whose image fails its health check in dev
   **When** it deploys
   **Then** the pipeline is red and the previous version keeps serving.

7. **Secrets come from the secret manager** (R4)
   **Given** the deployed workloads
   **When** their configuration is inspected
   **Then** database, Keycloak and signing secrets come from the cloud secret manager, and no secret is in Git, in an image or in a Helm value.

8. **Images are signed and traceable** (R4)
   **Given** an image built from main
   **When** it is pushed
   **Then** it is signed with cosign and carries build provenance and its SBOM.

9. **Zones are reachable only from the gateway** (R4)
   **Given** the deployed dev cluster
   **When** a request reaches a zone or the modulith directly, not through the gateway
   **Then** the network policy blocks it.

10. **Sign-in works in dev** (R4)
    **Given** the seeded dev tenant from story 4
    **When** a seeded staff user signs in through the dev gateway and opens `/dashboard` and then `/desk`
    **Then** no second login is asked and the frame shows in under 1 s, as in story 5.

11. **One request is visible end to end in tracing** (R4)
    **Given** a signed-in user opens `/desk` and the zone calls the API
    **When** an engineer searches for that request in Tempo
    **Then** one trace shows the gateway, the zone and the modulith spans with the same trace ID.

12. **Logs carry the IDs and no personal data** (R4)
    **Given** the same request
    **When** an engineer searches Loki by its trace ID
    **Then** JSON log lines from the gateway, zone and modulith show the trace, tenant, location and correlation IDs
    **And** the CI log-scan test fails if a log line contains a mobile number, a name, an OTP or a secret.

13. **Metrics are scraped** (R4)
    **Given** the deployed modulith and gateway
    **When** an engineer opens Prometheus
    **Then** RED metrics per endpoint, JVM, connection-pool and Modulith event publication backlog metrics are present.

14. **Dashboards are provisioned from the repository** (R4)
    **Given** the dashboard definitions committed with the observability stack
    **When** dev deploys
    **Then** Grafana shows them without manual set-up
    **And** a dashboard changed only in the Grafana UI is overwritten on the next deploy.

15. **Alerts link to runbooks** (R4)
    **Given** the alert rules committed with the observability stack, including the event publication backlog alert (incomplete for more than 10 minutes)
    **When** an alert fires in dev
    **Then** it links to a runbook under docs/runbooks/.

## Constraints

- Region and versions per the spike S-4 result in ADR-016 Notes: PostgreSQL 18 or fallback 17; Valkey 9.x managed or self-managed on the cluster.
- NFR-030: all tenant data stores in India regions.
- NFR-060: distributed traces from the gateway to the backend with a correlation ID on every request.
- NFR-061: structured JSON logs with tenant, location and correlation IDs.
- NFR-062: RED metrics per endpoint.
- NFR-035: no PII or secrets in logs, verified by automated log scanning.
- Supply chain per architecture §8.2: External Secrets Operator to the cloud secret manager, cosign-signed images, CycloneDX SBOM, SLSA L2 provenance.
- Deploy cadence per architecture §11.1: dev deploys on every merge to main, with synthetic seed data only.

## Boundaries

- Touch point: CI pipeline from story 3 — the deploy job runs only after all required checks pass; it must not weaken them.
- Touch point: sign-in and zones from story 5; seeded tenant from story 4.
- Test, staging and prod environments, canary releases, the WAF, continuous profiling (JFR, Pyroscope) and load tests are out; they come with later releases.
- Backups, PITR use, the DR region set-up and the DR drill belong to the parked R6 hardening gate.
- The edge ingress with mTLS and the device simulator in dev belong to epic-devices-edge.
- Business metrics (gate decisions, bookings, payments) belong to the epics that own them.

## References

- parent — docs/initiative-sms-gym-platform/tickets/epic-engineering-foundation/epic-engineering-foundation.md, Requirements R4; Notes (parked R6)
- architecture — docs/architecture.md, §8.2 (controls: secrets, supply chain), §9 (observability), §11.1 (environments), §11.2 (topology, infrastructure as code), §11.3 (migrations), §12.1 (source tree)
- architecture — docs/adr/ADR-016-cloud-region-residency.md
- architecture — docs/adr/ADR-015-valkey.md
- architecture — docs/implementation-readiness.md, §2.3 (C-6 Argo CD), §3 (S-4 row), §4 (cloud provider and account)
- architecture — docs/research/technical-research.md, §1 (version pins)
- prd — docs/prd.md, §5.4 NFR-030, NFR-035, §5.7 NFR-060 to NFR-063
- prd — docs/bmad-build-prompt.md, Part E (supply chain), Part F (observability), Part H

## Notes

- Unknown: Which cloud provider and account do we use (ADR-016)?
- Open question: does delivery use Argo CD with GitOps, or Helm upgrades from GitHub Actions? The tech lead decides at EPIC-00 (readiness C-6).
- Open question: is the image signature verified by an admission policy in dev, or only from staging on?
- Open question: is dev scaled down at night to save cost (architecture §11.5 assumes it for non-prod)?
- Assumption: a failed health check keeps the previous version serving (criterion 6); the sources set no rollback rule for dev.
- Test levels: unit · module (@ApplicationModuleTest) · contract · e2e · load as applicable.
- Definition of Done: build prompt Part D (epic constraint C12).
