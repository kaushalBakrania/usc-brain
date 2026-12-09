# ai-extraction

## Current state
- Each extracted vendor invoice shows a confidence score (99% in the demo). It never reaches 100% because the AI can miss data, so a check is still needed. [src: 2026-08-03-vendor-invoice-price-list-demo L136, L139-142]
- Calculation discrepancies show a yellow warning with a verify button. Verified means quantity x unit price, extension and total were checked. [src: 2026-08-03-vendor-invoice-price-list-demo L144-147]
- Uploads are PDF and image only. [src: 2026-08-03-vendor-invoice-price-list-demo L186]
- The system took unit size 40 for a beef line from an 'average 40' phrase in the description. [src: 2026-08-20-vendor-bill-units-per-case-review L312]
- Pack unit and unit size are learned per item and repeat; quantity is not learned. [src: 2026-08-20-vendor-bill-units-per-case-review L487]
- Item learning depends on the same name; reordered words count as a different item. [src: 2026-08-20-vendor-bill-units-per-case-review L515-521]
- Handwritten bills are misread, for example lbs not visible. [src: 2026-08-20-vendor-bill-units-per-case-review L475]
- The Westco invoice date came out wrong for the first time in testing; Deborah corrected it. Another bill's date came out right. [src: 2026-08-20-vendor-bill-units-per-case-review L396, L419]
- A case-count field that is empty on most invoices confuses the AI extraction. [src: 2026-09-04-case-counts-po-linking-shipserv L121]
- D-018 2026-09-07 An agreed invoice format will be requested from Lawrence Marketing only, not from other suppliers. [src: 2026-09-07-master-catalogue-case-pricing-review L175]
- Lawrence usually writes the weight on the left and the box count in the centre, but one bill put the case in the quantity. [src: 2026-09-07-master-catalogue-case-pricing-review L188]
- Other suppliers are computerized and cannot easily change their invoice layout. [src: 2026-09-07-master-catalogue-case-pricing-review L197]
- The system now skips text that clearly matches a known vessel name instead of reading it as a line item. [src: 2026-09-14-bug-review-bills-returns-pricing L129]
- The vessel name line item shifted prices onto the line below on the watermelon bill. [src: 2026-09-14-bug-review-bills-returns-pricing L189]
- The invoice number was extracted wrongly on one invoice and Deborah did not notice it. [src: 2026-09-14-price-rule-keywords-pack-unit-review L90]
- Cursive handwriting on vendor bills is hard for the AI to read, so block letters are being tried. [src: 2026-09-24-quotation-price-vat-bill-status L46-48]
- On the live test the AI read item codes, total units and unit size, and flagged a tax mismatch and a missing expiry date. [src: 2026-09-24-quotation-price-vat-bill-status L501-507]
- Review refuses to confirm totals when it cannot read the bottom total figures to compare against. [src: 2026-09-25-vendor-invoice-quotation-demo-review L307]
- Lawrence's invoice gives a line total (extension) but no unit price per pound or case. [src: 2026-09-25-vendor-invoice-quotation-demo-review L318]
- A button per vendor lists all remembered items for that vendor. [src: 2026-09-25-vendor-invoice-quotation-demo-review L409]
- D-052 2026-09-30 Agility will study a batch of vendor invoices and train its model, instead of fixing vendor invoice extraction one invoice at a time. [src: 2026-09-30-price-list-credit-notes-rfq-walkthrough L190-193]
- Deborah says vendors show a discounted price without the word discount. [src: 2026-09-30-price-list-credit-notes-rfq-walkthrough L11]
- Deborah believes the Blue Waters invoices carried a subtotal. [src: 2026-09-30-price-list-credit-notes-rfq-walkthrough L14]
- Kaushal said Preet found vendor invoice extraction frustrating and Agility is working on it. [src: 2026-09-30-price-list-credit-notes-rfq-walkthrough L181]
- The crawl step takes about 6 to 7 minutes from email arrival to a generated quote. [src: 2026-10-12-test-quote-po-client-invoice-review L36]
- Preet believes support for the code-only PriceSmart bills is done and deployed. He first said he had to check. [src: 2026-10-26-vendor-po-unit-change-rules L15]
- Where the AI is not confident, the user fixes the match and the system learns from it. [src: 2026-11-03-pack-choice-profitability-confirm-order-demo L486]
- A PriceSmart item code Excel is already used in the master catalogue, so its item codes are remembered. [src: 2026-11-12-ocean-victory-order-stock-po-test L561]
- The vendor bill AI reads everything, so descriptions can differ from the catalogue and spelling errors occur. [src: 2026-11-19-bug-review-go-live-plan L452]
- The PriceSmart bill read gets codes, prices and VAT right, but item names stay empty. [src: 2026-12-01-real-bill-test-pack-ocado-pricesmart L266]
- Kaushal says the system will learn on its own which items carry VAT. [src: 2026-12-07-bill-scans-ifs-pricesmart-update L113]

## Requirements
- None recorded yet.
- R-043 The word 'case' should be taken out of the item description on Lawrence bills and placed in its own place. (first raised 2026-09-07, last 2026-09-07, 1 meeting) [src: 2026-09-07-master-catalogue-case-pricing-review L185]
- R-051 A vessel name must not become a bill line, and a wrong line must be deletable. (first raised 2026-09-14, last 2026-09-14, 1 meeting) [src: 2026-09-14-bug-review-bills-returns-pricing L129]

## Open
- Q-001 OPEN Very long receipts. See [open.md](../open.md).
- Q-016 Where should the weight and the case count go on Lawrence's invoice (left column or other column)? Preet has no definite answer yet. (status in open.md)
- P-033 Run tests to find the best invoice format for Lawrence, discuss with Kaushal, and come back with a solid answer. (status in open.md)
- P-034 Talk to Lawrence about the invoice format (inferred from the combined label 'Deborah and Jp'). (status in open.md)
- P-075 Change the code so all Lawrence invoices are read correctly once USC sends the new Lawrence bill. (status in open.md)
- P-087 Send sample vendor invoices by email, a few at a time, starting with vendors not yet in the system. (status in open.md)

## History
- 2026-09-30 D-052 agreed: Agility will study a batch of vendor invoices and train its model, instead of fixing vendor invoice extraction one invo... [src: 2026-09-30-price-list-credit-notes-rfq-walkthrough L190-193]
- 2026-09-14 R-051 raised: A vessel name must not become a bill line, and a wrong line must be deletable.
- 2026-09-07 D-018 agreed: An agreed invoice format will be requested from Lawrence Marketing only, not from other suppliers. [src: 2026-09-07-master-catalogue-case-pricing-review L175] R-043 raised: The word 'case' should be taken out of the item description on Lawrence bills and placed in its own place. Q-016 opened: Where should the weight and the case count go on Lawrence's invoice (left column or other column)? Preet has ...
- 2026-08-03 First meeting: confidence score and verify demoed. [src: 2026-08-03-vendor-invoice-price-list-demo L136-147]

## Related
vendor-bill.
