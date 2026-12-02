# Mini Project: Literature-Based Analysis of Drug–Adverse Event Associations

## Overview

This mini-project explores the use of biomedical literature mining for investigating potential drug–adverse drug reaction (ADR) associations.

The project focuses on Elmiron (pentosan polysulfate sodium) and its association with retinal pigmentation, a safety signal identified during the analysis of FAERS data in Assignment 1.

Biomedical literature is analysed to identify mentions of the drug and associated adverse events, providing an additional source of information for pharmacovigilance research.

## Objectives

- Retrieve relevant biomedical literature from PubMed.
- Process and preprocess biomedical abstracts.
- Identify drug and adverse event mentions in scientific literature.
- Recognise different names and synonyms associated with the selected drug and adverse event.
- Identify drug–ADR co-occurrences in literature.
- Explore how text mining can support pharmacovigilance signal investigation.

## Study Focus

**Drug:** Elmiron (Pentosan polysulfate sodium)

**Adverse Event:** Retinal pigmentation

**Literature Source:** PubMed

## Methodology

### 1. Literature Retrieval

Collected relevant PubMed abstracts using search terms related to:

- Elmiron
- Pentosan polysulfate sodium
- Retinal pigmentation
- Pigmentary maculopathy

### 2. Text Preprocessing

Processed the retrieved abstracts to prepare them for text analysis. This included cleaning and normalising the text.

### 3. Biomedical Named Entity Recognition

Explored biomedical named entity recognition (NER) using scispaCy, with a dictionary-based approach as an alternative for identifying drug and adverse event mentions.

### 4. Synonym Matching

Used drug and adverse event synonyms to identify different references to the same entities across the literature.

### 5. Drug–ADR Association Analysis

Analysed the co-occurrence of drug and adverse event mentions within biomedical abstracts to identify potentially relevant literature.

### 6. Literature Prioritisation

Explored ways to prioritise relevant publications based on the presence of the selected drug and adverse event mentions.

## Tools and Technologies

- Python
- Jupyter Notebook
- PubMed
- scispaCy
- Pandas
- Regular Expressions
- Natural Language Processing (NLP)

## Expected Outcome

The project aims to demonstrate how biomedical literature mining and natural language processing can complement traditional pharmacovigilance approaches.

By investigating the Elmiron–retinal pigmentation association, the project explores how relevant scientific publications can be identified and prioritised for further review.

## Conclusion

This mini-project demonstrates the potential of text mining and biomedical NLP for supporting drug safety investigations. Literature-based analysis provides complementary evidence to spontaneous adverse event reporting systems and can help researchers investigate previously identified safety signals.
