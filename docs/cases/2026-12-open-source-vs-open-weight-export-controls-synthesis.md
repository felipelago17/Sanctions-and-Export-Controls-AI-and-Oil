# Open-Source vs Open-Weight AI: Export Controls, Privacy and Cybersecurity Synthesis (Dec 2026)

**Summary.** A user-supplied 10-page research synthesis (revision 1, 16 December 2026) argues that U.S. export controls treat published open-weight models as published information (15 C.F.R. § 734.7), that the abandoned ECCN 4E091 approach only ever targeted closed weights, and that policy has moved to compute access, procurement, download identification and testing. This note records its main propositions and the result of checking them against public sources on 16 December 2026.

> **Source and verification status.** The synthesis is itself a secondary document and says that several items were read through search extracts. For this note I re-checked its legislative, Chinese-draft and UK AISI items against committee pages, press reports and the AISI site (read through search extracts and a summarising fetch tool, not in full). **Not re-checked:** the licence thresholds in its Table 2, the Sheppard Mullin figures, S. 5105 / H.R. 9914, the China FIREWALL Act, the ACSC guidance, the EDPB opinion, MBZUAI's K2 claims, and the Law Reform Institute and Lawfare papers. Not legal advice.

## Main propositions in the synthesis

1. **Terminology.** Almost no frontier model is open-source under the OSI Open Source AI Definition 1.0; most are open-weight with revenue, user or hosted-service conditions. The EU AI Act's open-source relief is a separate test and does not cover systemic-risk models.
2. **Export controls.** The January 2025 Diffusion Framework carved out published models; it was never enforced and was rescinded in November 2026 along with ECCN 4E091 (see the [remote access rule note](2026-11-bis-remote-access-ifr-744-24.md)). Controls now sit on chips, remote access and end use.
3. **Hosted versus distributed.** A directive can reach a hosted model whose developer keeps access control (the June 2026 Anthropic directive, see the [Fable and Mythos note](2026-06-anthropic-fable-mythos-deemed-export.md)) but cannot recall published copies. The synthesis relies on Khawam's marginal-risk paper for that point. Its correction that Anthropic's statement page does not say the directive was lifted after added safeguards is consistent with the earlier note.
4. **Policy has shifted to adoption and access.** Congressional work targets use of PRC models in sensitive settings and identification of downloaders rather than weight exports.
5. **Reciprocal controls.** China's October 2026 draft would restrict future frontier-scale releases but exempt technology already public.
6. **Deployer-side risk.** Security and privacy guidance (ACSC, Mandiant, EDPB Opinion 28/2024) treats open-weight adoption as a supply-chain and data-protection problem.

## Verification results

| Item | Result |
|---|---|
| House joint report "Beijing's AI Playbook", 20 Nov 2026 | **Confirmed.** Issued by the House Homeland Security Committee and the Select Committee on the CCP after an inquiry opened 29 April 2026; about 50 pages and 12 recommendations, including keeping PRC-developed open-weight models out of federal systems, federal contract work and high-risk critical infrastructure and a national U.S. open-weight initiative. The report names Airbnb, DoorDash and Anysphere as examples |
| TRACE Act | **Confirmed, with detail the synthesis lacks.** Introduced 9 December 2026 as H.R. 11301 by a bipartisan pair of House members. Reports describe know-your-customer duties for platforms hosting covered models (including uploads and downloads), thresholds set by Commerce, and per-transfer records including IP address. Penalty figures and the definition of a Chinese model remain unclear in the coverage; the introduced text (a PDF draft dated 7 December was linked in press) was not read |
| SAFE AI Act | **Omitted by the synthesis.** A discussion draft around 2 December 2026 would require pre-release safety evaluations for models trained with at least 10^26 operations; not introduced as a bill |
| Open-Source AI Leadership Act, H.R. 10152 | **Confirmed in part.** Introduced around the start of September 2026; directs Commerce to identify barriers to adopting U.S. open-weight models and compile adoption data against Chinese ones. The "advanced by subcommittee" detail was not confirmed |
| China draft catalogue | **Confirmed.** MOFCOM and MOST Announcement No. 48 of 2026, 16 October 2026: 40 technologies, 23 AI-related, consultation to 15 November. Press says public-domain and already-open-source technology is exempt and API, app or SaaS access is not an export. **Detail missing from the synthesis:** an interim pre-export registration requirement was reported as effective from 16 October. The 10^26 FLOP and two-trillion-parameter thresholds are from press summaries; whether a final text followed consultation was not checked |
| UK AISI, 17 July 2026 | **Confirmed.** GLM-5.2 and DeepSeek V4-Pro perform like closed models released about 4 to 7 months earlier, narrower than the 6 to 10 months seen in 2025; open release of dangerous capabilities creates a persistent, irreversible risk |
| UK AISI / CAISI on Kimi K3 | **Confirmed.** The preliminary July evaluation found Kimi K3 significantly below leading U.S. frontier models on cyber |

