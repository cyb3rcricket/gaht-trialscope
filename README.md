# GAHT TrialScope

GAHT TrialScope is a reproducible descriptive snapshot of registered gender-affirming hormone therapy research using public ClinicalTrials.gov data.

**Status: Complete — v1.0 frozen snapshot.** Screening is finished, the dataset is frozen, and the descriptive analysis is published in this repository. This is a historical snapshot of the registry as retrieved in August 2026; a new data-collection cycle would be a separate, future project, not a continuation of this one.

Please see `PROTOCOL.md` for methodology, inclusion/exclusion criteria, and limitations, and `FINAL_REPORT.md` for the close-out summary.

## Headline results (Stage 11)

From the frozen dataset of **125 included studies** (see `data/analysis/STAGE11_REPORT.md`):

- Candidate universe: **351 unique NCT IDs** — 283 from the initial retrieval (2026-08-16) plus 68 from a corrective supplementary retrieval
- Final screening: **125 included / 226 excluded, 0 unresolved, 0 duplicates**
- Interventional: **48 (38.4%)** · Observational: **77 (61.6%)**
- Studies with ClinicalTrials.gov results posted: **10 (8.0%)**
- Countries represented: **24** · Unique lead sponsors: **80**
- Median registered enrollment: **70** (IQR 26–160) · Registration years: **2005–2026**

This analysis describes the registered research landscape captured by the protocol. It does **not** evaluate whether GAHT is safe, effective, clinically appropriate, or superior, and it does not represent all published GAHT research.

## How the 125 were selected

Decision precedence, as documented in `data/frozen/README.md`:

1. **248 recorded adjudications** in `data/human_screening_decisions.csv` determined the final state where present.
2. **6 legacy record-level exclusions** preserved in `data/ai_triage.csv` were reconciled explicitly as `legacy_recorded_adjudication`.
3. **97 obvious excludes** were finalized through a validated stratified-QC rule — *not* individually human-verified. Validation: a 31-study adversarial audit agreed 31/31, and a 25-study low-priority QC sample confirmed 25/25 excludes with 0 reversals.
4. Any unadjudicated record outside the `obvious_exclude` stratum would have caused the freeze build to fail. None remained.

Preliminary AI screening states (`include` / `exclude` / `uncertain`) were triage only and were never treated as human decisions.

## Data and audit trail

- `data/raw/candidates_raw.json` and `data/raw/provenance.md` preserve the original 283-record retrieval.
- `data/raw/corrective_provenance.md` documents the supplementary retrieval that added 68 unique NCT IDs.
- `scratch/candidates_full.json` is the preserved combined universe of 351 unique candidates.
- `data/human_screening_decisions.csv` is the authoritative machine-readable layer for recorded screening adjudications.
- `data/frozen/` is the authoritative final dataset: `screened_studies.csv` (all 351 with final state and decision provenance), `included_studies.csv` (the 125), and `manifest.json` (source commit, counts, and SHA-256 hashes).
- `data/analysis/` holds the Stage 11 outputs: `STAGE11_REPORT.md`, `stage11_study_level.csv`, `stage11_counts.csv`, and `stage11_summary.json`.
- `data/screening_review.csv` and `data/candidate_studies.csv` are earlier working layers. They are preserved as historical metadata and are superseded by `data/frozen/` — do not use them as the final study set.
- `data/screening_queue/` preserves the human include-verification queue (batches `B01`–`B07`) as it stood during screening.
- `scratch/` contains exploratory analysis scripts from the screening process. It is not authoritative; see `scratch/README.md`.

## Reproducibility

```bash
python3 scripts/freeze_dataset.py      # rebuilds data/frozen/ from the adjudication layers
python3 scripts/analyze_stage11.py     # rebuilds data/analysis/ from the frozen includes
```

Verified 2026-12-20: re-running both scripts reproduced `included_studies.csv` and `screened_studies.csv` byte-for-byte (SHA-256 matching `data/frozen/manifest.json`) and regenerated the Stage 11 report, counts, study-level file, and summary with no changes. The only difference on a local re-run is the `source_commit` field in the regenerated manifest, which is supplied by the CI environment.
