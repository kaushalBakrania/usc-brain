# client-invoice

## Current state
- Client invoice numbers run U0001, U002 and up ("U for United"). [src: 2026-08-03-vendor-invoice-price-list-demo L130]
- On 2026-08-03 a client invoice did not ask where its lines come from (D-003 changes that). [src: 2026-08-03-vendor-invoice-price-list-demo L115]
- USC's worksheet marks each line with a short supplier code (MD for Massey Distribution, MT for Massey Trading). [src: 2026-08-03-vendor-invoice-price-list-demo L122]
- D-003 2026-08-03 A client invoice asks, per line, whether the item comes from stock or a purchase. [src: 2026-08-03-vendor-invoice-price-list-demo L115-118]
- Splitting into kg works only when both units per case and unit size are present. [src: 2026-08-20-vendor-bill-units-per-case-review L271]
- The box count in the item text prints on the packing list and shows with the line. [src: 2026-08-31-vendor-invoice-units-meat-boxes L413-415]
- The client invoice uses USC's invoice number and the client PO number. [src: 2026-09-04-case-counts-po-linking-shipserv L197]
- Meat is billed by weight while staff are told how many boxes to load. [src: 2026-09-04-case-counts-po-linking-shipserv L88]
- Clients track costs per vessel and keep owner costs separate from charterer costs. [src: 2026-09-04-case-counts-po-linking-shipserv L216]
- Most big clients are on charge account, but some clients pay cash or check. [src: 2026-09-08-master-catalog-vegetables-pack-conversions L196]
- Client invoice is still being built by Agility. [src: 2026-09-30-price-list-credit-notes-rfq-walkthrough L213]
- The vendor columns (Vendor 1, 2, 3) come from the POs made, so more vendors appear if the POs have more. [src: 2026-10-12-test-quote-po-client-invoice-review L485]
- The client invoice has a switch between TT dollars and USD. [src: 2026-10-12-test-quote-po-client-invoice-review L491]
- The client invoice is created automatically only after the order, the POs and the packaging are confirmed. [src: 2026-10-12-test-quote-po-client-invoice-review L531]
- A vendor cost increase after the quote does not change the selling price, which is already quoted. [src: 2026-10-12-test-quote-po-client-invoice-review L537]
- D-066 2026-10-13 The bill-to on the client invoice follows the sender of the order email (agent if the agent sent it, otherwise the owner). [src: 2026-10-13-client-invoice-feedback-confirm-test L281-282]
- D-067 2026-10-13 The client invoice PDF follows USC's current invoice format exactly. [src: 2026-10-13-client-invoice-feedback-confirm-test L319]
- D-068 2026-10-13 Invoice font is the normal size and is reduced only when a description is long. [src: 2026-10-13-client-invoice-feedback-confirm-test L323]
- The Tidal invoice PDF fits 14 lines on page one, against 25 on USC's own invoice. [src: 2026-10-13-client-invoice-feedback-confirm-test L316]
- USC invoices average about 200 lines. [src: 2026-10-13-client-invoice-feedback-confirm-test L298]
- In Tidal the More menu on the invoice has the PDF download (the invoice), the delivery slip and the packing list. [src: 2026-10-13-client-invoice-feedback-confirm-test L344]
- Page two of the Tidal invoice does not repeat the company name. [src: 2026-10-13-client-invoice-feedback-confirm-test L332]
- USC's invoice carries a terms line. Deborah says customers can take three months to pay. [src: 2026-10-13-client-invoice-feedback-confirm-test L306]
- Orders reach USC through a catering company or through a local agent in Trinidad. [src: 2026-10-13-client-invoice-feedback-confirm-test L258]
- The foreign owner pays the local agent in US dollars and the agent pays USC in US dollars. [src: 2026-10-13-client-invoice-feedback-confirm-test L272]
- Some clients have no PO, though anyone given credit should have one. [src: 2026-10-13-client-invoice-feedback-confirm-test L292]
- D-075 2026-10-16 Kaushal agreed the client invoice should bill the correct delivered amount, such as 12 bottles for a full case, not the amount first asked. [src: 2026-10-16-quote-to-invoice-test-walkthrough L478-481]
- The client invoice showed a negative markup of 74 percent on pork sausage. [src: 2026-10-16-quote-to-invoice-test-walkthrough L368]
- Cost shows in USD only; the TT price display is in development. [src: 2026-10-16-quote-to-invoice-test-walkthrough L406]
- Cost is currently taken from the master catalogue, not the vendor invoice. The change is built but not pushed. [src: 2026-10-16-quote-to-invoice-test-walkthrough L448-452]
- A single USC client invoice can have about 200 items. [src: 2026-10-19-partial-deliveries-and-demo-scheduling L17]
- Today Deborah sends one total invoice after delivery is complete, not per partial delivery. [src: 2026-10-19-partial-deliveries-and-demo-scheduling L23]
- Even when slips are partial, the invoice includes everything in one invoice, in the same format. [src: 2026-10-19-partial-deliveries-and-demo-scheduling L19]
- D-077 2026-10-20 Markup is not changed automatically when cost changes. Staff review the selling price themselves, mainly when a different pack size was bought. [src: 2026-10-20-client-invoice-cost-and-customs-review L218-219]
- D-078 2026-10-20 Client invoice cost comes from the actual vendor invoice and updates automatically so profitability is correct, with a flag when markup falls below 30%. [src: 2026-10-20-client-invoice-cost-and-customs-review L218]
- The client invoice shows TT dollar prices. [src: 2026-10-20-client-invoice-cost-and-customs-review L96]
- The client invoice has a quote information block comparing the quoted price with the vendor invoice price. [src: 2026-10-20-client-invoice-cost-and-customs-review L100]
- The client invoice cost source showed 'cost from PO' and had not picked up the vendor invoice cost in the demo. [src: 2026-10-20-client-invoice-cost-and-customs-review L155]
- A price below the 30% markup is flagged as needing review. [src: 2026-10-20-client-invoice-cost-and-customs-review L218]
- The client invoice and the delivery slip each have a separate page for customs expense. [src: 2026-10-20-client-invoice-cost-and-customs-review L262]
- Printed invoices show the currency, US dollars in the example. [src: 2026-10-20-client-invoice-cost-and-customs-review L113]

