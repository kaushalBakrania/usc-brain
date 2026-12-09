# vendor-bill

## Current state
- Vendor invoices are uploaded and read by AI. Row actions: refresh (reprocess), edit, delete, verify. [src: 2026-08-03-vendor-invoice-price-list-demo L136-138, L144-146]
- Upload accepts PDF and image files, not video. [src: 2026-08-03-vendor-invoice-price-list-demo L186]
- On 2026-08-03 upload did not ask where the quantity goes (D-002 changes that). [src: 2026-08-03-vendor-invoice-price-list-demo L93]
- USC puts the ship name on the vendor PO and writes the client invoice number on the physical bill. USC buys separately per ship where it can, to avoid confusion. [src: 2026-08-03-vendor-invoice-price-list-demo L12-14, L85-87, L134]
- Deborah said the vendor invoice module "captured everything" on 2026-08-03. [src: 2026-08-03-vendor-invoice-price-list-demo L173]
- D-002 2026-08-03 Upload asks inventory or vessel (one or several); any unassigned quantity goes to inventory. [src: 2026-08-03-vendor-invoice-price-list-demo L91-95, L102-103]
- ~~D-008 2026-08-20 For the pounds supplier, Deborah will write the box count (for example 24 boxes) in the description so it follows the line.~~ REPLACED by D-012 on 2026-09-04 [src: 2026-08-20-vendor-bill-units-per-case-review L536-539]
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
- D-012 2026-09-04 Case or box counts for meat are entered manually in a separate notes field beside the item name, not inside the description and not automated; the note shows on client invoices and packing lists. [src: 2026-09-04-case-counts-po-linking-shipserv L139]
- D-013 2026-09-04 Vendor invoices get a dropdown to assign them to a client order by vessel name, so they appear on the vendor PO page. [src: 2026-09-04-case-counts-po-linking-shipserv L167, L261]
- Deborah currently types the box count next to the description in her invoice file by hand. [src: 2026-09-04-case-counts-po-linking-shipserv L74]
- Supplier bills such as Lawrence's show the box count in brackets in the center of the line. [src: 2026-09-04-case-counts-po-linking-shipserv L98]
- Handwritten supplier descriptions are misread and Deborah corrects them manually. [src: 2026-09-04-case-counts-po-linking-shipserv L148]
- Pressing save, confirm and validate shows a centered pop-up listing the problems. [src: 2026-09-04-case-counts-po-linking-shipserv L288]
- Master catalogue search by vendor invoice number exists in QA but not yet in production. [src: 2026-09-07-master-catalogue-case-pricing-review L40]
- D-020 2026-09-08 The Confirm and sync to inventory button is not shown for that supplier, so its goods never enter stock. [src: 2026-09-08-master-catalog-vegetables-pack-conversions L175-177]
- Confirm and sync to inventory adds the vendor invoice quantities into inventory. [src: 2026-09-08-master-catalog-vegetables-pack-conversions L233]
- A vendor invoice can be edited by changing quantities and pressing save. [src: 2026-09-08-master-catalog-vegetables-pack-conversions L173]
- Invoice payment status is set in Accounts, which sits just under Inventory in the menu. [src: 2026-09-08-master-catalog-vegetables-pack-conversions L187-189]
- A charge account supplier invoice means USC pays after 30 days. [src: 2026-09-08-master-catalog-vegetables-pack-conversions L182]
- The green adds up indicator shows only when all line totals match. [src: 2026-09-14-bug-review-bills-returns-pricing L65]
- The subtotal, tax, discount, shipping and grand total at the top are what the AI extracted from the bill. [src: 2026-09-14-bug-review-bills-returns-pricing L67]
- A bill too big for one photo must be split into photos and combined into one PDF. [src: 2026-09-14-bug-review-bills-returns-pricing L95]
- PriceSmart bills list item codes only. [src: 2026-09-14-bug-review-bills-returns-pricing L150]
- PriceSmart bills also have no packaging information. [src: 2026-09-14-bug-review-bills-returns-pricing L152]
- USC staff look up a PriceSmart code on the website to get the full description. [src: 2026-09-14-bug-review-bills-returns-pricing L158]
- D-030 2026-09-14 The vendor name on a vendor invoice will come from the registered Vendor list, not the extracted name. [src: 2026-09-14-price-rule-keywords-pack-unit-review L123-125]
- An invoice number can be corrected after the invoice is in inventory, and the master catalog is updated. [src: 2026-09-14-price-rule-keywords-pack-unit-review L95]
- After inventory, quantity changes are not allowed and price cannot be changed from the invoice. Cosmetic fields can be changed. [src: 2026-09-14-price-rule-keywords-pack-unit-review L97-99]
- Header fields like company name or address can be changed after inventory, but not the line calculations. [src: 2026-09-14-price-rule-keywords-pack-unit-review L176-177]
- The extracted vendor name showed as Deal Foods although the correct vendor already exists in the list. [src: 2026-09-14-price-rule-keywords-pack-unit-review L119]
- The app warns when an invoice number is already stored. [src: 2026-09-14-price-rule-keywords-pack-unit-review L130]
- A pack size change made on an invoice already in inventory does not change the master catalog. [src: 2026-09-14-price-rule-keywords-pack-unit-review L175]
- Deborah finds prices calculate right on uploaded invoices when the case pack size is stated. [src: 2026-09-14-price-rule-keywords-pack-unit-review L148]
- D-031 2026-09-17 After confirm and sync, staff can edit invoice fields that do not change prices (date, name, invoice number, email, address, item names) on the vendor invoice. Deborah agrees. [src: 2026-09-17-vendor-invoice-fixes-pricesmart-codes L76-79]
- After confirm and sync, an edited invoice and the master file conflicted and the conflicting item was not shown in the master catalog, to protect prices. [src: 2026-09-17-vendor-invoice-fixes-pricesmart-codes L88]
- A wrong units per case still passes the match check, because invoice totals match but the per-pack price is wrong. [src: 2026-09-17-vendor-invoice-fixes-pricesmart-codes L97]
- Kaushal says VAT of 12.5 is also added automatically (unit not stated). [src: 2026-09-17-vendor-invoice-fixes-pricesmart-codes L106]
- Deborah suspects an item went missing from the master file because she entered an earlier-dated invoice after a later one. [src: 2026-09-17-vendor-invoice-fixes-pricesmart-codes L201-203]
- The vendor invoice review screen with boxes to check before saving is in place and Deborah praised it. [src: 2026-09-22-quotation-picker-catalog-approval-returns L319]
- Credit notes for vendors are added to the system. [src: 2026-09-22-quotation-picker-catalog-approval-returns L331]
- Photos or PDFs can be ordered and made into one invoice PDF in the system, and all pages are calculated as one invoice. [src: 2026-09-22-quotation-picker-catalog-approval-returns L396]
- Price Smart bills carry product codes and are the main vendor bill type left to work on. [src: 2026-09-22-quotation-picker-catalog-approval-returns L365]
- D-042 2026-09-24 Charge account purchases use Not paid yet with a date and a reference note. No separate charge account status is added. [src: 2026-09-24-quotation-price-vat-bill-status L65-70]
- D-043 2026-09-24 Paid in full will accept a payment date up to one week in the future. [src: 2026-09-24-quotation-price-vat-bill-status L77-78]
- Upload takes one invoice with several page photos, not several invoices. [src: 2026-09-24-quotation-price-vat-bill-status L41]
- Payment status choices are not paid yet, paid in full and paid in part. [src: 2026-09-24-quotation-price-vat-bill-status L44]
- Paid in full does not allow a future date today. [src: 2026-09-24-quotation-price-vat-bill-status L73]
- The payment reference entered on a bill shows in accounts. [src: 2026-09-24-quotation-price-vat-bill-status L69]

