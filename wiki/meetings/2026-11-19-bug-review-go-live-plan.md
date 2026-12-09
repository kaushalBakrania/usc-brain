# 2026-11-19 Bug review, stock use and go-live plan

Type: bug review and requirements. Raw: [raw/meetings/2026-11-19-bug-review-go-live-plan.md](../../raw/meetings/2026-11-19-bug-review-go-live-plan.md). Original: USC X Tidal (23).docx.

Summary:
1. Kaushal had no demo because the changes from the day before are still in development. He asked how USC mixes stock and supplier buying, then went through USC's bug screenshots: a vendor bill blocked by a supplier VAT error, the same beef on three lines, cake mix case conversion, and a client invoice cost price flag.
2. USC agreed to start making every quote in the system, module by module. Portal RFQs are entered manually at first, with automation planned after 19 December. Deborah will send a video on 2026-11-20 because the Agility group travels on Sunday.
3. New asks: admin override on a mismatched bill with a reason, one stock entry per box, auto-fill of 1 case for whole cases, a category column on the quotation list, an Other payer option with cash on delivery noted, and a quarterly IFS price list. Next meeting is Monday 2026-11-23.

## Attendees
Header lists Deborah Abraham, Kaushal Bakrania and Ayushi Soni. Deborah is USC (inferred from 'our stock' and 'our supplier', L30-34). Kaushal is Agility (inferred: he builds the system and offers to give admins access, L150). Ayushi only greets (L13). JP joins around L96-L99 (Kaushal says 'Hi, hi, JB', L98). From about L96 JP's words, side talk in Deborah's room and Deborah's own words all sit under the Deborah label, so the speaker of many lines is unclear.

## Key points
**Status**
- Kaushal had nothing to show: the changes agreed the day before are still in development, so he came with questions. [src: 2026-11-19-bug-review-go-live-plan L21-23]

**Stock vs buying**
- USC buys very large quantities (100 to 200 kg) from the supplier and serves small quantities from its own stock to rotate it, except when lead time is too short to dig out stock. [src: 2026-11-19-bug-review-go-live-plan L30, L34, L42]
- USC has stock but no idea how much, so it cannot rotate stock well; it expects the system to show quantities. [src: 2026-11-19-bug-review-go-live-plan L38]
- USC keeps little stock because stock can expire and it has no computerised system; with a working system it could hold more and send fewer drivers to suppliers. [src: 2026-11-19-bug-review-go-live-plan L48, L54]

**Go-live plan**
- Kaushal says the quotation module does almost everything USC asked for; only the portal automations are not configured. He needs USC's portal logins and still has to configure the IFS Excel update. [src: 2026-11-19-bug-review-go-live-plan L63-67]
- Kaushal proposes going live module by module, starting with the inbox and the generator, with every quote made in the system instead of Excel. Deborah agrees. [src: 2026-11-19-bug-review-go-live-plan L67-69, L293-294]
- Deborah wants portal RFQs entered manually for now to keep control, starting small (she said 120 items, as transcribed), and plans to start automation after 19 December. [src: 2026-11-19-bug-review-go-live-plan L329, L332, L340]
- Deborah will send Kaushal a video tomorrow because Nihar leaves on Sunday and the group wants it first; she has no phone from Friday to Sunday on a retreat. [src: 2026-11-19-bug-review-go-live-plan L302-303, L517]

**Next steps**
- Next meeting is Monday 2026-11-23 because there are many changes to make. [src: 2026-11-19-bug-review-go-live-plan L496-497]

**IFS pricing**
- IFS wants its prices set every quarter; updating by hand is hard, so USC only updates items it thinks IFS buys most, mainly meats. The list was last updated about a year ago (as said). [src: 2026-11-19-bug-review-go-live-plan L78, L88, L94]
- A short-notice IFS request (Monday 5 pm for Tuesday) forced buying from non-usual suppliers at higher cost, so USC changed prices on the invoice and its markup fell. [src: 2026-11-19-bug-review-go-live-plan L80-84]
- Deborah wants the system to produce IFS's quarterly price list; it comes after the client invoice in priority. [src: 2026-11-19-bug-review-go-live-plan L76, L86, L94]

**Review**
- Deborah raised the earlier idea of a review marker when a price is used (words garbled); Kaushal said the review module is still in development. [src: 2026-11-19-bug-review-go-live-plan L60-61]

**Vendor bill bugs**
- A supplier charged VAT on pork belly in error; USC had to add VAT in the system so the bill total matched, because the system blocks proceeding when the total does not add up. USC still has to ask the supplier for a credit note, which can take days. [src: 2026-11-19-bug-review-go-live-plan L121, L135, L145]
- Kaushal will give admins access to continue when a bill does not match, and the system will ask for a reason. [src: 2026-11-19-bug-review-go-live-plan L148-152]
- A supplier bill lists the same item (Uruguay beef) on three lines, one per box with a different weight; Deborah says the supplier bills by box. For stock, USC wants one entry per box so the stock man can pick the exact box. [src: 2026-11-19-bug-review-go-live-plan L154-155, L175]
- On a cake mix line the vessel asked for 350 g while the vendor carries 13.25 oz, and the 12 per case pack was not converted to cases. Kaushal says the AI matched a different catalogue item because bill lines carry no unique ID. [src: 2026-11-19-bug-review-go-live-plan L215, L225, L462]
- The AI read a line three times when the bill had it twice; deleting the extra line item works but was glitchy. [src: 2026-11-19-bug-review-go-live-plan L237, L240-241]

**Client invoice**
- The cake mix cost price was not taken from the PO and showed a price flag of about 1000% high, because the PO was costed per 350 g pack while the vendor bill price is per case of 12. Kaushal will add case conversion to reconciliation. [src: 2026-11-19-bug-review-go-live-plan L249, L476, L483, L491]
- The 'who pays' choice is owner or agent; USC needs Other, because a captain sometimes pays cash on delivery for personal items. Once cash on delivery was not stated on the invoice and the captain did not pay. [src: 2026-11-19-bug-review-go-live-plan L415, L430, L438, L443]

**Quotation screen**
- One vessel often sends several RFQs for different categories (food, cabin, bonded, electrical). Deborah wants a category or type column on the quotation list so these can be told apart. [src: 2026-11-19-bug-review-go-live-plan L407-413]

**Quote file**
- Deborah does not like the exported quote file putting everything under provisions; she wants sub-categories (dairy, pork, beef, chicken, dry stores). When the client sends a categorised list, USC must follow the client's format. [src: 2026-11-19-bug-review-go-live-plan L353, L373]

**ShipServ**
- ShipServ tried to make USC pay RGO bills although RGO had not paid USC; it is now sorted with corrected invoices and USC must reconcile ShipServ statements against its own system. [src: 2026-11-19-bug-review-go-live-plan L310, L312, L315]

## IDs
Created: decisions D-109 to D-112; requirements R-246 to R-257; questions Q-073; promises P-199 to P-205.
Changed: R-110 raised again.

## Data quality
Auto-generated and heavily garbled. L10 is stray audio unrelated to the call. From about L96 several speakers share the Deborah label. 'code' appears to mean quote and 'title' (L69) is probably Tidal; the portal ShipServ is heard as 'ship show', 'ship serve' and 'ships serve'. Price figures around the cake mix (260, 238.5, 2250, 1987, 12) are garbled and are not recorded. '120 items' (L329) and 'review supplier' (L60) are unclear. Header duration 53m41s matches the last timestamp (00:52:31).