## Requirements
- R-002 The client invoice worksheet shows, per line, whether it came from stock or which vendor (short supplier code), so USC can trace quality problems back to a supplier. (first raised 2026-08-03, last 2026-08-03, 1 meeting) [src: 2026-08-03-vendor-invoice-price-list-demo L120-124]
- R-013 Clients are billed in kg: pull part of a stock line (70 kg of 100 kg) into the client invoice and keep the balance in stock. (first raised 2026-08-20, last 2026-08-20, 1 meeting) [src: 2026-08-20-vendor-bill-units-per-case-review L274]
- R-017 Description notes such as 24 boxes should carry through to the client invoice to help packers and the vessel. (first raised 2026-08-20, last 2026-08-20, 1 meeting) [src: 2026-08-20-vendor-bill-units-per-case-review L567-569]
- R-025 The box count per line must reach the client invoice and packing list so stock staff can pull the boxes for each ship. (first raised 2026-08-31, last 2026-09-07, 3 meetings) [src: 2026-08-31-vendor-invoice-units-meat-boxes L416; 2026-09-04-case-counts-po-linking-shipserv L136; 2026-09-07-master-catalogue-case-pricing-review L160]
- R-029 The client PO number must appear on the client invoice. (first raised 2026-09-04, last 2026-09-04, 1 meeting) [src: 2026-09-04-case-counts-po-linking-shipserv L196]
- R-030 Several client POs for the same vessel, client and delivery date each need their own separate invoice. (first raised 2026-09-04, last 2026-09-04, 1 meeting) [src: 2026-09-04-case-counts-po-linking-shipserv L184]
- R-033 Additional items after an invoice is shipped should be billable as a separate invoice under the same PO. (first raised 2026-09-04, last 2026-09-04, 1 meeting) [src: 2026-09-04-case-counts-po-linking-shipserv L206]
- R-081 JP wants the USC logo on the generated documents (inferred: quotations and client invoices). (first raised 2026-09-22, last 2026-09-22, 1 meeting) [src: 2026-09-22-quotation-picker-catalog-approval-returns L382]
- R-107 Client credit notes must flow to accounts receivable. (first raised 2026-09-30, last 2026-09-30, 1 meeting) [src: 2026-09-30-price-list-credit-notes-rfq-walkthrough L579-580]
- R-123 Show the TT dollar cost price per unit, and let the user enter a TT dollar price that converts to USD and recalculates the markup when a substitute is bought. (first raised 2026-10-12, last 2026-10-12, 1 meeting) [src: 2026-10-12-test-quote-po-client-invoice-review L504-508]
- R-124 Show on each client invoice line which size or pack the cost price refers to. (first raised 2026-10-12, last 2026-10-12, 1 meeting) [src: 2026-10-12-test-quote-po-client-invoice-review L470-474]
- R-125 Allow changing unit of measure, unit size, cost and selling price on a line when a substitute item is bought. (first raised 2026-10-12, last 2026-10-12, 1 meeting) [src: 2026-10-12-test-quote-po-client-invoice-review L514-520]
- R-126 The client invoice should use the actual cost from the vendor invoices uploaded for that purchase, not the master catalog cost, so the final profit margin per vessel and delivery is correct. (first raised 2026-10-12, last 2026-10-16, 2 meetings) [src: 2026-10-12-test-quote-po-client-invoice-review L614, L617, L622; 2026-10-16-quote-to-invoice-test-walkthrough L448]
- R-127 Undo and redo for changes on the right-hand side of the client invoice. (first raised 2026-10-12, last 2026-10-12, 1 meeting) [src: 2026-10-12-test-quote-po-client-invoice-review L560]
- R-128 Show the quoted unit of measure, quoted selling price and client remarks as read-only information below the price calculation. (first raised 2026-10-13, last 2026-10-13, 1 meeting) [src: 2026-10-13-client-invoice-feedback-confirm-test L46-48]
- R-129 The quoted selling price is not editable by staff by default. It must be editable when the item bought differs from the item quoted. (first raised 2026-10-13, last 2026-10-13, 1 meeting) [src: 2026-10-13-client-invoice-feedback-confirm-test L18, L26]
- R-130 Staff enter the cost price in TT dollars and the US cost price is calculated at the exchange rate, not typed. (first raised 2026-10-13, last 2026-10-16, 2 meetings) [src: 2026-10-13-client-invoice-feedback-confirm-test L22; 2026-10-16-quote-to-invoice-test-walkthrough L454]
- R-131 Show a percent sign on the markup box and label the US dollar price 'selling price', so staff do not mix up cost, markup and price. (first raised 2026-10-13, last 2026-10-13, 1 meeting) [src: 2026-10-13-client-invoice-feedback-confirm-test L42]
- R-132 Show description and packing next to each line in the invoice review list. (first raised 2026-10-13, last 2026-10-13, 1 meeting) [src: 2026-10-13-client-invoice-feedback-confirm-test L222]
- R-134 Print the owner's name and the owner's address together on the invoice. (first raised 2026-10-13, last 2026-10-13, 1 meeting) [src: 2026-10-13-client-invoice-feedback-confirm-test L256]
- R-135 Staff must know who is paying, and the invoice should show the payer. (first raised 2026-10-13, last 2026-10-13, 1 meeting) [src: 2026-10-13-client-invoice-feedback-confirm-test L274, L286]
- R-136 Show the purchase order number on the invoice. (first raised 2026-10-13, last 2026-10-13, 1 meeting) [src: 2026-10-13-client-invoice-feedback-confirm-test L290]
- R-137 Repeat invoice number, PO number and company header on every page. (first raised 2026-10-13, last 2026-10-13, 1 meeting) [src: 2026-10-13-client-invoice-feedback-confirm-test L304, L332]
- R-138 Show balance carried forward at the end of a page and brought forward at the start of the next. The master signs every page. (first raised 2026-10-13, last 2026-10-13, 1 meeting) [src: 2026-10-13-client-invoice-feedback-confirm-test L300-302]
- R-139 Put the USC logo on the invoice. (first raised 2026-10-13, last 2026-10-13, 1 meeting) [src: 2026-10-13-client-invoice-feedback-confirm-test L258]
- R-140 Allow narrower unit and quantity columns to give description more room, aiming for 25 lines per page. (first raised 2026-10-13, last 2026-10-13, 1 meeting) [src: 2026-10-13-client-invoice-feedback-confirm-test L326]
- R-157 The client invoice must cover everything in the order as one invoice, in the same format, regardless of partial deliveries. (first raised 2026-10-19, last 2026-10-19, 1 meeting) [src: 2026-10-19-partial-deliveries-and-demo-scheduling L19]
- R-158 The invoice must show the currency, mostly US dollars, including on the printed version. (first raised 2026-10-20, last 2026-10-20, 1 meeting) [src: 2026-10-20-client-invoice-cost-and-customs-review L111]
- R-159 When the vendor invoice is pulled into the client invoice, the cost price in TT dollars should come from that vendor invoice. (first raised 2026-10-20, last 2026-10-20, 1 meeting) [src: 2026-10-20-client-invoice-cost-and-customs-review L193]
- R-160 Each vessel's client invoice must use the cost from that vessel's own vendor invoice, even if another vessel bought the same item the same day at a different price. (first raised 2026-10-20, last 2026-10-20, 1 meeting) [src: 2026-10-20-client-invoice-cost-and-customs-review L215]
- R-162 When a different pack is bought than quoted, staff must be able to change the unit to pounds and keep the selling price per pound. (first raised 2026-10-20, last 2026-10-20, 1 meeting) [src: 2026-10-20-client-invoice-cost-and-customs-review L241]
- R-163 A pack note must be writable in the description or packing details, for example one tin equals 6 lb and 8 tins supplied. (first raised 2026-10-20, last 2026-10-20, 1 meeting) [src: 2026-10-20-client-invoice-cost-and-customs-review L245]
- R-164 Staff must review selling price and cost price when a substitute item was bought. (first raised 2026-10-20, last 2026-10-20, 1 meeting) [src: 2026-10-20-client-invoice-cost-and-customs-review L223]
- R-165 Give an option per invoice to put customs on a separate page or inside the invoice, since food clients get discounts and hardware clients do not. (first raised 2026-10-20, last 2026-10-20, 1 meeting) [src: 2026-10-20-client-invoice-cost-and-customs-review L291]

