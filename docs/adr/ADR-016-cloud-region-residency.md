# ADR-016: Cloud provider, India regions and data residency

| Item | Detail |
|---|---|
| Status | Superseded by ADR-020 (1 Dec 2026, PO-DIR-02: Tomcat + Nginx VMs at a local Indian provider) |
| Date | 30 Nov 2026 |
| Deciders | Architect (draft) · to be confirmed by tech lead and product owner |
| Trace | BRD 16 (data in India); NFR-012, NFR-030; architecture §11 |

## Context
All tenant data must stay in India. DR needs a second region (RPO 1 h, RTO 4 h). The team needs managed PostgreSQL, a cache, object storage and KMS.

## Decision (proposed)
- **AWS**: `ap-south-1` (Mumbai) primary, `ap-south-2` (Hyderabad) DR. EKS, RDS PostgreSQL, ElastiCache (Valkey), S3 (+ Object Lock), KMS, Secrets Manager.
- Third-party processors (WhatsApp Cloud API, e-mail, SMS aggregators) receive minimal data and are listed in the privacy notice (GAP-46).

## Alternatives considered
- **Azure (Central/South India), GCP (Mumbai/Delhi):** equivalent for this design; the choice depends on commercial credits and team skills. The architecture is cloud-portable (Kubernetes, PostgreSQL, S3 API, Terraform).
- **Indian cloud providers:** possible for cost; check managed PostgreSQL maturity and DR.

## Consequences
- **SPIKE S-4:** confirm RDS PostgreSQL 18 and ElastiCache Valkey availability in both regions (fallback: PostgreSQL 17, self-managed Valkey on EKS).
- The product owner must confirm the provider (commercial decision).
