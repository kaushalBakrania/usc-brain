# 2026-10-16 Quote to client invoice test walkthrough

Type: test feedback. Raw: [raw/meetings/2026-10-16-quote-to-invoice-test-walkthrough.md](../../raw/meetings/2026-10-16-quote-to-invoice-test-walkthrough.md). Original: USC X Tidal (12).docx.

Summary:
1. Transcript starts mid-call. Deborah asked for per-category invoices to be linked per vessel and for an order status per ship. JP then walked the test flow from quote generator to client invoice.
2. Issues found: too many units, vendor POs not rounding to whole cases, vendor invoice not easy to link to a vessel or PO, client invoice cost shown in USD from the master catalogue, and whole-case delivery choices.
3. Agility agreed an optional convert-to-cases button on vendor POs, a way to match vendor invoices to POs, and later delivery slip options. Borrowing goods between vessels has no answer yet. Next meeting Monday.

## Attendees
Speakers: deborah (Deborah, USC, inferred from 'our wholesalers' L229 and 'our clients' L38; speaks from home, L504). Deborah Abraham and Jp (both appear to be JP: he logs in from his mother's computer, L47, L64, L504; USC, inferred). Preet Dave (Agility, inferred from 'We are adding that to the new UI', L525). Kaushal Bakrania (Agility, inferred from 'we are building that', L401; joined by phone and left at L509). The labels 'deborah' and 'Deborah Abraham' are two different people; the second label is JP on Deborah's office computer.

## Key points
**Confirmed order and vessel view**
- Deborah asked that separate invoices per goods category for one vessel be linked or shown next to each other, with a subtotal under the vessel name. JP described about three rows per vessel: provisions, cabin stores, bonded stores. [src: 2026-10-16-quote-to-invoice-test-walkthrough L10-18]
- Preet was not sure the system can raise separate vendor POs for the same vendor per category and said he would check. [src: 2026-10-16-quote-to-invoice-test-walkthrough L19]
- Deborah wants a status per ship at a glance: which POs were issued and which invoices came in. [src: 2026-10-16-quote-to-invoice-test-walkthrough L21-28]
- Deborah and JP liked the new confirmed order screen, where RFQ and quotes are all reachable from one place. [src: 2026-10-16-quote-to-invoice-test-walkthrough L31-34]

**Documents and build status**
- USC had sent samples of its client invoice, delivery slip and packing list. Preet said the invoice format is done on QA and Kaushal is working on the packing list. [src: 2026-10-16-quote-to-invoice-test-walkthrough L36-41]

**Units**
- JP asked whether so many units are needed. Preet said vendors name the same packaging differently and the AI keeps the vendor's wording, and offered to limit the dropdown to about 3 per item. Deborah prefers a short list where case means a whole case. [src: 2026-10-16-quote-to-invoice-test-walkthrough L110-112, L115, L122]
- Case and box have no fixed size, so the system does not treat them as equal. The user sets one case equals one box on that item, and orders can then be priced per case, box and kg. [src: 2026-10-16-quote-to-invoice-test-walkthrough L152-156]

**Quote matching**
- JP replaced the BBQ sauce and pork sausage lines so the quotation could be confirmed, but a 'One of 18 lines needs confirmation' prompt still showed after the replace. Preet could not reproduce it on QA and will look. [src: 2026-10-16-quote-to-invoice-test-walkthrough L215-220]

**Vendor PO cases**
- A PO line for 10 bottles of a sauce would be filled as 10 cases by a vendor that only sells cases. Deborah said most wholesalers sell only whole cases (she put it near 95 percent). [src: 2026-10-16-quote-to-invoice-test-walkthrough L225, L229, L233]
- Kaushal said the system learns each vendor's billing unit from uploaded vendor invoices. When the vendor bills in cases, the PO asks to add extra bottles to fill a case. Current catalogue data came from the Excel, so many items have no vendor unit yet. [src: 2026-10-16-quote-to-invoice-test-walkthrough L254-258]
- JP asked for an option on the vendor PO to convert everything to cases. Kaushal agreed, and the user keeps control per PO. [src: 2026-10-16-quote-to-invoice-test-walkthrough L286-296]

**Vendor invoice to client invoice**
- Split by vessel is only for dividing one vendor invoice across two vessels. To attach a vendor invoice, JP can use invoice reconciliation on the vendor PO, or import the vendor bill from the confirmed order. Kaushal said the import is for traceability. [src: 2026-10-16-quote-to-invoice-test-walkthrough L306, L320, L353]
- When a vendor invoice for a full case is brought in, the exact quantity asked goes to the client and the extra bottles go to stock (mustard example, 6 extra). [src: 2026-10-16-quote-to-invoice-test-walkthrough L362-367]

**Client invoice cost and currency**
- The client invoice showed a negative markup of 74 percent on pork sausage. The cause is USD cost compared with a TT price, and the cost was taken from the master catalogue, not the vendor invoice. Kaushal said the fix is still being built and is not pushed. [src: 2026-10-16-quote-to-invoice-test-walkthrough L368, L392, L448, L452]

**Delivery slip**
- Deborah explained why she sometimes ships a whole case instead of 10 bottles, and wants to change it per line. Kaushal said this sits in the delivery slip, after the client invoice is finished. Deborah insisted invoice and delivery must always match. [src: 2026-10-16-quote-to-invoice-test-walkthrough L463, L470-473, L485]

**Borrowing goods between vessels**
- Deborah described taking yoghurt cases from two other ships' goods to deliver to a ship because the supplier closed, and asked how stock and POs should handle that. Kaushal had not considered it. [src: 2026-10-16-quote-to-invoice-test-walkthrough L412-419]

**Vessel link and tags**
- JP asked how to choose the vessel for one uploaded vendor invoice. Preet said the current screen cannot do it and the new UI will, by dragging the invoice onto the quotation. [src: 2026-10-16-quote-to-invoice-test-walkthrough L517, L525-528]
- JP and Deborah want the vessel colour tag visible on confirmed orders so warehouse staff can find a vessel's goods. Preet said he gets it. [src: 2026-10-16-quote-to-invoice-test-walkthrough L535-541]

**Wrap up**
- Kaushal left because he was travelling and his phone was dying. Preet continued and will pass on the changes. Next meeting is Monday (2026-10-19). [src: 2026-10-16-quote-to-invoice-test-walkthrough L509, L513]

## IDs
Created: decisions D-070 to D-075; requirements R-144 to R-152; questions Q-048 to Q-050; promises P-122 to P-128.
Changed: R-028 raised again; R-126 raised again; R-130 raised again; P-118 DONE; P-116 DONE.

## Data quality
Transcript starts mid-conversation: the opening lines continue a talk about a new UI shown earlier (L32, L525), which is not captured. Auto-generated text is garbled in places: vendor names, 'PU' and 'peers' for POs, 'carbon stores', 'muscles' for mustard, 'the money call' (L13) is unclear, and 'build' is used for 'bill'. Kaushal's audio cuts in and out and he leaves at L509. JP appears under two labels (Jp and Deborah Abraham), and attribution between 'deborah' and 'Deborah Abraham' is by content. Duration matches the last timestamp (about 50 minutes). Meeting date is Friday 2026-10-16, so Monday is 2026-10-19.
