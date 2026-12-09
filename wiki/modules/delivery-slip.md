# delivery-slip

## Current state
- D-069 2026-10-13 Packing list page breaks follow the invoice page breaks. [src: 2026-10-13-client-invoice-feedback-confirm-test L348, L355]
- Export of the delivery slip and packing list is not configured yet. [src: 2026-10-13-client-invoice-feedback-confirm-test L353]
- D-074 2026-10-16 The delivery slip will let staff choose per line to ship the exact amount, ship extra bottles, or break a case or not. It waits until the client invoice is finished. [src: 2026-10-16-quote-to-invoice-test-walkthrough L471-473]
- USC uses the packing list to pack trucks in the office and the delivery slip for the vessel to check goods at port. [src: 2026-10-16-quote-to-invoice-test-walkthrough L38]
- D-076 2026-10-19 Agility will build delivery slips with partial deliveries in mind. [src: 2026-10-19-partial-deliveries-and-demo-scheduling L26]
- Agility already holds USC's sample delivery slips and is configuring the system with them. [src: 2026-10-19-partial-deliveries-and-demo-scheduling L16]
- Ships sometimes need food urgently, so USC delivers part of the order first. [src: 2026-10-19-partial-deliveries-and-demo-scheduling L21]
- Today USC tells the ship which items come today and which come the next day. [src: 2026-10-19-partial-deliveries-and-demo-scheduling L19]
- A delivery split can run over a couple of days. [src: 2026-10-19-partial-deliveries-and-demo-scheduling L23]
- D-080 2026-10-20 The delivery slip keeps the customs expense page so the captain sees it. [src: 2026-10-20-client-invoice-cost-and-customs-review L273]
- Delivery and packing figures stay at zero until something is dispatched. [src: 2026-10-20-client-invoice-cost-and-customs-review L104]
- The screen has a print delivery slip and packing list action, and a packing list was exported in the demo. [src: 2026-10-20-client-invoice-cost-and-customs-review L106]
- The packing list is not 100% there yet. [src: 2026-10-23-case-conversion-vendor-invoice-price-demo L457]
- On the production link, no delivery slip was produced for the demo order. Kaushal tied this to lines typed as stock and short. [src: 2026-11-03-pack-choice-profitability-confirm-order-demo L562]
- Invoices go to the vessel's captain to stamp and sign, sometimes sent up by crane with a rope; some come back missing. [src: 2026-11-06-vendor-invoice-auto-matching-review L192]
- Kaushal described an option to upload the signed delivery note for the captain into the system after printing the delivery slip. [src: 2026-11-24-categories-client-invoice-split-cash L69]
- The packing list tells the stock man what to pack. It can still change if quality or quantity is a problem. [src: 2026-12-01-real-bill-test-pack-ocado-pricesmart L151]
- The vessel cook uses the delivery slip to confirm what was received from USC. [src: 2026-12-01-real-bill-test-pack-ocado-pricesmart L151]
- The number of packs on the packing list and the delivery slip is the same. [src: 2026-12-07-bill-scans-ifs-pricesmart-update L252]

## Requirements
- R-133 Take packing details for the delivery slip and packing list from the invoice, one source only. (first raised 2026-10-13, last 2026-10-13, 1 meeting) [src: 2026-10-13-client-invoice-feedback-confirm-test L74]
- R-141 The delivery slip carries the same number as the invoice. (first raised 2026-10-13, last 2026-10-13, 1 meeting) [src: 2026-10-13-client-invoice-feedback-confirm-test L362]
- R-142 Packing list page breaks match the invoice page breaks, so page one of each lists the same items. (first raised 2026-10-13, last 2026-10-13, 1 meeting) [src: 2026-10-13-client-invoice-feedback-confirm-test L348]
- R-150 Allow changing a line from 10 bottles to the whole case at delivery, as a one-time choice per line. (first raised 2026-10-16, last 2026-10-16, 1 meeting) [src: 2026-10-16-quote-to-invoice-test-walkthrough L470]
- R-153 Support partial deliveries: choose only some items of an order for one delivery, with the rest delivered a day or more later. (first raised 2026-10-19, last 2026-10-19, 1 meeting) [src: 2026-10-19-partial-deliveries-and-demo-scheduling L19]
- R-154 A delivery slip for a partial delivery lists only the items going out in that delivery. (first raised 2026-10-19, last 2026-10-19, 1 meeting) [src: 2026-10-19-partial-deliveries-and-demo-scheduling L17]
- R-155 Put a tick or checkbox against each item being sent so USC knows what was sent, on which dates, and what balance remains. (first raised 2026-10-19, last 2026-10-19, 1 meeting) [src: 2026-10-19-partial-deliveries-and-demo-scheduling L25]
- R-156 Let staff tick each item the ship wants and produce a delivery or packing list from the ticked items. (first raised 2026-10-19, last 2026-10-19, 1 meeting) [src: 2026-10-19-partial-deliveries-and-demo-scheduling L21]
- R-185 USC wants to see how the packing list works; Deborah saw a delivery slip tab on the client invoice but no packing list tab. (first raised 2026-10-23, last 2026-10-23, 1 meeting) [src: 2026-10-23-case-conversion-vendor-invoice-price-demo L452-454]
- R-238 The same pack information must also appear on the delivery slip and the client invoice. (first raised 2026-11-18, last 2026-11-18, 1 meeting) [src: 2026-11-18-client-invoice-pack-descriptions-walkthrough L211]

## Open
- P-118 Send sample delivery slips and packing lists. (status in open.md)
- P-119 Configure the delivery slip and packing list once the samples arrive. (status in open.md)
- P-130 Build delivery slips and the invoice flow with partial deliveries in mind. (status in open.md)

## History
- 2026-11-18 R-238 raised: The same pack information must also appear on the delivery slip and the client invoice.
- 2026-10-23 R-185 raised: USC wants to see how the packing list works; Deborah saw a delivery slip tab on the client invoice but no pac...
- 2026-10-20 D-080 agreed: The delivery slip keeps the customs expense page so the captain sees it. [src: 2026-10-20-client-invoice-cost-and-customs-review L273]
- 2026-10-19 D-076 agreed: Agility will build delivery slips with partial deliveries in mind. [src: 2026-10-19-partial-deliveries-and-demo-scheduling L26] R-153 raised: Support partial deliveries: choose only some items of an order for one delivery, with the rest delivered a da... R-154 raised: A delivery slip for a partial delivery lists only the items going out in that delivery. R-155 raised: Put a tick or checkbox against each item being sent so USC knows what was sent, on which dates, and what bala... R-156 raised: Let staff tick each item the ship wants and produce a delivery or packing list from the ticked items.
- 2026-10-16 D-074 agreed: The delivery slip will let staff choose per line to ship the exact amount, ship extra bottles, or break a case or not. ... [src: 2026-10-16-quote-to-invoice-test-walkthrough L471-473] R-150 raised: Allow changing a line from 10 bottles to the whole case at delivery, as a one-time choice per line.
- 2026-10-13 D-069 agreed: Packing list page breaks follow the invoice page breaks. [src: 2026-10-13-client-invoice-feedback-confirm-test L348, L355] R-133 raised: Take packing details for the delivery slip and packing list from the invoice, one source only. R-141 raised: The delivery slip carries the same number as the invoice. R-142 raised: Packing list page breaks match the invoice page breaks, so page one of each lists the same items.

## Related