## Open
- Q-002 OPEN How vendor invoice assignment shows in client invoice quantities. See [open.md](../open.md).
- P-002 OPEN Build the stock-or-purchase prompt (D-003). P-003 OPEN Ayushi to explain tomorrow.
- Q-006 Can the client invoice change a line stored by case into kg? Kaushal was not sure, then said as he understands it charging per kg works when units per case and unit size exist. (status in open.md)
- P-011 Check whether the client invoice can change a case line into kg. (status in open.md)
- P-067 Show Agility USC's standard client invoice with items so the format can be built. (status in open.md)
- P-092 Finish client invoices first, then build the accounts for client invoices. (status in open.md)
- Q-044 Does the client invoice cost price come from the master catalog or from the vendor invoices Deborah uploads? Kaushal did not answer directly. (status in open.md)
- P-107 Show the actual cost and the actual margin per vessel on the client invoice. (status in open.md)
- P-108 Add undo and redo to the client invoice. (status in open.md)
- Q-047 How to fit the logo, page header and a three line description while keeping 25 lines per page? (status in open.md)
- P-116 Configure the client invoice PDF from the sample invoices Deborah sent. (status in open.md)
- P-117 Work out how header, logo and long descriptions fit on a page, and ask if questions come up. (status in open.md)
- P-128 Finish the client invoice with cost from the vendor invoice price and TT shown next to USD, then build the delivery slip options. (status in open.md)
- Q-051 How should the system handle items that are out of stock where a different pack size or brand is bought? Deborah wants this looked at after the cost price fix. (status in open.md)
- P-132 Look into making the client invoice cost update automatically once the vendor invoice arrives. (status in open.md)
- P-134 Fix the invoice cost price and add the changes discussed, then message USC on WhatsApp to schedule a call. (status in open.md)

