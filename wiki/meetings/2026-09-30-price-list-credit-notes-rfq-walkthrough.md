# 2026-09-30 Price list load, credit notes and RFQ check

Type: working session. Raw: [raw/meetings/2026-09-30-price-list-credit-notes-rfq-walkthrough.md](../../raw/meetings/2026-09-30-price-list-credit-notes-rfq-walkthrough.md). Original: USC X Tidal (8).docx.

Summary:
1. Kaushal reported that the USC price list of about 1200 items is in the master catalogue on production (1809 items), with 20 items where case price and unit price disagree and about 20 new placeholder vendors with fake emails.
2. Most of the call was a walkthrough for Deborah and JP of client credit notes, vendor returns with debit notes, and accounts payable payment runs; credit notes do not yet show in accounts payable and the credit note print template is not set.
3. JP's RFQs had been going into the error section; Kaushal said uploads now produce a quotation, JP will check on 2026-10-01, and Deborah will send vendor invoices from new vendors so Agility can train the extraction.

## Attendees
Kaushal Bakrania (Agility, inferred: speaks for 'our side', runs the demo, mentions Preet), Deborah (USC, inferred: speaks of 'our office' and 'my vessel') and the label 'Deborah Abraham', which Kaushal greets as JP right after that label first speaks, so it is read as JP (USC, inferred). Deborah says JP has to join (L27); JP's first words are at L43-44. The 'Deborah' label may hold more than one USC voice.

## Key points
**Price list and catalogue**
- JP's Excel had more than 1200 items with correct supplier packaging; Agility found 20 items where the unit price and case price do not match. [src: 2026-09-30-price-list-credit-notes-rfq-walkthrough L40]
- The master catalogue on the production link now shows 1809 items; the earlier count in the transcript is garbled. [src: 2026-09-30-price-list-credit-notes-rfq-walkthrough L103]
- Agility created about 20 new vendors that it did not recognise, with placeholder emails, because it has no invoices from them. [src: 2026-09-30-price-list-credit-notes-rfq-walkthrough L126-133]
- Deborah asked whether the vegetable prices were uploaded; Kaushal said yes and that they show in the master catalogue. [src: 2026-09-30-price-list-credit-notes-rfq-walkthrough L116-119]

**RFQ upload errors**
- JP's RFQs for a vessel, sent on Monday and again on Tuesday by upload and by email, kept going into the error section; Kaushal said the RFQ was read but the quotation was not generated. [src: 2026-09-30-price-list-credit-notes-rfq-walkthrough L155-157, L173]
- Later in the call Kaushal uploaded an RFQ and got a quotation; he told JP to check it, and JP said he would check the next day. [src: 2026-09-30-price-list-credit-notes-rfq-walkthrough L795]

**Vendor invoice extraction**
- Deborah said vendors do not write the word discount, they just show a discounted price, and that the Blue Waters invoices had a subtotal. [src: 2026-09-30-price-list-credit-notes-rfq-walkthrough L11-16]
- Kaushal said fixing invoice by invoice takes too long, so Agility wants 15 to 20 invoices from different vendors, especially new vendors, to train the extraction. [src: 2026-09-30-price-list-credit-notes-rfq-walkthrough L190-193, L201]
- In what looks like a post-call remark, Deborah said she will send the bills she has not uploaded yet, starting with charge account vendors, then cash vendors. [src: 2026-09-30-price-list-credit-notes-rfq-walkthrough L819]

**Credit notes and returns**
- Deborah explained USC's Goods Return Form: when received goods are wrong, USC fills the form and the supplier signs it as evidence of the return. [src: 2026-09-30-price-list-credit-notes-rfq-walkthrough L231-240]
- Deborah said suppliers are slow to send credit notes, so she deducts returned goods from the payment herself and keeps her own documents as support. [src: 2026-09-30-price-list-credit-notes-rfq-walkthrough L247-255]
- Kaushal demoed a new client credit note: type (item return, discount or correction), automatic number, source client invoice, lines and unit prices pulled in, return quantity capped at the quantity supplied. [src: 2026-09-30-price-list-credit-notes-rfq-walkthrough L273-277, L327]
- After the quantities the system asks where the goods go (back to the shop, straight to the vendor, or not returned for a discount); the credit note is saved as a draft until finalised, then printed. [src: 2026-09-30-price-list-credit-notes-rfq-walkthrough L345, L360-370]
- The system offers to make a vendor credit note from a client credit note with one button. [src: 2026-09-30-price-list-credit-notes-rfq-walkthrough L381]
- Deborah said goods are often wrong, damaged or too close to expiry when they reach the office, before supply to the vessel, so USC returns them to the vendor first; Kaushal showed a vendor return made from the vendor side. [src: 2026-09-30-price-list-credit-notes-rfq-walkthrough L390-393, L421]
- In the Blue Waters example, 200 cases at 4,800 were paid and returning 150 cases gives 3600 back; the return is saved as a draft, marked as sent, then sent as a PDF. [src: 2026-09-30-price-list-credit-notes-rfq-walkthrough L443-446]
- Kaushal explained that the document USC gives a vendor is a debit note and the vendor replies with a credit note; Deborah had expected a credit with a minus total. [src: 2026-09-30-price-list-credit-notes-rfq-walkthrough L456-462]

**Accounts payable**
- Accounts payable shows only invoices so far, not credit notes; all uploaded vendor invoices show as unpaid, and a payment run lets USC tick the invoices to pay on a date. [src: 2026-09-30-price-list-credit-notes-rfq-walkthrough L600-606, L634]
- Kaushal said accounts payable is almost finished: credit notes must be linked, then internal testing, then it goes to USC; client invoices come first, then accounts receivable. [src: 2026-09-30-price-list-credit-notes-rfq-walkthrough L699-708]

**Testing and rollout**
- Kaushal told Deborah to focus on quotes, then confirm orders and vendor POs; Agility has only tried confirm order and vendor PO on test data, so USC should try real data. [src: 2026-09-30-price-list-credit-notes-rfq-walkthrough L711, L762]
- Kaushal said the production link is not the most updated because vendor invoice fixes are not there yet; Deborah restated that vendor invoices would be done by Friday. [src: 2026-09-30-price-list-credit-notes-rfq-walkthrough L754-760]

## IDs
Created: decisions D-052 to D-055; requirements R-101 to R-107; questions Q-033 to Q-036; promises P-085 to P-095.
Changed: none.

## Data quality
Every utterance appears twice with slightly different wording (two transcript passes); the first was cited. The header says 2h 17m but the real call ends around 00:48:07 (L815). L819 is one very long junk block: its first part is Deborah talking about the vendor invoices she has not uploaded (used cautiously), the rest is side talk and sermon audio and was ignored. Names and numbers are garbled in places: the earlier catalogue count (L103), vendor names such as Ocado and 'Dhoni Keen', 'devices' for invoices (L708), 'RSQ' for RFQ, 'Hulk' (L155), and the threshold value cut off at L179. Time zone is not stated.
