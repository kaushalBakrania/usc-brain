# Overview

State after 34 meetings (2026-08-03 to 2026-12-07). Updated at each ingest.

## Where each module stands
- vendor-bill: confirm and sync adds stock; one invoice per PO matches automatically, several per PO were in test; pack and unit data does not yet carry between PO, bill and client invoice. [src: 2026-12-07-bill-scans-ifs-pricesmart-update; 2026-11-06-vendor-invoice-auto-matching-review; 2026-12-01-real-bill-test-pack-ocado-pricesmart]
- client-invoice: cost comes from the actual vendor invoice (D-078). Split by category, cash payment and a per-client TT rate were demoed. A changed pack size is still not recognised; Kaushal said he will rework it. [src: 2026-11-27-inbox-invoice-packs-ifs-pricing]
- rfq-quotation: USC agreed on 2026-11-19 to make every quote in the system, module by module. JP planned his first real quotation in Tidal on 2026-12-01. [src: 2026-11-19-bug-review-go-live-plan; 2026-12-01-real-bill-test-pack-ocado-pricesmart]
- items-vendor-lines: the PriceSmart list (about 700 items) is in the master catalogue and Agility looks up new PriceSmart item data on the website. Scanned Oct/Nov bills are to be loaded by 2026-12-09. [src: 2026-12-01-real-bill-test-pack-ocado-pricesmart; 2026-12-07-bill-scans-ifs-pricesmart-update]
- units: 1 kg is 2.21 lb (D-023). Kaushal says the whole-pack rule is in and the packing list and delivery slip show the same pack counts. Which packs may be broken is open (Q-079). [src: 2026-12-07-bill-scans-ifs-pricesmart-update; 2026-12-01-real-bill-test-pack-ocado-pricesmart]
- delivery-slip: partial deliveries were asked for on 2026-10-19; the slip carries the invoice number. [src: 2026-10-19-partial-deliveries-and-demo-scheduling; 2026-10-13-client-invoice-feedback-confirm-test]
- stock-ledger: stock-in from vendor invoices works. USC wants one entry per box and a pick list; pantry stock stays separate. [src: 2026-12-07-bill-scans-ifs-pricesmart-update; 2026-11-19-bug-review-go-live-plan]
- purchase-orders: the vendor PO shows the pack layout beside the case count, and stock is checked before vendor POs are made. [src: 2026-11-12-ocean-victory-order-stock-po-test]
- confirmed-order: confirmation by email was demoed on QA, but a reply from JP's Gmail did not auto-confirm (Q-062). [src: 2026-11-03-pack-choice-profitability-confirm-order-demo]
- returns and accounts-payable: a return receipt gives an internal credit note; credit notes were not yet in accounts payable on 2026-09-30. [src: 2026-09-14-bug-review-bills-returns-pricing; 2026-09-30-price-list-credit-notes-rfq-walkthrough]
- portals-inbox: ShipServ portal automation is live; the threaded inbox classifies mail and also catches vendor invoices. [src: 2026-12-07-bill-scans-ifs-pricesmart-update]
- price-lists: the IFS price page exists; markup is not editable yet and the 3-vendor average is still being built. [src: 2026-12-07-bill-scans-ifs-pricesmart-update]
- ai-extraction: Agility trains on batches of vendor invoices instead of fixing one at a time (D-052). [src: 2026-09-30-price-list-credit-notes-rfq-walkthrough]

## Top open issues
- Agility owes: load the scanned bills by 2026-12-09 (P-230), find the root cause of unit changes and unify pack reading (P-223, P-224), IFS markup and 3-vendor average (P-228, P-229).
- USC owes: the IFS files and the zip of scanned vendor invoices (promised again on 2026-12-01 and 2026-12-07), and one RFQ for the live test (P-233).
- Open questions from the last calls: Q-079 to Q-084 (breakable packs, packed versus billed alert, units into packs, whether scans also go in as vendor invoices, check vouchers among the scans, missing bills).
- 80 questions and 213 promises are OPEN, 21 promises are DONE. Many Agility promises are probably met but no meeting said so; a Lint pass should check them.
- Unresolved identity: the label "Deborah Abraham" is JP in some calls and Deborah in others, and Matthew is named but never has his own label.
