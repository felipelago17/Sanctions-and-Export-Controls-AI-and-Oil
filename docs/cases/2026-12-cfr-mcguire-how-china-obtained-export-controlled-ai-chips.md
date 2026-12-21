# CFR Analysis: How China Obtained Billions of Dollars of Export-Controlled AI Chips, and How to Stop It (17 Dec 2026)

**Summary.** Chris McGuire, a Council on Foreign Relations senior fellow, argues that the May 2025 decision not to enforce the January 2025 anti-smuggling rules let large volumes of AI chips flow to Southeast Asia and onward to China, and that the November 2026 BIS rule helps but leaves gaps. The page shows "Updated December 17, 2026". The figures below are the author's, from Taiwanese and Chinese trade data; I have not checked them against the underlying data.

> **Source and verification status.** Upgraded from the full article text supplied by the user (the five figures and charts themselves were not in the text and were not seen). Think-tank analysis written as policy advocacy, not an official source; CFR takes no institutional position. Not legal advice.

## Timeline given by the author

| Date | Event |
|---|---|
| 7 Oct 2022 | First AI chip controls; licences for 21 arms-embargo countries, but not for Chinese firms' foreign subsidiaries |
| 17 Oct 2023 | Licence requirement extended to 25 more countries (46 in total, mostly Central Asia and the Middle East, not most of Southeast Asia) and to all China-headquartered companies worldwide; exporters judged whether a buyer was a shell, so no licence was needed absent knowledge |
| 13 Jan 2025 | Tighter rules: licences for orders of 1,700 H100-equivalents or more (about 450 top Blackwell chips) to most countries unless the buyer was a vetted trusted company; pre-shipment notice for 200 to 1,700; fab whitelisting. Due to apply 15 May 2025 |
| 13 May 2025 | Commerce said it would not enforce those rules, two days before they were due to apply |
| 16 Nov 2026 | Commerce formally rescinded them and issued replacement controls. Between May 2025 and November 2026 the January rules stayed in the regulations unenforced, leaving the 2023 controls operative |
| 8 Dec 2026 | DOJ indictment of a Chinese executive acting for Megaspeed, which the article says alleges some chips were also smuggled via Japan (see the [indictment note](2026-12-sdny-superseding-indictment-shao-megaspeed.md)) |

## Figures asserted (author's analysis of trade data)

- China's import data records over USD 31 billion more Taiwan-origin AI chips than Taiwan reports exporting to China over two years (over USD 52 billion since 2023). The author reads the gap as a minimum for smuggling because China records imports by country of origin, so chips routed via third countries appear in Chinese but not Taiwanese data. The proxy is Taiwan's exports under HS codes 8471.50 and 8471.80 (up 49-fold from USD 5.8 billion in 2020 to USD 285.4 billion in 2026 to November), which also cover traditional servers and workstations; he says Nvidia data-centre revenue tracks them closely.
- Taiwan's reported direct AI chip exports to China: USD 4.5 billion in 2025 (2.5% of exports) and USD 1.7 billion in 2026 to November (0.7%); China's recorded Taiwan-origin imports: USD 22.1 billion (2025) and USD 15.5 billion (2026 to October).
- Taiwan exported over USD 74 billion of AI chips to Southeast Asia in 2025 to 2026; over 80% of its cumulative 2020 to 2026 total to Singapore, Malaysia, Thailand and Indonesia came in those two years. Of non-US exports, Southeast Asia's share rose from 7% (2021) to 45.5% and China's fell from 35% to 1.9%. Since 2020 the US took 64% (USD 338 billion of 526 billion), then Singapore (37.7), Malaysia (28.9), Thailand (20.8), China sixth (16.6, mostly China-specific chips before October 2023 and the April 2025 H20 ban) and Indonesia tenth (4.9); the EU in total USD 37 billion.
- Caveats the author gives: Southeast Asia is also an assembly hub, Singapore is a logistics hub that re-exported many chips (reportedly many back to Taiwan), and some chips went to US company data centres there (Microsoft and Oracle named). Malaysia's about 1.5 GW of AI compute (per CNAS) implies about USD 45 billion of chips at USD 30 billion per GW.
- Megaspeed figures differ by outlet: USD 4.8 billion received (NYT), USD 7.5 billion for affiliates (The Information), USD 13.3 billion in contracts (Reuters).
- DayOne (Singapore-headquartered, spun out of China-based GDS in 2025) reports in an SEC filing 962 MW of capacity, 789 MW in Malaysia, about 70% of revenue from ByteDance and customers including companies the Department of War designates as Chinese military companies; the author says a photographed DayOne facility matches a building the New York Times tied to Megaspeed. Aivres (US subsidiary of Inspur, on the Entity List) is described as a main server supplier to Megaspeed, with Nvidia shipping it large quantities of chips.

