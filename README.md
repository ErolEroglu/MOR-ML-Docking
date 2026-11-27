# Integrating Explainable Machine Learning and Scaffold-Resolved Chemical Diversity to Characterize Binding Affinity and Agonist–Antagonist Functional Behavior at the μ-Opioid Receptor

This repository contains the ligand-centric reproducibility materials for the study of binding affinity and agonist–antagonist functional behavior at the human μ-opioid receptor (MOR; CHEMBL233), using the frozen ChEMBL_37 data release.

The current manuscript integrates assay-aware bioactivity curation, binding-affinity regression, agonist–antagonist classification, explainable machine learning, robustness and applicability-domain analyses, and scaffold-resolved chemical diversity analyses.

> **Current manuscript scope.** The manuscript is ligand-centric. Receptor docking, protein–ligand interaction fingerprints (IFPs/ProLIF), and molecular dynamics are not part of this article and are not used to support its conclusions. This repository originated as a broader integrated ML/docking package; its existing `notebooks/02_docking/`, `docking/`, docking-specific outputs, and structural figures are retained as legacy/archival material only. They are explicitly outside the current manuscript scope. The repository name still reflects the earlier package name.

## Current manuscript analyses

The current article is represented by the ligand-based notebook sequence **NB00–NB10**:

- ChEMBL_37 data retrieval and assay-aware curation for human MOR (CHEMBL233).
- Cell-based Ki aggregation and molecule-level pKi regression.
- Functional assay annotation and agonist/antagonist label curation.
- Molecular feature generation and frozen Kennard–Stone data partitions.
- Binding-affinity regression and functional efficacy classification.
- SHAP-based interpretation of molecular descriptors and Morgan environments.
- Robustness, Y-randomization, threshold/calibration and applicability-domain analyses.
- Stereochemistry-aware scaffold organization, mixed-efficacy neighborhoods and matched agonist–antagonist pairs.

The ten DCK notebooks and corresponding structural outputs remain in the repository for provenance and follow-up work only. They are marked as outside the current article in `manifests/notebook_manifest.csv`.

## Primary frozen results

- **Binding-affinity regression:** 2,342 molecules; Extra Trees with Mordred2D descriptors; held-out Kennard–Stone test R² = 0.6259, RMSE = 0.7720 and MAE = 0.5254 pKi units.
- **Functional classification:** 1,947 compounds in the CORE CLEAN dataset (1,293 agonists and 654 antagonists); Extra Trees with Morgan2048_r2 and Mordred2D; held-out ROC-AUC = 0.9608, PR-AUC = 0.9427 and MCC = 0.9034.
- **Explainability:** Morgan environments account for approximately 69.8% of the functional classifier's total mean absolute SHAP contribution; Mordred2D descriptors account for approximately 30.2%.
- **Scaffold organization:** 927 of 950 scaffold keys (97.6%) are class-pure; mixed-efficacy scaffolds contain 127 compounds (6.52% of CORE CLEAN).
- **Matched efficacy-switch pairs:** 27 non-redundant same-scaffold agonist–antagonist pairs have a median Tanimoto similarity of 0.808. The frozen classifier ranks the agonist member higher in 92.6% of pairs, while both members are correctly classified in 70.4% of pairs.

These values describe the frozen analyses and should be interpreted using the dataset definitions and split assignments supplied in this repository.

## Repository layout

```text
notebooks/
  01_machine_learning/      # NB00–NB10; current manuscript workflow
  02_docking/               # DCK00–DCK06; legacy archive, excluded from current article
data/
  curated/                  # Frozen ChEMBL_37-derived datasets
  splits/                   # Frozen Kennard–Stone and robustness split assignments
  feature_maps/             # Retained descriptors and fingerprint dictionaries
results/
  model_performance/        # CV, final metrics and frozen predictions
  explainability/           # SHAP importance, directionality and fragment mapping
  robustness/               # Split, curation, Y-randomization and calibration analyses
  applicability_domain/     # Binding and functional AD outputs
  chemotype_challenge/      # Scaffold-level and matched-pair analyses
docking/                    # Legacy structural outputs; outside current article scope
figures/
  main/                     # Includes current ligand-based and legacy structural figures
  supplementary/            # Includes ligand-based and legacy docking supplements
environment/
manifests/
docs/
```

## Reproducing the current article

Use the frozen ChEMBL_37-derived datasets and split assignments in `data/`; a new retrieval from a later live ChEMBL release is an updated analysis and is not expected to reproduce the frozen results exactly. The current manuscript workflow is NB00–NB10. The DCK notebooks, docking outputs, structural figures, and docking-specific environment file are not required to reproduce this article.

The exact order and current manuscript-scope flag for each notebook are listed in `manifests/notebook_manifest.csv`. See `docs/PAPER1_SCOPE.md`, `docs/NOTEBOOK_SCOPE.md`, and `docs/PAPER1_METHODS_LEDGER.md` for the scope and methods summary.

## Models

Large serialized `.joblib` model binaries are not committed to the core Git repository. The notebooks, frozen datasets, split assignments, model settings and predictions needed to rebuild/check the reported analyses are included.

## Data provenance and licensing

Processed bioactivity tables and derivatives originate from ChEMBL. ChEMBL identifies its data as available under the **Creative Commons Attribution-ShareAlike 3.0 Unported (CC BY-SA 3.0)** license. Retain ChEMBL attribution and comply with the source license when redistributing or adapting these data. Repository code is released under the MIT License; ChEMBL-derived data are not relicensed under MIT. See `LICENSE` and `DATA_AND_CONTENT_LICENSE.md`.

## Citation

A machine-readable `CITATION.cff` is provided. Add the final paper DOI and journal citation after publication.

## Repository naming note

The GitHub repository slug, `MOR-ML-Docking`, was created for an earlier integrated package and has not yet been renamed. The current manuscript itself is ligand-centric, as specified above.