## Requirements
- R-003 USC wants vendor invoices linked to client invoice numbers (U0001 and up), shown both ways, so it can see where a purchase went. (first raised 2026-08-03, last 2026-08-03, 1 meeting) [src: 2026-08-03-vendor-invoice-price-list-demo L65-70, L130-134]
- R-005 One vendor invoice can feed several clients or vessels; one client can have several vendor invoices; the same vessel can have the same item on two POs (by department), kept separate. (first raised 2026-08-03, last 2026-08-03, 1 meeting) [src: 2026-08-03-vendor-invoice-price-list-demo L15-16, L27-32, L34-36]
- R-015 A Westco vendor invoice should be left identical to the supplier's wording when uploaded; conversion to kg or packs happens later in inventory. (first raised 2026-08-20, last 2026-08-20, 1 meeting) [src: 2026-08-20-vendor-bill-units-per-case-review L252-259]
- R-020 Deborah wants staff to be able to fix unit terms at invoice upload instead of the administrator editing the master file afterwards. (first raised 2026-08-31, last 2026-08-31, 1 meeting) [src: 2026-08-31-vendor-invoice-units-meat-boxes L20]
- R-024 Deborah expected a warning to check an entry that was stored with the wrong unit, and got none. (first raised 2026-08-31, last 2026-08-31, 1 meeting) [src: 2026-08-31-vendor-invoice-units-meat-boxes L266]
- R-028 Vendor invoice assignment should offer vessel name, not only client name. (first raised 2026-09-04, last 2026-09-04, 1 meeting) [src: 2026-09-04-case-counts-po-linking-shipserv L170]
- R-035 The validation pop-up must leave the item names readable so each message can be checked without closing it. (first raised 2026-09-04, last 2026-09-04, 1 meeting) [src: 2026-09-04-case-counts-po-linking-shipserv L308]
- R-036 Show a note on the screen explaining the copy and paste keyboard shortcuts. (first raised 2026-09-04, last 2026-09-04, 1 meeting) [src: 2026-09-04-case-counts-po-linking-shipserv L324]
- R-047 At vendor invoice upload, record how it is paid (charge account, check, debit, credit card, cash) so a charge account goes straight to charge. (first raised 2026-09-08, last 2026-09-08, 1 meeting) [src: 2026-09-08-master-catalog-vegetables-pack-conversions L184-192]
- R-050 Header totals at the top right of a vendor bill should be the figures printed on the bill. (first raised 2026-09-14, last 2026-09-14, 1 meeting) [src: 2026-09-14-bug-review-bills-returns-pricing L56]
- R-052 PriceSmart bills need their item codes matched to descriptions and packaging, so these items and codes must be entered in the system. (first raised 2026-09-14, last 2026-09-14, 1 meeting) [src: 2026-09-14-bug-review-bills-returns-pricing L152]
- R-063 Staff must be able to correct non-price details (name, invoice number, item description) from the invoice update screen, with the change showing in the master file, instead of going into the master file. (first raised 2026-09-17, last 2026-09-17, 1 meeting) [src: 2026-09-17-vendor-invoice-fixes-pricesmart-codes L69-73]
- R-089 Paid in full needs a future date because cheques are often collected about a week later when nobody is in to sign. (first raised 2026-09-24, last 2026-09-24, 1 meeting) [src: 2026-09-24-quotation-price-vat-bill-status L84]
- R-090 Charge account vendors should be told apart from vendors paid when goods arrive. (first raised 2026-09-24, last 2026-09-24, 1 meeting) [src: 2026-09-24-quotation-price-vat-bill-status L54]

