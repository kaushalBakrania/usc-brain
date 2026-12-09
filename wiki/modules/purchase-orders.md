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
- Pack info carries from the quotation and confirmed order into the vendor PO. [src: 2026-10-23-case-conversion-vendor-invoice-price-demo L52]
- When the client quantity is below one case the vendor PO asks whether to buy one case. [src: 2026-10-23-case-conversion-vendor-invoice-price-demo L54]
- For a 40 by 227 g case the system flags that it is 9.08 kg, not exactly 9 kg. [src: 2026-10-23-case-conversion-vendor-invoice-price-demo L85]
- Simple case conversions that exist in the catalogue are already picked up by the vendor PO. [src: 2026-10-23-case-conversion-vendor-invoice-price-demo L116]
- When a line converts to a case the unit price becomes the case price (Preet said yes). [src: 2026-10-23-case-conversion-vendor-invoice-price-demo L243-244]
- Item changes show on the PO only after a refresh of a few minutes. [src: 2026-10-23-case-conversion-vendor-invoice-price-demo L321]
- Production sends PO emails to real vendor addresses, which is why test POs reached real suppliers. [src: 2026-10-23-case-conversion-vendor-invoice-price-demo L340]
- Two vendor POs for the same vessel are separate and are not mixed up. [src: 2026-10-23-case-conversion-vendor-invoice-price-demo L192]
- D-087 2026-10-26 Unit changes such as pack, case or kg apply only to the vendor PO. The confirmed order goes back to the client's units. [src: 2026-10-26-vendor-po-unit-change-rules L40, L44]
- Changing the unit on the vendor PO changes the quantity. [src: 2026-10-26-vendor-po-unit-change-rules L39]
- Per Preet, quantity calculation from conversions is already in place in the vendor PO view, with the new conversion to be added. [src: 2026-10-26-vendor-po-unit-change-rules L37-39]
- Admin-side items, such as the vendor PO side, can be changed to whatever USC wants. [src: 2026-10-26-vendor-po-unit-change-rules L46]
- A Vendor PO has an invoice reconciliation section; attached vendor invoices are listed there with a link to each. [src: 2026-10-29-client-invoice-cost-quantity-inventory-review L84]
- D-094 2026-11-03 Order lines filled from stock will be labelled inventory instead of showing no supplier. Deb agreed. [src: 2026-11-03-pack-choice-profitability-confirm-order-demo L302-304]
- Stock on hand is deducted before POs, for example 8.3 kg in stock leaves 11.69 to buy. [src: 2026-11-03-pack-choice-profitability-confirm-order-demo L477]
- A beef line already in stock had no vendor and no PO. [src: 2026-11-03-pack-choice-profitability-confirm-order-demo L298]
- Five POs were created from the demo order. The send-to-vendor button is disabled until the case choice is made. [src: 2026-11-03-pack-choice-profitability-confirm-order-demo L488-494]
- The vendor PO records what USC asked the supplier for. [src: 2026-11-06-vendor-invoice-auto-matching-review L56]
- D-105 2026-11-12 For a new item, pack details are typed into the vendor PO line description at purchase time, and the catalogue is filled later by Excel upload or vendor bills. [src: 2026-11-12-ocean-victory-order-stock-po-test L450-453]
- PO line prices come from the catalogue cost price, and the quotation price carries 30 percent markup on top. [src: 2026-11-12-ocean-victory-order-stock-po-test L217-219]
- Buying the largest Bangamary case sends the leftover quantity (about 20 kg) to stock. [src: 2026-11-12-ocean-victory-order-stock-po-test L233]
- The case option list already shows the quoted price on a line, which Deborah liked. [src: 2026-11-12-ocean-victory-order-stock-po-test L261]
- Changing a PO line unit to case or LBS does not convert the unit price. The price stays per kg and must be edited by hand. [src: 2026-11-12-ocean-victory-order-stock-po-test L428]
- A PO remembers edits by vendor name and item description, as vendor bills do. [src: 2026-11-12-ocean-victory-order-stock-po-test L446-448]
- From the PO screen the user can export or mail it directly. [src: 2026-11-12-ocean-victory-order-stock-po-test L456-458]
- There is no PO preview. The PO must be downloaded to be seen, and it matches the screen including vessel name and PO number. [src: 2026-11-12-ocean-victory-order-stock-po-test L460-466]
- The PO screen offers suggestions such as buying one case or two cases to cover extra quantity. [src: 2026-11-18-client-invoice-pack-descriptions-walkthrough L202]
- Changing the supplier on a PO line does not bring the new supplier's pack. The user types it. [src: 2026-12-01-real-bill-test-pack-ocado-pricesmart L34]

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
- R-174 A vendor PO line ordered by case must show the case count and the case pack (for example 24 by size), not the loose unit count. (first raised 2026-10-23, last 2026-10-23, 1 meeting) [src: 2026-10-23-case-conversion-vendor-invoice-price-demo L43]
- R-175 Show the full case pack size (for example 40 by 227 g) on the vendor PO so suppliers send the right item and USC avoids returns. (first raised 2026-10-23, last 2026-10-23, 1 meeting) [src: 2026-10-23-case-conversion-vendor-invoice-price-demo L110-112]
- R-184 Sending POs to real suppliers must be switchable off while USC tests. (first raised 2026-10-23, last 2026-10-23, 1 meeting) [src: 2026-10-23-case-conversion-vendor-invoice-price-demo L304]
- R-188 USC wants to change the unit on the vendor PO, for example to cases, even after the PO has been sent, because a vendor may only accept cases. Inferred from garbled lines. (first raised 2026-10-26, last 2026-10-26, 1 meeting) [src: 2026-10-26-vendor-po-unit-change-rules L53-56]
- R-203 The AI should exclude pack options whose cost is too high for the quoted price, and staff pick the closest of the rest. (first raised 2026-11-03, last 2026-11-03, 1 meeting) [src: 2026-11-03-pack-choice-profitability-confirm-order-demo L69]
- R-231 On vendor PO lines show the unit right after the quantity (5 kg), so staff do not misread the quantity. (first raised 2026-11-12, last 2026-11-12, 1 meeting) [src: 2026-11-12-ocean-victory-order-stock-po-test L206-208]
- R-232 Show the pack layout of each case in brackets beside the case count (for example 6 by 5 lb), so the vendor knows which case to supply. (first raised 2026-11-12, last 2026-11-12, 1 meeting) [src: 2026-11-12-ocean-victory-order-stock-po-test L290-292]
- R-233 Show the quoted price per kg beside each case option so the markup of each option can be compared. (first raised 2026-11-12, last 2026-11-12, 1 meeting) [src: 2026-11-12-ocean-victory-order-stock-po-test L250-252]

