Phenotyping algorithms can be uploaded to the Concept Library using a combination of YAML and CSV files. There are two main components:
1. The phenotype definition file (formatted as YAML file) and,  
2. One or more Concepts with linked teminology files (also known as codelists), stored as; inline, a csv or a reference to an existing Concept.

## Phenotype definition file

The YAML file is used to record metadata fields capturing information about the algorithm, the data sources, controlled clinical terminologies and other information.

```yaml
title: Anxiety
author:
- Matthew J Carr
- Sarah Steeg
- Roger T Webb
- Nav Kapur
- Carolyn A Chew-Graham
- Kathrym M Abel
- Holly Hope
- Matthias Pierce
- Darren M. Ashcroft
type: Disease or Syndrome
agreement_date: 01/01/2010
valid_event_data_range: 01/01/2020 - 31/10/2020
sex:
- Female
- Male
collections:
- 20
phenoflowid: 4
description: |-
  Using electronic health records from 1714 UK general practices registered with the Clinical Practice Research Datalink we examined incidence and event rates of depression and anxiety disorders, self-harm, prescriptions for antidepressants and benzodiazepines and GP referrals to mental health services per 100,000 person-months, before, during and after the peak of the Covid-19 emergency.  

  Analyses were stratified by gender, age group and practice-level Index of Multiple Deprivation quintile.
publications:
- Matthew J Carr, Sarah Steeg, Roger T Webb, Nav Kapur, Carolyn A Chew-Graham, Kathrym M Abel, Holly Hope, Matthias Pierce, Darren M. Ashcroft, Primary care contact for mental illness and self-harm before during and after the peak of the Covid-19 pandemic in the UK: cohort study of 13 million individual". 2020.
data_sources:
- 5
- 6
concepts:
- Anxiety - Primary Care:
   - type: csv
   - coding_system: 5
   - filepath: ./path/to/file.csv
```

### The required Phenotype metadata fields are:

**title** (string): Phenotype (long) name  
**type** (string): Type of phenotype (a list of valid Phenotype types is available [here](https://conceptlibrary.saildatabank.com/reference-data/))  
**author** (list of strings): list of phenotype authors  
**sex** (list of strings): list of sexes valid for the phenotype  
**concepts** (list of concept objects): A list of concept objects  

### Additional Phenotype metadata fields are available:

**agreement_date** (list of strings): DD/MM/YYYY date of Phenotype agreement  
**valid_event_data_range** (list of strings): DD/MM/YYYY date range for events  
**description** (string): Markdown text field providing a description of the Phenotype  
**implementation** (string): Markdown text field providing details on the implementation of the phenotype  
**primary_publication** (string): Citation of the primary publication  
**primary_publication_link** (string): Link to the primary publication  
**primary_publication_doi** (string): DOI linking to the primary publication  
**publications** (list of strings): list of publications  
**tags** (list of ints): List of tag ids that are associated with this Phenotype (a list of valid tag ids is available [here](https://conceptlibrary.saildatabank.com/reference-data/))  
**collections** (list of ints): List of collection ids that are associated with this Phenotype (a list of valid collection ids is available [here](https://conceptlibrary.saildatabank.com/reference-data/))  
**data_sources** (list of ints): List of data source ids that the Phenotype sources information from (a list of valid data source ids is available [here](https://conceptlibrary.saildatabank.com/reference-data/)). The data sources available in the Phenotype Library have been sourced from [HDR Gateway](https://www.healthdatagateway.org/).  
**validation** (string): evidence of validation used as evidence of phenotype robustness, examples:  
_prognostic_: the ability to replicate known prognostic associations  
_aetiologic_: the ability to replicate known associations with risk factors  
_genetic_: the abity to replicate associations with known regions or variants  
_cross-source_: has the algorithm been evaluated in a similar external data source  
_casenote review_: has the algorithm been validated through manual review of clinical notes (this usually would result to PPV, NPV values)  
_cross-country_: has the algorithm been evaluated in a similar external healthcare system  
_ehr sources_: has the algorithm been evaluated across multiple EHR sources  
_clinical_:  
_risk factors_: does the algorithm account for associated risk factors  
**group** (number): Group permitted access to this phenotype  
**group_access** (number): Type of access permitted to the group (No access/View/Edit)  
**world_access** (number): Type of access permitted to everyone else (No access/View)  

### Deprecated fields:

**phenotype_uuid** (list of strings): Unique universal phenotype identifier, generated using the shortuuid [Python module](https://pypi.org/project/shortuuid/).  
## Defining a concept

With a csv file:
```yaml
- [concept name] (string): The name of the concept
  - type: csv
  - code_column (optional, string): The header of the column which stores the code,  
      if it is not present the package will look for a column similar to 'code'
  - description_column (optional, string): The header of the column which stores the description,  
      if it is not present the package will look for a column similar to `description`
  - coding_system (string): The coding system contained in the concept (a list of valid  
      coding systems is available [here](https://conceptlibrary.saildatabank.com/reference-data/))
  - filepath (string): Location of the csv file, e.g. C:/myphenotype/myconcept.csv
```

By entering the codes as a list:
```yaml
- [concept name] (string): The name of the concept
  - type: inline
  - coding_system (string): The coding system contained in the concept (a list of valid 
      coding systems is available [here](https://conceptlibrary.saildatabank.com/reference-data/))
  - codes (list of strings): A list of codes that this concept should contain
```

By referencing a concept that has been published on the Phenotype Library:

```yaml
- [concept name] (string): The name of the concept
  - type: existing_concept
  - concept_id (string): The concept ID as displayed on the Phenotype Library, e.g. C123
```

## Uploading to the Concept Library

After defining the Phenotype, the file can be uploaded through the [Concept Library Client R Package](https://github.com/SwanseaUniversityMedical/ConceptLibraryClient):

```r
# Install from github
devtools::install_github('https://github.com/SwanseaUniversityMedical/ConceptLibraryClient')

# Load library
library(ConceptLibraryClient)

# Login
client <- ConceptLibraryClient::connect_to_API(
  user='[MyConceptLibraryUsername]',
  url='https://phenotypes.healthdatagateway.org/'
)

# Upload .yaml file, results stores the Phenotype and Concept objects (including uploaded IDs)
results <- ConceptLibraryClient::upload_phenotype(
  'C:/path/to/file.yaml',
  client
)
```

## Updating a phenotype after uploading
After uploading, the file will be amended to include the phenotype and concept ids and version ids. This file can then be used to update the phenotype at a later date. After modifying the file, run the code:

```r
# Update .yaml file, results stores the Phenotype and Concept objects (including uploaded IDs)
results <- ConceptLibraryClient::update_phenotype(
  'C:/path/to/file.yaml',
  client
)
```

## Downloading a Phenotype YAML definition file from the Concept Library

To download a YAML formatted definition file:

```r
# Install from github
devtools::install_github('https://github.com/SwanseaUniversityMedical/ConceptLibraryClient')

# Load library
library(ConceptLibraryClient)

# Login
client <- ConceptLibraryClient::connect_to_API(
  user='[MyConceptLibraryUsername]',
  url='https://phenotypes.healthdatagateway.org/'
)

# Download and save YAML file, result stores the Phenotypes definition
result <- ConceptLibraryClient::save_phenotype_definition("C:/my-phenotypes/COVID-19-Definition.yaml", "PH1", 2, client)
```