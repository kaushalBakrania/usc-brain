# 2026-12-01 JP real-bill test: packs, Ocado, PriceSmart

Type: test feedback. Raw: [raw/meetings/2026-12-01-real-bill-test-pack-ocado-pricesmart.md](../../raw/meetings/2026-12-01-real-bill-test-pack-ocado-pricesmart.md). Original: USC X Tidal (27).docx.

Summary:
1. JP ran a full test with real vendor bills from past orders. The quotation and PO worked, and he plans to use Tidal for his first real quotation the same day.
2. Main defects: pack and unit data does not carry between PO, bill and client invoice (whole-case shrimp billing, supplier change, a 12 by 32 line), and a bill from one Ocado company would not match a PO made to the other. Kaushal is unifying pack reading and will look for the unit root cause.
3. Deborah set billing and packing rules: invoice shows packs and pack size, billed must equal packed, alert on any mismatch. PriceSmart bills read codes, prices and VAT but not names, so Kaushal will look up item data on the PriceSmart website. JP owes the IFS file and the scanned vendor invoices.

## Attendees
Spoke: Jean-Paul Abraham (JP, USC, inferred from 'our system' L19 and 'my colleagues' L103), deborah (USC, inferred from billing and stock man remarks L129-131; joined late L79; JP says 'mom is not joining' at L14 and 'Is that mom?' at L290, relationship inferred), Kaushal Bakrania (Agility, inferred from 'once I push new update' L37). Ayushi Soni and Preet Dave (Agility, inferred, header only) say greetings only L10-18. JP calls Kaushal 'Kalpesh' at L89, likely a garble. From L497 on is an unrelated personal family conversation, not part of the meeting.

## Key points
**Test results**
- JP ran a full test with real vendor bills based on past orders. He says the quotation worked and USC could use it now. [src: 2026-12-01-real-bill-test-pack-ocado-pricesmart L19]

**Pack handling**
- After JP changed a supplier on a PO line, he had to enter the packaging by hand. Kaushal confirmed that is how it works for now. [src: 2026-12-01-real-bill-test-pack-ocado-pricesmart L34-35]
- Kaushal says pack and case data does not carry from one PO to another, or from confirmed order to client invoice, because pages read packs differently. Agility is merging them into one pack reading function. [src: 2026-12-01-real-bill-test-pack-ocado-pricesmart L37]
- A shrimp line (16 to 20 count) was ordered by mistake at 27.15 kg, 6 cases by JP's later count (he says four cases at L56). The vessel wanted about 10 kg and the client invoice gives no way to bill only 2 cases. [src: 2026-12-01-real-bill-test-pack-ocado-pricesmart L56, L66]
- The client invoice offers accept all 27 kg or keep 10 kg with the rest to stock. Kaushal says this does not work in practice because a pack cannot be broken and the system does not know that. [src: 2026-12-01-real-bill-test-pack-ocado-pricesmart L71-73]
- JP wants only whole-pack weights offered, for example 9.5 kg or 9.7 kg and never 9.6 kg. [src: 2026-12-01-real-bill-test-pack-ocado-pricesmart L108]

**Billing and packing**
- Deborah wants the client invoice to show the chosen packing, for example 2 cases and 1 pack, plus the pack size, so the client and the stock man can see it. [src: 2026-12-01-real-bill-test-pack-ocado-pricesmart L123-127]
- Deborah says what is billed must be what is packed, because billing is what the vessel pays for. [src: 2026-12-01-real-bill-test-pack-ocado-pricesmart L129]
- Deborah says the stock man sometimes packs something different from the invoice, or rejects shrimp on quality. She wants an alert on the invoice side when packed goods differ from what was billed. [src: 2026-12-01-real-bill-test-pack-ocado-pricesmart L145-149]

**Vendor identity (Ocado)**
- A Brussels sprouts bill from Ocado lined up with the PO (2 cases, 450 gram) but was not billed on the client invoice. [src: 2026-12-01-real-bill-test-pack-ocado-pricesmart L155]
- Kaushal found the cause: the PO went to one Ocado vendor record and the bill matched another, so the system treats them as different vendors and blocks the bill for that vessel. [src: 2026-12-01-real-bill-test-pack-ocado-pricesmart L161]
- Deborah says Ocado Foods and Ocado Distribution are two subsidiaries that USC pays separately, so they must stay separate vendors. [src: 2026-12-01-real-bill-test-pack-ocado-pricesmart L171]

**Units on client invoice**
- A 12 by 32 line was not billed on the client invoice. JP suspects the system treats one liter as 32 (ounces, garbled). Kaushal sees a unit differs flag and a price coming from 'PU' (garbled). [src: 2026-12-01-real-bill-test-pack-ocado-pricesmart L221, L227]
- Kaushal says most problems come from unit changes between RFQ, PO and invoice now that quotation to PO works. He will find the root cause. [src: 2026-12-01-real-bill-test-pack-ocado-pricesmart L235-238]

**Matching and reconciliation**
- For an LJ Williams bill with assorted items, the client invoice could not find the items. JP had to open reconciliation and match each item himself. [src: 2026-12-01-real-bill-test-pack-ocado-pricesmart L245-247]

**PriceSmart**
- JP uploaded a PriceSmart bill. The system read item codes, prices and VAT correctly but did not fill in item names. [src: 2026-12-01-real-bill-test-pack-ocado-pricesmart L52, L266]
- Deborah suggested showing the other PriceSmart document (the online receipt with a picture and size per item). JP said no: it has no unit prices, only extension prices and quantities, and Kaushal already has the PriceSmart linker. [src: 2026-12-01-real-bill-test-pack-ocado-pricesmart L289-293, L300]
- Kaushal says the roughly 700 PriceSmart items from JP's Excel are in the master catalogue. A new item is entered once and item memory recalls it next time. [src: 2026-12-01-real-bill-test-pack-ocado-pricesmart L301]
- Kaushal plans an automation script, not the PriceSmart API, that searches the PriceSmart website per item number and saves the results to Excel. [src: 2026-12-01-real-bill-test-pack-ocado-pricesmart L325]
- JP's PriceSmart Excel list is now about 1500 items. Kaushal would take the item code from it and the rest from the website. [src: 2026-12-01-real-bill-test-pack-ocado-pricesmart L385-391]
- Deborah recalls the PriceSmart site once showed a bread crumb pack as 2 grams when it was 2 kilograms, so site data can be wrong and staff still need common sense. [src: 2026-12-01-real-bill-test-pack-ocado-pricesmart L403-405]

## IDs
Created: decisions D-119 to D-122; requirements R-278 to R-286; questions Q-079 to Q-080; promises P-219 to P-227.
Changed: none.

## Data quality
Auto transcript with heavy garbling (for example 'builds' for bills, 'PU' and 'VO' near PO, 'a card' and 'cardo' near Ocado, 'path' near pack, 'longs' near ounces, 'Price Mod' near PriceSmart). Header duration is 1h 14m 46s, but the meeting talk ends near 00:52:39 (L496). L497 is one long untimestamped block of an unrelated personal and family conversation, probably an open mic after the others left, and is excluded. L340-348 and L413-490 are small talk (holidays, AI news) and are excluded. JP says 'client invoice' while the PriceSmart screens look like vendor bill upload (Kaushal asks 'vendor invoice' at L269). JP says four cases at L56 and six at L66. L30 ('case on 68'), L380 and L381 are too garbled to use.
