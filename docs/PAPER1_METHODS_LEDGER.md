# Paper 1 methods ledger (public summary)

- Target: human MOR / CHEMBL233; frozen source release ChEMBL_37.
- Binding endpoint: cell-based Ki; molecule-level pKi regression.
- Functional endpoint: curated agonist vs antagonist labels; CORE CLEAN primary dataset, FINAL STRICT and BROAD SENSITIVITY robustness layers.
- Primary features: Morgan r=2/2048, MACCS166, RDKit2D, Mordred2D and combined spaces.
- Primary split: Kennard–Stone 80/20; model/feature selection confined to training-only 5-fold CV.
- Binding final model: Extra Trees + Mordred2D.
- Functional final model: Extra Trees + Morgan2048_r2 + Mordred2D; fixed threshold 0.50.
- Explainability: TreeSHAP on frozen models; Morgan bit-to-environment mapping retains hash collisions.
- Robustness: random/scaffold split sensitivity, 100 Y-randomizations, AD, functional threshold sensitivity and descriptive calibration.
- Chemotype stress test: stereochemistry-aware Bemis–Murcko mixed-efficacy neighborhoods and same-scaffold cross-class pairs.
- Structural templates: 9PXU inactive, 8EF6 primary active, 8EFO secondary active ensemble after prospective structural/redocking validation.
- Docking: Vina 1.2.7, exhaustiveness 32, 20 modes, seeds 13/42/2026; rank 1 not biologically privileged.
- IFP: ProLIF 2.2.1; balanced top-10 poses per seed as the primary occupancy layer and all retained poses as sensitivity; inferential unit is the matched agonist–antagonist pair.
