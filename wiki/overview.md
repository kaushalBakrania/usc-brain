# Overview

State after 1 meeting (2026-08-03). Updated at each ingest.

## Where each module stands
- vendor-bill: uploads are read by AI; row actions exist; upload does not yet ask inventory or vessel (D-002 agreed, build promised P-002). [src: 2026-08-03-vendor-invoice-price-list-demo L93, L136-138]
- client-invoice: does not yet ask stock or purchase per line (D-003 agreed). [src: 2026-08-03-vendor-invoice-price-list-demo L115-118]
- rfq-quotation: client price list works end to end (send, order, export); client view to drop the VAT column (D-001). [src: 2026-08-03-vendor-invoice-price-list-demo L200-262, L228-229]
- confirmed-order: convert-to-order is a manual click, quantities above 0 only. [src: 2026-08-03-vendor-invoice-price-list-demo L236-254]
- items-vendor-lines: assorted items (yoghurt, cookies) are not supported. [src: 2026-08-03-vendor-invoice-price-list-demo L167]
- stock-ledger: part-case and weighed-case allocation wanted (R-004, R-006). [src: 2026-08-03-vendor-invoice-price-list-demo L10, L72-83]
- ai-extraction: confidence never 100%; verify after a calculation warning. [src: 2026-08-03-vendor-invoice-price-list-demo L136-147]
- commercial: no VAT for international vessels; quotations valid one month. [src: 2026-08-03-vendor-invoice-price-list-demo L213-217, L340-342]

## Top open issues
- Q-003 How to build assorted items. Q-001 Very long receipts. Q-004 Client-only export versus internal view. Q-002 How vendor assignment shows in client invoices.
- Agility promises due 2026-08-04: P-001, P-003, P-004, P-006, P-007.
