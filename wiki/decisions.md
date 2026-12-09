# Decisions

## rfq-quotation
- D-001 2026-08-03 The client view of a price list shows the selling price only. No price-with-VAT column and no mention of VAT. [src: 2026-08-03-vendor-invoice-price-list-demo L215, L219-221, L228-229]
- D-027 2026-09-14 Quotes for produce use the monthly price list, not the latest bill price. Bill prices of produce are still kept in the master file to track price changes. [src: 2026-09-14-bug-review-bills-returns-pricing L213, L219]
- D-028 2026-09-14 Quotes for vegetables from DNM use the last updated price, not the cheaper one. A newly uploaded price list replaces the price. [src: 2026-09-14-price-rule-keywords-pack-unit-review L19-20]
- D-029 2026-09-14 When several brands share one keyword, the quote uses the last updated price rather than the cheapest. Deborah agreed with 'I think last updated'. [src: 2026-09-14-price-rule-keywords-pack-unit-review L68-71]
- ~~D-036 2026-09-22 The supplier column and the catalog icon dropdown on the quote line are merged into one dropdown.~~ REPLACED by D-044 on 2026-09-24 [src: 2026-09-22-quotation-picker-catalog-approval-returns L275-277]
- D-037 2026-09-22 The ship's item name and the requested quantity from the RFQ stay as received. A catalog pick no longer overwrites the name. [src: 2026-09-22-quotation-picker-catalog-approval-returns L249]
- D-040 2026-09-22 Category and subcategory are removed from the merged dropdown and the needed fields are added. Deborah said they are not needed there. [src: 2026-09-22-quotation-picker-catalog-approval-returns L279, L302]
- D-041 2026-09-22 The number of price options stays next to the item so users can see how many options exist. [src: 2026-09-22-quotation-picker-catalog-approval-returns L282]
- D-044 2026-09-24 The supplier dropdown on the quotation line is removed. The line shows only what was picked through the master catalog search. [src: 2026-09-24-quotation-price-vat-bill-status L321-323]
- D-046 2026-09-24 Next priority: make the quotation fetch master catalog price, packaging and supplier correctly. [src: 2026-09-24-quotation-price-vat-bill-status L273-274]
- D-047 2026-09-25 The pack (for example 25 by 1 kg) goes into the client-visible remarks automatically, only on quote lines priced by case, box or pack, not on lines priced per kg. Staff can delete it. [src: 2026-09-25-vendor-invoice-quotation-demo-review L496-498, L541-546]
- D-048 2026-09-25 Quotes get an extra internal profit line that excludes the transport amount, so the real profit is visible. [src: 2026-09-25-vendor-invoice-quotation-demo-review L655-658, L679-683]
- D-049 2026-09-25 The quote keeps the transport amount that was added (for example 100 USD) so it can be seen later. It showed as zero after reopening. [src: 2026-09-25-vendor-invoice-quotation-demo-review L665-669]
- D-050 2026-09-25 The quote profit figure is labelled as profit against the cost price. The margin stays as the percent against the selling price. [src: 2026-09-25-vendor-invoice-quotation-demo-review L603-609]
- D-051 2026-09-25 Amounts in USD on the quote are labelled USD so staff do not read them as TT amounts. [src: 2026-09-25-vendor-invoice-quotation-demo-review L561-566]
- D-058 2026-10-05 The two Friday test quotes will be small, around 40 to 50 lines, not the 203 line quote. [src: 2026-10-05-live-rfq-ifs-pricing-plan L305-307]

