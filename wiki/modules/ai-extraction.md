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

## Requirements
- None recorded yet.

## Open
- Q-001 OPEN Very long receipts. See [open.md](../open.md).

## History
- 2026-08-03 First meeting: confidence score and verify demoed. [src: 2026-08-03-vendor-invoice-price-list-demo L136-147]

## Related
vendor-bill.
