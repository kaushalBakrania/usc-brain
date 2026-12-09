# 2026-10-23 Case conversion bug and vendor invoice price demo

Type: test feedback and demo. Raw: [raw/meetings/2026-10-23-case-conversion-vendor-invoice-price-demo.md](../../raw/meetings/2026-10-23-case-conversion-vendor-invoice-price-demo.md). Original: USC X Tidal (16).docx.

Summary:
1. Preet showed the fixes for USC's two logged bugs: description and packing columns are on the client invoice, the TT cost price column comes with the next push, and a demo showed a vendor invoice price (cabbage) flowing to the client invoice and inventory.
2. Case conversion on vendor POs works for unit lines but not for weight lines (kg, oz, g). Preet agreed to extend it to quantity and to show the case pack size, today if he can or Monday 2026-10-26.
3. USC will test end to end over the weekend. Preet will push to master today and turn off PO sending to real vendors during testing. Open: BBQ sauce conversion, Hako vendor name match, a list of items not supplied.

## Attendees
Preet Dave and Ayushi Soni speak for Agility (inferred from the attendee list and Preet presenting the app, L31). Label 'deborah' reads as Deborah (USC, inferred: Preet addresses her side, and she calls the other speaker JP at L178). Label 'Deborah Abraham' reads as JP (USC, inferred: Preet asks 'JP, do you wanna' and this label answers, L159-160; this label also shares a screen, L324). The two USC labels may be swapped in places. A person called 'mom' is said to have joined by phone (L28) and has no line. Ayushi only speaks in short, garbled lines.

## Key points
**Fixes shown**
- The client invoice now shows the description and packing details columns USC asked for; new client invoices show them. [src: 2026-10-23-case-conversion-vendor-invoice-price-demo L33]
- Preet read out the two bugs USC logged: case splitting not working, and a column for cost price (transcribed as 'cost trace'). [src: 2026-10-23-case-conversion-vendor-invoice-price-demo L31]
- A button to assign a vendor invoice to a vessel is built (transcribed as 'assign a message'). [src: 2026-10-23-case-conversion-vendor-invoice-price-demo L128, L142]

**Case conversion**
- Deborah explained the bug: when ordering by case on a vendor PO, the line shows the loose unit count instead of cases with the case pack size. [src: 2026-10-23-case-conversion-vendor-invoice-price-demo L42-43]
- Preet said pack info carries over from the quotation and confirmed order, and when the client asks for 20 and a case is 24 the system asks whether to buy one case. [src: 2026-10-23-case-conversion-vendor-invoice-price-demo L52-54]
- Weight requests such as 15 kg of butter are not converted to a case quantity. Price conversion works, quantity conversion does not. [src: 2026-10-23-case-conversion-vendor-invoice-price-demo L72, L85-86]
- Preet agreed to extend the conversion to quantity as a small change. [src: 2026-10-23-case-conversion-vendor-invoice-price-demo L91]

**Vendor invoice to client invoice**
- After a vendor invoice is attached at the vendor PO the system shows whether it matches and how much lower or higher the price is, and asks for confirmation. [src: 2026-10-23-case-conversion-vendor-invoice-price-demo L165-167]
- Demo: the cabbage cost on the client invoice (1658 as transcribed) became 14 after the vendor invoice was attached, and the markup rose from the 30% used at quotation to 54% (figures partly garbled). [src: 2026-10-23-case-conversion-vendor-invoice-price-demo L126, L200-201]
- Two steps are needed for the price to reach the client invoice: confirm and sync on the vendor invoice, then attach it at the vendor PO. [src: 2026-10-23-case-conversion-vendor-invoice-price-demo L204-206]

**Pricing**
- Deborah restated that vegetables and fruits use a fixed monthly price, while other items take the vendor invoice price into the master catalogue. [src: 2026-10-23-case-conversion-vendor-invoice-price-demo L229-232]

**Camacho Bros PO**
- On a PO changed to Camacho Bros, lines #7 and #8 could not convert to cases because the supplier did not have the item in the system. Preet said to add it manually and the vendor invoice upload will then add it to the master catalogue. [src: 2026-10-23-case-conversion-vendor-invoice-price-demo L264-267]

**BBQ sauce line**
- BBQ sauce line #9 showed 12 pieces and did not switch to cases after convert to cases was clicked. Preet suspects a refresh delay. [src: 2026-10-23-case-conversion-vendor-invoice-price-demo L280-283, L321]

**Testing safety**
- A test PO accidentally reached a real supplier. JP asked for PO sending to be turned off until testing is done; Preet agreed. [src: 2026-10-23-case-conversion-vendor-invoice-price-demo L302-310]

**Units**
- JP and Deborah stated the ounce rule: always the solid ounce, 16 ounces equals 454 grams, even when converting to litres. [src: 2026-10-23-case-conversion-vendor-invoice-price-demo L381, L425]

**Vendor matching**
- A tomato juice line from Hako could not be selected and the vendor showed as not existing; Preet said the vendor invoice name differs from the stored vendor name and offered fuzzy matching. [src: 2026-10-23-case-conversion-vendor-invoice-price-demo L396-401]

**Items not supplied**
- Items nobody can supply must be deleted by hand from the client invoice. Deleted items stay in the backend but are not visible in the front end. [src: 2026-10-23-case-conversion-vendor-invoice-price-demo L359-361]

**Two orders, same ship**
- If one ship sends two food orders with similar items, each becomes its own vendor PO (transcribed as window P.O.s) and the system does not mix them. [src: 2026-10-23-case-conversion-vendor-invoice-price-demo L181, L192]

**Wrap up**
- Preet's team runs end-to-end tests daily. Preet said the vendor invoice and client invoice modules can finally be closed. [src: 2026-10-23-case-conversion-vendor-invoice-price-demo L336, L465]
- No Monday call is scheduled. USC will send feedback and then both sides decide if they meet Monday 2026-10-26. [src: 2026-10-23-case-conversion-vendor-invoice-price-demo L481]
- Preet will try to finish the case conversion fix today, otherwise Monday. [src: 2026-10-23-case-conversion-vendor-invoice-price-demo L483-487]

## IDs
Created: decisions D-084 to D-085; requirements R-174 to R-186; questions Q-054 to Q-057; promises P-141 to P-149.
Changed: R-166 raised again; P-132 DONE; P-134 DONE; P-137 DONE; P-133 DONE.

## Data quality
The header says 4h 0m but the lines end at 00:56:32. The first 8 minutes are waiting and audio trouble. Speaker labels 'deborah' and 'Deborah Abraham' look swapped or merged in places, so USC speaker names are inferred. Heavy garbling: 'window' stands for vendor, 'cross space' and 'oil price' for cost price, 'KZ conversion', '15 million minutes', '8, 13%' and 'Selford 3' are unclear. Noise tokens such as Ansh, Fin, Raz and Paul carry no meaning. Ayushi's last lines (L482-495) are garbled and were left out.
