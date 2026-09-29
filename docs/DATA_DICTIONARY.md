# Public data dictionary

## `data/curated/`
- `CHEMBL233_binding_Ki_cell_based_FINAL...csv`: molecule-level cell-based Ki regression dataset; target `pKi`.
- `CHEMBL233_agonist_antagonist_CORE_CLEAN...csv`: primary functional classification dataset; target `binary_label` (agonist=1, antagonist=0).
- `...FINAL_STRICT...csv` and `...BROAD_SENSITIVITY...csv`: prespecified curation-sensitivity datasets.
- `CHEMBL233_functional_assay_dictionary_AUTO...csv`: assay-level functional annotation/provenance used in label curation.

## `data/splits/`
For both binding and functional tasks, the directory contains frozen Kennard–Stone assignments and the random/scaffold assignments used only for robustness analysis.

## `data/feature_maps/`
Contains retained descriptor lists, the MACCS dictionary, Morgan hashed-bit environment dictionaries and a combined-feature summary. Morgan dictionaries preserve observed environments because hashed bits may contain collisions.

## `results/model_performance/`
Contains training-only CV summaries, baseline-vs-tuned selection records, final model metrics, and frozen train/test predictions.

## `results/explainability/`
Contains global SHAP importance, descriptor directionality, Morgan-vs-Mordred attribution shares, Morgan fragment summaries/high-impact examples, and train-vs-test ranking stability.

## `results/robustness/`
Contains random/scaffold sensitivity, functional curation sensitivity, 100-permutation Y-randomization, threshold sensitivity and descriptive calibration bins.

## `results/applicability_domain/`
Contains binding leverage AD, functional hybrid Morgan-Tanimoto + Mordred-leverage AD, and AD-stratified performance.

## `results/chemotype_challenge/`
Contains stereochemistry-aware scaffold analyses, same-scaffold cross-class matched pairs, mixed-efficacy challenge metrics and the docking-discovery candidate cohort.

## `docking/`
Machine-readable Paper 1 structural outputs, organized into receptor/redocking validation, ligand representation QC, docking summaries, and matched-pair IFP/statistics.
