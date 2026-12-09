# Decisions

## rfq-quotation
- D-001 2026-08-03 The client view of a price list shows the selling price only. No price-with-VAT column and no mention of VAT. [src: 2026-08-03-vendor-invoice-price-list-demo L215, L219-221, L228-229]

## vendor-bill
- D-002 2026-08-03 Vendor invoice upload asks whether the goods go to inventory or to a vessel, and for a vessel whether one or several. Any quantity not assigned to a vessel goes to inventory. [src: 2026-08-03-vendor-invoice-price-list-demo L91-95, L102-103]
- D-008 2026-08-20 For the pounds supplier, Deborah will write the box count (for example 24 boxes) in the description so it follows the line. [src: 2026-08-20-vendor-bill-units-per-case-review L536-539]

## client-invoice
- D-003 2026-08-03 A client invoice asks, per line, whether the item comes from stock or from a purchase. [src: 2026-08-03-vendor-invoice-price-list-demo L115-118]

## units
- D-004 2026-08-20 Units per case is left empty, not 1, for items counted individually. It is filled only when the pack unit is case. [src: 2026-08-20-vendor-bill-units-per-case-review L21]
- D-005 2026-08-20 A bulk case bought with pack unit case gets 1 in units per case (example: 15 kg chicken case). [src: 2026-08-20-vendor-bill-units-per-case-review L85]
- D-006 2026-08-20 Meats and fish sold by kg are entered in kg: units per case empty, unit size 1 kg, price per kg. [src: 2026-08-20-vendor-bill-units-per-case-review L177]
- D-007 2026-08-20 For count items that vessels order by kg, Deborah will enter the weight of one pack as unit size in kg, and put the pack layout (for example 6 by 8 counts) in the description. [src: 2026-08-20-vendor-bill-units-per-case-review L362, L376]
- D-010 2026-08-31 Unit size is a measurable unit (LBS, kg) and the line price is per pack unit (case, box). [src: 2026-08-31-vendor-invoice-units-meat-boxes L272-273, L349]

## stock-ledger
- D-009 2026-08-20 For meat, the exact billed weight (38.7 kg), not the nominal 40 kg, goes into inventory. [src: 2026-08-20-vendor-bill-units-per-case-review L314-315]

## items-vendor-lines
- D-011 2026-08-31 The same item in different packaging is kept as separate rows, and the quotation generator shows the other packaging as an option. [src: 2026-08-31-vendor-invoice-units-meat-boxes L220]
