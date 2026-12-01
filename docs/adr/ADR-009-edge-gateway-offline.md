# ADR-009: Edge gateway, access snapshot and decision modes

| Item | Detail |
|---|---|
| Status | Proposed – SPIKE S-1 |
| Date | 30 Nov 2026 |
| Deciders | Architect (draft) · to be confirmed by tech lead and product owner |
| Trace | BRD 5.2, 5.3 #7–10, US-07; NFR-001, NFR-011; architecture §6.1 |

## Context
Gate decisions must take < 1 s and must survive 24 h without the internet. The BRD rule order (leave, vouchers, dues, hours, zones) is richer than what terminals can evaluate alone.

## Decision
- A **branch edge gateway** (Java 25, Spring Boot, SQLite on an encrypted volume, Docker on a mini-PC) acts as the ADMS server for local terminals. It keeps an **access snapshot** replicated from the cloud (cursor-based deltas over one long-lived outbound mTLS connection), runs `libs/access-rules` (the same engine as the cloud), actuates relays, and queues events with idempotent IDs `(edgeId, seq)`.
- **Decision modes per device:**
  - **E (edge-enforced, default):** the terminal identifies; the edge decides and actuates.
  - **D (device-enforced, fallback):** the edge writes enabled/validity state into the terminal; the terminal decides alone (used when the edge is down, or for simple doors).
- Snapshot rows carry validity windows, leave periods, voucher balance, flags and zone capability flags, so offline decisions stay correct until the snapshot is older than `device.offlineMaxHours`.
- QR verification happens at the edge using a rotating public key distributed with the snapshot.

## Alternatives considered
- **Cloud decides every scan:** fails offline and latency targets.
- **Device-only (Mode D everywhere):** simplest, but loses leave/voucher/dues messages and the "deny then cancel leave" flow.

## Consequences
- **SPIKE S-1 (blocking EPIC-07):** with 2 target eSSL/ZKTeco models, measure ADMS real-time push latency, relay command latency (or an edge IO module), and offline backlog behaviour. Pass criterion: p95 scan → relay < 700 ms in Mode E. If it fails, Mode D becomes the default with richer state written to the device, and the PRD's deny-message UX is reduced (PM decision).
- An edge box per branch with devices (hardware cost in onboarding).
- Edge fleet management (signed updates, rings, health) is part of EPIC-06.
