# ADR-018: No Next.js server caching of tenant or user data

| Item | Detail |
|---|---|
| Status | Proposed |
| Date | 30 Nov 2026 |
| Deciders | Architect (draft) · to be confirmed by tech lead and product owner |
| Trace | Research H-4 (Next.js Nov 2026 security release); NFR-023 |

## Context
The November 2026 Next.js security release fixed cross-tenant disclosure in `use cache` / Cache Components, where root params such as the tenant leaked across cache entries. Cache Components will become the default in Next.js 17.

## Decision
- In all zones, tenant or user data is fetched with `no-store` and is **never** cached with `use cache`, `unstable_cache`, ISR or the full-route cache.
- Server-side caching of tenant data happens only in the backend (Valkey/Caffeine with tenant-prefixed keys).
- An ESLint rule bans `use cache` / `unstable_cache` outside an allow-listed `public/` folder; a CI test renders pages for two tenants and asserts no data crossover.
- Pin Next.js ≥ 16.4.5 and follow the monthly security releases (Renovate auto-PRs).

## Consequences
- Slightly more backend load. Acceptable: the backend caches, and TanStack Query caches client-side per tenant.
- Revisit when Next.js 17 makes Cache Components the default (new ADR).
