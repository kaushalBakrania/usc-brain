# users-roles

## Current state
- D-045 2026-09-24 Changes by non-admin users go to Review for admin approval. Admin changes apply directly to the master catalog. [src: 2026-09-24-quotation-price-vat-bill-status L349]
- The test accounts are admin users. USC staff will get separate non-admin user IDs. [src: 2026-09-24-quotation-price-vat-bill-status L204]
- Only non-admin users' changes need review. Admins do not approve their own changes. [src: 2026-09-24-quotation-price-vat-bill-status L399]
- Super admins see everything in the system. [src: 2026-09-25-vendor-invoice-quotation-demo-review L686]

## Requirements
- R-021 Not everyone should have access to the inventory and master file. (first raised 2026-08-31, last 2026-08-31, 1 meeting) [src: 2026-08-31-vendor-invoice-units-meat-boxes L23]
- R-060 Only people with permission should be able to edit the master file, because wrong edits would break pricing. (first raised 2026-09-14, last 2026-09-17, 2 meetings) [src: 2026-09-14-price-rule-keywords-pack-unit-review L214; 2026-09-17-vendor-invoice-fixes-pricesmart-codes L79]
- R-092 Staff users must not be able to change master catalog data. (first raised 2026-09-24, last 2026-09-24, 1 meeting) [src: 2026-09-24-quotation-price-vat-bill-status L203]
- R-098 Employees must not see profit or margin on quotes. Super admins see everything. (first raised 2026-09-25, last 2026-09-25, 1 meeting) [src: 2026-09-25-vendor-invoice-quotation-demo-review L689]

## Open

## History
- 2026-09-25 R-098 raised: Employees must not see profit or margin on quotes. Super admins see everything.
- 2026-09-24 D-045 agreed: Changes by non-admin users go to Review for admin approval. Admin changes apply directly to the master catalog. [src: 2026-09-24-quotation-price-vat-bill-status L349] R-092 raised: Staff users must not be able to change master catalog data.
- 2026-09-14 R-060 raised: Only people with permission should be able to edit the master file, because wrong edits would break pricing.
- 2026-08-31 R-021 raised: Not everyone should have access to the inventory and master file.

## Related
