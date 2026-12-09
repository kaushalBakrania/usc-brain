# stock-ledger

## Current state
- USC wants stock visible to all staff so a colleague can see what is already in stock before buying. [src: 2026-08-03-vendor-invoice-price-list-demo L10, L18-20]
- For meat, the stockman picks cases to reach the nearest weight to the ship's quantity. [src: 2026-08-03-vendor-invoice-price-list-demo L74-78]
- Goods bought for stock (example: 200 kg of tenderloin) are pulled from stock later. [src: 2026-08-03-vendor-invoice-price-list-demo L85-87]

## Requirements
- R-004 Weight lines: cases differ in weight (9.5 to 10.1 kg), so allocate to a vessel by the actual weighed quantity; the balance stays for the next vessel (100 kg: 50.1 to one ship, 49.9 to the next). (first raised 2026-08-03, last 2026-08-03, 1 meeting) [src: 2026-08-03-vendor-invoice-price-list-demo L72-83]
- R-006 Part-case use: pull the part used (6 of 12 bottles) and leave the rest in inventory, visible to others. (first raised 2026-08-03, last 2026-08-03, 1 meeting) [src: 2026-08-03-vendor-invoice-price-list-demo L10, L18-20]
- R-007 Stock first: if stock covers a client line, assign it from stock with no vendor invoice. If stock is short (5 of 15 kg), buy the whole quantity and it enters stock. (first raised 2026-08-03, last 2026-08-03, 1 meeting) [src: 2026-08-03-vendor-invoice-price-list-demo L110-114]

## Open
- None recorded yet.

## History
- 2026-08-03 First meeting: R-004, R-006, R-007 raised. [src: 2026-08-03-vendor-invoice-price-list-demo L10-83, L110-114]

## Related
vendor-bill, client-invoice, units (not yet a page).
