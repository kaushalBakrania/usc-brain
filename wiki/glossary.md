# Glossary

## Product terms
- Vendor invoice: the supplier's bill for goods USC buys, uploaded to the app and read by AI. [src: 2026-08-03-vendor-invoice-price-list-demo L12, L136]
- Client invoice: USC's bill to the vessel client; numbers run U0001, U002 and up ("U for United"). [src: 2026-08-03-vendor-invoice-price-list-demo L130]
- Master catalogue: the item list that price lists are built from; the VAT flag lives here. [src: 2026-08-03-vendor-invoice-price-list-demo L200, L270]
- Client price list: a list from the master catalogue sent to a client by link or email; the client picks items and quantities. USC's price list holds about 700 items. [src: 2026-08-03-vendor-invoice-price-list-demo L200-208, L329]
- Quotation: priced list for a client's own items and exact quantities; more current than a price list; valid one month. [src: 2026-08-03-vendor-invoice-price-list-demo L331, L335, L340-342]
- Convert to order: button on a sent price list that creates a confirmed order from the client's reply. [src: 2026-08-03-vendor-invoice-price-list-demo L236-240]
- Confidence score: AI's score for an extracted vendor invoice; never 100%. [src: 2026-08-03-vendor-invoice-price-list-demo L136, L140-142]
- Verify: button after a calculation warning; means quantity x unit price, extension and total were checked. [src: 2026-08-03-vendor-invoice-price-list-demo L144-147]
- Extension: the line total, quantity times unit price. [src: 2026-08-03-vendor-invoice-price-list-demo L145]
- Markup: percentage added to cost for the selling price, editable per list (example 5 to 10). The 5% shown in the demo is markup, not VAT. [src: 2026-08-03-vendor-invoice-price-list-demo L214, L266-268]
- Source (price list column): which supplier's price was used. Staff see it, the client does not. [src: 2026-08-03-vendor-invoice-price-list-demo L281-283, L291]
- Pack unit: the unit a vendor bill line is priced in, such as case or kg. [src: 2026-08-20-vendor-bill-units-per-case-review L26, L113]
- Units per case: units in one case; mandatory only when pack unit is case, otherwise left empty. [src: 2026-08-20-vendor-bill-units-per-case-review L14]
- Total units: units per case times quantity; if empty, the bill cannot be synced to inventory. [src: 2026-08-20-vendor-bill-units-per-case-review L34-36]
- Unit size: size of one unit (for example 15 kg or 1.5 kg); only recognized units are accepted. [src: 2026-08-20-vendor-bill-units-per-case-review L34, L383]
- Splitting logic: breaking a stocked case into its packs in inventory, one layer only. [src: 2026-08-20-vendor-bill-units-per-case-review L170, L345]
- Units in a case: the count per case (for example 12 or 8) that Deborah enters when she uploads the file. [src: 2026-08-24-units-in-case-upload-fragment L11]

## USC terms
- Assorted yoghurt, assorted cookies: items ordered without flavour; the supplier mixes flavours. [src: 2026-08-03-vendor-invoice-price-list-demo L151-153, L158, L164]
- International vessel: registered abroad; supplied as an export from Trinidad, no VAT. Local vessel: registered in Trinidad; VAT applies. [src: 2026-08-03-vendor-invoice-price-list-demo L215-217, L223-225]
- Departments on a vessel: food, cabin, garden; each can have its own PO. [src: 2026-08-03-vendor-invoice-price-list-demo L30]
- Stockman: USC staff member who picks cases to reach a quantity. [src: 2026-08-03-vendor-invoice-price-list-demo L74]
- Bulk case: a solid frozen case (for example 15 kg chicken) that cannot be broken by hand. [src: 2026-08-20-vendor-bill-units-per-case-review L31, L288]
- Sync to inventory: confirming a vendor bill so its lines enter stock. [src: 2026-08-20-vendor-bill-units-per-case-review L25, L36]

## Suppliers
- LJ Williams: supplies yoghurt (transcript also reads "LG" at L164). [src: 2026-08-03-vendor-invoice-price-list-demo L147, L153, L164]
- Massey Distribution (short code MD) and Massey Trading (MT): suppliers USC marks on its worksheet. [src: 2026-08-03-vendor-invoice-price-list-demo L122]
- Al Brasco: supplier named as an example for tracing a quality problem. [src: 2026-08-03-vendor-invoice-price-list-demo L124]
- Westco (also Wesco, Western): vendor whose invoices were tested. [src: 2026-08-20-vendor-bill-units-per-case-review L257, L396]
- Lawrence (also Lauren, Lawrence Mill): supplier with handwritten bills in pounds. [src: 2026-08-20-vendor-bill-units-per-case-review L454, L508]
