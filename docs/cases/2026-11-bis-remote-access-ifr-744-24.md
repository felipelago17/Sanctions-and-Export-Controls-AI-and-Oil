# BIS Interim Final Rule on Remote Access to Advanced Semiconductors — New § 744.24, Five-Country Licence Requirement, AI Diffusion Rescission (RIN 0694-AK50, November 2026)

On **16 November 2026** the Bureau of Industry and Security (BIS) released an interim final rule (IFR), RIN **0694-AK50**, "Addressing Remote Access to Advanced Semiconductors". The BIS press release is headed "BIS Issues Rule Addressing Remote Access to American Super Intelligence Technology". It says the IFR was written by and at the direction of the Department of the Treasury and the National Security Council, and that it is designed to ensure existing restrictions on sensitive US technology cannot be circumvented through remote computing arrangements involving data centres in third countries.

This is the rule the repository has been anticipating: it converts the "access as the export" thesis into EAR text. It adds an **end-use control on data-centre compute** serving China- and D:5-headquartered customers, imposes a **destination-based licence requirement for five Southeast Asian and Latin American hubs**, and **formally rescinds the January 2025 AI Diffusion Rule**.

> **Source and verification status:** The press release (BIS, 16 Nov 2026) is a primary source. The rule detail below is taken from the BIS "display copy" of the IFR (`rin-0694-ak50.pdf`), which on its face is a **pre-publication draft**: it has no Federal Register citation, and effective-date, comment-date and docket fields are placeholders. The draft contains internal inconsistencies (see below) and the portion reviewed for this note was the first part of a longer document. Treat section numbers, thresholds and dates as **provisional until the Federal Register text is published**. Some secondary outlets date the release 15 November; the BIS press release itself is dated 16 November. *Update 18 Nov 2026:* a Paul Hastings client alert (17 Nov) says Federal Register publication was expected on **19 November 2026**, with the rule effective on publication; section numbers and dates below should be re-checked against that text. The alert is secondary commentary (see the practitioner-commentary section). A second alert (Ashurst Perkins Coie, 17 Nov) links the Federal Register **public-inspection document 2026-23529** and confirms publication was scheduled for 19 November; no volume or page citation had been given.

---

## Key Provisions (per the BIS display copy)