## vendor-bill
- D-002 2026-08-03 Vendor invoice upload asks whether the goods go to inventory or to a vessel, and for a vessel whether one or several. Any quantity not assigned to a vessel goes to inventory. [src: 2026-08-03-vendor-invoice-price-list-demo L91-95, L102-103]
- ~~D-008 2026-08-20 For the pounds supplier, Deborah will write the box count (for example 24 boxes) in the description so it follows the line.~~ REPLACED by D-012 on 2026-09-04 [src: 2026-08-20-vendor-bill-units-per-case-review L536-539]
- D-012 2026-09-04 Case or box counts for meat are entered manually in a separate notes field beside the item name, not inside the description and not automated; the note shows on client invoices and packing lists. [src: 2026-09-04-case-counts-po-linking-shipserv L139]
- D-013 2026-09-04 Vendor invoices get a dropdown to assign them to a client order by vessel name, so they appear on the vendor PO page. [src: 2026-09-04-case-counts-po-linking-shipserv L167, L261]
- D-020 2026-09-08 The Confirm and sync to inventory button is not shown for that supplier, so its goods never enter stock. [src: 2026-09-08-master-catalog-vegetables-pack-conversions L175-177]
- D-030 2026-09-14 The vendor name on a vendor invoice will come from the registered Vendor list, not the extracted name. [src: 2026-09-14-price-rule-keywords-pack-unit-review L123-125]
- D-031 2026-09-17 After confirm and sync, staff can edit invoice fields that do not change prices (date, name, invoice number, email, address, item names) on the vendor invoice. Deborah agrees. [src: 2026-09-17-vendor-invoice-fixes-pricesmart-codes L76-79]
- D-042 2026-09-24 Charge account purchases use Not paid yet with a date and a reference note. No separate charge account status is added. [src: 2026-09-24-quotation-price-vat-bill-status L65-70]
- D-043 2026-09-24 Paid in full will accept a payment date up to one week in the future. [src: 2026-09-24-quotation-price-vat-bill-status L77-78]
- D-061 2026-10-12 The price-change alert threshold will be 25 percent instead of the current level above 100 percent. Kaushal also floated different thresholds per category. [src: 2026-10-12-test-quote-po-client-invoice-review L176-177]
- D-063 2026-10-12 For now a purchase with no vendor bill is entered by hand as a client invoice line, not as a vendor invoice. Custom or manual vendor bills wait until the core flow works. [src: 2026-10-12-test-quote-po-client-invoice-review L390-392, L397, L400]
- D-098 2026-11-06 Automation first: Agility automates what it can and a human intervenes only when the match fails; Deborah agrees. [src: 2026-11-06-vendor-invoice-auto-matching-review L105-108]
- D-109 2026-11-19 Admins get an override to continue when a vendor bill total does not match; the system asks for a reason and USC keeps a note. [src: 2026-11-19-bug-review-go-live-plan L148-152]
- D-120 2026-12-01 Ocado Foods and Ocado Distribution stay separate vendors, and scanned vendor invoices will be used to teach the system which is which. [src: 2026-12-01-real-bill-test-pack-ocado-pricesmart L171, L174]

