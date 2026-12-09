# 2026-10-13 Client invoice feedback and confirmed order test

Type: test feedback and working session. Raw: [raw/meetings/2026-10-13-client-invoice-feedback-confirm-test.md](../../raw/meetings/2026-10-13-client-invoice-feedback-confirm-test.md). Original: USC X Tidal (11).docx.

Summary:
1. Deborah gave feedback on the client invoice price section, description and packing display, and PDF layout. Kaushal agreed to follow USC's existing invoice format exactly.
2. Kaushal showed a one-page order view idea and Deborah reacted positively. A live test (RFQ email, quote, confirmation email) again did not produce a confirmed order, and Kaushal will check why.
3. Deborah explained bill-to rules (owner versus local agent), signatures, 25 lines per page and packing list matching. She will send a sample delivery slip. Next call Friday or Monday, to be set on WhatsApp.

## Attendees
Only two speaker labels: Deborah Abraham (USC, inferred from 'my staff' and 'my invoice', L286, L388) and Kaushal Bakrania (Agility, inferred from presenting the system and 'we will configure it', L257; he also started the transcription, L401). Kaushal addresses someone as Matthew (L107, L135, L395) and Deborah mentions Matthew moving the HDMI cable (L128), so Matthew may be in the room on the USC side with no label of his own (inferred). Deborah calls someone Vishal (L38, L124, L384), most likely a garble of Kaushal. JP was not on the call, busy with operations (L388).

## Key points
**Client invoice: price section**
- Deborah wants the quoted unit of measure, the quoted selling price and the client remarks shown in the invoice price section, so staff can see what was quoted when they bill. [src: 2026-10-13-client-invoice-feedback-confirm-test L12-14]
- Prices only change when USC cannot buy the exact item quoted, for example a 1 litre bottle instead of a 500 ml bottle. Then the selling price is changed by hand, for example doubled. [src: 2026-10-13-client-invoice-feedback-confirm-test L28, L50]
- Cost price is known in TT dollars only, so staff enter TT cost and the US cost should be calculated automatically at the exchange rate. [src: 2026-10-13-client-invoice-feedback-confirm-test L22]

**Client invoice: review and description**
- Deborah wants description and packing shown next to each line in the review list, because an invoice has about 200 lines and she checks them at a glance. [src: 2026-10-13-client-invoice-feedback-confirm-test L222]
- Descriptions carry a substitution note such as no pork leg boneless, offer pork leg bone in. The ship's cook and captain do not remember the quote, so the note stops wrong item complaints. [src: 2026-10-13-client-invoice-feedback-confirm-test L226, L228]

**Delivery slip and packing list**
- Deborah wants packing details taken from the invoice so invoice, delivery slip and packing list always agree. [src: 2026-10-13-client-invoice-feedback-confirm-test L62]
- In the test the invoice showed 2 cases and the slip 5 boxes. Kaushal said both were typed by hand during testing and system-generated values would match. [src: 2026-10-13-client-invoice-feedback-confirm-test L64, L71]
- Packing list pages should break at the same lines as the invoice pages so the captain can match them, and the delivery slip carries the invoice number. [src: 2026-10-13-client-invoice-feedback-confirm-test L348, L362]

**Invoice PDF layout**
- The invoice must bill the party the order email came from, either the local agent (Navarro in the example) or the foreign owner. [src: 2026-10-13-client-invoice-feedback-confirm-test L278-282]
- A wrong bill-to on a signed invoice blocks payment. The invoice has to be redone and sometimes re-signed by the captain. [src: 2026-10-13-client-invoice-feedback-confirm-test L266, L288]
- Deborah wants the invoice top to show who the payer is, next to the owner or agent name (the transcript reads 'peer'). [src: 2026-10-13-client-invoice-feedback-confirm-test L286]
- Every page needs the invoice number, PO number and company header, balance carried forward and brought forward, and the master's signature. [src: 2026-10-13-client-invoice-feedback-confirm-test L300-304, L332]
- USC fits 25 lines per page, about 8 pages for a 200 line order. The current Tidal PDF fits 14 lines on page one. [src: 2026-10-13-client-invoice-feedback-confirm-test L296-298, L316]
- Kaushal will follow USC's invoice format exactly and use a smaller font only when a description is long. [src: 2026-10-13-client-invoice-feedback-confirm-test L319-323]

**One-page order view**
- Kaushal showed a one-page order view with the original email, quotation, confirmed order, POs, vendor invoices and client invoice in one place, with separate detail pages. [src: 2026-10-13-client-invoice-feedback-confirm-test L85-87, L97]
- Only the front end design changes. The database and backend stay the same, so the design can be changed often. [src: 2026-10-13-client-invoice-feedback-confirm-test L103-105]

**Confirmed order test**
- Yesterday's team test (RFQ sent, then confirmed by email) never showed in Confirmed orders. Deborah says they could not find where the confirmed order came in. [src: 2026-10-13-client-invoice-feedback-confirm-test L132, L194]
- Live test: Deborah emailed a two item RFQ (water, watermelon) to the sales mailbox. It appeared in the Tidal inbox within minutes and a quote was made and sent. [src: 2026-10-13-client-invoice-feedback-confirm-test L144, L148]
- Deborah then emailed a confirmation as a client would, but no confirmed order appeared. Kaushal said confirmation is picked up from a reply to the quote email, and internal tests had worked. [src: 2026-10-13-client-invoice-feedback-confirm-test L173, L197]

**Timeline and staffing**
- Next call is Friday 2026-10-16 if the changes are done, otherwise Monday 2026-10-19. Kaushal will say on WhatsApp. [src: 2026-10-13-client-invoice-feedback-confirm-test L383, L395]
- JP did not join because he is busy in operations. Deborah is helping him as orders increase. [src: 2026-10-13-client-invoice-feedback-confirm-test L386-388]

## IDs
Created: decisions D-065 to D-069; requirements R-128 to R-143; questions Q-045 to Q-047; promises P-115 to P-121.
Changed: P-067 DONE.

## Data quality
Auto transcript, 1h 12m, ends at L401. Heavily garbled in places (L19, L49, L109, L217, L223, L249-251, L345-347). Probable garbles: 'peer' for payer (L286), 'parking' for packing (L216), 'appeal' for PO (L294), 'Russian' for rushing (L18), 'RFU' for RFQ (L161), Navarro written as Novaro, Kaushal addressed as Vishal or Matthew. Some US dollar and exchange rate figures were garbled (rate 'exchange 6', L32) and left out. Deborah's agreement to the one-page order view is read from garbled lines (L82, L118-120). The meeting type field is TO-BE-SET in the header.
