---
type: epic
title: "Billing and payments (EPIC-09)"
parent: initiative-sms-gym-platform
covers: ["R8"]
sources: [docs/initiative-sms-gym-platform/initiative-sms-gym-platform.md, docs/prd.md]
companions: []
after: []
refined: false
risk: high
---

# Billing and payments (EPIC-09)

## Description

Every sale is paid by cash, UPI, card or link, invoiced with GST under the right series, refunded with credit notes and reconciled with the gateway.

## Outcome

Every rupee taken is invoiced correctly, reconciled and refundable within the rules.

## Done when

- Payments by cash, UPI, card and link (Razorpay sandbox then live) with idempotency keys and verified, deduplicated webhooks (QAS-5).
- GST invoices per SAC rate with CGST/SGST/IGST and gap-free numbering per GSTIN per financial year; credit notes on refunds.
- Dues, part payments, cash closing and expense entry work; nightly reconciliation flags mismatches.
- No card data is stored; the platform never holds tenant funds.

## Boundaries

- Subscription activation on payment belongs to epic-subscriptions.
- Split payment and POS belong to 1.5 epics.

## References

- parent — docs/initiative-sms-gym-platform/initiative-sms-gym-platform.md, Requirements R8
- prd — docs/prd.md, PRD §4.10 FR-220–233, FR-237; architecture §6.6; ADR-010
- architecture — docs/architecture.md; docs/adr/README.md
- design — docs/ux-spec.md; docs/design/DESIGN.md

## Notes

- Waits on epic 6 because: customers
- Waits on epic 7 because: prices and tax codes