## client-invoice
- D-003 2026-08-03 A client invoice asks, per line, whether the item comes from stock or from a purchase. [src: 2026-08-03-vendor-invoice-price-list-demo L115-118]
- D-066 2026-10-13 The bill-to on the client invoice follows the sender of the order email (agent if the agent sent it, otherwise the owner). [src: 2026-10-13-client-invoice-feedback-confirm-test L281-282]
- D-067 2026-10-13 The client invoice PDF follows USC's current invoice format exactly. [src: 2026-10-13-client-invoice-feedback-confirm-test L319]
- D-068 2026-10-13 Invoice font is the normal size and is reduced only when a description is long. [src: 2026-10-13-client-invoice-feedback-confirm-test L323]
- D-075 2026-10-16 Kaushal agreed the client invoice should bill the correct delivered amount, such as 12 bottles for a full case, not the amount first asked. [src: 2026-10-16-quote-to-invoice-test-walkthrough L478-481]
- D-077 2026-10-20 Markup is not changed automatically when cost changes. Staff review the selling price themselves, mainly when a different pack size was bought. [src: 2026-10-20-client-invoice-cost-and-customs-review L218-219]
- D-078 2026-10-20 Client invoice cost comes from the actual vendor invoice and updates automatically so profitability is correct, with a flag when markup falls below 30%. [src: 2026-10-20-client-invoice-cost-and-customs-review L218]
- D-085 2026-10-23 Items no vendor can supply are deleted by hand from the client invoice; the system does not delete them. [src: 2026-10-23-case-conversion-vendor-invoice-price-demo L359-360]
- D-092 2026-11-03 Edits will save automatically and the save button is replaced by an undo button. Deb agreed. [src: 2026-11-03-pack-choice-profitability-confirm-order-demo L240-241]
- D-095 2026-11-03 The case count (17 cases of milk) will show on the client invoice through remarks carried forward from the quotation. [src: 2026-11-03-pack-choice-profitability-confirm-order-demo L583-584]
- D-096 2026-11-06 Agility confirms it works from vendor invoices, which Deborah asked for, rather than from the PO. [src: 2026-11-06-vendor-invoice-auto-matching-review L61]
- ~~D-103 2026-11-12 Deborah will decide at client invoice stage whether extra goods from a full case go to the client or to stock.~~ REPLACED by D-106 on 2026-11-18 [src: 2026-11-12-ocean-victory-order-stock-po-test L281-286]
- D-106 2026-11-18 When a whole case exceeds the ordered quantity, the extra is not sent to USC stock. The whole case is sent to the client and the invoice quantity is edited up. [src: 2026-11-18-client-invoice-pack-descriptions-walkthrough L197]
- D-107 2026-11-18 The notice about extra quantity is replaced by a suggestion on the line that staff accept or reject, with the description added, as on the PO screen. [src: 2026-11-18-client-invoice-pack-descriptions-walkthrough L200-205]
- D-108 2026-11-18 No automatic pack math for whole-fish cases. Staff enter the weighed quantity and pieces by hand, and Kaushal adds an entry button on the line. [src: 2026-11-18-client-invoice-pack-descriptions-walkthrough L299-303]
- D-113 2026-11-24 For a cash client invoice (captain purchases), after the signed delivery note is uploaded the app asks whether cash was received. Accounts receivable updates only if yes. Deborah agreed. [src: 2026-11-24-categories-client-invoice-split-cash L69-70]
- D-115 2026-11-27 The custom TT rate is used only when the TT invoice is produced; the rest of Tidal stays at the normal rate. [src: 2026-11-27-inbox-invoice-packs-ifs-pricing L73-74]
- D-116 2026-11-27 On a short supply USC bills what was received, and a later vendor invoice attached to the same PO adds the balance. [src: 2026-11-27-inbox-invoice-packs-ifs-pricing L183-185, L189]
- D-118 2026-11-27 Alternative pack options with margins are wanted only when the supplier cannot give the quoted size, not as a standing suggestion. [src: 2026-11-27-inbox-invoice-packs-ifs-pricing L266-269]
- D-119 2026-12-01 When delivered quantity exceeds what the vessel asked for, the client invoice will offer suggestions based on pack sizes, not a free third option. Deborah accepted. [src: 2026-12-01-real-bill-test-pack-ocado-pricesmart L122-123]

