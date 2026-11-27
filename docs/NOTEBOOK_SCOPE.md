# Notebook scope and repository inventory

The repository contains **21** output-cleared canonical notebooks, divided into two distinct groups:

- **11 ligand-based machine-learning/data notebooks (NB00–NB10):** these form the computational workflow for the current manuscript.
- **10 docking notebooks (DCK00, DCK01, DCK01b, DCK01c, DCK02, DCK03, DCK04, DCK05, DCK05b and DCK06):** these are legacy archival notebooks from the earlier integrated package and are excluded from the current manuscript.

`manifests/notebook_manifest.csv` is the authoritative execution-order list. Its `paper1_scope` field is set to `yes` for NB00–NB10 and `no` for the DCK notebooks. Development versions and superseded notebooks are intentionally excluded.

**Reproduction note:** only NB00–NB10 are required for the current ligand-centric article. Do not run or interpret DCK outputs as part of this manuscript.
