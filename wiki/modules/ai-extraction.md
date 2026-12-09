# ai-extraction

## Current state
- Each extracted vendor invoice shows a confidence score (99% in the demo). It never reaches 100% because the AI can miss data, so a check is still needed. [src: 2026-08-03-vendor-invoice-price-list-demo L136, L139-142]
- Calculation discrepancies show a yellow warning with a verify button. Verified means quantity x unit price, extension and total were checked. [src: 2026-08-03-vendor-invoice-price-list-demo L144-147]
- Uploads are PDF and image only. [src: 2026-08-03-vendor-invoice-price-list-demo L186]

## Requirements
- None recorded yet.

## Open
- Q-001 OPEN Very long receipts. See [open.md](../open.md).

## History
- 2026-08-03 First meeting: confidence score and verify demoed. [src: 2026-08-03-vendor-invoice-price-list-demo L136-147]

## Related
vendor-bill.
