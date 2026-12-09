# items-vendor-lines

## Current state
- Suppliers send assorted items in mixed flavours (LJ Williams yoghurt: grape, cherry, strawberry, mango). USC orders "assorted yoghurt" or "assorted cookies" and does not name flavours. [src: 2026-08-03-vendor-invoice-price-list-demo L149-153, L158, L164]
- Not supported on 2026-08-03; Kaushal said the team did not yet know how to build it. [src: 2026-08-03-vendor-invoice-price-list-demo L167]
- Non-products such as 'shipping' or a vessel name appeared as items. [src: 2026-08-20-vendor-bill-units-per-case-review L386]
- D-011 2026-08-31 The same item in different packaging is kept as separate rows, and the quotation generator shows the other packaging as an option. [src: 2026-08-31-vendor-invoice-units-meat-boxes L220]
- The French fries conversion (one case equals four pieces, one piece equals 2 kg) was picked up from the invoice entry into the master catalog. [src: 2026-08-31-vendor-invoice-units-meat-boxes L127]
- A correction made in the master catalog changes the master file and the inventory prices. [src: 2026-08-31-vendor-invoice-units-meat-boxes L338]
- A pork item had a price of 27.5 in the master catalog but no unit. [src: 2026-08-31-vendor-invoice-units-meat-boxes L381]
- The master catalog can be sorted by last updated, newest first. [src: 2026-09-04-case-counts-po-linking-shipserv L341]
- The tick box on each master catalog row selects items for export and price lists. [src: 2026-09-04-case-counts-po-linking-shipserv L435]
- The same item from the same supplier updates the existing entry's price rather than creating a duplicate. [src: 2026-09-04-case-counts-po-linking-shipserv L475]
- Category and subcategory are empty on all catalogue items. [src: 2026-09-04-case-counts-po-linking-shipserv L445]
- The catalogue has a per-case price column and a per-pack per-kg price column. [src: 2026-09-04-case-counts-po-linking-shipserv L423]
- D-016 2026-09-07 The master catalogue keeps one row per supplier per item, with the latest date. Same supplier, item and price is shown once; different suppliers get separate rows. [src: 2026-09-07-master-catalogue-case-pricing-review L137]
- D-017 2026-09-07 Box counts are removed from master catalogue item names and kept in a separate field. [src: 2026-09-07-master-catalogue-case-pricing-review L47]
- The master catalogue currently holds about 463 items. [src: 2026-09-07-master-catalogue-case-pricing-review L130]
- The master catalogue shows a case price without VAT and with VAT. [src: 2026-09-07-master-catalogue-case-pricing-review L117]
- Rows last updated on 3 September show stale unit dropdown prices; rows from 7 September are correct per pack, kg and lb. [src: 2026-09-07-master-catalogue-case-pricing-review L126]
- Box counts are meant to stay out of the master catalogue and be limited to packing list style documents (rest of the line is garbled). [src: 2026-09-07-master-catalogue-case-pricing-review L52]
- The master catalog no longer lists multiple entries for the same vendor. [src: 2026-09-08-master-catalog-vegetables-pack-conversions L16]
- The master catalog item edit page shows per case, per dozen and per piece prices at the very bottom. [src: 2026-09-08-master-catalog-vegetables-pack-conversions L113-115]
- The master catalogue has a packaging column to the right, next to the case prices. [src: 2026-09-14-bug-review-bills-returns-pricing L125]
- Per kg, pound, liter and gallon price columns exist. [src: 2026-09-14-bug-review-bills-returns-pricing L135]
- Produce prices from bills are kept in the master file so Agility can see price movement. [src: 2026-09-14-bug-review-bills-returns-pricing L213]
- Produce prices change daily, while other items change about every two to four months. [src: 2026-09-14-bug-review-bills-returns-pricing L217]
- Item memory stores the pack unit per vendor item, so the fix is needed only once. [src: 2026-09-14-price-rule-keywords-pack-unit-review L197]
- Item memory has a screen listing the items saved per vendor, shown for Albrosco. [src: 2026-09-14-price-rule-keywords-pack-unit-review L207]
- Albrosco invoices give CS counts with no unit size, so Deborah enters sizes herself. [src: 2026-09-14-price-rule-keywords-pack-unit-review L178]
- The DNM price list is uploaded to the master catalog every month. [src: 2026-09-14-price-rule-keywords-pack-unit-review L14]
- D-032 2026-09-17 No pack price column is added to the vendor screen. Item memory instead stores the latest price per unit size and per pack and compares at each sync, with the screen unchanged. Deborah agrees. [src: 2026-09-17-vendor-invoice-fixes-pricesmart-codes L126-130]
- D-035 2026-09-17 PriceSmart prices come from vendor invoices, not fetched on each RFQ. Agility only maps the PriceSmart item code and description to the item. [src: 2026-09-17-vendor-invoice-fixes-pricesmart-codes L244-248]
- Item memory does not store prices at the moment. [src: 2026-09-17-vendor-invoice-fixes-pricesmart-codes L116]
- USC buys from PriceSmart as a supplier but gets no credit and pays cash or card. [src: 2026-09-17-vendor-invoice-fixes-pricesmart-codes L233]
- USC gave Agility an Excel list of the items bought at PriceSmart in the last two months. Deborah expects 10 to 15 missing items to be entered manually. [src: 2026-09-17-vendor-invoice-fixes-pricesmart-codes L235-237]
- PriceSmart carries items such as whole chicken and beef that USC does not buy there. [src: 2026-09-17-vendor-invoice-fixes-pricesmart-codes L244]
- Preet says PriceSmart has a public API. [src: 2026-09-17-vendor-invoice-fixes-pricesmart-codes L220]
- D-038 2026-09-22 Items added from a quote line wait in pending review. Anything that affects a price or adds to the master catalog is reviewed by an admin first. [src: 2026-09-22-quotation-picker-catalog-approval-returns L180, L198]
- D-039 2026-09-22 One master catalog, not a separate quotes section. Each price shows its source (historical quotation or vendor invoice) and its date. [src: 2026-09-22-quotation-picker-catalog-approval-returns L220]
- Historical quote rows pulled from invoices often lack case packaging, price and supplier, per Kaushal. [src: 2026-09-22-quotation-picker-catalog-approval-returns L50]
- Price rows show their source and a date, for example a historical quotation made on a given day. [src: 2026-09-22-quotation-picker-catalog-approval-returns L232]
- A quote item with no catalog match always gets a fuzzy match suggestion. [src: 2026-09-22-quotation-picker-catalog-approval-returns L272]
- Uploaded invoice data (case packaging and the like) feeds the master catalog. [src: 2026-09-24-quotation-price-vat-bill-status L507]
- Actual bought prices from uploaded invoices are the correct prices for the master catalog. [src: 2026-09-24-quotation-price-vat-bill-status L382]
- For PriceSmart the item code is shown and the item name is set the first time, then remembered. [src: 2026-09-25-vendor-invoice-quotation-demo-review L450]
- The master catalogue stores only a VAT yes or no, not the VAT rate. [src: 2026-09-25-vendor-invoice-quotation-demo-review L243]
- A quote price can be edited through the catalogue link and its source set to manual. [src: 2026-09-25-vendor-invoice-quotation-demo-review L719]
- D-053 2026-09-30 New vendors without invoices are created with fake emails; the fake email is replaced when the first real invoice from that vendor arrives. [src: 2026-09-30-price-list-credit-notes-rfq-walkthrough L128-133]
- The master catalogue on production holds 1809 items. [src: 2026-09-30-price-list-credit-notes-rfq-walkthrough L103]
- Example price mismatch: case price 319 with unit price 53; Kaushal says case price per unit should be 39 (Deborah worked it as 319 divided by 8). [src: 2026-09-30-price-list-credit-notes-rfq-walkthrough L52-58]
- New vendors created without invoices include Camacho Brothers, Associative Brands Limited and LJ Williams. [src: 2026-09-30-price-list-credit-notes-rfq-walkthrough L126, L133]
- Placeholder vendor emails use a local.invalid address. [src: 2026-09-30-price-list-credit-notes-rfq-walkthrough L131]
- About 20 to 30 items in the live quote have no price in Tidal's catalogue yet. [src: 2026-10-05-live-rfq-ifs-pricing-plan L85]

