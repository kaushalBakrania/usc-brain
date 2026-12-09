# 2026-11-06 Vendor invoice matching and client billing flow

Type: requirements and progress check-in. Raw: [raw/meetings/2026-11-06-vendor-invoice-auto-matching-review.md](../../raw/meetings/2026-11-06-vendor-invoice-auto-matching-review.md). Original: USC X Tidal (20).docx.

Summary:
1. Deborah wanted to walk through the Wisdom vessel order and argued that client billing must run from the vendor invoice, not the PO, because the vendor invoice shows what was actually supplied.
2. Kaushal said Agility is building one-click matching of vendor invoices to POs. One invoice per PO already matches; one PO with several invoices is still in test and is due Monday 2026-11-09. A manual match option for differently named items was agreed.
3. Plan: Deborah waits for the Monday walkthrough and tests Tuesday and Wednesday. Open topics are inventory (USC has no system today), a per-vessel summary of order sections, and receivables.

## Attendees
Header lists Kaushal Bakrania, Ayushi Soni and Deborah Abraham. Kaushal (Agility, inferred from 'we're building something' L39 and 'Nihar is also asking you for videos' L173) and Deborah (USC, inferred from 'we always use the actual Vendor invoice to bill our client invoice' L56) carry the meeting. Ayushi Soni (Agility, inferred from the header and side talk with Kaushal before Deborah joins, L13-19) says only a few words at L214 and L217. Deborah says Matthew is in an appointment and JP is with a client (L22, L174); neither joined. Kaushal calls Deborah 'dabraham' (L21, L33).

## Key points
**Invoice attach flow**
- Deborah wanted to go through the Wisdom vessel order on screen to understand how invoices attach to the client invoice. [src: 2026-11-06-vendor-invoice-auto-matching-review L24]
- Today a user must attach each vendor invoice to its PO by hand, which Kaushal said takes a lot of time with more than 100 items. [src: 2026-11-06-vendor-invoice-auto-matching-review L35-39]

**One-click matching**
- Agility is building a one-click flow: attach the vendor invoices and the system finds the matching POs without pressing a button for each PO. [src: 2026-11-06-vendor-invoice-auto-matching-review L39-43]

**Vendor invoice vs PO**
- Deborah said USC bills the client from the vendor invoice because it shows what was actually supplied, while the PO shows only what was asked for. [src: 2026-11-06-vendor-invoice-auto-matching-review L50, L56]
- Supply can differ from the order (out of stock, supplier mistake, ordered 5 got 4); USC then calls the supplier or moves to another supplier. [src: 2026-11-06-vendor-invoice-auto-matching-review L48-50]
- Deborah wants the vendor invoice to show what USC was short on, so staff can address the gap. [src: 2026-11-06-vendor-invoice-auto-matching-review L58]

**Manual matching**
- Deborah said some items are named differently by USC and suppliers (a meat cut called cloth by USC and beef silverside by the supplier), so the system needs a manual match. [src: 2026-11-06-vendor-invoice-auto-matching-review L68]
- Kaushal said there will be an option to match items manually when the system cannot. [src: 2026-11-06-vendor-invoice-auto-matching-review L67]

**Multiple invoices per PO**
- Matching works when each PO has its own invoice. One PO with several invoices (partial deliveries) is not matched automatically yet and is in test. [src: 2026-11-06-vendor-invoice-auto-matching-review L99-101]
- Deborah confirmed one PO often gets about three invoices because different departments bill separately. [src: 2026-11-06-vendor-invoice-auto-matching-review L102]

**Automation principle**
- Kaushal said Agility will automate everything possible and let a human step in only when necessary, so JP has as little work as possible. [src: 2026-11-06-vendor-invoice-auto-matching-review L105-107]
- Kaushal said a user sitting at the screen for more than one hour would make the system no better than Excel. [src: 2026-11-06-vendor-invoice-auto-matching-review L133]

**Exceptions**
- Deborah said staff would step in only on a mismatch, with the system flagging quantity too small or too big, then staff choose to break a case or send the whole case. [src: 2026-11-06-vendor-invoice-auto-matching-review L108]

**Client invoice pressure**
- Matching vendor invoices to the client invoice is stressful because time between billing, packing and delivery is short. [src: 2026-11-06-vendor-invoice-auto-matching-review L112]
- Deborah expects to scan 150 to 200 lines quickly and wants the system to alert her when a figure is too high or too low. [src: 2026-11-06-vendor-invoice-auto-matching-review L128-130]

**Schedule**
- Kaushal expects the multi-invoice matching to be done by Monday 2026-11-09 and will show it then. [src: 2026-11-06-vendor-invoice-auto-matching-review L117-119]
- Agility will be on holiday Tuesday and Wednesday next week (2026-11-10 and 2026-11-11). [src: 2026-11-06-vendor-invoice-auto-matching-review L143-147]
- Deborah will be away on holiday from the 21st to the 29th (month not stated); JP may carry on and she may join meetings by internet. [src: 2026-11-06-vendor-invoice-auto-matching-review L158]
- Deborah will not test over the weekend. She waits for the Monday walkthrough, then tests Tuesday and Wednesday. After Monday, only inventory remains to build. [src: 2026-11-06-vendor-invoice-auto-matching-review L182-185]

**Inventory**
- Deborah has no inventory system; stock sits physically in freezers with no control, and she does not know how inventory will connect to invoices. [src: 2026-11-06-vendor-invoice-auto-matching-review L164]

**Summary and receivables**
- A ship can have about five orders (bonded, cabin, food) handled by different people, and the vessel needs a summary to confirm every section was sent. [src: 2026-11-06-vendor-invoice-auto-matching-review L188-190]
- Signed invoices sometimes go missing between the vessel and the office, so Deborah needs to see which order sections went and which came back. [src: 2026-11-06-vendor-invoice-auto-matching-review L192-196]
- Deborah sends the client a summary of invoices to ask for payment, and wants the receivable side addressed as well as the payable side. [src: 2026-11-06-vendor-invoice-auto-matching-review L198-200]

## IDs
Created: decisions D-096 to D-099; requirements R-213 to R-223; questions Q-064; promises P-170 to P-173.
Changed: none.

## Data quality
Auto-generated transcript, 33m19s. Lines 10-19 are Agility side talk in mixed languages and garbled, treated as noise. Deborah says her connection went blank for one to two minutes (L94-96) and Kaushal repeated his explanation (L97-101). Numbers are garbled in places ('33 PO's', '333 invoices', L93, L97), so no counts were taken from them. Words like 'wisdom', 'moonshine', 'cloth', 'coyote' and 'bubble' (L188) may be mis-heard and are kept as heard. The 21st to 29th absence has no month stated. Time zone is not stated; Kaushal says it is 7:30 in the evening for him (L205).
