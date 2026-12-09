# stock-ledger

## Current state
- USC wants stock visible to all staff so a colleague can see what is already in stock before buying. [src: 2026-08-03-vendor-invoice-price-list-demo L10, L18-20]
- For meat, the stockman picks cases to reach the nearest weight to the ship's quantity. [src: 2026-08-03-vendor-invoice-price-list-demo L74-78]
- Goods bought for stock (example: 200 kg of tenderloin) are pulled from stock later. [src: 2026-08-03-vendor-invoice-price-list-demo L85-87]
- D-009 2026-08-20 For meat, the exact billed weight (38.7 kg), not the nominal 40 kg, goes into inventory. [src: 2026-08-20-vendor-bill-units-per-case-review L314-315]
- A line of 5 cases of 15 kg shows in inventory as 75 kg and 5 cases. [src: 2026-08-20-vendor-bill-units-per-case-review L417-418]
- Received goods are marked with color stickers and name tags before cold storage. [src: 2026-09-04-case-counts-po-linking-shipserv L67]
- D-019 2026-09-08 Items from the vegetable supplier (transcribed as Dylan Martinez, DM vegetables) are assigned straight to a ship and bypass inventory. [src: 2026-09-08-master-catalog-vegetables-pack-conversions L156-160]
- Meat can be stored; Deborah gave its shelf life as about 2 years, as transcribed, against a week or two for vegetables. [src: 2026-09-08-master-catalog-vegetables-pack-conversions L148]
- A receipt of 8 when 7 arrived would make stock look higher than the physical count. [src: 2026-09-14-bug-review-bills-returns-pricing L200]
- The total units on the invoice line is what goes into stock. [src: 2026-09-17-vendor-invoice-fixes-pricesmart-codes L111]
- D-054 2026-09-30 Once stock is in inventory the quantity is locked; to change it, make a vendor return. [src: 2026-09-30-price-list-credit-notes-rfq-walkthrough L478-481]
- D-059 2026-10-05 Pantry and ship chandlery stock will be kept as two separate inventories. Deborah agreed. [src: 2026-10-05-live-rfq-ifs-pricing-plan L25-26]
- Inventory today mixes vendor invoice stock with pantry items that arrive through the pantry API without invoices. [src: 2026-10-05-live-rfq-ifs-pricing-plan L147]
- Inventory is zero after the data was cleared. [src: 2026-10-12-test-quote-po-client-invoice-review L600]
- Extra units from a full case go to stock; JP expects 6 mustard in stock after the upload and Kaushal said yes. [src: 2026-10-16-quote-to-invoice-test-walkthrough L362-367]
- Bottles left over after a broken case stay in inventory. [src: 2026-10-21-cost-price-order-flow-walkthrough L141]
- A new confirmed order checks inventory first. [src: 2026-10-21-cost-price-order-flow-walkthrough L144]
- Confirming a vendor invoice adds its items to inventory. [src: 2026-10-21-cost-price-order-flow-walkthrough L153]
- Inventory takes the price from the vendor invoice that was just confirmed. [src: 2026-10-23-case-conversion-vendor-invoice-price-demo L210]
- D-089 2026-10-29 Case conversion changes are allowed but apply only to goods that come in later, not to stock already in inventory. Deborah agreed. [src: 2026-10-29-client-invoice-cost-quantity-inventory-review L187-188]
- Uploading a vendor invoice and syncing it puts the goods into inventory in cases with their units. [src: 2026-10-29-client-invoice-cost-quantity-inventory-review L171]
- Changing a case conversion in the master catalogue leaves inventory out of line with the bill. [src: 2026-10-29-client-invoice-cost-quantity-inventory-review L171-173]
- Inventory work is on hold pending a decision on case conversion changes. [src: 2026-10-29-client-invoice-cost-quantity-inventory-review L175]
- Confirming the vendor invoices syncs them to inventory. [src: 2026-11-03-pack-choice-profitability-confirm-order-demo L548]
- USC has no inventory system; stock is held physically. [src: 2026-11-06-vendor-invoice-auto-matching-review L164]
- Stock value before VAT is shown for today and at each month end. [src: 2026-11-09-supplier-bill-matching-test-plan L146-147]
- The full inventory demo has not been given yet. [src: 2026-11-09-supplier-bill-matching-test-plan L145]
- The purchase cost is remembered for stock because each purchase has its supplier invoice. [src: 2026-11-09-supplier-bill-matching-test-plan L155]
- The stock check covers only USC inventory today. The pantry inventory will be checked once it is live. [src: 2026-11-12-ocean-victory-order-stock-po-test L163]
- When a case is broken to fill a smaller order, the remaining fish goes into USC stock. [src: 2026-11-18-client-invoice-pack-descriptions-walkthrough L244]
- D-110 2026-11-19 Stock keeps a separate entry per box, each with its own weight; the item total is the sum. [src: 2026-11-19-bug-review-go-live-plan L173-175, L186-188]
- USC does not know its stock quantities today. [src: 2026-11-19-bug-review-go-live-plan L38]
- Small quantities can be served from stock when USC knows it has them; large ones are bought. [src: 2026-11-19-bug-review-go-live-plan L58]
- One delivery can contain boxes of the same item with different weights. [src: 2026-11-19-bug-review-go-live-plan L175]
- One speaker says the system already keeps such lines separate (speaker unclear, label Deborah). [src: 2026-11-19-bug-review-go-live-plan L187]
- The ship chandler inventory lists items currently in USC's warehouse; confirm and sync now updates the existing row. [src: 2026-11-27-inbox-invoice-packs-ifs-pricing L127]
- Uploading and confirming a vendor invoice with sync adds the goods to inventory, and Kaushal says this is already done. [src: 2026-12-07-bill-scans-ifs-pricesmart-update L242]
- USC stock only appears after the vendor invoice is uploaded, confirmed and synced. [src: 2026-12-07-bill-scans-ifs-pricesmart-update L244]

