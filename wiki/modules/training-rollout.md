# training-rollout

## Current state
- Once operational, staff will photograph items before adding them. [src: 2026-08-20-vendor-bill-units-per-case-review L389]
- The changes from this week's sessions are already on the QA site. [src: 2026-08-20-vendor-bill-units-per-case-review L593]
- Deborah plans to use the invoice number search at the start of go-live to check that entries are made properly. [src: 2026-09-07-master-catalogue-case-pricing-review L144]
- A deploy takes about 5 to 6 minutes and the server is not working during that time. [src: 2026-09-08-master-catalog-vegetables-pack-conversions L105]
- USC can test the new build over the weekend after the Friday push. [src: 2026-09-17-vendor-invoice-fixes-pricesmart-codes L256]
- A chatbot will be available in the app to explain how to use it. [src: 2026-09-22-quotation-picker-catalog-approval-returns L341]
- D-057 2026-10-05 USC and Agility will run two RFQs through the full process live on Friday 2026-10-09. [src: 2026-10-05-live-rfq-ifs-pricing-plan L326-327]
- D-060 2026-10-05 USC will hold its own RFQ testing until the Friday session while Agility cleans the system; Deborah agreed. [src: 2026-10-05-live-rfq-ifs-pricing-plan L323-324]
- Tidal has 12 modules: eight core ones plus four admin settings. [src: 2026-10-05-live-rfq-ifs-pricing-plan L115]
- Review, accounts and reports are the parts not ready yet; the rest is ready but untested on real USC data. [src: 2026-10-05-live-rfq-ifs-pricing-plan L115-119]
- D-064 2026-10-12 Change requests beyond the list Kaushal noted today go in through the report-a-bug screen. [src: 2026-10-12-test-quote-po-client-invoice-review L589-590]
- Vendor invoices must be uploaded first so the system learns each vendor's unit before POs come out in cases. [src: 2026-10-16-quote-to-invoice-test-walkthrough L267]
- Tidal is not yet ready to show as of this call; Agility says it should be ready the next day. [src: 2026-10-19-partial-deliveries-and-demo-scheduling L10, L16]
- D-082 2026-10-21 USC keeps testing the system before Friday; Agility agreed it helps both sides. [src: 2026-10-21-cost-price-order-flow-walkthrough L135-137]
- An in-app copilot help bot at the bottom left answers common how-to questions. [src: 2026-10-21-cost-price-order-flow-walkthrough L42-46]
- Agility tests each change by priority, then runs an end-to-end test of the whole system at the end of the day. [src: 2026-10-23-case-conversion-vendor-invoice-price-demo L336]
- D-091 2026-10-29 The Friday 2026-10-30 demo is moved 30 minutes earlier, to start at 9 o'clock. USC agreed. [src: 2026-10-29-client-invoice-cost-quantity-inventory-review L313-322]
- In the bug report page, the details tab holds the screenshot and the conversation tab holds the replies. [src: 2026-10-29-client-invoice-cost-quantity-inventory-review L34]
- D-099 2026-11-06 Deborah does not test over the weekend; she waits for Kaushal to finish on Monday and show everything. [src: 2026-11-06-vendor-invoice-auto-matching-review L182-184]
- If the client invoice is finished by Monday, only the inventory part remains. [src: 2026-11-06-vendor-invoice-auto-matching-review L185]
- D-100 2026-11-09 Agility uploads the new build on 2026-11-10 and USC tests it on Tuesday 2026-11-10 and Wednesday 2026-11-11. [src: 2026-11-09-supplier-bill-matching-test-plan L179-180]
- D-101 2026-11-09 The next meeting is Thursday morning, 2026-11-12. [src: 2026-11-09-supplier-bill-matching-test-plan L192-193]
- Testimonial videos from USC are still outstanding; Jp had planned to film with a family member but had not yet. [src: 2026-11-09-supplier-bill-matching-test-plan L250]
- D-104 2026-11-12 Go-live follows a successful test with one real quotation. [src: 2026-11-12-ocean-victory-order-stock-po-test L482-483]
- D-111 2026-11-19 USC will start making its quotes in the system instead of Excel, module by module. [src: 2026-11-19-bug-review-go-live-plan L293-294]
- Deborah plans to enter everything manually at first to keep control. [src: 2026-11-19-bug-review-go-live-plan L332]
- Agility found issues in testing the day before and is re-planning, so no new build is out for USC to test. [src: 2026-11-24-categories-client-invoice-split-cash L144]
- Deborah has nothing to test on client invoices because she has no information to enter. [src: 2026-11-24-categories-client-invoice-split-cash L141]
- JP says USC staff have to use the system for it to improve. [src: 2026-12-01-real-bill-test-pack-ocado-pricesmart L376]
- D-123 2026-12-07 Kaushal and Deborah agree to a live end-to-end test the next day (2026-12-08), from one RFQ to the client invoice. [src: 2026-12-07-bill-scans-ifs-pricesmart-update L259-262]

