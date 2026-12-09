# 2026-09-17 Vendor invoice fixes, pack sizes and PriceSmart

Type: test feedback. Raw: [raw/meetings/2026-09-17-vendor-invoice-fixes-pricesmart-codes.md](../../raw/meetings/2026-09-17-vendor-invoice-fixes-pricesmart-codes.md). Original: USC X Tidal (3).docx.

Summary:
1. Deborah and JP went through problems found while uploading vendor invoices: edits not reaching the master file, wrong units per case giving wrong pack prices, and roll and cup items.
2. Kaushal said the fixes are built and go to production on Friday 2026-09-18, and that item memory will also store the latest price per unit and per pack and warn on large differences.
3. On PriceSmart the group agreed to rely on vendor invoice prices and map PriceSmart item codes; Preet still plans an API flow, and USC will test the new build over the weekend.

## Attendees
Spoke: Kaushal Bakrania (Agility, inferred from presenting builds and fixes, L62-64); Preet Dave (Agility, inferred from the PriceSmart API work, L220, L250); the single label 'Deborah and Jp' (USC, inferred from talk of her staff and master file, L69; mostly Deborah, and Kaushal addresses JP at L241, Deborah addresses J.P. at L173, so the two cannot be told apart); Matthew Abraham (USC, inferred from the surname and Deborah saying he tried to join, L107; spoke only at L215-218 and L275). Ayushi Soni and Vishal Mishra (Agility, inferred from the pre-call chat, L30-55) made no substantive remarks.

## Key points
**Fixes already built**
- Kaushal says most of the questions Deborah reported that morning are already resolved by Agility but not yet in production. [src: 2026-09-17-vendor-invoice-fixes-pricesmart-codes L58-64]

**Invoice edits and master file**
- Deborah fixed a wrong name or invoice number in the invoice uploader and the change did not show in the master file. [src: 2026-09-17-vendor-invoice-fixes-pricesmart-codes L65-67]
- Deborah wants staff to correct non-price details such as name, invoice number and item description from the invoice update screen, and to keep staff out of the master file. [src: 2026-09-17-vendor-invoice-fixes-pricesmart-codes L69-73]
- Kaushal says the feature is built: fields that do not change prices can be edited after confirm and sync, and it reaches production with the Friday build. [src: 2026-09-17-vendor-invoice-fixes-pricesmart-codes L74-78]
- A 7 ounce yogurt item vanished because after confirm and sync the invoice and the master file disagreed, and conflicting items were hidden from the master catalog. Kaushal says it is fixed. [src: 2026-09-17-vendor-invoice-fixes-pricesmart-codes L81-88]
- Deborah also lost an item from the master file and thinks an earlier-dated invoice was entered after a more recent one. Kaushal groups it with the same conflict issue and says it is fixed. [src: 2026-09-17-vendor-invoice-fixes-pricesmart-codes L200-204]

**Pack size errors and item memory**
- On the Puli cream cheese bill the system took 12 per case instead of 36, bill totals still matched, and the master file showed a price that looked far too high. [src: 2026-09-17-vendor-invoice-fixes-pricesmart-codes L91-95]
- Deborah asked for a pack price column in the vendor screen so staff can see when a pack price is wrong. [src: 2026-09-17-vendor-invoice-fixes-pricesmart-codes L97-101]
- Kaushal declines the extra column as too much on screen and says item memory already remembers units per case, so the next cream cheese bill will use 36. [src: 2026-09-17-vendor-invoice-fixes-pricesmart-codes L104]
- Kaushal says item memory will store the latest price per unit size and per pack and compare at each sync. He gives two thresholds: more than 10x (L118) and more than 20 to 30 percent, double or triple (L128). [src: 2026-09-17-vendor-invoice-fixes-pricesmart-codes L116-118, L126-128]
- Deborah says total units is what goes to stock, so it must be double checked even when bill totals match. [src: 2026-09-17-vendor-invoice-fixes-pricesmart-codes L111-113, L123]

**Roll and cup units**
- A wrap item bought in rolls was left as a case. Kaushal says the pack unit should also be roll, one case equals one roll, and staff should double check units per case and unit size. [src: 2026-09-17-vendor-invoice-fixes-pricesmart-codes L139-140, L146-152]
- For plain ripple cups the system priced one cup as a pack. Deborah believes a case of 500 is 20 packs of 25, and Kaushal says to save it as one case equals 20 and one pack has 25. [src: 2026-09-17-vendor-invoice-fixes-pricesmart-codes L157, L173, L186]
- Deborah says per kg and per pound prices do not apply to cups and the ounce size only says which cup size it is. Kaushal says the system still shows them but they are not used. [src: 2026-09-17-vendor-invoice-fixes-pricesmart-codes L177-182]
- Kaushal says RFQs will ask for cases or packs and be priced per case. Deborah says ships can also ask for pieces and sometimes KG. [src: 2026-09-17-vendor-invoice-fixes-pricesmart-codes L194-195]

**PriceSmart**
- Deborah asks whether Agility can do something with PriceSmart; the Excel file with PriceSmart codes is worked on Friday and USC will check over the weekend. [src: 2026-09-17-vendor-invoice-fixes-pricesmart-codes L207-212]
- Preet asked whether to fetch prices only for the Excel products. Deborah says there are more products and those will be entered manually. Matthew suggests getting prices from the sites and Kaushal says Agility has it already. [src: 2026-09-17-vendor-invoice-fixes-pricesmart-codes L213-219]
- Deborah prefers PriceSmart prices to come from uploaded bills into the master catalog, because PriceSmart carries many items USC does not buy there and USC pays cash or card there. [src: 2026-09-17-vendor-invoice-fixes-pricesmart-codes L231-233]
- Kaushal asks whether to fetch PriceSmart prices on every RFQ or rely on vendor invoice prices. Deborah chooses vendor invoices and Kaushal confirms, mapping only the PriceSmart item code and description. [src: 2026-09-17-vendor-invoice-fixes-pricesmart-codes L241-248]
- Preet says he will make an API flow that fetches prices for certain items from PriceSmart into the catalog. This sits uneasily with the decision just made at L247. [src: 2026-09-17-vendor-invoice-fixes-pricesmart-codes L250]

**Next build and bug reporting**
- Kaushal confirms the discussed bugs are covered by tomorrow's push, will tell USC once it is live, and says comments will be visible on the bug reports. [src: 2026-09-17-vendor-invoice-fixes-pricesmart-codes L256-260]
- Deborah wants to attach a later finding to an existing bug report instead of opening a new one. Kaushal's reply is garbled. [src: 2026-09-17-vendor-invoice-fixes-pricesmart-codes L263-267]

## IDs
Created: decisions D-031 to D-035; requirements R-063 to R-069; questions Q-026 to Q-027; promises P-054 to P-058.
Changed: R-060 raised again.

## Data quality
Auto transcript, 34m36s. L10-57 is mostly garbled pre-call chat and audio trouble; the real discussion starts about L58. Several words are garbled: bug appears as box, book or Xbox; roll as rule or role; PriceSmart as price mark, price mod or Price Math. L97 says 26 pieces where L95 says 36; left as heard. Kaushal's two price-difference thresholds differ (L118 vs L128). Preet's API flow (L250) conflicts with the decision at L247. Kaushal's answer on linking bugs (L266) is unclear. The speaker label 'Deborah and Jp' merges two people. Transcript ends with the stop-transcription line at L275.
