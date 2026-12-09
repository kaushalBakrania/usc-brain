# rfq-quotation

## Current state
- A client price list is built from the master catalogue. The app gives a copy-link: the client enters quantities and remarks and submits an order. [src: 2026-08-03-vendor-invoice-price-list-demo L200-208]
- The demo order showed 50 units at 0.65, no VAT because the item carries none. The remark entered in the demo did not appear (Q-005). [src: 2026-08-03-vendor-invoice-price-list-demo L210]
- The 5% beside the price is markup, not VAT; markup is editable per list (example 5 to 10). [src: 2026-08-03-vendor-invoice-price-list-demo L214, L266-268]
- Status shows not sent or sent. Send emails the list to the client with a subject and flips the status. [src: 2026-08-03-vendor-invoice-price-list-demo L260-262]
- Whether VAT applies comes from the master catalogue. [src: 2026-08-03-vendor-invoice-price-list-demo L270]
- Export downloads an Excel file; on 2026-08-03 it was the same file the client receives. Ayushi said she removed the markup column and would rename extension price to total selling price. [src: 2026-08-03-vendor-invoice-price-list-demo L274, L284-286, L306]
- Price list versus quotation: a price list has about 700 items and the client picks; its prices are used 6 to 12 months and run a little higher. A quotation answers the client's own list with exact quantities, is more current, and is valid one month. [src: 2026-08-03-vendor-invoice-price-list-demo L329-335, L340-342]
- D-001 2026-08-03 The client view shows the selling price only, no VAT column. [src: 2026-08-03-vendor-invoice-price-list-demo L228-229]
- The stored unit conversion is checked when a new RFQ comes in, to get the right per kg and per case prices. [src: 2026-08-31-vendor-invoice-units-meat-boxes L129-131]
- The quotation generator fetches one packaging price and offers other packaging in the supplier drop down. [src: 2026-08-31-vendor-invoice-units-meat-boxes L237]
- Preferred vendors are set on the client record and get priority on that client's RFQs. [src: 2026-08-31-vendor-invoice-units-meat-boxes L505-507]
- The quote list shows an email subject and no vessel name. [src: 2026-09-04-case-counts-po-linking-shipserv L223]
- The quotation generator was already checked and shows case prices correctly. [src: 2026-09-07-master-catalogue-case-pricing-review L118]
- The quote generator takes the case price times the number of cases. [src: 2026-09-07-master-catalogue-case-pricing-review L94]
- RFQ pricing for an item uses the prices derived from its conversion; a unit of measure outside those cannot be priced. [src: 2026-09-08-master-catalog-vegetables-pack-conversions L121]
- Catalogue prices are in TT dollars; when an RFQ is made the rate at that time is captured. The rest of the sentence is garbled. [src: 2026-09-08-master-catalog-vegetables-pack-conversions L125]
- D-027 2026-09-14 Quotes for produce use the monthly price list, not the latest bill price. Bill prices of produce are still kept in the master file to track price changes. [src: 2026-09-14-bug-review-bills-returns-pricing L213, L219]
- The monthly price list USC loads is a little higher than the actual price. [src: 2026-09-14-bug-review-bills-returns-pricing L222]
- D-028 2026-09-14 Quotes for vegetables from DNM use the last updated price, not the cheaper one. A newly uploaded price list replaces the price. [src: 2026-09-14-price-rule-keywords-pack-unit-review L19-20]
- D-029 2026-09-14 When several brands share one keyword, the quote uses the last updated price rather than the cheapest. Deborah agreed with 'I think last updated'. [src: 2026-09-14-price-rule-keywords-pack-unit-review L68-71]
- The app currently picks the lowest price when an item has several suppliers. [src: 2026-09-14-price-rule-keywords-pack-unit-review L17]
- Today the app compares update dates and picks the cheaper price when the gap is small. Preet says it can be changed to always use the latest date. [src: 2026-09-14-price-rule-keywords-pack-unit-review L34]
- Staff sometimes call suppliers to confirm stock and lose out when the cheapest one is out. [src: 2026-09-14-price-rule-keywords-pack-unit-review L76]
- Kaushal says RFQs ask for cases or packs and are priced per case. Deborah says ships can also ask for pieces and KG. [src: 2026-09-17-vendor-invoice-fixes-pricesmart-codes L194-195]