## Requirements
- R-001 Assorted items are one item in stock, on the client invoice and in the generator, even though supplier lines carry flavours (example: 10 vanilla, 10 chocolate, 5 other = 30 packs shown as one line). (first raised 2026-08-03, last 2026-08-03, 1 meeting) [src: 2026-08-03-vendor-invoice-price-list-demo L149-153, L158-160]
- R-016 Users must be able to delete any unwanted item, such as a shipping line. (first raised 2026-08-20, last 2026-08-20, 1 meeting) [src: 2026-08-20-vendor-bill-units-per-case-review L390]
- R-037 Deborah wants to see all items from one vendor invoice together in the master catalog without checking each item. (first raised 2026-09-04, last 2026-09-07, 2 meetings) [src: 2026-09-04-case-counts-po-linking-shipserv L362; 2026-09-07-master-catalogue-case-pricing-review L36]
- R-038 Catalogue items need categories (chicken, beef, pork, deli, dairy, cheese) so price lists can be built by category. (first raised 2026-09-04, last 2026-09-04, 1 meeting) [src: 2026-09-04-case-counts-po-linking-shipserv L438]
- R-040 Box counts must not appear in the master catalogue. (first raised 2026-09-07, last 2026-09-07, 1 meeting) [src: 2026-09-07-master-catalogue-case-pricing-review L51]
- R-041 In the master catalogue the case, pound and kg choice must show the correct price for what an RFQ asks. (first raised 2026-09-07, last 2026-09-07, 1 meeting) [src: 2026-09-07-master-catalogue-case-pricing-review L122]
- R-044 Freeze the item name column in the master catalog so it stays visible while scrolling right. (first raised 2026-09-08, last 2026-09-08, 1 meeting) [src: 2026-09-08-master-catalog-vegetables-pack-conversions L62]
- R-053 Show packaging in the master catalogue so users do not open each item. (first raised 2026-09-14, last 2026-09-14, 2 meetings) [src: 2026-09-14-bug-review-bills-returns-pricing L121; 2026-09-14-price-rule-keywords-pack-unit-review L82]
- R-058 A generic keyword (for example instant noodles) should group different brands and packs of the same product. (first raised 2026-09-14, last 2026-09-14, 1 meeting) [src: 2026-09-14-price-rule-keywords-pack-unit-review L57-63]
- R-059 If a vendor's monthly prices are unchanged, USC wants to keep the current price list for the next month without a new upload. (first raised 2026-09-14, last 2026-09-14, 1 meeting) [src: 2026-09-14-price-rule-keywords-pack-unit-review L14]
- R-064 Staff need a pack price reference so they notice when a pack price is wrong even though bill totals match. (first raised 2026-09-17, last 2026-09-17, 1 meeting) [src: 2026-09-17-vendor-invoice-fixes-pricesmart-codes L97]
- R-067 PriceSmart prices should come from the uploaded bills into the master catalog. (first raised 2026-09-17, last 2026-09-17, 1 meeting) [src: 2026-09-17-vendor-invoice-fixes-pricesmart-codes L231]
- R-068 Deborah wants the PriceSmart item code kept against the item for when it is bought again. The wording is garbled. (first raised 2026-09-17, last 2026-09-17, 1 meeting) [src: 2026-09-17-vendor-invoice-fixes-pricesmart-codes L237]
- R-077 The master catalog must be as accurate as possible. Deborah says this is the most important thing. (first raised 2026-09-22, last 2026-09-22, 1 meeting) [src: 2026-09-22-quotation-picker-catalog-approval-returns L237]
- R-078 A catalog price that came from a quote should be replaced by the real price once the purchase invoice is uploaded (Deborah, with 'probably'). (first raised 2026-09-22, last 2026-09-22, 1 meeting) [src: 2026-09-22-quotation-picker-catalog-approval-returns L241]
- R-091 Review entries for items that were not bought should be kept so another ship can reuse them next month. (first raised 2026-09-24, last 2026-09-24, 1 meeting) [src: 2026-09-24-quotation-price-vat-bill-status L410]
- R-100 Catalogue prices follow the most recent invoice price for every vendor, PriceSmart included, so prices are eventually set from invoices. (first raised 2026-09-25, last 2026-09-25, 1 meeting) [src: 2026-09-25-vendor-invoice-quotation-demo-review L748]

