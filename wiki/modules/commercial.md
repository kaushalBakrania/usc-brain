# commercial

## Current state
- International vessels are not charged VAT (supply is an export from Trinidad). About 1% of vessels are local, registered in Trinidad, and are charged VAT. [src: 2026-08-03-vendor-invoice-price-list-demo L213, L217, L223-225]
- Clients must not see a VAT price; they would say VAT should not be charged. [src: 2026-08-03-vendor-invoice-price-list-demo L221, L229]
- A quotation is valid one month; after 30 days the supplier price may have changed. [src: 2026-08-03-vendor-invoice-price-list-demo L340-344]
- Margin is worked from the selling price and markup from the cost. [src: 2026-09-25-vendor-invoice-quotation-demo-review L592]
- Competing chandlers sometimes make a price look cheaper by quoting a case of fewer pieces. [src: 2026-09-25-vendor-invoice-quotation-demo-review L220]
- The IFS price list was issued last December and has not been refreshed since. [src: 2026-10-05-live-rfq-ifs-pricing-plan L202]
- USC's IFS price list markup is around 35 percent. [src: 2026-10-05-live-rfq-ifs-pricing-plan L182]
- For a large IFS order USC quoted at about 20 something percent markup instead of the list level. [src: 2026-10-05-live-rfq-ifs-pricing-plan L182]
- The IFS price list changes only each quarter; mid-quarter, USC flags in the quote items it expects to lose money on. [src: 2026-10-05-live-rfq-ifs-pricing-plan L224]
- USC's markup is normally 30 percent and ranges from 25 to 35 percent. [src: 2026-10-12-test-quote-po-client-invoice-review L139]
- Deborah supplies a loss-making item only if the overall markup on the order stays good; otherwise she tells staff not to supply it. [src: 2026-10-12-test-quote-po-client-invoice-review L550]
- Agility told Matthew go-live is possible within two weeks. [src: 2026-10-12-test-quote-po-client-invoice-review L463]
- D-081 2026-10-21 Agility will push the pending changes, including the cost price fix, on Friday 2026-10-23. [src: 2026-10-21-cost-price-order-flow-walkthrough L30]
- D-083 2026-10-21 USC and Agility will talk again on Friday after testing; Preet agreed. [src: 2026-10-21-cost-price-order-flow-walkthrough L225-226]
- Skin-off fish costs more than skin-on. When Deborah must supply skin-off she takes a much lower markup, 0 to 2 percent against about 30. [src: 2026-11-12-ocean-victory-order-stock-po-test L99]
- IFS is one of USC's major clients and its prices are reset every quarter by hand. [src: 2026-11-19-bug-review-go-live-plan L90]
- Deborah prefers quotations to price lists because prices move and she marks up price lists thinner at her own risk. [src: 2026-11-27-inbox-invoice-packs-ifs-pricing L570]

## Requirements
- R-010 VAT must remain possible for local Trinidad-registered vessels, though it is never shown to international clients. (first raised 2026-08-03, last 2026-08-03, 1 meeting) [src: 2026-08-03-vendor-invoice-price-list-demo L223-229]
- R-011 Quotations are valid for one month. (first raised 2026-08-03, last 2026-08-03, 1 meeting) [src: 2026-08-03-vendor-invoice-price-list-demo L340-342]
- R-110 USC wants the system to produce a price list for IFS that is updated every quarter. (first raised 2026-10-05, last 2026-11-19, 2 meetings) [src: 2026-10-05-live-rfq-ifs-pricing-plan L218; 2026-11-19-bug-review-go-live-plan L86]
- R-113 Load IFS fixed prices into the competitor price field automatically instead of typing them in. (first raised 2026-10-05, last 2026-10-05, 1 meeting) [src: 2026-10-05-live-rfq-ifs-pricing-plan L286]

## Open
- None recorded yet.
- P-098 Add automatic loading of IFS fixed prices into the competitor price field, after the 12-module test. (status in open.md)
- P-110 Make the requested changes by Friday once USC sends the list; date is the Friday after this Monday meeting. (status in open.md)
- P-139 Build any further USC requests that arrive in time for the Friday meeting. (status in open.md)
- P-168 Give Agility a few of his clients to approach in Singapore. (status in open.md)
- P-169 Work on a video explaining what the service has done for USC. Agility asked for one each from Matthew, Deborah and JP. (status in open.md)
- P-198 Film and send the USC video that Nihar asked for. (status in open.md)

## History
- 2026-10-21 D-081 agreed: Agility will push the pending changes, including the cost price fix, on Friday 2026-10-23. [src: 2026-10-21-cost-price-order-flow-walkthrough L30] D-083 agreed: USC and Agility will talk again on Friday after testing; Preet agreed. [src: 2026-10-21-cost-price-order-flow-walkthrough L225-226]
- 2026-10-05 R-110 raised: USC wants the system to produce a price list for IFS that is updated every quarter. R-113 raised: Load IFS fixed prices into the competitor price field automatically instead of typing them in.
- 2026-08-03 First meeting: VAT rules and quotation validity stated. [src: 2026-08-03-vendor-invoice-price-list-demo L213-231, L340-344]

## Related
rfq-quotation (D-001).
