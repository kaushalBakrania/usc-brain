# 2026-11-09 USC and Tidal progress check before testing

Type: check-in. Raw: [raw/meetings/2026-11-09-supplier-bill-matching-test-plan.md](../../raw/meetings/2026-11-09-supplier-bill-matching-test-plan.md). Original: USC X Tidal (21).docx.

Summary:
1. Kaushal walked Deborah through an eight point list in the meeting chat (supplier bill matching, vessel call view, captain signed copies, stock value) and said those eight are built.
2. Four more points on the receivables side are still being built; Kaushal will upload everything on 2026-11-10 and USC tests on Tuesday and Wednesday, with the next meeting on Thursday morning.
3. Deborah asked about go-live data: Kaushal said only the master catalogue with correct prices and suppliers is needed, and current data stays only if the prices are current.

## Attendees
Header lists Kaushal Bakrania, Deborah Abraham, Preet Dave and Jp (L5). Kaushal speaks for Agility (inferred from hint list and 'my colleagues', L173). Deborah speaks as the USC client user (inferred, L152). Jp joins late by audio while driving and speaks briefly (L108, L121). Preet Dave (Agility, inferred) speaks only at L61 and L282-285. 'Matthew' at L47 and L77 looks like a garbled label or an off-call person; he does not speak. 'Vishal' at L109 and L220 is garbled and not matched to anyone.

## Key points
**Supplier bills**
- Kaushal pasted a list of eight points in the meeting chat; the list itself is not in the transcript, Deborah read parts of it aloud. [src: 2026-11-09-supplier-bill-matching-test-plan L77]
- Eight of the 10 to 11 items from the last Friday call are built; two or three remain. [src: 2026-11-09-supplier-bill-matching-test-plan L103-107]
- A supplier bill links automatically to the PO it was meant for. [src: 2026-11-09-supplier-bill-matching-test-plan L79-81]
- If the match is not confident, the bill is flagged and the user can divert it to the right PO by hand. [src: 2026-11-09-supplier-bill-matching-test-plan L87-89]
- The bill check screen shows only the problem lines. [src: 2026-11-09-supplier-bill-matching-test-plan L94-95]
- One supplier bill covering several POs is split across them, for example part of a case quantity to one PO and the balance to the next. [src: 2026-11-09-supplier-bill-matching-test-plan L96-100]
- A vessel call view shows all supplier invoices for one ship visit together, because one visit can have separate POs for bonded and category orders. [src: 2026-11-09-supplier-bill-matching-test-plan L132-133]
- Captain signed invoice copies can be uploaded, and the app notifies when one is missing. [src: 2026-11-09-supplier-bill-matching-test-plan L137-139]
- The app remembers each supplier's own name for our item, so it only has to be set once. [src: 2026-11-09-supplier-bill-matching-test-plan L140-142]

**Inventory**
- Stock value before VAT is shown today and at each month end, as the total value of goods in inventory. [src: 2026-11-09-supplier-bill-matching-test-plan L146-147]
- Stock keeps the cost it was bought at, so an old special price can be used on a client invoice. [src: 2026-11-09-supplier-bill-matching-test-plan L152-155]

**Receivables**
- Four points on the receivables side are still being built, including one customer payment split across invoices. [src: 2026-11-09-supplier-bill-matching-test-plan L167-168]
- Supplier bill lines flow to the client invoice automatically and problem ones are highlighted; Kaushal agreed. [src: 2026-11-09-supplier-bill-matching-test-plan L168-171]

**Testing**
- Jp tested on Saturday and reported bugs in vendor POs and client invoices; Kaushal had not read them before the call. [src: 2026-11-09-supplier-bill-matching-test-plan L157-159]
- Agility uploads the new build on Tuesday morning and USC tests on Tuesday and Wednesday. [src: 2026-11-09-supplier-bill-matching-test-plan L179-180]
- Kaushal expects most of Jp's client invoice issues to be fixed in tomorrow's update. [src: 2026-11-09-supplier-bill-matching-test-plan L226-228]

**Rollout**
- The seafood price list Deborah sent is processed on Agility's side but not yet on the live app. [src: 2026-11-09-supplier-bill-matching-test-plan L188-189]
- Agility still needs the testimonial videos from USC; Jp has not recorded his yet. [src: 2026-11-09-supplier-bill-matching-test-plan L187, L250]

**Go-live data**
- Deborah asked how go-live will be organised, since the system holds test data. [src: 2026-11-09-supplier-bill-matching-test-plan L196]
- Order quantity and billed quantity are shown separately; the billed cell stays empty until the bill is uploaded. [src: 2026-11-09-supplier-bill-matching-test-plan L275-277]

## IDs
Created: decisions D-100 to D-102; requirements R-224 to R-225; questions Q-065 to Q-068; promises P-174 to P-180.
Changed: R-214 raised again; R-222 raised again; R-206 raised again; P-166 DONE.

## Data quality
About the first 16 minutes (L10-107) are mostly small talk on food and holidays; Jp's audio is poor and he was driving (L108-135, L213-229). Jp joined briefly around L73-76 and left (L91), then rejoined (L108). The eight point and four point lists were in the meeting chat and are not in the transcript, so only parts read aloud by Deborah are captured, with garbled words such as 'pure check screen', 'event invoice' and 'stop value' left as heard. Counts are inconsistent: Kaushal says eight of 10 to 11 items are built with two or three left (L103-107), then speaks of four points still in build (L167, L183). Name labels such as Matthew and Vishal are garbled. The last line says Kaushal stopped transcription.