## Open
- Q-001 OPEN Very long receipts. See [open.md](../open.md).
- P-002 OPEN Build the upload prompt (D-002). P-008 OPEN Deborah to use the module for two or three days.
- Q-007 Does a supplier's 'average 40 kg' mean 40 kg in one case? Deborah assumed yes and had not confirmed with the supplier. (status in open.md)
- P-009 Fix the sync so a bill with empty total units is refused instead of being accepted into inventory. (status in open.md)
- P-014 Ask the handwriting supplier (Lawrence) to write in block letters. (status in open.md)
- P-019 Go through more of the system and send further findings. (status in open.md)
- P-021 Add a notes field beside the item name for case counts that shows on client invoices and packing lists. (status in open.md)
- P-022 Add the dropdown to assign vendor invoices to a vessel and show them on the vendor PO page. (status in open.md)
- P-024 Make the validation pop-up readable so items are not blurred behind it. (status in open.md)
- Q-021 Can Agility connect to the PriceSmart website so a code on a bill pulls its full description? (status in open.md)
- P-044 Send the file of PriceSmart item codes so Agility can upload it. (status in open.md)
- Q-024 Why did the system say an invoice number already existed when the invoice dates were different? Is it a bug? (status in open.md)
- P-049 Fix the bugs Deborah listed, look into the duplicate invoice number case, and go through them one by one tomorrow. (status in open.md)
- P-050 Fix the bug so the vendor name comes from the registered Vendor list. (status in open.md)
- P-052 Try the PriceSmart bill Deborah mentioned on Agility's side tomorrow. (status in open.md)
- P-053 Upload a bill (words garbled in the transcript) and show it at tomorrow's meeting. (status in open.md)
- P-054 Push the latest build to production on Friday morning, with the fixes discussed. (status in open.md)
- Q-029 Deborah raised a concern about long multi-page invoices (a store named 'Massey stores' in the transcript). The sentence is garbled and cut off by the goodbyes, and no answer was given. (status in open.md)
- P-066 Send Agility sample Price Smart invoices and the quotes. (status in open.md)

