# 2026-10-20 Tidal demo: invoice cost, substitutions, customs

Type: demo and test feedback. Raw: [raw/meetings/2026-10-20-client-invoice-cost-and-customs-review.md](../../raw/meetings/2026-10-20-client-invoice-cost-and-customs-review.md). Original: USC X Tidal (14).docx.

Summary:
1. Kaushal demoed the latest Tidal build to Deborah (JP likely on the second label): bigger pop-up, convert-all-to-cases on vendor POs, tin/can/jar as one piece, keywords in the master catalog, TT dollar prices and quote information on the client invoice.
2. Main gap found: the client invoice still showed cost from the PO and did not pick up a freshly uploaded vendor invoice. Deborah wants client invoice cost to come from the actual vendor invoice for that vessel. Kaushal agreed and will make it automatic.
3. Deborah explained pack substitutions (1 lb tin quoted, number 10 tin bought) and why customs expense is billed on a separate page, and asked for an option per invoice. Agility will make the changes and tell USC on WhatsApp; USC will test with real invoices.

## Attendees
Spoke: Kaushal Bakrania (Agility, inferred from running the demo and talking about 'we' building it, L25), Vishal Mishra (Agility, inferred, only two greeting lines, L11-13), Deborah (USC, inferred from her business talk about customs and Europe, L275) under the labels 'deborah' and 'Deborah Abraham'. The two labels look like two people sharing a dabraham account: deborah says 'I seen two, I seen 3 dabraham' (L22) and addresses the other label as JP (L395-398, L409). So 'Deborah Abraham' is probably JP at times (inferred), but this is not certain. Kaushal is once called Kalpesh (L328). Preet, Ayushi and Vishal are named as joining the next call (L416-420).

## Key points
**Build shown**
- Kaushal shared the updated link and demoed the latest build, starting from an RFQ and the confirm order screen. [src: 2026-10-20-client-invoice-cost-and-customs-review L25, L31]

**Units and catalogue**
- A tin, can or jar now counts as one piece, as agreed in an earlier call. [src: 2026-10-20-client-invoice-cost-and-customs-review L33]
- The Add item to master catalog pop-up now has the keywords field and is bigger, as Matthew asked. [src: 2026-10-20-client-invoice-cost-and-customs-review L35-37]
- The convert-all-to-cases button exists on vendor POs but is not shown once the POs are sent. [src: 2026-10-20-client-invoice-cost-and-customs-review L51]
- Deborah noted that meat does not come in cases, so converting everything to cases would be awkward for that supplier. [src: 2026-10-20-client-invoice-cost-and-customs-review L55]
- On the Camacho order no line was converted to cases; Deborah said they would probably need to tell the system one bag is 10 kg. [src: 2026-10-20-client-invoice-cost-and-customs-review L58-62]
- For mayonnaise bottles the item must be added to the master catalog first, then it can convert. [src: 2026-10-20-client-invoice-cost-and-customs-review L65]
- Older orders are not in cases because they predate the change; new orders all convert. [src: 2026-10-20-client-invoice-cost-and-customs-review L88]

**Client invoice screen**
- The client invoice now shows TT dollar prices, as asked earlier. [src: 2026-10-20-client-invoice-cost-and-customs-review L96]
- A quote information block shows the quoted price next to the vendor invoice price so price changes are visible. [src: 2026-10-20-client-invoice-cost-and-customs-review L100]
- Deborah said the invoice must show currency, since almost all are US dollars. Kaushal said it is shown, and she confirmed the printed invoice will show US. [src: 2026-10-20-client-invoice-cost-and-customs-review L111-113]

**Vendor invoice upload**
- On upload, staff see a prompt that the vendor invoice will update the master catalog price, with per kg and per item prices, so odd prices are noticed. [src: 2026-10-20-client-invoice-cost-and-customs-review L143-145]
- Once the invoice is confirmed and synced, the master catalog price changes and the next quotation uses it. [src: 2026-10-20-client-invoice-cost-and-customs-review L147]

