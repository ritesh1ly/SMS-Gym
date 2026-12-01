# ADR-010: Money in paise; data-driven tax; business dates per location

| Item | Detail |
|---|---|
| Status | Proposed |
| Date | 30 Nov 2026 |
| Deciders | Architect (draft) · to be confirmed by tech lead and product owner |
| Trace | Build prompt Part A rule 8; NFR-054–055; GAP-41/42; research H-5 |

## Context
Rounding errors on GST invoices and day-boundary mistakes (vouchers, leave) cause financial and customer disputes. GST rates changed in Sep 2025 (gyms/spas 5%, no ITC).

## Decision
- `Money` value type: `long paise` + `Currency` (INR now, other currencies later). Arithmetic in paise. Percentages and rates in `BigDecimal` (scale 4). Rounding is **HALF_UP to the paise per invoice line**; invoice total = sum of lines. No `double` anywhere (ArchUnit rule).
- **Tax engine** is data-driven: `tax_rule(tenant, sac, rate, itc_flag, effective_from)` seeded with SAC 999723 at 5% (no ITC, from 22 Sep 2025). CGST/SGST vs IGST is chosen by place of supply (location state vs customer state for B2B; location state for B2C on-site services). GST timing is configured per item type (GAP-42).
- **Invoice series** per (GSTIN, financial year), allocated gap-free under a row lock at invoice issue (not at order creation).
- **Time:** instants as `timestamptz` UTC; business dates as `date` computed with the location `ZoneId` through `BusinessCalendar`. `Clock` is injected everywhere. Periods are `[)` ranges.

## Consequences
- Property-based tests for rounding (line vs total) and for date rules (month-end, leap year, DST-free IST but DST-capable zones for future markets).
- The tax adviser's confirmations (SACs for arena, sauna, rentals) become data, not code changes.
