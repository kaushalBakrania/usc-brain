# client-invoice

## Current state
- Client invoice numbers run U0001, U002 and up ("U for United"). [src: 2026-08-03-vendor-invoice-price-list-demo L130]
- On 2026-08-03 a client invoice did not ask where its lines come from (D-003 changes that). [src: 2026-08-03-vendor-invoice-price-list-demo L115]
- USC's worksheet marks each line with a short supplier code (MD for Massey Distribution, MT for Massey Trading). [src: 2026-08-03-vendor-invoice-price-list-demo L122]
- D-003 2026-08-03 A client invoice asks, per line, whether the item comes from stock or a purchase. [src: 2026-08-03-vendor-invoice-price-list-demo L115-118]
- Splitting into kg works only when both units per case and unit size are present. [src: 2026-08-20-vendor-bill-units-per-case-review L271]
- The box count in the item text prints on the packing list and shows with the line. [src: 2026-08-31-vendor-invoice-units-meat-boxes L413-415]
- The client invoice uses USC's invoice number and the client PO number. [src: 2026-09-04-case-counts-po-linking-shipserv L197]
- Meat is billed by weight while staff are told how many boxes to load. [src: 2026-09-04-case-counts-po-linking-shipserv L88]
- Clients track costs per vessel and keep owner costs separate from charterer costs. [src: 2026-09-04-case-counts-po-linking-shipserv L216]
- Most big clients are on charge account, but some clients pay cash or check. [src: 2026-09-08-master-catalog-vegetables-pack-conversions L196]
- Client invoice is still being built by Agility. [src: 2026-09-30-price-list-credit-notes-rfq-walkthrough L213]
- The vendor columns (Vendor 1, 2, 3) come from the POs made, so more vendors appear if the POs have more. [src: 2026-10-12-test-quote-po-client-invoice-review L485]
- The client invoice has a switch between TT dollars and USD. [src: 2026-10-12-test-quote-po-client-invoice-review L491]
- The client invoice is created automatically only after the order, the POs and the packaging are confirmed. [src: 2026-10-12-test-quote-po-client-invoice-review L531]
- A vendor cost increase after the quote does not change the selling price, which is already quoted. [src: 2026-10-12-test-quote-po-client-invoice-review L537]

## Requirements
- R-002 The client invoice worksheet shows, per line, whether it came from stock or which vendor (short supplier code), so USC can trace quality problems back to a supplier. (first raised 2026-08-03, last 2026-08-03, 1 meeting) [src: 2026-08-03-vendor-invoice-price-list-demo L120-124]
- R-013 Clients are billed in kg: pull part of a stock line (70 kg of 100 kg) into the client invoice and keep the balance in stock. (first raised 2026-08-20, last 2026-08-20, 1 meeting) [src: 2026-08-20-vendor-bill-units-per-case-review L274]
- R-017 Description notes such as 24 boxes should carry through to the client invoice to help packers and the vessel. (first raised 2026-08-20, last 2026-08-20, 1 meeting) [src: 2026-08-20-vendor-bill-units-per-case-review L567-569]
- R-025 The box count per line must reach the client invoice and packing list so stock staff can pull the boxes for each ship. (first raised 2026-08-31, last 2026-09-07, 3 meetings) [src: 2026-08-31-vendor-invoice-units-meat-boxes L416; 2026-09-04-case-counts-po-linking-shipserv L136; 2026-09-07-master-catalogue-case-pricing-review L160]
- R-029 The client PO number must appear on the client invoice. (first raised 2026-09-04, last 2026-09-04, 1 meeting) [src: 2026-09-04-case-counts-po-linking-shipserv L196]
- R-030 Several client POs for the same vessel, client and delivery date each need their own separate invoice. (first raised 2026-09-04, last 2026-09-04, 1 meeting) [src: 2026-09-04-case-counts-po-linking-shipserv L184]
- R-033 Additional items after an invoice is shipped should be billable as a separate invoice under the same PO. (first raised 2026-09-04, last 2026-09-04, 1 meeting) [src: 2026-09-04-case-counts-po-linking-shipserv L206]
- R-081 JP wants the USC logo on the generated documents (inferred: quotations and client invoices). (first raised 2026-09-22, last 2026-09-22, 1 meeting) [src: 2026-09-22-quotation-picker-catalog-approval-returns L382]
- R-107 Client credit notes must flow to accounts receivable. (first raised 2026-09-30, last 2026-09-30, 1 meeting) [src: 2026-09-30-price-list-credit-notes-rfq-walkthrough L579-580]
- R-123 Show the TT dollar cost price per unit, and let the user enter a TT dollar price that converts to USD and recalculates the markup when a substitute is bought. (first raised 2026-10-12, last 2026-10-12, 1 meeting) [src: 2026-10-12-test-quote-po-client-invoice-review L504-508]
- R-124 Show on each client invoice line which size or pack the cost price refers to. (first raised 2026-10-12, last 2026-10-12, 1 meeting) [src: 2026-10-12-test-quote-po-client-invoice-review L470-474]
- R-125 Allow changing unit of measure, unit size, cost and selling price on a line when a substitute item is bought. (first raised 2026-10-12, last 2026-10-12, 1 meeting) [src: 2026-10-12-test-quote-po-client-invoice-review L514-520]
- R-126 The client invoice should use the actual cost from the vendor invoices uploaded for that purchase, not the master catalog cost, so the final profit margin per vessel and delivery is correct. (first raised 2026-10-12, last 2026-10-12, 1 meeting) [src: 2026-10-12-test-quote-po-client-invoice-review L614, L617, L622]
- R-127 Undo and redo for changes on the right-hand side of the client invoice. (first raised 2026-10-12, last 2026-10-12, 1 meeting) [src: 2026-10-12-test-quote-po-client-invoice-review L560]

