# 2026-11-12 Ocean Victory order, stock check and vendor PO test

Type: test feedback. Raw: [raw/meetings/2026-11-12-ocean-victory-order-stock-po-test.md](../../raw/meetings/2026-11-12-ocean-victory-order-stock-po-test.md). Original: USC X Tidal (22).docx.

Summary:
1. Deborah (USC) and JP had been testing the Ocean Victory order. With Kaushal they applied a revised PO's quantities, checked stock before vendor POs, and looked at the seven vendor POs created.
2. Deborah asked for a PO total match check, prices beside stock options, a use-stock-only button, pack layouts in pounds beside cases on vendor POs, and a sub-category drop-down. Kaushal agreed to each.
3. Every test vendor bill upload failed, so the client invoice and profitability test moves to 2026-11-13 with a PriceSmart bill. A real quotation test comes next, and Kaushal said go-live follows if it goes well.

## Attendees
Spoke: Kaushal Bakrania (Agility, inferred: builds and explains the app, L153) and Deborah Abraham (USC, inferred: describes her manual quotation work, L67-71). Preet Dave (Agility, inferred from the attendee list and the brief) has only garbled fragments at L348-353. JP joins by Deborah's account (L17, L29) but has no speaker label. Lines that read like JP, for example L136-138, L317-319, L383-386 and L413-423, carry the Deborah label, so that label may include JP. Kalpesh is asked about (L496-499) but does not speak.

## Key points
**Confirmed order**
- The client's revised PO had different quantities from the quotation, so the order screen listed both and asked for Apply. [src: 2026-11-12-ocean-victory-order-stock-po-test L38]
- If the quantities match between RFQ and confirmed order, the order is made without asking a human. [src: 2026-11-12-ocean-victory-order-stock-po-test L44-46]
- Deborah checks a changed PO by multiplying the new quantities by the agreed unit prices and comparing the total with the PO total, instead of checking 150 to 200 lines one by one. [src: 2026-11-12-ocean-victory-order-stock-po-test L71-73]

**Stock check**
- Stock is checked before vendor POs are made. For now it checks only USC's own inventory. [src: 2026-11-12-ocean-victory-order-stock-po-test L161-163]
- Shrimp example: 4.5 kg in stock against a 5 kg order, so the app takes 4 from stock and buys 0.475 kg. The quantity taken from stock can be changed. [src: 2026-11-12-ocean-victory-order-stock-po-test L167-173]
- Deborah warned that stock colored cheddar costs more than the basic cheddar quoted, so staff could pick it by mistake without a price shown. [src: 2026-11-12-ocean-victory-order-stock-po-test L107-109]
- A coriander line on the order matched a sauerkraut item with coriander flavour. Deborah wants a coriander keyword and a fresh vegetables category to stop it. [src: 2026-11-12-ocean-victory-order-stock-po-test L133-137]
- A low-confidence match (48 percent) shows amber and takes nothing from stock unless the user types a quantity. [src: 2026-11-12-ocean-victory-order-stock-po-test L191-193]

**Vendor POs**
- Seven vendor POs were created from the test order and all seven were listed. [src: 2026-11-12-ocean-victory-order-stock-po-test L223]
- The PO line price is the catalogue cost price. The quoted price is that cost plus 30 percent markup. [src: 2026-11-12-ocean-victory-order-stock-po-test L217-219]
- For Bangamary the app offered three case options taken from the Excel Deborah supplied, and buying the largest case puts the remainder into stock. [src: 2026-11-12-ocean-victory-order-stock-po-test L231-233]
- Deborah would buy option 1 or 2, not option 3, because option 3 puts about 20 kg into stock. [src: 2026-11-12-ocean-victory-order-stock-po-test L288-290]
- Deborah tells the client she will not break a case and sends everything, since fish and meat cannot be cut to an exact quantity. [src: 2026-11-12-ocean-victory-order-stock-po-test L276-278]

**Pack memory**
- The app remembers which pack option was chosen for a vendor item, so the next similar line matches the same way. [src: 2026-11-12-ocean-victory-order-stock-po-test L343]
- The shrimp easy-peel line showed no pack options because the name is written differently in the Excel and in the master catalogue. [src: 2026-11-12-ocean-victory-order-stock-po-test L325]

**Vendor PO editing**
- For a new item Deborah will type the pack into the PO line description at purchase time. POs remember by vendor name and item description. [src: 2026-11-12-ocean-victory-order-stock-po-test L446-449]

**Client invoice**
- The client invoice shows a status and a progress bar. Profitability uses real vendor bill costs and covers only the lines billed so far. [src: 2026-11-12-ocean-victory-order-stock-po-test L511-519]

**Vendor bills**
- Uploading several test vendor bills at once failed for every file. Kaushal suspects the AI extraction and will check. [src: 2026-11-12-ocean-victory-order-stock-po-test L543-547]

**PriceSmart**
- A PriceSmart bill is wanted for the next day's test. The PriceSmart item codes are already in the master catalogue. [src: 2026-11-12-ocean-victory-order-stock-po-test L561-565]

**Next steps**
- Kaushal wants a real quotation tested next and said go-live can follow if it goes well. Deborah agreed. [src: 2026-11-12-ocean-victory-order-stock-po-test L482-483]

## IDs
Created: decisions D-103 to D-105; requirements R-226 to R-234; questions Q-069; promises P-181 to P-192.
Changed: none.

## Data quality
Auto transcript, partly garbled. Several names are mangled (Unichand email, Trinasi, Bangor Mary, Shadow Benny, USA inventory for USC) and are kept as transcribed. Read-out prices (66, 118, 55, 6055) are garbled, so none are recorded as facts. JP has no speaker label, and his lines appear under Deborah. Preet's fragments at L348-353 are garbled side talk. The opening greetings and holiday small talk are noise and left out. The header gives no duration and the timestamps run from 00:03:32 to 01:21:58.
