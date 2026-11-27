# Public data dictionary

## `data/curated/`
- `CHEMBL233_binding_Ki_cell_based_FINAL...csv`: molecule-level cell-based Ki regression dataset; target `pKi`.
- `CHEMBL233_agonist_antagonist_CORE_CLEAN...csv`: primary functional classification dataset; target `binary_label` (agonist=1, antagonist=0).
- `...FINAL_STRICT...` and `...BROAD_SENSITIVITY...`: prespecified curation-sensitivity datasets.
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
Contains stereochemistry-aware scaffold analyses, same-scaffold cross-class matched pairs and mixed-efficacy challenge metrics. The `NB10_DOCKING_DISCOVERY_CANDIDATE_MASTER...` table is retained for follow-up work and is not part of the current manuscript evidence.

## Legacy archival content
The `docking/` directory contains receptor/redocking validation, ligand-preparation QC, docking summaries and matched-pair interaction-fingerprint outputs from the earlier integrated package. These files are retained for provenance/follow-up work only and are excluded from the current manuscript. The same exclusion applies to DCK notebooks and docking-specific figures.
