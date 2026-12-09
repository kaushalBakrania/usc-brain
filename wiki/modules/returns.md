# returns

## Current state
- The app can give credit notes but has no feature to record credit notes received from suppliers. [src: 2026-09-08-master-catalog-vegetables-pack-conversions L171]
- When goods go back to a supplier, USC deducts them from the invoice and changes the invoice total by hand. [src: 2026-09-08-master-catalog-vegetables-pack-conversions L166]
- D-025 2026-09-14 A short delivery is handled with the existing return receipt: load the billed quantity, then return the missing quantity so its price and quantity are removed. [src: 2026-09-14-bug-review-bills-returns-pricing L203-208]
- D-026 2026-09-14 A return caused by USC gets an internal credit note. When the supplier issues a credit note, USC uses the supplier's number. [src: 2026-09-14-bug-review-bills-returns-pricing L208-211]
- A return receipt removes the returned quantity and its price from the system. [src: 2026-09-14-bug-review-bills-returns-pricing L203]
- A return caused by USC is recorded as an internal credit note because it did not come from the supplier. [src: 2026-09-14-bug-review-bills-returns-pricing L208]
- When a supplier issues a credit note, its number is used. [src: 2026-09-14-bug-review-bills-returns-pricing L210]
- A money only return covers goods not received. A goods return covers items sent back, for example damaged or about to expire. [src: 2026-09-22-quotation-picker-catalog-approval-returns L335]
- A vendor return has three options: back to stock, straight to the vendor, or no return (wording as transcribed). [src: 2026-09-22-quotation-picker-catalog-approval-returns L351]
- A return sent straight to the vendor produces a vendor credit note when issued. [src: 2026-09-22-quotation-picker-catalog-approval-returns L351]
- A client credit note for goods from a vessel can create the supplier debit note automatically, because the supplier and PO are already known. [src: 2026-09-22-quotation-picker-catalog-approval-returns L345]
- D-055 2026-09-30 The document USC gives a client is a credit note; the document USC gives a vendor is a debit note, and the vendor sends back a credit note. [src: 2026-09-30-price-list-credit-notes-rfq-walkthrough L458-462]
- A new client credit note asks for a type: item return, discount or correction. [src: 2026-09-30-price-list-credit-notes-rfq-walkthrough L273]
- Return lines and unit prices come from the original client invoice and the return quantity cannot exceed the quantity supplied. [src: 2026-09-30-price-list-credit-notes-rfq-walkthrough L327]
- The credit note asks where the goods go; a discount uses the not returned option. [src: 2026-09-30-price-list-credit-notes-rfq-walkthrough L345]
- The credit note print template is not right yet. [src: 2026-09-30-price-list-credit-notes-rfq-walkthrough L368]
- A vendor credit note can be created from a client credit note with a button. [src: 2026-09-30-price-list-credit-notes-rfq-walkthrough L381]
- A vendor return emails the vendor using the email address read from the vendor invoice, and can be downloaded as a PDF. [src: 2026-09-30-price-list-credit-notes-rfq-walkthrough L450]

## Requirements
- R-080 For goods a ship returns, USC chooses between putting them back in stock (fast moving items) and sending them straight back to the supplier (for example expiry too close). (first raised 2026-09-22, last 2026-09-22, 1 meeting) [src: 2026-09-22-quotation-picker-catalog-approval-returns L348-350]
- R-101 A return to a vendor must be acknowledged by the vendor signing for the goods received, as with USC's Goods Return Form. (first raised 2026-09-30, last 2026-09-30, 1 meeting) [src: 2026-09-30-price-list-credit-notes-rfq-walkthrough L502, L507]
- R-102 USC must be able to return goods to a vendor before they are billed to the client, for example damaged, wrong or short-dated goods. (first raised 2026-09-30, last 2026-09-30, 1 meeting) [src: 2026-09-30-price-list-credit-notes-rfq-walkthrough L411-415]
- R-103 The credit note print template must follow USC's own credit note format; Deborah will give a sample. (first raised 2026-09-30, last 2026-09-30, 1 meeting) [src: 2026-09-30-price-list-credit-notes-rfq-walkthrough L368-372]

## Open
- Q-019 How should a refund or credit from a supplier be registered in the system? Deborah's current way is to correct the vendor invoice total by hand. (status in open.md)
- P-047 A return receipt gives a credit in accounts payable (Kaushal said 'a credit note or something'). (status in open.md)
- P-064 Put the return reason on the exported credit note PDF. (status in open.md)
- P-088 Send a sample of USC's credit notes for the print template. (status in open.md)
- P-089 Send USC's own format for the client; the document type is not clear in the transcript. (status in open.md)
- P-090 Configure the credit note print template. (status in open.md)

## History
- 2026-09-30 D-055 agreed: The document USC gives a client is a credit note; the document USC gives a vendor is a debit note, and the vendor sends... [src: 2026-09-30-price-list-credit-notes-rfq-walkthrough L458-462] R-101 raised: A return to a vendor must be acknowledged by the vendor signing for the goods received, as with USC's Goods R... R-102 raised: USC must be able to return goods to a vendor before they are billed to the client, for example damaged, wrong... R-103 raised: The credit note print template must follow USC's own credit note format; Deborah will give a sample.
- 2026-09-22 R-080 raised: For goods a ship returns, USC chooses between putting them back in stock (fast moving items) and sending them...
- 2026-09-14 D-025 agreed: A short delivery is handled with the existing return receipt: load the billed quantity, then return the missing quantit... [src: 2026-09-14-bug-review-bills-returns-pricing L203-208] D-026 agreed: A return caused by USC gets an internal credit note. When the supplier issues a credit note, USC uses the supplier's nu... [src: 2026-09-14-bug-review-bills-returns-pricing L208-211]
- 2026-09-08 Q-019 opened: How should a refund or credit from a supplier be registered in the system? Deborah's current way is to correc...

## Related