## Requirements
- R-004 Weight lines: cases differ in weight (9.5 to 10.1 kg), so allocate to a vessel by the actual weighed quantity; the balance stays for the next vessel (100 kg: 50.1 to one ship, 49.9 to the next). (first raised 2026-08-03, last 2026-08-03, 1 meeting) [src: 2026-08-03-vendor-invoice-price-list-demo L72-83]
- R-006 Part-case use: pull the part used (6 of 12 bottles) and leave the rest in inventory, visible to others. (first raised 2026-08-03, last 2026-08-03, 1 meeting) [src: 2026-08-03-vendor-invoice-price-list-demo L10, L18-20]
- R-007 Stock first: if stock covers a client line, assign it from stock with no vendor invoice. If stock is short (5 of 15 kg), buy the whole quantity and it enters stock. (first raised 2026-08-03, last 2026-08-03, 1 meeting) [src: 2026-08-03-vendor-invoice-price-list-demo L110-114]
- R-012 Inventory should show both the number of cases and the kg in stock. (first raised 2026-08-20, last 2026-08-20, 1 meeting) [src: 2026-08-20-vendor-bill-units-per-case-review L106]
- R-046 Vegetables are not kept in stock; they must be assigned to a ship. (first raised 2026-09-08, last 2026-09-08, 1 meeting) [src: 2026-09-08-master-catalog-vegetables-pack-conversions L154]
- R-049 Stock must not show goods USC did not physically receive (7 on hand, not 8). (first raised 2026-09-14, last 2026-09-14, 1 meeting) [src: 2026-09-14-bug-review-bills-returns-pricing L200]
- R-108 Pantry purchases must be kept separate from ship chandlery stock. (first raised 2026-10-05, last 2026-10-05, 1 meeting) [src: 2026-10-05-live-rfq-ifs-pricing-plan L150]
- R-151 Allow moving goods from one vessel to another vessel and replacing them later. (first raised 2026-10-16, last 2026-10-16, 1 meeting) [src: 2026-10-16-quote-to-invoice-test-walkthrough L488]
- R-208 A pick list of items to take from inventory, to hand to the stock man. (first raised 2026-11-03, last 2026-11-03, 1 meeting) [src: 2026-11-03-pack-choice-profitability-confirm-order-demo L305]
- R-220 Inventory should be basic stock in and out, tracked by which vessel it went to. (first raised 2026-11-06, last 2026-11-06, 1 meeting) [src: 2026-11-06-vendor-invoice-auto-matching-review L164-166]
- R-224 Stock must keep the price it was bought at so a special price can be used on a later client invoice. (first raised 2026-11-09, last 2026-11-09, 1 meeting) [src: 2026-11-09-supplier-bill-matching-test-plan L152]
- R-225 USC wants a list of the main items in stock with their quantities. (first raised 2026-11-09, last 2026-11-09, 1 meeting) [src: 2026-11-09-supplier-bill-matching-test-plan L150]
- R-249 Stock must let the stock man pick one specific box by weight, and a single box can be returned. (first raised 2026-11-19, last 2026-11-19, 1 meeting) [src: 2026-11-19-bug-review-go-live-plan L162-163]
- R-250 When quoting, USC wants to see how much stock it has so it can use stock instead of buying. (first raised 2026-11-19, last 2026-11-19, 1 meeting) [src: 2026-11-19-bug-review-go-live-plan L44]
- R-292 USC stock must stay separate from pantry stock. (first raised 2026-12-07, last 2026-12-07, 1 meeting) [src: 2026-12-07-bill-scans-ifs-pricesmart-update L243]

