# vendor-bill

## Current state
- Vendor invoices are uploaded and read by AI. Row actions: refresh (reprocess), edit, delete, verify. [src: 2026-08-03-vendor-invoice-price-list-demo L136-138, L144-146]
- Upload accepts PDF and image files, not video. [src: 2026-08-03-vendor-invoice-price-list-demo L186]
- On 2026-08-03 upload did not ask where the quantity goes (D-002 changes that). [src: 2026-08-03-vendor-invoice-price-list-demo L93]
- USC puts the ship name on the vendor PO and writes the client invoice number on the physical bill. USC buys separately per ship where it can, to avoid confusion. [src: 2026-08-03-vendor-invoice-price-list-demo L12-14, L85-87, L134]
- Deborah said the vendor invoice module "captured everything" on 2026-08-03. [src: 2026-08-03-vendor-invoice-price-list-demo L173]
- D-002 2026-08-03 Upload asks inventory or vessel (one or several); any unassigned quantity goes to inventory. [src: 2026-08-03-vendor-invoice-price-list-demo L91-95, L102-103]
- D-008 2026-08-20 For the pounds supplier, Deborah will write the box count (for example 24 boxes) in the description so it follows the line. [src: 2026-08-20-vendor-bill-units-per-case-review L536-539]
- Confirm and sync to inventory is refused when total units is empty, and the error lists the reasons. [src: 2026-08-20-vendor-bill-units-per-case-review L40]
- The tested build still accepted a sync with empty units per case; Kaushal said it should not. [src: 2026-08-20-vendor-bill-units-per-case-review L54]
- After sync, the sync button does not appear on edit; the change is made but not yet on Deborah's system. [src: 2026-08-20-vendor-bill-units-per-case-review L80]
- French fries were billed by case (14 cases) with no pack size on the invoice; Deborah knows it is 10 kg per case, so the size must be written in. [src: 2026-08-20-vendor-bill-units-per-case-review L587-588]
- Vendor invoices use item memory to remember unit and pack settings per item. [src: 2026-08-31-vendor-invoice-units-meat-boxes L40]
- Edited fields shown in blue are saved to item memory automatically, no extra save step. [src: 2026-08-31-vendor-invoice-units-meat-boxes L147-149]
- An invoice already synced shows as already stocked and is not added to inventory again. [src: 2026-08-31-vendor-invoice-units-meat-boxes L79]
- Two different PDFs with the same invoice number are flagged as duplicate by invoice number. [src: 2026-08-31-vendor-invoice-units-meat-boxes L103]
- Item name text does not change prices. Quantities, units per case, total units and unit price do. [src: 2026-08-31-vendor-invoice-units-meat-boxes L421]
- For the French fries line the vendor invoice did not show the packing, so Deborah entered the packing by hand. [src: 2026-08-31-vendor-invoice-units-meat-boxes L118]

## Requirements
- R-003 USC wants vendor invoices linked to client invoice numbers (U0001 and up), shown both ways, so it can see where a purchase went. (first raised 2026-08-03, last 2026-08-03, 1 meeting) [src: 2026-08-03-vendor-invoice-price-list-demo L65-70, L130-134]
- R-005 One vendor invoice can feed several clients or vessels; one client can have several vendor invoices; the same vessel can have the same item on two POs (by department), kept separate. (first raised 2026-08-03, last 2026-08-03, 1 meeting) [src: 2026-08-03-vendor-invoice-price-list-demo L15-16, L27-32, L34-36]
- R-015 A Westco vendor invoice should be left identical to the supplier's wording when uploaded; conversion to kg or packs happens later in inventory. (first raised 2026-08-20, last 2026-08-20, 1 meeting) [src: 2026-08-20-vendor-bill-units-per-case-review L252-259]
- R-020 Deborah wants staff to be able to fix unit terms at invoice upload instead of the administrator editing the master file afterwards. (first raised 2026-08-31, last 2026-08-31, 1 meeting) [src: 2026-08-31-vendor-invoice-units-meat-boxes L20]
- R-024 Deborah expected a warning to check an entry that was stored with the wrong unit, and got none. (first raised 2026-08-31, last 2026-08-31, 1 meeting) [src: 2026-08-31-vendor-invoice-units-meat-boxes L266]

## Open
- Q-001 OPEN Very long receipts. See [open.md](../open.md).
- P-002 OPEN Build the upload prompt (D-002). P-008 OPEN Deborah to use the module for two or three days.
- Q-007 Does a supplier's 'average 40 kg' mean 40 kg in one case? Deborah assumed yes and had not confirmed with the supplier. (status in open.md)
- P-009 Fix the sync so a bill with empty total units is refused instead of being accepted into inventory. (status in open.md)
- P-014 Ask the handwriting supplier (Lawrence) to write in block letters. (status in open.md)
- P-019 Go through more of the system and send further findings. (status in open.md)

## History
- 2026-08-31 R-020 raised: Deborah wants staff to be able to fix unit terms at invoice upload instead of the administrator editing the m... R-024 raised: Deborah expected a warning to check an entry that was stored with the wrong unit, and got none.
- 2026-08-20 D-008 agreed: For the pounds supplier, Deborah will write the box count (for example 24 boxes) in the description so it follows the l... [src: 2026-08-20-vendor-bill-units-per-case-review L536-539] R-015 raised: A Westco vendor invoice should be left identical to the supplier's wording when uploaded; conversion to kg or... Q-007 opened: Does a supplier's 'average 40 kg' mean 40 kg in one case? Deborah assumed yes and had not confirmed with the ...
- 2026-08-03 First meeting: D-002 agreed; R-003, R-005 raised. [src: 2026-08-03-vendor-invoice-price-list-demo L91-103]

## Related
client-invoice, stock-ledger, ai-extraction, items-vendor-lines.
