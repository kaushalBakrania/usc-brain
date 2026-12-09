# 2026-09-22 Quotation Item Picker, Catalog Approval and Returns

Type: demo and test feedback. Raw: [raw/meetings/2026-09-22-quotation-picker-catalog-approval-returns.md](../../raw/meetings/2026-09-22-quotation-picker-catalog-approval-returns.md). Original: USC X Tidal (4).docx.

Summary:
1. JP and Deborah (USC) reviewed the quotation item picker with Kaushal (Agility). They want pack and case size shown, the ship's item name kept, and the supplier column and catalog icon merged into one dropdown.
2. New items entered on a quote will wait in pending review until an admin approves them. The master catalog will show each price's source (historical quotation or vendor invoice) and date, so quote prices are not mistaken for invoice prices.
3. Kaushal also showed vendor credit notes, money only and goods returns, client returns and multi-photo invoice merge. USC owes sample Price Smart bills and its standard quote and client invoice formats.

## Attendees
Spoke: Kaushal Bakrania (Agility, inferred: presents and commits to product changes, L36, L249, L316). Jp (USC, inferred: calls Deborah 'Mom', L25, L83). Label 'Matt Deborah' (USC, inferred): L53 says 'Deborah and Matthew together', so the label may cover both people. Its lines are read as Deborah because JP is addressed as 'JP' (L399) and called 'Mom' (L83). Matthew is named (L25, L282) but it is unclear whether he spoke. Vishal Mishra (Agility, inferred) spoke only before JP joined (L11-19) and is addressed at L57. Ayushi Soni (Agility, inferred) greeted JP once (L21).

## Key points
**Quotation screen: item pick-up**
- JP: when the cost unit is switched to kg, pound or pack, the screen does not show the pack or case size. He asked for a column for it, and Kaushal agreed it had been missed and will be added. [src: 2026-09-22-quotation-picker-catalog-approval-returns L33-36]
- JP: picking a catalog item replaces the vessel's item description. He wants only the price replaced. [src: 2026-09-22-quotation-picker-catalog-approval-returns L39-41]
- Deborah found that the supplier dropdown price for the bacon did not match the catalog icon view (figures as transcribed: about 55 per kg versus 62 and 77). She would take the 77 option because the 62 supplier is out of stock, but needs the pack size (24 by 200 g versus 3 by 2 kg bulk) shown next to each option to decide. [src: 2026-09-22-quotation-picker-catalog-approval-returns L59, L73-75]
- Deborah likes the case, pound, pack, kg switch because she can compare options at a glance, and wants the same view to show the supplier too. [src: 2026-09-22-quotation-picker-catalog-approval-returns L92-94]
- A tick marks the option used for the quote. Deborah said that choice (packaging and price) must carry through to the purchase order, and Kaushal said it is saved on the quote. [src: 2026-09-22-quotation-picker-catalog-approval-returns L106-109]

**Quotation: items not in the catalog**
- JP enters items with no catalog match by hand (example: item 8, 'minors') and expects future quotes to reuse that price from historical quotes. Deborah wants staff to be able to put a phone price and size on a quote, flagged as manual, without it updating the master catalog until the item is bought and invoiced. [src: 2026-09-22-quotation-picker-catalog-approval-returns L114, L143]
- Kaushal: when a quote status is changed to finalized or rejected, the prices used and the item names are stored as a historical quotation in the master catalog. [src: 2026-09-22-quotation-picker-catalog-approval-returns L118-122]
- Today there is no way to enter a price or supplier by hand on a quote line. Kaushal said an item with no match will get an add option asking for name, category, price, unit, supplier and conversions, and staff will not need to open the master catalog. [src: 2026-09-22-quotation-picker-catalog-approval-returns L150, L160, L166]
- Items added from a quote wait in pending review and enter the master catalog only after an admin approves them. Deborah wants the quote to be able to go out meanwhile. [src: 2026-09-22-quotation-picker-catalog-approval-returns L180-185]
- Deborah: on hardware quotes the ship may buy only about 15 of 100 items, so quote-only prices must not go straight into the master catalog, which has to stay accurate. [src: 2026-09-22-quotation-picker-catalog-approval-returns L187, L195]

