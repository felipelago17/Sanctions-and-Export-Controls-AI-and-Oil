# US–China Net Assessment in AI Compute (Pilz and Khan, CTS, Dec 2026)

**Summary.** Konstantin Pilz and Saif Khan, in a paper for the Center for Technology & Statecraft (dated 3 Dec 2026), estimate that the US has access to roughly 8 times more AI compute than China, and model how new export controls could widen or narrow that gap to 2030. It is a useful quantitative baseline for the controls discussed elsewhere in this repository (remote access, smuggling, Entity List actions, chip licensing).

> **Source and verification status.** The paper was read through an automated page-text extraction of the PDF, **not read in full**. The first part (executive summary, production and installed-capacity layers, policy options to about p. 43) and pages 44–53 (Pathways E and F, smuggling) were covered. **Later pages, the overall conclusions and Appendices were not read**, and the extraction was not checked against the PDF page by page. Figures are the authors' modelled estimates, mostly medians with wide intervals, not observed data.

## Headline estimates (authors' figures)

| Layer | Estimate |
|---|---|
| Access to compute, US vs China (2026) | about 8x, said to equate to under a year of AI capability lead |
| Chip production | about 73x (US and allied makers sell about 39x more AI chips than Chinese designers in 2026; China about 1.4% of roughly 21M B300-equivalents) |
| Installed capacity | about 11x; US and allies about 85% of global, China about 6.9% (about 12.7% by memory bandwidth) |
| Use | top five US developers about 10x the compute of top five Chinese; ByteDance estimated to rent over half of its compute outside China |
| 2030 access ratio | about 6x with no new controls; about 71x with stronger controls |

Unit: B300e (FP8 performance relative to an Nvidia B300). The authors state the unit simplifies chip differences and ignores software maturity, and that the paper is not a cost-benefit analysis.

## Six pathways to compute, and the modelled controls

A fully Chinese chips; B Chinese logic with imported memory (HBM); C Chinese-designed chips made abroad (e.g. at TSMC); D legally imported US chips; E smuggled chips; F remote access. Examples of proposed options: DUV immersion lithography export ban and tighter servicing rules (A–B); designer certification and a lower transistor threshold (C); stop licensing data-centre AI chips to China (D); location verification, whistleblower rewards (E); extending remote-access controls to US-based compute (F). Scenario production ratios by 2030: 17x (no new controls), 39x (targeted), 260x (comprehensive).

## Smuggling and remote access

- Smuggled data-centre chips are estimated at about 63k B300e (2024), about 190k (2025) and about 180k (2026), with wide intervals; smuggled chips are put at about 38% of China's end-2026 compute.
- Evidence of a 2026 decline: Malaysia's permit regime, rising Blackwell prices, Nvidia halving approved buyers in East and Southeast Asia. Smuggling is thought to continue via Europe and the Middle East.
- On the November 2026 BIS remote-access rule (licence trigger about 12 million TPP, roughly 200–300 B300e; providers serving Chinese customers above threshold need authorisation by 17 Feb 2027), the authors assume it cuts Chinese remote access by only about a fifth because users could shift to US data centres. They list gaps: no coverage of US-based compute, the recommender-system exception, non-Chinese-headquartered customers located in China, H20-type chips controlled only by private letter, and unclear treatment of PaaS and SaaS.
- Options 16 and 17 (US-person licensing, managed services, ending the recommender exception) are estimated to cut Chinese remote access by about two-thirds and about 95% by 2030.

## Why it matters

- It offers a quantified frame for the Megaspeed, Alice Huang and Senate Banking material: smuggling and remote access are the two pathways where enforcement, not rule-writing, decides outcomes.
- The paper names real policy gaps in the BIS remote-access rule that practitioners should expect to see addressed in later rulemaking or legislation (see [BIS remote-access IFR](2026-11-bis-remote-access-ifr-744-24.md)).

## Relevance to UAE and Gulf compliance functions

- The Middle East is estimated at about 340k B300e, 1.6% of world installed compute, mostly in the UAE; the estimate relies on the first 150 MW phase of Stargate UAE with a forecast cut of about 45% for war-related delays (authors' modelling).
- The Middle East is listed among diversion hubs, though the named diversion cases are in Southeast Asia. Gulf operators should expect customer due diligence, end-use and location-verification questions from US suppliers.
- Gulf data-centre providers serving Chinese-headquartered customers should check exposure to the remote-access licence trigger.

## Contested and unverified items

- Rule date: the paper gives 19 Nov 2026 for the remote-access rule; this repository's note uses 16 Nov. A Cosme LLC article of 9 Dec cites the rule as published at 91 Fed. Reg. 74,970 on 19 Nov 2026 (see [Cosme note](2026-12-cosme-gpu-loans-after-remote-access-rule.md)), so 16 Nov is probably the public-inspection date (the DLA Piper briefing is based on the 16 Nov public-inspection copy); not checked against the Federal Register.
- Legislation: the extraction gave inconsistent answers on the MATCH Act (mentioned in one pass, not in the other). A Pillsbury alert of 8 Dec 2026 confirms a MATCH Act on semiconductor manufacturing equipment (see [Pillsbury note](2026-12-pillsbury-congress-controls-chinese-compute-chip-manufacturing.md)); whether the CTS paper cites it remains unconfirmed. The paper cites the Remote Access Security Act, the Chip Security Act and the Senate-passed Stop Stealing Our Chips Act.
- Publication date: the paper says 3 Dec 2026; the file name carries 4 Dec.
- All smuggling and installed-base numbers are modelled estimates.

## Sources

- Pilz and Khan, A US-China Net Assessment in AI Compute (Center for Technology & Statecraft, December 2026): <https://techstatecraft.org/wp-content/uploads/2026/12/A-US-China-Net-Assessment-in-AI-Compute_Pilz-and-Khan_December-2026_2026-12-04_1348-ET.pdf>

*Informational only; not legal advice.*