## Requirements
- R-008 The client sees description, unit of measure, quantity, unit price, extension and remarks. Staff also see source (which supplier's price) and last updated. (first raised 2026-08-03, last 2026-08-03, 1 meeting) [src: 2026-08-03-vendor-invoice-price-list-demo L281-295]
- R-009 Export is for the client only; staff get a separate internal view, and can preview what the client will get before sending, because an email cannot be recalled. (first raised 2026-08-03, last 2026-08-03, 1 meeting) [src: 2026-08-03-vendor-invoice-price-list-demo L305-316]
- R-022 The quotation must show which packaging is used, because packaging changes the price and how it is bought from the supplier. (first raised 2026-08-31, last 2026-08-31, 1 meeting) [src: 2026-08-31-vendor-invoice-units-meat-boxes L234]
- R-034 The quote list must show vessel name and client name, plus an order category (food, cabin, safety, bonded). (first raised 2026-09-04, last 2026-09-04, 1 meeting) [src: 2026-09-04-case-counts-po-linking-shipserv L240]
- R-042 When a client asks for whole cases, the quote uses the case price. (first raised 2026-09-07, last 2026-09-07, 1 meeting) [src: 2026-09-07-master-catalogue-case-pricing-review L93]
- R-055 USC loads an updated monthly price list into the system and quotes use it. (first raised 2026-09-14, last 2026-09-14, 1 meeting) [src: 2026-09-14-bug-review-bills-returns-pricing L222]
- R-056 The most recent price should be treated as the most accurate price for quoting. (first raised 2026-09-14, last 2026-09-14, 1 meeting) [src: 2026-09-14-price-rule-keywords-pack-unit-review L52]
- R-057 When a supplier price rises, USC wants to keep quoting on the higher price rather than drop and take a loss. (first raised 2026-09-14, last 2026-09-14, 1 meeting) [src: 2026-09-14-price-rule-keywords-pack-unit-review L10-12]

## Open
- Q-004 OPEN Client export versus internal view. Q-005 OPEN Missing remark. P-004, P-005 OPEN. See [open.md](../open.md).
- Q-013 How will the order category be known for a quote, given RFQ emails may not always name it? (status in open.md)
- P-035 Enter more vendor invoices and test a small RFQ between today and tomorrow. (status in open.md)
- Q-023 Which price should be used for the same item from several suppliers: always the latest, or the cheaper one when update dates are close? Preet will try approaches and report back. (status in open.md)
- P-048 Try two or three different approaches to the price selection rule and report back to Deborah. (status in open.md)

## History
- 2026-09-14 D-028 agreed: Quotes for vegetables from DNM use the last updated price, not the cheaper one. A newly uploaded price list replaces th... [src: 2026-09-14-price-rule-keywords-pack-unit-review L19-20] D-029 agreed: When several brands share one keyword, the quote uses the last updated price rather than the cheapest. Deborah agreed w... [src: 2026-09-14-price-rule-keywords-pack-unit-review L68-71] R-056 raised: The most recent price should be treated as the most accurate price for quoting. R-057 raised: When a supplier price rises, USC wants to keep quoting on the higher price rather than drop and take a loss. Q-023 opened: Which price should be used for the same item from several suppliers: always the latest, or the cheaper one wh...
- 2026-09-14 D-027 agreed: Quotes for produce use the monthly price list, not the latest bill price. Bill prices of produce are still kept in the ... [src: 2026-09-14-bug-review-bills-returns-pricing L213, L219] R-055 raised: USC loads an updated monthly price list into the system and quotes use it.
- 2026-09-07 R-042 raised: When a client asks for whole cases, the quote uses the case price.
- 2026-09-04 R-034 raised: The quote list must show vessel name and client name, plus an order category (food, cabin, safety, bonded). Q-013 opened: How will the order category be known for a quote, given RFQ emails may not always name it?
- 2026-08-31 R-022 raised: The quotation must show which packaging is used, because packaging changes the price and how it is bought fro...
- 2026-08-03 First meeting: D-001 agreed; R-008, R-009 raised. [src: 2026-08-03-vendor-invoice-price-list-demo L200-316]

## Related
confirmed-order, commercial (VAT, validity), client-invoice, items-vendor-lines.
