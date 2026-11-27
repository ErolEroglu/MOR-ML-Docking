# Environment notes

The current manuscript workflow is the ligand-based NB00–NB10 notebook sequence, originally executed in Google Colab. The requirements file `requirements_ml.txt` documents the principal machine-learning and cheminformatics dependencies; it is not a byte-identical environment lock.

The repository also retains a separate `requirements_docking.txt` file and DCK notebooks from an earlier integrated workflow. These describe legacy docking work and are not required to reproduce the current manuscript.

For exact reproduction of the current article, use the frozen ChEMBL_37-derived datasets, feature maps, split assignments, analysis notebooks and result tables in this repository. A fresh run against a later live ChEMBL release is an updated analysis, not an exact reproduction. Receptor/ligand hashes and docking run manifests relate only to the archived structural work, not to the current manuscript.
