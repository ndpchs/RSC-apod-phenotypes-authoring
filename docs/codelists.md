
# Codelists

Please feel free to [Contact us](mailto:rsc_phenotypes@phc.ox.ac.uk) if you any questions about a particular codelist or about anything else in this repository. 

------

A codelist in this repository is a list of codes that are needed to execute the logic of a particular phenotype, along with associated codelist metadata.

Other terms used for codelists are value sets, subsets, and code sets.

The page for each codelist in the repository has three sections

| Section | Contents |
|--|--|
| About this codelist | This is information such as notes on how and why the codelist was constructed, and also details of the SNOMED release that the logical definition was last revised for, and against which the expansion was made |
| Logical Definition |The logical definition is a definition of the desired membership of a codelist that makes use of the hierarchical nature of a code system like SNOMED CT.|
| Expansion |The expansion is the explicit list of codes produced by applying the rules in the logical definition against a specific SNOMED CT release. In practical terms, the list of codes can be equated with the "expansion".|

"logical definition" and "expansion" are standard terms from HL7/FHIR terminology practice.

The expansion is also sometimes known as the extensional definition, or the flat list.

The logical definition is also sometimes known as the intensional definition, or more loosely the "ECL definition".

At present, all codelists in this repository are SNOMED CT codelists.

The logical definition is used by the authors of the codelist, but can also be useful to codelist users as it often expresses important information about the codelist authors' intentions.



## Logical Definition

The logical definitions in this repository follow a standard pattern of clauses of these forms

1. include A and all its descendants
1. include concept B (but not its descendants)
1. exclude C and all its descendants
1. exclude concept D (but not its descendants)

Sometimes (in this repository and elsewhere) a logical definition consists of only type (2) clauses from the list above, i.e. it is simply a list of individual concepts. In this case the distinction between the logical definition and the expansion blurs.

## <a id="Expansion"></a>Expansion

The SNOMED CT release against which the expansion is made is stated.

The expansions can be downloaded using a button in the expansion section, or on the codelist index page.

We advise that for long term access relevant codelists should be reproduced as supplementary information in any publications.

### EMIS namespace codes

The codelists presented here contain some codes from the EMIS namespace. For the majority of records in the RSC dataset, EMIS namespace codes are mapped to UK release SNOMED codes using tables provided by EMIS as part of the data provisioning process. There remain a small number of codes that are not mapped by such a process and these remain as codes of the form (1-8 digits)-100006-(3 digits), 

e.g. 2010031000006100 | Acute infective exacerbation of asthma |

Expansions of logical definitions are supplemented using information provided by EMIS, that links many of the EMIS namespace codes into the SNOMED UK release hierarchy. For certain EMIS namespace concepts it is necessary to add explicit clauses to include single concepts in the logical definition.

### Inactive concepts

Codelists are supplemented with data from the NHS England History Substitution Table.

## Curation

The codelists in this repository are focused on **analysing** health records rather than specifying pick lists of codes for **entry** into health records. As such they contain inactive codes. They also sometimes include codes that should not have been entered into records, but where experience shows that such codes are encountered in records. As such these lists must **never** be used as the sole basis of codelists for data entry.

The curation of the codelists is also focused on primary care and therefore the lists may not be so appropriate for analysing secondary or tertiary care records.

The RSC codelists are curated by a team of GPs with terminology expertise, using an in-house tooling workflow for initial construction and maintenance across SNOMED CT releases.

<a id="Versioning"></a>
For each SNOMED CT release for which we publish expansions, the logical definitions are checked. Changes in the expansion, or changes to the active status of items in the logical definition, are flagged automatically to the curators by our in-house tooling. The "logical definition version" date is the latest date that a change was made to the logical definition.

For local RSC users, the RSC codelist numbering is aligned with identifiers in the in-house system. For example, RSC-C7199 corresponds to TADDS variable 7199.

## Use of codelists in phenotypes

Non-template phenotype definitions reference specific codelists as algorithm parameters.

The same codelist can be reused in more than one phenotype. For example, RSC-C7221 appears in both the ECLD phenotype (RSC-PH19) and the ARI phenotype (RSC-PH20) as part of their combined condition codelists.

A single phenotype may also use multiple codelists. For example RSC-PH27 uses both RSC-C7529 and RSC-C7654.

## Usage data
<a id="Usage_data"></a>

Usage data in the codelist expansions are derived from two NHS sources:

* Clinical (non-medications) codes : [[MI] SNOMED Code Usage in Primary Care](https://digital.nhs.uk/data-and-information/publications/statistical/mi-snomed-code-usage-in-primary-care) (Contains information from NHS England, licenced under the current version of the Open Government Licence)
* Medications codes: [English Prescribing Dataset (EPD) with SNOMED Code](https://opendata.nhsbsa.net/dataset/english-prescribing-dataset-epd-with-snomed-code) (NHSBSA Copyright 2021-2026)

Data are expressed as the usage of a particular code as a percentage of the total usage of all the codes in the expansion.

In order to allow a basic distinction between recent and more historic usage data, "Usage" and "Usage(historic)" are provided. The former represents recent usage, and the latter gives a usage across a longer time period.

The volumes, and availability of data from the two sources differ, so the time periods for which data are presented are different:

|| "Usage" | "Usage (historic)"  |
|---|---|---|
|Clinical (non-meds)| 1 Aug 2025 to 31 July 2026|1 Aug 2011 to 31 July 2026| 
| Meds | August 2026 | November 2020 and August 2026 | 

Note that these usage statistics are purely indicative to help assess the approximate relative importance of codes in codelists, and to help to determine whether any possibly contentious inclusion or exclusion decisions are likely to generate significant differences in phenotype results. The source NHS data should be used for formal analyses. 

Also note that these figures are derived from national data: usage in the RCGP-RSC databases may vary.

The nationally published data does not included EMIS codes. These are shown with usage as N/A (not available) and are sorted to a position just above codes with a usage of 0.00%.