## units
- D-004 2026-08-20 Units per case is left empty, not 1, for items counted individually. It is filled only when the pack unit is case. [src: 2026-08-20-vendor-bill-units-per-case-review L21]
- D-005 2026-08-20 A bulk case bought with pack unit case gets 1 in units per case (example: 15 kg chicken case). [src: 2026-08-20-vendor-bill-units-per-case-review L85]
- D-006 2026-08-20 Meats and fish sold by kg are entered in kg: units per case empty, unit size 1 kg, price per kg. [src: 2026-08-20-vendor-bill-units-per-case-review L177]
- D-007 2026-08-20 For count items that vessels order by kg, Deborah will enter the weight of one pack as unit size in kg, and put the pack layout (for example 6 by 8 counts) in the description. [src: 2026-08-20-vendor-bill-units-per-case-review L362, L376]
- D-010 2026-08-31 Unit size is a measurable unit (LBS, kg) and the line price is per pack unit (case, box). [src: 2026-08-31-vendor-invoice-units-meat-boxes L272-273, L349]
- ~~D-015 2026-09-04 Agility will use 2.2 as the pounds to kg factor, matching USC's usual rate; Deborah's own figure was also heard as 2.21.~~ REPLACED by D-023 on 2026-09-14 [src: 2026-09-04-case-counts-po-linking-shipserv L383]
- D-021 2026-09-08 Pack conversions stay as the vendor supplied them on the invoice (for example 30 stays 30). Do not edit the conversion in the master catalog after stock is synced, because it will not reconcile. [src: 2026-09-08-master-catalog-vegetables-pack-conversions L263]
- D-022 2026-09-08 The same product with a different pack size from a different vendor is a separate item and a separate stock line (24 dozen eggs versus 30 dozen eggs). [src: 2026-09-08-master-catalog-vegetables-pack-conversions L262-263, L267]
- D-023 2026-09-14 1 kg is 2.21 lb. This is the value USC uses today. [src: 2026-09-14-bug-review-bills-returns-pricing L42-44]
- D-024 2026-09-14 1 gallon is fixed at 4 liters, with no option to change it. [src: 2026-09-14-bug-review-bills-returns-pricing L143-146]
- D-033 2026-09-17 An item bought in rolls is entered with roll as the case unit and one roll as the pack unit, so one case equals one roll. Deborah accepts it. [src: 2026-09-17-vendor-invoice-fixes-pricesmart-codes L146-153]
- D-034 2026-09-17 For cups, per kg, per pound and per ounce prices are shown but not used for pricing. [src: 2026-09-17-vendor-invoice-fixes-pricesmart-codes L182-190]
- D-070 2026-10-16 Pieces, tins, cans, jars and bottles are treated as the same as pieces automatically, so a price set per can also works for an order in pieces. [src: 2026-10-16-quote-to-invoice-test-walkthrough L183-189]
- D-071 2026-10-16 Case and box are not treated as equal automatically. The user sets one case equals one box on the item when needed. [src: 2026-10-16-quote-to-invoice-test-walkthrough L152-156]
- D-086 2026-10-26 Solid items get a conversion: kg to grams and grams to ounces, using the earlier formula. Jp accepted this. [src: 2026-10-26-vendor-po-unit-change-rules L31-32]
- D-117 2026-11-27 For a 25 count tea box the unit size is one piece and one pack holds 25 pieces; Deborah and JP agreed. [src: 2026-11-27-inbox-invoice-packs-ifs-pricing L144-148]

## stock-ledger
- D-009 2026-08-20 For meat, the exact billed weight (38.7 kg), not the nominal 40 kg, goes into inventory. [src: 2026-08-20-vendor-bill-units-per-case-review L314-315]
- D-019 2026-09-08 Items from the vegetable supplier (transcribed as Dylan Martinez, DM vegetables) are assigned straight to a ship and bypass inventory. [src: 2026-09-08-master-catalog-vegetables-pack-conversions L156-160]
- D-054 2026-09-30 Once stock is in inventory the quantity is locked; to change it, make a vendor return. [src: 2026-09-30-price-list-credit-notes-rfq-walkthrough L478-481]
- D-059 2026-10-05 Pantry and ship chandlery stock will be kept as two separate inventories. Deborah agreed. [src: 2026-10-05-live-rfq-ifs-pricing-plan L25-26]
- D-089 2026-10-29 Case conversion changes are allowed but apply only to goods that come in later, not to stock already in inventory. Deborah agreed. [src: 2026-10-29-client-invoice-cost-quantity-inventory-review L187-188]
- D-110 2026-11-19 Stock keeps a separate entry per box, each with its own weight; the item total is the sum. [src: 2026-11-19-bug-review-go-live-plan L173-175, L186-188]

