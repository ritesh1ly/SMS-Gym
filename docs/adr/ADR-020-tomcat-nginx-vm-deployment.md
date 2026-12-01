# ADR-020: Deployment on Tomcat and Nginx VMs at a local Indian provider (no Kubernetes)

| Item | Detail |
|---|---|
| Status | Accepted – product owner direction PO-DIR-02 (1 Dec 2026) |
| Date | 1 Dec 2026 |
| Deciders | Product owner (direction); Architect (design) |
| Supersedes | ADR-016 (AWS regions) |
| Amends | ADR-005 (routing moves to Nginx) · amended itself by ADR-021 (no separate gateway) |
| Trace | PO-DIR-02; BRD 16 (data in India, RPO 1 h / RTO 4 h, 99.5%); NFR-006, NFR-010, NFR-012, NFR-030 |

## Context

The product owner directed on 1 Dec 2026:
- the Java backend is deployed on **Tomcat**;
- the frontend UI is deployed behind **Nginx**, which **reverse-proxies running Next.js (Node) servers** (chosen over a static export, so server-side rendering and server-side session checks stay);
- hosting is on **VMs at a local Indian data-centre provider, with no cloud Kubernetes**.

Build prompt Part A and architecture v0.1 assumed Docker + Kubernetes + Helm on AWS (ADR-016). Every service, the release strategy, DR and cost change.

## Decision

1. **Backend on external Tomcat 11 (Servlet 6.1, Jakarta EE 11).**
   - Packaging: the modulith (`core.war`) is a WAR (`SpringBootServletInitializer`, embedded Tomcat in `provided` scope).
   - Instances: **one application per Tomcat instance** (no shared Tomcat).
   - Threads: Tomcat's virtual-thread executor (`StandardVirtualThreadExecutor`) replaces `spring.threads.virtual.enabled`.
   - Profiles: the `api` and `worker` profiles run on separate Tomcat VMs.
   - Flyway is disabled at application start-up and runs as an explicit pre-deploy step.
2. ~~Gateway as Spring Cloud Gateway Server MVC~~ – **removed by ADR-021**: no separate gateway; the backend hosts OIDC login and sessions.
3. **Nginx is the public edge and the zone router.**
   - TLS 1.3 / HTTP/2, a WAF (ModSecurity + OWASP CRS), rate limits and security headers.
   - Routing by path prefix to the zones, `/api/**` and `/auth/**` to the gateway, and `/_z/<zone>/_next/static` served straight from disk.
   - Page requests to zones pass an **`auth_request`** to the gateway's session endpoint, which returns the signed `X-User-Context` that Nginx forwards to the zone (`proxy_buffering off` for SSE).
   - Separate server blocks: `edge.<domain>` (mTLS, `ssl_verify_client on`) and `admin.<domain>` (platform console, IP allow-list).
4. **Next.js zones run as Node 24 LTS processes** (`output: 'standalone'`) under systemd, one service per zone, two instances on different VMs.
5. **Platform services run self-managed on VMs:**

   | Service | Set-up |
   |---|---|
   | PostgreSQL 18 | Patroni + etcd, PgBouncer; pgBackRest with WAL archiving for PITR; reporting read replica |
   | Valkey 9 | Sentinel (primary, replica, 3 sentinels) |
   | Keycloak 26.8 | Quarkus distribution, 2 nodes |
   | Secrets and keys | HashiCorp Vault (or OpenBao), 3 nodes; transit engine replaces cloud KMS for envelope encryption |
   | Object storage | Provider S3-compatible storage with object lock, or a MinIO cluster |
   | Observability | Prometheus, Loki, Tempo, Pyroscope, Grafana, OTel Collector |
   | Feature flags | Unleash |