## History
- 2026-10-20 D-077 agreed: Markup is not changed automatically when cost changes. Staff review the selling price themselves, mainly when a differe... [src: 2026-10-20-client-invoice-cost-and-customs-review L218-219] D-078 agreed: Client invoice cost comes from the actual vendor invoice and updates automatically so profitability is correct, with a ... [src: 2026-10-20-client-invoice-cost-and-customs-review L218] R-158 raised: The invoice must show the currency, mostly US dollars, including on the printed version. R-159 raised: When the vendor invoice is pulled into the client invoice, the cost price in TT dollars should come from that... R-160 raised: Each vessel's client invoice must use the cost from that vessel's own vendor invoice, even if another vessel ... R-162 raised: When a different pack is bought than quoted, staff must be able to change the unit to pounds and keep the sel... R-163 raised: A pack note must be writable in the description or packing details, for example one tin equals 6 lb and 8 tin... R-164 raised: Staff must review selling price and cost price when a substitute item was bought. R-165 raised: Give an option per invoice to put customs on a separate page or inside the invoice, since food clients get di... Q-051 opened: How should the system handle items that are out of stock where a different pack size or brand is bought? Debo...
- 2026-10-19 R-157 raised: The client invoice must cover everything in the order as one invoice, in the same format, regardless of parti...
- 2026-10-16 D-075 agreed: Kaushal agreed the client invoice should bill the correct delivered amount, such as 12 bottles for a full case, not the... [src: 2026-10-16-quote-to-invoice-test-walkthrough L478-481]
- 2026-10-13 D-066 agreed: The bill-to on the client invoice follows the sender of the order email (agent if the agent sent it, otherwise the owne... [src: 2026-10-13-client-invoice-feedback-confirm-test L281-282] D-067 agreed: The client invoice PDF follows USC's current invoice format exactly. [src: 2026-10-13-client-invoice-feedback-confirm-test L319] D-068 agreed: Invoice font is the normal size and is reduced only when a description is long. [src: 2026-10-13-client-invoice-feedback-confirm-test L323] R-128 raised: Show the quoted unit of measure, quoted selling price and client remarks as read-only information below the p... R-129 raised: The quoted selling price is not editable by staff by default. It must be editable when the item bought differ... R-130 raised: Staff enter the cost price in TT dollars and the US cost price is calculated at the exchange rate, not typed. R-131 raised: Show a percent sign on the markup box and label the US dollar price 'selling price', so staff do not mix up c... R-132 raised: Show description and packing next to each line in the invoice review list. R-134 raised: Print the owner's name and the owner's address together on the invoice. R-135 raised: Staff must know who is paying, and the invoice should show the payer. R-136 raised: Show the purchase order number on the invoice. R-137 raised: Repeat invoice number, PO number and company header on every page. R-138 raised: Show balance carried forward at the end of a page and brought forward at the start of the next. The master si... R-139 raised: Put the USC logo on the invoice. R-140 raised: Allow narrower unit and quantity columns to give description more room, aiming for 25 lines per page. Q-047 opened: How to fit the logo, page header and a three line description while keeping 25 lines per page?
- 2026-10-12 R-123 raised: Show the TT dollar cost price per unit, and let the user enter a TT dollar price that converts to USD and rec... R-124 raised: Show on each client invoice line which size or pack the cost price refers to. R-125 raised: Allow changing unit of measure, unit size, cost and selling price on a line when a substitute item is bought. R-126 raised: The client invoice should use the actual cost from the vendor invoices uploaded for that purchase, not the ma... R-127 raised: Undo and redo for changes on the right-hand side of the client invoice. Q-044 opened: Does the client invoice cost price come from the master catalog or from the vendor invoices Deborah uploads? ...
- 2026-09-30 R-107 raised: Client credit notes must flow to accounts receivable.
- 2026-09-22 R-081 raised: JP wants the USC logo on the generated documents (inferred: quotations and client invoices).
- 2026-09-04 R-029 raised: The client PO number must appear on the client invoice. R-030 raised: Several client POs for the same vessel, client and delivery date each need their own separate invoice. R-033 raised: Additional items after an invoice is shipped should be billable as a separate invoice under the same PO.
- 2026-08-31 R-025 raised: The box count per line must reach the client invoice and packing list so stock staff can pull the boxes for e...
- 2026-08-20 R-013 raised: Clients are billed in kg: pull part of a stock line (70 kg of 100 kg) into the client invoice and keep the ba... R-017 raised: Description notes such as 24 boxes should carry through to the client invoice to help packers and the vessel. Q-006 opened: Can the client invoice change a line stored by case into kg? Kaushal was not sure, then said as he understand...
- 2026-08-03 First meeting: D-003 agreed; R-002 raised. [src: 2026-08-03-vendor-invoice-price-list-demo L115-124]

## Related
vendor-bill (R-003 link), stock-ledger (R-007), rfq-quotation.