## Open
- Q-002 OPEN How vendor invoice assignment shows in client invoice quantities. See [open.md](../open.md).
- P-002 OPEN Build the stock-or-purchase prompt (D-003). P-003 OPEN Ayushi to explain tomorrow.
- Q-006 Can the client invoice change a line stored by case into kg? Kaushal was not sure, then said as he understands it charging per kg works when units per case and unit size exist. (status in open.md)
- P-011 Check whether the client invoice can change a case line into kg. (status in open.md)
- P-067 Show Agility USC's standard client invoice with items so the format can be built. (status in open.md)
- P-092 Finish client invoices first, then build the accounts for client invoices. (status in open.md)
- Q-044 Does the client invoice cost price come from the master catalog or from the vendor invoices Deborah uploads? Kaushal did not answer directly. (status in open.md)
- P-107 Show the actual cost and the actual margin per vessel on the client invoice. (status in open.md)
- P-108 Add undo and redo to the client invoice. (status in open.md)

## History
- 2026-10-12 R-123 raised: Show the TT dollar cost price per unit, and let the user enter a TT dollar price that converts to USD and rec... R-124 raised: Show on each client invoice line which size or pack the cost price refers to. R-125 raised: Allow changing unit of measure, unit size, cost and selling price on a line when a substitute item is bought. R-126 raised: The client invoice should use the actual cost from the vendor invoices uploaded for that purchase, not the ma... R-127 raised: Undo and redo for changes on the right-hand side of the client invoice. Q-044 opened: Does the client invoice cost price come from the master catalog or from the vendor invoices Deborah uploads? ...
- 2026-09-30 R-107 raised: Client credit notes must flow to accounts receivable.
- 2026-09-22 R-081 raised: JP wants the USC logo on the generated documents (inferred: quotations and client invoices).
- 2026-09-04 R-029 raised: The client PO number must appear on the client invoice. R-030 raised: Several client POs for the same vessel, client and delivery date each need their own separate invoice. R-033 raised: Additional items after an invoice is shipped should be billable as a separate invoice under the same PO.
- 2026-08-31 R-025 raised: The box count per line must reach the client invoice and packing list so stock staff can pull the boxes for e...
- 2026-08-20 R-013 raised: Clients are billed in kg: pull part of a stock line (70 kg of 100 kg) into the client invoice and keep the ba... R-017 raised: Description notes such as 24 boxes should carry through to the client invoice to help packers and the vessel. Q-006 opened: Can the client invoice change a line stored by case into kg? Kaushal was not sure, then said as he understand...
- 2026-08-03 First meeting: D-003 agreed; R-002 raised. [src: 2026-08-03-vendor-invoice-price-list-demo L115-124]

## Related
vendor-bill (R-003 link), stock-ledger (R-007), rfq-quotation.
