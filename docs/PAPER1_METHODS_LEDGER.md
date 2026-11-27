# Current manuscript methods ledger (public summary)

- **Manuscript:** Integrating Explainable Machine Learning and Scaffold-Resolved Chemical Diversity to Characterize Binding Affinity and Agonist–Antagonist Functional Behavior at the μ-Opioid Receptor
- **Target:** human μ-opioid receptor (MOR; CHEMBL233); frozen source release ChEMBL_37.
- **Binding endpoint:** cell-based Ki; molecule-level pKi regression dataset (N = 2,342).
- **Functional endpoint:** curated agonist-versus-antagonist labels; CORE CLEAN primary dataset (N = 1,947; 1,293 agonists and 654 antagonists), with FINAL STRICT and BROAD SENSITIVITY robustness layers.
- **Molecular representations evaluated:** Morgan fingerprints (radius 2, 2,048 bits), MACCS166, RDKit2D, Mordred2D and combined feature spaces.
- **Primary partitioning:** Kennard–Stone 80/20; model and feature selection restricted to training-only 5-fold cross-validation.
- **Binding final model:** Extra Trees regression with Mordred2D descriptors; held-out test R² = 0.6259, RMSE = 0.7720 and MAE = 0.5254 pKi units.
- **Functional final model:** Extra Trees classification with Morgan2048_r2 and Mordred2D descriptors, using a fixed probability threshold of 0.50; held-out ROC-AUC = 0.9608, PR-AUC = 0.9427 and MCC = 0.9034.
- **Explainability:** TreeSHAP on frozen models; Morgan bit-to-environment mapping retains observed hash collisions. Morgan environments account for approximately 69.8% of the functional model's total mean absolute SHAP contribution.
- **Robustness:** random/scaffold split sensitivity, 100 Y-randomizations, applicability-domain analysis, functional curation sensitivity, threshold sensitivity and descriptive calibration.
- **Scaffold-resolved analysis:** stereochemistry-aware Bemis–Murcko scaffold grouping, scaffold efficacy purity, mixed-efficacy neighborhoods, and non-redundant same-scaffold cross-class matched pairs.
- **Local efficacy challenge:** 27 non-redundant matched agonist–antagonist pairs; median pairwise Tanimoto similarity 0.808. The frozen classifier ranked the agonist member higher in 92.6% of pairs and correctly classified both members in 70.4% of pairs.

**Outside current manuscript scope:** receptor docking/redocking, structural-template analyses, ProLIF/IFP, and molecular dynamics. DCK notebooks and related outputs retained in this repository are legacy archival materials only.