**Master Catalog: sources and accuracy**
- Kaushal: the Master Catalog is meant to be the source of truth. Quote prices stay in the one catalog with a source label (historical quotation or vendor invoice) and a date, not in a separate quotes section. [src: 2026-09-22-quotation-picker-catalog-approval-returns L216-222]
- Deborah: a vendor invoice price is accurate, a quote price is about 90 percent accurate (phone and email prices), and she treats a price as 100 percent only once it is bought and paid. For an old quote price she would decide whether to ask the supplier again. [src: 2026-09-22-quotation-picker-catalog-approval-returns L223, L227, L239]

**Item names on the quote**
- Deborah: ship staff use their own item names and she wants those kept, with USC's name put in remarks. Kaushal said the name and requested quantity from the RFQ will stay as received. [src: 2026-09-22-quotation-picker-catalog-approval-returns L243-249]

**Merged item and supplier dropdown**
- The supplier column and the catalog icon dropdown will be merged into one dropdown. Packaging and supplier are added to it, and category and subcategory are removed. [src: 2026-09-22-quotation-picker-catalog-approval-returns L256-259, L276, L302]
- Deborah clicked an option in the item dropdown and was told the price would change, but the line kept the supplier column price. She wants one place to make the choice that then flows through the whole system. Kaushal will think about it, update QA and show it. [src: 2026-09-22-quotation-picker-catalog-approval-returns L305-316]

**Vendor bills and returns**
- Deborah likes the vendor invoice review screen with boxes to check before saving and expects staff to catch data entry mistakes. Kaushal said only the necessary information is shown in that check box. [src: 2026-09-22-quotation-picker-catalog-approval-returns L319-326]
- Credit notes for vendors are added. Deborah reported a bug that the return reason does not show on the credit note PDF, and Kaushal said the reason will be added to the export. [src: 2026-09-22-quotation-picker-catalog-approval-returns L331-333]
- Kaushal explained money only returns are for goods that never arrived (ordered 8, got 7) and goods going back are for items actually returned, such as damaged or about to expire. [src: 2026-09-22-quotation-picker-catalog-approval-returns L335]
- Client returns (goods sent back by a ship): Deborah wants to choose between keeping the goods in stock (fast moving items) or sending them straight back to the supplier (expiry too close). Kaushal said there are three options and a vendor credit note is created when goods go straight to the vendor. There is one return type for vendors and one for clients. [src: 2026-09-22-quotation-picker-catalog-approval-returns L350-351, L356]

**Invoice upload and formats**
- Several photos or PDFs can now be put in order and combined into one invoice PDF inside the system, so users no longer need an outside PDF website. All pages count as one invoice. [src: 2026-09-22-quotation-picker-catalog-approval-returns L390-396]
- Price Smart bills are the main bill type still to work on because they carry product codes. JP asked if USC should send the actual bills and Kaushal said yes. [src: 2026-09-22-quotation-picker-catalog-approval-returns L365-367]
- Kaushal asked for USC's formats for quotations and client invoices, which the system must produce as PDF and Excel. JP wants the USC logo on them. [src: 2026-09-22-quotation-picker-catalog-approval-returns L369-376, L382]

**Training and rollout**
- Kaushal will give a demo and documents on using each module once the features are done, and a chatbot will explain the app to confused users. [src: 2026-09-22-quotation-picker-catalog-approval-returns L339-341]

## IDs
Created: decisions D-036 to D-041; requirements R-070 to R-081; questions Q-028 to Q-029; promises P-059 to P-067.
Changed: P-047 DONE.

## Data quality
Auto-generated transcript with many garbled words (for example 'pathogen' probably means packaging, 'court' means quote, 'MasterCard' means Master Catalog, 'tricky bacon' means streaky bacon, 'shift' means ship, 'inverse' means invoice; names such as Dhaval, Aditya, Devang appear where the audio was garbled). Header says 1h 10m 48s, but meeting content ends at about 00:53 with goodbyes (L405-407). L408 is one long junk tail after the goodbyes (unrelated talk about doors, safety and a house) and was ignored. L10-20 are garbled pre-call chat and JP joins at L23. Figures such as 55, 62 and 77 for the bacon are as transcribed and uncertain. Deborah's answer on staff updating catalog conversions (L130) is garbled, so it is not recorded as a decision.
