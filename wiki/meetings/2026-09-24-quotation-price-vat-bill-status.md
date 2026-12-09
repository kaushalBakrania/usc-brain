# 2026-09-24 Quotation price transfer and vendor bill review

Type: test feedback and demo. Raw: [raw/meetings/2026-09-24-quotation-price-vat-bill-status.md](../../raw/meetings/2026-09-24-quotation-price-vat-bill-status.md). Original: USC X Tidal (5).docx.

Summary:
1. Agility says the earlier asks are built (supplier dropdown with magnifier button, packaging column, vendor bill changes) and walks USC through the vendor bill upload, quotation and master catalog screens.
2. Main defect found: master catalog prices that carry VAT do not reach the quotation correctly, so streaky bacon showed a lower price than the invoice works out to. Kaushal says the quotation changes will be done tomorrow (2026-09-25).
3. Also settled: pay-later bills use Not paid yet with a note, Paid in full gets a one week future date window, the quotation supplier dropdown is removed, and non-admin edits go to a Review page. USC still owes PriceSmart data and quotation formats.

## Attendees
Speakers: 'Deborah and Jp' (a shared label, mostly Deborah, USC, inferred; JP also seems to speak inside it, L10-14), 'Jp' (USC, inferred, L118), 'Kaushal  Bakrania' (Agility, inferred, L17). Vishal Mishra and Ayushi Soni only speak after the USC people leave and say nothing about the project (L612-613). Kaushal addresses Deborah as 'Debra' (L11).

## Key points
**Status**
- Agility says the features discussed earlier are built, including the supplier dropdown together with the magnifier button. [src: 2026-09-24-quotation-price-vat-bill-status L17-19]
- Kaushal thinks a bug he calls V80 should be fixed in the latest QA build. [src: 2026-09-24-quotation-price-vat-bill-status L456]

**Vendor bill upload**
- Deborah could not upload a vendor invoice yesterday because the screen asked for a payment status. She says the screen looked different yesterday. [src: 2026-09-24-quotation-price-vat-bill-status L24, L48]
- Agility says no bug was logged yesterday and the latest one it has is dated the 21st. [src: 2026-09-24-quotation-price-vat-bill-status L25, L37]
- Upload takes one invoice at a time, with one photo per page of that invoice. Two invoices together are refused. [src: 2026-09-24-quotation-price-vat-bill-status L41-43]

**Vendor bill payment**
- Deborah says some vendors give goods now and are paid within days without being a charge account, and she wants charge account vendors told apart. Kaushal advises Not paid yet or Paid in full with a chosen date and a note in the reference field. [src: 2026-09-24-quotation-price-vat-bill-status L60, L65]

**AI extraction**
- Deborah is testing handwriting. Lawrence writes bills in cursive that the AI reads badly, so she asked him to write block letters. [src: 2026-09-24-quotation-price-vat-bill-status L46-48]

**Quotation price**
- Deborah worked the packed streaky bacon price from the vendor invoice by hand: 330 times 112.5 percent divided by 4.8 kg gives 77.34 per kg. The master catalog shows this price. [src: 2026-09-24-quotation-price-vat-bill-status L164, L173]
- The master catalog price is right but the quotation does not pick it up. The quotation showed a lower price (about 55 to 62) for the same bacon. [src: 2026-09-24-quotation-price-vat-bill-status L182-190]
- Kaushal's diagnosis: prices without VAT come through correctly, prices with VAT do not. [src: 2026-09-24-quotation-price-vat-bill-status L278, L305]
- A second test on popcorn butter gave the same result: Kaushal says the actual price is 277, not 246, because VAT has to be added, and the quotation does not show it yet. [src: 2026-09-24-quotation-price-vat-bill-status L525-527]
- JP says that once the VAT issue is fixed he can use the quotation file. [src: 2026-09-24-quotation-price-vat-bill-status L413-415]

**Quotation and master catalog**
- The blue quote line shows the supplier and pack that were chosen. To change it the user opens the search master catalog icon and picks again. [src: 2026-09-24-quotation-price-vat-bill-status L249-252]
- The supplier dropdown showed three lines selected because it matches by supplier, not by item name. [src: 2026-09-24-quotation-price-vat-bill-status L314-318]
- A small icon on a quote line refreshes the price after a conversion is added or a price is changed in the master catalog. [src: 2026-09-24-quotation-price-vat-bill-status L539-543]

**Access**
- Staff with non-admin IDs will be able to look up prices but not edit the master catalog. [src: 2026-09-24-quotation-price-vat-bill-status L204-206]

**Review page**
- A Review page is planned under the master catalog. It shows the old and new value of a change and who made it, for approval. [src: 2026-09-24-quotation-price-vat-bill-status L375-377]
- A manual price typed into a quote can go to the client but stays out of the master catalog until an admin approves it in Review. [src: 2026-09-24-quotation-price-vat-bill-status L330-332]
- The Review page currently shows far too much (about 5,600 entries) because old items lack case conversion and unit size. Kaushal says its UI must change. [src: 2026-09-24-quotation-price-vat-bill-status L328]

**Invoice upload demo**
- Kaushal uploaded a vendor invoice during the call. Item codes, total units and unit size were read as wanted. Tax mismatch and a missing expiry date were flagged. [src: 2026-09-24-quotation-price-vat-bill-status L499-503, L507]

**PriceSmart**
- Agility has received no PriceSmart price data, logos or quotation format from USC yet. [src: 2026-09-24-quotation-price-vat-bill-status L429-435]
- PriceSmart item codes are in the Item number column of the master catalogue JP sent last week. [src: 2026-09-24-quotation-price-vat-bill-status L559, L578, L581]

**Next steps**
- Both sides meet again tomorrow. Deborah expects to test the quotation over the weekend. [src: 2026-09-24-quotation-price-vat-bill-status L599-605]

## IDs
Created: decisions D-042 to D-046; requirements R-082 to R-092; questions Q-030; promises P-068 to P-074.
Changed: D-036 replaced by D-044; P-060 DONE; P-059 DONE; P-044 DONE.

## Data quality
Auto-generated transcript with heavy garbling and some audio and screen trouble. Words read as 'court' for quote, 'Mastercard log' or 'master file' for master catalog, 'code generator' for the quotation generator, and PriceSmart is spelled many ways. 'carried note' (L17) is unclear and not interpreted. Bacon prices (55, 62, 66, 67, 77) are muddled in the talk, so only the 77.34 worked figure and a 'lower price' are stated. Header says 1h 27m 51s but the last timestamp is 01:13:51, and the tail after L611 is Agility-only noise with no content. Two long silent gaps (L289-290, L445-446) are screen work. Deborah's side shows under one shared label, so a few lines may be JP.
