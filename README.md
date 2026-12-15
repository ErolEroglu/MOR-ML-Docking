# MOR-ML-Docking — Paper 1 reproducibility release

This repository contains the frozen reproducibility package for the study **“Integrating Explainable Machine Learning and Chemotype-Controlled Docking to Characterize Binding Affinity and Agonist-Antagonist Functional Behavior at the μ-Opioid Receptor.”**

The project focuses on human μ-opioid receptor (MOR; CHEMBL233) and integrates assay-aware ChEMBL curation, binding-affinity regression, agonist-vs-antagonist classification, SHAP interpretation, chemotype-controlled stress testing, active/inactive-state docking, and matched-pair protein–ligand interaction fingerprints.

## December 2026 manuscript revision

Additional evaluation tables are available in [results/revision_2026_12](results/revision_2026_12/README.md), including regularization, boosting, temporal validation, chirality, similarity-only and Chemprop benchmarks. The two output-cleared Chemprop notebooks are available in [notebooks/03_revision](notebooks/03_revision/). These additions are separate from the original frozen release; the docking and earlier ML files below are retained for archival continuity. The revised manuscript focuses on binding affinity, functional classification and scaffold-resolved chemical diversity. Cross-source μOR-Ligand validation remains unverified and is not a confirmed result of this revision. See the revision directory README for the distinction between completed and outstanding reproducibility materials.

## Frozen Paper 1 scope

**Included:** NB00–NB10 and DCK00–DCK06, including the DCK01b, DCK01c and DCK05b audit/correction stages.  
**Excluded:** DCK07 and all subsequent molecular-dynamics preparation, equilibration, production and trajectory analysis. Those files belong to the companion MD study.

## Repository layout

```text
notebooks/
  01_machine_learning/      # NB00–NB10 (11 canonical notebooks)
  02_docking/               # DCK00–DCK06 (10 canonical notebooks)
data/
  curated/                  # Frozen manuscript datasets
  splits/                   # Kennard–Stone + robustness split assignments
  feature_maps/             # Retained descriptors and fingerprint dictionaries
results/
  model_performance/        # CV, final metrics and frozen predictions
  explainability/           # SHAP importance, directionality and fragment mapping
  robustness/               # Split, curation, Y-randomization, threshold/calibration
  applicability_domain/     # Binding and functional AD outputs
  chemotype_challenge/      # Mixed-efficacy scaffold challenge and docking cohort

docking/
  frozen_configuration/
  redocking_validation/
  ligand_qc/
  docking_results/
  interaction_fingerprints/
figures/
  main/
  supplementary/
environment/
manifests/
  software_versions/
docs/
```

## Canonical notebook order

Run `notebooks/01_machine_learning/01_...` through `11_...`, followed by `notebooks/02_docking/12_...` through `21_...`. The exact sequence is listed in `manifests/notebook_manifest.csv`.

Public notebooks are output-cleared copies of the canonical study notebooks. Their code/markdown logic is retained while execution outputs and execution counts are removed so the repository remains reviewable and diff-friendly.

## Exact-study reproduction versus fresh rerun

The manuscript used a frozen **ChEMBL_37** snapshot. For exact study reproduction, use the machine-readable frozen datasets and split files shipped in this repository. A new execution of NB01 against a later live ChEMBL release is an updated analysis and is not expected to reproduce the September 2026 study byte-for-byte.

## Primary frozen results

- Binding-affinity regression: Extra Trees + Mordred2D; untouched Kennard–Stone test R² = 0.625877, RMSE = 0.772020 and MAE = 0.525427.
- Functional agonist-vs-antagonist classification: Extra Trees + Morgan2048_r2 + Mordred2D; untouched Kennard–Stone test ROC-AUC = 0.960846 and PR-AUC = 0.942698.
- Robustness analyses include random/scaffold split sensitivity, 100-permutation Y-randomization, applicability-domain analysis, threshold sensitivity and descriptive calibration.
- The docking arm uses prospectively frozen MOR state templates and 7 stereochemically defined matched agonist–antagonist pairs.
- IFP statistics are hypothesis-generating; inference is performed at the matched-pair level rather than treating poses as independent replicates.

## Data provenance and licensing

Processed bioactivity datasets in `data/curated/` are derived from ChEMBL. ChEMBL states that its data are provided under the **Creative Commons Attribution-ShareAlike 3.0 Unported** license. See `DATA_AND_CONTENT_LICENSE.md` for the repository-specific licensing note. This repository does not relicense third-party source data.

## Reproducibility manifests

- `manifests/release_inventory.csv`: public file inventory.
- `manifests/release_file_sha256.csv`: SHA-256 hashes for every release file except the hash table itself.
- `manifests/notebook_json_validation.csv`: notebook JSON/output-clearance validation.
- `manifests/software_versions/`: frozen runtime/software snapshots retained from the study.

## Models

Large serialized `.joblib` model binaries are intentionally not committed to the core Git repository. The notebooks, frozen datasets, split assignments, model settings and predictions needed to rebuild/check the reported analyses are included. Serialized final models can be attached to a tagged GitHub/Zenodo release separately if desired.

## Citation

A machine-readable `CITATION.cff` is provided for the repository. The preferred paper citation/DOI should be added after preprint or journal publication.

## License

Repository code is released under the MIT License. ChEMBL-derived data remain subject to the ChEMBL source license; other manuscript content/figures should follow the eventual publication license. See `LICENSE` and `DATA_AND_CONTENT_LICENSE.md`.