## Open
- None recorded yet.
- P-038 Build the vegetable supplier rule: goods assigned straight to a ship, no inventory sync. (status in open.md)
- P-041 Put vegetables through the system to see how the direct-to-ship flow works. (status in open.md)
- Q-048 How should stock and POs handle goods taken from other vessels' stock to cover a late delivery: a transfer, or buying back? (status in open.md)
- P-124 Look at how to handle goods borrowed between vessels and get back to Deborah. (status in open.md)
- P-161 Finish the inventory module, expected next week (stated as 'should'). (status in open.md)
- Q-064 How will inventory connect to the invoices? Deborah wants it shown on its own when that part is built. (status in open.md)
- P-171 Show Deborah how inventory connects to the invoices when that part is reached. (status in open.md)
- Q-066 What does 'stock in and stock out by hand' mean? Kaushal said it needs the inventory demo first. (status in open.md)
- P-178 Give USC a demo of the inventory. (status in open.md)

## History
- 2026-12-07 R-292 raised: USC stock must stay separate from pantry stock.
- 2026-11-19 D-110 agreed: Stock keeps a separate entry per box, each with its own weight; the item total is the sum. [src: 2026-11-19-bug-review-go-live-plan L173-175, L186-188] R-249 raised: Stock must let the stock man pick one specific box by weight, and a single box can be returned. R-250 raised: When quoting, USC wants to see how much stock it has so it can use stock instead of buying.
- 2026-11-09 R-224 raised: Stock must keep the price it was bought at so a special price can be used on a later client invoice. R-225 raised: USC wants a list of the main items in stock with their quantities. Q-066 opened: What does 'stock in and stock out by hand' mean? Kaushal said it needs the inventory demo first.
- 2026-11-06 R-220 raised: Inventory should be basic stock in and out, tracked by which vessel it went to. Q-064 opened: How will inventory connect to the invoices? Deborah wants it shown on its own when that part is built.
- 2026-11-03 R-208 raised: A pick list of items to take from inventory, to hand to the stock man.
- 2026-10-29 D-089 agreed: Case conversion changes are allowed but apply only to goods that come in later, not to stock already in inventory. Debo... [src: 2026-10-29-client-invoice-cost-quantity-inventory-review L187-188]
- 2026-10-16 R-151 raised: Allow moving goods from one vessel to another vessel and replacing them later. Q-048 opened: How should stock and POs handle goods taken from other vessels' stock to cover a late delivery: a transfer, o...
- 2026-10-05 D-059 agreed: Pantry and ship chandlery stock will be kept as two separate inventories. Deborah agreed. [src: 2026-10-05-live-rfq-ifs-pricing-plan L25-26] R-108 raised: Pantry purchases must be kept separate from ship chandlery stock.
- 2026-09-30 D-054 agreed: Once stock is in inventory the quantity is locked; to change it, make a vendor return. [src: 2026-09-30-price-list-credit-notes-rfq-walkthrough L478-481]
- 2026-09-14 R-049 raised: Stock must not show goods USC did not physically receive (7 on hand, not 8).
- 2026-09-08 D-019 agreed: Items from the vegetable supplier (transcribed as Dylan Martinez, DM vegetables) are assigned straight to a ship and by... [src: 2026-09-08-master-catalog-vegetables-pack-conversions L156-160] R-046 raised: Vegetables are not kept in stock; they must be assigned to a ship.
- 2026-08-20 D-009 agreed: For meat, the exact billed weight (38.7 kg), not the nominal 40 kg, goes into inventory. [src: 2026-08-20-vendor-bill-units-per-case-review L314-315] R-012 raised: Inventory should show both the number of cases and the kg in stock.
- 2026-08-03 First meeting: R-004, R-006, R-007 raised. [src: 2026-08-03-vendor-invoice-price-list-demo L10-83, L110-114]

## Related
vendor-bill, client-invoice, units (not yet a page).
