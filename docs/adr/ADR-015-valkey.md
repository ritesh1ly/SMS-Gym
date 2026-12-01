# ADR-015: Valkey instead of Redis

| Item | Detail |
|---|---|
| Status | Deferred by ADR-023 (1 Dec 2026, product owner: "no valkey") – Valkey stays the choice when a shared cache returns; was accepted 1 Dec 2026 |
| Date | 30 Nov 2026 |
| Deciders | Architect (draft) · to be confirmed by tech lead and product owner |
| Trace | Build prompt Part A (Redis); research H-8 |

## Context
The build prompt names Redis for cache, rate limiting, OTP throttling and short-lived holds. Redis 8 is licensed RSALv2 / SSPLv1 / AGPLv3. Valkey (Linux Foundation fork) is BSD-licensed and protocol-compatible.

## Decision
Use **Valkey 9.x** (managed where available), accessed through Lettuce / Spring Data Redis APIs (protocol-compatible). Uses: L2 cache, Spring Session (gateway), Bucket4j rate limits, OTP throttles, SSE fan-out, optional hot-slot cache. Valkey is **never** the system of record for holds (ADR-014).

## Consequences
- Avoids an AGPL compliance review. If legal prefers Redis, switching is a configuration change.
- Valkey licence (BSD-3) and managed availability in Indian regions to be re-verified (research §6).