## Channels described

1. **Buying:** Chinese shell companies in countries without licence requirements bought chips and shipped them to China; foreign subsidiaries were outside the 2022 rules.
2. **Renting:** lawful remote access to data centres in Southeast Asia, Europe and the US.
3. **Fabrication:** possible use of non-Chinese foundries (TSMC, Samsung) by shell companies.

## November 2026 BIS rule, as described

Licences for AI chip exports to Singapore, Malaysia, Thailand, Indonesia and Brazil (US companies exempt but must report); a bar on any data centre outside the US giving a Chinese company access above 12 million aggregate total processing power (about 800 H100s or 200 B300s), applying to chips already installed abroad; the article says the rule states that existing controls always barred data centres from serving over 50% of compute to Chinese end users, which could support retrospective enforcement; a reporting carve-out for non-generative commercial recommender systems; licences for non-trusted companies making AI chips at non-Chinese fabs, and for Chinese firms at 16nm or more advanced at TSMC. See the [remote access rule note](2026-11-bis-remote-access-ifr-744-24.md) and the [Commerce-DOJ Megaspeed note](2026-11-commerce-doj-megaspeed-joint-statement.md); check the rule text itself for exact scope.

## Author's forward-looking warnings

He expects Megaspeed-type operators, with no US or allied customers, to sell hardware, divert chips to China or keep serving Chinese customers illegally, so smuggling could rise in the coming months, and notes smuggling can move to countries with no licence requirement (Japan appears in the indictment).

## Recommendations (author's)

Bar Chinese companies from buying or renting AI chips in the US; licences for exports to all but trusted firms, or at least large orders; enforcement against Southeast Asian data centres serving Chinese clients; quarterly reporting to Congress of AI, semiconductor and equipment licences, citing non-enforcement and heavy reliance on Nvidia as having caused bipartisan anger; higher corporate liability, a stricter knowledge standard and sanctions-style enforcement including automatic blocking of subsidiaries; tighter semiconductor equipment controls (not updated since December 2024; allied servicing parity) and high-bandwidth memory controls extended to devices containing such memory with sales limited to whitelisted buyers. He also says Chinese companies can still legally buy and rent AI chips in the US, and that Alibaba is reported to pay billions for access to US data centres. He argues the pending AI OVERWATCH, Chip Security and MATCH Acts do not fully close the gaps (see the [S. 6088 note](2026-12-senate-s6088-export-controls-modernization-act.md)).

## Relevance to UAE and Gulf compliance functions

- Data centres and cloud providers serving Chinese-owned customers face the remote-access theory of liability, not just physical shipments; review customer-ownership screening and aggregate-compute monitoring.
- Diversion red flags: newly formed intermediaries, mismatch between buyer scale and facility capacity, ties to listed server suppliers.
- The proposed move to a sanctions-style knowledge standard and subsidiary blocking would raise exposure for operators relying on contractual assurances.

## Contested and unverified items

- All trade-data comparisons and the Megaspeed figures (author's or outlets' estimates; the gap may include data-definition differences).
- The article's account of the November rule against the Federal Register text, including the 50% statement and the exact 12 million threshold.
- The Japan smuggling allegation, which comes from the author's reading of the indictment.
- Whether any recommendation is adopted; none is law.

## Sources

- Chris McGuire, "How China Obtained Billions of Dollars of Export-Controlled AI Chips and How to Stop It", Council on Foreign Relations, updated 17 Dec 2026, at cfr.org/articles/how-china-obtained-billions-of-dollars-of-export-controlled-ai-chips-and-how-to-stop-it (full text supplied by the user; originally accessed through a summarising tool). The page carries a photo caption and a dated 17 Dec update stamp..

*Informational only; not legal advice.*
