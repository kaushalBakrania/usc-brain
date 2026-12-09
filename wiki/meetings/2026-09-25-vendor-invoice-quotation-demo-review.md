# 2026-09-25 Vendor Invoice and Quotation Review With USC

Type: demo and test feedback. Raw: [raw/meetings/2026-09-25-vendor-invoice-quotation-demo-review.md](../../raw/meetings/2026-09-25-vendor-invoice-quotation-demo-review.md). Original: USC X Tidal (7).docx.

Summary:
1. Kaushal demoed the vendor invoice review page and the quotation generator to the USC side after about five minutes of echo trouble.
2. USC tested Lawrence invoices: the new layout has no unit prices and its bottom totals were not read, and one total was flagged off by about 300. Kaushal asked for the new Lawrence bill to fix the reading.
3. Quotation changes agreed: pack in client remarks for case lines, a true profit line, a saved transport amount, profit labelled against cost, USD labels, and no profit or margin for employees.

## Attendees
Three labels spoke: Kaushal Bakrania (Agility, inferred: presents the system and says 'our systems', L235), Jp (USC, inferred: 'our employees', L689), matt (USC, inferred: uploads Lawrence invoices and asks about quotes, L60, L460). The matt label also repeats many lines Kaushal and Jp spoke with different garbling, so who spoke under matt is uncertain. Jp refers to someone who joined later (L467). Names such as Vishal, Devang, Mom and Mark are garbled address words.

## Key points
**Vendor invoice review**
- Kaushal showed a new review page that shows per-kg and per-case prices on each line so the reviewer can check prices make sense for the pack size. [src: 2026-09-25-vendor-invoice-quotation-demo-review L43-45]
- A line can now carry up to three unit conversions, where before it had one or two. [src: 2026-09-25-vendor-invoice-quotation-demo-review L51-52]

**Credit terms**
- Review warned of a credit terms mismatch: the invoice reads zero days while the vendor file says 30 days. matt wanted a way to accept the vendor file value. [src: 2026-09-25-vendor-invoice-quotation-demo-review L56-57, L66-68]

**Lawrence invoices**
- The new Lawrence invoice was not read fully: the bottom block with total before VAT, VAT and grand total was not recognised. [src: 2026-09-25-vendor-invoice-quotation-demo-review L458]
- Lawrence puts only a line total on the invoice with no unit price, so staff divide the line total by the weight by hand (salmon: 240 divided by 3 lb gives 80 per lb). [src: 2026-09-25-vendor-invoice-quotation-demo-review L318, L362]
- Lawrence will lay out new invoices with weights on the left and the pack in the center. [src: 2026-09-25-vendor-invoice-quotation-demo-review L364-366]
- The review flagged the grand total off by about 300 but matt could not find the cause in the lines. Kaushal said the invoice was uploaded before the code change, and a re-upload is blocked as a duplicate. [src: 2026-09-25-vendor-invoice-quotation-demo-review L336, L351-353]

**Item memory**
- The system remembers pack size and corrected item names per vendor item, so the next invoice from the same supplier reuses them (shown with French fries 4 by 2.5 kg). [src: 2026-09-25-vendor-invoice-quotation-demo-review L372, L388, L409]
- For PriceSmart bills the item code shows on the line. Staff set the item name the first time and the match is remembered after that. [src: 2026-09-25-vendor-invoice-quotation-demo-review L450]

**Quotation generator**
- Quote lines now show the VAT price. [src: 2026-09-25-vendor-invoice-quotation-demo-review L119]
- Quote lines now carry item profit and item margin, one against selling price and one against cost. [src: 2026-09-25-vendor-invoice-quotation-demo-review L123]

**Pack and units**
- RFQ quantities are kept as asked (100 pieces) and the quote may price by case. A mismatch raises a warning at send time but does not block sending. [src: 2026-09-25-vendor-invoice-quotation-demo-review L131-139]
- For sugar the quote used the 25 kg pack, so 100 pieces of 1 kg shows as 4 cases. Changing the pack to 2 kg asks for confirmation and turns 100 pieces into 200 kg. [src: 2026-09-25-vendor-invoice-quotation-demo-review L142, L165-169]

**Client remarks**
- USC wants the client to see the pack on each quote line, because other chandlers quote per case of 12 pieces so the price looks cheaper. [src: 2026-09-25-vendor-invoice-quotation-demo-review L212-215]

**VAT**
- The VAT rate was hard-coded at 12.5 percent. A VAT rate field now sits under the exchange rate on the quote. [src: 2026-09-25-vendor-invoice-quotation-demo-review L233-235]

**Profit, margin and transport**
- With a transport amount added (example 100 USD), a button raises line selling prices to cover it, spread over the nine items. [src: 2026-09-25-vendor-invoice-quotation-demo-review L624-628, L643]
- Kaushal pointed out that the profit shown after transport is added is not real profit, because USC pays the transport itself. [src: 2026-09-25-vendor-invoice-quotation-demo-review L632]
- The same client may ask for transport inside unit prices on one vessel and charged separately on the next, so USC needs to see which was applied. [src: 2026-09-25-vendor-invoice-quotation-demo-review L666, L704]

**Prices from invoices**
- Quote prices can be edited through the catalogue link and set to manual. A later correct invoice replaces that price as the most recent one. [src: 2026-09-25-vendor-invoice-quotation-demo-review L719-728]
- USC expects the catalogue to take up to six months to fill from invoices. Until then prices are entered by hand. [src: 2026-09-25-vendor-invoice-quotation-demo-review L732]

## IDs
Created: decisions D-047 to D-051; requirements R-093 to R-100; questions Q-031 to Q-032; promises P-075 to P-084.
Changed: none.

## Data quality
Echo at the start (L10-L38) took about five minutes. The matt label repeats many Kaushal and Jp lines with different garbling; where they differ the Kaushal or Jp version was used. Many numbers are garbled: invoice numbers, 202-768, the TT and USD totals, and the currency of the 300 difference. Names such as Vishal, Devang, Mom, Mark are garbled address words. Words like cheese for case, challenges for charges, and wet for VAT are transcription errors. The call ends cleanly with goodbyes.
