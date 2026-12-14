# Acute Respiratory Infection (ARI)

## Brief Description

Identification of new cases of acute respiratory infection (ARI). 

## Tags

ARI, acute

## Overview

This phenotype identifies new cases of acute respiratory infection (ARI) in primary care records using a combination of curated SNOMED CT codelists for defining conditions for ARI. An interval rule reduces double-counting from follow-up consultations during the same illness period. This implementation is a partial operational definition of ARI. Applied across populations, the phenotype supports incidence estimation, cohort construction, and derivation of a patient-level variable for downstream analysis.

This phenotype is part of the algorithm discussed in further detail in [https://pubmed.ncbi.nlm.nih.gov/39212059](https://pubmed.ncbi.nlm.nih.gov/39212059){: target="_blank" }.

| The following phenotypes are also part of this general algorithm: |
|----------|
| RSC-PH5 |
| RSC-PH6 |
| RSC-PH7 |
| RSC-PH8 |
| RSC-PH9 |
| RSC-PH10 |
| RSC-PH11|
| RSC-PH12 |
| RSC-PH13|
| RSC-PH14 |
| RSC-PH15 |
| RSC-PH16 |
| RSC-PH17 |
| RSC-PH18 |
| RSC-PH19 |
| RSC-PH20 |

SEE_ARI_BLAH_BLAH

## Template usage

This phenotype applies template phenotype T:RSC-PH1.

See the template for details of the algorithm.

The template requires these parameters to be specified:

| Parameter            | Value                                   |
|----------------------|-----------------------------------------|
| `patient_record`     | _To be specified on execution_           |
| `observation_window` | _To be specified on execution_          |
| `condition_codelist` | `ari_combined`                          |
| `interval`           | _To be specified on execution_ (default=28 days) |



| `ari_combined` is the union of the following codelists: |
|----------|
| RSC-C7211 |
| RSC-C7213 |
| RSC-C7214 |
| RSC-C7205 |
| RSC-C7208 |
| RSC-C7210 |
| RSC-C7206 |
| RSC-C7204 |
| RSC-C7197 |
| RSC-C7212 |
| RSC-C7215 |
| RSC-C7216 |
| RSC-C7221 |
| RSC-C7199 |
| RSC-C7223 |
| RSC-C7222 |



## Condition notes

See the codelists for further information on the definition of this condition.

## Data Visualisation Flavour

Acute
