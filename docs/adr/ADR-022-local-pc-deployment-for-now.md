# ADR-022: Deploy to the product owner's local PC for now – no VMs

| Item | Detail |
|---|---|
| Status | Accepted – product owner direction PO-DIR-03 (1 Dec 2026): "NO VM, use tomcat/nginx in my local PC" |
| Date | 1 Dec 2026 |
| Amends | ADR-020: the VM topology, Ansible, the Indian provider and the DR site are **deferred**, not deleted. They return when the product owner chooses production hosting. |
| Trace | PO-DIR-02 (Tomcat + Nginx, no Docker/Kubernetes), ADR-021 (no gateway) |

## Decision

- **The only deployment target for now** is the product owner's Windows PC:
  - **Tomcat 11.0.27** at `C:\Users\user\apache-tomcat-11.0.27` runs `core.war`.
  - **Nginx 1.30.5** at `C:\Users\user\nginx-1.30.5` reverse-proxies the Next.js zones (Node processes on the same PC) and the backend.
- **Deployment is by local scripts** (PowerShell) that build, verify signatures (when signing exists) and copy the artefacts. No VMs, Ansible, Terraform or provider account.
- **Supporting services run natively on the same PC when a story needs them:** PostgreSQL 18, Keycloak 26.8 and Valkey (how to run Valkey on Windows is still open).
- **CI** (GitHub Actions) still builds, tests and scans. It has no deploy job.
- **Production hosting is out of scope until the product owner decides.** ADR-020 stays as the plan for it.

## Consequences

- Story 1.2 (provider spike) is parked, and story 1.6 is re-targeted to "main deploys to the local PC".
- NFRs that need production infrastructure (availability 99.5%, DR RPO/RTO, load targets) cannot be proven locally. They stay open until production hosting is chosen. Local runs prove function, not capacity.
- The local Tomcat and Nginx must be hardened like production (no manager/example apps, AJP and shutdown port off, header stripping), so behaviour matches what production will run.
