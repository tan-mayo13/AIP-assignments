# Assignment 2: Machine Learning for Predictive Pharmacovigilance

## Overview

This assignment explores the application of machine learning in pharmacovigilance by integrating adverse drug reaction information from FAERS with molecular information obtained from ChEMBL and DrugBank.

The objective is to investigate whether molecular descriptors and chemical fingerprints can be used as features for predicting potential drug safety signals.

## Objectives

- Integrate pharmacovigilance data with molecular drug information.
- Select and analyse at least 10 small-molecule drugs.
- Retrieve and process molecular structures using canonical SMILES.
- Generate molecular descriptors and chemical fingerprints.
- Develop machine learning models for predictive pharmacovigilance.
- Compare model performance using appropriate evaluation metrics.

## Data Sources

- **FAERS:** FDA Adverse Event Reporting System, providing spontaneous adverse event reports.
- **ChEMBL:** Database providing chemical and bioactivity information for drug molecules.
- **DrugBank:** Drug information and molecular structure resources.

## Methodology

### 1. Data Preparation

- Selected at least 10 small-molecule drug ingredients.
- Retrieved and mapped drug information across the available data sources.
- Obtained canonical SMILES representations for the selected compounds.
- Prepared the data for computational analysis.

### 2. Molecular Feature Extraction

Used RDKit to generate molecular features, including:

- Molecular descriptors.
- Morgan fingerprints.
- MACCS structural fingerprints.

These features represent different chemical properties and structural characteristics of the selected molecules.

### 3. Machine Learning Models

Implemented and compared the following classification algorithms:

- Logistic Regression
- Random Forest
- XGBoost

The models were trained using molecular features to investigate their ability to distinguish between the defined safety signal classes.

### 4. Model Evaluation

Model performance was assessed using:

- ROC-AUC
- Precision–Recall AUC (PR-AUC)
- F1-score
- Confusion matrices

Drug-held-out GroupKFold validation was used to reduce information leakage between training and validation data.

### 5. Visualisation

Generated visualisations to compare model performance and evaluate classification results.

## Tools and Technologies

- Python
- Jupyter Notebook
- Pandas
- NumPy
- RDKit
- Scikit-learn
- XGBoost
- Matplotlib
- Seaborn

## Conclusion

This assignment demonstrates how molecular information can be integrated with pharmacovigilance data to explore machine learning-based approaches for drug safety prediction.