6. **Networks:** private VLANs per tier; only Nginx is public; admin access through bastion + VPN; firewall rules between tiers replace Kubernetes NetworkPolicy.
7. **Provisioning and delivery:**
   - **Ansible** roles configure every service, and Terraform is used only if the provider offers a Terraform provider.
   - GitHub Actions builds signed artefacts (WARs, zone tarballs, edge JAR) into an artefact repository.
   - A self-hosted runner or deploy host inside the data centre runs the Ansible deploy playbooks.
8. **Releases:**
   - Rolling per VM: drain from the Nginx upstream (health flag), deploy, check health, re-add.
   - Canary: one API VM first, with a 30-minute SLO watch in Grafana before the rest.
   - Zones roll per service. Expand → migrate → contract migrations are unchanged.
9. **DR:** a second data centre of the provider in another Indian city holds:
   - a streaming PostgreSQL replica and a copied pgBackRest repository (RPO ≤ 1 h);
   - replicated object storage;
   - warm, small app VMs that Ansible scales up (RTO ≤ 4 h).
   - DNS switches to DR. Edge gateways reconnect and replay.
10. **No Docker and no Kubernetes for now** (product owner, 1 Dec 2026):
    - Every service is installed natively.
    - Edge gateways run as a systemd service (Linux) or Windows service.
    - Tests use native test services (no Docker): embedded PostgreSQL 18 for module tests, and locally installed PostgreSQL, Valkey and Keycloak for integration and e2e tests; CI installs the same services natively on the runner.
    - This replaces Testcontainers from build prompt Part A until Docker is allowed.
11. **Database:** plain PostgreSQL 18 (pgvector was considered and removed for now by the product owner, 1 Dec 2026).
12. **Unchanged:** modules, data model, RLS, events and every other ADR.

## Alternatives considered

- **Static export behind Nginx:** no Node servers to run, but it loses server components, server-side session validation and server actions. Rejected by the product owner.
- **Tomcat containers on Kubernetes:** keeps autoscaling and canary tooling. Rejected by the product owner (no cloud Kubernetes).
- **AWS managed services (ADR-016):** superseded.

## Consequences

- **No autoscaling.** Capacity is planned for the peak (NFR-006, QAS-1/2) plus 50% headroom, and checked by the load tests in each epic's Done when.
- **More operations work.** We patch the OS, Tomcat, Nginx, Node, PostgreSQL, Valkey, Keycloak and Vault ourselves. CIS benchmarks for Linux, Tomcat, Nginx and PostgreSQL replace the CIS Kubernetes benchmark (build prompt Part E). Plan for at least one DevOps/SRE engineer from M0.
- **Container image scanning and image signing** become artefact scanning (Trivy filesystem/SBOM on WARs and tarballs) and artefact signing (cosign blob signatures), verified by the deploy playbook.
- **Higher capacity on Tomcat.** HA pairs on every tier and Patroni failover make 99.5% (NFR-010) achievable, but failover is ours to test. Quarterly drills are mandatory.
- **Spikes change:**
  - S-4 becomes "self-managed PostgreSQL 18 HA, Valkey Sentinel, S3-compatible storage and Vault on the chosen provider".
  - S-5 becomes "the backend handles OIDC login and sessions as a WAR on Tomcat 11 behind Nginx `auth_request`" (ADR-021).
- **Stories change:** 1.1, 1.2, 1.3, 1.5 and 1.6 of epic-engineering-foundation must be re-refined and re-approved.
- **Still open (product owner):** which Indian provider, and whether it offers S3-compatible storage with object lock and a Terraform provider.

> **Amended 1 Dec 2026 (ADR-021):** there is no separate gateway. Decision items 2 and 3 now read: Nginx routes `/api`, `/auth` and `/edge` straight to `core.war`, and `auth_request` calls the backend's `/auth/session`. The gateway VM tier and `gateway.war` are removed.

> **Amended 1 Dec 2026 (ADR-022, PO-DIR-03):** no VMs for now. The only deployment target is the product owner's local PC (Tomcat 11.0.27 + Nginx 1.30.5). The VM topology, Ansible, provider and DR site in this ADR are deferred until production hosting is chosen.
