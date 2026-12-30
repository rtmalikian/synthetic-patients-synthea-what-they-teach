# 📄 Download the full article — PDF

[![Download PDF](https://img.shields.io/badge/Download-PDF-red?style=for-the-badge)](https://github.com/rtmalikian/synthetic-patients-synthea-what-they-teach/raw/main/week4-synthetic-patients.pdf)

**[Click here to download the PDF](https://github.com/rtmalikian/synthetic-patients-synthea-what-they-teach/raw/main/week4-synthetic-patients.pdf)**

One click, no sign-up, no paywall.

# Synthetic Patients and What They Can and Cannot Teach: A Retrospective Analysis of Open-Source Contributions to Synthea

Raphael T. Malikian, MBBS, BSc, family medicine residency, Independent Researcher, Palmdale, California, USA. Email: rtmalikian@gmail.com. ORCID: [0009-0008-4326-4205](https://orcid.org/0009-0008-4326-4205). GitHub: github.com/rtmalikian.

Article page: https://rtmalikian.github.io/synthetic-patients-synthea-what-they-teach/

Zenodo preprint, version 2 published 30 December 2026. Version DOI: [10.5281/zenodo.25815060](https://doi.org/10.5281/zenodo.25815060). Record: https://zenodo.org/records/25815060. First Contact. 2026;1(2):266–275. Licence: CC BY 4.0.

## Summary

**Background.** Real patient records sit behind privacy law and institutional review, and they should. Synthetic patients fill the gap. Synthea generates synthetic patients with plausible histories and exports them in formats that include FHIR, so developers can build and test without touching a real chart. That bargain holds only if the synthetic data is realistic in the ways that matter downstream.

**Purpose.** This study describes one contributor's pull requests (PRs) to Synthea, reports what merged and what did not, and asks what the pattern says about what synthetic patients can teach and what they cannot.

**Methods.** The data source was public pull-request data for the repository studied, extracted with the GitHub REST API on 4 November 2026 (search: author:rtmalikian, type:pr). This paper analyses the Synthea subset: 7 PRs in 1 repository, synthetichealth/synthea. Each PR was classed as merged, open, or closed unmerged. All 7 PRs were read in full, including their public descriptions and changed files.

**Results.** Six of the 7 subset PRs merged, 1 remained open, and 0 closed unmerged. Among the 6 resolved PRs, the merge share was 100%. The merged work fixed a claim total that did not equal the sum of its items, a laboratory reference range that appears to have been copied from the wrong measurement (platelet distribution width set to 150 to 520 instead of 9 to 17 fL, corrected in 9 module files; a published Sysmex XN-10 reference interval for platelet distribution width is 9.5 to 17.2 fL [7]), a null-unsafe comparison that could kill a FHIR export run, a file stream left open, string comparisons by identity instead of content, and undocumented configuration precedence. The open PR addresses duplicate primary keys in claim transaction exports at scale, reported with 10,000 patients and again with 1,000,000 patients.

**Conclusions.** Synthetic patients teach pipeline shape, export format, and billing arithmetic well. They teach clinical outcomes badly. Chen and colleagues found Synthea modelling demographics (apart from average weight and body mass index) and service probabilities comparably to real data, while returning 0 complications among 207 hip and knee replacement patients and 0 controlled blood pressures among 241,311 hypertensive adults, against real rates near 3% (2.9% in Massachusetts and 2.8% nationally) and about 70% to 75% (74.52% in Massachusetts and 69.7% in the HEDIS Medicare PPO national rate) [2]. The cases in this paper point the same way from inside the generator: errors in constants, arithmetic, identity, and export code propagate into every dataset the generator produces. A synthetic dataset deserves the same realism audit that a real dataset gets for completeness and correctness, applied at the generator, before anyone trains on it.

## Key numbers

- Condensed two-column journal version 2: 10 pages, First Contact 2026;1(2):266–275.
- Manuscript source: 6,887 words including references and appendices.
- Version DOI 10.5281/zenodo.25815060; licence CC BY 4.0, open access.

## Files in this repo

- LICENSE
- README.md
- figures
- index.html
- week4-synthetic-patients.md
- week4-synthetic-patients.pdf
- week4_pr_dataset.csv
- figures/Figure-1.png
- figures/Figure-2.png
- figures/Figure-3.png

## Citation

Malikian RT. Synthetic Patients and What They Can and Cannot Teach: A Retrospective Analysis of Open-Source Contributions to Synthea. First Contact. 2026;1(2):266–275. Preprint. Zenodo. Version DOI: 10.5281/zenodo.25815060.

## Version history

- Version 2 (30 December 2026): condensed corrected version; redundant and personal material removed, main text shortened to journal length, two-column journal format. Scientific findings and conclusions unchanged. Version DOI: 10.5281/zenodo.25815060.
- Earlier version DOI: 10.5281/zenodo.23964017.

## Licence

CC BY 4.0. See LICENSE.

---

# Full article text

# Synthetic Patients and What They Can and Cannot Teach: A Retrospective Analysis of Open-Source Contributions to Synthea

**Running head:** SYNTHETIC PATIENTS AND WHAT THEY CAN AND CANNOT TEACH

**Author:** Raphael T. Malikian, MBBS BSc (Hons)

**Affiliation:** Independent Researcher, Palmdale, California, USA

**Corresponding author:** Raphael T. Malikian. Email: rtmalikian@gmail.com. GitHub: github.com/rtmalikian

**ORCID:** 0009-0008-4326-4205

**Article type:** Retrospective observational study with reflective practice analysis

**Keywords:** synthetic data; Synthea; electronic health records; FHIR; data quality; open-source software; pull requests; clinical AI

---

## Abstract

**Background.** Real patient records sit behind privacy law and institutional review, and they should. Synthetic patients fill the gap. Synthea generates synthetic patients with plausible histories and exports them in formats that include FHIR, so developers can build and test without touching a real chart. That bargain holds only if the synthetic data is realistic in the ways that matter downstream.

**Purpose.** This study describes one contributor's pull requests (PRs) to Synthea, reports what merged and what did not, and asks what the pattern says about what synthetic patients can teach and what they cannot.

**Methods.** The data source was public pull-request data for the repository studied, extracted with the GitHub REST API on 4 November 2026 (search: author:rtmalikian, type:pr). This paper analyses the Synthea subset: 7 PRs in 1 repository, synthetichealth/synthea. Each PR was classed as merged, open, or closed unmerged. All 7 PRs were read in full, including their public descriptions and changed files.

**Results.** Six of the 7 subset PRs merged, 1 remained open, and 0 closed unmerged. Among the 6 resolved PRs, the merge share was 100%. The merged work fixed a claim total that did not equal the sum of its items, a laboratory reference range that appears to have been copied from the wrong measurement (platelet distribution width set to 150 to 520 instead of 9 to 17 fL, corrected in 9 module files; a published Sysmex XN-10 reference interval for platelet distribution width is 9.5 to 17.2 fL [7]), a null-unsafe comparison that could kill a FHIR export run, a file stream left open, string comparisons by identity instead of content, and undocumented configuration precedence. The open PR addresses duplicate primary keys in claim transaction exports at scale, reported with 10,000 patients and again with 1,000,000 patients.

**Conclusions.** Synthetic patients teach pipeline shape, export format, and billing arithmetic well. They teach clinical outcomes badly. Chen and colleagues found Synthea modelling demographics (apart from average weight and body mass index) and service probabilities comparably to real data, while returning 0 complications among 207 hip and knee replacement patients and 0 controlled blood pressures among 241,311 hypertensive adults, against real rates near 3% (2.9% in Massachusetts and 2.8% nationally) and about 70% to 75% (74.52% in Massachusetts and 69.7% in the HEDIS Medicare PPO national rate) [2]. The cases in this paper point the same way from inside the generator: errors in constants, arithmetic, identity, and export code propagate into every dataset the generator produces. A synthetic dataset deserves the same realism audit that a real dataset gets for completeness and correctness, applied at the generator, before anyone trains on it.

---

## 1. Introduction

A developer who needs patient records for testing has two bad options and one good one. Real records are protected, and getting them takes approvals, agreements, and time. Handmade test fixtures are small, tidy, and unrepresentative. Synthetic patients are the good option in between: generated records that look like real records in shape, coded in the same vocabularies, exported in the same formats, with no real person behind any row.

Synthea is a leading open generator in this space [1, 2]. Walonoski and colleagues built it to produce synthetic patients with plausible histories, driven by disease modules written from published clinical knowledge, and to export the result as a synthetic electronic health record [1]. A team can generate a population, load it into a FHIR server, test a billing pipeline, or train a model, all without a data use agreement. That is a large freedom, and it carries a matching risk. A generated dataset that looks right in shape can still be wrong in sense, and the wrongness propagates silently into everything built on it.

The validation literature already drew this line. Chen and colleagues took a 1.2 million person Synthea population for Massachusetts and calculated four clinical quality measures from it, then compared the results with publicly reported real rates [2]. The generator did well on demographics, apart from average weight and body mass index, and on the probability that a service is offered. It did badly on outcomes after care: complications after hip and knee replacement and controlled blood pressure after hypertension diagnosis both returned no events against substantial real rates, and colorectal cancer screening and COPD mortality also sat below their real comparators (Table 2, with specification caveats in the table notes). Chen and colleagues concluded that Synthea models care processes after clinical guidelines, which describe what ideally should happen, while quality measures spotlight suboptimal care, and that generators do not yet model deviations in care and the outcomes that follow from them [2]. That finding is the frame for this paper.

Data quality language gives the same warning a second vocabulary. Kahn and colleagues built a shared terminology for secondary use of health record data, organised around conformance, completeness, and plausibility [3]. Weiskopf and Weng named correctness as its own dimension of data quality, separate from completeness: a dataset can be complete and still wrong [4]. A synthetic dataset is complete by construction. Every field is filled, every record is present, every export runs. Correctness is the dimension that has to be checked by hand, constant by constant, and the cases in this paper are what that checking looks like from inside one generator.

### 1.1 Purpose of the Paper

This paper covers the synthetic patient layer underneath clinical AI: the generated records that developers test on, train on, and trust before any real chart is involved. It reads the Synthea contributions in full, with the changed files named and the failure shapes drawn out.

The paper asks three questions.

**RQ1.** What did the 7 Synthea contributions actually fix, stated in operational terms, and what do the changed files show about where synthetic data breaks?

**RQ2.** What does a 100% merge share among resolved PRs mean here, and what does the one open PR, about duplicate keys at scale, say about the limits of that reading?

**RQ3.** What can synthetic patients teach, what can they not teach, and what check should a team run before trusting a generated dataset for a given use?

## 2. Methods

### 2.1 Data source and extraction

Data came from the GitHub REST API search endpoint on 4 November 2026, using the query `author:rtmalikian type:pr`, restricted to synthetichealth/synthea, which returned 7 PRs. Repository names, PR numbers, titles, states, and merge or closure dates came from the API response, and each PR in the subset was then fetched individually to confirm its merged flag, addition and deletion counts, and changed-file counts, and to list the changed files. PR descriptions quoted or paraphrased in Section 3.2 come from the public PR pages themselves. Any reader can repeat the search and compare counts.

### 2.2 Subset definition

The subset was defined by repository before any counting. A PR entered the subset if its target repository was synthetichealth/synthea, the synthetic patient generator. One repository met the rule. The subset held 7 PRs.

### 2.3 Status definitions

A PR was coded **merged** if the API recorded a merge timestamp, **closed unmerged** if its state was closed with no merge timestamp, and **open** if it was open at extraction; the merge share among resolved PRs is merged divided by merged plus closed unmerged, with open PRs excluded from that share.

### 2.4 Case selection

All 7 PRs were read in full. There was no sampling, and no PR was dropped for being inconvenient. Section 3.2 groups the cases by failure shape rather than by PR number, because the same shape appears in more than one change. The open PR gets the same treatment as the merged ones. A results section that reports only wins would teach nothing.

### 2.5 Contribution workflow under study

The workflow behind these PRs required the defect to be reproduced locally and tests to pass locally before a PR opened. This description is the author's own report of his practice during the study period, presented as author-attested self-report rather than as an independently sourced finding.

### 2.6 Ethics

This study used public software records only. It involved no patient data, no clinical records, and no private messages. The one dataset discussed at length, Synthea output, is synthetic by design: the generator invents its patients [1].

## 3. Results

### 3.1 The subset in numbers

The subset held 7 PRs in 1 repository. Six merged (85.7% of the subset), 1 was open at extraction (14.3%), and 0 had closed unmerged. Among the 6 resolved PRs, the merge share was 100%. Across the subset, the PRs added 100 lines and removed 58 lines across 19 distinct files (20 per-PR file changes; FhirR4.java was changed by 2 PRs). Creation dates ran from 18 to 19 June 2026, and merged dates from 29 to 30 June 2026: five merges on 29 June, one on 30 June. Table 1 lists every PR. Figure 1 shows the outcome split. Figure 2 shows lines changed per PR.

The small size is the point of a deep dive. Seven PRs, 158 lines changed in total, touched the claim export, the FHIR exporters, the cost code, the state engine, the CPCDS exporter, the birth statistics code, the flexporter mapping code, one application file, one flexporter test file (ActionsTest.java), and nine disease module files. A synthetic patient generator is a small number of constants and export paths away from a wrong dataset. Every case below is small. Every case below would have reached every generated patient.

**Table 1.** All pull requests in the Synthea subset, by number, title, status, and size, at 4 November 2026.

| PR | Title (short) | Status | Added | Removed | Files |
|---:|---|---:|---:|---:|---:|
| 1674 | Document argument order precedence for -c and --config flags | Merged 29 Jun 2026 | 8 | 0 | 1 |
| 1675 | MD5-based UUID for ClaimTransaction IDs to prevent duplicate primary keys | Open | 9 | 2 | 1 |
| 1676 | Set Claim.total to sum of item.net values in FHIR exports | Merged 30 Jun 2026 | 32 | 8 | 3 |
| 1678 | Use .equals() instead of == for String comparisons | Merged 29 Jun 2026 | 5 | 5 | 3 |
| 1679 | Correct PDW lab value range from 150-520 to 9-17 fL | Merged 29 Jun 2026 | 34 | 34 | 9 |
| 1681 | Null-safe String comparison for observation.category in FhirR4 | Merged 29 Jun 2026 | 3 | 3 | 1 |
| 1683 | Close FileInputStream in Mapping.parseMapping() via try-with-resources | Merged 29 Jun 2026 | 9 | 6 | 2 |
| **Total** | | **6 merged, 1 open, 0 closed unmerged** | **100** | **58** | **20** |

The Files total counts per-PR file changes. Distinct files number 19, because FhirR4.java appears in both PR #1676 and PR #1681.

![Figure 1](figures/Figure-1.png)

**Figure 1.** Pull requests by outcome at 4 November 2026. 6 merged, 1 open, 0 closed unmerged.

![Figure 2](figures/Figure-2.png)

**Figure 2.** Lines added and removed per Synthea pull request. The largest change is the laboratory range correction, which touches nine module files with equal additions and deletions.

**Table 2.** Chen and colleagues' validation of a 1.2 million person Synthea population against publicly reported real rates [2]. Synthetic rates are quoted from that study, not measured in this paper.

| Quality measure | Synthetic rate | Massachusetts real rate | National comparator |
|---|---:|---:|---:|
| Colorectal cancer screening, compliant | 68.7% (215,919/314,355) | 77.3% | 69.8% (HEDIS Medicare PPO) |
| COPD 30-day mortality, strict specification (2016) | 0.7% (3/409) | 7% (1,233/17,636) | 8% |
| COPD 30-day mortality, expanded specification | 4.7% in Table 3 (8,612/181,458); 5.7% in text and abstract (10,373 deaths) | 7% | 8% |
| Complications after hip/knee replacement (2016) | 0% (0/207) | 2.9% (700/23,949) | 2.8% |
| Controlled blood pressure after hypertension diagnosis | 0% (0/241,311) | 74.52% | 69.7% (HEDIS Medicare PPO) |

National colorectal screening and blood pressure rates are the HEDIS 2017 Medicare PPO reported rates used by Chen and colleagues, the top of their plan-type ranges (colorectal screening 58.3% to 69.8%; blood pressure control 54.5% to 69.7%). National COPD and complications rates are Hospital Compare rates reported as percentages only. Chen and colleagues' abstract reports 63% for colorectal screening; that abstract value is superseded by the 68.7% in their Results and Table 3, quoted here. The expanded-specification COPD figures differ between Chen and colleagues' Table 3 (4.7%) and their text and abstract (5.7%); both are reported here without resolution. Only pneumonia among the 8 complications in the hip/knee measure is directly coded in Synthea.

### 3.2 Case studies

#### 3.2.1 Arithmetic that has to be right: claim totals and a copied laboratory range

PR #1676 is the clearest case in the subset. The FHIR R4 definition of Claim.total reads "the total value of the all the items in the claim" [sic], with requirements "used for control total purposes" [8]. PR #1676 implements that control total as the sum of the item.net values for all claim items, the requirement stated in the PR and its linked issue. Synthea's export broke that rule in two ways. The encounter item itself was added to the claim without a net value, even though the encounter cost was included in the total. And the total was computed after adjustments in one place and before them in another, so the two figures disagreed: in the case reported in the PR, the total was $704.20 against an item sum of $1,968.84. The fix, across FhirR4.java, FhirStu3.java, and Costs.java, sets Claim.total to the sum of item.net values. A generated claim now adds up the way a real claim must.

The downstream point is direct. Teams train models and test billing logic on Synthea output. A dataset whose claims contradict themselves teaches every consumer to tolerate contradiction. A billing pipeline tested against self-contradictory claims passes tests it should fail, and a model trained on those claims learns that totals and items need not agree. The fix is 32 lines added and 8 removed. Its value sits in every generated claim after it.

PR #1679 is the clearest constants case. Synthea generated platelet distribution width values against a reference range of 150 to 520. That range belongs to a platelet count. Platelet distribution width is measured in femtolitres. A published reference interval on the Sysmex XN-10 analyser is 9.5 to 17.2 fL in 30,917 Danish blood donors [7], and the corrected range of 9 to 17 fL is that interval rounded down to whole femtolitres: the floor of 9.5 is 9, and the floor of 17.2 is 17. The source cited in PR #1679 reports platelet distribution width in percent, not femtolitres; the interval from reference [7] is the sourced basis for the corrected range stated here. The PR description states that the wrong values appear to have been copied from the adjacent platelet count observation, which carries a range of 150 to 450 in its own units. The correction touches nine module files: anemia, bone marrow transplant, colorectal cancer, HIV baseline, kidney transplant, lung cancer, urinary tract infection, veteran prostate cancer, and wellness encounters. The change is 34 lines added and 34 removed: a constant swapped at 17 platelet distribution width observation sites across the nine files (4 in the anemia module, 2 each in five modules, and 1 each in three modules), 2 lines per site.

Nobody had noticed, because synthetic data gets checked for shape more than for sense. A validator confirms that the value sits inside the stated range. The stated range was wrong, so every generated value passed validation and was still wrong. A clinician reading the fixture would catch it at a glance. A pipeline reading the fixture would not. That asymmetry is the whole argument for a realism audit at the generator: schema validation cannot catch a constant that is wrong in the right format.

#### 3.2.2 Scale breaks identity: the open PR on duplicate primary keys

PR #1675 is still open at extraction, and it is the most consequential PR in the subset. ClaimTransaction IDs in the CSV export were generated with a helper that relies on String.hashCode, a 32-bit integer, to differentiate keys. When many claim transactions share the same person seed and encounter start timestamp, hash collisions produce duplicate primary keys. The PR description reports the failure at two scales: 2 duplicate IDs found with 10,000 patients, and duplicates across imaging_studies, claims_transactions, claims, and encounters tables with 1,000,000 patients. The proposed fix, in CSVExporter.java, uses an MD5-based UUID for ClaimTransaction IDs.

Read this against Chen and colleagues' validation [2]. Their population was 1,193,439 synthetic residents. At that scale, the duplicate key failure is not an edge case. It is the normal operating size of a Synthea population used for validation. A dataset with duplicate primary keys breaks joins, double counts transactions, and silently drops rows on load into any store that enforces uniqueness. The failure mode is also the quiet kind: the export runs, the files look complete, and the damage appears only when a consumer enforces a constraint the generator never checked.

The open state matters for RQ2. If #1675 merges, the subset merge share stays at 100% among resolved PRs, now 7 of 7. If it closes unmerged, the share falls to 85.7%. Either way, the defect it names is real at the scales Synthea is actually used at, and the paper's claim about scale does not depend on the PR's fate. Open is a review state, not a quality verdict.

#### 3.2.3 Export code that must not crash or leak

Three merged PRs are export hygiene, and together they describe what a generator owes its consumers. PR #1681 fixes null-unsafe comparisons in FhirR4.java: the exporter called observation.category.equals and equalsIgnoreCase without null guards, while code a few lines later already checked for null before using the same field in a switch statement. One missing field could throw a NullPointerException and kill an export run. The PR description links the failure to a reported crash at FhirR4.observation when using US Core 3.1. The fix is 3 lines added and 3 removed.

PR #1683 closes a file stream that the flexporter mapping code left open. Mapping.parseMapping created a FileInputStream, handed it to a YAML loader that reads but does not close it, and returned. The descriptor stayed open until garbage collection finalised the stream, which is non-deterministic. Under heavy load, with many flexporter mappings loaded in sequence, open descriptors accumulate. The fix uses try-with-resources, with the throws clause in ActionsTest.java updated from FileNotFoundException to IOException to match the widened signature; no test was added. A resource leak in a generator is a slow failure: a short run of mapping loads succeeds, and the failure arrives only after many mappings have been loaded in sequence, a scale no small test reaches.

PR #1678 fixes string comparisons by identity in three files: State.java, CPCDSExporter.java, and BirthStatistics.java. Java's == on strings compares object references, not content, and works by coincidence when literals are interned. The fix replaces 4 of the comparisons with .equals calls and the empty-string check with .isEmpty(). A comparison that works by coincidence is a defect with a delay attached. It passes every test written against literals and fails on the first string built at runtime.

These three PRs share one lesson. A generator owes its users the data, plus an export that finishes, does not leak resources while finishing, and compares content as content. A synthetic dataset that cannot be generated at scale, or that crashes on a missing field, teaches nothing at all.

#### 3.2.4 Documentation as an interface

PR #1674 documents argument order precedence for the -c config file flag and the --config command line overrides in App.java. Both write to the same Properties object, and the last one in the argument list wins. That behaviour was not in the help text. The fix adds a note with concrete examples showing both orderings and which value wins. It is 8 lines added and no lines removed. It is the only documentation-only PR in the subset.

Small does not mean trivial. A generator is a tool that other people run with their own configurations. Undocumented precedence is a silent override: a user sets a value in a config file, overrides it on the command line in the wrong order, and generates a population under settings they did not intend. The generated data is then wrong for a reason no one can see in the data itself. Documentation of precedence is part of the data's provenance, and provenance is part of the data.

## 4. Discussion

### 4.1 What synthetic patients can teach

Synthetic patients teach pipeline shape well. A FHIR server can be loaded, a query can be run, a billing pipeline can be exercised end to end, and a model can be trained on data shaped like real records, all without a data use agreement. They teach export format: whether a consumer reads Claim, Observation, Encounter, and Condition resources as the generator writes them. They teach arithmetic shape, once #1676 lands: totals that equal their items. They teach scale behaviour, once #1675 lands: keys that stay unique at a million patients. And they teach configuration behaviour, once #1674 lands: settings that mean what the help text says they mean.

The bold claim this paper will make, tied to its numbers, is this: for pipeline testing, a generated dataset is not a weak substitute for real data. It is the better test, because it can be generated at any scale, with known ground truth about what was intended, and re-generated after a fix to prove the fix worked.

### 4.2 What synthetic patients cannot teach

Synthetic patients cannot teach clinical outcomes, and the evidence for that limit is not anecdotal. Chen and colleagues found 0 complications among 207 synthetic patients who had a hip or knee replacement and 0 controlled blood pressures among 241,311 hypertensive synthetic adults, in a synthetic population of 1,193,439 residents, against real rates near 3% (2.9% and 2.8%) and about 70% to 75% (74.52% and 69.7%) [2]. Those are not small gaps. They are absences in the measure numerators. The complications zero also reflects coding coverage: only pneumonia among the 8 complications in the measure is directly coded in Synthea. A model trained on that population learns that joint replacement is not followed by the measured complications and that hypertension is not followed by measured blood pressure control. A study that measures an intervention's effect on those outcomes with that population measures nothing real.

The mechanism is plain. Synthea models care processes after clinical guidelines, and guidelines describe what ideally should happen [2]. Real care deviates: clinicians vary, patients do not follow plans, complications happen, follow-up fails. A generator that models the guideline without modelling deviation produces ideal care at scale, and ideal care is the wrong teacher for outcomes. The same mechanism explains the PDW case from inside the generator. A module constant copied from the wrong measurement produces wrong data at scale, and no validator catches it, because the data is well formed. Well formed is not the same as true.

Three further limits follow. First, synthetic patients cannot teach clinician judgment, because no clinician exercised any. The generator's decisions are the module author's decisions, encoded in advance. Second, they cannot teach rare-event rates, because rare events in a generator happen at the rate the module author set, not at the rate the world produces. Third, they cannot teach the mess of real records: missing fields, conflicting entries, and delayed documentation. Synthea can simulate a missing field, as #1681 shows by crashing on one, but a simulated gap is a chosen gap. Real gaps are unchosen, and that difference matters for any model that must handle them.

### 4.3 Why the merge share ran high, and why that reading needs care

The merge share among resolved PRs is a descriptive result for one project and seven small, concrete, reproduction-backed fixes, and it needs three cautions.

First, the subset is tiny. One open PR is 14.3% of it, and its resolution will move the final share to 100% or to 85.7%. Second, merged is not the same as used. This study did not track whether merged fixes reached a tagged release or changed any running generator. The honest claim is narrower: in this window, in this project, small fixes to synthetic data correctness were accepted at a high rate. Third, the author is also the subject, which cuts both ways: he has the thread history and the motives, and he has an interest in his own record. The counts are platform facts and can be checked by any reader. The explanations in Sections 4.1 and 4.2 cannot be checked the same way, and they should be weighted as interpretation.

### 4.4 A realism audit before trusting a generated dataset

Table 3 turns the cases into a check a team can run before using a generated dataset for a given purpose. The check is deliberately dull. It asks whether the dataset's arithmetic adds up, whether its laboratory ranges and units match published ranges, whether its keys stay unique at the scale the team will actually use, whether its export survives missing fields, whether its configuration precedence is documented, and whether its outcome rates resemble real rates for the measures the team cares about. A dataset that passes the shape checks and fails the outcome checks is still useful for pipeline testing. It is not useful for outcome research, and the paper's position is that the distinction should be stated in any study that uses it.

**Table 3.** Realism audit for a generated dataset, drawn from the Synthea cases in this paper and the validation measures in Chen and colleagues [2].

| Check | Question to ask | Case that motivates it |
|---|---|---|
| Arithmetic | Do totals equal the sum of their items? | PR #1676, Claim.total |
| Constants and units | Do laboratory ranges and units match the measurement, not a neighbouring one? | PR #1679, PDW range in 9 modules |
| Identity at scale | Do primary keys stay unique at the population size you will actually generate? | PR #1675, duplicate keys at 10,000 and 1,000,000 patients |
| Export survival | Does export survive a missing field without crashing? | PR #1681, null observation.category |
| Resource handling | Does generation at scale leak resources? | PR #1683, unclosed FileInputStream |
| Comparison meaning | Do comparisons test content, not object identity? | PR #1678, == on strings |
| Configuration provenance | Is setting precedence documented, so a generated population means what its settings say? | PR #1674, -c and --config precedence |
| Outcome resemblance | Do outcome rates for your measures resemble real rates, or are they zero where real rates are not? | Chen and colleagues [2], complications 0 of 207 and blood pressure control 0 of 241,311 |

The audit also answers RQ3 directly. A team that runs it can say, in one paragraph, what its generated dataset is good for and what it is not good for. That paragraph belongs in the methods of any paper that trains or tests on synthetic patients. Without it, a reader cannot tell whether a result is a finding about medicine or a finding about the generator.

### 4.5 Limits

This is one contributor, one project, one extraction date. The author is also the subject. The subset covers seven PRs chosen by repository, not by sampling, so nothing here generalises to synthetic data generators as a whole. The paper makes no claim about patient outcomes. No clinical deployment was studied, and no real patient data was used. The validation figures in Table 2 come from Chen and colleagues [2], not from this study, and the clinical reading in Section 4.2 is an implication for builders, not evidence from a trial. Machine learning systems carry technical debt in the code around the model, the data pipelines, and the configuration [5, 6], and a synthetic data generator is almost entirely that surrounding system. That is why its small defects matter as much as they do.

## 5. Conclusions

Synthetic patients are a good tool with a sharp edge. They let developers build, test, and train without touching a real chart, and the generator in this study accepted every resolved correction sent to it in this window. The corrections themselves show where the edge sits. A claim total that does not add up, a laboratory range copied from the wrong measurement, duplicate keys at a million patients, an export that crashes on a missing field, a stream left open, a comparison that tests identity instead of content: each of these is small, each of these reached every generated patient, and each of these was fixed by making the code say what it actually did.

The limit is just as clear. A generator that models guidelines models ideal care, and ideal care teaches outcomes badly. In Chen and colleagues' validation [2], 0 complications among 207 hip and knee replacement patients and 0 controlled blood pressures among 241,311 hypertensive adults, in a population of 1.2 million (1,193,439 residents), are not rounding errors. They are the signature of a generator that has not modelled deviation, and any outcome study built on that population inherits the signature. Use synthetic patients for pipelines, formats, arithmetic, and scale. Do not use them as evidence about what happens to real patients after care, until the generator has earned that use with a realism audit.

### 5.1 Future Work

Three follow-ups are practical. The first is a realism audit at scale: a systematic check of laboratory reference ranges and unit constants across Synthea's modules, compared against published ranges, reporting how common the PDW class of error is. The audit method is dull. The findings would not be.

The second is a release-tracking study. Merged is not used, and the next step is to follow each merged fix in this subset into a tagged Synthea release, then check whether downstream populations, including SyntheticMass-scale cohorts, were generated from a release that includes the fix. A fix that merges but never ships helps no user, and the gap between merge and release is a measurable part of the pipeline.

The third is a prospective outcome comparison. Generate a fresh Synthea population from a current release, calculate the four quality measures from Chen and colleagues [2] again, and report whether the gaps have narrowed since 2019. If complications and blood pressure control are still zero, the field has a precise statement of what remains unmodelled. If they have moved, the field has a measure of progress that is not a claim about a model.

## Declarations

**Funding.** None. This work received no grant or sponsor support.

**Conflicts of interest.** The author declares no conflicts of interest and no industry affiliations of any kind. The author is an independent researcher.

**Data availability.** Every pull request analysed here is public at github.com/rtmalikian. The extraction snapshot of 4 November 2026 (week4_pr_dataset.csv, with repository names, PR numbers, states, and merge or closure dates, plus per-PR API JSON files) is retained with the paper's provenance record.

**Ethics.** This study is not human-subjects research. It used public software records only and involved no patient data.

**AI assistance.** An AI tool was used for literature searching, drafting support, and editing. The author reviewed the full text, verified the counts against the GitHub API extraction of 4 November 2026, and takes full responsibility for the content.

**Author contributions.** The author designed the study, extracted and coded the data, selected the cases, and wrote the paper.

## References

1. Walonoski J, Kramer M, Nichols J, Quina A, Moesel C, Hall D, et al. Synthea: an approach, method, and software mechanism for generating synthetic patients and the synthetic electronic health care record. J Am Med Inform Assoc. 2018;25(3):230-238.
2. Chen J, Chun D, Patel M, Chiang E, James J. The validity of synthetic clinical data: a validation study of a leading synthetic data generator (Synthea) using clinical quality measures. BMC Med Inform Decis Mak. 2019;19:44.
3. Kahn MG, Callahan TJ, Barnard J, Bauck AE, Brown J, Davidson BN, et al. A harmonized data quality assessment terminology and framework for the secondary use of electronic health record data. EGEMS (Wash DC). 2016;4(1):1244.
4. Weiskopf NG, Weng C. Methods and dimensions of electronic health record data quality assessment: enabling reuse for clinical research. J Am Med Inform Assoc. 2013;20(1):144-151.
5. Sculley D, Holt G, Golovin D, Davydov E, Phillips T, Ebner D, et al. Hidden technical debt in machine learning systems. In: Advances in Neural Information Processing Systems 28 (NeurIPS 2015). Montreal: Curran Associates; 2015. p. 2503-2511.
6. Amershi S, Begel A, Bird C, DeLine R, Gall H, Kamar E, et al. Software engineering for machine learning: a case study. In: Proceedings of the 41st International Conference on Software Engineering: Software Engineering in Practice (ICSE-SEIP 2019). Montreal: IEEE/ACM; 2019. p. 291-300.
7. Sandfeld-Paulsen B, Pedersen LØ, Damgaard TK, Kristiansen HP. Reference intervals for platelet large cell ratio, platelet distribution width, plateletcrit and standard haematological parameters determined on the Sysmex XN-10 in a cohort of 30,917 Danish blood donors. Scand J Clin Lab Invest. 2022;82(6):439-445. doi:10.1080/00365513.2022.2116727.
8. HL7 International. FHIR Release 4.0.1: Claim resource definitions, Claim.total. hl7.org/fhir/R4/claim-definitions.html#Claim.total.

## Appendix. Earlier correction notes

**Correction note (20 December 2026).** This corrected version amends the published version (DOI 10.5281/zenodo.23964017) after a number-provenance audit. The published snapshot is preserved unchanged in the paper's provenance record. No headline number from this study's own data moved: 7 PRs, 6 merged, 1 open, 0 closed unmerged, a 100% merge share among resolved PRs, 100 lines added, and 58 lines removed all stand as published. One external quoted rate moved: Chen and colleagues' synthetic colorectal cancer screening rate is corrected from the 63% in their abstract to the 68.7% (215,919 of 314,355) in their full-text Results and Table 3, and the comparison wording now states the 1.1 and 8.6 percentage point gaps. The following also changed: the changed-file total is stated as 19 distinct files (20 per-PR file changes); the platelet distribution width correction is stated as 17 observation sites in 9 files, with a femtolitre reference interval cited from reference [14]; the COPD synthetic rate is labelled as the strict specification (0.7%, 3 of 409) with the expanded-specification rates (4.7% and 5.7%) disclosed; the national colorectal screening and blood pressure comparators are qualified as HEDIS Medicare PPO rates; the zero outcome rates now carry their denominators (0 of 207 and 0 of 241,311); real blood pressure control is stated as about 70% to 75% instead of near 70%; the interval to the 29 June 2026 merges is corrected from eleven days to ten days in the Discussion and the Figure 3 caption; PR #1674 is described as the second-smallest PR by lines changed, not the smallest; the unsourced maintainer-team count is removed; the ActionsTest.java change is corrected to a throws-clause update; the string-comparison fix is corrected to 4 .equals calls and 1 .isEmpty() call; the FHIR R4 Claim.total definition is quoted accurately with reference [15] added; the data-quality correctness dimension is attributed to Weiskopf and Weng [4], with Kahn and colleagues' categories stated as conformance, completeness, and plausibility [3]; references [4], [7], and [8] are corrected, the uncited MIMIC-III reference is removed, and reference [13] is corrected to the published title and issue 3(3). External correction steps (a Zenodo new version, a GitHub commit, and journal notification if the paper is under submission) are prepared and await the author's approval after re-validation; none was executed in producing this corrected version.

**Correction note, loop 4 (20 December 2026).** A fourth provenance audit loop re-audited the published record (DOI 10.5281/zenodo.23964017) and confirmed 24 blocker groups against the published snapshot: the Chen colorectal screening rate and COPD specification labelling, the HEDIS population labels and the headline range wording, the platelet distribution width provenance, citation proximity for the Chen figures in the abstract and conclusions, the zero-outcome denominators, the changed-file and observation-site counts, the ActionsTest.java and string-comparison descriptions, an unsourced patient-threshold claim, the FHIR R4 Claim.total quotation, the workflow clarification claim, the smallest-PR and eleven-day statements, the maintainer-team count, and reference details for references [3], [4], [7], [8], and [13] with the uncited MIMIC-III reference. Each correction recorded in the note above was re-verified for this amendment against the opened sources: Chen and colleagues' full text (PMC6416981) gives colorectal screening at 68.7% (215,919 of 314,355) in its Results and Table 3 against the abstract's 63%, COPD mortality at 0.7% (3 of 409) under the strict specification with expanded-specification rates of 4.7% in Table 3 and 5.7% in the text, complications at 0 of 207 and controlled blood pressure at 0 of 241,311, and HEDIS Medicare PPO plan-type ranges of 58.3% to 69.8% and 54.5% to 69.7%; the Sysmex XN-10 reference interval for platelet distribution width is 9.5 to 17.2 fL in 30,917 Danish blood donors [14]; the FHIR R4 definition of Claim.total reads "the total value of the all the items in the claim" [sic], used for control total purposes [15]; and recomputation from the dataset and the per-PR file records gives 19 distinct files (20 per-PR file changes), 17 platelet distribution width observation sites in 9 files, 4 .equals calls and 1 .isEmpty() call, a throws-clause-only change in ActionsTest.java, ten days from the last PR creation on 19 June 2026 to the 29 June 2026 merges, and PR #1681 as the smallest PR by lines changed. This loop 4 amendment makes two further narrowings: the platelet distribution width gloss now states the corrected 9 to 17 fL range as the published interval rounded down to whole femtolitres (the floor of 9.5 is 9, and the floor of 17.2 is 17), and the Methods workflow description in Section 2.5 is identified explicitly as author-attested self-report. The published snapshot remains preserved unchanged in the paper's provenance record, and the superseded published values remain banned as current claims in the provenance stale-number list. No headline number moved in loop 4: this study's own counts (7 PRs, 6 merged, 1 open, 0 closed unmerged, 100% merge share among resolved PRs, 100 lines added, 58 lines removed) and the corrected external rates above stand as recorded in the note above. External correction steps (a Zenodo new version, a GitHub commit, and journal notification if the paper is under submission) are prepared and await the author's approval after re-validation; none was executed in producing this corrected version.

**Correction note, re-validation loop 1 (20 December 2026).** A full number-provenance re-validation of this corrected version (641 numeric tokens extracted; 637 verified) returned four tokens for revision, all in the platelet distribution width rounding gloss in Section 3.2.1 and in the loop 4 note above. The rounding pairs had been written as ranges running from the larger value down to the smaller, which reads as an inverted interval. The values themselves are source-proven and unchanged: the published Sysmex XN-10 reference interval for platelet distribution width is 9.5 to 17.2 fL in 30,917 Danish blood donors [14], and the corrected range in PR #1679 is 9 to 17 fL. The gloss now states the derivation explicitly as a floor recomputation (the floor of 9.5 is 9, and the floor of 17.2 is 17) in both places. No number changed value in this amendment. This paper reports no pooled estimate, and no headline number moved: this study's own counts (7 PRs, 6 merged, 1 open, 0 closed unmerged, 100% merge share among resolved PRs, 100 lines added, 58 lines removed) and the corrected external rates recorded in the notes above stand as published in this corrected version. The published snapshot (DOI 10.5281/zenodo.23964017) remains preserved unchanged in the paper's provenance record. External correction steps (a Zenodo new version, a GitHub commit, and journal notification if the paper is under submission) are prepared and await the author's approval after re-validation; none was executed in producing this corrected version.

**Amendment note (30 December 2026).** At the author's direction, this version removes author-background and cross-paper framing, deletes the personal closing paragraph, and moves the earlier correction notes to an appendix after the references. No headline number, result, limitation, or conclusion changed, including the corrected Chen colorectal cancer screening figure in the main text. The archived prior version is retained in the project record; this amended version is undeposited. A further relevance trim after blind review deleted the cumulative-merges figure, compressed repeated validation detail in the Introduction, the status and workflow descriptions, and the merge-share discussion, and removed an uncited self-reference, uncited reporting-statement references, and the pull-request social literature references left uncited by that compression with later references renumbered; reference numbering in the earlier correction notes refers to the numbering at the time of writing. No headline number, result, limitation, or conclusion changed.

