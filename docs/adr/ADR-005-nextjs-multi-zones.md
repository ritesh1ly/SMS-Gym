# ADR-005: Next.js multi-zones instead of Module Federation

| Item | Detail |
|---|---|
| Status | Proposed; amended by ADR-020: Nginx (not the gateway) routes path prefixes to zones and serves static assets |
| Date | 30 Nov 2026 |
| Deciders | Architect (draft) · to be confirmed by tech lead and product owner |
| Trace | Build prompt Part A; UX §2; research §1.4 |

## Context
Independent front-end delivery per area (10 zones + platform console). Next.js officially documents multi-zones; Module Federation is not supported by Next.js App Router / Turbopack.

## Decision
- Each zone is an independent Next.js 16.4 app with its own `assetPrefix` (`/_z/<zone>`) and owned path prefixes (UX §2.1).
- Routing is done by the **web gateway** (the proxy option of the multi-zones guide).
- Cross-zone navigation is a hard navigation (`<a>` via a `ZoneLink` helper).
- Shared code lives in workspace packages (`ui`, `api-client`, `auth`, `i18n`, `config`, `feature-*`) in a pnpm + Turborepo monorepo.

## Alternatives considered
- **Module Federation:** runtime composition, but unsupported with App Router and Turbopack. Rejected by the build prompt.
- **Single Next.js app:** simplest, but no independent deploys and one large bundle.

## Consequences
- Hard navigations cost a page load; the UX keeps high-frequency tasks inside one zone and embeds line widgets as packages (UX §2.3).
- Shared packages are versioned in the monorepo; the zones rebuild on package change (Turborepo affected graph).
- 11 deployables in the front end: image build and caching must be efficient.