| Element | Provision |
|---|---|
| **New § 744.24 — data-centre end-use control** | Licence required to export, reexport or transfer (in-country) listed items with **knowledge** they are destined for a data centre providing access to **more than 12,000,000 aggregate TPP** (single site or "linked data centres") to or for companies headquartered in, or with an ultimate parent in, **Macau or Country Group D:5** |
| **Covered items** | ECCNs 3A001.z; 3A090 (except .c); 4A003.z, 4A004.z, 4A005.z; 4A090; 5A002.z, 5A004.z, 5A992.z; plus related software and technology |
| **"For an entity"** | Reaches a non-D:5 customer that trains or supplies models to a D:5 company; headquarters-based text treats an entity as the user where it is purchaser or the primary remote user (>50 % of data-centre compute) |
| **Linked data centres** | Digitally linked infrastructure that shares resources, balances workloads and replicates data counts together, not only physically linked sites |
| **KYC / red flags** | Foreign data centres expected to run KYC on direct or indirect Macau/D:5 ownership or control; refusal or inability to provide information is a red flag that presumptively establishes knowledge unless resolved before the transaction |
| **De minimis** | Cannot be relied on for incorporated or commingled US-origin items where knowledge of a prohibited end use exists anywhere in the chain |
| **"Is informed" process** | BIS may notify persons or destinations that a licence is required; State or the National Security Advisor may flag high-risk destinations, and Commerce must act within 10 days if it deems appropriate |
| **Licence exceptions** | None overcomes the § 744.24 prohibition, except as BIS notes; § 740.2(a)(9)(ii) limits the exceptions available for covered items (TMP, NAC/ACA, RPL, GOV, TSU, HBM, ACM) |
| **Licensing policy** | Case-by-case for § 744.24 |
| **Five-country requirement (§ 742.6(a)(6)(iii)(A)(1))** | Licence required to or within **Indonesia, Malaysia, Singapore, Thailand and Brazil**; more countries can be added in consultation with State or the NSA; case-by-case review weighing the destination's export-control effectiveness and enforcement coordination |
| **US-headquartered carve-out** | No licence needed for an end user headquartered in (or ultimate parent in) the **United States**, if the exporter files **§ 743.10 monthly reports** (due the first business day of the following month) |
| **D:1/D:4/D:5 requirement (§ 742.6(a)(6)(iii)(A)(2))** | Licence required to or within D:1, D:4, D:5 (excluding A:5/A:6 destinations and the UAE, except as provided in the UAE rule cited in the draft and approved UAE entities in supp. no. 8 to part 740); China/Macau: case-by-case below TPP 21,000 and DRAM bandwidth 6,500 GB/s, otherwise presumption of denial; other D:1/D:4 and UAE: presumption of approval |
| **Headquarters-based controls (§ 744.23(a)(3)(i))** | Licence required for covered items sent outside D:1/D:4/D:5 for a Macau/D:5-headquartered entity (e.g. a PRC cloud provider's third-country data centre); conforming change reflects a 31 May 2026 BIS enforcement guidance |
| **Fabs and OSATs** | Presumptions for IC designers in D:1, D:4, D:5 or the five countries can no longer be overcome (Note 1 to 3A090.a); non-approved/authorised designers presumed to be 3A090.a |
| **Commercial recommender carve-out** | Tools "exclusively designed and exclusively used" to rank or recommend commercial items; excludes generative systems; conditioned on submission to BIS |
| **Transition** | En-route shipments: complete within 30 days of publication; operators already serving D:5/Macau customers: licence within 90 days of the effective date |
| **Effective / comments** | Effective on Federal Register publication; comments due 60 days after publication (dates not yet fixed in the display copy) |

### Rescission of the AI Diffusion Rule

The draft removes ECCN **4E091** and the model-weights FDP rule (§ 734.9(l)), Red Flag 28, § 748.3(f) and the "Model Weights" definition; removes the country tiers and Data Center VEU; rescinds the worldwide RS licence in favour of the targeted requirements above; and removes **License Exceptions AIA (§ 740.27) and LPP (§ 740.29)**. The worldwide advanced-computing FDP rule (§ 734.9(h)(2)(i)) is **retained**. See the [4E091 status note](2026-11-ai-diffusion-rule-4e091-status.md), which should now be read as superseded on the rescission point once the rule is published.

---

## Why It Matters

1. **Remote access becomes a licensable event by regulation, not statute.** The gap described in the [legislation tracker](../regulations/us-ai-chip-export-legislation-tracker.md) (compute rented in Singapore or Malaysia by a Chinese customer fell outside the EAR) is closed administratively, using a knowledge-based end-use control rather than waiting for the Remote Access Security Act. The Megaspeed fact pattern in the [H200 licensee note](2026-11-nyt-h200-china-licensees-vetting.md) is the obvious policy backdrop.
2. **Headquarters, not location, is the trigger.** A data centre anywhere is caught if it serves a Macau/D:5-headquartered customer above the TPP threshold; ownership mapping of customers is therefore the compliance core, consistent with the [50 % rule analysis](../regulations/ofac-ubo-50-percent-rule.md) and the [Affiliates Rule](../regulations/uae/bis-affiliates-rule.md).
3. **Knowledge standard with a presumption.** Refusal or inability to supply ownership information presumptively establishes knowledge: KYC on compute customers is effectively mandatory for operators wanting to stay outside § 744.24.
4. **Hub-country licensing.** The five-country requirement targets perceived diversion routes. The UAE is treated differently in the draft (presumption of approval and a reference to the July 2026 UAE rule), which matters for Gulf AI-infrastructure projects.

---

## Relevance to UAE and Gulf Compliance Functions

- **UAE position:** The draft carves the UAE out of the (A)(2) requirement except as provided in the UAE rule and approved entities listed in supplement no. 8 to part 740, and applies a presumption of approval. Confirm against the Federal Register text which UAE entities and transactions fall inside that carve-out.
- **Gulf operators with Chinese-headquartered tenants:** Compute provided to a China/Macau-headquartered tenant above the aggregate-TPP threshold (including via linked sites) is within § 744.24 even if the operator is non-US and the chips are already in place; the 90-day licence window for existing service arrangements will matter.
- **Customer onboarding:** Add ultimate-parent headquarters and >50 % remote-use tests to KYC for GPU-cloud and colocation customers; document resolution of any refusal to provide ownership data before the transaction.
- **Model-training customers:** A non-D:5 customer training or supplying models to a D:5 company can still bring the arrangement within "for an entity".
- **Supply chain:** Server OEMs and distributors shipping to Singapore, Malaysia, Indonesia, Thailand or Brazil for onward use should model licence requirements and § 743.10 reporting for US-headquartered end users.

---

## Practitioner commentary — Paul Hastings client alert (17 November 2026)

Paul Hastings LLP (Ghavi, Gonzalez, Kleiner, Dang, Hutchison), "US Department of Commerce Issues Regulations to Restrict Remote Cloud Access", reads the same IFR (described as a 131-page rule). It is **secondary commentary**, not a primary source; its points are recorded as the firm's reading, and where it adds to or sharpens the display-copy summary above:

| Point | Paul Hastings reading |
|---|---|
| Timing | Effective immediately on Federal Register publication, expected 19 Nov 2026; 60-day comment period; en-route shipments exempt if completed within 30 days of publication |
| Threshold scale | The firm estimates 12,000,000 aggregate TPP is roughly **98 GB300 GPUs**; applies whether the compute sits in one data centre or in linked sites |
| Reach | Because the control depends on an export, it effectively reaches **overseas data centres only**, not US-based ones |
| "Running" models | The control covers compute used to train or "run" models; the IFR does not define "running" or say whether **token/API services** count |
| "For an entity" | Read broadly: transactions on behalf of a D:5 entity, including where it is purchaser or primary remote user (>50 % of compute); also non-D:5 customers (e.g. a European company) training or supplying models to a D:5 company |
| Commercial recommender exception | Allowed only after a submission to the **End User Review Committee** describing the company, the compute and diligence showing exclusive recommender use (reads the text as conditional) |
| KYC | Applies to data centres, **foreign foundries and chip exporters**; refusal or inability to provide ownership information is a red flag that presumptively establishes knowledge unless resolved before the transaction |
| Is-informed | BIS may notify specific persons, or publish in the Federal Register, that a licence is required for diversion risk, including military-intelligence end uses or users in China, Russia and other countries; State and the National Security Advisor may flag high-risk destinations, which the firm sees as bringing other agencies into a Commerce-run process |
| Five-country licensing | Indonesia, Malaysia, Singapore, Thailand and Brazil, plus any country the Secretary designates; case-by-case, weighing the destination's export-control regime and enforcement cooperation with BIS |
| US-headquartered exemption | Conditioned on a monthly report by the first business day of the following month, with party details and roles, ultimate destinations, and ECCN, SKU, TPP and quantity |
| Enforcement posture | Violators are encouraged to consider a **voluntary self-disclosure** |
| Existing operators | Data centres already serving D:5 customers above the threshold need a licence within 90 days of the effective date or risk losing the ability to procure advanced computing items |
| Terminology | The IFR uses "super intelligence" (SI) in place of "AI", consistent with Executive Order 14434; D:5 is described as 22 arms-embargoed countries including China |

**Who the firm says is affected:** data-centre operators (including in Europe and Asia), cloud and neocloud providers and hyperscalers, Chinese customers, Southeast Asian operators hosting Chinese-headquartered customers, investment funds with data-centre exposure, financial institutions and AI developers.

**Practical takeaways (firm's):** (1) US data centres are not directly covered but may tighten policies toward Chinese customers; (2) overseas operators above the threshold should assess licensing and consider early engagement with regulators; (3) review offtake and capacity contracts for whether the rule is a regulatory-change event; (4) strengthen KYC on ownership and control, especially where restructuring might be used to avoid the rule; (5) watch for further licence requirements or is-informed notices.

**Reading against this note:** the alert is consistent with the display-copy summary on the thresholds, KYC presumption, five-country list and transition periods. It resolves the commercial-recommender point toward "conditional on submission" and flags two gaps the draft leaves open ("running" and API services). It does not address the KYC-obligation-holder inconsistency noted below.

---

## Practitioner commentary — Ashurst Perkins Coie client alert (17 November 2026)

Ashurst Perkins Coie (Caridas, Herrera, Ji), "BIS issues Interim Final Rule restricting remote access to advanced US AI chips", is a second **secondary** reading of the IFR, apparently based on the public-inspection version (document 2026-23529, "Addressing Remote Access to Advanced Semiconductors"). It agrees with the display-copy summary and the Paul Hastings alert on the core structure (§ 744.24 at 12,000,000 aggregate TPP, five-country licensing, US-headquartered monthly-report exemption, 30-day and 90-day transitions, rescission of the AI Diffusion Rule). Points it adds or sharpens:

| Point | Ashurst Perkins Coie reading |
|---|---|
| Terminology | Defines "Target Countries" as Country Group D:5 plus Macau, and the control as applying to "Target Country Companies" |
| Threshold scale | 12,000,000 aggregate TPP is roughly **750 Nvidia H100s or 330 B200s**, aggregated across physically or digitally linked data centres (Paul Hastings gave a different GPU-equivalent estimate, ~98 GB300s; see below) |
| Knowledge | Includes awareness of a high probability and wilful ignorance |
| Reach | Indirect access (intermediaries training or supplying models for a Target Country Company); both **cloud and colocation** providers; no licence exceptions; case-by-case review |
| KYC | Chip and server **suppliers** must be able to obtain and produce KYC on a data centre's customers, including direct and indirect owners; failure presumes knowledge; de minimis gives no relief for foreign-made items containing US-origin covered items |
| Downstream notice | Exporters making unlicensed shipments must notify recipients that the items remain covered; the control binds later purchasers |
| Five-country licensing | Applies to all covered items going to or within Indonesia, Malaysia, Singapore, Thailand and Brazil **whether or not** a data centre or Target Country Company is involved; only a short list of exceptions remains; BIS may add countries or impose countrywide restrictions on countries tolerating evasion |
| US-headquartered exemption | Operators still need a § 744.24 licence if they serve Target Country Companies above the threshold |
| Recommender exception | Conditioned on reporting to BIS; excludes any system including generative AI |
| Foundries and OSATs | Licence needed for certain 3A090.a chips designed by non-approved, non-"authorized" designers; designers in Taiwan or Country Groups A:1/A:5 can obtain temporary authorization before **31 Dec 2026**, after which authorization needs a pending application for approved status and lapses 180 days after filing; advanced logic (16/14nm or below, or nonplanar) presumed controlled; transistor-count rebuttal unavailable for D:1/D:4/D:5 and five-country designers |
| AI Diffusion rescission | Removes tiers, License Exceptions AIA and LPP, the Data Center VEU and model-weight controls; retains the Target Country Company requirement, the foreign-made-chip jurisdiction and License Exception ACM; BIS says model-weight risk will be addressed through destination- and end-use-based controls |
| Existing operators | Those serving Target Country Companies at "significant volume" must have **obtained** (not merely applied for) a licence within 90 days of publication or face "future export restrictions"; the alert notes "significant volume" may not equal the 12,000,000 TPP test |
| Agency posture | Says BIS's accompanying notice distances the agency from the rule's drafting, which may make BIS receptive to comment |
| Drafting error | Points to an error in § 744.24(b)(1) |
| Open comment issues | Measuring TPP; KYC burden against customer-confidentiality terms; meaning of "significant volume"; who holds the licence when the operator does not own the chips; treatment of AI model developers; whether certain exceptions still apply to the five countries; privacy of owner data used in KYC |
| Context | RASA (H.R. 2683, House-passed 369–22 on 12 Jan 2026; in Senate Banking) would let BIS regulate cloud services directly and reach US-located capacity the IFR does not; the **Affiliates Rule is suspended until 10 Jan 2027**; watch items include more country designations, is-informed notices, and Entity List action against third-country compute providers |

**Firm's practical takeaways:** map overseas data centres hosting covered chips and serving Target Country Companies (aggregating linked sites) and calendar deadlines; prepare licence applications now; extend KYC to ultimate parents with contractual rights to share data with suppliers and BIS, and do not use vendor percentage caps as a proxy for the threshold; update sales, ownership-change, remote-access, audit, cloud and colocation terms and allocate licence responsibility; set up monthly reporting for US-headquartered customers in the five countries; review foundry and packaging orders for designer status; complete in-transit shipments within 30 days, consider voluntary self-disclosure, and file comments in the 60-day window.

---

## Policy analysis — CSIS "Critical Questions" (18 November 2026)

Kate Koren and Kevin Kurland (CSIS Economics Program), "New Export Controls on Remote Access: The Implications for Industry and Competition with China", is a **secondary** think-tank analysis (read via a fetch summary, not line by line). It is more evaluative than the law-firm alerts. Points it adds:

| Point | CSIS reading |
|---|---|
| Legal theory | Past BIS advisory opinions held cloud services are not "exports"; the IFR instead controls the **end use of exported hardware** |
| Prior coverage | Item-based licensing previously covered 45 country-group countries (D:1, D:4, D:5) and D:5-headquartered companies, but not Southeast Asian transshipment hubs |
| Retroactivity | Applies to **previously exported hardware**; existing data centres serving restricted users have 90 days to stop or obtain a licence; shifting compute allocation above the threshold to restricted users without a licence counts as an export violation |
| Past exposure | The rule says licence requirements have always applied to sales "on behalf of" restricted-country-headquartered companies, so exporters who knowingly sent chips to Southeast Asian data centres for Chinese customers may face enforcement exposure; the authors point to voluntary self-disclosure to BIS Export Enforcement |
| Threshold scale | 12 million TPP is roughly **750 H200 GPUs or about 42 Vera Rubin systems**; the authors call it low by data-centre standards |
| KYC | "Sufficient" KYC information is undefined; expect **over-compliance** (firms restricting sales to avoid risk) |
| Licensing capacity | The low threshold could delay data-centre build-outs while applications wait in an already overburdened licensing system (citing CSIS survey findings) |
| Singapore | Stands out for existing strategic-goods controls and an enforcement record; licensing criteria on destination export-control effectiveness may push hubs to strengthen regimes and cooperation with BIS |
| Effectiveness | Likely to slow Chinese frontier-AI development at least in the short term by adding time, cost and friction to diversion networks; state-funded procurement networks will likely reroute; sustaining effect needs continued diligence, willingness to add high-risk countries and to remove those that act on diversion |
| Recommender loophole | The exception may be exploited; exclusivity is hard for data centres to verify; CSIS describes it as requiring **documentation but no prior approval** |
| 1260H list | The rule does not reference the Pentagon's 1260H list of Chinese military companies, so listed firms (the authors cite Alibaba) could presumably use the recommender exception |
| Discretion | Case-by-case review leaves BIS room to adjust strictness and will likely generate interagency debate over approvals and denials |
| Politics | Issued days before a Trump–Xi meeting in Shenzhen (19 Nov, the effective date); a Chinese response is expected; congressional, Treasury and State pressure for tighter controls has grown, but the President has so far backed the Commerce Secretary |

**Open questions the authors raise:** what counts as sufficient KYC; how the recommender exception will be verified; whether 1260H status will matter; how BIS will handle the licence backlog and what standards apply; how firmly the hub-country list will be enforced and how countries can be removed.

---

## Practitioner commentary — Gibson Dunn client alert (18 November 2026)

Gibson Dunn (Timura, Bhavsar, Chae, Holmberg, Axelrod), "BIS Expands Advanced Computing Controls to Address Data Center Remote Access and Third Country Diversion", is the most section-by-section **secondary** reading so far (PDF read via a fetch summary, not line by line). It is consistent with the other alerts on the core structure and answers several open points. Points it adds or settles:

| Point | Gibson Dunn reading |
|---|---|
| Status | Effective on Federal Register publication; as of 17 Nov the public-inspection version was scheduled for 19 Nov, and the alert does not confirm the final date; comments due 60 days after publication; rollout described as unusually rushed (the first public version carried internal confidentiality markers) |
| Covered companies | Companies **headquartered in, or whose ultimate parent is headquartered in**, Macau or a Country Group D:5 destination; the alert does **not** use a defined "Target Country" term |
| Item-based control | § 744.24 regulates **items, not remote access as such**; a change in end use at an existing overseas facility can be an in-country transfer needing a licence |
| Threshold scale | 12,000,000 aggregate TPP across one or **digitally linked** data centres, which the alert puts at roughly **200 of one GPU maker's top chips**, so smaller deployments can be covered |
| Knowledge and KYC | Knowledge includes awareness of a high probability and conscious disregard; exporters should obtain sufficient information on the data centre's own KYC, including D:5 or Macau ownership or control; refusal is a presumptive red flag unless resolved before the transaction; the diligence scope ("located in") is **broader than the licence trigger ("headquartered in")** |
| Five-country licensing | Indonesia, Malaysia, Singapore, Thailand and Brazil need licences for advanced computing items, including in-country transfers; case-by-case; limited exceptions remain (TMP, NAC/ACA, RPL, GOV, TSU, HBM, ACM) |
| US-headquartered exemption | No licence for recipients headquartered in, or with an ultimate parent in, the US, conditioned on **monthly § 743.10 reports** due the first business day of the next month; missed or deficient reports put it at risk; it does **not** cover the end-use controls in §§ 744.23 and 744.24 |
| Recommender exclusion | Applies only to § 744.24 (not § 744.23) and only where access is solely for a "commercial recommender system" exclusively designed and used to rank, filter or suggest commercial products, services or content; requires a **submission to BIS** naming the covered company, aggregate TPP and diligence, shared with the End-User Review Committee; systems that generate novel content, or incorporate such a model, are excluded |
| § 744.23(a)(3) "for" reading | BIS states the control has always reached transactions where a covered company was the purchaser (directly or indirectly) or the exclusive or primary remote user (**preamble cites more than 50 % of compute**); no volume threshold; presumption of denial subject to § 744.23(d); BIS invites voluntary self-disclosure |
| Foundries and OSATs | New § 744.23(a)(3)(i)(C): licence for certain 3A090.a ICs designed by a company that is neither an approved nor an authorized designer; transistor-count attestation unavailable for designers headquartered in D:1, D:4, D:5 or the five countries; under a **separate April 2026 rule**, after **31 Dec 2026** authorized designers must apply for approved status, and authorized status expires 180 days after application |
| AI Diffusion rescission | Removes ECCN 4E091, the model-weight FDP rule, License Exceptions AIA and LPP, the Supplement No. 5 favoured-destination list and the Data Center VEU; keeps the advanced-computing FDP rule, License Exception ACM and the VEU for listed end users in China and India |
| Transitions | 90 days for existing operators serving covered companies at significant volume, who must **obtain** a licence (not merely apply); licences with a China nexus are rarely processed in 90 days and BIS may clarify or extend; the rule does not address pending applications at expiry; 30 days for shipments en route on publication under actual orders, which the alert says offers little comfort to newly covered companies |
| Review policy | § 744.24 case-by-case; § 744.23 presumption of denial; revised § 742.6 presumption of denial with an overlapping policy-priority clause; five countries case-by-case, weighing export-control effectiveness and enforcement cooperation |

**The firm's analysis:**

- BIS's reading of § 744.23(a)(3) as **existing law** could create civil-penalty exposure for past transactions, especially purpose-built facilities for a specific PRC customer; multi-tenant facilities are harder.
- The 50 % figure appears only in the preamble, so it may **not** be a safe harbour.
- The rule was issued **without notice and comment**; further guidance is expected.
- Remote access to hardware **located in the US** does not appear to be covered, though other restrictions may apply.
- Open questions: how the threshold is measured (per company or across all covered companies; installed, contracted or used capacity; over what period); the meaning of "headquartered" and "control"; treatment of model developers serving Chinese customers; BIS's enforcement appetite.
- The Remote Access Security Act (H.R. 2683; House-passed January 2026; pending in the Senate) would give BIS direct authority over remote access.
- The alert notes the commercial-recommender text is internally inconsistent: § 744.24(b)(2) sets no time limit, but the 90-day provision in the same paragraph and a preamble statement suggest the exclusion may be temporary; the firm reads the preamble statement as referring to § 744.23, which has no such exclusion, and flags it for BIS.

**Firm's practical takeaways:** exporters should update end-use certifications, treat customer refusals as red flags and include the § 744.24 notice in sales documents; data-centre operators should map customers against headquarters and ownership/control tests, aggregate TPP across linked sites and assess licence or recommender needs within the 90-day window; operators with past third-country arrangements should assess exposure and consider voluntary self-disclosure; operators in the five countries should determine licence needs, confirm the US-headquartered exemption and set up reporting; foundries and packagers should confirm designer status and review custom-chip programmes; investors and lenders should assess contracted capacity serving covered companies and what happens to revenue if it cannot lawfully be delivered.

---

## Practitioner commentary — Wiley client alert (19 November 2026)

*Source: Wiley Rein, "BIS Issues Interim Final Rule on Remote Access to Supercomputing Capabilities", 19 Nov 2026 (national security team alert). Full text supplied by the user and read; not fetched directly. Secondary; paraphrased.*

- **Baseline the rule departs from.** BIS advisory opinions of January 2009 (reaffirmed 2014) treated providing computational capacity through grid or cloud computing as not subject to the EAR, and BIS has long held that hosting software on a US server for remote use is not an "export" absent download, code, keys or controlled technology. The firm reads the rule as **materially narrowing that carve-out, not entirely overturning it**.
- **Direction.** The alert repeats that BIS issued the rule at the direction of Treasury and the National Security Council, and that the aim is to align remote-access protection with physical-shipment controls.
- **End-use control.** Licence needed where the exporter, reexporter or transferor has "knowledge" that items will go to a data centre supplying more than 12,000,000 aggregate TPP to an entity headquartered, or with an ultimate parent headquartered, in Macau or Country Group D:5. The alert lists the covered ECCNs (3A001.z; 3A090 except .c; 4A003.z, 4A004.z, 4A005.z, 4A090; 5A002.z, 5A004.z, 5A992.z; related 3D/3E, 4D/4E, 5D/5E software and technology entries).
- **Linked sites and de minimis.** The threshold applies to individual and "linked" data centres (networked facilities sharing resources, balancing workloads and replicating data as a whole), so splitting capacity does not avoid it; the de minimis rules cannot be used to escape the control.
- **Knowledge standard.** Exporters must obtain, and be able to produce, information on the foreign data centre's KYC, including diligence on direct or indirect ownership or control by persons located or headquartered in Macau or D:5 countries. A data centre's refusal or inability to give enough information is a **red flag that presumptively supplies knowledge** unless resolved before proceeding.
- **Existing operators and monitoring.** Existing data centres have **90 days** from the effective date to obtain a licence. A later change of end-use at an overseas centre counts as a **transfer (in-country)** and may require notification and authorisation.
- **Recommender exception.** Available only where access is used exclusively for a commercial recommender system (ranking, filtering or suggesting products, services or content from user behaviour, history or item attributes); use **requires reporting to BIS**.
- **Destination-based licence.** Items in ECCNs 3A090, 4A090 and the related ".z" paragraphs need a licence for Indonesia, Malaysia, Singapore, Thailand and Brazil, plus any country later designated. BIS says it is pursuing further consequences for countries and entities that evade the rule: additional import and licensing restrictions, downgraded standing in the export-control regime and possible Entity List placement. The requirement does not apply where the ultimate consignee or end user is headquartered in, or has an ultimate parent in, the United States, if reporting to BIS on items, TPP, parties and destination is made.
- **Foundries and OSATs.** Licence requirements continue; designers that are, or have a parent in, a D:1, D:4 or D:5 destination and are not "Authorized" or "Approved" can no longer use the earlier ways to rebut the presumption that output is for data centres.
- **AI Diffusion rescission.** Formally revokes the model-weight controls, the worldwide Regional Stability licensing regime, licence exceptions AIA and LPP, and the Data Center Validated End User authorisation. **Retained:** licence exception ACM (§ 740.28), the advanced-computing foreign direct product rule (§ 734.9(h)), and a revised § 744.23 end-use control.
- **"Is informed" process.** The rule widens BIS's ability to tell specific parties that a licence is required because of an unacceptable risk of diversion to the covered data-centre end uses and users.
- **Timing and comments.** Effective on Federal Register publication; **comments due 60 days after publication**. The alert, dated 19 Nov, does not give a Federal Register citation.
- **RASA.** The alert notes the rule addresses concerns behind H.R. 2683, the Remote Access Security Act (passed the House in January 2026), and says it is unclear how the two would be reconciled or whether RASA could authorise broader controls.

**Firm's practical takeaway:** data-centre operators, exporters of advanced computing components and fabricators should update export-compliance procedures.

---

## Practitioner commentary — DLA Piper client briefing (20 November 2026)

*Source: DLA Piper, "Closing the cloud loophole: New US chip controls hit China and Southeast Asia", 4-page briefing dated 20 Nov 2026 (PDF supplied by the user and read in full; paraphrased). It reflects the rule as released for public inspection on 16 Nov, not the final published text. The footer marks it as an internal publication not for external distribution without the owner's permission, so treat it as for personal research only.*

- **Framing:** a 132-page interim final rule, effective on Federal Register publication, with a 60-day comment period; two headline effects: a new destination licence requirement and a new end-use control on large-scale compute.
- **Destination control:** licence for exports, reexports and in-country transfers of covered items to Indonesia, Malaysia, Singapore, Thailand and Brazil, with an exception for data centres owned or operated by US-headquartered companies (or whose ultimate parent is US-headquartered) and, where applicable, in specified allied countries. Applications need detailed party disclosure, in practice including anticipated remote users. DLA Piper expects US hyperscaler-anchored projects to proceed largely on existing timelines and local, Chinese-linked or other third-country operators to face delay.
- **Consolidation:** existing licence requirements for D:1, D:4 and D:5 (other than A:5/A:6) are consolidated, and special arrangements for certain shipments to the UAE are preserved. Vietnam and others were already licensed.
- **End-use control:** licence where there is "knowledge" that items go to a data centre anywhere that will provide access above 12,000,000 aggregate TPP, at one or across linked data centres, to or for companies headquartered in, or with an ultimate parent in, China, Macau or other D:5 destinations. It reaches existing deployments, and a change of end user (its example: Japanese to China-headquartered offtaker) may itself need a licence. 90 days from the effective date to apply for a licence for existing significant services. Narrow carve-out for exclusively recommender-type systems that excludes any generative system.
- **Other:** rescinds the January 2025 AI Diffusion Rule; heightened due diligence for foundries and outsourced assembly and test providers.
- **Practical points:** incumbents must choose between licensing, with extensive disclosure and risk of conditions curtailing customers, or not licensing and accepting enforcement, denial and possible Entity List risk. Expect negotiation over who files and who bears denial risk; revisit conditions precedent, covenants and termination rights in financing, supply and offtake documents. KYC should cover ultimate-parent headquarters, aggregate compute across linked facilities and end-use certifications. The briefing also flags possible effects on Chinese tech valuations and Hong Kong IPOs, and policy volatility tied to a pending trilateral summit.
- **Recommended steps (five):** map shipments to the five countries and test the US-HQ exception; identify D:5-headquartered customers and measure aggregate access against the TPP threshold; decide quickly on the 90-day licence window; review project documents; strengthen KYC and end-use certification.

## Practitioner commentary — Gibson Dunn, Bloomberg Law Insight (18 December 2026)

Christopher Timura and Dharak Bhavsar (Gibson Dunn), "Chip Rule Leaves Data Center Ecosystem With Diligence Problem", Bloomberg Law, 18 Dec 2026, read from the full text supplied by the user. **Secondary commentary** published after the rule; it describes the rule as published on 19 November and is the first source in this note to state dates for licence and comment deadlines. Not checked against the Federal Register text.

| Topic | Firm's reading |
|---|---|
| Core requirement | Licence to supply advanced AI chips and servers to any data centre that provides more than a set amount of compute to companies headquartered in China or another arms-embargoed country, or whose parent is headquartered there |
| Deadline | Data centres serving such customers must obtain the licence by **15 February** (2027, by context) |
| Comments | BIS is accepting comments through **19 January** and has invited advisory opinion requests |
| Diligence expectation | BIS expects data centres to establish each customer's headquarters and ultimate ownership, and suppliers to obtain that information before shipping |
| Separate pre-existing rule | A licence has long been required to supply advanced chips "for" a company headquartered in an arms-embargoed country. BIS now says it reads "for" broadly: the requirement applies when such a company pays for the chips or uses more than half of a data centre's compute, regardless of capacity |
| Definition gap | The rule does not define "data center"; operator appears to be the main target |

**Ecosystem exposure (firm's view).** Developers, landlords, lenders, server makers and offtake counterparties are not directly licensed but face exposure under the EAR's prohibition on financing, storing or servicing items with knowledge of a violation, where knowledge includes awareness of a high probability and can be inferred from disregarded warning signs. Beyond penalties, the article lists the cost of BIS investigations (subpoenas, records), lost revenue, impaired collateral and defaults where offtake-backed financing serves prohibited customers, and reputational scrutiny including from congressional staff.

**Diligence obstacles.** Capacity may be contracted under offtake agreements, resold by neoclouds, bundled in managed services or spread across affiliates; operators may not know end users and a powered-shell landlord has no right to examine a tenant's customers. The article notes a 30 November warning from the State Department, DHS and USTR on six State Council decrees, one restricting collection of supply-chain information in China and one authorising penalties on companies that comply with foreign measures Beijing deems improper; a diligence questionnaire or refusal of service could carry legal risk in China and customers may decline to answer. See the [advisory note](2026-12-us-china-business-advisory-state-council-decrees.md). The firm suggests BIS may authorise some Chinese customers (for example civilian use on less advanced chips) only with enough usage information.

**Practical steps suggested.** Map your role and counterparties; have operators focus diligence on customers whose headquarters or ownership may trace to China or another arms-embargoed country and whose usage nears the threshold; add contract terms for accurate ownership representations, prompt notice of change, and a right to suspend access if a change triggers a licence requirement; allocate risk in contracts and shipping documents; consider engaging BIS through comments and advisory opinions. The firm expects hundreds of licence applications and says uncertainty about sufficient diligence may halt projects.

**Reconciliation.** The 19 January comment date and 15 February licence date are the firm's statements and are consistent with a 60-day comment period from a 19 November publication; the earlier alerts in this note gave no fixed dates. The "more than half" reading of "for" matches the CFR author's statement (see the [CFR note](2026-12-cfr-mcguire-how-china-obtained-export-controlled-ai-chips.md)). Verify both dates against the Federal Register.

## Contested and Unverified Items

- **Draft status:** The display copy is a pre-publication draft; final text, section numbers and dates may differ.
- **Internal inconsistencies flagged in the draft:** (i) whether the § 744.24(e) KYC obligation falls on the transferor (regulatory text) or the recipient (preamble); (ii) whether the commercial-recommender carve-out is a true exclusion (preamble) or conditional on a BIS submission (text); (iii) the press release's "significant volume" language versus the specific 12,000,000 aggregate TPP test.
- **Undefined terms:** "Remote access" and "knowledge" are not defined in the portion reviewed; the "Super Intelligence" terminology replaces "AI" in the draft.
- **Release date:** BIS press release dated 16 Nov 2026; some secondary sources say 15 Nov.
- **"Running" and API services:** per Paul Hastings, the IFR does not define "running" a model or say whether token/API access is covered; unresolved until Federal Register text and any BIS FAQs.
- **Federal Register date:** publication expected 19 Nov 2026 per Paul Hastings; not yet confirmed from the Federal Register.
- **GPU-equivalent estimates differ:** Ashurst Perkins Coie puts 12,000,000 TPP at roughly 750 H100s or 330 B200s; Paul Hastings at roughly 98 GB300s. Both are secondary arithmetic, not rule text; use TPP, not GPU counts, for compliance.
- **Drafting error:** Ashurst Perkins Coie flags an error in § 744.24(b)(1); not independently verified.
- **"Significant volume":** the 90-day licence trigger for existing operators uses this phrase, which the alert says may not equal the 12,000,000 TPP test.
- **"Headquartered" vs "based in":** the display-copy summary above uses headquarters wording; one alert reading describes Target Country Companies more loosely (and as including subsidiaries elsewhere). Resolve against the Federal Register text.
- **Foundry/OSAT dates:** the 31 Dec 2026 designer-authorization deadline and 180-day lapse rest on the Ashurst alert only.
- **Third GPU-equivalent estimate:** CSIS puts 12 million TPP at roughly 750 H200s or about 42 Vera Rubin systems, alongside Ashurst (750 H100s / 330 B200s) and Paul Hastings (~98 GB300s). The H100/H200 figures coincide but name different chips. Treat all as secondary arithmetic; use TPP.
- **Recommender exception, three readings:** Paul Hastings says access is allowed only after a submission to the End User Review Committee; Ashurst says it is conditioned on reporting to BIS; CSIS says it needs documentation but no prior approval. The draft itself was already flagged as internally inconsistent on this point. **Unresolved until the Federal Register text is read.**
- **Retroactive effect:** CSIS reads the rule as applying to hardware already exported (90-day window); the law-firm alerts frame the 90 days as a licence deadline for existing operators. Consistent in effect, but CSIS's "retroactive" label and its statement about past "on behalf of" exposure are the authors' characterisation, not rule text I have read.
- **Effective date:** CSIS gives 19 Nov 2026 as the effective date; not yet confirmed from the Federal Register.
- **Fourth GPU-equivalent estimate:** Gibson Dunn puts 12,000,000 TPP at roughly 200 of one GPU maker's top chips, against CSIS (750 H200s / ~42 Vera Rubin systems), Ashurst (750 H100s / 330 B200s) and Paul Hastings (~98 GB300s). Estimates differ by chip generation and method; use TPP, not GPU counts.
- **Recommender exclusion, now four readings:** Gibson Dunn's description (BIS submission naming the covered company, aggregate TPP and diligence, shared with the End-User Review Committee; exclusive ranking/filtering/suggesting use; generative-AI systems excluded) matches Paul Hastings and is closest to the draft's "conditional on a submission" reading. Ashurst ("reporting to BIS") and CSIS ("documentation but no prior approval") differ in emphasis. Gibson Dunn also flags a possible temporal limit (§ 744.24(b)(2) vs the 90-day provision and a preamble statement). **Still unresolved until the Federal Register text is read.**
- **"Headquartered" and "Target Country":** Gibson Dunn defines covered companies as those headquartered in, or with an ultimate parent headquartered in, Macau or Country Group D:5, and does not use a "Target Country" term (Ashurst does; likely the firm's own label). Gibson Dunn notes KYC scope ("located in") is broader than the licence trigger ("headquartered in"). Confirm against the Federal Register text.
- **Foundry/OSAT dates, corroborated:** Gibson Dunn also gives 31 Dec 2026 and the 180-day lapse, attributing them to a separate April 2026 rule; the underlying rule has not been read here.
- **Federal Register publication:** scheduled for 19 Nov 2026 per Gibson Dunn (as of 17 Nov) and others; a search on 19–20 Nov found **no Federal Register confirmation**. Treat the date as unconfirmed.
- **Wiley alert (19 Nov):** consistent with the other alerts on the 12,000,000 TPP test, the 90-day window, the five-country licence and the recommender reporting requirement. It speaks of reporting to BIS (like Ashurst). It adds a "red flag" presumption of knowledge on a data centre's refusal to give KYC information and a US-headquartered exemption conditioned on reporting; neither is checked against rule text. Its "60 days" comment period is also unverified. It still treats the rule as effective "upon publication" and gives no Federal Register citation, so **publication remains unconfirmed from the alert itself**.
- **Gibson Dunn Bloomberg Law article (18 Dec):** the 15 February licence deadline, 19 January comment date and 'more than half' reading of 'for' are the firm's statements, not verified against the rule text; no Federal Register citation was given.
- **Secondary commentary:** Press characterisations (e.g. of motivations or political context) are not relied on here.

---
- **DLA Piper briefing (20 Nov):** consistent with the other alerts on the five-country licence, the US-HQ exception, the 12,000,000 TPP test, the 90-day window and the recommender carve-out; based on the public-inspection copy, not the published text.

## Sources

- DLA Piper, "Closing the cloud loophole: New US chip controls hit China and Southeast Asia", client briefing, 20 Nov 2026 (PDF supplied; internal-publication footer)
- BIS, "BIS Issues Rule Addressing Remote Access to American Super Intelligence Technology", press release, 16 Nov 2026 (Office of Congressional and Public Affairs): <https://media.bis.gov/press-release/bis-issues-rule-addressing-remote-access-american-super-intelligence-technology>
- BIS, display copy of the interim final rule "Addressing Remote Access to Advanced Semiconductors", RIN 0694-AK50: <https://www.bis.gov/media/documents/rin-0694-ak50.pdf>
- Secondary summaries cross-checked against the rule text: FourWeekMBA; shiftdelete.net; ai-tldr.dev; MLQ.ai (Nov 2026)
- Paul Hastings LLP, "US Department of Commerce Issues Regulations to Restrict Remote Cloud Access", client alert, 17 Nov 2026: <https://www.paulhastings.com/thought-leadership/us-department-of-commerce-issues-regulations> (secondary; read via a fetch summary, not line by line)
- Ashurst Perkins Coie, "BIS issues Interim Final Rule restricting remote access to advanced US AI chips", client alert, 17 Nov 2026: <https://www.ashurstperkinscoie.com/en/insights/bis-issues-interim-final-rule-restricting-remote-access-to-advanced-us-ai-chips/> (secondary; fetch summary only; links Federal Register public-inspection document 2026-23529)
- Kate Koren and Kevin Kurland, "New Export Controls on Remote Access: The Implications for Industry and Competition with China", CSIS Critical Questions, 18 Nov 2026: <https://www.csis.org/analysis/new-export-controls-remote-access-implications-industry-and-competition-china> (secondary; think-tank analysis; fetch summary only)
- Chris Timura, Dharak Bhavsar, Soo-Min Chae, Erika Holmberg and Matt Axelrod, "BIS Expands Advanced Computing Controls to Address Data Center Remote Access and Third Country Diversion", Gibson Dunn client alert, 18 Nov 2026: <https://www.gibsondunn.com/wp-content/uploads/2026/11/bis-expands-advanced-computing-controls-to-address-data-center-remote-access-and-third-country-diversion.pdf> (secondary; fetch summary only)
- Wiley Rein, "BIS Issues Interim Final Rule on Remote Access to Supercomputing Capabilities", client alert, 19 Nov 2026: <https://www.wiley.law/alert-BIS-Issues-Interim-Final-Rule-on-Remote-Access-to-Supercomputing-Capabilities> (secondary; full text supplied by the user, not fetched directly)

**Related pages in this repository**

- [US AI-Chip Export Legislation Tracker](../regulations/us-ai-chip-export-legislation-tracker.md)
- [AI & Advanced Technology Export Controls](../regulations/ai-advanced-tech-export-controls.md)
- [AI Diffusion Rule / ECCN 4E091 Status](2026-11-ai-diffusion-rule-4e091-status.md)
- [Commerce H200 Licensing to China — Empty-Office Licensees](2026-11-nyt-h200-china-licensees-vetting.md)
- [BIS Affiliates Rule](../regulations/uae/bis-affiliates-rule.md)
- Timura and Bhavsar (Gibson Dunn), "Chip Rule Leaves Data Center Ecosystem With Diligence Problem", Bloomberg Law Insight, 18 Dec 2026 (full text supplied by the user)

---

*Case note prepared 16 November 2026 from the BIS press release and display copy; Paul Hastings and Ashurst Perkins Coie commentary added 18 November 2026; CSIS analysis added 19 November 2026; Gibson Dunn alert added 20 November 2026. Informational only; not legal advice. Update on Federal Register publication (effective date, comment deadline, final section numbering), any BIS FAQs, and UAE-specific guidance.*
