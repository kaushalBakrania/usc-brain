# purchase-orders

## Current state
- The PO is made before the vendor invoice arrives. [src: 2026-08-31-vendor-invoice-units-meat-boxes L430]
- Lawrence receives a purchase order for every order. [src: 2026-09-07-master-catalogue-case-pricing-review L199]
- JP enters the dates and the vendor email and contact on vendor purchase orders. [src: 2026-09-30-price-list-credit-notes-rfq-walkthrough L767]
- A PO can be attached to the vendor invoice so ordered and received can be reconciled. [src: 2026-09-30-price-list-credit-notes-rfq-walkthrough L770]
- The PO warns when the quantity is not a whole case, for example one case of six pieces cannot be ordered as five. [src: 2026-10-12-test-quote-po-client-invoice-review L239]
- The PO line kept the client's 45 kg wording from the RFQ. [src: 2026-10-12-test-quote-po-client-invoice-review L255]
- The vendor Camacho sells flour in several sizes, so a PO line must say how many bags of which size. [src: 2026-10-12-test-quote-po-client-invoice-review L230]
- PO remarks exist per line only, not for the whole PO. [src: 2026-10-12-test-quote-po-client-invoice-review L446]
- Kaushal says a PO was generated from yesterday's test quotation. [src: 2026-10-13-client-invoice-feedback-confirm-test L137]

## Requirements
- R-026 On a PO, pre-packed goods such as macaroni need the pack size so the vendor sends the right size. (first raised 2026-08-31, last 2026-08-31, 1 meeting) [src: 2026-08-31-vendor-invoice-units-meat-boxes L445]
- R-027 Meat is ordered by total weight and the supplier works out the cases, while pre-packed goods need the size breakdown. (first raised 2026-08-31, last 2026-08-31, 1 meeting) [src: 2026-08-31-vendor-invoice-units-meat-boxes L456, L460]
- R-075 A supplier entered by hand on a quote line must be the one used when the purchase orders are made. Kaushal replied that can be done. (first raised 2026-09-22, last 2026-09-22, 1 meeting) [src: 2026-09-22-quotation-picker-catalog-approval-returns L191-194]
- R-088 The supplier and packaging data from the quote is what purchase orders are built from. (first raised 2026-09-24, last 2026-09-24, 1 meeting) [src: 2026-09-24-quotation-price-vat-bill-status L268]
- R-120 The vessel name, or stock if the goods are for stock, must show on the PO that goes to the vendor. (first raised 2026-10-12, last 2026-10-12, 1 meeting) [src: 2026-10-12-test-quote-po-client-invoice-review L434-436]
- R-121 The vessel name must be left off the PO for a vendor that is also a ship chandler, so a per vendor choice is needed. (first raised 2026-10-12, last 2026-10-12, 1 meeting) [src: 2026-10-12-test-quote-po-client-invoice-review L440-442]
- R-122 A general remarks box for the whole PO, near the vessel name, in addition to the per line remarks. (first raised 2026-10-12, last 2026-10-12, 1 meeting) [src: 2026-10-12-test-quote-po-client-invoice-review L444-448]

## Open
- Q-012 How to keep box notes in item text out of later POs while still sending needed pack size: strip text in brackets, or add a packing note column. (status in open.md)
- P-017 Think for a day or two about how POs treat box notes and pack size, then come back. (status in open.md)
- P-105 Add the vessel name to the PO. (status in open.md)
- P-106 Add a general remarks field for the whole PO. (status in open.md)

## History
- 2026-10-12 R-120 raised: The vessel name, or stock if the goods are for stock, must show on the PO that goes to the vendor. R-121 raised: The vessel name must be left off the PO for a vendor that is also a ship chandler, so a per vendor choice is ... R-122 raised: A general remarks box for the whole PO, near the vessel name, in addition to the per line remarks.
- 2026-09-24 R-088 raised: The supplier and packaging data from the quote is what purchase orders are built from.
- 2026-09-22 R-075 raised: A supplier entered by hand on a quote line must be the one used when the purchase orders are made. Kaushal re...
- 2026-08-31 R-026 raised: On a PO, pre-packed goods such as macaroni need the pack size so the vendor sends the right size. R-027 raised: Meat is ordered by total weight and the supplier works out the cases, while pre-packed goods need the size br... Q-012 opened: How to keep box notes in item text out of later POs while still sending needed pack size: strip text in brack...

## Related
