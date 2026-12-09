# confirmed-order

## Current state
- Convert to order on a sent price list creates a confirmed order. Only lines with quantity above 0 carry over. [src: 2026-08-03-vendor-invoice-price-list-demo L236-242]
- It is a manual click after the client confirms by email, not automatic. [src: 2026-08-03-vendor-invoice-price-list-demo L240, L254]
- The confirmed order takes the quantities the client gave, including their changes; clicking before the client confirms would create two different confirmed orders. [src: 2026-08-03-vendor-invoice-price-list-demo L245-249]
- D-014 2026-09-04 Quote, confirmed order and vendor PO lists drop the email column and show client, vessel, category and the confirm order number instead of the quotation number. [src: 2026-09-04-case-counts-po-linking-shipserv L255, L259]
- Tidal chains the RFQ, quotation, confirmed order, vendor POs and client invoice. [src: 2026-09-04-case-counts-po-linking-shipserv L193]
- Some clients use one PO for everything and some use a separate PO per department. [src: 2026-09-04-case-counts-po-linking-shipserv L176-178]
- Kaushal says confirm order and vendor PO are done and were tried on test data; real data is with USC. [src: 2026-09-30-price-list-credit-notes-rfq-walkthrough L762]
- Once a quote is finalized, a send confirm order button appears. [src: 2026-10-12-test-quote-po-client-invoice-review L333]
- The confirm order is generated automatically from the client's email, as the quotation is. [src: 2026-10-12-test-quote-po-client-invoice-review L337]
- A manually made confirm order has a button to change quantities. [src: 2026-10-12-test-quote-po-client-invoice-review L343]
- Kaushal says confirmation is picked up from the client's reply to the quote email. [src: 2026-10-13-client-invoice-feedback-confirm-test L173]
- Kaushal says automatic confirmation from email is already in place and worked in internal tests. [src: 2026-10-13-client-invoice-feedback-confirm-test L201]
- The confirmed order view shows how many vendor POs were issued and that no invoices have come in yet. [src: 2026-10-16-quote-to-invoice-test-walkthrough L21]
- The confirm order screen lists the attached vendor POs on the left, one by one; the example order has six. [src: 2026-10-20-client-invoice-cost-and-customs-review L45]
- The confirmed order page has a Generate Vendor POs button that creates the vendor POs for the items required. [src: 2026-10-21-cost-price-order-flow-walkthrough L68]
- If the inbox does not pick up the client confirmation, staff can change the quotation status and click confirm order by hand. [src: 2026-10-21-cost-price-order-flow-walkthrough L112]
- The confirmed order has to be in the client's own units, so vendor PO unit changes are put back to client units there. [src: 2026-10-26-vendor-po-unit-change-rules L40]
- The confirmed order shows TT cost, USD cost and total cost but no selling price. [src: 2026-10-29-client-invoice-cost-quantity-inventory-review L229]
- The supplier can be changed on the confirmed order row before POs are sent. [src: 2026-10-29-client-invoice-cost-quantity-inventory-review L240]
- A change quantities button on the confirmed order shows what was quoted and the final quantity. [src: 2026-10-29-client-invoice-cost-quantity-inventory-review L241]
- After a reply is finalized in review, the order moves into confirmed orders. [src: 2026-11-03-pack-choice-profitability-confirm-order-demo L467]
- Per Deb, clients normally change the quantities on the quote and send it back as the order (wording garbled). [src: 2026-11-03-pack-choice-profitability-confirm-order-demo L392]
- A ship can have about five separate orders, worked by different staff. [src: 2026-11-06-vendor-invoice-auto-matching-review L188]
- When the client's confirmed quantities differ from the quotation, the app asks a human to Apply. [src: 2026-11-12-ocean-victory-order-stock-po-test L44]
- After Apply the quoted and ship quantities both show and can still be edited if the AI got a line wrong. [src: 2026-11-12-ocean-victory-order-stock-po-test L62]
- The quantity taken from stock can be edited, for example 3 kg from stock and 2 kg bought. [src: 2026-11-12-ocean-victory-order-stock-po-test L171-173]