## Gap in the synthesis: later AISI result

The synthesis concludes that the best open-weight models remain below the U.S. frontier on cyber. AISI has since published a post stating that Kimi K3.1 Pro matches Claude Mythos 5 on its new cyber ranges, the first open-weight model at that level; AISI notes that Mythos 5 is not Anthropic's most capable model and marks the closed-weight frontier of June 2026, and that neither model completed its hardest range. I did not establish the post's date. This narrows the synthesis's "still below the frontier" conclusion.

## Why it matters

For compliance teams the practical risk is shifting from export licensing of weights to deployer-side obligations: procurement exclusions, possible download identification duties, provenance and supply-chain controls, and data-protection analysis of models trained on opaque data.

## Relevance to UAE and Gulf compliance functions

- Gulf entities building on Qwen, DeepSeek, Kimi or GLM derivatives face supply-side risk if China restricts future frontier releases, and procurement risk if U.S. partners adopt provenance or exclusion standards.
- MBZUAI's reported fully open K2 releases are developer claims and have not been checked against the OSI definition.
- Internal AI policies should cover approved model sources, hash verification, sandboxed first loading, and documentation of training-data provenance for privacy assessments.

## Contested and unverified items

- TRACE Act scope, penalties and definition of covered model until the introduced text is read.
- China draft thresholds and whether a final text exists.
- Licence thresholds for DeepSeek, Qwen, Mistral and Kimi.
- Date and detail of the AISI Kimi K3.1 Pro post.

## Sources

- User-supplied synthesis, "Open-Source vs Open-Weight AI Models" (rev. 1, 16 December 2026).
- House Homeland Security Committee, joint investigation announcement, 29 April 2026: https://homeland.house.gov/2026/04/29/chairmen-garbarino-moolenaar-announce-joint-investigation-into-national-security-risks-posed-by-prc-ai-models/
- The Record, report on the joint House report: https://therecord.media/chinese-open-weight-ai-use-by-us-companies-house-investigation
- The New Stack, 11 December 2026: https://thenewstack.io/trace-act-chinese-open-weight/
- Crypto Briefing on the TRACE Act and SAFE AI Act: https://cryptobriefing.com/fire-warns-safe-ai-trace-acts-open-source/
- UK AISI, "How Far Behind the Frontier are Leading Open Weight Models on Cyber?": https://aisi.gov.uk/blog/how-far-behind-the-frontier-are-leading-open-weight-models-on-cyber
- UK AISI, Kimi K3.1 Pro post: https://aisi.gov.uk/blog/kimi-k3-1-pro-performs-comparably-to-claude-mythos-5-on-our-new-cyber-ranges
- NIST, UK AISI and CAISI assessment of Kimi K3: https://www.nist.gov/news-events/news/2026/07/uk-aisi-caisi-preliminary-assessment-kimi-k3s-cyber-capabilities
- Press on China's Announcement No. 48 of 2026 (Crypto Briefing, EqualOcean, Let's Data Science).

*Informational only; not legal advice.*
