# 2026-09-04 Case counts, order linking, ShipServ account

Type: test feedback. Raw: [raw/meetings/2026-09-04-case-counts-po-linking-shipserv.md](../../raw/meetings/2026-09-04-case-counts-po-linking-shipserv.md). Original: Tidal X USC (4).docx.

Summary:
1. Deborah went through her test findings on the vendor invoice flow: a case-count note for meat items, linking vendor invoices to client orders and vessels, a blurred validation pop-up, master catalog search and category gaps.
2. Kaushal agreed to add a manual notes field for case counts, a vessel dropdown on vendor invoices, cleaner list columns (client, vessel, category, confirm order number, no email) and invoice number search in the master catalog. Category source, price per case and French fries entries stay open.
3. JP learned the ShipServ account was probably downgraded to Trade Basic over unpaid bills and will pay them so Agility can use the order management API instead of the Playwright script.

## Attendees
Speakers: Kaushal Bakrania (Agility, inferred from running the demo and speaking as builder, L159, L544), Deborah (USC, inferred from describing supplier bills, client POs and her staff, L158-176), matthew abraham (USC, inferred from surname and hint; spoke only L12, L51, L536 and left at L536), Jp (USC, inferred; joined on request at L485 and owns the ShipServ account, L495), Ayushi Soni (Agility per hint; only says goodbye, L550).

## Key points
**Bug reporter**
- Deborah reports that the bug reporter screenshot captures the outer list page, not the vendor invoice she has open. [src: 2026-09-04-case-counts-po-linking-shipserv L32-35]

**Case counts on meat items**
- Deborah wants the number of boxes for meat items kept in the inventory file, not the master file, so it can flow to the client invoice and packing list. [src: 2026-09-04-case-counts-po-linking-shipserv L61-63]
- Meat cases differ in weight, so the box count tells staff how many boxes to load for a weight billed. [src: 2026-09-04-case-counts-po-linking-shipserv L65-67]
- Kaushal says a case-count column was added earlier but the AI got confused because the field is empty on most invoices. [src: 2026-09-04-case-counts-po-linking-shipserv L119-121]
- Lawrence changed his bill layout once, putting cases on the left and weights to the right; Deborah will ask him to go back to his normal layout. [src: 2026-09-04-case-counts-po-linking-shipserv L102, L154]
- Deborah asked Lawrence to print in block letters instead of cursive, because bad reads force her to correct descriptions by hand. [src: 2026-09-04-case-counts-po-linking-shipserv L146-148]

**Linking vendor invoices to client orders**
- Deborah asked how to record which client invoice a vendor bill was bought for; Kaushal says a link to the confirmed order is already being built. [src: 2026-09-04-case-counts-po-linking-shipserv L158-159]
- Deborah prefers choosing by vessel name rather than client name, since one client has many vessels. [src: 2026-09-04-case-counts-po-linking-shipserv L170]
- A client can send several POs for one ship, for example food, cabin and safety stores, and each PO needs its own invoice. [src: 2026-09-04-case-counts-po-linking-shipserv L172]
- The client PO number must be stated on the client invoice so the client can validate it. [src: 2026-09-04-case-counts-po-linking-shipserv L196]
- Clients split POs so costs can be charged separately to owner, charterer or captain. [src: 2026-09-04-case-counts-po-linking-shipserv L218]

**List screens**
- Kaushal proposes the quote, confirmed order and vendor PO lists show client, vessel, category, confirm order number, date, totals and status, and drop the email column. [src: 2026-09-04-case-counts-po-linking-shipserv L255]

**Validation pop-up**
- When a vendor invoice fails validation a centered pop-up lists problems but blurs the items behind it, so Deborah closes it, finds the item, and reopens it for each message. [src: 2026-09-04-case-counts-po-linking-shipserv L288-290]

**Copy and paste**
- Kaushal showed that Ctrl+C and Ctrl+V copy a value into many cells; Deborah had changed 141 items by hand on her last invoice. [src: 2026-09-04-case-counts-po-linking-shipserv L317, L330]

**Master catalog**
- Deborah wants to see just the items she entered from one vendor invoice; Kaushal says searching by invoice number is not allowed today and he will add it. [src: 2026-09-04-case-counts-po-linking-shipserv L362-365]

**Units and prices**
- Deborah normally converts pounds to kg at 2.2; Kaushal says the app uses a universal converter and agrees to use 2.2. [src: 2026-09-04-case-counts-po-linking-shipserv L368-369, L383]
- Deborah saw a case price showing the pound price on a French fries line; Kaushal will look into it. [src: 2026-09-04-case-counts-po-linking-shipserv L410, L413]
- Deborah uploaded two French fries bills but the master file showed one entry; Kaushal says the same item from the same supplier updates the price instead of duplicating. [src: 2026-09-04-case-counts-po-linking-shipserv L475]

**Categories**
- All category fields in the master catalog are empty because vendor invoices and pantry data carry none; Deborah will send a sample price list showing her categories. [src: 2026-09-04-case-counts-po-linking-shipserv L445-448]

**ShipServ account**
- JP thinks ShipServ downgraded the account to Trade Basic over unpaid bills and says he will pay them to get Trade Business back. [src: 2026-09-04-case-counts-po-linking-shipserv L513-515]
- Agility wants to replace the Playwright script with the ShipServ API, which needs a business or enterprise account. [src: 2026-09-04-case-counts-po-linking-shipserv L498]

**Close**
- Kaushal will look into the last items, update the sheet, push all changes and meet again next week. [src: 2026-09-04-case-counts-po-linking-shipserv L540-546]

## IDs
Created: decisions D-012 to D-015; requirements R-028 to R-039; questions Q-013 to Q-015; promises P-020 to P-031.
Changed: D-008 replaced by D-012; R-025 raised again.

## Data quality
Auto transcript with heavy garbling. Likely mis-hearings: meets for meats, pongs for pounds, PG for KG, court for quote, code generator for quote generator, Ship show and SIP show for ShipServ, Hat code for Hatco. Stray names such as Ansh. Thakkar, Vishal Thakkar and Sandeep appear inside lines and are not speakers. The pounds to kg figure is heard as 2.2, 2.20 and 2.21, and the decimals discussion (L372-397) is unclear. Sheet item numbers (L430, L477) refer to Deborah's Google Sheet, not visible here. Master catalog size is heard as 5000 at L347 and 4,400 at L437. L401 says the data is on QA1, different from what Deborah saw. Duration 1h 10m, time zone not stated. Meeting type in header is TO-BE-SET.
