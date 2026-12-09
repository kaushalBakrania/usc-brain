# items-vendor-lines

## Current state
- Suppliers send assorted items in mixed flavours (LJ Williams yoghurt: grape, cherry, strawberry, mango). USC orders "assorted yoghurt" or "assorted cookies" and does not name flavours. [src: 2026-08-03-vendor-invoice-price-list-demo L149-153, L158, L164]
- Not supported on 2026-08-03; Kaushal said the team did not yet know how to build it. [src: 2026-08-03-vendor-invoice-price-list-demo L167]
- Non-products such as 'shipping' or a vessel name appeared as items. [src: 2026-08-20-vendor-bill-units-per-case-review L386]

## Requirements
- R-001 Assorted items are one item in stock, on the client invoice and in the generator, even though supplier lines carry flavours (example: 10 vanilla, 10 chocolate, 5 other = 30 packs shown as one line). (first raised 2026-08-03, last 2026-08-03, 1 meeting) [src: 2026-08-03-vendor-invoice-price-list-demo L149-153, L158-160]
- R-016 Users must be able to delete any unwanted item, such as a shipping line. (first raised 2026-08-20, last 2026-08-20, 1 meeting) [src: 2026-08-20-vendor-bill-units-per-case-review L390]

## Open
- Q-003 OPEN How to build assorted items. P-001 OPEN Agility plan due 2026-08-04. See [open.md](../open.md).

## History
- 2026-08-20 R-016 raised: Users must be able to delete any unwanted item, such as a shipping line.
- 2026-08-03 First meeting: R-001 raised. [src: 2026-08-03-vendor-invoice-price-list-demo L149-169]

## Related
stock-ledger, client-invoice, rfq-quotation (the transcript says "equation generator" at L149 and "code generator" at L153; read as the quotation generator, unconfirmed).
