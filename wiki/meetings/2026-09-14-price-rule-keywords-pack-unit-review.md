# 2026-09-14 Price rules, keywords and pack unit review

Type: test feedback and working session. Raw: [raw/meetings/2026-09-14-price-rule-keywords-pack-unit-review.md](../../raw/meetings/2026-09-14-price-rule-keywords-pack-unit-review.md). Original: USC X Tidal (1).docx.

Summary:
1. Deborah (USC) and the Agility team went through which supplier price a quote should use, a keyword idea for grouping brands, and how pack unit and unit size are stored on vendor invoices and in item memory.
2. Agreed: DNM vegetables and keyword-grouped brands use the last updated price, and the vendor name will come from the Vendor list. The rule for the same item across several suppliers is still open while Preet tries other approaches.
3. Next day: Kaushal fixes the bugs Deborah listed, checks the duplicate invoice number case and reviews them with her. The PriceSmart bill is to be tested on Agility's side.

## Attendees
Speakers: 'Deborah and Jp' (one combined label, USC side inferred; Deborah says 'You think so, J.P.?' at L32 so JP may be present but is not separately transcribed), Kaushal Bakrania (Agility, inferred from L19, L123), Preet Dave (Agility, inferred from L34, L48), Ayushi Soni (Agility, inferred; only says 'Bye' at L238-239). Matthew is mentioned at L54 but does not speak. Kaushal is addressed by garbled names (Ankit, Seth, Anil, Vishal, Kanishk) in the USC lines.

## Key points
**Price selection**
- Deborah says that when a supplier price moves up (apples 400 then 600) she uses the higher recent price and does not want to take a loss. [src: 2026-09-14-price-rule-keywords-pack-unit-review L10-12]
- DNM sends a monthly price list that USC uploads into the master catalog. Kaushal says quotes for DNM vegetables use the last updated price, not the cheaper one. [src: 2026-09-14-price-rule-keywords-pack-unit-review L14-15]
- For other items with several suppliers the app currently picks the lowest price. [src: 2026-09-14-price-rule-keywords-pack-unit-review L17]
- Deborah says the latest price is the more correct one, and a May price versus a September price is too far apart to compare. [src: 2026-09-14-price-rule-keywords-pack-unit-review L32, L37]
- Kaushal warns that always using the latest price would make the supplier options pointless, because the last supplier used always holds the newest price. [src: 2026-09-14-price-rule-keywords-pack-unit-review L44-46]
- Deborah says the cheapest supplier can be out of stock, so staff switch to the next supplier. A latest price suggests that supplier had stock. [src: 2026-09-14-price-rule-keywords-pack-unit-review L74, L78]

**Keywords**
- Deborah proposes a generic keyword such as instant noodles so that fun men, ramen and other brands of the same product show up together. [src: 2026-09-14-price-rule-keywords-pack-unit-review L57, L59-61]
- Kaushal asks which price to use among brands under one keyword. Preet and Deborah say the last updated, and Kaushal confirms the app will use it. [src: 2026-09-14-price-rule-keywords-pack-unit-review L64-71]

**Master catalog columns**
- A case packaging column and a separate per-liter price column beside per-kg are being added to the master catalog view. [src: 2026-09-14-price-rule-keywords-pack-unit-review L79, L82, L103]

**Vendor invoice corrections**
- A wrong invoice number was extracted and the invoice was already sent to inventory. The fix is to go back, change it and press save, and the master catalog gets the corrected number. [src: 2026-09-14-price-rule-keywords-pack-unit-review L89-95]
- The invoice showed the vendor as Deal Foods instead of the correct registered seafood vendor. Kaushal calls it a bug. [src: 2026-09-14-price-rule-keywords-pack-unit-review L117-125]
- Deborah saw an invoice number the system said already existed, although the invoice dates differed. Kaushal had not checked it yet. [src: 2026-09-14-price-rule-keywords-pack-unit-review L130-137]

**Pack size and item memory**
- Deborah checks uploaded invoices against the master file. Prices calculate correctly when the case pack size is stated, for example 12 by 15 ounce. [src: 2026-09-14-price-rule-keywords-pack-unit-review L148]
- Albrosco invoice lines give CS counts with no unit size, so Deborah types the sizes in. Kaushal shows item memory, which saves the pack unit and unit size so it is applied automatically next time. [src: 2026-09-14-price-rule-keywords-pack-unit-review L178, L197, L205]
- Pack unit must be 'case' (not CS 10 or CS10PK) or the app cannot convert prices. Kaushal asked Deborah to tell her staff, and she acknowledged. [src: 2026-09-14-price-rule-keywords-pack-unit-review L169-175, L209, L218]
- Once an invoice is already in inventory, a pack unit change on that invoice does not reach the master catalog. [src: 2026-09-14-price-rule-keywords-pack-unit-review L175]
- Deborah wants only people with permission to edit the master file, and wants an alert telling her to check its packing when an invoice lacks case packaging. [src: 2026-09-14-price-rule-keywords-pack-unit-review L212-214]

**Next steps**
- Deborah asks Agility to try the PriceSmart bill on their side tomorrow, and will upload a bill herself to show it at the next meeting. [src: 2026-09-14-price-rule-keywords-pack-unit-review L222-223]
- Preet says the team is focusing on four modules (names garbled in the transcript) and may finish them next week before moving to other modules. [src: 2026-09-14-price-rule-keywords-pack-unit-review L229]
- Deborah says PriceSmart is her worst invoice and she still has more vendors to enter. [src: 2026-09-14-price-rule-keywords-pack-unit-review L231, L235]

## IDs
Created: decisions D-028 to D-030; requirements R-056 to R-062; questions Q-023 to Q-025; promises P-048 to P-053.
Changed: R-053 raised again.

## Data quality
Auto-generated transcript, 29m12s, ends with a clean stop at L239. Deborah and JP share one label. Kaushal is addressed by several garbled names in USC lines. Garbled: L106-108 (liquid and solid, imperial system), L128-130, L224, L237; the four module names at L229 and 'Java sent you' at L222 are unclear. The two price rule discussions (L42-50 same item across suppliers, L64-71 brands under one keyword) overlap, so the decision is limited to DNM vegetables and keyword-grouped brands. L189 'T' is probably a garbled unit.
