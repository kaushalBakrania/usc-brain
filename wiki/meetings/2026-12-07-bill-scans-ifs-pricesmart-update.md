# 2026-12-07 Progress update, bill scan load and special prices

Type: progress update and test planning. Raw: [raw/meetings/2026-12-07-bill-scans-ifs-pricesmart-update.md](../../raw/meetings/2026-12-07-bill-scans-ifs-pricesmart-update.md). Original: USC X Tidal (28).docx.

Summary:
1. Kaushal summarised three weeks of work: the ship show portal is live, a threaded inbox that also catches vendor invoices, a slimmed client invoice, the IFS price page and PriceSmart lookups for new items.
2. Deborah sent a zip of Nov/Dec bill scans; Kaushal will load them into the master catalog by Wednesday 2026-12-09 at the latest, then both run a live test from RFQ to client invoice on 2026-12-08.
3. Dylan's vegetable prices stay an Excel upload for now, and special one-vessel prices must never feed other quotations.

## Attendees
Preet Dave (Agility, inferred from the Agility team hint) only speaks in the opening chatter before Deborah joins (L10-47). Kaushal Bakrania (Agility, inferred: he presents and builds the features, L68-74) leads. The label Deborah Abraham (USC, inferred: she quotes for ships and approves quotations, L317) probably merges two USC voices: Kaushal addresses the speaker as JP / JB / J.P. (L68, L177, L195) and the speaker says JP to someone beside her (L263, L267). Who said what between Deborah and JP cannot be separated.

## Key points
**Ship show portal**
- Kaushal says the ship show portal automation is live and its quotes now show up as emails arrive. [src: 2026-12-07-bill-scans-ifs-pricesmart-update L68]
- Only USC's ship show login is held so far; the procure, ship and oceanic portals (as transcribed) can be added later, and RFQs can be created manually until then. [src: 2026-12-07-bill-scans-ifs-pricesmart-update L70-72]

**Inbox and invoices**
- A new threaded inbox shows conversations, and vendor invoices arriving by email are now fetched and uploaded as vendor invoices. [src: 2026-12-07-bill-scans-ifs-pricesmart-update L74]
- Emails not related to the system go to an Others bucket and are not shown in the inbox; USC can read them in Gmail. [src: 2026-12-07-bill-scans-ifs-pricesmart-update L76-79]

**Client invoice**
- Kaushal removed about 10 to 15 client invoice features that were no longer needed. [src: 2026-12-07-bill-scans-ifs-pricesmart-update L81]

**IFS price page**
- The IFS page is not finished: the IFS file is uploaded, items are matched, and it shows cost, markup and an adjusted markup of 30% for unsustainable prices. [src: 2026-12-07-bill-scans-ifs-pricesmart-update L85-87]
- The goal is to hand the IFS file to the other party so they always have the latest prices; Kaushal is also building the average of 3 vendors so neither the cheapest nor the dearest vendor is quoted. [src: 2026-12-07-bill-scans-ifs-pricesmart-update L89-91]

**PriceSmart**
- Kaushal tested going to the PriceSmart site by item ID to read prices and says it works. [src: 2026-12-07-bill-scans-ifs-pricesmart-update L97]
- Some PriceSmart web prices were higher than the catalog; Kaushal suspects member-only deals. [src: 2026-12-07-bill-scans-ifs-pricesmart-update L99]
- Deborah says the PriceSmart web or link price is the final price, VAT inclusive when the item carries VAT. [src: 2026-12-07-bill-scans-ifs-pricesmart-update L100]
- On a PriceSmart bill the price is before VAT, and a column shows which items carry VAT; from the web alone USC cannot tell whether an item has VAT. [src: 2026-12-07-bill-scans-ifs-pricesmart-update L104-108]
- Kaushal says the web unit price already holds any tax, so the cost is what USC actually pays even when VAT status is unknown. [src: 2026-12-07-bill-scans-ifs-pricesmart-update L117]