## items-vendor-lines
- D-011 2026-08-31 The same item in different packaging is kept as separate rows, and the quotation generator shows the other packaging as an option. [src: 2026-08-31-vendor-invoice-units-meat-boxes L220]
- D-016 2026-09-07 The master catalogue keeps one row per supplier per item, with the latest date. Same supplier, item and price is shown once; different suppliers get separate rows. [src: 2026-09-07-master-catalogue-case-pricing-review L137]
- D-017 2026-09-07 Box counts are removed from master catalogue item names and kept in a separate field. [src: 2026-09-07-master-catalogue-case-pricing-review L47]
- D-032 2026-09-17 No pack price column is added to the vendor screen. Item memory instead stores the latest price per unit size and per pack and compares at each sync, with the screen unchanged. Deborah agrees. [src: 2026-09-17-vendor-invoice-fixes-pricesmart-codes L126-130]
- D-035 2026-09-17 PriceSmart prices come from vendor invoices, not fetched on each RFQ. Agility only maps the PriceSmart item code and description to the item. [src: 2026-09-17-vendor-invoice-fixes-pricesmart-codes L244-248]
- D-038 2026-09-22 Items added from a quote line wait in pending review. Anything that affects a price or adds to the master catalog is reviewed by an admin first. [src: 2026-09-22-quotation-picker-catalog-approval-returns L180, L198]
- D-039 2026-09-22 One master catalog, not a separate quotes section. Each price shows its source (historical quotation or vendor invoice) and its date. [src: 2026-09-22-quotation-picker-catalog-approval-returns L220]
- D-053 2026-09-30 New vendors without invoices are created with fake emails; the fake email is replaced when the first real invoice from that vendor arrives. [src: 2026-09-30-price-list-credit-notes-rfq-walkthrough L128-133]
- D-062 2026-10-12 Frozen items get a frozen keyword (frozen, FZ or DF) in the catalogue keywords; items without it are treated as fresh. [src: 2026-10-12-test-quote-po-client-invoice-review L185-189]
- D-079 2026-10-20 A confirmed and synced vendor invoice updates the master catalog price, and the next quotation uses that price. [src: 2026-10-20-client-invoice-cost-and-customs-review L147]
- D-084 2026-10-23 When a supplier has an item that is not in the catalogue, pack info is added by hand on the PO. The later vendor invoice upload adds the item to the master catalogue. [src: 2026-10-23-case-conversion-vendor-invoice-price-demo L267-269]
- D-088 2026-10-29 Agility will drop the exact word-for-word item name match as the way vendor invoice cost reaches the client invoice, shipping Friday 2026-10-30. The replacement matching rule was not stated. [src: 2026-10-29-client-invoice-cost-quantity-inventory-review L44, L46]
- D-093 2026-11-03 After Deb explained which specs matter (shrimp count, lobster and clam sizes) and which do not (thickness, general spec column), Kaushal said Agility will implement it that way. [src: 2026-11-03-pack-choice-profitability-confirm-order-demo L109-112]
- D-097 2026-11-06 A manual option to match items whose names differ will be provided. [src: 2026-11-06-vendor-invoice-auto-matching-review L67]
- D-121 2026-12-01 For PriceSmart items, the item code comes from JP's Excel list and everything else comes from the PriceSmart website. Deborah and JP agreed. [src: 2026-12-01-real-bill-test-pack-ocado-pricesmart L392-396]
- D-122 2026-12-01 A PriceSmart item number found on the website is stored in the master catalogue so it is not fetched again. JP agreed. [src: 2026-12-01-real-bill-test-pack-ocado-pricesmart L332, L339]
- D-124 2026-12-07 Dylan's prices keep coming as an Excel file uploaded by USC; the vendor-fills-a-link page is not used for now, maybe added later. [src: 2026-12-07-bill-scans-ifs-pricesmart-update L301-305]

