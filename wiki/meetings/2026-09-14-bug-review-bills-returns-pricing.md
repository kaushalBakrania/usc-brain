# 2026-09-14 Bug page walkthrough and vendor bill feedback

Type: bug review and test feedback. Raw: [raw/meetings/2026-09-14-bug-review-bills-returns-pricing.md](../../raw/meetings/2026-09-14-bug-review-bills-returns-pricing.md). Original: USC X Tidal (2).docx.

Summary:
1. Preet and Kaushal showed Deborah the bug reporting page (26 issues raised, with screenshots). The fixes are done but not yet on production.
2. Vendor bill feedback: AMCO bill totals came from a fallback calculation, two page bills must be one PDF, the vessel name line item bug is fixed, and PriceSmart bills carry item codes only so Deborah will send a code file.
3. Rules stated by USC: 1 kg is 2.21 lb, 1 gallon is 4 liters, a short delivery is handled by a return receipt with an internal credit note, and quotes use the monthly price list, not live produce prices.

## Attendees
Spoke: Preet Dave (Agility, inferred, presents the bug page and says 'we are working on', L12-18), Kaushal Bakrania (Agility, inferred, says 'we have added' fixes, L121, L129), Deborah and Jp (one shared label, USC, inferred; most first person lines read as Deborah, e.g. L119-120, so statements are credited to Deborah), Matthew Abraham (USC, inferred from hint, short comments at L111 and L155). Deborah mentions 'Vishal' at L50 and L102 and Kalpesh is named at L161; neither is shown speaking, and who 'Vishal' is here is unclear (Kaushal says 'that Excel that he made' at L103).

## Key points
**Bug reporting page**
- The bug page shows how many bugs USC reported, how many are being worked on and how many are fixed. [src: 2026-09-14-bug-review-bills-returns-pricing L14-16]
- Kaushal said Deborah raised 26 issues, each with the photos she attached. [src: 2026-09-14-bug-review-bills-returns-pricing L24]
- Preet said Agility plans to add comments on a bug so USC sees answers on the same page. [src: 2026-09-14-bug-review-bills-returns-pricing L18]
- Kaushal has fixed the issues but has not uploaded them to the production system, so Deborah cannot see the fixes today. [src: 2026-09-14-bug-review-bills-returns-pricing L175]

**Units and pricing**
- Deborah's bug typed 2.1 by mistake. USC always uses 2.21 lb per kg. [src: 2026-09-14-bug-review-bills-returns-pricing L46-48]
- Deborah said she is very happy with the pricing in general. [src: 2026-09-14-bug-review-bills-returns-pricing L38]
- Agility added price per kg, per pound, per liter and per gallon as new columns. [src: 2026-09-14-bug-review-bills-returns-pricing L135]
- Kaushal asked whether to fix 1 gallon at 4 liters or give an option. Deborah chose no option. [src: 2026-09-14-bug-review-bills-returns-pricing L143-146]

**Vendor bill totals**
- On a large AMCO bill the bottom totals section did not appear in the scan, yet the bill loaded with correct figures. [src: 2026-09-14-bug-review-bills-returns-pricing L54-56]
- Header totals come from AI extraction. When the bill has none, a fallback calculates them from the lines. [src: 2026-09-14-bug-review-bills-returns-pricing L67, L75]

**Vendor bill upload**
- For a bill on two pages, Kaushal advised taking separate photos and combining them into one PDF, and showed a JPG to PDF website on screen. [src: 2026-09-14-bug-review-bills-returns-pricing L81-83, L93]

**PriceSmart bills**
- PriceSmart bills (transcript reads 'price month') show only item codes, with no description and no packaging. [src: 2026-09-14-bug-review-bills-returns-pricing L150-152]
- On the PriceSmart website, entering the code gives the full item description. Deborah asked if Agility can connect to that. [src: 2026-09-14-bug-review-bills-returns-pricing L158]

**Catalogue and bills**
- The master catalogue now has a packaging column on the right, beside the case prices. [src: 2026-09-14-bug-review-bills-returns-pricing L121, L125]
- A vessel name had been read as a bill line. Users can now delete a wrong line item and the system skips obvious vessel names. [src: 2026-09-14-bug-review-bills-returns-pricing L129]
- On the watermelon bill, the vessel name line pushed every price one line down and the last item was missing. [src: 2026-09-14-bug-review-bills-returns-pricing L182, L189]

**Returns**
- USC received 7 cases of tomato sauce, not 8, on a bill. Plan: load 8, then make a return receipt for 1 case. [src: 2026-09-14-bug-review-bills-returns-pricing L195, L203]
- A USC made credit is called an internal credit note. When the supplier issues one, USC uses the supplier's number. [src: 2026-09-14-bug-review-bills-returns-pricing L208-210]

**Quotes and price list**
- Deborah does not want quotes to take the latest bill price for produce. She wants the monthly price list. [src: 2026-09-14-bug-review-bills-returns-pricing L215]
- USC will load a standard price list into the system every month, and it is a little higher than the actual price. [src: 2026-09-14-bug-review-bills-returns-pricing L222]

**Test coverage**
- Deborah is trying many bill types and named two types she is worried about (transcript reads 'priced' and 'Massey stores'). [src: 2026-09-14-bug-review-bills-returns-pricing L102]

## IDs
Created: decisions D-023 to D-027; requirements R-049 to R-055; questions Q-021 to Q-022; promises P-044 to P-047.
Changed: D-015 replaced by D-023; Q-019 ANSWERED.

## Data quality
Auto transcript with heavy garbling. 'Deborah and Jp' merges two people into one label. PriceSmart appears as 'price month' and 'price mod', and 'pantry' as 'Pansari'. Passages around L50, L102, L106-118 and L160-164 are unreadable, and the three pieces/size comment at L34-38 is unclear. Deborah's answer on ketchup at L217 reads 'No, no, no. Yeah, yeah, yeah' so it is left as a question. L144 reads '41 gallons' and is taken as 1 gallon. Gallon values (3.7, 4.2) are as transcribed. 'Dylan' in the price list lines is unexplained. No junk tail.
