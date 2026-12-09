# 2026-10-21 Cost price fix status and order flow walkthrough

Type: check-in and process walkthrough. Raw: [raw/meetings/2026-10-21-cost-price-order-flow-walkthrough.md](../../raw/meetings/2026-10-21-cost-price-order-flow-walkthrough.md). Original: USC X Tidal (17).docx.

Summary:
1. Agility said the fix that carries the vendor invoice cost price into the client invoice is on QA but not in production, and everything is pushed on Friday (2026-10-23), possibly the cost fix earlier.
2. Preet walked USC through quotation, confirmed order, vendor POs, invoice flow, client invoice and stock, and showed the in-app copilot help bot. USC had no new requests and will test today and tomorrow.
3. USC explained how it handles a supplier substituting a bigger pack (6 lb tin for 24 small tins): change units and quantity by hand, keep the line total, and USC needs actual-cost profit margin and invoice totals to decide.

## Attendees
Speakers: Preet Dave (Agility, L10), Ayushi Soni (Agility inferred, said hello L11 and stopped transcription L231), deb (USC inferred, most questions), and a label Deborah Abraham (USC inferred). deb addresses 'JP' at L135 and L154 and the Deborah Abraham label answers, so that label is probably JP, inferred only. Labels deb and Deborah Abraham may be misattributed.

## Key points
**Status**
- The cost price fix is on QA but not live in production. [src: 2026-10-21-cost-price-order-flow-walkthrough L26]
- Agility had nothing new to show on the UI; it is developing the features USC asked for the day before. [src: 2026-10-21-cost-price-order-flow-walkthrough L26-28]
- Agility pushes everything on Fridays, and USC can keep testing before then. [src: 2026-10-21-cost-price-order-flow-walkthrough L30]
- USC had no new requests because deb had not yet gone through the system. [src: 2026-10-21-cost-price-order-flow-walkthrough L33]
- Agility will try to ship the small cost price fix to production before Friday. [src: 2026-10-21-cost-price-order-flow-walkthrough L159-161]

**Help bot**
- Preet showed a help bot (copilot) at bottom left that answers how-to questions for new users. [src: 2026-10-21-cost-price-order-flow-walkthrough L42-46]

**Order flow**
- After a quotation is set to finalized or sent, a confirm order button appears, then a Generate Vendor POs button, and each vendor PO can be emailed to the vendor. [src: 2026-10-21-cost-price-order-flow-walkthrough L66-70]
- The invoice flow button on the confirmed order creates the client invoice with the lines from the order. [src: 2026-10-21-cost-price-order-flow-walkthrough L72-74]
- When a case is broken, the client invoice asks whether to keep the ordered 10 bottles or send the whole 12. [src: 2026-10-21-cost-price-order-flow-walkthrough L90-94]
- USC clarified that the client confirms the order. Agility said a confirmation email is picked up in the inbox, or staff confirm it by hand from the quotation. [src: 2026-10-21-cost-price-order-flow-walkthrough L105-112]

**Vendor invoice**
- Uploaded vendor invoice cost should show beside the quoted client price on the client invoice; the test on 2026-10-20 did not change the price. [src: 2026-10-21-cost-price-order-flow-walkthrough L116-118]
- USC asked to be warned when a supplier leaves an item out; Agility said vendor POs are reconciled with vendor invoices and a mismatch is highlighted. [src: 2026-10-21-cost-price-order-flow-walkthrough L121-124]

**Stock**
- Bottles left over from a broken case stay in inventory, and a new confirmed order checks inventory first. [src: 2026-10-21-cost-price-order-flow-walkthrough L141-144]

**Pack substitution**
- USC gave an example of a vessel ordering 24 tins of whole peeled tomatoes when the supplier is out of that size and a bigger tin is bought instead. [src: 2026-10-21-cost-price-order-flow-walkthrough L162-164]
- USC would change unit and quantity by hand and override the markup because the quoted markup would be wrong for the bigger tin. [src: 2026-10-21-cost-price-order-flow-walkthrough L164-167]
- The substitution happens at the vendor PO stage, when the supplier says it does not have that size. [src: 2026-10-21-cost-price-order-flow-walkthrough L177]
- USC keeps the line total the same so the client does not query it, and changes the description to say the pack differs. [src: 2026-10-21-cost-price-order-flow-walkthrough L195-200]

**Margin**
- deb needs actual-cost margin and overall totals and percentages on the client invoice, because vegetable prices move between quote and purchase. [src: 2026-10-21-cost-price-order-flow-walkthrough L212-219]

## IDs
Created: decisions D-081 to D-083; requirements R-166 to R-173; questions Q-052 to Q-053; promises P-137 to P-140.
Changed: none.

## Data quality
The first 10 minutes (about 00:00 to 00:10) are only audio trouble and greetings. Preet's Wi-Fi dropped at L62-64 and the demo of a 5 to 7 item quotation was cut short. Names are garbled in places (Navi Moon, Eve Beans at L151, Jabba at L179, Derek at L30). The tomato example is inconsistent: 24 tins, then 5 tins at L162, then about 4 tins at L181, and 'twelve dollars a pound' at L183 probably means per tin; none of these were corrected. Preet's answer to the totals question at L127 was not captured. Labels deb and Deborah Abraham may be mixed up. The header says the meeting started at 1:32PM but Preet says good morning, so the time zone is unclear.