**New items**
- When a vendor invoice has an item code not in the master catalog, the system now looks it up on the PriceSmart page and returns the proper name and pack size. [src: 2026-12-07-bill-scans-ifs-pricesmart-update L127-129]

**Set packs**
- Deborah explains that some PriceSmart items are sold as a set of two or more packs (a Maggie seasoning example at 93.95 for two tubs) and she divides the price to quote one pack. [src: 2026-12-07-bill-scans-ifs-pricesmart-update L138-140]

**Quotation generator**
- Kaushal says the bug where adding a new item in the quotation generator got the wrong pack is fixed. [src: 2026-12-07-bill-scans-ifs-pricesmart-update L157]

**Bill scans**
- Deborah screen-shared a folder of scanned vendor bills and emailed the zip to Kaushal during the call. [src: 2026-12-07-bill-scans-ifs-pricesmart-update L165, L191]
- Some scans include USC check payment vouchers left on top of vendor invoices, which Deborah says must be excluded; some scans are in poor condition. [src: 2026-12-07-bill-scans-ifs-pricesmart-update L215]
- Deborah recalls an earlier vendor invoice where VAT was not applied and the invoice came out wrong; she wants correct prices in the master catalog. [src: 2026-12-07-bill-scans-ifs-pricesmart-update L186]

**Stock**
- Confirming and syncing a vendor invoice puts the goods into inventory; USC stock stays separate from pantry stock, and pantry work is on hold. [src: 2026-12-07-bill-scans-ifs-pricesmart-update L242-244]

**Packing list and slip**
- Kaushal says quantities given are limited to whole packs (for example 10 or 15 pounds, not 13) and the pack counts on the packing list and delivery slip match. [src: 2026-12-07-bill-scans-ifs-pricesmart-update L250-252]

**Test plan**
- Deborah wants to test from RFQ straight through to the client invoice; Kaushal and Deborah agree to a live test the next day once the catalog holds the new prices. [src: 2026-12-07-bill-scans-ifs-pricesmart-update L254-262]

**Dylan price list**
- Deborah says she already sent the latest vegetable price list from Dylan; Kaushal confirms he got the email. [src: 2026-12-07-bill-scans-ifs-pricesmart-update L265-267]
- Deborah first says the list would last 3 or 4 months, then says USC should ask Dylan for prices every month. [src: 2026-12-07-bill-scans-ifs-pricesmart-update L272-276]
- Kaushal shows a link page where a vendor could fill in prices himself; Deborah prefers to keep uploading Dylan's Excel file because he is not tech savvy. [src: 2026-12-07-bill-scans-ifs-pricesmart-update L289, L305]

**Special prices**
- Dylan sometimes gives a lower price for one ship to win a bid; Deborah enters it by hand in the cost price of that quotation and does not want it reused for other ships. [src: 2026-12-07-bill-scans-ifs-pricesmart-update L321-327]
- Deborah asks that special prices be agreed by phone and never emailed, so the inbox capture cannot pick them up as normal prices. [src: 2026-12-07-bill-scans-ifs-pricesmart-update L336-338]

## IDs
Created: decisions D-123 to D-125; requirements R-287 to R-295; questions Q-081 to Q-084; promises P-228 to P-234.
Changed: P-119 DONE.

## Data quality
Auto-transcript, heavily garbled in places. L10-47 is Agility chatter and audio trouble with no business content, and there is a gap from 00:04:15 to 00:13:18 before Deborah's first line (L48). Deborah's audio breaks up at L57-67. Several lines (L148-156, L195-213, L263-269, L309-323) are overlapping voices under the Deborah label, so speaker and order are uncertain. Garbled words kept as transcribed: SIP show / ship show, Price Mart, fat / bat for VAT, code generator, client device / client and voice for client invoice, vendor news, United stock, live batch. The scan period is said as November/December at L165 and as October/November at L178. Header duration 48m 23s.
