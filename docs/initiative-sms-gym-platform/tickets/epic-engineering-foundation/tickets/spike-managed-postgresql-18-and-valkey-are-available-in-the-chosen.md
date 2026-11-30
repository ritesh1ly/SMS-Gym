---
id: 2
type: spike
title: "Managed PostgreSQL 18 and Valkey are available in the chosen India regions"
parent: epic-engineering-foundation
covers: [R4]
after: []
refined: true
hitl: true
risk: medium
---

# Managed PostgreSQL 18 and Valkey are available in the chosen India regions

## Description

Does the chosen cloud offer managed PostgreSQL 18 (with `btree_gist`, row-level security, PITR and cross-region copy) and managed Valkey in both the primary and the DR India region (spike S-4)? Research could not verify this, and all tenant data must stay in India. Story 6 (dev environment) and the acceptance of ADR-016 wait on the answer. A person — the product owner — chooses the provider and provides the cloud account before the checks can run.

## Approach

1. The product owner confirms the cloud provider and provides an account for the spike (ADR-016; readiness §4). Proposed default: AWS, `ap-south-1` primary, `ap-south-2` DR.
2. In each region, check the managed PostgreSQL versions on offer and confirm on a throwaway instance: `btree_gist` can be created, row-level security can be enabled and forced, point-in-time recovery works, and a snapshot can be copied to the other region.
3. In each region, check the managed Valkey versions on offer (9.x per the pins).
4. Where a check fails, apply the readiness §3 fallback: PostgreSQL 17, or self-managed Valkey on the Kubernetes cluster. Confirm the fallback passes the same checks.
5. Record the result per region in ADR-016 Notes and delete the throwaway resources. The tech lead signs off; the product owner confirms the provider.

Time box: 2 days of checks after the account is available (readiness §3, S-4).
Good enough: the readiness pass criteria hold — both stores available in both regions with PITR and cross-region copy — or the fallback is chosen and recorded.

## Acceptance Criteria

1. **Each region is compared on the deciding features: PostgreSQL version, `btree_gist`, forced RLS, PITR, cross-region copy, Valkey version**
   Verify: a per-region table in ADR-016 Notes.
2. **A throwaway instance proves each PostgreSQL feature, not just the vendor documentation**
   Verify: the steps run and their results, listed in ADR-016 Notes.
3. **The answer is recorded with its consequences: PostgreSQL 18 or 17, managed or self-managed Valkey, and the region pair**
   Verify: ADR-016 Notes; story 6 uses the versions and regions named there.
4. **The product owner has confirmed the provider and the tech lead has accepted the result**
   Verify: names and dates in ADR-016 Notes.

## References

- parent — docs/initiative-sms-gym-platform/tickets/epic-engineering-foundation/epic-engineering-foundation.md, Requirements R4
- architecture — docs/adr/ADR-016-cloud-region-residency.md, Decision and Consequences (S-4)
- architecture — docs/adr/ADR-015-valkey.md, Consequences
- architecture — docs/adr/ADR-003-multi-tenancy-rls.md (RLS)
- architecture — docs/architecture.md, §5.2 (RLS), §11.2 (topology), §11.4 (backup and DR)
- architecture — docs/implementation-readiness.md, §3 (S-4 row), §4 (cloud provider and account)
- architecture — docs/research/technical-research.md, §1 and §1.6 (PostgreSQL 18 / Valkey 9 pins)
- prd — docs/prd.md, §5.2 NFR-012, §5.4 NFR-030

## Notes

- Unknown: Which cloud provider and account do we use (ADR-016)?
- Open question: who pays for and owns the throwaway resources, and is the account the one later used for dev (story 6)?