## Requirements
- None recorded yet.
- R-031 Food, cabin and safety orders with different POs must link to one delivery so none is missed. (first raised 2026-09-04, last 2026-09-04, 1 meeting) [src: 2026-09-04-case-counts-po-linking-shipserv L202]
- R-032 Provision and cabin orders should follow the client's PO split. (first raised 2026-09-04, last 2026-09-04, 1 meeting) [src: 2026-09-04-case-counts-po-linking-shipserv L208]
- R-087 The confirmed order should read the supplier and packaging that were chosen on the quote. (first raised 2026-09-24, last 2026-09-24, 1 meeting) [src: 2026-09-24-quotation-price-vat-bill-status L266]
- R-143 A client email confirming a quote should turn into a confirmed order that shows in Confirmed orders. (first raised 2026-10-13, last 2026-10-13, 1 meeting) [src: 2026-10-13-client-invoice-feedback-confirm-test L186]
- R-144 Link or show side by side the separate invoices per goods category for one vessel delivery, so staff see every category for the truck. (first raised 2026-10-16, last 2026-10-16, 1 meeting) [src: 2026-10-16-quote-to-invoice-test-walkthrough L10]
- R-145 Show a status per ship at a glance: POs issued and invoices received. (first raised 2026-10-16, last 2026-10-16, 1 meeting) [src: 2026-10-16-quote-to-invoice-test-walkthrough L21-28]
- R-152 Show the vessel colour tag on confirmed orders so goods can be found in the warehouse by colour. (first raised 2026-10-16, last 2026-10-16, 1 meeting) [src: 2026-10-16-quote-to-invoice-test-walkthrough L535]
- R-183 Two food orders from the same ship with overlapping items (for example crew and guests) must stay separate. (first raised 2026-10-23, last 2026-10-23, 1 meeting) [src: 2026-10-23-case-conversion-vendor-invoice-price-demo L181-183]
- R-196 Show the USD (and TT) selling price on the confirmed order. (first raised 2026-10-29, last 2026-10-29, 1 meeting) [src: 2026-10-29-client-invoice-cost-quantity-inventory-review L224]
- R-197 Show the RFQ internal remarks on the confirmed order, for USC only, never sent by email to the supplier or client. (first raised 2026-10-29, last 2026-10-29, 1 meeting) [src: 2026-10-29-client-invoice-cost-quantity-inventory-review L248, L252]
- R-226 After changed PO quantities are applied, compare the new total (quantities times agreed unit prices) with the total on the client's PO, as a check on large orders. (first raised 2026-11-12, last 2026-11-12, 1 meeting) [src: 2026-11-12-ocean-victory-order-stock-po-test L75-79]
- R-227 Show the price of each stock option next to the quoted price in the stock step, so staff do not pick a costlier item such as colored cheddar or skin-off fish. Deborah mentions a 2 to 5 percent difference as acceptable. (first raised 2026-11-12, last 2026-11-12, 1 meeting) [src: 2026-11-12-ocean-victory-order-stock-po-test L115-117]
- R-228 Add an option to use stock alone and skip the vendor PO when stock nearly covers the order and the balance is too small to buy (4.5 kg of 5 kg). (first raised 2026-11-12, last 2026-11-12, 1 meeting) [src: 2026-11-12-ocean-victory-order-stock-po-test L176-179]

## Open
- None recorded yet.
- P-023 Remove email from the list screens and add client, vessel, category and confirm order number. (status in open.md)
- P-039 Keep building confirm order, vendor purchase order and client invoices (he also says 'four modules') while Deborah tests for about a week. (status in open.md)
- Q-045 Why did the confirmation email in the test not create a confirmed order, when internal tests did? (status in open.md)
- P-115 Check why the test confirmation email did not create a confirmed order. (status in open.md)
- Q-049 Is it feasible to link separate per-category invoices for one vessel delivery? (status in open.md)
- P-122 Look into linking per-category invoices for one vessel and the same-vendor PO question, check with Kaushal, and report back on the next call. (status in open.md)
- P-159 Add the selling price in USD and TT to the confirmed order. (status in open.md)
- P-160 Carry the RFQ internal remarks forward to the confirmed order. (status in open.md)
- P-181 Add the check that compares the recomputed PO total with the client's PO total. (status in open.md)
- P-182 Add a button to use stock alone and skip the vendor PO. (status in open.md)
- P-183 Include prices in the stock step so staff can compare stock cost with the quoted price. (status in open.md)

## History
- 2026-11-12 R-226 raised: After changed PO quantities are applied, compare the new total (quantities times agreed unit prices) with the... R-227 raised: Show the price of each stock option next to the quoted price in the stock step, so staff do not pick a costli... R-228 raised: Add an option to use stock alone and skip the vendor PO when stock nearly covers the order and the balance is...
- 2026-10-29 R-196 raised: Show the USD (and TT) selling price on the confirmed order. R-197 raised: Show the RFQ internal remarks on the confirmed order, for USC only, never sent by email to the supplier or cl...
- 2026-10-23 R-183 raised: Two food orders from the same ship with overlapping items (for example crew and guests) must stay separate.
- 2026-10-16 R-144 raised: Link or show side by side the separate invoices per goods category for one vessel delivery, so staff see ever... R-145 raised: Show a status per ship at a glance: POs issued and invoices received. R-152 raised: Show the vessel colour tag on confirmed orders so goods can be found in the warehouse by colour. Q-049 opened: Is it feasible to link separate per-category invoices for one vessel delivery?
- 2026-10-13 R-143 raised: A client email confirming a quote should turn into a confirmed order that shows in Confirmed orders. Q-045 opened: Why did the confirmation email in the test not create a confirmed order, when internal tests did?
- 2026-09-24 R-087 raised: The confirmed order should read the supplier and packaging that were chosen on the quote.
- 2026-09-04 D-014 agreed: Quote, confirmed order and vendor PO lists drop the email column and show client, vessel, category and the confirm orde... [src: 2026-09-04-case-counts-po-linking-shipserv L255, L259] R-031 raised: Food, cabin and safety orders with different POs must link to one delivery so none is missed. R-032 raised: Provision and cabin orders should follow the client's PO split.
- 2026-08-03 First meeting: convert-to-order behaviour demoed. [src: 2026-08-03-vendor-invoice-price-list-demo L236-254]

## Related
rfq-quotation.
