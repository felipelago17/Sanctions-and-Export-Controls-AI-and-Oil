# Export Controls Modernization Act (S. 6088) — practitioner section-by-section review (30 Dec 2026)

The Export Controls Modernization Act (ECMA) combines the AI OVERWATCH, Chip Security, MATCH, BLADE and ECRA Penalty Increase Acts with provisions from the Remote Access Security Act. This note records a law-firm alert of 30 December 2026 that reads the combined text section by section, giving the first detailed view in this repository of the thresholds, definitions and deadlines. It supplements the earlier notes on the bill's passage and on the President's decision not to sign.

> **Source and verification status.** Client alert dated 30 Dec 2026 by Kay C. Georgi, Christopher H. Skinner, Megan Barnhill and Maya S. Cohen, titled as a warning that Congress passed new controls with extraterritorial reach and quadrupled fines. Link supplied by the user: <https://ecomms.afslaw.com/cv/3284e7584d224ddb95df6f5c06e1b5cacb8b3004>; full text supplied by the user. The firm name is not in the pasted text; the domain suggests Arent Fox Schiff (inferred, unconfirmed). **Tier 3 (law-firm commentary).** The enrolled bill text was not seen, so every provision below is the authors' reading. Dates are the authors' calendar computations from an assumed enactment on 2 January 2027, not adjusted for weekends or holidays.

## Status as stated by the authors

- Passed the Senate (20 Dec, unanimous consent) and the House (21 Dec, 331 to 0).
- The authors say the President has stated he will neither sign nor veto, so the Act comes into effect on **2 January 2027**. Press reports read earlier gave 1 January as the deadline; the one-day difference is unresolved here. Enactment itself was not confirmed in any source read.

## Section 2 — licensing of chips and cloud access

- A licence is required to export, reexport or transfer in-country a "covered" or "restricted" integrated circuit to any entity in, headquartered in, or ultimately owned from a Group D:5 country (including China, Hong Kong and Macau). The authors note no general licences, and that the Act is silent on licence exceptions.
- Covered ICs: ECCN 3A090 items or functional equivalents, plus a new category defined by memory and interconnect bandwidth (the authors quote DRAM bandwidth of 1,400 GB/s, interconnect of 1,100 GB/s, or a combined 1,700 GB/s), which can capture chips with lower processing performance when paired with high-bandwidth memory. Chips not designed or marketed for data-centre use, and CPUs, are excluded.
- BIS may not loosen these controls for 18 months (to mid-2028), and then only after consulting State, Defense and Energy and Congress and finding no adverse national security impact.

| Item | Destination | Review policy (per authors) |
|---|---|---|
| Restricted IC | Entity located in a country of concern | Mandatory denial |
| Restricted IC | Entity elsewhere that is, or has a parent that is, a Section 1260H Chinese military company | Mandatory denial (a hook not tied to location) |
| Restricted IC | Entity elsewhere headquartered in, or ultimately owned from, a country of concern | Presumption of denial |
| Covered IC | Same | Presumption of denial |

- **Congressional pre-notification:** at least 15 days before approving a licence for such an entity, BIS must send Congress the application and proposed licence plus a certification, including that US supply is sufficient, foundry capacity will not be diverted from US customers, and shipments to China and Macau will not exceed 50% of total shipments for US end use. The authors expect this to turn a presumption of denial into a practical denial.
- **Cloud access:** BIS has 60 days to issue final rules requiring a licence for network access (internet or cloud) to covered or restricted ICs above a compute threshold BIS will set, regardless of whether access is purposeful, knowing, reckless or negligent. The authors see this as statutory backing for the existing remote-access rule, which may need adjustment to the new wording. See the separate note on the BIS remote-access interim final rule.

## Section 3 — alignment of semiconductor equipment controls

- Directs BIS and State to seek allied "country-wide" controls on key chokepoint equipment sold to "covered facilities" in "covered nations" (North Korea, China, Russia, Iran, per 10 U.S.C. § 4872(f)), a narrower set than D:5.
- Required inclusions include all immersion DUV lithography meeting ECCN 3B993.f.1 parameters (as in effect 1 Jan 2026), items in ECCN 3B001 or 3B002, advanced through-silicon-via tools and advanced hybrid and thermocompression bonding equipment. Dry DUV machines are excluded.
- The "applicable item" definition reaches US-origin items, direct products of US software or technology, foreign items with more than zero de minimis US content, and items containing ICs presumed made with US-controlled technology. The authors say this allows BIS to write a foreign direct product rule broader than the current Russia-military one, and note BIS need not use that reach.
- "Servicing" is defined broadly (in person or remote, including software or firmware updates, training and troubleshooting). The authors flag a US licence requirement for servicing as the most substantial expansion, because it can reach acts that are not exports of items.

