# 2026-09-08 USC and Tidal master catalog test feedback

Type: test feedback. Raw: [raw/meetings/2026-09-08-master-catalog-vegetables-pack-conversions.md](../../raw/meetings/2026-09-08-master-catalog-vegetables-pack-conversions.md). Original: USC X Tidal.docx.

Summary:
1. Deborah tested the pushed update. Per case, per dozen and per piece prices and the kg/LB maths looked right. A unit changed on a vendor invoice (box to pound) did not reach the master catalog, and Kaushal said it needs investigating.
2. Agreed rules: vegetable supplier goods skip inventory and go straight to a ship, with no Confirm and sync button for that supplier. Pack conversions stay as the vendor supplied them, and different pack sizes or different vendors become separate items.
3. Also discussed: freeze the item name column, record payment method at vendor invoice upload, no way yet to record supplier credit notes. Deborah tests for about a week while Agility builds confirm order, vendor purchase order and client invoices. Next call the next day.

## Attendees
Kaushal Bakrania (Agility) leads. The label 'Deborah and Jp' is one shared account for the USC side, so statements cannot be split between Deborah and JP; JP is addressed at L300. Matthew Abraham greets (L31) and signs off (L316, L319) only, and is placed on the USC side by surname (inferred).

## Key points
**Release and bug reporting**
- Agility pushed an update the morning of the call; Deborah first saw the old behaviour and then the updated one. [src: 2026-09-08-master-catalog-vegetables-pack-conversions L14, L98]
- Deborah tried to report bugs but only two showed in the reported section; Kaushal pointed her to 'see all reported bugs' to check status. [src: 2026-09-08-master-catalog-vegetables-pack-conversions L22-24, L43]
- Deborah said the bug report screenshot cut off the right-hand side of the wide master catalog table, so she could not show the columns she meant. [src: 2026-09-08-master-catalog-vegetables-pack-conversions L25-27]
- A push takes about 5 to 6 minutes during which the server is down; Kaushal thought Deborah's edits clashed with the push. [src: 2026-09-08-master-catalog-vegetables-pack-conversions L83, L105]

**Master catalog**
- Deborah wants the item name to stay visible on the left when she scrolls right through the master catalog columns. [src: 2026-09-08-master-catalog-vegetables-pack-conversions L58-63]
- Deborah changed three items from box to pound on a vendor invoice and the master catalog still showed box. She expects every unit entered on the invoice to carry across automatically. [src: 2026-09-08-master-catalog-vegetables-pack-conversions L70, L94, L304]
- Kaushal said the box feature was implemented and the transfer worked before; he is unsure whether the new change or timing broke it and said it needs investigating. [src: 2026-09-08-master-catalog-vegetables-pack-conversions L101, L305]
- Deborah wants to see how previous cost works and needs to upload more items first. [src: 2026-09-08-master-catalog-vegetables-pack-conversions L202-205]

**Prices and conversions**
- Deborah checked the per kg, per LB and per pack maths after the update and said it is correct (for example 170 divided by 4 is 37.50). [src: 2026-09-08-master-catalog-vegetables-pack-conversions L82, L96]
- Deborah noticed a few cents difference between two prices that should match (transcribed as 2750 against 2755, and 26 against 26.06); Kaushal agreed they should match and did not explain the gap. [src: 2026-09-08-master-catalog-vegetables-pack-conversions L84-87]
- The item edit page shows per case, per dozen and per piece prices at the bottom, derived from the conversion Deborah entered (eggs: 1 case = 30 dozens). [src: 2026-09-08-master-catalog-vegetables-pack-conversions L108-117]
- RFQs will use only those derived prices; an egg RFQ line in any other unit of measure cannot be priced. [src: 2026-09-08-master-catalog-vegetables-pack-conversions L118-121]

**Vegetables and returns**
- Deborah does not stock vegetables: she buys only what the ship orders because they spoil within a week or two. Meat is different because it can be stored. [src: 2026-09-08-master-catalog-vegetables-pack-conversions L142-148]
- Agreed: everything from the vegetable supplier (transcribed as Dylan Martinez, DM vegetables) skips inventory and goes straight to a ship. [src: 2026-09-08-master-catalog-vegetables-pack-conversions L154-160]
- For returns, Deborah either waits for the supplier credit note or corrects the vendor invoice herself and pays the changed total. The app has no feature to record credit notes received from suppliers. [src: 2026-09-08-master-catalog-vegetables-pack-conversions L166-171]

**Vendor invoice payment**
- Vendor invoices are paid in different ways (charge account, credit card, cash, check, debit). Kaushal said payment status lives under Accounts and proposed asking 'paid or not' at upload; Deborah agreed. [src: 2026-09-08-master-catalog-vegetables-pack-conversions L182-192]

**Pack conversions**
- Kaushal warned that editing a conversion in the master catalog after stock is synced changes stock (1 case of 30 became 3 cases at 10 per case), so stock no longer matches the vendor invoice. [src: 2026-09-08-master-catalog-vegetables-pack-conversions L233-239]
- Eggs: USC's normal standard is 30 dozens per case, but when eggs are scarce a second supplier sells 24 dozens per case. These are treated as separate items. [src: 2026-09-08-master-catalog-vegetables-pack-conversions L256-263]

**Plan**
- Agility is building confirm order, vendor purchase order and client invoices while Deborah tests; Kaushal expects about one week of testing. [src: 2026-09-08-master-catalog-vegetables-pack-conversions L293]
- Next call set for the following day (2026-09-09); Kaushal asked USC to test RFQs and vendor invoices as much as possible. [src: 2026-09-08-master-catalog-vegetables-pack-conversions L315-318]

## IDs
Created: decisions D-019 to D-022; requirements R-044 to R-048; questions Q-017 to Q-020; promises P-037 to P-043.
Changed: none.

## Data quality
Auto transcript with heavy garbling. 'Deborah and Jp' is one shared label for two people, so individual statements cannot be split. Words are garbled (pongs, pump, path unit and part unit for pound or pack unit; 'mass catalog'; 'convergence' for conversion) and numbers are unreliable (2750, 2755, 26975, 26988, 'These 33 modules', 'four modules' against three named). Kaushal's explanation at L85 is unreadable. Stray words (Cortana, Rishi) at L28, L47, L301 are audio noise. L207-224 is screen share trouble. Header duration is 42m 54s but speech ends near 00:40:02. Header meeting type is TO-BE-SET.
