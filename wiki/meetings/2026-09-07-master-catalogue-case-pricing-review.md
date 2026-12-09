# 2026-09-07 Master catalogue pricing and Lawrence invoice format

Type: test feedback and working session. Raw: [raw/meetings/2026-09-07-master-catalogue-case-pricing-review.md](../../raw/meetings/2026-09-07-master-catalogue-case-pricing-review.md). Original: USC X Tidal Transcript.txt.

Summary:
1. Agility reported weekend fixes (bug reporter button, no screen blur on confirm and sync, master catalogue search by vendor invoice number), all in QA with the production push still to come.
2. Walked through case, pound and kg pricing in the master catalogue using French fries and a sauce; agreed one row per supplier per item, and box counts are being removed from item names into a separate field.
3. Discussed getting Lawrence Marketing to follow a cleaner invoice format; next steps are more vendor invoice and small RFQ tests by USC today and tomorrow, and ShipServ notifications in the inbox later.

## Attendees
Kaushal Bakrania and Preet Dave speak for Agility (inferred from 'we added', 'we are working on a feature', L28, L48). 'Deborah and Jp' is one combined label (L12, L46, L53), so Deborah's and JP's lines cannot be separated. Matthew Abraham joins late and asks how to report a bug (L19, L150-152, inferred USC). Vishal is said to be joining (L24) but never speaks. Most lines carry 'Unidentified Speaker' for both sides, and some USC lines carry Kaushal's label (for example L36, L144).

## Key points
**Fixes since Friday**
- Agility added the bug reporter button that USC could not reach before. [src: 2026-09-07-master-catalogue-case-pricing-review L28]
- The screen no longer blurs when confirming and syncing, so the text can be checked. [src: 2026-09-07-master-catalogue-case-pricing-review L30-32]
- The master catalogue can now be searched by vendor invoice number. This fix is in QA, not production yet. [src: 2026-09-07-master-catalogue-case-pricing-review L40]

**Release process**
- Fixes sit in QA, are rechecked, and everything is then pushed to production on Friday. Kaushal also expects USC to see the changes the next morning. [src: 2026-09-07-master-catalogue-case-pricing-review L40]

**Case, pound and kg prices**
- A French fries line was priced at 8 kg per case instead of 10 kg because 2 kg per piece was read instead of 2.5 kg. [src: 2026-09-07-master-catalogue-case-pricing-review L40]
- The fix for such a line is to edit the pack size in the master file from 2 to 2.5 and save. [src: 2026-09-07-master-catalogue-case-pricing-review L41-42]
- A price that looked like a case price was really a per pound price, because the vendor invoice line used pack unit case with one case equal to one pound. [src: 2026-09-07-master-catalogue-case-pricing-review L63]
- The edit button on a master catalogue item shows the conversion used to price it. [src: 2026-09-07-master-catalogue-case-pricing-review L72]
- Pricing a case line with a pack structure such as 4 packs of 2.5 kg lets the system derive per pack, pound and kg prices. [src: 2026-09-07-master-catalogue-case-pricing-review L113]
- For a case order the quote generator uses the case price times the number of cases, for example 120 for one and 240 for two. [src: 2026-09-07-master-catalogue-case-pricing-review L94]
- Old master catalogue rows from 3 September do not recalculate in the unit dropdown. A conversion bug was fixed between 3 and 7 September and new data is correct. [src: 2026-09-07-master-catalogue-case-pricing-review L126]

**One row per item**
- Agreed that the master catalogue keeps one row per supplier per item, with the latest date. [src: 2026-09-07-master-catalogue-case-pricing-review L137]
- The catalogue has about 463 items now and could pass 10,000 lines if every invoice added a row. [src: 2026-09-07-master-catalogue-case-pricing-review L130]
- With one row per supplier and item, Deborah can still search a vendor invoice number to see which items it updated. [src: 2026-09-07-master-catalogue-case-pricing-review L142]

**Boxes in item names**
- Agility is building a change to remove box counts such as '10 boxes' from master catalogue item names and keep them in a separate field. [src: 2026-09-07-master-catalogue-case-pricing-review L47-48]

**Bug reporter**
- The report button is now a dark highlighted button shown on every screen. It used to disappear inside a vendor invoice. [src: 2026-09-07-master-catalogue-case-pricing-review L152-156]

**Lawrence Marketing invoices**
- Deborah asked Lawrence to write in block letters instead of cursive and he agreed. [src: 2026-09-07-master-catalogue-case-pricing-review L195]
- Agility may give Lawrence an invoice format for full accuracy, for Lawrence only because he invoices manually and other suppliers are computerized. [src: 2026-09-07-master-catalogue-case-pricing-review L175]

**Next steps**
- ShipServ notifications are to appear in the Tidal inbox so USC does not need to open ShipServ. [src: 2026-09-07-master-catalogue-case-pricing-review L202]
- USC will enter more vendor invoices and test a small RFQ between today and tomorrow. [src: 2026-09-07-master-catalogue-case-pricing-review L207]

## IDs
Created: decisions D-016 to D-018; requirements R-040 to R-043; questions Q-016; promises P-032 to P-036.
Changed: R-037 raised again; R-025 raised again; P-024 DONE; P-025 DONE; P-026 DONE.

## Data quality
Heavily garbled auto transcript. Speaker labels are unreliable: 'Unidentified Speaker' covers both sides, 'Deborah and Jp' is one combined label, and some USC lines carry Kaushal's label (L36, L144). No start time; last timestamp 00:44:30. Garbled terms: 'pong' (likely pound), 'code generator' (quote generator), 'plant invoice' and 'potential generator' (L52), 'ius she says qa' (QA tester unclear, L40), 'TED business account' (L202), 'with caution' (probably Kaushal, L181, L193), 'pendant voices' (vendor invoices). Kaushal says both that everything is pushed to production on Friday and that USC will see changes tomorrow morning (L40, L162); which is meant is unclear. The 46 price is called per kg at L58 and per pound at L73. Case example amounts (120, 2500) are test numbers.