## confirmed-order
- D-014 2026-09-04 Quote, confirmed order and vendor PO lists drop the email column and show client, vessel, category and the confirm order number instead of the quotation number. [src: 2026-09-04-case-counts-po-linking-shipserv L255, L259]

## ai-extraction
- D-018 2026-09-07 An agreed invoice format will be requested from Lawrence Marketing only, not from other suppliers. [src: 2026-09-07-master-catalogue-case-pricing-review L175]
- D-052 2026-09-30 Agility will study a batch of vendor invoices and train its model, instead of fixing vendor invoice extraction one invoice at a time. [src: 2026-09-30-price-list-credit-notes-rfq-walkthrough L190-193]

## returns
- D-025 2026-09-14 A short delivery is handled with the existing return receipt: load the billed quantity, then return the missing quantity so its price and quantity are removed. [src: 2026-09-14-bug-review-bills-returns-pricing L203-208]
- D-026 2026-09-14 A return caused by USC gets an internal credit note. When the supplier issues a credit note, USC uses the supplier's number. [src: 2026-09-14-bug-review-bills-returns-pricing L208-211]
- D-055 2026-09-30 The document USC gives a client is a credit note; the document USC gives a vendor is a debit note, and the vendor sends back a credit note. [src: 2026-09-30-price-list-credit-notes-rfq-walkthrough L458-462]

## users-roles
- D-045 2026-09-24 Changes by non-admin users go to Review for admin approval. Admin changes apply directly to the master catalog. [src: 2026-09-24-quotation-price-vat-bill-status L349]
- D-090 2026-10-29 Agility builds roles, access and review last, after the functionality is right. [src: 2026-10-29-client-invoice-cost-quantity-inventory-review L205-207]

## data-migration
- D-056 2026-10-05 Agility will delete the stale quotations, confirm orders and vendor POs and keep the master catalog, removing its double and wrong entries. Deborah agreed. [src: 2026-10-05-live-rfq-ifs-pricing-plan L297-300]
- D-102 2026-11-09 Price and supplier updates before go-live are made in the master file, not through a vendor bill. [src: 2026-11-09-supplier-bill-matching-test-plan L204-205]
- D-114 2026-11-27 Vendor invoices go to Agility as one photo per invoice in a zip folder by email; no PDF is needed. [src: 2026-11-27-inbox-invoice-packs-ifs-pricing L98, L106-107]
- D-125 2026-12-07 The scanned October/November vendor bills are loaded into the master catalog so RFQs use current prices. [src: 2026-12-07-bill-scans-ifs-pricesmart-update L177-178]

## training-rollout
- D-057 2026-10-05 USC and Agility will run two RFQs through the full process live on Friday 2026-10-09. [src: 2026-10-05-live-rfq-ifs-pricing-plan L326-327]
- D-060 2026-10-05 USC will hold its own RFQ testing until the Friday session while Agility cleans the system; Deborah agreed. [src: 2026-10-05-live-rfq-ifs-pricing-plan L323-324]
- D-064 2026-10-12 Change requests beyond the list Kaushal noted today go in through the report-a-bug screen. [src: 2026-10-12-test-quote-po-client-invoice-review L589-590]
- D-082 2026-10-21 USC keeps testing the system before Friday; Agility agreed it helps both sides. [src: 2026-10-21-cost-price-order-flow-walkthrough L135-137]
- D-091 2026-10-29 The Friday 2026-10-30 demo is moved 30 minutes earlier, to start at 9 o'clock. USC agreed. [src: 2026-10-29-client-invoice-cost-quantity-inventory-review L313-322]
- D-099 2026-11-06 Deborah does not test over the weekend; she waits for Kaushal to finish on Monday and show everything. [src: 2026-11-06-vendor-invoice-auto-matching-review L182-184]
- D-100 2026-11-09 Agility uploads the new build on 2026-11-10 and USC tests it on Tuesday 2026-11-10 and Wednesday 2026-11-11. [src: 2026-11-09-supplier-bill-matching-test-plan L179-180]
- D-101 2026-11-09 The next meeting is Thursday morning, 2026-11-12. [src: 2026-11-09-supplier-bill-matching-test-plan L192-193]
- D-104 2026-11-12 Go-live follows a successful test with one real quotation. [src: 2026-11-12-ocean-victory-order-stock-po-test L482-483]
- D-111 2026-11-19 USC will start making its quotes in the system instead of Excel, module by module. [src: 2026-11-19-bug-review-go-live-plan L293-294]
- D-123 2026-12-07 Kaushal and Deborah agree to a live end-to-end test the next day (2026-12-08), from one RFQ to the client invoice. [src: 2026-12-07-bill-scans-ifs-pricesmart-update L259-262]

