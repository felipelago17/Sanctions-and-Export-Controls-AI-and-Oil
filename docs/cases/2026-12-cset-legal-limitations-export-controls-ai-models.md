# CSET Brief: Legal Limitations on the Use of Export Controls for AI Models (Dec 2026)

**Summary.** A CSET issue brief by Micah R. Musser (Georgetown Center for Security and Emerging Technology, December 2026, doi 10.51593/20260006) assesses how far U.S. courts could limit export controls aimed at intangible AI assets, using the 12 June 2026 "is informed" letter to Anthropic on Mythos 5 and Fable 5 as the worked example ([BIS deemed-export note](2026-06-anthropic-fable-mythos-deemed-export.md)). Its conclusion is that Commerce enjoys very wide deference, that the routes to challenge a control are narrow and mostly untested, and that courts are more likely to intervene where a control looks aimed at punishing one company or at speech-like content than where there is a plausible national-security basis.

> **Source and verification status.** Read in full from the PDF text you supplied (39 pages; two pages carry images that were not viewed). The case citations, statutes, news items and the 2026 events described are the author's and were **not checked** against primary sources. This is a policy brief written for non-lawyers, not legal advice. The author is a law clerk and says the views are his own.

## The legal framework in brief

- **Authority.** The Export Control Reform Act of 2018 (ECRA) lets the President, acting through Commerce, control any "item" subject to U.S. jurisdiction, including technology and software, for national-security or foreign-policy reasons. It also reaches certain activities of U.S. persons abroad and releases of technology to non-U.S. persons in the United States.
- **Three control types.** Item-based (Commerce Control List), end-user, and end-use controls. End-use controls can reach U.S.-person activities that "support" specified weapons or advanced-semiconductor work, even with no item moving.
- **Review is limited.** ECRA insulates Commerce's functions from Administrative Procedure Act review, except civil penalties. Courts can still hear "ultra vires" claims, which the D.C. Circuit calls a "Hail Mary" requiring a clear and mandatory statutory prohibition, with extra deference in national-security matters.

## Routes to challenge a control and the hurdles (as assessed by the paper)

| Route | Theory | Assessment in the paper |
|---|---|---|
| Procedural, ultra vires | Section 4817 requires an interagency process and public comment before "emerging and foundational technologies" are controlled; the June letter relied on it | Arguable, untested, uphill; courts disagree on who may sue |
| Procedural, enforcement stage | Wait for a civil penalty, then contest the control's legality in the adjudication | Largely hypothetical and very risky; requires deliberate violation; only the penalised party can use it |
| Procedural, pretext or retaliation | The control singles out one company; First Amendment retaliation (the paper cites the Anthropic supply-chain-risk ruling) | Most promising for temporary relief if solely punitive; unlikely to survive appeal if any plausible national-security reason exists |
| Regulatory | The EAR exempts "published" information and fundamental research; most AI outputs are not "items" | Persuasive on the merits, but the D.C. Circuit doubts that violating an agency's own rules is ultra vires |
| Statutory: Berman Amendment | ECRA incorporates the bar on regulating "informational materials" | Literal reading would upend decades of controls; Treasury reads it narrowly; unlikely to succeed |
| Statutory: major questions doctrine | A new power to license internal training or testing activities would be transformative | Uphill; the paper counts six Justices unlikely to apply it to ECRA, and whether it applies to ultra vires claims is unresolved |
| Constitutional: First Amendment | Weights as code or speech; outputs as speech; export controls as prior restraints | Weights unlikely to be speech; outputs arguably protected; content-neutral controls likely get intermediate scrutiny, with TikTok v. Garland as a guide |

## Weights versus outputs

The paper's most operational point is that controls on model weights and controls on model outputs are different and have been lumped together. A control on outputs would effectively bar exporting the weights too, but a control on weights does not clearly bar continued output access (unless distillation counts as "aiding" an export). Most individual outputs are not "items" at all. It also notes Commerce's 2009 advisory opinion that a cloud provider does not "export" derivative data a foreign user downloads, which sits uneasily with remote-access proposals ([RASA and the IFR](2026-11-bis-remote-access-ifr-744-24.md)).

## Recommendations (as stated)

1. Congress should codify limits on "is informed" letters (so they cannot impose a worldwide ban on a new technology) and require them to be formalised and published within a set period.
2. Congress should codify the EAR's "published" exemption.
3. Congress should enact a comprehensive prerelease licensing regime for advanced models, paired with a promise that licensed models cannot be hit by ad hoc letters.
4. Regulators should state exactly what is controlled: weights, all outputs, or a defined subset.
5. Export controls are not an adequate tool for unreleased internal models; activity-based controls would be vulnerable and would push labs towards secrecy unless paired with reporting duties.

## Why it matters

- It gives the first structured view of how litigation over the June 2026 episode would likely have gone: the Legion LegalTech suit (D.D.C., filed 23 June) was dropped once the controls were rescinded on 30 June, so none of these theories was tested.
- It frames the "access as export" question from the other side. This repository's remote-access notes ask whether access by Chinese-parented users should be controlled; the paper shows how contested "access to outputs equals export" is when the target is a U.S. lab's own model.
- Enforcement context: [Pillsbury on RASA, OVERWATCH and MATCH](2026-12-pillsbury-congress-controls-chinese-compute-chip-manufacturing.md).

## Relevance to UAE and Gulf compliance functions

- UAE entities, as non-U.S. persons, are the group an "is informed" letter targets. Service-continuity clauses with U.S. frontier-model providers should anticipate a sudden licence requirement, and the 12 June letter reached non-U.S. employees of the provider as well.
- The paper's point that API access is not clearly an export of the model matters for UAE-hosted deployments of U.S. models: what is controlled (weights, outputs, activities) decides whether a customer or a UAE-based host is exposed.
- Provider-side contracts should state who bears the cost of a forced suspension, as the Readiness Blueprint in the "Expanding Perimeter" deck also suggests for compute.

## Contested and unverified items

- All court citations and the Justices' alignment on the major questions doctrine are the author's predictions or readings; none was checked.
- The characterisation of the June 2026 letter, its rescission and the Legion LegalTech complaint rests on the author's endnotes.
- The paper's central prediction (courts defer unless a control is plainly punitive or speech-targeted) is untested.
- Pages 1 and 25 contain images that were not viewed.

## Sources

- Micah R. Musser, "Legal Limitations on the Use of Export Controls for AI Models: An Introduction for U.S. Policymakers", CSET issue brief, December 2026, doi: 10.51593/20260006 (PDF supplied by the user).

*Informational only; not legal advice.*