## Requirements
- R-019 Deborah wants a status column on her Google Sheet showing which issues are completed. (first raised 2026-08-20, last 2026-08-20, 1 meeting) [src: 2026-08-20-vendor-bill-units-per-case-review L598]
- R-115 Deborah wants the system live as soon as possible so USC depends less on individual staff. (first raised 2026-10-05, last 2026-10-05, 1 meeting) [src: 2026-10-05-live-rfq-ifs-pricing-plan L132]
- R-200 A walkthrough video once the app is finished, so staff can learn from it. (first raised 2026-10-29, last 2026-10-29, 1 meeting) [src: 2026-10-29-client-invoice-cost-quantity-inventory-review L300]
- R-212 Deb needs to learn how to make fake (test) client invoices. (first raised 2026-11-03, last 2026-11-03, 1 meeting) [src: 2026-11-03-pack-choice-profitability-confirm-order-demo L455]
- R-291 USC wants to test the full chain from RFQ to client invoice. (first raised 2026-12-07, last 2026-12-07, 1 meeting) [src: 2026-12-07-bill-scans-ifs-pricesmart-update L214]

## Open
- P-012 Most of the changes discussed this week go live in production the next day. (status in open.md)
- P-013 Update the status column on Deborah's Google Sheet as issues are fixed. (status in open.md)
- P-027 Post the copy and paste shortcuts in the WhatsApp group. (status in open.md)
- P-028 Push all the changes after reviewing the last items. (status in open.md)
- P-031 Test the changes once they are pushed. (status in open.md)
- P-040 Test the system this weekend and run more tests of the new behaviour. (status in open.md)
- P-043 Try the system and test RFQs and vendor invoices as much as possible; Deborah agreed at L317. (status in open.md)
- P-045 Upload the fixes for the reported bugs to the production system. (status in open.md)
- P-055 Tell USC when the latest build is pushed so they can check over the weekend. (status in open.md)
- P-058 Upload invoices on the new build and try it out. (status in open.md)
- P-065 Give USC a demo and documents on using each module once the functions are done. (status in open.md)
- P-083 Send the templates, and PriceSmart bills and codes, to the Agility team (recipient inferred). Jp keeps forgetting; matt said to try today (garbled). (status in open.md)
- P-101 Organize two RFQs to run live on Friday. (status in open.md)
- P-111 Send the list of wanted changes for each screen, entered in the report-a-bug screen, as soon as possible. (status in open.md)
- P-112 Take about one hour to list what he wants to see on each screen. (status in open.md)
- P-114 Test with two or three items built from real vendor invoices, as JP asked. (status in open.md)
- P-120 Finish the changes by Friday and tell Deborah on WhatsApp whether the full flow call is Friday or Monday. (status in open.md)
- P-129 Give USC a proper tour of the system tomorrow. (status in open.md)
- P-131 USC will be available to meet tomorrow for the system tour, although JP and Matthew are busy now. (status in open.md)
- P-135 Preet will join the next day's call, since Kaushal is away until next Tuesday. (status in open.md)
- P-136 Test on the USC side with real invoices, working backwards from the invoice to an RFQ, and send feedback. (status in open.md)
- P-140 Test the system today and tomorrow and report on Friday. (status in open.md)
- P-143 Push the discussed changes to master within minutes of the call. (status in open.md)
- P-148 Test the system end to end over the weekend. (status in open.md)
- P-154 Give USC a full end-to-end walkthrough on Friday. (status in open.md)
- P-162 Record the walkthrough video and share it so USC can show it to employees. (status in open.md)
- P-163 Review all her reported bugs and Agility's answers in the report bug section. (status in open.md)
- P-164 Be available for the Friday demo; Jp said that sounds good. (status in open.md)
- P-172 Upload testimonial videos and send them to Nihar. This is a reminder of an earlier ask; Kaushal says JP is mostly free on Saturday 2026-11-07. (status in open.md)
- P-173 Test the new matching on Tuesday and Wednesday after Monday's walkthrough. (status in open.md)
- P-174 Finish the four remaining points today, upload everything tomorrow, and notify USC on the WhatsApp group. (status in open.md)
- P-179 USC tests the uploaded features on Tuesday and Wednesday. (status in open.md)
- P-180 Record the testimonial video, possibly today. (status in open.md)
- P-189 Make the changes discussed in the call during the week. Deborah said it and Kaushal agreed. (status in open.md)
- P-191 Find a real quotation of about 30 to 40 lines for the live test, within the next week or two. (status in open.md)
- P-192 Send a video she is working on for the team, probably on Saturday or Sunday (2026-11-14 or 2026-11-15). The line is garbled. (status in open.md)
- P-208 Tell USC in the WhatsApp group when development and testing are done, then hold a meeting to show the changes. (status in open.md)
- P-215 No meeting on Monday 2026-11-30 while the team works on the system; Preet will let USC know on Tuesday (about what is not stated). (status in open.md)
- P-227 Message JP at 6:30 on 2026-12-02 to say whether the work is done, otherwise text that they can meet another day. Time zone not stated. (status in open.md)
- P-232 Hold a long call the next day for full testing, if the catalog load is done tonight. (status in open.md)
- P-233 Create one RFQ for the live test. (status in open.md)
- P-234 Run more tests on her own and report back to Kaushal. (status in open.md)

