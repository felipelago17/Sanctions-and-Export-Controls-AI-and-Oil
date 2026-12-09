# GPU Loans After the Remote Access Rule (Cosme LLC, 9 Dec 2026)

**Summary.** Orlando Cosme (Cosme LLC) argues that the BIS interim final rule on remote access to advanced chips ties the lawful use, and therefore the collateral value, of a GPU cluster abroad to where it sits and whom it serves. For secured lenders the rule can reach enforcement itself: because the end-use prohibition applies whoever holds the chips, a lender that forecloses on a cluster, or a receiver or buyer that takes it, may be making a regulated reexport or transfer. The article proposes loan, offtake and direct-agreement terms and lists four questions BIS has not answered.

> **Source and verification status.** The article text was supplied by you and read in full. **Not read:** the rule itself (cited as 91 Fed. Reg. 74,970, 19 Nov 2026), the Kirkland alert, the Reuters report on Indonesian financing, or the loan press release; all rule citations and section numbers are the author's. This is one law firm's reading of an interim final rule that is open for comment, not guidance from BIS.

## What the rule covers (per the article)

| Control | Description | Notes |
|---|---|---|
| New end-use control (§ 744.24) | Licence to export, reexport or transfer the most capable AI chips, and servers containing them, with "knowledge" they are destined for a data centre providing, or about to provide, more than 12,000,000 aggregate TPP to or for companies headquartered in China, Macau or another arms-embargoed country, or whose ultimate parent is | Roughly 95 eight-GPU H100/H200 servers (760 GPUs) per Kirkland; measured across "linked data centres" (digital as well as physical links); data centres already serving covered companies above the threshold must be licensed within 90 days, counted by the author as 17 Feb 2027 |
| 2023 end-use control (§ 744.23), retained | No threshold; applies, for example, where a covered company is the direct or indirect purchaser (including through a reseller) or the primary (over 50% of compute) remote end user | A single anchor customer abroad can trigger a licence at any size |
| Destination control (§ 742.6) | Licence to export, reexport or transfer the same items to or within Indonesia, Malaysia, Singapore, Thailand or Brazil, whether or not a covered company is involved | Exclusion where the end user's headquarters or ultimate parent is in the U.S. and monthly reports are filed with BIS; does not lift either end-use control |
| Scope | Controls chips, not computing services; applies to exports from the U.S., reexports and in-country transfers (a change of end use or end user) | The author reads it as likely not covering a cluster that stays in a U.S. data centre even if a covered company rents its compute remotely; the Remote Access Security Act could change that |
| Comment period | BIS accepts comments through 19 Jan 2027 | |

## Consequences for lenders (the author's analysis)

- **Customer identity decides the cluster's legality.** Customer representations, ownership and control disclosure with consent to share with suppliers, lenders and BIS, and notice before changes. A foreign data centre's refusal or inability to provide customer diligence is treated as a red flag presumptively giving "knowledge".
- **"To or for" reaches training and resale.** A customer that trains models for, or resells capacity to, a covered company can bring the cluster within the rule; the operator cannot rely on not asking, as knowledge includes awareness of a high probability and willful avoidance.
- **Changes over time.** A shift from a permitted to a prohibited end use is treated as an in-country transfer needing its own authorisation; a customer acquired by a covered company could trigger it. The operator needs a right to suspend service, and the take-or-pay fee allocation should be agreed in the offtake contract.
- **Enforcement is a regulated event.** A seller proceeding without a licence must tell the buyer that BIS authorisation is required for covered-company use above the threshold; a lender that learns the borrower serves covered companies without a licence should consider the prohibition on financing, storing or transferring an item with knowledge of a violation before funding more. Cure periods and step-in rights should extend while a good-faith licence application is pending.
- **Value effects.** Collateral that can be sold only to licensed or excluded buyers has fewer bidders; the loan should fix the collateral's location and require lender consent to move it.

## Open questions the author says BIS has not answered

1. Whether a lender that repossesses and stores servers abroad without operating them becomes the "end user", making repossession a transfer.
2. The rule has no licence exception for a secured party's enforcement.
3. Whether a change in the borrower's ultimate parent after a foreclosure on pledged equity is a transfer of chips that have not moved.
4. Which party must apply for a licence when the chip owner is not the data-centre operator (also raised for colocation providers).

## Market context (reported by the author)

- Banks lending to an Indonesian neocloud under a facility of up to USD 3.1 billion are reportedly asking whether its chips may lawfully be shipped to and used there; syndication has reportedly stalled (Reuters, via the Jakarta Post, 4 Dec 2026).
- A USD 106 million senior secured loan financing 1,728 GPUs in Finland, fully contracted under one take-or-pay agreement, is cited as a smaller example (October 2026).

## Why it matters

- It is the finance-side companion to the practitioner notes on the rule ([BIS IFR note](2026-11-bis-remote-access-ifr-744-24.md)), and shows how controls on a physical item (chips) can bite on creditors through knowledge and transfer concepts. It also connects to the legislative proposals ([Pillsbury note](2026-12-pillsbury-congress-controls-chinese-compute-chip-manufacturing.md)) and to the CTS view that remote-access rules have gaps ([CTS note](2026-12-cts-us-china-net-assessment-ai-compute.md)).
- The author reports the Remote Access Security Act (H.R. 2683) passed the House on 12 Jan 2026 (369 to 22) and the Senate bill (S. 3519) has had no action since referral in December 2025; both lapse unless enacted before the Congress ends on 3 Jan 2027, though a similar bill may return.

## Relevance to UAE and Gulf compliance functions

- The five destination-control countries named in the article do not include the Gulf states, but the end-use controls apply to any foreign data centre; Gulf sponsors and lenders financing GPU clusters should diligence customer headquarters and ultimate parents, and test customer-contract terms (representations, suspension rights, fee allocation) before closing.
- Lenders to UAE and Saudi AI infrastructure should plan enforcement paths in advance, because a sale or step-in may itself need licence analysis.
- Banks with Asian data-centre exposure may tighten covenants and ask for customer-parentage reporting.

## Contested and unverified items

- The rule's text and section references were not checked.
- The article gives 17 Feb 2027 as the licence deadline by its own count; the CTS paper also uses 17 Feb 2027.
- **Dating:** the article cites the rule at 91 Fed. Reg. 74,970 and says it took effect on 19 Nov 2026; this repository's earlier IFR note uses 16 Nov, which matches the public-inspection copy noted in the DLA Piper commentary; 19 Nov appears to be the Federal Register publication date (not checked).
- The reported Indonesian loan stall and the Finland loan details rely on the author's cited press reports.

## Sources

- Orlando Cosme, "GPU loans after the remote access chips rule", Cosme LLC, 9 Dec 2026 (text supplied by the user): <https://www.cosme.law/insights/gpu-loans-after-the-remote-access-chips-rule/>
- Rule cited by the author: Addressing Remote Access to Advanced Semiconductors, 91 Fed. Reg. 74,970 (19 Nov 2026) (not read)

*Informational only; not legal advice.*
