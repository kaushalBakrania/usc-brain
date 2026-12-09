# 2026-11-03 Pack Choice, Profitability and Order Confirm Demo

Type: working session and demo. Raw: [raw/meetings/2026-11-03-pack-choice-profitability-confirm-order-demo.md](../../raw/meetings/2026-11-03-pack-choice-profitability-confirm-order-demo.md). Original: USC X Tidal (19).docx.

Summary:
1. Deborah (USC) walked Kaushal through her price lists: several pack options per item, how she picks the pack nearest the order at an acceptable price, and which specs matter (shrimp count, lobster and clam sizes) and which do not.
2. Deborah asked for real-time profitability from actual vendor bills only, a frozen header on the review screen, and auto-save. Kaushal confirmed pounds to kg conversion is automatic and agreed to replace the save button with undo.
3. JP then ran a live QA demo from confirmed order to vendor POs to vendor invoices. The emailed order confirmation did not auto-confirm, pack matching needs packs in the master catalogue, and the client invoice is the last piece before go-live. Agility also asked USC for videos and client contacts for Singapore.

## Attendees
Speakers: Kaushal Bakrania (Agility, inferred: runs the demo and says Nihar and Preet sit with him in the office, L340-341). Label 'deb' (USC, inferred: speaks as the person who quotes and buys for ships, L45-63, and is greeted by Kaushal at the start, L12-13). Label 'Deborah Abraham' first speaks at L172 and deb answers 'Hi, J.P.' at L173, so this label is JP (USC, inferred); the labels look swapped relative to the brief's hints. JP calls deb 'mom' (L320, L442), so deb is likely his mother. Deb leaves around L544. Preet is mentioned (L340, L541) but does not speak. Nihar (L584) and Matthew (L602) are mentioned only.

## Key points
**Price list and packs**
- Deb emailed a Trinidad Seafood price list with packaging. She says the spec column matters little. USC quotes on product name, packaging and price. [src: 2026-11-03-pack-choice-profitability-confirm-order-demo L25-31]
- Each item has several vendor pack options at different prices, such as 6 x 5 lb, 1 x 30 lb and 1 x 50 lb. If the price works, Deb picks the pack nearest the quantity ordered. [src: 2026-11-03-pack-choice-profitability-confirm-order-demo L45-47, L59]
- The packed option costs more per pound than the bulk cases. Deb says quoting at the bulk price while buying the packed option would lose her about 11 percent. [src: 2026-11-03-pack-choice-profitability-confirm-order-demo L57-59]

**Pack choice**
- Deb prefers to send whole cases, even slightly over the quantity, rather than break a case, because loose bags get lost and cause write-offs. For some clients she sends the whole case even 5 to 8 lb over. [src: 2026-11-03-pack-choice-profitability-confirm-order-demo L61-65, L319]
- Deb wants every pack option with its cost held in the master file. The AI should drop options too expensive for the quoted price and show the rest, on the PO screen and at quoting. Staff then choose the closest pack. [src: 2026-11-03-pack-choice-profitability-confirm-order-demo L69-71, L80-83]

**Specs**
- Size specs matter for shrimp (pieces per pound), lobster and clams because price follows size. Thickness-type specs do not. Kaushal said Agility will implement it. [src: 2026-11-03-pack-choice-profitability-confirm-order-demo L105-107, L112]

**VAT**
- On the price list, 'plus VAT' means VAT is added to the price and no VAT shown means none applies. Deb links VAT to imported items. The explanation is partly garbled. [src: 2026-11-03-pack-choice-profitability-confirm-order-demo L113-115]

**Quotes**
- Clients often put big quantities on the RFQ and cut them when they confirm. Deb still gives good prices, knowing this. [src: 2026-11-03-pack-choice-profitability-confirm-order-demo L85-87, L91]

**Review screen**
- Deb wants the top information block frozen while she scrolls an RFQ of 150 to 200 lines, so she can check lines against the notes. [src: 2026-11-03-pack-choice-profitability-confirm-order-demo L23, L125]
- A 'show only this' button filters the screen to lines that need human review. Kaushal also promised the freeze. [src: 2026-11-03-pack-choice-profitability-confirm-order-demo L132, L152-156]

**Short supply**
- When the vendor supplied 96.4 of 100 lb, the system asked whether to change the quantity to 96.4. After yes, the lower amount caused an error that the invoice total does not match the confirmed order. [src: 2026-11-03-pack-choice-profitability-confirm-order-demo L159-160, L170, L280]

