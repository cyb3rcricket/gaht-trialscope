# GAHT TrialScope — Final Report (v1.0)

*Mapping Registered Gender-Affirming Hormone Therapy Research: A Descriptive Analysis of ClinicalTrials.gov Records*

This is the close-out report for the frozen v1.0 snapshot. The full descriptive tables are in `data/analysis/STAGE11_REPORT.md`; this document summarizes the question, the method, the findings, and — in full — the limitations.

## Research question

What registered studies on ClinicalTrials.gov explicitly investigate gender-affirming hormone therapy among transgender and gender-diverse people, and how are those studies distributed by registration year, study design, recruitment status, hormone intervention or exposure, participant age group, enrollment, sponsor, geographic location, and results availability? (See `PROTOCOL.md`.)

## Data sources and method

- **Source:** ClinicalTrials.gov, retrieved 2026-08-16 (283 records), plus a corrective supplementary retrieval adding 68 unique NCT IDs, for a candidate universe of **351 unique studies**. Exact queries and dates are in `data/raw/provenance.md` and `data/raw/corrective_provenance.md`.
- **Screening:** A study was includable only when *both* protocol conditions were met: a transgender/gender-diverse population was explicit, *and* GAHT was an explicit intervention, exposure, comparison, monitoring target, pharmacologic variable, or subject of analysis. Exclusions are defined in `PROTOCOL.md`.
- **Process:** AI-assisted triage and an adversarial audit produced preliminary states only. Recorded adjudications (248, plus 6 legacy reconciliations) decided records individually; 97 obvious excludes were finalized under a validated stratified-QC rule (31/31 adversarial-audit agreement; 25/25 QC sample, 0 reversals) and are labelled as a validated stratum, not as individually human-verified.
- **Freeze:** Stage 10 (`scripts/freeze_dataset.py`) produced the authoritative dataset with SHA-256 hashes in `data/frozen/manifest.json`. Stage 11 (`scripts/analyze_stage11.py`) produced the descriptive analysis from the frozen includes only.

## Descriptive findings

From the **125 included studies**:

- **Design:** 77 observational (61.6%), 48 interventional (38.4%).
- **Registration years:** 2005–2026, with the largest single year 2020 (20 studies, 16.0%). 5 records had no first-post date.
- **Status:** 50 completed (40.0%), 31 recruiting (24.8%), 12 unknown, 10 active-not-recruiting, 8 terminated, 6 not yet recruiting, 4 withdrawn, 3 enrolling by invitation, 1 suspended.
- **Results availability:** only 10 studies (8.0%) had results posted on ClinicalTrials.gov in this snapshot. This reflects registry posting, not whether a study published elsewhere.
- **Geography:** 24 countries; the United States accounted for 55 studies (44.0%). 4 studies were multicountry; country was missing for 11.
- **Sponsors:** 80 unique lead sponsors; the largest was the University of Colorado, Denver (9).
- **Enrollment:** reported for all 125; median 70 (IQR 26–160), mean 247.6, range 0–7,348, sum of registry fields 30,955. The sum is a sum of registry enrollment fields, not a count of unique people.
- **Age groups (from registered eligibility bounds):** 98 adult-only, 12 including youth with no registered maximum, 9 youth-and-adult, 3 youth-only, 3 with incomplete or unreported bounds.
- **Hormone/exposure tags (deterministic, multi-label):** testosterone or androgen 50, estradiol or estrogen 46, GAHT unspecified 39, antiandrogen 9, GnRH or puberty suppression 5, progesterone or progestin 4. 11 studies carried the tag `hormone_role_not_normalized_from_frozen_text` — included GAHT studies whose specific hormone class could not be recovered from the compact frozen text fields.

## Limitations

1. **Registry scope.** ClinicalTrials.gov does not contain all GAHT research. This is a map of *registered* studies captured by this protocol and snapshot, not of the published literature.
2. **Keyword retrieval.** The search relied on keyword matching. Studies using terminology outside the query terms may have been missed, and keyword matching pulled in false positives that screening then had to remove.
3. **Stratified exclusion handling.** 97 of the 226 exclusions rest on the validated obvious-exclude stratum, not individual record-level adjudication. The validation samples (31/31 and 25/25, 0 reversals) support the rule, but it is not the same evidentiary claim as screening every record individually, and this report does not present it as one.
4. **Hormone tagging.** Hormone categories are deterministic tags derived from frozen title, intervention, condition, and adjudication-reason text — not a new screening decision and not manual classification. 11 studies could not be normalized this way.
5. **Missing registry data.** Maximum age was missing for 56 studies (44.8%), countries for 11, lead sponsor for 5, and first-post date for 5. Distributions involving those fields inherit that missingness.
6. **Snapshot, not a living dataset.** Registry records change. Enrollment, status, and results-posting figures describe the August 2026 retrieval and the September 2026 freeze, not the registry today.
7. **No clinical interpretation.** Nothing in this project estimates the safety, effectiveness, or clinical appropriateness of any hormone therapy. See the interpretation boundary in `PROTOCOL.md` and the Stage 11 report.

## Reproducibility

All inputs, adjudication layers, frozen outputs, and analysis outputs are in this repository, with SHA-256 hashes in `data/frozen/manifest.json`. Re-running `scripts/freeze_dataset.py` and `scripts/analyze_stage11.py` on 2026-12-20 reproduced the frozen datasets byte-for-byte and regenerated the Stage 11 outputs unchanged (the regenerated manifest's `source_commit` field is CI-supplied and is blank on a local run).

## Conclusion

Registered GAHT research in this snapshot is mostly observational, mostly adult, concentrated in the United States, spread across many sponsors, and — on the registry itself — largely without posted results. The project's main deliverable is the method as much as the counts: a screened, frozen, hash-verified dataset where every included and excluded record carries its decision provenance, and where AI-assisted steps are labelled as preliminary wherever they were preliminary.
