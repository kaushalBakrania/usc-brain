# 2026-08-03 TIDAL x USC: vendor invoice rules and client price list demo

Type: demo and requirements walkthrough. 49m 11s, 1:52PM (time zone not stated). Raw: [raw/meetings/2026-08-03-vendor-invoice-price-list-demo.md](../../raw/meetings/2026-08-03-vendor-invoice-price-list-demo.md). Original: TIDAL x USC-20260803_192209-Meeting.txt (a .docx copy of the same meeting is also in raw/originals).

Summary:
1. Deborah explains how USC splits one supplier purchase across vessels and stock; Agility agrees to ask "inventory or vessel" at vendor invoice upload and "stock or purchase" on client invoices.
2. Ayushi walks through the vendor invoice screen (reprocess, edit, delete, verify) and the client price list flow (send, convert to order, export); the client must never see VAT.
3. Still open: assorted items (yoghurt, cookies) as one item, very long receipts, and a client-only export versus an internal view.

## Attendees
Deborah Abraham (USC). Kalpesh Matang, Kaushal Bakrania, Ayushi Soni (Agility). Labels as in the source: "Kaushal  Bakrania" has two spaces. The name JP is used toward the Deborah Abraham label at L48 and by that label at L147; it is not resolved whether a second USC person spoke under that label. [src: 2026-08-03-vendor-invoice-price-list-demo L5, L48, L147]

## Key points
Vendor invoice and allocation
- USC puts the ship name on the vendor purchase order and writes the client invoice number on the bill to trace it. [src: 2026-08-03-vendor-invoice-price-list-demo L12-14, L134]
- One vendor invoice can serve several vessels or clients; one client can have several vendor invoices; the same vessel can have the same item on two POs (food, cabin, garden departments), kept separate. [src: 2026-08-03-vendor-invoice-price-list-demo L15-16, L27-32] (R-005)
- Agreed: upload asks inventory or vessel, one or several vessels; any quantity not assigned goes to inventory. [src: 2026-08-03-vendor-invoice-price-list-demo L91-95, L102-103] (D-002)
- Agreed: a client invoice asks whether each line comes from stock or a purchase. [src: 2026-08-03-vendor-invoice-price-list-demo L115-118] (D-003)
- Stock first: take from stock if it covers the quantity; if short, buy the whole quantity and it enters stock. [src: 2026-08-03-vendor-invoice-price-list-demo L110-114] (R-007)
- Meat arrives in cases of different weights; the stockman picks cases to get nearest the ship's weight (50.1 kg of 100 kg, balance 49.9 kg). [src: 2026-08-03-vendor-invoice-price-list-demo L72-83] (R-004)
- Part-case use: pull the used bottles, leave the rest visible in stock. [src: 2026-08-03-vendor-invoice-price-list-demo L10, L18-20] (R-006)
- Client invoice worksheet should show per line whether it came from stock or which vendor, with short supplier codes (MD, MT), for tracing quality problems. [src: 2026-08-03-vendor-invoice-price-list-demo L120-124] (R-002)
- Client invoice numbers are U0001 upward; vendor invoices should link to them. [src: 2026-08-03-vendor-invoice-price-list-demo L65-70, L130-134] (R-003)

Vendor invoice screen and AI
- Actions: refresh (reprocess), edit, delete. Confidence score shown (99%) and never 100%; calculation discrepancies show a yellow warning with a verify button. [src: 2026-08-03-vendor-invoice-price-list-demo L136-146]
- PDF and image uploads only, no video. Very long receipts are an open problem. [src: 2026-08-03-vendor-invoice-price-list-demo L175-186] (Q-001)

Assorted items
- Ships order "assorted yoghurt" and "assorted cookies"; suppliers deliver mixed flavours. USC wants one item in stock, on the client invoice and in the generator. Kaushal: "we just don't know how", plan tomorrow. [src: 2026-08-03-vendor-invoice-price-list-demo L149-153, L158-160, L167-169] (R-001, Q-003, P-001)

Client price list
- Price list is built from the master catalogue, sent by link or email; the client enters quantities and remarks and submits. [src: 2026-08-03-vendor-invoice-price-list-demo L200-208, L260-262]
- Demo order showed 50 at 0.65; the remark Ayushi entered did not appear. [src: 2026-08-03-vendor-invoice-price-list-demo L210] (Q-005)
- The 5% shown is markup, not VAT. International vessels are not charged VAT; client view drops the price-with-VAT column. About 1% of vessels are local and need VAT. [src: 2026-08-03-vendor-invoice-price-list-demo L213-231] (D-001, R-010)
- Convert to order is a manual click after the client confirms by email; only quantities above 0 carry over, with the client's quantities. [src: 2026-08-03-vendor-invoice-price-list-demo L236-249, L254]
- Client sees description, unit of measure, quantity, unit price, extension, remarks; staff also see source and last updated. [src: 2026-08-03-vendor-invoice-price-list-demo L281-295] (R-008)
- Export should be client-only; a separate internal view; preview before send because email cannot be recalled. [src: 2026-08-03-vendor-invoice-price-list-demo L305-316] (R-009, Q-004)
- Price list (about 700 items, prices used 6 to 12 months) versus quotation (exact quantities, more current, valid one month). [src: 2026-08-03-vendor-invoice-price-list-demo L329-344] (R-011)

## IDs
Created: D-001 to D-003, R-001 to R-011, Q-001 to Q-005, P-001 to P-008.
Changed: none.
