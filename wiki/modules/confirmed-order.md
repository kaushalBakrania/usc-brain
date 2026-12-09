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

## Requirements
- None recorded yet.
- R-031 Food, cabin and safety orders with different POs must link to one delivery so none is missed. (first raised 2026-09-04, last 2026-09-04, 1 meeting) [src: 2026-09-04-case-counts-po-linking-shipserv L202]
- R-032 Provision and cabin orders should follow the client's PO split. (first raised 2026-09-04, last 2026-09-04, 1 meeting) [src: 2026-09-04-case-counts-po-linking-shipserv L208]
- R-087 The confirmed order should read the supplier and packaging that were chosen on the quote. (first raised 2026-09-24, last 2026-09-24, 1 meeting) [src: 2026-09-24-quotation-price-vat-bill-status L266]
- R-143 A client email confirming a quote should turn into a confirmed order that shows in Confirmed orders. (first raised 2026-10-13, last 2026-10-13, 1 meeting) [src: 2026-10-13-client-invoice-feedback-confirm-test L186]

## Open
- None recorded yet.
- P-023 Remove email from the list screens and add client, vessel, category and confirm order number. (status in open.md)
- P-039 Keep building confirm order, vendor purchase order and client invoices (he also says 'four modules') while Deborah tests for about a week. (status in open.md)
- Q-045 Why did the confirmation email in the test not create a confirmed order, when internal tests did? (status in open.md)
- P-115 Check why the test confirmation email did not create a confirmed order. (status in open.md)

## History
- 2026-10-13 R-143 raised: A client email confirming a quote should turn into a confirmed order that shows in Confirmed orders. Q-045 opened: Why did the confirmation email in the test not create a confirmed order, when internal tests did?
- 2026-09-24 R-087 raised: The confirmed order should read the supplier and packaging that were chosen on the quote.
- 2026-09-04 D-014 agreed: Quote, confirmed order and vendor PO lists drop the email column and show client, vessel, category and the confirm orde... [src: 2026-09-04-case-counts-po-linking-shipserv L255, L259] R-031 raised: Food, cabin and safety orders with different POs must link to one delivery so none is missed. R-032 raised: Provision and cabin orders should follow the client's PO split.
- 2026-08-03 First meeting: convert-to-order behaviour demoed. [src: 2026-08-03-vendor-invoice-price-list-demo L236-254]

## Related
rfq-quotation.
