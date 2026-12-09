# confirmed-order

## Current state
- Convert to order on a sent price list creates a confirmed order. Only lines with quantity above 0 carry over. [src: 2026-08-03-vendor-invoice-price-list-demo L236-242]
- It is a manual click after the client confirms by email, not automatic. [src: 2026-08-03-vendor-invoice-price-list-demo L240, L254]
- The confirmed order takes the quantities the client gave, including their changes; clicking before the client confirms would create two different confirmed orders. [src: 2026-08-03-vendor-invoice-price-list-demo L245-249]

## Requirements
- None recorded yet.

## Open
- None recorded yet.

## History
- 2026-08-03 First meeting: convert-to-order behaviour demoed. [src: 2026-08-03-vendor-invoice-price-list-demo L236-254]

## Related
rfq-quotation.
