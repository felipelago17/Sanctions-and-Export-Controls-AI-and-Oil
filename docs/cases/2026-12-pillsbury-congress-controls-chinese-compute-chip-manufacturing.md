# Pillsbury Alert: Congress Considers Controls on Chinese Access to U.S. Compute and Chip Manufacturing (8 Dec 2026)

**Summary.** A Pillsbury client alert (Evan Turgeon and Matthew R. Rabinowitz, 8 Dec 2026) says current U.S. law generally does not stop Chinese entities renting compute from providers located in the United States, and that three bills under discussion for the FY2027 NDAA would change that: the Remote Access Security Act (RASA), the AI OVERWATCH Act and the MATCH Act. The alert sets out what each would do and recommends steps for cloud providers, GPU-rental businesses, resellers, equipment suppliers and cloud customers.

> **Source and verification status.** Read through an automated extraction of the Pillsbury PDF (page references from the extraction) and cross-checked against a summary you pasted, which was itself a model-generated summary of the same alert and not the article text. **The PDF was not read page by page**, and the bills' texts, the Senate NDAA text (S. 4784) and Senate Amendment 6211 were not read. Descriptions of the bills are Pillsbury's. This is a law-firm alert, not legal advice.

## The three proposals (as described by Pillsbury)

| Bill | What it would do | Key variants |
|---|---|---|
| **RASA** | Give Commerce/BIS express authority over foreign persons' remote access to items subject to the EAR, comparable to its authority over exports, reexports and in-country transfers | House version (amends the Export Control Reform Act of 2018; triggered by a Commerce determination of serious risk) is the broadest. Senate standalone version is narrower (selected countries; AI training, cyber operations, surveillance). Senate NDAA amendment targets interconnected computing capacity allocated to one cloud customer above a Commerce-set threshold, and certain software designed mainly for offensive cyber or surveillance |
| **AI OVERWATCH Act** | Tighten licensing and oversight of advanced-chip exports, reexports and transfers | Standalone Senate bill: no licences for the most capable chips; certifications about military, intelligence, surveillance and cyber end use and about U.S. leadership and domestic availability. Senate NDAA amendment: licence applicants must perform strong customer due diligence against unauthorised remote access and identify remote end users in specified countries (including China) or with an ultimate parent headquartered there |
| **MATCH Act** | Restrict China's ability to make advanced chips | Presumption of denial for specified semiconductor manufacturing equipment (DUV immersion lithography, cryogenic etch) and servicing; Entity-List-style controls on facilities tied to CXMT, Hua Hong, Huawei, SMIC and YMTC; Senate NDAA version asks allies to align within 150 days of enactment, failing which U.S. controls could reach specified foreign-produced items, with exceptions and waivers |

**Covered parties under the Senate NDAA RASA language:** governments of China (including Hong Kong and Macau), Russia, Iran and North Korea; entities located or headquartered there or with an ultimate parent headquartered there; and Entity List parties. Server location is only one factor; a Singapore customer with a Chinese ultimate parent could be covered.

## Status (per the alert)

- RASA passed the House in January 2026 by 369 to 22.
- OVERWATCH and MATCH advanced in the House Foreign Affairs Committee with bipartisan support; no floor votes reported.
- Senators filed NDAA amendments incorporating OVERWATCH and MATCH; senators from both parties jointly filed Senate Amendment 6211 for RASA provisions.
- The chairs of the House Foreign Affairs, China Select and Intelligence committees called for including all three in the FY2027 NDAA; the White House reportedly gave technical assistance on MATCH and OVERWATCH and sought an OVERWATCH provision restricting remote access to certain chips.
- Final content remains uncertain.

## Practical consequences flagged

- Cloud providers, GPU renters, resellers and marketplaces would need to trace who receives access and how much capacity each user gets, including through intermediaries, and might have to restrict or suspend service if they cannot establish authorisation.
- Cloud customers letting China-based subsidiaries or contractors use their GPUs could face information requests and service limits.
- Hardware and equipment suppliers could face screening, testing and certification duties, and servicing limits could disrupt installed-base support revenue.
- Recommended steps: map obligations and exposure; map who receives access (locations, headquarters, ultimate parents, downstream users); test ability to measure capacity allocations; review contracts (information rights, suspension rights, licensing-delay allocation); keep records of diligence and authorisation decisions in line with BIS KYC expectations.

## Why it matters

- This is the legislative counterpart to the November BIS interim final rule on remote access ([BIS IFR note](2026-11-bis-remote-access-ifr-744-24.md)) and answers the gaps the CTS paper identified, notably U.S.-based compute and ultimate-parent coverage ([CTS net assessment](2026-12-cts-us-china-net-assessment-ai-compute.md)). It also resolves the MATCH Act question left open in that note: Pillsbury confirms it as an SME-focused bill.
- The enforcement context is in the [Senate Banking hearing note](2026-12-senate-banking-huang-export-controls-hearing.md), the [SDNY indictment note](2026-12-sdny-superseding-indictment-shao-megaspeed.md) and Nvidia's [location-verification programme](2026-12-nvidia-compliance-overhaul-fleet-intelligence.md).

## Relevance to UAE and Gulf compliance functions

- Gulf operators and their customers should check whether any customer has a Chinese ultimate parent: coverage turns on parentage, not server location, and "Singapore-style" regional vehicles are the example given.
- Gulf data centres that rent U.S.-origin GPU capacity may be asked by U.S. suppliers for downstream user information as part of licence applications; contracts should give them the right to obtain it and to suspend service.
- ADNOC-group procurement of Chinese-made robots and equipment is not covered by these bills directly, but SME servicing rules show the direction of travel on "servicing" as a controlled activity.

## Contested and unverified items

- Final text, thresholds and whether any of the three bills enter the final FY2027 NDAA.
- Details of the Senate NDAA amendment numbers and bill identifiers rely on the extraction of the alert.
- The pasted summary and the extraction agree on substance but the pasted text omitted the dates and Senate identifiers.

## Sources

- Pillsbury Winthrop Shaw Pittman LLP, "Beyond Chip Exports: Congress Considers Controls on Chinese Access to U.S. Compute and Chip Manufacturing", 8 Dec 2026: <https://www.pillsburylaw.com/print/v2/content/1078336/congress-controls-chinese-compute-chip-manufacturing.pdf>

*Informational only; not legal advice.*