## Open
- Q-003 OPEN How to build assorted items. P-001 OPEN Agility plan due 2026-08-04. See [open.md](../open.md).
- Q-011 Were the pork loin and pork breast entries (unit and box mixed) calculated correctly in the master catalog? Deborah asked Agility to check. (status in open.md)
- Q-014 How will master catalog items get categories when vendor invoices carry none? (status in open.md)
- P-025 Allow searching the master catalog by vendor invoice number. (status in open.md)
- P-026 Look into the case price showing the pound price and the French fries entries, and update the Google sheet with the answers. (status in open.md)
- P-029 Send Agility a sample price list showing how items are categorized. (status in open.md)
- P-032 Make the bug button, separate boxes column and invoice number search visible to USC by the next morning. (status in open.md)
- Q-020 When a re-uploaded cost is the same, does anything move into previous cost? Deborah was unsure. (status in open.md)
- P-042 Upload more items to see how previous cost behaves. (status in open.md)
- Q-022 For a non produce item such as ketchup, does a bill or return slip update the item price? Preet asked for watermelon and ketchup. Deborah's reply for ketchup is garbled in the transcript. (status in open.md)
- P-051 Add the case column Deborah asked for. (status in open.md)
- P-056 Make item memory store the latest price per unit and per pack, to flag large price differences at sync. (status in open.md)
- P-057 Build an API flow that fetches prices for certain items from PriceSmart and adds them to the catalog with the keyword price mark. (status in open.md)
- Q-028 Kaushal asked whether to remove the historical quote data pulled from the invoices USC gave, because it is not clean enough. No answer was given in the meeting. (status in open.md)
- P-062 Add a button on the quote line to add a new item to the master catalog, which goes to an admin for approval. (status in open.md)
- Q-030 Can the pack size be entered once from the Review page when a price is approved? Kaushal answered that Review shows only what changed, and the conversion is added in the master catalog afterwards. (status in open.md)
- P-073 Send the PriceSmart item list with codes once he has added the remaining items. (status in open.md)
- Q-033 For the 20 items with mismatched prices, is the case price or the unit price correct? JP thinks it is a simple input error and is checking. (status in open.md)
- P-085 Review the 20 items with mismatched case and unit prices and say which is right. (status in open.md)
- P-086 Update the prices for the 20 items once USC reviews them. (status in open.md)

