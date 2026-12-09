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
- D-072 2026-10-16 The system learns each vendor's billing unit from uploaded vendor invoices and makes POs in that unit. Lines are not all forced into cases up front. [src: 2026-10-16-quote-to-invoice-test-walkthrough L281]
- D-073 2026-10-16 Vendor PO gets an optional convert-to-cases action. It uses the vendor invoice unit where known and the master catalogue case conversion otherwise. Users choose per PO, so case-breaking vendors can be left as is. [src: 2026-10-16-quote-to-invoice-test-walkthrough L286-296]
- After confirming an order, regenerate POs creates the vendor POs and the supplier can be changed on the PO. [src: 2026-10-16-quote-to-invoice-test-walkthrough L221-223]
- A PO built from the quote lists bottle quantities even for a vendor that sells in cases. [src: 2026-10-16-quote-to-invoice-test-walkthrough L225]
- Where the vendor's billing unit is known as cases, the PO asks for extra bottles to fill a whole case. Deborah saw this on one item but not others. [src: 2026-10-16-quote-to-invoice-test-walkthrough L258-259]
- Catalogue data was loaded from the Excel file, and the system only trusts vendor invoices for units. [src: 2026-10-16-quote-to-invoice-test-walkthrough L261]
- Vendors that break cases and give exact quantities are AP Scott (heard as EP Scott) and Roshan (heard as Bhushan). Names as heard. [src: 2026-10-16-quote-to-invoice-test-walkthrough L278]
- The convert-all-to-cases button is not shown on POs that were already sent. [src: 2026-10-20-client-invoice-cost-and-customs-review L51]
- The PO to cases conversion was asked about and Kaushal said they all work. [src: 2026-10-20-client-invoice-cost-and-customs-review L330-331]
- A vendor PO has a send button that picks up the vendor email directly. [src: 2026-10-21-cost-price-order-flow-walkthrough L70]

## Requirements
- R-026 On a PO, pre-packed goods such as macaroni need the pack size so the vendor sends the right size. (first raised 2026-08-31, last 2026-08-31, 1 meeting) [src: 2026-08-31-vendor-invoice-units-meat-boxes L445]
- R-027 Meat is ordered by total weight and the supplier works out the cases, while pre-packed goods need the size breakdown. (first raised 2026-08-31, last 2026-08-31, 1 meeting) [src: 2026-08-31-vendor-invoice-units-meat-boxes L456, L460]
- R-075 A supplier entered by hand on a quote line must be the one used when the purchase orders are made. Kaushal replied that can be done. (first raised 2026-09-22, last 2026-09-22, 1 meeting) [src: 2026-09-22-quotation-picker-catalog-approval-returns L191-194]
- R-088 The supplier and packaging data from the quote is what purchase orders are built from. (first raised 2026-09-24, last 2026-09-24, 1 meeting) [src: 2026-09-24-quotation-price-vat-bill-status L268]
- R-120 The vessel name, or stock if the goods are for stock, must show on the PO that goes to the vendor. (first raised 2026-10-12, last 2026-10-12, 1 meeting) [src: 2026-10-12-test-quote-po-client-invoice-review L434-436]
- R-121 The vessel name must be left off the PO for a vendor that is also a ship chandler, so a per vendor choice is needed. (first raised 2026-10-12, last 2026-10-12, 1 meeting) [src: 2026-10-12-test-quote-po-client-invoice-review L440-442]
- R-122 A general remarks box for the whole PO, near the vessel name, in addition to the per line remarks. (first raised 2026-10-12, last 2026-10-12, 1 meeting) [src: 2026-10-12-test-quote-po-client-invoice-review L444-448]
- R-148 The PO should read the case packaging in the master file (for example 12 x 500 ml) and order a whole case. (first raised 2026-10-16, last 2026-10-16, 1 meeting) [src: 2026-10-16-quote-to-invoice-test-walkthrough L238-240]
- R-168 The system should warn USC when a supplier leaves an item off a vendor PO so USC can resource it. (first raised 2026-10-21, last 2026-10-21, 1 meeting) [src: 2026-10-21-cost-price-order-flow-walkthrough L121-123]

## Open
- Q-012 How to keep box notes in item text out of later POs while still sending needed pack size: strip text in brackets, or add a packing note column. (status in open.md)
- P-017 Think for a day or two about how POs treat box notes and pack size, then come back. (status in open.md)
- P-105 Add the vessel name to the PO. (status in open.md)
- P-106 Add a general remarks field for the whole PO. (status in open.md)
- Q-050 Can the same vendor get separate POs for different categories on one vessel? (transcript says 'vendor peers') (status in open.md)
- P-125 Add an optional button on the vendor PO to put all lines into cases. (status in open.md)

## History
- 2026-10-21 R-168 raised: The system should warn USC when a supplier leaves an item off a vendor PO so USC can resource it.
- 2026-10-16 D-072 agreed: The system learns each vendor's billing unit from uploaded vendor invoices and makes POs in that unit. Lines are not al... [src: 2026-10-16-quote-to-invoice-test-walkthrough L281] D-073 agreed: Vendor PO gets an optional convert-to-cases action. It uses the vendor invoice unit where known and the master catalogu... [src: 2026-10-16-quote-to-invoice-test-walkthrough L286-296] R-148 raised: The PO should read the case packaging in the master file (for example 12 x 500 ml) and order a whole case. Q-050 opened: Can the same vendor get separate POs for different categories on one vessel? (transcript says 'vendor peers')
- 2026-10-12 R-120 raised: The vessel name, or stock if the goods are for stock, must show on the PO that goes to the vendor. R-121 raised: The vessel name must be left off the PO for a vendor that is also a ship chandler, so a per vendor choice is ... R-122 raised: A general remarks box for the whole PO, near the vessel name, in addition to the per line remarks.
- 2026-09-24 R-088 raised: The supplier and packaging data from the quote is what purchase orders are built from.
- 2026-09-22 R-075 raised: A supplier entered by hand on a quote line must be the one used when the purchase orders are made. Kaushal re...
- 2026-08-31 R-026 raised: On a PO, pre-packed goods such as macaroni need the pack size so the vendor sends the right size. R-027 raised: Meat is ordered by total weight and the supplier works out the cases, while pre-packed goods need the size br... Q-012 opened: How to keep box notes in item text out of later POs while still sending needed pack size: strip text in brack...

## Related
