# units

## Current state
- D-004 2026-08-20 Units per case is left empty, not 1, for items counted individually. It is filled only when the pack unit is case. [src: 2026-08-20-vendor-bill-units-per-case-review L21]
- D-005 2026-08-20 A bulk case bought with pack unit case gets 1 in units per case (example: 15 kg chicken case). [src: 2026-08-20-vendor-bill-units-per-case-review L85]
- D-006 2026-08-20 Meats and fish sold by kg are entered in kg: units per case empty, unit size 1 kg, price per kg. [src: 2026-08-20-vendor-bill-units-per-case-review L177]
- D-007 2026-08-20 For count items that vessels order by kg, Deborah will enter the weight of one pack as unit size in kg, and put the pack layout (for example 6 by 8 counts) in the description. [src: 2026-08-20-vendor-bill-units-per-case-review L362, L376]
- For a bulk case with pack unit case, units per case is 1, so two cases give total units 2 and unit size 15 kg. [src: 2026-08-20-vendor-bill-units-per-case-review L34]
- Unit size accepts only units the system recognizes, because anything else cannot be broken. [src: 2026-08-20-vendor-bill-units-per-case-review L383]
- Breaking is one layer only: a case into its packs, and no further. [src: 2026-08-20-vendor-bill-units-per-case-review L345]
- Pieces cannot be converted to kg; only a known weight per unit allows kg breaking. [src: 2026-08-20-vendor-bill-units-per-case-review L361]
- Unit size must be entered correctly because the system breaks by unit size. [src: 2026-08-20-vendor-bill-units-per-case-review L367]
- When the data is corrupted, the system does not know the value and assumes one. [src: 2026-08-24-units-in-case-upload-fragment L10]
- On file upload, Deborah enters a units-in-a-case figure (for example 12 or 8). [src: 2026-08-24-units-in-case-upload-fragment L11]
- D-010 2026-08-31 Unit size is a measurable unit (LBS, kg) and the line price is per pack unit (case, box). [src: 2026-08-31-vendor-invoice-units-meat-boxes L272-273, L349]
- Changing a unit term (C24 to case) without changing values does not change prices. [src: 2026-08-31-vendor-invoice-units-meat-boxes L56]
- LBS is accepted as a pack unit, so an entry with LBS as pack unit gave no warning. [src: 2026-08-31-vendor-invoice-units-meat-boxes L269]
- Price is always per case or per pack unit. [src: 2026-08-31-vendor-invoice-units-meat-boxes L349]
- The eggs item holds one case equal to 360 pieces in the master catalog. [src: 2026-08-31-vendor-invoice-units-meat-boxes L291]
- Items can be priced by case, piece and dozen, because 12 pieces make a dozen. [src: 2026-08-31-vendor-invoice-units-meat-boxes L325]
- A conversion that makes no sense, such as case to case, is rejected on save. [src: 2026-08-31-vendor-invoice-units-meat-boxes L192]
- The case conversion feature was implemented the week before this meeting and is still being tested. [src: 2026-08-31-vendor-invoice-units-meat-boxes L398]
- ~~D-015 2026-09-04 Agility will use 2.2 as the pounds to kg factor, matching USC's usual rate; Deborah's own figure was also heard as 2.21.~~ REPLACED by D-023 on 2026-09-14 [src: 2026-09-04-case-counts-po-linking-shipserv L383]
- The pounds to kg rate comes from a universal converter. [src: 2026-09-04-case-counts-po-linking-shipserv L369]
- French fries pack structure: one case has four packs and one pack is 2.5 kg. [src: 2026-09-07-master-catalogue-case-pricing-review L98]
- If the vendor invoice pack unit is case, the master catalogue prices per case. If it is pound, it is saved per kg (line is garbled). [src: 2026-09-07-master-catalogue-case-pricing-review L111]
- One item showed 46 per pound and 101 per kg (Deborah's reading; Kaushal earlier called 46 a per kg price, L58). [src: 2026-09-07-master-catalogue-case-pricing-review L73]
- The edit button on a master catalogue item shows how pieces convert to pounds and other units. [src: 2026-09-07-master-catalogue-case-pricing-review L72]
- Small rounding differences come from repeated USD and TTD conversion. [src: 2026-09-07-master-catalogue-case-pricing-review L79]
- D-021 2026-09-08 Pack conversions stay as the vendor supplied them on the invoice (for example 30 stays 30). Do not edit the conversion in the master catalog after stock is synced, because it will not reconcile. [src: 2026-09-08-master-catalog-vegetables-pack-conversions L263]
- D-022 2026-09-08 The same product with a different pack size from a different vendor is a separate item and a separate stock line (24 dozen eggs versus 30 dozen eggs). [src: 2026-09-08-master-catalog-vegetables-pack-conversions L262-263, L267]
- Pack unit and kg/LB prices were correct after the update, with 170 divided by 4 giving 37.50. [src: 2026-09-08-master-catalog-vegetables-pack-conversions L96]
- A changed conversion changes stock quantity in cases while the vendor invoice still says 1 case, so the two stop matching. [src: 2026-09-08-master-catalog-vegetables-pack-conversions L237]
- Pack size is fetched automatically from the vendor invoice when it is written there; otherwise it is added manually. [src: 2026-09-08-master-catalog-vegetables-pack-conversions L281]
- Eggs: the normal standard is one case of 30 dozens; a second supplier sells 24 dozens per case when eggs are scarce. [src: 2026-09-08-master-catalog-vegetables-pack-conversions L256]
- D-023 2026-09-14 1 kg is 2.21 lb. This is the value USC uses today. [src: 2026-09-14-bug-review-bills-returns-pricing L42-44]
- D-024 2026-09-14 1 gallon is fixed at 4 liters, with no option to change it. [src: 2026-09-14-bug-review-bills-returns-pricing L143-146]
- USC counts 1 gallon as 4 liters. Kaushal noted US and UK gallons differ and the app keeps one fixed value. [src: 2026-09-14-bug-review-bills-returns-pricing L141-145]
- USC uses 2.21 lb per kg. [src: 2026-09-14-bug-review-bills-returns-pricing L48]
- A pack unit like CS10PK cannot be converted, so the app needs the pack unit to be case. [src: 2026-09-14-price-rule-keywords-pack-unit-review L209]
- Kaushal queried the unit GR (gram) and asked to use the standard unit instead; the replacement is garbled as 'T' in the transcript. [src: 2026-09-14-price-rule-keywords-pack-unit-review L187-189]
- D-033 2026-09-17 An item bought in rolls is entered with roll as the case unit and one roll as the pack unit, so one case equals one roll. Deborah accepts it. [src: 2026-09-17-vendor-invoice-fixes-pricesmart-codes L146-153]
- D-034 2026-09-17 For cups, per kg, per pound and per ounce prices are shown but not used for pricing. [src: 2026-09-17-vendor-invoice-fixes-pricesmart-codes L182-190]
- The cream cheese bill said 12 by three counts, which is 36 per case, and the system picked 12. [src: 2026-09-17-vendor-invoice-fixes-pricesmart-codes L95]
- Item memory remembers units per case per item, so the next invoice with that item is corrected. [src: 2026-09-17-vendor-invoice-fixes-pricesmart-codes L104]
- Item memory also remembers unit size. [src: 2026-09-17-vendor-invoice-fixes-pricesmart-codes L156]
- The pack unit field is mandatory. For a roll item, enter roll, the same way as for KG. [src: 2026-09-17-vendor-invoice-fixes-pricesmart-codes L143-149]
- For the plain ripple cups the system worked out the price of one cup and called it a pack. [src: 2026-09-17-vendor-invoice-fixes-pricesmart-codes L157]
- Cups are saved as one case equals 20 and one pack has 25. [src: 2026-09-17-vendor-invoice-fixes-pricesmart-codes L186]
- A pack of 24 x 200 g is 4.8 kg, used to turn the pack price into a per kg price. [src: 2026-09-24-quotation-price-vat-bill-status L164]
- An item can carry several conversions, for example case, pieces, liters and gallons. [src: 2026-09-24-quotation-price-vat-bill-status L541]
- A per kg price entered first can later be turned into a pack quote by adding a conversion in the master catalog. [src: 2026-09-24-quotation-price-vat-bill-status L403-404]
- For sugar, 100 pieces of 1 kg with a 25 kg case pack shows as 4 cases. [src: 2026-09-25-vendor-invoice-quotation-demo-review L142]
- With a 2 kg pack, 100 pieces become 200 kg. [src: 2026-09-25-vendor-invoice-quotation-demo-review L169]
- USC puts pack size in the invoice description so the crew can check goods, for example bags of 10 pounds. [src: 2026-10-13-client-invoice-feedback-confirm-test L314]
- D-070 2026-10-16 Pieces, tins, cans, jars and bottles are treated as the same as pieces automatically, so a price set per can also works for an order in pieces. [src: 2026-10-16-quote-to-invoice-test-walkthrough L183-189]
- D-071 2026-10-16 Case and box are not treated as equal automatically. The user sets one case equals one box on the item when needed. [src: 2026-10-16-quote-to-invoice-test-walkthrough L152-156]
- The unit dropdown is long because vendors use different names for the same packaging and the AI keeps the vendor's word. [src: 2026-10-16-quote-to-invoice-test-walkthrough L112]
- A box or case has no fixed size. [src: 2026-10-16-quote-to-invoice-test-walkthrough L131]
- A case conversion in the master catalog is applied automatically when converting. [src: 2026-10-20-client-invoice-cost-and-customs-review L406]
- Older orders are not converted to cases; new ones are. [src: 2026-10-20-client-invoice-cost-and-customs-review L88]
- A tin, can or jar is counted as one piece. [src: 2026-10-20-client-invoice-cost-and-customs-review L33]

## Requirements
- R-014 The system should calculate the per kg price itself when the line is entered in kg, instead of staff dividing by hand. (first raised 2026-08-20, last 2026-08-20, 1 meeting) [src: 2026-08-20-vendor-bill-units-per-case-review L183]
- R-018 Count items that vessels request by kg (corn on the cob) need pricing per kg without manual work. (first raised 2026-08-20, last 2026-08-20, 1 meeting) [src: 2026-08-20-vendor-bill-units-per-case-review L348]
- R-023 Eggs must work when ordered by case, by piece or by dozen. (first raised 2026-08-31, last 2026-08-31, 1 meeting) [src: 2026-08-31-vendor-invoice-units-meat-boxes L314]
- R-045 A unit changed on a vendor invoice (for example box to pound) must carry across to the master catalog automatically. (first raised 2026-09-08, last 2026-09-08, 1 meeting) [src: 2026-09-08-master-catalog-vegetables-pack-conversions L92-94, L100]
- R-048 Prices that should be equal for the same item (per kg against per LB, as discussed) must match up. (first raised 2026-09-08, last 2026-09-08, 1 meeting) [src: 2026-09-08-master-catalog-vegetables-pack-conversions L86]
- R-054 Show item prices per kg, pound, liter and gallon. (first raised 2026-09-14, last 2026-09-14, 1 meeting) [src: 2026-09-14-bug-review-bills-returns-pricing L135]
- R-061 The system should alert Deborah when an invoice lacks case packaging so she can check the master file packing. (first raised 2026-09-14, last 2026-09-14, 1 meeting) [src: 2026-09-14-price-rule-keywords-pack-unit-review L212-214]
- R-062 Staff should not have to open each conversion to check it. Deborah wants conversions remembered. (first raised 2026-09-14, last 2026-09-14, 1 meeting) [src: 2026-09-14-price-rule-keywords-pack-unit-review L160]
- R-065 When an item is not bought in a case, the actual unit bought (for example roll) must be specified. (first raised 2026-09-17, last 2026-09-17, 1 meeting) [src: 2026-09-17-vendor-invoice-fixes-pricesmart-codes L139]
- R-066 Cups need no per kg or per pound price. The ounce size only identifies the cup size, because a 6 ounce request cannot be filled with a 12 ounce cup. (first raised 2026-09-17, last 2026-09-17, 1 meeting) [src: 2026-09-17-vendor-invoice-fixes-pricesmart-codes L177-179]
- R-119 When the requested quantity does not fit whole vendor packs, Deborah wants to be able to supply as close as possible with two pack sizes (for example 2 bags of 10 kg plus 2 packs of 2 kg) and wants to test this through POs. (first raised 2026-10-12, last 2026-10-12, 1 meeting) [src: 2026-10-12-test-quote-po-client-invoice-review L212-216]
- R-146 Keep the unit list short and let case mean a whole case. (first raised 2026-10-16, last 2026-10-16, 1 meeting) [src: 2026-10-16-quote-to-invoice-test-walkthrough L115]
- R-147 Let the master file say that one bottle equals one pack, one can equals one tin, one case equals one box, per item. (first raised 2026-10-16, last 2026-10-16, 1 meeting) [src: 2026-10-16-quote-to-invoice-test-walkthrough L170]

## Open
- P-010 Look into converting the per case price to a per kg price automatically. (status in open.md)
- Q-008 Deborah appears to ask whether units in a case is compulsory on file upload and why she has to enter 12 or 8 (garbled, meaning unclear). (status in open.md)
- P-015 Share his screen and explain the units-in-a-case concern Deborah raised in Google Sheets. (status in open.md)
- Q-009 Should vendor invoice units be restricted to the recognized list with a drop down? Kaushal offered it, Deborah did not confirm. (status in open.md)
- Q-010 How should meat sold by pound in boxes of varying weight be entered? Kaushal doubted box should be used at all. (status in open.md)
- P-016 Add a feature that blocks wrong meat entries from reaching the master file. (status in open.md)
- P-018 Come up with a solution for the meat entries and for the box counts and show it to USC. (status in open.md)
- Q-015 How many decimal places should converted kg weights keep? Deborah said four or five, Kaushal said two, and no result was stated. (status in open.md)
- Q-017 Why did the pound unit set on the vendor invoice not transfer to the master catalog? Kaushal suspected timing of the push and later said it needs investigating. (status in open.md)
- Q-018 Why do two prices that should match differ by a few cents (transcribed as 2750 and 2755)? (status in open.md)
- P-037 Investigate why the pound unit entered on a vendor invoice did not reach the master catalog. (status in open.md)
- Q-025 Can the system alert Deborah to check the master file when a vendor invoice lacks proper case packaging? No answer was given. (status in open.md)
- Q-026 Whether a case of plain ripple cups is 20 packs of 25 is not confirmed. Deborah says she is not 100% sure, then later states it as 20 by 25. (status in open.md)
- Q-039 On Friday, check whether the vendor POs use the supplier's preferred units, and the same for client documents (wording garbled). (status in open.md)
- Q-041 How should a 25 kg request be quoted and bought when the vendor sells 10 kg bags and the PO needs whole bags? (status in open.md)

## History
- 2026-10-16 D-070 agreed: Pieces, tins, cans, jars and bottles are treated as the same as pieces automatically, so a price set per can also works... [src: 2026-10-16-quote-to-invoice-test-walkthrough L183-189] D-071 agreed: Case and box are not treated as equal automatically. The user sets one case equals one box on the item when needed. [src: 2026-10-16-quote-to-invoice-test-walkthrough L152-156] R-146 raised: Keep the unit list short and let case mean a whole case. R-147 raised: Let the master file say that one bottle equals one pack, one can equals one tin, one case equals one box, per...
- 2026-10-12 R-119 raised: When the requested quantity does not fit whole vendor packs, Deborah wants to be able to supply as close as p... Q-041 opened: How should a 25 kg request be quoted and bought when the vendor sells 10 kg bags and the PO needs whole bags?
- 2026-10-05 Q-039 opened: On Friday, check whether the vendor POs use the supplier's preferred units, and the same for client documents...
- 2026-09-17 D-033 agreed: An item bought in rolls is entered with roll as the case unit and one roll as the pack unit, so one case equals one rol... [src: 2026-09-17-vendor-invoice-fixes-pricesmart-codes L146-153] D-034 agreed: For cups, per kg, per pound and per ounce prices are shown but not used for pricing. [src: 2026-09-17-vendor-invoice-fixes-pricesmart-codes L182-190] R-065 raised: When an item is not bought in a case, the actual unit bought (for example roll) must be specified. R-066 raised: Cups need no per kg or per pound price. The ounce size only identifies the cup size, because a 6 ounce reques... Q-026 opened: Whether a case of plain ripple cups is 20 packs of 25 is not confirmed. Deborah says she is not 100% sure, th...
- 2026-09-14 R-061 raised: The system should alert Deborah when an invoice lacks case packaging so she can check the master file packing. R-062 raised: Staff should not have to open each conversion to check it. Deborah wants conversions remembered. Q-025 opened: Can the system alert Deborah to check the master file when a vendor invoice lacks proper case packaging? No a...
- 2026-09-14 D-023 replaces D-015. [src: 2026-09-14-bug-review-bills-returns-pricing L42-44] D-024 agreed: 1 gallon is fixed at 4 liters, with no option to change it. [src: 2026-09-14-bug-review-bills-returns-pricing L143-146] R-054 raised: Show item prices per kg, pound, liter and gallon.
- 2026-09-08 D-021 agreed: Pack conversions stay as the vendor supplied them on the invoice (for example 30 stays 30). Do not edit the conversion ... [src: 2026-09-08-master-catalog-vegetables-pack-conversions L263] D-022 agreed: The same product with a different pack size from a different vendor is a separate item and a separate stock line (24 do... [src: 2026-09-08-master-catalog-vegetables-pack-conversions L262-263, L267] R-045 raised: A unit changed on a vendor invoice (for example box to pound) must carry across to the master catalog automat... R-048 raised: Prices that should be equal for the same item (per kg against per LB, as discussed) must match up. Q-017 opened: Why did the pound unit set on the vendor invoice not transfer to the master catalog? Kaushal suspected timing... Q-018 opened: Why do two prices that should match differ by a few cents (transcribed as 2750 and 2755)?
- 2026-09-04 D-015 agreed: Agility will use 2.2 as the pounds to kg factor, matching USC's usual rate; Deborah's own figure was also heard as 2.21. [src: 2026-09-04-case-counts-po-linking-shipserv L383] Q-015 opened: How many decimal places should converted kg weights keep? Deborah said four or five, Kaushal said two, and no...
- 2026-08-31 D-010 agreed: Unit size is a measurable unit (LBS, kg) and the line price is per pack unit (case, box). [src: 2026-08-31-vendor-invoice-units-meat-boxes L272-273, L349] R-023 raised: Eggs must work when ordered by case, by piece or by dozen. Q-009 opened: Should vendor invoice units be restricted to the recognized list with a drop down? Kaushal offered it, Debora... Q-010 opened: How should meat sold by pound in boxes of varying weight be entered? Kaushal doubted box should be used at al...
- 2026-08-24 Q-008 opened: Deborah appears to ask whether units in a case is compulsory on file upload and why she has to enter 12 or 8 ...
- 2026-08-20 D-004 agreed: Units per case is left empty, not 1, for items counted individually. It is filled only when the pack unit is case. [src: 2026-08-20-vendor-bill-units-per-case-review L21] D-005 agreed: A bulk case bought with pack unit case gets 1 in units per case (example: 15 kg chicken case). [src: 2026-08-20-vendor-bill-units-per-case-review L85] D-006 agreed: Meats and fish sold by kg are entered in kg: units per case empty, unit size 1 kg, price per kg. [src: 2026-08-20-vendor-bill-units-per-case-review L177] D-007 agreed: For count items that vessels order by kg, Deborah will enter the weight of one pack as unit size in kg, and put the pac... [src: 2026-08-20-vendor-bill-units-per-case-review L362, L376] R-014 raised: The system should calculate the per kg price itself when the line is entered in kg, instead of staff dividing... R-018 raised: Count items that vessels request by kg (corn on the cob) need pricing per kg without manual work.

## Related
