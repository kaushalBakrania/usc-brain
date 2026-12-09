# 2026-10-12 Test quote, PO and client invoice walkthrough

Type: test feedback. Raw: [raw/meetings/2026-10-12-test-quote-po-client-invoice-review.md](../../raw/meetings/2026-10-12-test-quote-po-client-invoice-review.md). Original: USC X Tidal (10).docx.

Summary:
1. Kaushal walked Deborah and JP through a test quote, confirm order and purchase orders, then the client invoice screen, and noted many change requests.
2. A beef tenderloin price of 165 against an earlier 230 led to a 25 percent price-change alert; other asks were a link from the catalogue to the source invoice, vessel name and general remarks on POs, TT dollar cost, actual cost and margin per vessel, and undo on the client invoice.
3. Kaushal asked for one list of changes per screen, said go-live is planned within two weeks and changes can follow by Friday; Kaushal sends dummy vendor invoices and USC plans a test with real vendor invoices.

## Attendees
Three speaker labels. Kaushal Bakrania is Agility (inferred: demos the app and says 'We will add it', L435). Label 'Deborah' is Deborah, USC (inferred: talks about 'my staff', her markup and buying, L139, L145). Label 'Deborah Abraham' is JP, USC (inferred: Kaushal says 'I think he joined with your name', L22; Deborah and Kaushal call this speaker JP, L95, L109; this speaker calls Deborah 'Mom', L605, L623). So the 'Deborah Abraham' label here is not Deborah. Matthew is mentioned only (L463, L581). JP once calls Kaushal 'Kalpesh' (L623, likely a garble).

## Key points
**Quote screen**
- The crawl step is the AI reading the whole RFQ email before it builds the quote; it takes about 6 to 7 minutes after the email arrives. [src: 2026-10-12-test-quote-po-client-invoice-review L32-36]
- A ketchup line showed a price Kaushal thought was wrong (0.02), possibly because the price was per ml and might be right per piece. Deborah swapped to a different catalogue item on the line. [src: 2026-10-12-test-quote-po-client-invoice-review L297-306]
- An item the client forgot can be added to the quote with a unit, then the fetch price button gets the price. The overall markup applies automatically. [src: 2026-10-12-test-quote-po-client-invoice-review L317-324]

**Price check**
- Deborah saw a beef tenderloin quote line priced at 165 TT per kg from the master catalog, although she knew the price had risen to 230. [src: 2026-10-12-test-quote-po-client-invoice-review L43-47]
- Kaushal traced two invoices in the vendor invoice screen: 230 from 28 July, and a 165 invoice from August that was uploaded on 14 September. He first read the drop as a real price change or a discount. [src: 2026-10-12-test-quote-po-client-invoice-review L54-60]
- JP says the 165 price is a supplier error: the same thing happened in July and the supplier cancelled and reissued the invoice, but did not fix it afterwards. [src: 2026-10-12-test-quote-po-client-invoice-review L107, L112]
- JP spots wrong supplier prices because the markup looks far too big. Deborah says the staff who enter invoices only follow what the invoice says, so the system needs to warn them. [src: 2026-10-12-test-quote-po-client-invoice-review L145, L150]
- Deborah says supplier prices almost never fall unless there is a special discount, and her markup range is 25 to 35 percent, so a big drop can wipe out the margin. [src: 2026-10-12-test-quote-po-client-invoice-review L170, L174]
- On the alert threshold JP first proposed 40 percent, Deborah argued for 25 because of her markup, and Kaushal noted a 230 to 165 drop is under 40 percent so 40 would miss this error. Kaushal settled on 25. [src: 2026-10-12-test-quote-po-client-invoice-review L165-169, L176-177]

**Catalogue matching**
- Deborah typed FZ cauliflower and could not tell if the system chose the frozen or the fresh item. The fix is frozen keywords (frozen, FZ, DF) on the catalogue item; fresh is the default. [src: 2026-10-12-test-quote-po-client-invoice-review L182-189]

**Pack sizes**
- The client asked for 25 kg white flour and the system picked the 10 kg bag. The quote is fine at 25 kg, but a PO cannot buy 2.5 bags, so it would need 3 bags. [src: 2026-10-12-test-quote-po-client-invoice-review L198-209]
- Deborah sometimes covers an odd quantity with two pack sizes, for example 2 bags of 10 kg plus 2 packs of 2 kg, and tells the vendor in the packing list remarks. Whether she does this depends on the client and on stock of small packs. [src: 2026-10-12-test-quote-po-client-invoice-review L206, L212-214, L216-218]
- The PO showed one case equals six pieces for the 10 kg flour. Deborah says that is wrong: 10 kg and 45 kg flour come as single bags, only 1 kg and 2 kg come in cases. [src: 2026-10-12-test-quote-po-client-invoice-review L239-242, L264]
- The 45 kg in the PO line came from the client's RFQ text. The vendor has no 45 kg bag, so the quote offered 50 kg as five 10 kg bags. Deborah concludes pack size should not be written in item names. [src: 2026-10-12-test-quote-po-client-invoice-review L255, L258, L261-263]
- The fix is to edit the item's package in the master catalog, for example one bag of 10 kg with a case of one bag; Tidal remembers it. Kaushal says the correction applies to that item from now on, not to past records. [src: 2026-10-12-test-quote-po-client-invoice-review L286-295]

