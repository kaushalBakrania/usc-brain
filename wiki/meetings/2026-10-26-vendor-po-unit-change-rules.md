# 2026-10-26 Vendor PO unit changes and bill uploads

Type: check-in. Raw: [raw/meetings/2026-10-26-vendor-po-unit-change-rules.md](../../raw/meetings/2026-10-26-vendor-po-unit-change-rules.md). Original: USC X Tidal (15).docx.

Summary:
1. Short call between Jp and Preet Dave. Jp checked whether the code-only (PriceSmart) vendor bills were uploaded and deployed. Preet was pretty sure they are, and Kaushal is back on 2026-10-27.
2. Unit conversion rules were agreed: unit changes (for example pack to case) apply only to the vendor PO, never to the client quotation or the confirmed order, and USC wants to keep changing them even after the PO is sent. Solid-item conversion (kg to grams to ounces) is built in QA and under test.
3. Friday fixes are almost done on the QA branch. Preet will push to master in about a day and update Jp, who will retest. Jp also wants to upload today's price mod bill.

## Attendees
Two speakers: Jp (USC, inferred from his role as the client tester, L12, L60) and Preet Dave (Agility, inferred from building and pushing the fixes, L61). Jp says 'Mom would not be joining us today' (L12); this is probably a garbled label for Deborah but is not confirmed. Kaushal is mentioned, not present (L15).

## Key points
**Scope and status**
- Jp is alone on the call and wants to go through the bills that carry only an item code and no description. [src: 2026-10-26-vendor-po-unit-change-rules L12]
- Preet says the code-only PriceSmart vendor bills are uploaded and he is pretty sure they are deployed. [src: 2026-10-26-vendor-po-unit-change-rules L15]
- Preet says Kaushal is expected back on the day after the call (2026-10-27). [src: 2026-10-26-vendor-po-unit-change-rules L15]
- Preet shared his screen on a screenshot Jp took; he read out 'custom expense allocation proportionally'. Jp says it is the same as what was covered on Friday. [src: 2026-10-26-vendor-po-unit-change-rules L23, L28]

**Unit conversion**
- Jp asks again what the solution was for converting ounces to litres. [src: 2026-10-26-vendor-po-unit-change-rules L30]
- Preet answers that solid items get a conversion: kg to grams and grams to ounces, as with the earlier formula. Litres are not mentioned in the reply. [src: 2026-10-26-vendor-po-unit-change-rules L31]
- That conversion is already built in QA and is being tested. [src: 2026-10-26-vendor-po-unit-change-rules L31, L33]
- Jp wants quantities worked out from the conversion (such as 24 packs to a case) so vendor prices that do not add up can be checked. Preet thinks this is already in place on the vendor PO side. [src: 2026-10-26-vendor-po-unit-change-rules L34-38]

**Vendor PO unit changes**
- Preet asks whether a unit change on the vendor PO (for example to pack) should also change the confirmed order. [src: 2026-10-26-vendor-po-unit-change-rules L39]
- Jp says unit changes are for the vendor PO only, because the confirmed order has to go back to the client's units. [src: 2026-10-26-vendor-po-unit-change-rules L40]
- On a client quotation USC cannot change the client's units to packs if the client asks for cans or tins. Admin-side items can be changed freely. [src: 2026-10-26-vendor-po-unit-change-rules L44, L46]
- Preet asks if unit changes should stop once the PO is sent to the vendor. Jp says USC still needs them, for example when a vendor only accepts cases. [src: 2026-10-26-vendor-po-unit-change-rules L49, L53-56]

**Next steps**
- Preet says the Friday items are almost done and are being tested on the QA branch. He expects to push to master in about a day. [src: 2026-10-26-vendor-po-unit-change-rules L61]
- Jp calls these tiny fixes that make the flow smoother and wants to be told when they are corrected so he can retest. [src: 2026-10-26-vendor-po-unit-change-rules L60, L62]
- Jp wants to upload the price mod bill shown today as well. Preet says to try it with a quotation or two and he will help if it fails. [src: 2026-10-26-vendor-po-unit-change-rules L64-65]

## IDs
Created: decisions D-086 to D-087; requirements R-187 to R-190; questions Q-058 to Q-060; promises P-150 to P-153.
Changed: none.

## Data quality
Auto-transcript, 9m 40s, timestamps end at 00:09:33, so duration looks right. No speaker was unlabeled. Many words are garbled: 'Mom' (L12, probably Deborah), 'price mod' and 'price month' (L12, L64), 'Prize Smart' (L15), 'window PO', 'vendor appeal', 'vendor peers', 'vendor views' and 'Windapio' (vendor PO variants), 'tans' (L44, probably tins or cans), 'gauge' (L31), 'placement' (L65). L17, L19-21, L35, L41-43 and L55 are near-noise. The meaning of 'custom expense allocation proportionally' (L23) is not explained. Whether USC also needs unit changes after the vendor PO is sent (L49-56) is inferred from partly garbled lines. Time zone is not stated in the source.
