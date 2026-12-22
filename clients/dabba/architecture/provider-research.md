# Dabba: India Provider and Rules Research (desk research)

Status: **Proposed**, comparison only · Researched: 2026-12-22 · Basis: DEC-043 (India is the provisional launch country for research) · Owner of facts: what was found about India-specific rules and providers, how reliable it is, and what it means for TD-05, TD-06, TD-07, TD-08.
**Not legal, tax or compliance advice.** Most sources are provider documentation or commercial blogs. Anything marked *verify* must be checked on the official source or with an adviser before it becomes a requirement. No account was opened and no price was invented. The legal entity is still not stated.

## 1. Summary: what changes because of India

| # | Finding | Confidence | Effect |
|---|---|---|---|
| 1 | **Money flow is the biggest risk.** The RBI Payment Aggregator rules say a PA business must not carry out marketplace business (para 10(b)), keep merchant money in an escrow account with a scheduled bank, and settle to merchants as per the PA's agreement. Paying "a third party on the merchant's specific direction" from escrow is allowed only above an annual turnover threshold (₹40 lakh domestic). The rules do not say how a marketplace that collects a monthly advance and pays cooks weekly (after deductions and credits) must be structured. | Medium (read from the RBI text via a summarising tool; *verify*) | New question OQ-104. Affects DEC-031, BR-005, BR-011, M7 |
| 2 | **Split-settlement products exist but have eligibility limits.** Razorpay Route splits and settles to linked sellers, allows deferred settlement and reversals; its page states an eligibility turnover above ₹40 lakh (domestic). Cashfree Easy Split has vendors with KYC, per-vendor settlement schedules and deferred settlement per order. | Medium | TD-06 option A needs this kind of product. Eligibility at launch is unknown |
| 3 | **Food-safety registration of cooks is expected.** FSSAI's advisory says an e-commerce food operator cannot list a seller without a valid FSSAI licence or registration number, and platforms must show it on receipts. Small home kitchens are said to need a basic registration. | Medium (FSSAI advisory quoted, details from blogs; *verify*) | Cook onboarding (M3, OQ-057) and receipts (M7, OQ-091). New question OQ-105 |
| 4 | **GST on food through an e-commerce operator** may fall on the platform under CGST section 9(5) for notified restaurant services. Sources disagree on details. | Low (blogs; *verify with a tax adviser*) | OQ-091, receipts, the revenue model (OQ-034) |
| 5 | **Text messages need DLT registration**: an entity registration, a sender header and registered templates, including for OTP; the brand name must appear in OTP templates. Sources disagree on the category for non-bank OTPs. Registration needs a legal entity. | Medium (vendor guides, mostly 2020 to 2023; *verify*) | TD-07, TD-08, S-6. Go-live dependency on the legal entity (OQ-106) |
| 6 | **Data protection law is phasing in.** The DPDP Rules 2025 were notified in November 2025; most duties on data fiduciaries (consent, notice, retention, erasure) are reported to start about 18 months later, around May 2027. | Medium (secondary guides; *verify against the Gazette*) | OQ-046 and M1-FR-019; plan compliance before the first full year |
| 7 | **Card data:** card credentials must not be stored in the merchant's systems, and RBI restricts storing card-on-file data. | High for the principle | Matches DEC-031 (the platform never stores card details) |
| 8 | **Hosting:** every major provider has India regions (below). No technical difference matters at 2,000 subscribers. | Medium | TD-05 is decided by team skills and credits |

## 2. Payments and payouts (TD-06, S-3 desk part)