**Profitability**
- Deb wants real-time profitability from actual bills and prices only. Today the tab counts billed items only, and PO cost equals quotation cost until a bill is entered. In the demo, a cost of 7 dropped the margin to 2 percent. [src: 2026-11-03-pack-choice-profitability-confirm-order-demo L185, L200-203, L206]
- Deb wants to see whether keeping a losing item (a pomegranate at minus 13 percent) still leaves the overall figure acceptable, then decide to supply or cancel it. Kaushal said the live view shown is not that overall view. [src: 2026-11-03-pack-choice-profitability-confirm-order-demo L236-243]
- Edits had to be saved before profitability updated. Kaushal will save everything automatically and give an undo button instead of a save button. [src: 2026-11-03-pack-choice-profitability-confirm-order-demo L240-241]

**Units**
- Vendors bill in pounds and vessels order in kg. Kaushal confirmed the system converts internally, so the lb to kg step is automated. [src: 2026-11-03-pack-choice-profitability-confirm-order-demo L249-256]

**Stock**
- Anything already in inventory is taken from stock before POs are made, so no PO is created for it. Kaushal and Deb agreed to label such lines 'inventory'. [src: 2026-11-03-pack-choice-profitability-confirm-order-demo L292-294, L302-304]
- Deb needs a list of items to take from inventory for her stock man. The stock man may return a slightly different weight, such as 16 kg for 15 kg, and she bills the client that weight by editing the invoice unit. [src: 2026-11-03-pack-choice-profitability-confirm-order-demo L305-310]

**Confirmed order demo**
- JP's confirmation reply from the company's own email domain was treated as outgoing mail and did not auto-confirm. A second reply from a Gmail address also did not auto-confirm, so it went to the review inbox and was finalized by hand. A manual confirm button exists. [src: 2026-11-03-pack-choice-profitability-confirm-order-demo L419, L436, L459-467]

**Purchase orders**
- The demo order produced five POs after deducting stock on hand. The PO screen can show cases, for example buy 2 cases with the rest to stock or buy 1 case and be short. The PO can be sent to the vendor only after that step. [src: 2026-11-03-pack-choice-profitability-confirm-order-demo L477, L488-494]

**Items and packs**
- A wrong catalogue match, or a missing pack, makes the PO case quantity wrong. After JP added the case pack to an item in the master catalogue, the vendor PO showed 17 cases. [src: 2026-11-03-pack-choice-profitability-confirm-order-demo L524-531, L551-552]

**QA and production**
- Vendor invoices were uploaded and synced to stock, and the order's create invoice option was shown. The demo ran on QA. The production link had last week's build, where cost read PO although invoices existed, already fixed on QA. [src: 2026-11-03-pack-choice-profitability-confirm-order-demo L548, L558, L562-564]

**Go-live**
- Kaushal said the client invoice is the last big piece before go-live. JP wants the invoice to show 17 cases beside 200 liters of milk. Kaushal said remarks carry forward from the quotation. [src: 2026-11-03-pack-choice-profitability-confirm-order-demo L580, L583-584]

**Singapore**
- Agility's Singapore push focuses on RFQ to quotation in under 6 to 8 hours, against 24 hours or more for other ship suppliers. Nihar wants a short video from each of Matthew, Deborah and JP, plus a client list. JP agreed to work on it. [src: 2026-11-03-pack-choice-profitability-confirm-order-demo L594, L600-602]

## IDs
Created: decisions D-092 to D-095; requirements R-201 to R-212; questions Q-062 to Q-063; promises P-165 to P-169.
Changed: none.

## Data quality
Auto transcript is heavily garbled. L10-11 are nonsense before the call starts. Product names (Bangor Mary Philly, Basafili, Briz), prices, the email domain 'unichen.com' (L419) and the spoken email addresses (L370-373, L429) are unreliable. VAT is sometimes transcribed as 'fat' (L119). '70 cases' (L584) is probably 17. The PO quantity '101' (L278) is probably 100. 'RFP' (L21) means RFQ. At L23 deb says 'client invoice' for what looks like the RFQ review screen. Speaker labels 'deb' and 'Deborah Abraham' appear swapped against the hints; sides are inferred. No speech between about 01:17:53 and 01:22:46 (L560-561). Last timestamp is 01:27:46, so the 1h29m duration is about right.
