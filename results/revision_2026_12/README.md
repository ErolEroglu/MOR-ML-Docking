# December 2026 revision — benchmark results

This directory contains the additional model evaluation tables accompanying the manuscript revision. The original frozen study and docking files remain unchanged. The revised manuscript emphasizes scaffold-resolved ligand chemistry and functional-label ambiguity rather than docking.

## Contents

- R36: binding regression regularization and model complexity sensitivity.
- R38–R39: XGBoost, CatBoost and LightGBM regression/classification benchmarks.
- R41–R42: Chemprop D-MPNN cross-validation and Kennard–Stone test metrics.
- R45: paired scaffold-cluster bootstrap for continuous similarity scores.
- R48–R49: temporal validation and chirality sensitivity.
- R50: one-nearest-neighbor Tanimoto baseline; no fitted ML estimator.
- R53: Chemprop random and scaffold hold-outs.
- R55–R57: classification comparisons and paired error/MCC analysis against the hard-label 1-NN baseline.

## Interpretation and provenance

Hard-label 1-NN ROC-AUC is equivalent to balanced accuracy and is not the same as ROC-AUC from a continuous class score. The comparison does not establish equivalence between methods. Repeated evaluations of the historical KS set are exploratory sensitivity analyses, not an independent model-selection test. Chemprop notebooks are provided in `notebooks/03_revision/`; NB13 covers KS and five-fold CV, and NB14 covers the archived random/scaffold hold-outs.

The retrospective year-based validation is separate from a cross-source external validation. The previously discussed μOR-Ligand 683/598-molecule external cohorts and their preliminary scores are not included as verified results: the exact membership, label harmonization, source overlap and prediction archive have not been reproduced. The original and revision result tables should therefore not be presented as demonstrating independent cross-source performance.

Some revision analyses are represented here by summary tables only; this directory is not yet a complete end-to-end reproduction bundle. The original release inventory and checksums refer to the original frozen release.