## Open
- Q-012 How to keep box notes in item text out of later POs while still sending needed pack size: strip text in brackets, or add a packing note column. (status in open.md)
- P-017 Think for a day or two about how POs treat box notes and pack size, then come back. (status in open.md)
- P-105 Add the vessel name to the PO. (status in open.md)
- P-106 Add a general remarks field for the whole PO. (status in open.md)
- Q-050 Can the same vendor get separate POs for different categories on one vessel? (transcript says 'vendor peers') (status in open.md)
- P-125 Add an optional button on the vendor PO to put all lines into cases. (status in open.md)
- Q-054 Why did the BBQ sauce line not convert to cases after the pack was set to one piece? Preet suspects a background refresh and will look. (status in open.md)
- P-142 Show the case pack size on vendor PO lines. (status in open.md)
- P-145 Turn off PO sending to real vendors while USC tests. (status in open.md)
- P-146 Look into the BBQ sauce case conversion and let USC know (transcribed as 'take that'). (status in open.md)
- P-185 Show the pack description in pounds next to the cases on the vendor PO. (status in open.md)

## History
- 2026-11-12 D-105 agreed: For a new item, pack details are typed into the vendor PO line description at purchase time, and the catalogue is fille... [src: 2026-11-12-ocean-victory-order-stock-po-test L450-453] R-231 raised: On vendor PO lines show the unit right after the quantity (5 kg), so staff do not misread the quantity. R-232 raised: Show the pack layout of each case in brackets beside the case count (for example 6 by 5 lb), so the vendor kn... R-233 raised: Show the quoted price per kg beside each case option so the markup of each option can be compared.
- 2026-11-03 D-094 agreed: Order lines filled from stock will be labelled inventory instead of showing no supplier. Deb agreed. [src: 2026-11-03-pack-choice-profitability-confirm-order-demo L302-304] R-203 raised: The AI should exclude pack options whose cost is too high for the quoted price, and staff pick the closest of...
- 2026-10-26 D-087 agreed: Unit changes such as pack, case or kg apply only to the vendor PO. The confirmed order goes back to the client's units. [src: 2026-10-26-vendor-po-unit-change-rules L40, L44] R-188 raised: USC wants to change the unit on the vendor PO, for example to cases, even after the PO has been sent, because...
- 2026-10-23 R-174 raised: A vendor PO line ordered by case must show the case count and the case pack (for example 24 by size), not the... R-175 raised: Show the full case pack size (for example 40 by 227 g) on the vendor PO so suppliers send the right item and ... R-184 raised: Sending POs to real suppliers must be switchable off while USC tests. Q-054 opened: Why did the BBQ sauce line not convert to cases after the pack was set to one piece? Preet suspects a backgro...
- 2026-10-21 R-168 raised: The system should warn USC when a supplier leaves an item off a vendor PO so USC can resource it.
- 2026-10-16 D-072 agreed: The system learns each vendor's billing unit from uploaded vendor invoices and makes POs in that unit. Lines are not al... [src: 2026-10-16-quote-to-invoice-test-walkthrough L281] D-073 agreed: Vendor PO gets an optional convert-to-cases action. It uses the vendor invoice unit where known and the master catalogu... [src: 2026-10-16-quote-to-invoice-test-walkthrough L286-296] R-148 raised: The PO should read the case packaging in the master file (for example 12 x 500 ml) and order a whole case. Q-050 opened: Can the same vendor get separate POs for different categories on one vessel? (transcript says 'vendor peers')
- 2026-10-12 R-120 raised: The vessel name, or stock if the goods are for stock, must show on the PO that goes to the vendor. R-121 raised: The vessel name must be left off the PO for a vendor that is also a ship chandler, so a per vendor choice is ... R-122 raised: A general remarks box for the whole PO, near the vessel name, in addition to the per line remarks.
- 2026-09-24 R-088 raised: The supplier and packaging data from the quote is what purchase orders are built from.
- 2026-09-22 R-075 raised: A supplier entered by hand on a quote line must be the one used when the purchase orders are made. Kaushal re...
- 2026-08-31 R-026 raised: On a PO, pre-packed goods such as macaroni need the pack size so the vendor sends the right size. R-027 raised: Meat is ordered by total weight and the supplier works out the cases, while pre-packed goods need the size br... Q-012 opened: How to keep box notes in item text out of later POs while still sending needed pack size: strip text in brack...

## Related