## History
- 2026-12-07 D-123 agreed: Kaushal and Deborah agree to a live end-to-end test the next day (2026-12-08), from one RFQ to the client invoice. [src: 2026-12-07-bill-scans-ifs-pricesmart-update L259-262] R-291 raised: USC wants to test the full chain from RFQ to client invoice.
- 2026-11-19 D-111 agreed: USC will start making its quotes in the system instead of Excel, module by module. [src: 2026-11-19-bug-review-go-live-plan L293-294]
- 2026-11-12 D-104 agreed: Go-live follows a successful test with one real quotation. [src: 2026-11-12-ocean-victory-order-stock-po-test L482-483]
- 2026-11-09 D-100 agreed: Agility uploads the new build on 2026-11-10 and USC tests it on Tuesday 2026-11-10 and Wednesday 2026-11-11. [src: 2026-11-09-supplier-bill-matching-test-plan L179-180] D-101 agreed: The next meeting is Thursday morning, 2026-11-12. [src: 2026-11-09-supplier-bill-matching-test-plan L192-193]
- 2026-11-06 D-099 agreed: Deborah does not test over the weekend; she waits for Kaushal to finish on Monday and show everything. [src: 2026-11-06-vendor-invoice-auto-matching-review L182-184]
- 2026-11-03 R-212 raised: Deb needs to learn how to make fake (test) client invoices.
- 2026-10-29 D-091 agreed: The Friday 2026-10-30 demo is moved 30 minutes earlier, to start at 9 o'clock. USC agreed. [src: 2026-10-29-client-invoice-cost-quantity-inventory-review L313-322] R-200 raised: A walkthrough video once the app is finished, so staff can learn from it.
- 2026-10-21 D-082 agreed: USC keeps testing the system before Friday; Agility agreed it helps both sides. [src: 2026-10-21-cost-price-order-flow-walkthrough L135-137]
- 2026-10-12 D-064 agreed: Change requests beyond the list Kaushal noted today go in through the report-a-bug screen. [src: 2026-10-12-test-quote-po-client-invoice-review L589-590]
- 2026-10-05 D-057 agreed: USC and Agility will run two RFQs through the full process live on Friday 2026-10-09. [src: 2026-10-05-live-rfq-ifs-pricing-plan L326-327] D-060 agreed: USC will hold its own RFQ testing until the Friday session while Agility cleans the system; Deborah agreed. [src: 2026-10-05-live-rfq-ifs-pricing-plan L323-324] R-115 raised: Deborah wants the system live as soon as possible so USC depends less on individual staff.
- 2026-08-20 R-019 raised: Deborah wants a status column on her Google Sheet showing which issues are completed.

## Related
