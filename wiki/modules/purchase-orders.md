# purchase-orders

## Current state
- The PO is made before the vendor invoice arrives. [src: 2026-08-31-vendor-invoice-units-meat-boxes L430]
- Lawrence receives a purchase order for every order. [src: 2026-09-07-master-catalogue-case-pricing-review L199]
- JP enters the dates and the vendor email and contact on vendor purchase orders. [src: 2026-09-30-price-list-credit-notes-rfq-walkthrough L767]
- A PO can be attached to the vendor invoice so ordered and received can be reconciled. [src: 2026-09-30-price-list-credit-notes-rfq-walkthrough L770]

## Requirements
- R-026 On a PO, pre-packed goods such as macaroni need the pack size so the vendor sends the right size. (first raised 2026-08-31, last 2026-08-31, 1 meeting) [src: 2026-08-31-vendor-invoice-units-meat-boxes L445]
- R-027 Meat is ordered by total weight and the supplier works out the cases, while pre-packed goods need the size breakdown. (first raised 2026-08-31, last 2026-08-31, 1 meeting) [src: 2026-08-31-vendor-invoice-units-meat-boxes L456, L460]
- R-075 A supplier entered by hand on a quote line must be the one used when the purchase orders are made. Kaushal replied that can be done. (first raised 2026-09-22, last 2026-09-22, 1 meeting) [src: 2026-09-22-quotation-picker-catalog-approval-returns L191-194]
- R-088 The supplier and packaging data from the quote is what purchase orders are built from. (first raised 2026-09-24, last 2026-09-24, 1 meeting) [src: 2026-09-24-quotation-price-vat-bill-status L268]

## Open
- Q-012 How to keep box notes in item text out of later POs while still sending needed pack size: strip text in brackets, or add a packing note column. (status in open.md)
- P-017 Think for a day or two about how POs treat box notes and pack size, then come back. (status in open.md)

## History
- 2026-09-24 R-088 raised: The supplier and packaging data from the quote is what purchase orders are built from.
- 2026-09-22 R-075 raised: A supplier entered by hand on a quote line must be the one used when the purchase orders are made. Kaushal re...
- 2026-08-31 R-026 raised: On a PO, pre-packed goods such as macaroni need the pack size so the vendor sends the right size. R-027 raised: Meat is ordered by total weight and the supplier works out the cases, while pre-packed goods need the size br... Q-012 opened: How to keep box notes in item text out of later POs while still sending needed pack size: strip text in brack...

## Related
