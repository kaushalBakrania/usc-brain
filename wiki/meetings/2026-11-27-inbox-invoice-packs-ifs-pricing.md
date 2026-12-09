# 2026-11-27 Tidal demo: inbox, invoices, pack changes, IFS prices

Type: demo and requirements. Raw: [raw/meetings/2026-11-27-inbox-invoice-packs-ifs-pricing.md](../../raw/meetings/2026-11-27-inbox-invoice-packs-ifs-pricing.md). Original: USC X Tidal (26).docx.

Summary:
1. Preet showed the improved inbox (automatic classification, an Others section) and Kaushal demoed client invoice updates: split by category, cash payment and a per-client TT rate, plus vendor bill matching and catalogue duplicate checks.
2. A tomato sauce test with a changed pack (24 x 15 oz quoted, 12 x 30 oz bought) showed Tidal does not yet recognise pack size changes on vendor bills or client invoices; Kaushal will rework it.
3. A long IFS price list discussion (about 700 items) covered vendor choice, average price, item matching, quarterly accuracy and IFS now sending only missing prices. USC will send October and November bill photos as a zip, plus the IFS files.

## Attendees
Spoke: Kaushal Bakrania (Agility, inferred, L62), Preet Dave (Agility, inferred, L24), deborah (USC, inferred, L93), Jean-Paul Abraham / JP (USC, inferred, L668). USC speakers use names like Vishal and Dhaval that look garbled (L15, L320). From L661 on, most Kaushal and Preet lines are near duplicates of each other, so attribution between the two is uncertain. L336 contains 'Ayushi' under the Kaushal label.

## Key points
**Inbox**
- Preet showed improved email classification: an email thread moves from RFQ to quotation to confirmed order as the work is done in Tidal. [src: 2026-11-27-inbox-invoice-packs-ifs-pricing L27]
- If the AI tags an email wrongly the user changes the tag from a drop-down; tagging an email as RFQ creates the quotation. [src: 2026-11-27-inbox-invoice-packs-ifs-pricing L27, L37]
- Non-business mail goes to an Others section and is removed from Tidal after seven days. [src: 2026-11-27-inbox-invoice-packs-ifs-pricing L29]
- Moving or deleting an email in Tidal does not change the real Outlook or Gmail inbox. [src: 2026-11-27-inbox-invoice-packs-ifs-pricing L51]

**Client invoice**
- A split by category button lets one RFQ produce separate client invoices per budget category. [src: 2026-11-27-inbox-invoice-packs-ifs-pricing L64]
- A client with a custom TT rate (example 7) gets a switch to TT on the invoice. Only that invoice converts at the custom rate; the rest of Tidal stays at 6. Deborah expects to give such a client both a US and a TT invoice. [src: 2026-11-27-inbox-invoice-packs-ifs-pricing L72, L81]
- Price-up warning: the vendor cost rose to 168 against 160 quoted, so the markup fell from 30 to 23. Kaushal said USC can decline a line that is no longer sustainable. [src: 2026-11-27-inbox-invoice-packs-ifs-pricing L163-165, L167]
- Short supply: only 24 lb of 30 lb arrived. USC bills 24 and attaches a later vendor invoice to the same PO to add the missing 6 lb. [src: 2026-11-27-inbox-invoice-packs-ifs-pricing L183, L189]
- Bonded store: IFS once asked for some lines to move to bonded. That becomes a separate invoice with the next number, while lines keep the RFQ sequence. [src: 2026-11-27-inbox-invoice-packs-ifs-pricing L215-221]

**Vendor bill**
- Demo: a confirmed order became a PO and five vendor invoices were attached, matched to the PO by number first and then by lines, and reconciled. [src: 2026-11-27-inbox-invoice-packs-ifs-pricing L123]

**Catalogue**
- Duplicate catalogue rows were stopped: confirm and sync now updates the existing item and asks before creating a new one. [src: 2026-11-27-inbox-invoice-packs-ifs-pricing L127, L131]

**Pack changes**
- Deborah explained how she handles a size she cannot get: split the line, put the other part on a new line at the bottom, or bill by weight and round up to whole tins. [src: 2026-11-27-inbox-invoice-packs-ifs-pricing L231, L251]
- JP wants Tidal to work out the new margin when a bigger pack is bought. Bigger packs usually raise the markup, while an expensive niche brand can drop to 0 percent. [src: 2026-11-27-inbox-invoice-packs-ifs-pricing L289, L296, L301]
- Test with tomato sauce: quoted 24 x 15 oz, bought 12 x 30 oz. The vendor bill and the client invoice did not take the new pack, so the client invoice still showed 24 x 15 oz. [src: 2026-11-27-inbox-invoice-packs-ifs-pricing L376, L385]
- Kaushal will rework pack size handling so a changed pack size is counted even when the case count looks the same. [src: 2026-11-27-inbox-invoice-packs-ifs-pricing L427-429]

**IFS price list**
- The IFS list has about 700 items. Kaushal is still building it and cannot match everything to the master catalogue yet. [src: 2026-11-27-inbox-invoice-packs-ifs-pricing L86, L447]
- The same cut can have separate IFS item codes by origin (rump from New Zealand, Uruguay or USA). Deborah quotes the cheaper origins for IFS and names what she quoted in the remarks. [src: 2026-11-27-inbox-invoice-packs-ifs-pricing L453, L457]
- Deborah does not want the cheapest vendor auto-picked, because a stock-out over a three-month price period loses money. She wants the vendor prices and an average shown, and says JP chooses the figure. [src: 2026-11-27-inbox-invoice-packs-ifs-pricing L528, L534]
- Deborah reviews price list items by hand from invoice price changes and says a full list takes her about a month; Kaushal estimated 3-4 hours with Tidal. [src: 2026-11-27-inbox-invoice-packs-ifs-pricing L577, L580]
- IFS now sends only the items missing prices, so USC no longer sees its old prices and cannot catch wrong low ones before supplying. [src: 2026-11-27-inbox-invoice-packs-ifs-pricing L604, L610]

**Portals**
- Agility asked CProc to connect it to USC; CProc replied that it will pass Agility to its sales team for integration steps. ShipServ also gives an API. [src: 2026-11-27-inbox-invoice-packs-ifs-pricing L678, L686]
- JP said ShipServ gave a statement but he still waits for the invoices and statements he asked for. [src: 2026-11-27-inbox-invoice-packs-ifs-pricing L668]

**Data loading**
- USC will photograph vendor invoices, one photo per invoice, and send them as a zip so Agility can load them into the master file. [src: 2026-11-27-inbox-invoice-packs-ifs-pricing L98, L106]

## IDs
Created: decisions D-114 to D-118; requirements R-264 to R-277; questions Q-076 to Q-078; promises P-212 to P-218.
Changed: R-261 raised again; P-206 DONE; P-207 DONE; Q-075 ANSWERED.

## Data quality
Auto transcript, heavily garbled in places. Names are inconsistent (Vishal, Dhaval, Devang, Bhushan). Garbled words seen: 10 for tin, mock-up for markup, priceless for price list, friend invoice for vendor invoice, ramp for rump. Numbers at L76 and L334 are unreliable. L334-L336 and L119-L125 are partly noise. From L661 on, Kaushal and Preet lines are near duplicates (two sources), so who said what is unclear. Time zone not stated. Last line L724 is the transcription stop notice. JP says he has to go at L624 but speaks again from L668.
