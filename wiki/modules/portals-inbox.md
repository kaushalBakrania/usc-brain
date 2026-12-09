# portals-inbox

## Current state
- Each quote links back to the email it was generated from in the inbox. [src: 2026-09-04-case-counts-po-linking-shipserv L235]
- The ShipServ automation currently uses a Playwright script to get RFQs. [src: 2026-09-04-case-counts-po-linking-shipserv L498]
- ShipServ order management API access needs a business or enterprise account. [src: 2026-09-04-case-counts-po-linking-shipserv L508]
- ShipServ emails arrive but no RFQs from it are generated in the system. [src: 2026-09-04-case-counts-po-linking-shipserv L517]
- JP says Trade Business is an efficiency tool, separate from ShipServ's post-delivery charge checks. [src: 2026-09-04-case-counts-po-linking-shipserv L532]
- ShipServ notifications are currently seen only inside ShipServ; Agility is speaking with the ShipServ team about bringing them into the inbox. [src: 2026-09-07-master-catalogue-case-pricing-review L202]
- An RFQ emailed to the sales mailbox appeared in the Tidal inbox with a notification within about two minutes. [src: 2026-10-13-client-invoice-feedback-confirm-test L161]
- The inbox has a separate section for confirm orders, and the system tries to match each to a generated quotation. [src: 2026-10-21-cost-price-order-flow-walkthrough L110]
- The order and the confirmation can come from different emails; the system matches them by items and ship name. [src: 2026-10-21-cost-price-order-flow-walkthrough L131]
- A manual confirm button exists for an order whose confirmation email was not matched. [src: 2026-11-03-pack-choice-profitability-confirm-order-demo L436]
- A test PO sent from a USC-domain email was not accepted, because the system treats that domain as USC's own. JP's send from another address went through. [src: 2026-11-12-ocean-victory-order-stock-po-test L52]
- D-112 2026-11-19 Portal RFQs are entered manually for now; automation is added step by step. Deborah named 19 December as the point to start automatic (said as 'maybe'). [src: 2026-11-19-bug-review-go-live-plan L340]
- Portal automations are not configured yet; Kaushal needs logins for the portals (ShipServ, ProcureShip and Oceanic as heard). [src: 2026-11-19-bug-review-go-live-plan L65]
- Kaushal's belief is that ShipServ is the only portal USC uses. [src: 2026-11-19-bug-review-go-live-plan L296]
- Tidal moves an email thread through RFQ, quotation and confirmed order stages by itself, and users can retag by hand. [src: 2026-11-27-inbox-invoice-packs-ifs-pricing L27]
- Non-business mail sits in Others for seven days, then leaves Tidal. [src: 2026-11-27-inbox-invoice-packs-ifs-pricing L29]
- CProc RFPs could come in directly if CProc gives an API like ShipServ. [src: 2026-11-27-inbox-invoice-packs-ifs-pricing L678]
- The ship show automation uses USC's ship show login; the other portals are not connected yet. [src: 2026-12-07-bill-scans-ifs-pricesmart-update L70-72]
- The inbox now groups conversations into threads and fetches vendor invoices from email. [src: 2026-12-07-bill-scans-ifs-pricesmart-update L74]
- Only emails relevant to the system are shown; others go to an Others bucket. [src: 2026-12-07-bill-scans-ifs-pricesmart-update L79]

## Requirements
- R-211 A way to confirm an order manually when the confirmation email is not recognized. (first raised 2026-11-03, last 2026-11-03, 1 meeting) [src: 2026-11-03-pack-choice-profitability-confirm-order-demo L435]
- R-257 USC must be able to reconcile what ShipServ shows with what is in its own system. (first raised 2026-11-19, last 2026-11-19, 1 meeting) [src: 2026-11-19-bug-review-go-live-plan L315]

## Open
- P-030 Pay the ShipServ bills to restore the Trade Business account and tell Agility when done. (status in open.md)
- P-036 Show ShipServ notifications in the Tidal inbox once the business account is in place. (status in open.md)
- P-097 Stop incoming inboxes and quotations until Friday. (status in open.md)
- Q-062 Why did the confirmation reply from JP's Gmail still not auto-confirm? Kaushal asked whether the file was attached and the cause was not settled in the call. (status in open.md)
- Q-073 How many portals does USC use? Kaushal believes only ShipServ; Deborah did not list the others and said she would send a video. (status in open.md)
- P-199 Send Kaushal a video tomorrow (content tied to the portal question, not stated clearly). (status in open.md)
- Q-076 If a quotation is already done and someone re-tags the email as RFQ, how is it avoided that the quotation is replaced, and will the next user see it was done already? Preet said a duplicate would replace it. (status in open.md)

## History
- 2026-11-27 Q-076 opened: If a quotation is already done and someone re-tags the email as RFQ, how is it avoided that the quotation is ...
- 2026-11-19 D-112 agreed: Portal RFQs are entered manually for now; automation is added step by step. Deborah named 19 December as the point to s... [src: 2026-11-19-bug-review-go-live-plan L340] R-257 raised: USC must be able to reconcile what ShipServ shows with what is in its own system. Q-073 opened: How many portals does USC use? Kaushal believes only ShipServ; Deborah did not list the others and said she w...
- 2026-11-03 R-211 raised: A way to confirm an order manually when the confirmation email is not recognized. Q-062 opened: Why did the confirmation reply from JP's Gmail still not auto-confirm? Kaushal asked whether the file was att...

## Related
