# returns

## Current state
- The app can give credit notes but has no feature to record credit notes received from suppliers. [src: 2026-09-08-master-catalog-vegetables-pack-conversions L171]
- When goods go back to a supplier, USC deducts them from the invoice and changes the invoice total by hand. [src: 2026-09-08-master-catalog-vegetables-pack-conversions L166]
- D-025 2026-09-14 A short delivery is handled with the existing return receipt: load the billed quantity, then return the missing quantity so its price and quantity are removed. [src: 2026-09-14-bug-review-bills-returns-pricing L203-208]
- D-026 2026-09-14 A return caused by USC gets an internal credit note. When the supplier issues a credit note, USC uses the supplier's number. [src: 2026-09-14-bug-review-bills-returns-pricing L208-211]
- A return receipt removes the returned quantity and its price from the system. [src: 2026-09-14-bug-review-bills-returns-pricing L203]
- A return caused by USC is recorded as an internal credit note because it did not come from the supplier. [src: 2026-09-14-bug-review-bills-returns-pricing L208]
- When a supplier issues a credit note, its number is used. [src: 2026-09-14-bug-review-bills-returns-pricing L210]

## Requirements

## Open
- Q-019 How should a refund or credit from a supplier be registered in the system? Deborah's current way is to correct the vendor invoice total by hand. (status in open.md)
- P-047 A return receipt gives a credit in accounts payable (Kaushal said 'a credit note or something'). (status in open.md)

## History
- 2026-09-14 D-025 agreed: A short delivery is handled with the existing return receipt: load the billed quantity, then return the missing quantit... [src: 2026-09-14-bug-review-bills-returns-pricing L203-208] D-026 agreed: A return caused by USC gets an internal credit note. When the supplier issues a credit note, USC uses the supplier's nu... [src: 2026-09-14-bug-review-bills-returns-pricing L208-211]
- 2026-09-08 Q-019 opened: How should a refund or credit from a supplier be registered in the system? Deborah's current way is to correc...

## Related
