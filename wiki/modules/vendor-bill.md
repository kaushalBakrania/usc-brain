# vendor-bill

## Current state
- Vendor invoices are uploaded and read by AI. Row actions: refresh (reprocess), edit, delete, verify. [src: 2026-08-03-vendor-invoice-price-list-demo L136-138, L144-146]
- Upload accepts PDF and image files, not video. [src: 2026-08-03-vendor-invoice-price-list-demo L186]
- On 2026-08-03 upload did not ask where the quantity goes (D-002 changes that). [src: 2026-08-03-vendor-invoice-price-list-demo L93]
- USC puts the ship name on the vendor PO and writes the client invoice number on the physical bill. USC buys separately per ship where it can, to avoid confusion. [src: 2026-08-03-vendor-invoice-price-list-demo L12-14, L85-87, L134]
- Deborah said the vendor invoice module "captured everything" on 2026-08-03. [src: 2026-08-03-vendor-invoice-price-list-demo L173]
- D-002 2026-08-03 Upload asks inventory or vessel (one or several); any unassigned quantity goes to inventory. [src: 2026-08-03-vendor-invoice-price-list-demo L91-95, L102-103]

## Requirements
- R-003 USC wants vendor invoices linked to client invoice numbers (U0001 and up), shown both ways, so it can see where a purchase went. (first raised 2026-08-03, last 2026-08-03, 1 meeting) [src: 2026-08-03-vendor-invoice-price-list-demo L65-70, L130-134]
- R-005 One vendor invoice can feed several clients or vessels; one client can have several vendor invoices; the same vessel can have the same item on two POs (by department), kept separate. (first raised 2026-08-03, last 2026-08-03, 1 meeting) [src: 2026-08-03-vendor-invoice-price-list-demo L15-16, L27-32, L34-36]

## Open
- Q-001 OPEN Very long receipts. See [open.md](../open.md).
- P-002 OPEN Build the upload prompt (D-002). P-008 OPEN Deborah to use the module for two or three days.

## History
- 2026-08-03 First meeting: D-002 agreed; R-003, R-005 raised. [src: 2026-08-03-vendor-invoice-price-list-demo L91-103]

## Related
client-invoice, stock-ledger, ai-extraction, items-vendor-lines.
