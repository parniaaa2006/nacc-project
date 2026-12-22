# NACC Dataset Documentation and Reproduction Guide

## 1. Official Data Source
- **Provider:** National Alzheimer's Coordinating Center (NACC)
- **Official Portal:** [https://naccdata.org/](https://naccdata.org/)
- **Access Date:** November 2024 (Phase 1 Access)
- **Data Access Agreement:** Access requires an approved data request from the NACC portal. Raw files are subject to NACC data usage policies and are therefore excluded from version control.

## 2. Required Raw Files
To run the analysis pipeline from scratch, place the following raw CSV files in the `data/` directory:
- `uds_raw.csv` (or the corresponding investigator UDS longitudinal export: e.g., `investigator_nacc*.csv`)
- `mri_raw.csv` (the standardized MRI scan metadata and volumetric measurements export)

## 3. Reproduction and Preprocessing Pipeline
The clean and merged analytical datasets are generated systematically by running `notebooks/uds_exploration.ipynb`:

1. **Step 1 (Ingestion & Initial Validation):**
   - The notebook loads raw UDS and MRI CSVs from `../data/`.
   - Structural checks, duplicate identification, and ID consistency tests are performed.

2. **Step 2 (Data Cleaning & Imputation Handling):**
   - Missing data codes (e.g., `-4`, `88`, `99` according to NACC data dictionary) are mapped to standard `NaN`.
   - Outliers and physiologically inconsistent values (e.g., volumetric outliers, IADL bounds) are filtered.
   - Cleaning audit logs are generated under `data/processed/`.

3. **Step 3 (Dataset Merging & Feature Derivation):**
   - UDS behavioral/cognitive records are aligned and merged with MRI scans based on subject IDs and session timestamps.
   - Derived clinical metrics (e.g., composite impairment profiles, cortical thickness metrics) are computed.

4. **Output Datasets:**
   - Preprocessing generates final analytical datasets under `data/processed/` (e.g., `merged_analysis_final.csv`, `mri_final.csv`, `uds_final.csv`) which are used for statistical visualizations and reporting.
