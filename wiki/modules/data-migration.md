# data-migration

## Current state
- Kaushal says there is a lot of corrupted data now that was not there before. [src: 2026-08-24-units-in-case-upload-fragment L10]
- Old master catalog items come from stale old data without unit or pack size, which is why Review lists so many. [src: 2026-09-24-quotation-price-vat-bill-status L328]
- USC expects the catalogue to take about six months to fill from invoices, with manual prices until then. [src: 2026-09-25-vendor-invoice-quotation-demo-review L732]
- D-056 2026-10-05 Agility will delete the stale quotations, confirm orders and vendor POs and keep the master catalog, removing its double and wrong entries. Deborah agreed. [src: 2026-10-05-live-rfq-ifs-pricing-plan L297-300]
- Tidal currently holds about 850 old quotations plus confirm orders and vendor POs that Kaushal calls wrong and stale. [src: 2026-10-05-live-rfq-ifs-pricing-plan L297]
- Agility has info on 30 to 35 vendors from Deborah's invoices and about 1200 items with packaging from JP. [src: 2026-10-05-live-rfq-ifs-pricing-plan L123-125]
- D-102 2026-11-09 Price and supplier updates before go-live are made in the master file, not through a vendor bill. [src: 2026-11-09-supplier-bill-matching-test-plan L204-205]
- At go-live the first step is to make quotations, then upload invoices; only master catalogue data with correct price and supplier is needed. [src: 2026-11-09-supplier-bill-matching-test-plan L205-207]
- Kaushal's plan: review current prices and keep the current data only if they are the latest. [src: 2026-11-09-supplier-bill-matching-test-plan L201]

## Requirements

## Open
- P-096 Delete all demo data and old data before the Friday session. (status in open.md)
- P-099 Set up a new instance with the 30 to 35 vendors from Deborah's invoices and the item and packaging data from JP. (status in open.md)
- Q-065 Will test data be erased at go-live? Kaushal replied that current data is reviewed for prices first and kept only if prices are current, otherwise new prices and suppliers are uploaded. Not settled. (status in open.md)

## History
- 2026-11-09 D-102 agreed: Price and supplier updates before go-live are made in the master file, not through a vendor bill. [src: 2026-11-09-supplier-bill-matching-test-plan L204-205] Q-065 opened: Will test data be erased at go-live? Kaushal replied that current data is reviewed for prices first and kept ...
- 2026-10-05 D-056 agreed: Agility will delete the stale quotations, confirm orders and vendor POs and keep the master catalog, removing its doubl... [src: 2026-10-05-live-rfq-ifs-pricing-plan L297-300]

## Related
