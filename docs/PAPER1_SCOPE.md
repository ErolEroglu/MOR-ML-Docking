# Current manuscript scope

**Manuscript title:** Integrating Explainable Machine Learning and Scaffold-Resolved Chemical Diversity to Characterize Binding Affinity and Agonist–Antagonist Functional Behavior at the μ-Opioid Receptor

The current article is a ligand-centric study of human μ-opioid receptor (MOR; CHEMBL233) binding affinity and agonist–antagonist functional behavior using the frozen ChEMBL_37 dataset.

## Included

- Assay-aware curation of the cell-based Ki binding-affinity dataset and molecule-level pKi endpoint.
- Curation of the agonist–antagonist functional dataset, with CORE CLEAN as the primary analysis set and FINAL STRICT / BROAD SENSITIVITY as curation-sensitivity layers.
- Molecular descriptor and fingerprint generation, frozen Kennard–Stone partitioning, and training-only model/feature selection.
- Binding-affinity regression and agonist–antagonist classification.
- SHAP-based interpretation of descriptor and Morgan-environment contributions.
- Robustness analyses, including random/scaffold split sensitivity, Y-randomization, threshold sensitivity, calibration and applicability-domain assessment.
- Stereochemistry-aware scaffold analysis, mixed-efficacy chemical neighborhoods, and matched same-scaffold agonist–antagonist pairs.

## Excluded

- Receptor docking and redocking.
- Protein–ligand interaction fingerprints (including ProLIF/IFP analyses).
- Receptor structural-template comparisons and docking-state analyses.
- Molecular-dynamics system preparation, equilibration, production and trajectory analyses.

## Repository clarification

The repository was initially assembled as an integrated machine-learning and docking package. The current manuscript workflow is **NB00–NB10**. The DCK00–DCK06 notebooks, `docking/` outputs, and docking-specific figures are retained as legacy archival materials for provenance/follow-up work only; they are not part of this article and should not be cited as evidence for its conclusions. The notebook-scope flags in `manifests/notebook_manifest.csv` identify this distinction.
