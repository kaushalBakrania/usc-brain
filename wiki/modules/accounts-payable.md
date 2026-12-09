# accounts-payable

## Current state
- Accounts payable lists only invoices; credit notes are not shown yet. [src: 2026-09-30-price-list-credit-notes-rfq-walkthrough L600]
- All uploaded vendor invoices show as unpaid because upload did not ask for paid status earlier. [src: 2026-09-30-price-list-credit-notes-rfq-walkthrough L606]
- In a payment run, a ticked invoice is paid now; unticked invoices are left out. [src: 2026-09-30-price-list-credit-notes-rfq-walkthrough L634]
- Accounts payable has due filters: overdue, due in seven days and due in 30 days. [src: 2026-09-30-price-list-credit-notes-rfq-walkthrough L687]

## Requirements
- R-104 When paying a vendor invoice with a return, USC must be able to use its own debit note figure once against the original invoice if the vendor credit note has not arrived, and use the vendor credit note if it has. (first raised 2026-09-30, last 2026-09-30, 1 meeting) [src: 2026-09-30-price-list-credit-notes-rfq-walkthrough L535-542]
- R-105 Accounts payable must show a credit note against the invoice it relates to, because Deborah does not pay an invoice until the credit note lines through. (first raised 2026-09-30, last 2026-09-30, 1 meeting) [src: 2026-09-30-price-list-credit-notes-rfq-walkthrough L685]
- R-106 Credit notes must be in accounts payable so USC can subtract them from the original vendor invoice. (first raised 2026-09-30, last 2026-09-30, 1 meeting) [src: 2026-09-30-price-list-credit-notes-rfq-walkthrough L584]

## Open
- Q-035 When the vendor's credit note arrives as well as USC's own debit note, are the two merged or attached together? (status in open.md)
- P-091 Link credit notes into accounts payable, do internal testing, then give it to USC. (status in open.md)

## History
- 2026-09-30 R-104 raised: When paying a vendor invoice with a return, USC must be able to use its own debit note figure once against th... R-105 raised: Accounts payable must show a credit note against the invoice it relates to, because Deborah does not pay an i... R-106 raised: Credit notes must be in accounts payable so USC can subtract them from the original vendor invoice. Q-035 opened: When the vendor's credit note arrives as well as USC's own debit note, are the two merged or attached togethe...

## Related