## order-workspace
- D-065 2026-10-13 Build a one-page order view (RFQ email, quotation, confirmed order, POs, vendor invoices, client invoice at high level, detail pages separate). Deborah agreed in reply, though her lines are garbled. [src: 2026-10-13-client-invoice-feedback-confirm-test L81-82, L118-120]

## delivery-slip
- D-069 2026-10-13 Packing list page breaks follow the invoice page breaks. [src: 2026-10-13-client-invoice-feedback-confirm-test L348, L355]
- D-074 2026-10-16 The delivery slip will let staff choose per line to ship the exact amount, ship extra bottles, or break a case or not. It waits until the client invoice is finished. [src: 2026-10-16-quote-to-invoice-test-walkthrough L471-473]
- D-076 2026-10-19 Agility will build delivery slips with partial deliveries in mind. [src: 2026-10-19-partial-deliveries-and-demo-scheduling L26]
- D-080 2026-10-20 The delivery slip keeps the customs expense page so the captain sees it. [src: 2026-10-20-client-invoice-cost-and-customs-review L273]

## purchase-orders
- D-072 2026-10-16 The system learns each vendor's billing unit from uploaded vendor invoices and makes POs in that unit. Lines are not all forced into cases up front. [src: 2026-10-16-quote-to-invoice-test-walkthrough L281]
- D-073 2026-10-16 Vendor PO gets an optional convert-to-cases action. It uses the vendor invoice unit where known and the master catalogue case conversion otherwise. Users choose per PO, so case-breaking vendors can be left as is. [src: 2026-10-16-quote-to-invoice-test-walkthrough L286-296]
- D-087 2026-10-26 Unit changes such as pack, case or kg apply only to the vendor PO. The confirmed order goes back to the client's units. [src: 2026-10-26-vendor-po-unit-change-rules L40, L44]
- D-094 2026-11-03 Order lines filled from stock will be labelled inventory instead of showing no supplier. Deb agreed. [src: 2026-11-03-pack-choice-profitability-confirm-order-demo L302-304]
- D-105 2026-11-12 For a new item, pack details are typed into the vendor PO line description at purchase time, and the catalogue is filled later by Excel upload or vendor bills. [src: 2026-11-12-ocean-victory-order-stock-po-test L450-453]

## commercial
- D-081 2026-10-21 Agility will push the pending changes, including the cost price fix, on Friday 2026-10-23. [src: 2026-10-21-cost-price-order-flow-walkthrough L30]
- D-083 2026-10-21 USC and Agility will talk again on Friday after testing; Preet agreed. [src: 2026-10-21-cost-price-order-flow-walkthrough L225-226]

## portals-inbox
- D-112 2026-11-19 Portal RFQs are entered manually for now; automation is added step by step. Deborah named 19 December as the point to start automatic (said as 'maybe'). [src: 2026-11-19-bug-review-go-live-plan L340]
