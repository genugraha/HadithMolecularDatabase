# Hadith-Derived Molecular Database

**A 3D-optimized, open-access molecular database of natural products derived from classical Hadith literature, curated for High-Throughput Virtual Screening (HTVS) and Computer-Aided Drug Discovery (CADD).**

![Open Access](https://img.shields.io/badge/Open%20Access-Yes-success)
![Format](https://img.shields.io/badge/Format-SDF%20%7C%20XLSX-blue)
![License](https://img.shields.io/badge/License-MIT-green)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.22102026.svg)](https://doi.org/10.5281/zenodo.22102026)

---

## Overview
This repository contains a curated, 3D-optimized molecular database of natural products derived from classical ethnobotanical texts (Al-Hadith). It is explicitly designed to accelerate computer-aided drug discovery by providing ready-to-use, biologically relevant ligand conformations for High-Throughput Virtual Screening (HTVS) and Molecular Docking campaigns.

## Dataset Curation Pipeline
The library was generated from an initial pool of 6,288 botanical entities and processed through a rigorous, multi-layered chemoinformatic pipeline:

1. **Structural Deduplication**
2. **Drug-likeness Evaluation** (Lipinski's Rule of Five)
3. **Reactive Scaffold Elimination** (PAINS filters)
4. **Deep Learning-based ADMET Profiling** (DMPNN architecture)
5. **3D Conformational Optimization** (NOVA ForceField in YASARA-Structure at physiological pH 7.4)

## Repository Structure & Tiered Output
The dataset is stratified into four specific archives based on probability thresholds for pharmacokinetics and toxicity, allowing researchers to choose the optimal chemical space for their specific downstream applications.

Each `.rar` archive contains:
* `*.sdf` files: 3D-energy minimized structural coordinates of the ligands.
* `*.xlsx` file: Comprehensive metadata containing Canonical SMILES, LOTUS IDs, and botanical taxonomy mapping.

### Available Datasets:
* 📦 **`herg_dili_ames_0.7.rar` (Tier 1: High-Confidence ADMET)**  
  Retains compounds with optimal intestinal permeability and metabolic stability suitable for standard regulatory pathways.
* 📦 **`herg_dili_ames_0.5.rar` (Tier 2: Moderate ADMET)**  
  Maintains structural diversity for exploratory novel target discovery while preserving minimum safety bounds.
* 📦 **`car_gen_0.7.rar` (Tier 3: Safe Toxicity)**  
  Excludes scaffolds with a high probability of mutagenic or pro-carcinogenic properties.
* 📦 **`car_gen_0.5.rar` (Tier 4: Ultra-Safe Toxicity)**  
  The final culmination of the pipeline (518 compounds). Represents candidates with maximal predictive safety profiles, optimized for ethnobotanical validation and translational medicine.

## How to Use
1. Download the preferred `.rar` archive based on your screening stringency requirements.
2. Extract the archive to your local directory.
3. The `.sdf` files are universally compatible with major molecular modeling software (e.g., AutoDock Vina, Schrödinger, YASARA, Discovery Studio).
4. Cross-reference the 3D structures with the provided Excel (`.xlsx`) file to track the origin of the botanical species and SMILES strings.

## Citation

If you utilize this database in your research, please cite our official dataset repository:

> **Nugraha, G., Indriani, O., & Delsy, E. V. Y. (2026).** *From Classical Texts to In Silico Discovery: A 3D-Optimized, Open-Access Molecular Database of Hadith-Derived Natural Products* (v1.0.0) [Data set]. Zenodo. https://doi.org/10.5281/zenodo.22102026

*(Note: A peer-reviewed methodological article detailing the construction of this database is currently under review).*

## License
This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
