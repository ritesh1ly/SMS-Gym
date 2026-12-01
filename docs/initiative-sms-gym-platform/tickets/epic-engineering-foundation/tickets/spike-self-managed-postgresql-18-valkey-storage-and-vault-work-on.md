---
id: 2
type: spike
title: "Self-managed PostgreSQL 18, Valkey, storage and Vault work on the chosen Indian provider"
parent: epic-engineering-foundation
covers: [R4]
after: []
refined: true
hitl: true
risk: medium
---

# Self-managed PostgreSQL 18, Valkey, storage and Vault work on the chosen Indian provider

## Description

Can we run PostgreSQL 18 HA, Valkey Sentinel, S3-compatible storage with object lock and Vault ourselves on VMs at the chosen Indian provider, with replication to its DR site in another Indian city, all installed natively (spike S-4)? ADR-020 replaced the cloud managed services of ADR-016 with self-managed services on VMs, and all tenant data must stay in India. Story 6 (dev VMs) and the DR design in architecture §11.4 wait on the answer. A person — the product owner — chooses the provider and provides the account before the checks can run. The answer goes in ADR-020 Notes.

## Approach

1. The product owner chooses the provider and provides an account for the spike (ADR-020; readiness §4). Note whether it offers S3-compatible storage with object lock, a second site in another Indian city, and a Terraform provider.
2. On throwaway VMs in the primary site, install natively with Ansible: PostgreSQL 18 as a 3-node Patroni + etcd cluster behind PgBouncer, and pgBackRest with continuous WAL archiving.
3. Confirm on that cluster: the `btree_gist` extension can be created, row-level security can be enabled and forced, a Patroni failover completes in under 60 s, and a point-in-time restore to a chosen time works.
4. Start a streaming replica and a copied pgBackRest repository in the DR site, and measure replica lag over a working day.
5. Install Valkey 9 with Sentinel (primary, replica, 3 sentinels) and Vault (or OpenBao) on 3 nodes with the transit engine. Kill the Valkey primary and a Vault node and note what happens.
6. Check the provider's S3-compatible storage for object lock and replication to the DR site.
7. Where a check fails, apply the readiness §3 fallback: PostgreSQL 17, or MinIO instead of the provider storage. Confirm the fallback passes the same checks.
8. Record the result in ADR-020 Notes and delete the throwaway VMs. The tech lead signs off; the product owner confirms the provider.

Time box: 3 days of checks after the account is available (readiness §3, S-4).
Good enough: the readiness pass criteria hold — failover under 60 s, a PITR restore proven, DR replica lag under 1 h — or the fallback is chosen and recorded.

## Acceptance Criteria

1. **The provider is checked on the deciding features: Indian primary and DR sites, VM sizes, private VLANs, S3-compatible storage with object lock, Terraform provider**
   Verify: a table in ADR-020 Notes.
2. **A throwaway PostgreSQL 18 cluster proves each database feature: `btree_gist`, forced RLS, Patroni failover under 60 s, and a PITR restore**
   Verify: the steps run and their measured results, listed in ADR-020 Notes.
3. **The DR site holds a streaming replica and a copied backup repository with lag under 1 h**
   Verify: the measured lag and the replication set-up in ADR-020 Notes.
4. **Valkey Sentinel, Vault with the transit engine and object storage with object lock work on the provider's VMs**
   Verify: the steps run, the failover behaviour seen, and the storage used (provider or MinIO) in ADR-020 Notes.
5. **The answer is recorded with its consequences: PostgreSQL 18 or 17, provider storage or MinIO, the sites, and any fallback used**
   Verify: ADR-020 Notes; story 6 uses the versions and sites named there.
6. **The product owner has confirmed the provider and the tech lead has accepted the result**
   Verify: names and dates in ADR-020 Notes.

## References

- parent — docs/initiative-sms-gym-platform/tickets/epic-engineering-foundation/epic-engineering-foundation.md, Requirements R4
- architecture — docs/adr/ADR-020-tomcat-nginx-vm-deployment.md, Decision 5, 7, 9 and Consequences (S-4)
- architecture — docs/adr/ADR-015-valkey.md, Consequences
- architecture — docs/adr/ADR-003-multi-tenancy-rls.md (RLS)
- architecture — docs/architecture.md, §3.2 (C4 level 2), §5.2 (RLS), §11.2 (VM topology), §11.4 (backup and DR)
- architecture — docs/implementation-readiness.md, §3 (S-4 row), §4 (Indian VM provider and account)
- architecture — docs/research/technical-research.md, §1 and §1.6 (PostgreSQL 18 / Valkey 9 pins)
- prd — docs/prd.md, §5.2 NFR-012, §5.4 NFR-030

## Notes

- Unknown: Which Indian VM provider and account do we use (ADR-020)?
- Open question: who pays for and owns the throwaway VMs, and is the account the one later used for dev (story 6)?
- Open question: are the Ansible roles written in this spike kept as the start of the dev roles in story 6, or thrown away?
