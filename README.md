# MLSF Exploration: ML Scoring for Virtual Screening on the ACHE Target

**Aanchala Bhongade** | MSc Data Science, University of Bristol

## Overview
An exploratory analysis applying machine learning to acetylcholinesterase (ACHE) active/inactive classification using molecular fingerprints, conducted as preparation for a PhD application in AI for structure-based virtual screening.

## What This Contains
- Loading and visualising ACHE active/inactive molecules from SMILES (RDKit)
- Computing Morgan fingerprints (radius 2, 2048 bits) and Tanimoto similarity matrices
- UMAP dimensionality reduction and visualisation
- Training and comparing four ML classifiers (RF, XGBoost, SVM, ANN)
- Comparing K-Means clustering with Butina clustering (from the MLSF-protocol)

## Key Findings
- **SVM achieved the highest PR-AUC (0.928)**, outperforming the neural network (0.886)
- Active molecules show high internal similarity (Tanimoto 0.593) while inactives are diverse (0.161)
- Butina clustering (143 clusters) produces chemically meaningful groupings vs K-Means geometric cuts

## Data Source
Molecular data from the [MLSF-protocol](https://github.com/vktrannguyen/MLSF-protocol) repository (Tran-Nguyen, V. K., Junaid, M., Simeon, S. & Ballester, P. J. A practical guide to machine-learning scoring for structure-based virtual screening. Nat. Protoc. 18, 3460–3511 (2023)).

## Tools Used
Python, RDKit, scikit-learn, XGBoost, UMAP, Matplotlib

## Learning
- The featurise -> train -> evaluate workflow is structurally identical to my NLP and cosmology pipelines — the domain changes, but the methodology transfers.
- SVM outperforming ANN on this data reinforced my understanding that representation quality (Morgan fingerprints capture relevant substructures) often matters more than model complexity, a principle I have seen in my own text classification work.
- The Tanimoto asymmetry between actives and inactives made clear why training set composition and benchmark design are so critical.
