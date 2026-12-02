# Assignment 1: Drug Safety Signal Detection Using FAERS Data

## Overview

This assignment focuses on identifying potential adverse drug reactions (ADRs) using data from the FDA Adverse Event Reporting System (FAERS).

The analysis uses the 2021 Q3 FAERS dataset to investigate drug-related adverse events, understand reporting patterns, and identify potential drug–ADR safety signals using statistical disproportionality analysis.

## Objectives

- Understand and explore the FAERS database.
- Clean and preprocess demographic, drug, and reaction data.
- Analyse adverse event reporting patterns across different drugs and patient demographics.
- Identify potential drug–ADR associations.
- Apply statistical methods to detect disproportionate reporting signals.
- Examine trends in adverse event reporting.

## Dataset

**Source:** FDA Adverse Event Reporting System (FAERS)

**Data period:** 2021 Quarter 3 (2021 Q3)

The analysis uses the following FAERS data tables:

- DEMO: Patient demographic and case information.
- DRUG: Drug information and role codes.
- REAC: Reported adverse reactions.

## Methodology

1. Data Loading: Imported the DEMO, DRUG, and REAC datasets.
2. Data Preprocessing: Cleaned the datasets, handled duplicates, and merged the relevant tables.
3. Drug Analysis: Examined reported drugs and focused on Primary Suspect (PS) drug records.
4. Adverse Event Analysis: Identified frequently reported adverse reactions and drug–ADR combinations.
5. Signal Detection: Applied the following statistical measures:
   - Proportional Reporting Ratio (PRR)
   - Reporting Odds Ratio (ROR)
   - 95% Confidence Intervals
   - Chi-square test
   - Fisher's exact test
6. Trend Analysis: Examined reporting patterns over the available reporting period.
7. Visualisation: Generated plots to present demographic distributions, drug-related events, and safety signals.

## Key Findings

One of the identified signals was the association between **Elmiron (pentosan polysulfate sodium) and retinal pigmentation**.

The association was observed in 164 reports, with the following disproportionality measures:

- PRR: 169,266.8197
- ROR: 254,944.5802
- 95% Confidence Interval: 35,589.9937–1,826,264.4161

Other notable signals included Parsabiv–shunt stenosis and Paragard T 380A–foreign body in reproductive tract.

These findings represent statistical signals in spontaneous reporting data and do not establish causality.

## Tools and Technologies

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- SciPy

## Output Files

- `FAERS_signals.csv`: Identified drug–ADR signals and their statistical measures.
- Visualisation outputs: Graphs generated during the analysis.

## Conclusion

This assignment demonstrates how pharmacovigilance data can be analysed using statistical signal detection methods. FAERS data provides an opportunity to identify potential safety concerns and generate hypotheses for further investigation.
