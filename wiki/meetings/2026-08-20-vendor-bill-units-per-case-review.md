# 2026-08-20 Tidal and USC vendor bill units review

Type: test feedback. Raw: [raw/meetings/2026-08-20-vendor-bill-units-per-case-review.md](../../raw/meetings/2026-08-20-vendor-bill-units-per-case-review.md). Original: Tidal X USC (1).docx.

Summary:
1. Deborah walked through her Google Sheet comments on test vendor bills (mainly Westco and a handwritten supplier bill) while Kaushal explained how units per case, total units, unit size and pack unit drive inventory and pricing.
2. Agreed entry rules: leave units per case empty for items counted in pieces, put 1 for a bulk case, enter meats and fish in kg with unit size 1 kg, and use a weight in kg as unit size when a count item must be sold by kg.
3. Kaushal will fix the sync that accepted empty total units, look at automatic per kg pricing, check kg conversion on the client invoice, and said most discussed changes go live in production the next day.

## Attendees
Spoke: Kaushal Bakrania (Agility, inferred: runs the app screen and explains system rules, L12-14), DEBORAH (USC, inferred: enters vendor bills and bills vessels, L31, L284), matthew abraham (USC, inferred: raises USC billing and supplier points, L164-172, L538-542). Deborah addresses 'JP' (L85, L110, L163) but no speaker is labelled JP, so JP may be the same person as the matthew abraham label or someone listening. Header says transcription was started by Ayushi Soni, who does not speak.

## Key points
**Units per case and total units**
- Units per case stays optional for now but becomes mandatory when the pack unit is case. Items counted in pieces keep it empty, because entering 1 would imply a case exists. [src: 2026-08-20-vendor-bill-units-per-case-review L14-20]
- With units per case empty, total units stays empty and the bill cannot be confirmed and synced to inventory. In the tested chicken bill the sync was accepted anyway, which Kaushal called a mistake he will fix. [src: 2026-08-20-vendor-bill-units-per-case-review L36-40, L54]
- After a bill is synced to inventory, editing it no longer shows a sync button, so a second inventory entry cannot be made. Kaushal said the change is done but not yet on Deborah's system. [src: 2026-08-20-vendor-bill-units-per-case-review L78-80]

**Pack unit and price**
- When the pack unit is case, the price kept in the master catalogue is per case. [src: 2026-08-20-vendor-bill-units-per-case-review L26]

**Inventory view**
- Inventory shows cases or kg depending on how the line was stored, and Kaushal can show both. A line of 5 cases of 15 kg shows as 75 kg and 5 cases. [src: 2026-08-20-vendor-bill-units-per-case-review L103, L415-418]

**Selling meats by kg**
- Deborah says USC bills about 99% of the time by kg, so fresh meat and fish lines will be entered in kg as her standard. [src: 2026-08-20-vendor-bill-units-per-case-review L171-177]
- Kaushal's recipe for a kg line: pack unit kg, quantity in kg, units per case empty, total units equal to quantity, unit size 1 kg. [src: 2026-08-20-vendor-bill-units-per-case-review L115-119]
- The per kg price is entered by hand because the bill quotes per 15 kg case, so staff divide. In the test the line reconciled once the price came from the 670 line total over 30 kg; the other figures in the exchange are garbled. [src: 2026-08-20-vendor-bill-units-per-case-review L127, L149-156]
- A case saved in inventory can be split from inside, but a split case is priced by case on the client invoice, not by kg. [src: 2026-08-20-vendor-bill-units-per-case-review L170-172]

**Order flow**
- Deborah described the cycle: RFQ, confirmed order with adjusted quantities, vendor POs, drivers collect goods, vendor invoices uploaded into inventory, then a client invoice per ship where quantities are changed per line from inventory. [src: 2026-08-20-vendor-bill-units-per-case-review L280-284]

**Buying more than the ship asked**
- A frozen bulk case is hard to break, so USC often ships whole cases and decides how far it may exceed the request. Surplus goes to stock (tuna example: 36 tins wanted, two cases of 24 bought, 12 to stock). [src: 2026-08-20-vendor-bill-units-per-case-review L288-296, L304]
- Vessels receive loose items, so they are priced as loose units even when stock is held in cases. [src: 2026-08-20-vendor-bill-units-per-case-review L297-301]

**Meat weights**
- A beef line was ordered at 40 kg and billed at 38.7 kg; the system took unit size 40 from an 'average 40' description. Kaushal confirmed the exact billed weight goes into inventory for meat. [src: 2026-08-20-vendor-bill-units-per-case-review L310-315]

**Corn on the cob and layers**
- Corn on the cob comes as 6 packs per case with 8 ears per pack. Splitting is one layer only, so a case can be broken into its 6 packs and no further. [src: 2026-08-20-vendor-bill-units-per-case-review L318, L345-347]
- Pieces cannot be converted to kg. If the weight of one pack is known (for example 1.5 kg), it is entered as unit size and the system can then break by kg; the count goes in the description. [src: 2026-08-20-vendor-bill-units-per-case-review L361-367]

**AI learning**
- Corrections teach the system: after a couple of corrected bills the same item comes out right. Pack unit and unit size repeat per item, quantity does not. [src: 2026-08-20-vendor-bill-units-per-case-review L479-487]
- Learning needs the same item name each time; the same words in a different order are treated as a different item. [src: 2026-08-20-vendor-bill-units-per-case-review L515-521]

**Handwritten supplier bill**
- A handwritten bill from supplier Lawrence was misread (pounds not clearly visible). Deborah will ask him for block letters; Matthew thinks the supplier should issue a typed invoice. [src: 2026-08-20-vendor-bill-units-per-case-review L475, L490, L542]
- The supplier bills 480 lb which is 24 boxes. Deborah wants the box count in the description so packers and the vessel see it; Kaushal said writing it in the description does not affect inventory. [src: 2026-08-20-vendor-bill-units-per-case-review L526-539, L564]

**Item clean-up**
- Junk such as 'shipping' or a vessel name came up as an item. Deborah expects to be able to delete such items; Kaushal said staff will photograph items before adding them so junk does not build up. [src: 2026-08-20-vendor-bill-units-per-case-review L386-390]

**Release**
- Kaushal said he had put most of the week's changes on the QA site, with a Friday release to production. [src: 2026-08-20-vendor-bill-units-per-case-review L593-595]

## IDs
Created: decisions D-004 to D-009; requirements R-012 to R-019; questions Q-006 to Q-007; promises P-009 to P-014.
Changed: none.

## Data quality
Transcript starts mid-conversation at 00:00:14. There is a gap from 00:10:47 to 00:12:25 and Kaushal dropped out when his laptop died around 00:21:29 and returned at 00:23:38. Lines L64-L68 and L86-L95 are noise. Many words are garbled: 'pongs' (probably pounds), 'PAG', 'PG' and 'KGD' (probably kg), 'tenths' for tins, and names such as Lawrence, Lauren, Sarah, Vishal, Alkesh. Numbers in L128-L156 (355 or 335, 22.33, 23.67) and invoice numbers (L27, L28, L99, L397) are unreliable and left unfixed. Header meeting type is TO-BE-SET, time zone is not stated. Last line says the Fireflies notetaker stopped transcription.
