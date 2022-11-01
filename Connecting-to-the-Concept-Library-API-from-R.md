We have written an R package client to the Concept Library API, which allows you to connect and download content directly into data frames in R.
## Downloading and installing the R package
**External**: the package is available on Github and can be installed using the install_github() function in devtools. This will automatically download and install dependencies, like installing from CRAN.



<table>
 <tr>
  <th>Using devtools to install ConceptLibraryClient from Github</th>
 </tr>
 <tr>
  <td>
<pre lang=R>
# Unload packages (if previous version of ConceptLibraryClient is loaded)
lapply(names(sessionInfo()$otherPkgs), function(pkgs)
  detach(
    paste0('package:', pkgs),
    character.only = T,
    unload = T,
    force = T
  ))
</br>
# Delete current version if installed
previous.version.installed <- require("ConceptLibraryClient")
if (previous.version.installed) {
  remove.packages("ConceptLibraryClient")
}
</br>
# Install from github
devtools::install_github('https://github.com/SwanseaUniversityMedical/ConceptLibraryClient')
</br>
# Load library
library(ConceptLibraryClient)
</pre>
</td>
 </tr>
</table>

_**Internal**: the package is available with other packages we have developed for SAIL users, in R:/r_packages/ConceptLibraryClient. Please run the install.r script to install the package and dependencies._

## Getting phenotypes into data frames
To bring content into R, first search the concept library for the phenotype you want and note its ID number. If you want to get a specific version of a phenotype, also note its version ID (if not specified, you will always get the latest version). Then use the commands below to retrieve phenotypes.

<table>
 <tr>
  <th>Getting phenotypes</th>
 </tr>
 <tr>
  <td>
<pre lang=R>
# Load library
library(ConceptLibraryClient);
<br />
# Log in to the ConceptLibrary
client <- ConceptLibraryClient::connect_to_API(
  user='my-conceptlibrary-username',
  url='https://phenotypes.healthdatagateway.org/'
);
<br /> 
#Retrieve the latest version of a phenotype
phenotype.details = ConceptLibraryClient::get_phenotype_detail('PH1', client);
<br /> 
#Get only the codelists of a phenotype
phenotype.codelist = ConceptLibraryClient::get_phenotype_code_list('PH1', client);
<br />  
#Get a phenotype, explicitly specifying a particular version.
phenotype.details.version = ConceptLibraryClient::get_phenotype_detail_by_version('PH1', '2', client);
<br /> 
#Get the codelists of a phenotype, explicitly specifying a particular version.
phenotype.codelist.version = ConceptLibraryClient::get_phenotype_code_list_by_version('PH1', '2', client);
</pre>
</td>
 </tr>
</table>

## Getting concepts into data frames
To bring content into R, first search the concept library for the concept you want and note its ID number. If you want to get a specific version of a concept, also note its version ID (if not specified, you will always get the latest version). Then use the commands below to retrieve concepts.

<table>
 <tr>
  <th>Getting concepts</th>
 </tr>
 <tr>
  <td>
<pre lang=R>
# Load library
library(ConceptLibraryClient);
<br />
# Log in to the ConceptLibrary
client <- ConceptLibraryClient::connect_to_API(
  user='my-conceptlibrary-username',
  url='https://phenotypes.healthdatagateway.org/'
);
<br /> 
#Retrieve the latest version of a concept
concept.details = ConceptLibraryClient::get_concept_detail('C714', client);
<br /> 
#Get only the codelist of a concept
concept.codelist = ConceptLibraryClient::get_concept_code_list('C714', client);
<br />  
#Get a concept, explicitly specifying a particular version.
concept.details.version = ConceptLibraryClient::get_concept_detail_by_version('C714', '2567', client);
<br /> 
#Get the codelist of a concept, explicitly specifying a particular version.
concept.codelist.version = ConceptLibraryClient::get_concept_code_list_by_version('C714', '2567', client);
</pre>
</td>
 </tr>
</table>