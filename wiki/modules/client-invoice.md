# client-invoice

## Current state
- Client invoice numbers run U0001, U002 and up ("U for United"). [src: 2026-08-03-vendor-invoice-price-list-demo L130]
- On 2026-08-03 a client invoice did not ask where its lines come from (D-003 changes that). [src: 2026-08-03-vendor-invoice-price-list-demo L115]
- USC's worksheet marks each line with a short supplier code (MD for Massey Distribution, MT for Massey Trading). [src: 2026-08-03-vendor-invoice-price-list-demo L122]
- D-003 2026-08-03 A client invoice asks, per line, whether the item comes from stock or a purchase. [src: 2026-08-03-vendor-invoice-price-list-demo L115-118]

## Requirements
- R-002 The client invoice worksheet shows, per line, whether it came from stock or which vendor (short supplier code), so USC can trace quality problems back to a supplier. (first raised 2026-08-03, last 2026-08-03, 1 meeting) [src: 2026-08-03-vendor-invoice-price-list-demo L120-124]

## Open
- Q-002 OPEN How vendor invoice assignment shows in client invoice quantities. See [open.md](../open.md).
- P-002 OPEN Build the stock-or-purchase prompt (D-003). P-003 OPEN Ayushi to explain tomorrow.

## History
- 2026-08-03 First meeting: D-003 agreed; R-002 raised. [src: 2026-08-03-vendor-invoice-price-list-demo L115-124]

## Related
vendor-bill (R-003 link), stock-ledger (R-007), rfq-quotation.