## History
- 2026-09-24 D-042 agreed: Charge account purchases use Not paid yet with a date and a reference note. No separate charge account status is added. [src: 2026-09-24-quotation-price-vat-bill-status L65-70] D-043 agreed: Paid in full will accept a payment date up to one week in the future. [src: 2026-09-24-quotation-price-vat-bill-status L77-78] R-089 raised: Paid in full needs a future date because cheques are often collected about a week later when nobody is in to ... R-090 raised: Charge account vendors should be told apart from vendors paid when goods arrive.
- 2026-09-22 Q-029 opened: Deborah raised a concern about long multi-page invoices (a store named 'Massey stores' in the transcript). Th...
- 2026-09-17 D-031 agreed: After confirm and sync, staff can edit invoice fields that do not change prices (date, name, invoice number, email, add... [src: 2026-09-17-vendor-invoice-fixes-pricesmart-codes L76-79] R-063 raised: Staff must be able to correct non-price details (name, invoice number, item description) from the invoice upd...
- 2026-09-14 D-030 agreed: The vendor name on a vendor invoice will come from the registered Vendor list, not the extracted name. [src: 2026-09-14-price-rule-keywords-pack-unit-review L123-125] Q-024 opened: Why did the system say an invoice number already existed when the invoice dates were different? Is it a bug?
- 2026-09-14 R-050 raised: Header totals at the top right of a vendor bill should be the figures printed on the bill. R-052 raised: PriceSmart bills need their item codes matched to descriptions and packaging, so these items and codes must b... Q-021 opened: Can Agility connect to the PriceSmart website so a code on a bill pulls its full description?
- 2026-09-08 D-020 agreed: The Confirm and sync to inventory button is not shown for that supplier, so its goods never enter stock. [src: 2026-09-08-master-catalog-vegetables-pack-conversions L175-177] R-047 raised: At vendor invoice upload, record how it is paid (charge account, check, debit, credit card, cash) so a charge...
- 2026-09-04 D-012 replaces D-008. [src: 2026-09-04-case-counts-po-linking-shipserv L139] D-013 agreed: Vendor invoices get a dropdown to assign them to a client order by vessel name, so they appear on the vendor PO page. [src: 2026-09-04-case-counts-po-linking-shipserv L167, L261] R-028 raised: Vendor invoice assignment should offer vessel name, not only client name. R-035 raised: The validation pop-up must leave the item names readable so each message can be checked without closing it. R-036 raised: Show a note on the screen explaining the copy and paste keyboard shortcuts.
- 2026-08-31 R-020 raised: Deborah wants staff to be able to fix unit terms at invoice upload instead of the administrator editing the m... R-024 raised: Deborah expected a warning to check an entry that was stored with the wrong unit, and got none.
- 2026-08-20 D-008 agreed: For the pounds supplier, Deborah will write the box count (for example 24 boxes) in the description so it follows the l... [src: 2026-08-20-vendor-bill-units-per-case-review L536-539] R-015 raised: A Westco vendor invoice should be left identical to the supplier's wording when uploaded; conversion to kg or... Q-007 opened: Does a supplier's 'average 40 kg' mean 40 kg in one case? Deborah assumed yes and had not confirmed with the ...
- 2026-08-03 First meeting: D-002 agreed; R-003, R-005 raised. [src: 2026-08-03-vendor-invoice-price-list-demo L91-103]

## Related
client-invoice, stock-ledger, ai-extraction, items-vendor-lines.