**Cost on client invoice**
- After the vendor invoice was uploaded, the client invoice still showed cost from the PO and had not picked up the invoice cost. [src: 2026-10-20-client-invoice-cost-and-customs-review L155]
- Deborah Abraham recalled that last time the cost was pulled from vendor invoices, and asked to remove the cost price and upload fake vendor invoices to see it from scratch. [src: 2026-10-20-client-invoice-cost-and-customs-review L118-124]
- Kaushal later said the test did not change anything because the uploaded invoice price equalled the quoted price, so a different price is needed to test. [src: 2026-10-20-client-invoice-cost-and-customs-review L331]
- A second upload with a changed price still did not update the client invoice cost. Kaushal accepted the point and said it should change the cost and flag it. [src: 2026-10-20-client-invoice-cost-and-customs-review L380-382]
- Deborah explained that the true cost is what the vendor actually billed, including a vendor mistake, so the client invoice must use the invoice cost to show true profit. [src: 2026-10-20-client-invoice-cost-and-customs-review L213]
- Kaushal said the cost will update to the invoice price automatically and a price below the 30% markup will be flagged for review. [src: 2026-10-20-client-invoice-cost-and-customs-review L218]
- Deborah said markups should not be changed automatically, but a substituted item may need a manual price review. [src: 2026-10-20-client-invoice-cost-and-customs-review L219-223]

**Substitutions**
- Example: a 1 lb tin was quoted, a number 10 tin (about 6 lb) was bought, so cost is divided by 6 to get a per pound cost and the selling price is kept. [src: 2026-10-20-client-invoice-cost-and-customs-review L227-233]
- Deborah would change the invoice unit to pounds (48 lb) and write in the description that one tin equals 6 lb and 8 tins are supplied. Kaushal said that can be done. [src: 2026-10-20-client-invoice-cost-and-customs-review L241-245]
- Substitution happens when an item is out of stock and a different size or brand is bought, usually on a couple of lines per invoice. [src: 2026-10-20-client-invoice-cost-and-customs-review L249]

**Customs expense**
- Customs expense is on a separate page of the client invoice and the delivery slip because clients take a percentage discount off the whole bill and customs cannot be discounted. [src: 2026-10-20-client-invoice-cost-and-customs-review L265]
- The delivery slip carries the customs page so the captain knows customs is payable. [src: 2026-10-20-client-invoice-cost-and-customs-review L273]
- For food, customs is normally separate; for hardware, which gets no discounts, customs sits inside the invoice. Some clients prefer it together. [src: 2026-10-20-client-invoice-cost-and-customs-review L291]

**Vessel assignment**
- Assigned vessel is set outside the vendor invoice, and it ties to the vessel, not to a single order. Split by vessel is for splitting items between two vessels. [src: 2026-10-20-client-invoice-cost-and-customs-review L356-366]

**Testing**
- USC would need fake vendor invoices to test end to end; Deborah Abraham asked why real invoices are not used, and Deborah agreed to create an RFQ from a real invoice. [src: 2026-10-20-client-invoice-cost-and-customs-review L321-325]

**Wrap up**
- Kaushal said the flow is usable and two or three things remain, mainly the client invoice cost. He asked USC to use it as in daily work and send feedback on WhatsApp. [src: 2026-10-20-client-invoice-cost-and-customs-review L390, L394]
- Kaushal will be away and rejoins next Tuesday; Preet will be on tomorrow's call, with Ayushi and Vishal. [src: 2026-10-20-client-invoice-cost-and-customs-review L416-420]

**Business context**
- USC deals with a catering company in Europe and supplies the captain in Trinidad, with an 8 hour time difference, so USC sometimes decides on the spot. [src: 2026-10-20-client-invoice-cost-and-customs-review L275-279]

## IDs
Created: decisions D-077 to D-080; requirements R-158 to R-165; questions Q-051; promises P-132 to P-136.
Changed: P-125 DONE; Q-044 ANSWERED.

## Data quality
Header says 4h 0m, but speech runs only from 00:04:31 to about 01:15:54 and the file ends at L425, so the duration is wrong or the tail is empty. Gaps with no text: about 4 minutes between L378 (01:06:38) and L379 (01:10:47) while Kaushal uploaded an invoice, and 00:20:43 to 00:22:04 (L138-139). Heavy auto-transcription garble: names (Aditya, Kalpesh, Dhaval, Ansh, Preet addressed oddly), numbers around the 9.60 cost ('9.68', '960', '22 to 3.4 divided by 24', '230 divided by 24'), and many lines are fragments. The two Deborah labels are ambiguous. Figures not repeated in this file are left out on purpose.
