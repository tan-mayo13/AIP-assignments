# AI in Pharmacovigilance

A collection of assignments and computational projects exploring the application of Artificial Intelligence, Machine Learning, and Bioinformatics in Pharmacovigilance.

## About This Repository

This repository contains coursework completed as part of the **AI in Pharmacovigilance** course at Mahindra University.

The work explores computational approaches for identifying potential adverse drug reactions (ADRs), analysing drug safety signals, and investigating the application of machine learning and biomedical text mining in pharmacovigilance.

The repository consists of two assignments and a mini-project, covering different aspects of computational drug safety analysis.

## Repository Structure

```text
AIP-assignments/
│
├── README.md
│
├── tanmayee_assignment1/
│   └── README.md
│
├── tanmayee_assignment2/
│   └── README.md
│
└── se23ucab020_mini_project/
    └── README.md
```

Each folder contains the respective assignment files, Jupyter Notebooks, and supporting resources.

## Assignments and Projects

### 1. Assignment 1 – FAERS-Based Adverse Drug Reaction Signal Detection

**Folder:** `tanmayee_assignment1`

This assignment focuses on analysing adverse event reports from the FDA Adverse Event Reporting System (FAERS).

The work involves data preprocessing, exploratory analysis, and statistical disproportionality analysis to identify potential drug–adverse event associations.

**Key methods:**
- FAERS data preprocessing and integration.
- Drug and adverse reaction analysis.
- Proportional Reporting Ratio (PRR).
- Reporting Odds Ratio (ROR).
- Confidence interval estimation.
- Chi-square and Fisher's exact tests.

**Key outcome:** Identification of potential drug safety signals, including the Elmiron–retinal pigmentation association.

### 2. Assignment 2 – Machine Learning for Predictive Pharmacovigilance

**Folder:** `tanmayee_assignment2`

This assignment explores the integration of pharmacovigilance data and molecular information to investigate machine learning approaches for drug safety prediction.

The workflow combines FAERS-derived safety information with molecular features obtained using ChEMBL and RDKit.

**Key methods:**
- Drug information retrieval and molecular structure processing.
- Canonical SMILES retrieval.
- Molecular descriptor calculation.
- Morgan and MACCS fingerprints.
- Empirical Bayes-based safety signal labelling.
- Logistic Regression.
- Random Forest.
- XGBoost.
- Drug-held-out validation.
- Model performance evaluation and bootstrap confidence intervals.

**Key outcome:** Evaluation of machine learning models for identifying relationships between molecular characteristics and potential drug safety signals.

### 3. Mini-Project – Literature-Based Pharmacovigilance Analysis

**Folder:** `se23ucab020_mini_project`

This mini-project investigates the use of biomedical literature mining and Natural Language Processing (NLP) to support pharmacovigilance research.

The project focuses on the Elmiron (pentosan polysulfate sodium)–retinal pigmentation association, identified during the FAERS analysis.

Biomedical literature from PubMed is explored to identify relevant publications and investigate drug–adverse event associations.

**Key methods:**
- PubMed literature retrieval.
- Biomedical text preprocessing.
- Named Entity Recognition (NER).
- Drug and adverse event synonym matching.
- Drug–ADR co-occurrence analysis.
- Literature prioritisation.

**Key outcome:** Exploration of how biomedical literature mining can complement spontaneous adverse event reporting systems in drug safety investigations.

## Technologies and Tools

The assignments use a combination of programming, data analysis, molecular informatics, and machine learning tools.

| Category | Technologies |
|---|---|
| Programming | Python |
| Development Environment | Jupyter Notebook |
| Data Processing | Pandas, NumPy |
| Statistical Analysis | SciPy |
| Data Visualisation | Matplotlib, Seaborn |
| Molecular Informatics | RDKit, ChEMBL |
| Machine Learning | Scikit-learn, XGBoost |
| Biomedical Literature | PubMed, scispaCy |
| Pharmacovigilance Database | FAERS |

## Overall Learning Objectives

Through these assignments and the mini-project, the work aims to:

- Understand the role of computational methods in pharmacovigilance.
- Explore spontaneous adverse event reporting databases.
- Identify potential drug safety signals using statistical methods.
- Apply molecular representations and machine learning algorithms to drug safety analysis.
- Explore NLP and biomedical literature mining for adverse event investigation.
- Understand how different data sources can complement one another in pharmacovigilance research.

## Important Note

FAERS-based disproportionality measures and literature-based associations identify potential safety signals. They do not independently establish a causal relationship between a drug and an adverse event.

Machine learning predictions are exploratory and require further validation before any clinical or regulatory application.