| Authors' computed date | Step |
|---|---|
| 2 Apr 2027 (90 days) | BIS and State list key chokepoint equipment and covered facilities; allied talks begin |
| 2 May 2027 (120 days) | Diplomatic engagement report to committees |
| 1 Jun 2027 (150 days) | Certification per ally (harmonised or not); BIS regulations on US-made equipment, servicing licences and facility restrictions |
| By 30 Aug 2027 | Optional one-time 90-day waiver, not usable to let allies avoid harmonisation |
| On a "not harmonised" certification | BIS rules asserting US jurisdiction over that ally's equipment bound for covered facilities, and letters to producers' chief executives on ECRA penalties |
| 2 Jan 2032 | Section 3 ceases to have effect; reviews repeat annually until then |

## Section 4 — chip security

- Within one year, BIS must require a "chip security mechanism" on covered ICs exported or transferred abroad, using techniques feasible at enactment and tailorable by region or party. Listed examples: periodic on-site audits, attestations by US-headquartered entities, and ping-based location verification through a trusted landmark server.
- Timetable per authors: assessment starts at enactment; initial report 31 Jul 2027; proposed rules 29 Sep 2027; interim final rule 2 Jan 2028; periodic strengthening assessments from 2029.
- The interim final rule must require reports when a mechanism fails to confirm non-diversion or when tampering is evidenced. BIS gains authority to keep a record of covered products, their location and end users, and to compel information from persons in the chain.
- Waiver is possible on three findings (undue burden on US competitiveness, inconsistency with national security interests, and insufficiency of existing ECRA tools) with 30 days' notice to committees and a quantitative analysis.

## Section 5 — enforcement and licensing process

- Maximum civil penalty per violation rises from USD 300,000 (USD 374,474 as inflation-adjusted, per the authors) or twice the transaction value to **USD 1,200,000 or four times the transaction value**, for violations on or after enactment.
- Statute of limitations extends from five to ten years. Unlike the penalty change, the authors say it has no effective date; they note OFAC's comparable change came with guidance that time-barred conduct was not revived, and hope BIS does the same.
- Licensing decisions "should" issue within 90 days; applicants must be updated at 120 days. Licensing reports to Congress at 180 days and quarterly; a GAO audit begins within 90 days; an Export Control Officer programme of at least 30 officers for five years.

## Section 6 — model extraction (BLADE)

- Defines "model extraction attack" as unauthorised, industrial-scale extraction of a closed-source model's capabilities that circumvents access controls, uses fraudulent credentials or evades suspensions; excludes compliant training and research or security testing that does not benefit a person of concern or pose material national security risk.
- "Persons of concern" are foreign persons tied to D:5 countries, Hong Kong or Macau and acting under their direction. "Fraudulent account network providers" knowingly supply accounts that let such persons bypass location restrictions; a carve-out protects location tools used for freedom of expression.
- Per authors: presidential assessment by 2 Apr 2027 (with public consultation); report, best practices and Entity List review by 31 Jul 2027; annual updates to 2030; a voluntary information-sharing channel for model owners; a published AI Model Extraction Attackers List with advance notice and a chance to respond; and IEEPA sanctions authority against fraudulent account network providers who knowingly facilitate an attack.

## Why it matters

- It is the most detailed public reading so far of the combined bill, and it fixes concrete compliance dates for the first half of 2027 (2 Apr, 2 May, 1 Jun).
- The servicing licence, the broad "applicable item" definition and the 1260H-parent hook affect non-US firms with no US-origin item in the transaction.
- Quadrupled penalties and a ten-year limitations period change the exposure on legacy conduct and record-keeping.

## Relevance to UAE and Gulf compliance functions

- **Data-centre buildouts:** the cloud-access, chip-security and pre-notification regimes bear on Gulf operators hosting US-origin accelerators, particularly where a tenant or parent is headquartered in a country of concern.
- **1260H and parent-based hooks:** screening should cover ultimate-parent headquarters and Section 1260H listing, not just the contracting entity's location.
- **Servicing and remote support:** vendor support, firmware updates and training for equipment in covered facilities may need licence review.
- **Look-back and records:** the ten-year limitations period supports retaining export and access records beyond five years, pending BIS guidance on revival.
- **Model access:** providers of closed-source models should expect expectations on account verification and location controls, and customers reselling API access should review their terms.

## Contested and unverified items

- Enrolled text and final section numbers; the authors' computations assume enactment on 2 Jan 2027, against press reports of a 1 Jan deadline.
- Whether and when the bill became law, and how the 10-day window was counted.
- Exact thresholds (bandwidth figures, compute threshold for cloud access), which BIS may set or amend.
- Whether the limitations change applies to conduct already time-barred.
- Remote Access Security Act provisions are described only as "provisions from"; their extent is not stated in this alert.

## Sources

- Client alert, 30 Dec 2026 (Georgi, Skinner, Barnhill, Cohen), link and full text supplied by the user.

*Informational only; not legal advice.*
