# 2026-08-31 Vendor invoice test review, pack units and meat entries

Type: test feedback. Raw: [raw/meetings/2026-08-31-vendor-invoice-units-meat-boxes.md](../../raw/meetings/2026-08-31-vendor-invoice-units-meat-boxes.md). Original: Tidal X USC (2).docx.

Summary:
1. Agility walked Deborah and Matthew through Deborah's Google Sheet of vendor invoice test issues: unit terms such as C24 vs case, item memory, duplicates, pack conversions and price entry.
2. Rules confirmed: unit size is a measurable unit such as LBS or kg, price is per pack unit, the same item in different packaging stays as separate rows, and wrong data after sync is fixed by hand in the master catalog.
3. Open: how to enter meat sold by weight in boxes of varying weight, and how to keep box notes out of later POs while still sending pack size. Agility will come back with solutions. The bug reporter and client preferred vendors were also shown.

## Attendees
Spoke: Deborah (USC, inferred from her staff, stock man and ship customers, L10, L314, L409), matthew abraham (USC, inferred: he calls Deborah 'mum' at L18 and L307), Kaushal Bakrania (Agility, inferred: he demos the system and says 'we have introduced', L468), Vishal Mishra (Agility, inferred from the hint only; says goodbye at L522). Kaushal calls Deborah 'Debra' at L27 and L55, an ASR variation. JP did not speak.

## Key points
**Unit terms and item memory**
- Deborah worried that staff entry errors such as C24 instead of case would force the administrator to keep correcting the master file. [src: 2026-08-31-vendor-invoice-units-meat-boxes L14]
- Kaushal said item memory fixes this after the first entry of an item: the next invoice with that item code gets case automatically, so only the first entry needs care. [src: 2026-08-31-vendor-invoice-units-meat-boxes L44]
- Kaushal offered to accept only unit terms the system already recognizes in vendor invoices, using a drop down on the unit field. [src: 2026-08-31-vendor-invoice-units-meat-boxes L48, L52]

**Duplicates and search**
- The vendor invoice search box matches vendor, vessel and invoice number, and also text inside documents, which is why searching 4434100 showed two invoices. [src: 2026-08-31-vendor-invoice-units-meat-boxes L65-67]
- A renamed PDF with the same invoice number uploads but is flagged duplicate and cannot be confirmed and synced. [src: 2026-08-31-vendor-invoice-units-meat-boxes L113]
- Uploading the exact same PDF again is refused and the duplicate is discarded. [src: 2026-08-31-vendor-invoice-units-meat-boxes L115]

**Conversions**
- A conversion entered on a vendor invoice is stored in the master catalog and used on new RFQs. [src: 2026-08-31-vendor-invoice-units-meat-boxes L133]
- Different conversions for the same item can sit side by side, the item is not duplicated. [src: 2026-08-31-vendor-invoice-units-meat-boxes L157, L165]

**Packaging**
- The same item in different packaging (for example 20 kg vs 1 kg) appears as separate rows in the master catalog. [src: 2026-08-31-vendor-invoice-units-meat-boxes L209]
- The quotation generator picks one price and lists the other packaging of the same item in the supplier drop down. [src: 2026-08-31-vendor-invoice-units-meat-boxes L237]

**Entry rules**
- Unit size must be a measurable unit such as LBS or kg. Kaushal said a wrong first entry only has to be fixed once because item memory then carries it. [src: 2026-08-31-vendor-invoice-units-meat-boxes L273, L277]
- For eggs, one case is 360 pieces in the master catalog and per piece and per dozen prices are worked out by the system. [src: 2026-08-31-vendor-invoice-units-meat-boxes L305]
- A wrong value that went to the master file after sync must be corrected by hand in the master catalog. [src: 2026-08-31-vendor-invoice-units-meat-boxes L331]

**Meat entries**
- Deborah said meat box weights vary, so a box count does not fix the pounds. [src: 2026-08-31-vendor-invoice-units-meat-boxes L362]
- Kaushal said the case conversion was only implemented last week and is still being tested. [src: 2026-08-31-vendor-invoice-units-meat-boxes L398]

**Box counts and POs**
- Deborah uses the box count in the line text (for example 11 boxes) on the client invoice and packing list so the stock man can pull the right boxes for the ship. [src: 2026-08-31-vendor-invoice-units-meat-boxes L409-416]
- Kaushal raised that such box notes in item text would carry into the next PO and proposed stripping them. [src: 2026-08-31-vendor-invoice-units-meat-boxes L441]

**Bug reporter**
- Agility showed the report a bug feature: a screenshot with box, arrow, draw and blackout tools, sent to Agility with its status shown back to the user. [src: 2026-08-31-vendor-invoice-units-meat-boxes L478-484]

**Preferred vendors**
- The client record now holds preferred vendors that get priority when an RFQ arrives from that client. [src: 2026-08-31-vendor-invoice-units-meat-boxes L507]

## IDs
Created: decisions D-010 to D-011; requirements R-020 to R-027; questions Q-009 to Q-012; promises P-016 to P-019.
Changed: none.

## Data quality
Auto transcript, many garbled lines. Item and vendor names are unreliable (for example 'Iron Man' at L36 and L207 is not a clear item, the preferred vendor names at L505-507 are garbled, 'Lawrence' at L140 and L464 is unclear). 'impact unit' at L269 reads as pack unit, 'breakers' at L444 reads as brackets, 'to sleep' at L69 is garbled. Many dollar figures and counts were read from a shared Google Sheet that is not in the transcript, so some numbers (for example 12334, 6500, 27.5, 221) are uncertain and were left out or quoted as heard. Header says 1h 5m 57s, last spoken line is at 00:59:29. Meeting type is TO-BE-SET in the source.
