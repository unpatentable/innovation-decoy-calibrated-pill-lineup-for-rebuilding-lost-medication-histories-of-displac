# Decoy-Calibrated Pill Lineup for Rebuilding Lost Medication Histories of Displaced Patients

> **Note:** This README is an ultra-condensed summary of the research reports published by Unpatentable.org. To view the full innovation documentation and explore the complete research, use the links at the bottom of this document.

**Domain:** [Human-Centered Technologies](https://unpatentable.org/innovation/?domain=human-centered-technologies)
**Subdomain:** [Knowledge Management](https://unpatentable.org/innovation/?domain=human-centered-technologies&subdomain=knowledge-management)

---

### Why We Invented This Technology
More than 110 million people are forcibly displaced worldwide, and a rough estimate from general adult disease rates is that several million of them live with diabetes, epilepsy, heart disease, HIV or TB, where a missed or wrong dose can mean coma, seizure, stroke, drug resistance or death. When they reach a new clinic without papers, a health worker with minutes per patient must guess the drug, dose and history. In one Lesvos hospital study, 42% of refugees with diabetes (29 patients) never returned after the first visit, so that first guess may be the only care they get. Camp record systems and patient-carried USB keys exist, but they mostly help people already enrolled who still have the device, and paper files go missing. Daily deaths from lost treatment histories are not reliably counted, and our quick search found no study measuring the link, so the toll is itself an information blackout. If nothing changes, people with treatable illnesses will keep restarting from zero at every border, camp and shelter.

### The Innovation
## Abstract
Displaced patients often arrive with chronic illness and no records, packets or shared language. This disclosure describes a tactile card lineup that mixes medicines sold in the patient's origin market with matched decoys that were never sold there. Acceptance of decoys measures each informant's false-recognition rate on the spot, turning wordless recognition into numerically weighted evidence. A rule adapted from electricity-grid state estimation then removes each evidence source in turn. Any treatment, or decision to withhold treatment, that becomes unsafe after one removal is flagged as resting on an uncheckable witness. The tool runs offline, names dangerous gaps, suggests the next most useful question, and erases the reconstructed history, leaving only an anonymous care slip.

## Background & Prior Work
Existing tools solve adjacent problems. The [Digital Communication Assistance Tool](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC7068523/) collects general histories from refugees in many languages. [Hikma Health](https://www.researchgate.net/publication/359212417_Development_of_an_Offline_Open-Source_Electronic_Health_Record_System_for_Refugee_Care) provides offline records, but stores data going forward. Pill-identification patents such as [US10467477B2](https://patents.google.com/patent/US10467477B2/en) classify a tablet that is physically present.

Decoys themselves are not new. Surveys have used [non-existent drugs](https://www.researchgate.net/publication/232715727_Teenagers'_'use'_of_non-existent_drugs_A_study_of_false_positives) to detect over-reporting, and the [Over-Claiming Questionnaire](https://www.researchgate.net/publication/268359291_The_Over-Claiming_Questionnaire_Invulnerable_to_Faking_and_Warning_about_Foils) scores individuals using fake items. The difference here is the use: appearance-matched decoys set the evidential weight of one patient's medication recognition, and that weight feeds a treatment gate that must survive the loss of any single source.

## Competitive Landscape & Strategic Edge
Pharmacy-history networks such as [Surescripts](https://surescripts.com/products/medication-history-for-reconciliation) depend on connected dispensing data, which is absent here. Offline record systems help only after enrolment. Translation tools convey answers but do not measure their reliability. The shared blind spot is treating patient recall as either a fact or an unscored note. Clinicians are then left to guess whether a confident nod means recognition, politeness or misunderstanding. This design measures that ambiguity during the encounter. It needs printed cards, an ordinary phone and tests many clinics already hold. It also changes the goal: a complete history is unnecessary once every remaining possibility leads to the same safe action.

## Core Concept
**Lineup hardware.** Each origin-region deck contains about 120 product cards and 80 decoy cards. A card carries a life-size photograph, a bonded inert resin relief of the tablet, and its blister or carton. Relief dimensions match within ±1 mm, which helps patients with low vision or limited literacy. A decoy matches a real product on at least three of five features (diameter, shape, colour, score line, pack style), but its full combination is absent from the origin-market table. Cards show only a random number, so the worker cannot unintentionally cue the answer. Market tables are compiled in advance from national medicine registers, essential-medicine lists and displaced pharmacists.

**Session procedure.**
1. The patient points to condition pictograms, such as seizure, sugar disease, heart, breathing or thyroid.
2. Two training cards show everyday objects to confirm that the task is understood.
3. The phone specifies five panels of eight cards, each with four decoys and four products. The patient sorts each card into "mine", "seen, not mine" or "never".
4. Any companion completes a separate lineup, out of sight, with their own decoy score.
5. The time since the last dose is recorded as an interval, using pictured anchors such as leaving home, crossing a border or a religious festival.
6. The worker enters body checks, then follows the gate output.

**Decoy calibration.** Let *n* be the number of decoys shown and *k* the number marked "mine". With a weak Beta(1,3) prior, the informant's predictive false-recognition rate is:

f = (k + 1)/(n + 4)

Let *h* be the probability that a genuine user recognises their product. A provisional value of 0.7 is a design assumption that must be replaced by validation data. Let *q* be the fraction of a drug's marketed units matching the card, and *κ* a familiarity factor from 1 (uncommon product) to 3 (widely seen product). Then:

- f_d = min(h, κf)
- Likelihood ratio if accepted: LR⁺ = [qh + (1−q)f_d]/f_d
- Likelihood ratio if not accepted: LR⁻ = [1 − qh − (1−q)f_d]/(1−f_d)

With 20 decoys, κ = 1 and q = 1, zero decoy acceptances give f = 1/24 and LR⁺ = 16.8. One gives LR⁺ = 8.4, and five give 2.8. Someone who accepts everything contributes LR⁺ = 1, meaning no information. Tablet and carton cards for one drug are correlated, so each informant contributes only one ratio per drug: the one furthest from 1.

**States and body checks.** Each candidate state is a triple: drug, dose band and days since last dose. Forty high-risk drugs, three dose bands and five gap bins give 600 states plus "not used", which is trivial for a basic phone. Drugs are evaluated separately, except for listed interacting pairs. Body checks form independent sources with explicit expiry windows. A normal INR argues against current effective warfarin use, for example, but says little about use that stopped more than about a week ago. Durable signs include injection-site lipohypertrophy, thyroidectomy scars and mechanical-valve clicks.

For diabetes, HbA1c and current glucose test the claimed interruption. Assuming a uniform 120-day red-cell lifespan, the share of glycation formed in the last *T* days is w = 1 − (1 − T/120)², and:

G_before = (G_A1c − w·G_now)/(1 − w)

G_A1c is HbA1c converted to average glucose, and G_now is the mean of at least two readings. If HbA1c is 8.0% (about 10.2 mmol/L), current glucose is 18 mmol/L and the claimed gap is 21 days, then w = 0.32 and G_before ≈ 6.5 mmol/L. This supports previously effective treatment that recently stopped. The check is disabled when w > 0.7 (about 54 days), or when anaemia, transfusion or haemoglobin variants are suspected.

**Loss-of-one-source gate.** In grid state estimation, a "critical measurement" is one without redundancy. Its residual is always zero, so its error cannot be detected. The clinical equivalent is a medication claim supported by one witness. For each action *a* (resume the previous dose, restart at starter dose, give a protocol-defined bridge, or withhold), the software calculates:

H(a) = Σ P(state | evidence) × P(severe harm | a, state)

It then recalculates H(a) with each whole source removed: patient, companion, each body-check group, and the market prior, which is replaced by a uniform distribution. An action is "secured" only if every value stays at or below a clinician-set limit, provisionally 2%. Withholding is tested identically. **If neither giving nor withholding is secured, the gap is labelled dangerous.** The source whose removal causes failure is shown, and the software selects the available question or test with the greatest expected reduction in worst-case H per minute. If none remains, the output is urgent referral or observed care. Emergency signs bypass the tool entirely.

**Worked illustration.** Suppose lamotrigine has a prior probability of 0.10 among a seizure patient's candidates. The patient accepts it with no decoy errors; a companion does so with one. The combined probability is about 0.94, falling to 0.65 without the companion and 0.48 without the patient. Resuming the full dose therefore fails. If the gap is 18–24 days, it would fail even with certain identity, because labelling directs restarting with initial dosing after more than five half-lives. The candidate action becomes starter-dose titration with a clinician-selected seizure bridge, using the valproate-specific schedule unless co-use is excluded. That action must itself pass the gate.

**Privacy output.** Working data stay in volatile memory, with networking, screenshots and logging disabled, and are cleared at completion or after 15 minutes of inactivity. An optional patient-held slip lists the current plan, confidence band, dangerous gap and next check. It omits name, origin, route, companion, exact dates and decoy score. A patient may refuse it or request a clinic code in place of a sensitive drug name.

## Physics & Logical Feasibility
The method uses standard Bayesian updating, so the ratios above can be reproduced by hand. Its central assumption is that decoys are as confusable as real products the patient never used. Appearance matching and κ address this, but only validation can confirm it. Decoys measure false recognition, not forgetting, which is why *h* needs separate study.

Removing whole sources guards against one unreliable witness. It cannot expose two witnesses sharing the same mistake, so a companion who learned the drug from the patient must be grouped with the patient. The HbA1c equation simplifies red-cell survival and glucose variation. With assumed errors of 1.2 mmol/L in G_A1c and 3 mmol/L in G_now, the example's uncertainty is about ±2.3 mmol/L (one standard deviation). It is therefore weighted evidence, not proof.

## Implementation Readiness & Key Constraints
All components exist today: card printing, moulded resin, offline phone software and point-of-care tests. A practical sequence is:

- **Months 0–4:** build one origin-region market table and a deck covering epilepsy, diabetes, anticoagulation, steroids and thyroid disease.
- **Months 4–9:** test recognition in consenting patients whose medicines are independently known, estimating *h*, *f* and *κ*.
- **Months 9–15:** run silent comparisons against pharmacist-led histories, without influencing care.
- **Months 15–24:** begin supervised use if safety criteria are met.

These durations are planning estimates. The hardest dependencies are accurate local product tables, clinician-approved harm tables and translated consent. Informal imports may make a supposed decoy real, so decoys with unusually high pooled acceptance must be retired. This requires only anonymous per-card counts.

## Utility & Purpose
The tool addresses the first encounter, when a worker must decide whether giving, changing or withholding a daily medicine is more dangerous. It is particularly relevant where the interruption changes the safe dose: lamotrigine and clozapine may need re-titration, opioid tolerance falls, and abrupt steroid cessation can cause adrenal crisis. Immediate users include border clinics, mobile teams, reception centres and disaster shelters. Patients benefit from being able to contribute evidence without fluent speech or literacy. Workers receive a short statement of what is likely, what remains uncertain and what must be resolved now. The target duration is 8–12 minutes for one informant, a design estimate requiring field testing.

## Potential Applications & Impact
The same method could support evacuees after floods, patients with aphasia, unaccompanied older adults, and emergency departments receiving travellers without records. Poison centres could use decoy-calibrated lineups when a caregiver is unsure which tablet a child swallowed. Researchers could use per-informant calibration to improve retrospective medication studies.

The broader contribution is a reusable interface between human memory and safety-critical decisions: measure the witness during the encounter, then test whether the decision survives losing that witness. This could influence reconciliation standards by making "supported by one source" a visible safety state. Over time, open market tables and decks could become shared humanitarian infrastructure, updated as displacement patterns change and usable without collecting identifiable patient histories.

## Market/Adoption Feasibility (If Applicable)
Hardware costs should be modest: an estimated US$60–150 per durable deck at small-batch scale, excluding market-table curation and validation. Existing phones can run the calculations, and a printed ratio table can support a reduced paper version. Humanitarian agencies could purchase decks by origin region, while local printers produce replacements from open files. Adoption depends less on computing than on trust, training and maintenance. Workers must learn neutral presentation, and medical leads must approve local protocols. A deck should carry an expiry date, provisionally 12 months, because products and packaging change. Integration with record systems should remain optional, so privacy does not depend on another organisation's database.

## Risk & Counterarguments
The gravest clinical risk is false confidence from wrong priors, unsuitable decoys or incorrect harm tables. The tool must therefore remain decision support, with clinician override and referral pathways. Stress, dementia or cultural deference may increase decoy acceptance. This must never be interpreted as dishonesty or used in asylum credibility assessments, so scores are hidden and erased. A slip naming a stigmatised medicine can still expose its holder; codes reduce casual disclosure but are not encryption. Seized or compromised phones may also defeat memory clearing. The software may qualify as a medical device in some jurisdictions. Critics may prefer more pharmacists, which is reasonable: this tool supplements them where they are unavailable.

## Open Questions & Future Research Directions
Key questions include how recognition declines with time, whether relief improves accuracy over photographs, and how many decoys are needed before fatigue outweighs precision. Decoy confusability should be tested across cultures, visual impairment and cognitive impairment. Researchers should compare fixed panels with adaptive panels that stop once an action is secured. Harm limits need clinical and patient input, since 2% is only a starting value. Further work could add inhaler, insulin-pen and injection replicas, and body-check models for other drugs. A riskier optional extension would use the monitored response to a first cautious dose as evidence. It carries direct pharmacological risk and should be restricted to supervised research.

## Novelty Threshold Justification
**Medium Novelty: a cross-domain synthesis with a specific new mechanism.** The closest prior art for decoys is the [Over-Claiming Questionnaire](https://www.researchgate.net/publication/268359291_The_Over-Claiming_Questionnaire_Invulnerable_to_Faking_and_Warning_about_Foils) and [fictitious-drug surveys](https://www.researchgate.net/publication/232715727_Teenagers'_'use'_of_non-existent_drugs_A_study_of_false_positives); for refugee history-taking it is [DCAT](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC7068523/). Decoys, Bayesian updating and critical-measurement analysis are individually known. What appears new is their coupling: origin-market-matched tablet decoys generate an informant-specific likelihood ratio, and both treatment and withholding must remain safe after any whole source is removed. The three searches surfaced no equivalent, but they were limited and do not establish legal novelty or freedom to operate.

## References & Prior Art Checks
**Recalled, not retrieved:**
- Abur & Gómez-Expósito, *Power System State Estimation* (2004).
- Paulhus et al., over-claiming technique (2003).
- Nathan et al., HbA1c-to-average-glucose translation, *Diabetes Care* (2008).
- Lamotrigine and clozapine US prescribing information.

**Search-found:** linked above and below. Search results were reviewed as excerpts, not full documents or patent claims.

**Prior art searched:**
1. *"medication history identification patient recognition pill images decoy OR foil OR fictitious tablets false recognition rate reliability patent"*
   - [US10467477B2](https://patents.google.com/patent/US10467477B2/en)
   - [US8712163B1](https://patents.google.com/patent/US8712163B1/en)
2. *"refugee medication history reconstruction no records offline tool language barrier pill picture chart uncertainty medication reconciliation humanitarian clinic"*
   - [DCAT](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC7068523/)
   - [Hikma Health](https://www.researchgate.net/publication/359212417_Development_of_an_Offline_Open-Source_Electronic_Health_Record_System_for_Refugee_Care)
   - [Surescripts](https://surescripts.com/products/medication-history-for-reconciliation)
3. *"fictitious drug foils self-report overclaiming signal detection individual false alarm rate correct medication use recall Bayesian likelihood ratio"*
   - [Pape & Storvoll](https://www.researchgate.net/publication/232715727_Teenagers'_'use'_of_non-existent_drugs_A_study_of_false_positives)
   - [Over-Claiming Questionnaire](https://www.researchgate.net/publication/268359291_The_Over-Claiming_Questionnaire_Invulnerable_to_Faking_and_Warning_about_Foils)

---

### About the Reports
Each innovation on Unpatentable.org is published as a three-part open documentation set:
- **Innovation Report** – the master blueprint describing the first principals concept, mechanism, and rationale behind the invention.
- **Implementation Guide** – a step-by-step, practical manual detailing how to build or prototype the innovation. Includes estimated cost breakdown.
- **Industry Impact Report** – an analytical overview exploring the potential economic, industrial, and societal effects of the innovation.

Together, these documents form a complete public disclosure package — enabling researchers, developers, and policymakers to understand, replicate, and build upon each invention.

---

### Explore this Innovation
- [Innovation Report](https://unpatentable.org/innovation/decoy-calibrated-pill-lineup-for-rebuilding-lost-medication-histories-of-displaced-patients)
- [Implementation Guide](https://unpatentable.org/innovation/implementation-guide-decoy-calibrated-pill-lineup-for-rebuilding-lost-medication-histories-of-displaced-patients)
- [Industry Impact Report](https://unpatentable.org/innovation/industry-impact-report-decoy-calibrated-pill-lineup-for-rebuilding-lost-medication-histories-of-displaced-patients)

### Download PDFs
- [Innovation Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Decoy-Calibrated-Pill-Lineup-for-Rebuilding-Lost-Medication-Histories-of-Displaced-Patients.pdf)
- [Implementation Guide (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Implementation-Guide-Decoy-Calibrated-Pill-Lineup-for-Rebuilding-Lost-Medication-Histories-.pdf)
- [Industry Impact Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Industry-Impact-Report-Decoy-Calibrated-Pill-Lineup-for-Rebuilding-Lost-Medication-Historie.pdf)

---

**Timestamps:**
- [View Main Innovation Report on Arweave](https://arweave.net/Mxi2T35LllJDaDEIGRiptKAN8YRRVSnptfiGX2W_ook)
- [View Implementation Guide on Arweave](https://arweave.net/upCqgsA1lmC77F0n_MjZrsafOpRAV1z7HKtuIClD_aM)

**Suggested Citation:**
> Unpatentable.org (2026). *Decoy-Calibrated Pill Lineup for Rebuilding Lost Medication Histories of Displaced Patients.* Defensive Publication Series.
> https://unpatentable.org/innovation/decoy-calibrated-pill-lineup-for-rebuilding-lost-medication-histories-of-displaced-patients

---

```json
{
  "domain": "Human-Centered Technologies",
  "subdomain": "Knowledge Management",
  "published": "2026-12-25",
  "arweave_main_tx": "Mxi2T35LllJDaDEIGRiptKAN8YRRVSnptfiGX2W_ook",
  "license": "CC BY 4.0",
  "arweave_implementation_tx": "upCqgsA1lmC77F0n_MjZrsafOpRAV1z7HKtuIClD_aM",
  "value_unlocked": "$2B"
}
```

Unpatentable.org is a public library of timestamped defensive publications —
open innovations released into the commons to prevent monopolization, democratize knowledge, and accelerate human progress.

License: CC BY 4.0