## History
- 2026-09-30 D-053 agreed: New vendors without invoices are created with fake emails; the fake email is replaced when the first real invoice from ... [src: 2026-09-30-price-list-credit-notes-rfq-walkthrough L128-133] Q-033 opened: For the 20 items with mismatched prices, is the case price or the unit price correct? JP thinks it is a simpl...
- 2026-09-25 R-100 raised: Catalogue prices follow the most recent invoice price for every vendor, PriceSmart included, so prices are ev...
- 2026-09-24 R-091 raised: Review entries for items that were not bought should be kept so another ship can reuse them next month. Q-030 opened: Can the pack size be entered once from the Review page when a price is approved? Kaushal answered that Review...
- 2026-09-22 D-038 agreed: Items added from a quote line wait in pending review. Anything that affects a price or adds to the master catalog is re... [src: 2026-09-22-quotation-picker-catalog-approval-returns L180, L198] D-039 agreed: One master catalog, not a separate quotes section. Each price shows its source (historical quotation or vendor invoice)... [src: 2026-09-22-quotation-picker-catalog-approval-returns L220] R-077 raised: The master catalog must be as accurate as possible. Deborah says this is the most important thing. R-078 raised: A catalog price that came from a quote should be replaced by the real price once the purchase invoice is uplo... Q-028 opened: Kaushal asked whether to remove the historical quote data pulled from the invoices USC gave, because it is no...
- 2026-09-17 D-032 agreed: No pack price column is added to the vendor screen. Item memory instead stores the latest price per unit size and per p... [src: 2026-09-17-vendor-invoice-fixes-pricesmart-codes L126-130] D-035 agreed: PriceSmart prices come from vendor invoices, not fetched on each RFQ. Agility only maps the PriceSmart item code and de... [src: 2026-09-17-vendor-invoice-fixes-pricesmart-codes L244-248] R-064 raised: Staff need a pack price reference so they notice when a pack price is wrong even though bill totals match. R-067 raised: PriceSmart prices should come from the uploaded bills into the master catalog. R-068 raised: Deborah wants the PriceSmart item code kept against the item for when it is bought again. The wording is garb...
- 2026-09-14 R-058 raised: A generic keyword (for example instant noodles) should group different brands and packs of the same product. R-059 raised: If a vendor's monthly prices are unchanged, USC wants to keep the current price list for the next month witho...
- 2026-09-14 R-053 raised: Show packaging in the master catalogue so users do not open each item. Q-022 opened: For a non produce item such as ketchup, does a bill or return slip update the item price? Preet asked for wat...
- 2026-09-08 R-044 raised: Freeze the item name column in the master catalog so it stays visible while scrolling right. Q-020 opened: When a re-uploaded cost is the same, does anything move into previous cost? Deborah was unsure.
- 2026-09-07 D-016 agreed: The master catalogue keeps one row per supplier per item, with the latest date. Same supplier, item and price is shown ... [src: 2026-09-07-master-catalogue-case-pricing-review L137] D-017 agreed: Box counts are removed from master catalogue item names and kept in a separate field. [src: 2026-09-07-master-catalogue-case-pricing-review L47] R-040 raised: Box counts must not appear in the master catalogue. R-041 raised: In the master catalogue the case, pound and kg choice must show the correct price for what an RFQ asks.
- 2026-09-04 R-037 raised: Deborah wants to see all items from one vendor invoice together in the master catalog without checking each i... R-038 raised: Catalogue items need categories (chicken, beef, pork, deli, dairy, cheese) so price lists can be built by cat... Q-014 opened: How will master catalog items get categories when vendor invoices carry none?
- 2026-08-31 D-011 agreed: The same item in different packaging is kept as separate rows, and the quotation generator shows the other packaging as... [src: 2026-08-31-vendor-invoice-units-meat-boxes L220] Q-011 opened: Were the pork loin and pork breast entries (unit and box mixed) calculated correctly in the master catalog? D...
- 2026-08-20 R-016 raised: Users must be able to delete any unwanted item, such as a shipping line.
- 2026-08-03 First meeting: R-001 raised. [src: 2026-08-03-vendor-invoice-price-list-demo L149-169]

## Related
stock-ledger, client-invoice, rfq-quotation (the transcript says "equation generator" at L149 and "code generator" at L153; read as the quotation generator, unconfirmed).