### What the RBI text says (summary, *verify*)
Source: RBI Payment Aggregators Master Direction, consolidated 15 Sep 2025 ([RBI](https://rbi.org.in/Scripts/BS_ViewMasDirections.aspx?id=12896)).
- A PA collects from customers for merchants and then settles to them (para 4(i)); a marketplace counts as a merchant of the PA (para 4(e), 4(f)); a PA must not run a marketplace itself (para 10(b)).
- Non-bank PAs keep merchant funds in a separate escrow account with a scheduled commercial bank (para 16(a)). Permitted debits include payments to onboarded merchants, refunds, and, above the turnover threshold, payments to a third party on the merchant's direction.
- Settlement timelines are as agreed in the PA-merchant contract.
- The text does not mention an "advance balance". It allows pre-funding the escrow account.
- Card credentials must not be stored in the merchant's database or server.
**What it means for Dabba (a question, not a conclusion):** Dabba would be a merchant of a PA and the cooks its sellers. The design in DEC-031 (a monthly advance, credits kept as balance, weekly payouts after deductions) must be tested against how a PA will hold and release money. That needs the PA's written answer and an adviser (OQ-104).

### Candidate comparison
| Item | Razorpay (Route, payouts) | Cashfree (Easy Split, payouts) | Others |
|---|---|---|---|
| Split to sellers | Yes: linked accounts, split, deferred settlement, reversals ([Route](https://razorpay.com/docs/payments/route/)) | Yes: vendors with KYC, per-vendor schedule, deferred settlement per order ([Easy Split FAQ and docs](https://www.cashfree.com/docs/payments/split/faq)) | PayU, CCAvenue and others exist (from general knowledge, **not verified here**) |
| Eligibility | Page states annual turnover above ₹40 lakh (domestic), FY25 or FY26 | Not found in this research | Not researched |
| Settlement to sellers | Instant transfers; custom delay possible; weekly payouts not covered on the page | Per-vendor schedule; default shown as T+1 or T+2 (sources differ); instant options exist | Not researched |
| Fees | Not on the page | Collection fee reported by comparison sites; payout fees not found | Not researched |
| Reconciliation file | Not researched | Not researched | |
| Fit with weekly payouts after deductions | Needs a test: weekly schedule, deduction handling and held amounts | Needs a test: same | |
**Proposed shortlist for S-3:** Razorpay and Cashfree (documented marketplace split products), plus one more chosen after the adviser's answer (OQ-104). Selection criteria, in order: can it hold or defer settlement; can it pay weekly after deductions; eligibility at launch turnover; reconciliation report; fees (to read on the provider's own page, not from blogs).
**Proposed fallback (TD-06 B and C):** a bank payout channel or manual transfers from a payout file for the first weeks if split products are not available at launch turnover.

## 3. Text, push and sign-in (TD-07, TD-08, S-4, S-6 desk part)
- **DLT:** Commercial SMS in India, including OTP, goes through the telecom operators' DLT platforms: a principal entity registration, a sender header and registered templates with their ids; OTP templates must carry the brand name ([vendor guide](https://docs.webengage.com/docs/trai-sms-dlt-regulations-india), [Plivo](https://www.plivo.com/docs/sms/concepts/dlt-registration-process)). Whether a non-bank OTP uses the transactional or service-implicit category is **unclear across sources: verify**. Registration needs a legal entity, so text go-live waits on OQ-106.
- **Push:** Firebase Cloud Messaging push is reported as free for unlimited delivery on Android and iOS ([comparison source](https://www.engagelab.com/blog/firebase-cloud-messaging-alternatives)); *verify on Firebase's own page*.
- **Firebase phone sign-in:** reported per-SMS cost and daily limits in India, and delivery complaints from Indian carriers ([forum thread](https://groups.google.com/g/firebase-talk/c/8SU6FSS1wOk)); all unverified. Treat Firebase phone-OTP as a candidate to test, not to assume.
- **Proposed for S-4 and S-6:** test (a) a managed identity service with phone codes, (b) thin sign-in in M1 using a text provider that handles DLT, and (c) FCM for push. Add rate limits and country allow-lists against SMS pumping either way (reported risk).
- **Proposed:** a chat-app business channel stays out (TD-07 option B), as DEC-033 says.

## 4. Hosting (TD-05, D-1 desk part)
| Provider | India regions found | Note |
|---|---|---|
| AWS | Mumbai (2016) and Hyderabad, with Local Zones in Delhi and Kolkata ([AWS](https://aws.amazon.com/local/india)) | Managed PostgreSQL per region: *verify* |
| Azure | Central India (Pune), South India (Chennai), West India (Mumbai), India South Central (Hyderabad, reported GA Aug 2026) ([Microsoft](https://azure.microsoft.com/en-us/blog/global-customer-access-and-additional-services-now-available-for-azure-in-india/)) | Managed PostgreSQL per region: *verify* |
| Google Cloud | Mumbai; a Delhi region is not confirmed by this research ([source](https://www.datacenterknowledge.com/google-alphabet/google-launches-its-first-cloud-data-centers-india)) | *Verify* |
**Result:** each has at least one India region and managed database services; none is better for 2,000 subscribers. **Proposed rule for D-1:** choose by the builders' experience and available credits (OQ-098, OQ-099), in a Mumbai-area region for latency and for keeping data in India; a second region is not needed at launch. No price was gathered; read each provider's calculator with the real size.

## 5. Rules that become requirements (proposals, not added to modules)
| ID | Proposal | Module | Depends on |
|---|---|---|---|
| P-1 | Capture each cook's FSSAI registration or licence number at onboarding, check it before activation, and show it on customer receipts and on her public profile. | M3 (M3-FR-01), M7 (M7-FR-21), M2 | OQ-105 |
| P-2 | Keep the payout design flexible: weekly settlement to cooks through the gateway's split product, or a payout file; hold or defer settlement while a case is contested. | M7 | OQ-104, S-3 |
| P-3 | Record consent and notice for personal data and plan erasure and retention as DPDP requires; breach handling. | M1, M8 | OQ-106, OQ-046 |
| P-4 | Keep GST handling out of the first receipt; decide with the adviser (receipts and the platform's liability). | M7 | OQ-091, OQ-105 |
These stay proposals until you approve them (and an adviser has seen P-1, P-3 and P-4).

## 6. Effect on the open choices
| Choice | After this research |
|---|---|
| TD-06 gateway | Shortlist Razorpay and Cashfree plus one; the deciding facts are OQ-104 (structure), eligibility and weekly payouts. Cannot be finalised from desk research alone; S-3 test-mode run needs accounts (needs your approval) |
| TD-07 text and push | Text needs DLT (legal entity); push through FCM; providers to compare in S-6 |
| TD-08 sign-in | Test both options in S-4; Firebase phone-OTP is only one candidate |
| TD-05 hosting | Any of the three; decide by skills and credits; Mumbai-area region |
| Currency and time zone | Provisional rupee and the Indian time zone for research and test data; the M1 parameters stay Not set until you set them |

## 7. Limits of this research
Secondary sources dominate (comparison sites, vendor blogs). Fees and prices were not found for payouts. RBI text was read through a summarising tool. The 2026 text of the PPI direction (for stored balances) was not read. Nothing here has been checked by an adviser. The research can be re-run with official pages once you name a gateway or provide an adviser.
