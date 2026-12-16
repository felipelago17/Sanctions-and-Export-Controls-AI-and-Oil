# Oracle's $13.3 Billion Refundable Prepayments and the BIS Remote Access Rule (Dec 2026)

**Summary.** Oracle's Form 10-Q for the quarter ended 30 November 2026 shows $13.3 billion of customer prepayments that "will be refunded" because of actions Oracle took under U.S. regulatory requirements published in November 2026 ($6.5 billion current, $6.8 billion non-current). The press and Oracle's CFO link the matter to the BIS interim final rule "Addressing Remote Access to Advanced Semiconductors" (§ 744.24, effective 19 November 2026), but the filing itself does not name the rule or the customers.

> **Source and verification status.** Reviewed on 16 December 2026 against the first 100,000 characters of the 10-Q on SEC EDGAR (read through a summarising fetch tool, not line by line; risk factors not reached), Oracle's 14 December earnings release, Reuters and other press reports, and law-firm alerts on the rule (Akin, Morrison Foerster, Steptoe, Greenberg Traurig, Wilson Sonsini). The earnings-call transcript and the rule text were not read. Based on a user-supplied briefing report, corrected where public sources differ. Not legal advice.

## Verified facts

| Item | Finding | Basis |
|---|---|---|
| Refundable prepayments | $6.5 billion in other current liabilities and $6.8 billion in other non-current liabilities at 30 Nov 2026; total $13.3 billion is our arithmetic | 10-Q note |
| Stated cause | Refunds follow "actions that we have taken" under "U.S. regulatory requirements published in November 2026"; no rule, customer or contract is named | 10-Q note |
| Net prepayments | $11.9 billion of net prepayments with a significant financing component in 1H FY27, none a year earlier | 10-Q |
| Cash and securities | $34.7 billion at 30 Nov 2026 | 10-Q |
| RPO | $638 billion, up $115 billion year on year but down from $664 billion at the end of the prior quarter, despite $42 billion of new contracts; the 10-Q's RPO discussion does not mention removed contracts | Earnings release; Reuters; 10-Q |
| Management comment | CFO told reporters the RPO figure reflected new contracts, revenue recognition and removal of some contracts tied to the Commerce Department rule | Reuters, CNBC (via press) |
| 10-Q date | Filed 15 December 2026 (a day after the earnings release), per press; the fetched page showed no filing date | Press |
| The rule | New § 744.24 end-use control: licence needed for advanced computing items (3A090, 4A090, .z items) where there is knowledge they will go to a data centre providing more than 12 million aggregate TPP to or for companies headquartered, or with an ultimate parent, in Country Group D:5 or Macau; effective on publication 19 November 2026; comments due 19 January 2027; existing arrangements have 90 days (to about 17 February 2027) | Law-firm alerts |
| Other rule elements | Licence requirements for Indonesia, Malaysia, Singapore, Thailand and Brazil (case-by-case), with an exclusion for U.S.-headquartered end users and monthly reports under new § 743.10; KYC expectations with presumed knowledge if information is refused; narrower foundry and OSAT pathways | Akin Gump |

## Corrections and gaps in the briefing report

1. **The ByteDance and Malaysia link is not supported.** The report says press (including the Financial Times) tied the refunds to ByteDance and Malaysian capacity. I found no source doing so. The FT reported on 4 November, before the rule, that Oracle cancelled a roughly $7 billion, five-year lease giving Tencent access to about 100,000 chips in Southeast Asia after U.S. government concerns; ByteDance's reported Malaysian access runs through another operator, Aolani Cloud, and trade press says Oracle still has major ByteDance contracts. Oracle named no customers. Any link between the refunds and specific customers is speculation.
2. **Causation is overstated.** The report calls the $13.3 billion a "direct, quantifiable consequence" of the rule. The filing says only that refunds follow Oracle's actions under U.S. regulatory requirements published in November; the amount tied to the rule, versus pre-rule actions such as the Tencent cancellation, is not disclosed, and RPO removed and refunds are different measures.
3. **UAE treatment omitted.** The rule keeps a UAE licence requirement but with a presumption of approval, except for approved UAE entities listed in supplement no. 8 to part 740 (Akin Gump). This matters to Gulf readers.
4. **"Replaced in full" is only as stated by management.** Press reports say the CFO said most of the removed value was replaced in the quarter on similar or better terms; the further statement that the rest was replaced in early December and that no further material RPO adjustment is expected was not confirmed from a transcript.
5. **Minor points not verified:** the exact scope "3A090 (other than .c)", the BIS FAQ update date of 1 December, and the statement that refunds were not mentioned on the call.
6. **Missing context:** $42 billion of new contracts in the quarter; that the 10-Q names no rule; the first report under § 743.10 was due 1 December; BIS comment topics; the Remote Access Security Act still pending in Congress (see the Congress repository note).

## Why it matters

The filing quantifies how a hardware-based export control reaches cloud contracts: a provider with prepaid capacity for customers linked to D:5 or Macau parents faces refund liabilities, RPO removal and re-contracting risk. Prepayment structures turn licensing risk into balance-sheet exposure.

## Relevance to UAE and Gulf compliance functions

- UAE data-centre operators and customers should check the presumption-of-approval treatment and the supplement no. 8 approved-entity list, and whether any customer has a D:5 or Macau parent that could trigger § 744.24 even where the site is in the UAE.
- Contracts should address change-in-law, refund and termination mechanics for licence-dependent capacity, and ownership information that suppliers can pass to exporters to avoid presumed knowledge.
- Compare with Nvidia's ownership-retention model in the sibling case note: both shift control from customer assurances to supplier-side visibility.

## Contested and unverified items

- Which customers and contracts the refunds relate to, and how much of the $13.3 billion arises from the rule.
- Whether the 10-Q risk factors say more about export controls (not reached).
- The final form of the rule after the comment period.

## Sources

- Oracle Corporation, Form 10-Q for the quarter ended 30 November 2026 (SEC EDGAR, orcl-20261130.htm).
- Oracle, Q2 FY27 earnings release, 14 December 2026: https://investor.oracle.com/investor-news/news-details/2026/Oracle-announces-Strong-Q2-Results-beating-revenue-guidance-by-nearly-1-billion
- Reuters, "Oracle's contracted backlog falls despite $42 billion in new deals", 14 December 2026 (via srnnews.com).
- Akin, alert on the BIS interim final rule, 20 November 2026: https://www.akingump.com/en/insights/alerts/bis-issues-interim-final-rule-restricting-remote-access-to-advanced-semiconductors-adding-five-countries-to-advanced-computing-license-requirements-and-formally-rescinding-ai-diffusion-rule
- Morrison Foerster, 19 November 2026: https://www.mofo.com/resources/insights/261119-bis-issues-interim-final-rule
- Financial Times report on the Tencent cancellation, 4 November 2026 (via Network World, Data Center Dynamics, TNW).
- User-supplied briefing report, "Oracle's $13.3 Billion Customer Prepayment Refunds", 16 December 2026.
- Related notes: [BIS remote access rule](2026-11-bis-remote-access-ifr-744-24.md), [GPU loans after the rule](2026-12-cosme-gpu-loans-after-remote-access-rule.md).

*Informational only; not legal advice.*