**Order flow**
- After the quote is finalized a send confirm order button appears. The confirm order is created automatically from the client's email, as quotes are; for a manual confirm order there is a change quantities button. [src: 2026-10-12-test-quote-po-client-invoice-review L329-337, L343]

**Purchases without bills**
- Some small local suppliers, for example a Brussels sprouts seller and a mango seller, give no bill and are paid cash or cheque. Vendor invoices must be uploaded today, so Deborah has no way to record them. [src: 2026-10-12-test-quote-po-client-invoice-review L382-384]
- JP says no-bill purchases should not go through vendor invoices but be entered by hand in the client invoice. Kaushal agrees and wants the core flow working first. [src: 2026-10-12-test-quote-po-client-invoice-review L390-392, L397, L400]
- Kaushal makes dummy vendor invoices by giving a PO to ChatGPT. Deborah worried only JP's ChatGPT can do this; JP says it is only for tests and not for real use. [src: 2026-10-12-test-quote-po-client-invoice-review L363, L378-380, L395]

**Purchase orders**
- Deborah wants the vessel name printed on the PO so the driver and stock man know which vessel the goods are for. For one Trinidad vendor that is also a ship chandler she never shows the vessel name. [src: 2026-10-12-test-quote-po-client-invoice-review L434-436, L440]
- The PO has remarks per line but no remarks for the whole PO. Deborah wants a general remarks box near the vessel name for instructions such as collect today or process urgently. [src: 2026-10-12-test-quote-po-client-invoice-review L444-450]

**Client invoice**
- The client invoice cost price shows in USD and Deborah wants TT dollars, because USC thinks in TT dollars. Kaushal points out a currency switch between TT and USD. [src: 2026-10-12-test-quote-po-client-invoice-review L466-468, L491, L499]
- Deborah wants to see which size the cost price relates to, such as a 750 ml bottle quoted for a 450 ml request. Kaushal says that comes through the remarks, which are empty now because the test data has no quotation remarks. [src: 2026-10-12-test-quote-po-client-invoice-review L472-477]
- When an item is out of stock Deborah buys a substitute, for example a 28 oz tin instead of 1 lb and fewer tins, so she must change unit size, cost and selling price on the line while the line value stays reasonable. [src: 2026-10-12-test-quote-po-client-invoice-review L504, L514-518]
- Changing the unit of measure does not convert prices. Kaushal explains the client invoice is only made once the order, the POs and the packaging are confirmed, so no changes were expected there. [src: 2026-10-12-test-quote-po-client-invoice-review L524-526, L531-533]
- Deborah wants the client invoice to show the cost USC actually paid, from uploaded vendor invoices, and the true margin per vessel and delivery in TT dollars, to decide whether to supply a loss-making line. Kaushal says actual margins are in the accounts and reports section and agrees to add them to the client invoice. [src: 2026-10-12-test-quote-po-client-invoice-review L549-550, L554-556]
- Deborah asks for undo and redo on the right-hand side of the client invoice because she could not remember what she had changed. [src: 2026-10-12-test-quote-po-client-invoice-review L560-563]

**Next steps**
- Kaushal wants one list of wanted changes per screen instead of daily one-by-one asks, and says he told Matthew go-live is possible within two weeks. [src: 2026-10-12-test-quote-po-client-invoice-review L459-463]
- Deborah wants to upload vendor invoices for the five-item test order, assign them to ships, put some in stock and check inventory and the client invoice; inventory is empty today. JP argues the test is more accurate if orders are built from real vendor invoices, and Deborah agrees to try two or three items. [src: 2026-10-12-test-quote-po-client-invoice-review L658-663]

## IDs
Created: decisions D-061 to D-064; requirements R-116 to R-127; questions Q-041 to Q-044; promises P-103 to P-114.
Changed: P-096 DONE.

## Data quality
Header says 1h 30m and the text ends cleanly at L669, so no junk tail. L10-12 then jumps to 00:05:50, so the first minutes were waiting. The label 'Deborah Abraham' is JP, not Deborah (see attendees_note). The transcript often writes 'code', 'court' or 'coat' where context points to quote, and 'beers' for POs at L225; items here say quote and PO. Many lines are noise (for example L105, L131, L309). Numbers are shaky: beef invoice date is 26 August at L45 but 24 at L64; flour price per kg (L202, L274) and ketchup price (L297) are unclear; the exchange rate '$6' at L504 and the custom expense currency are unclear. The earlier Friday call is referred to without a date (L459).
