This tutorial will explain how to save a code list (or any other content) downloaded from the Concept Library into a SQL table in the SAIL DB2 Database.

First, follow the steps listed in 06 Connecting to the Concept Library API from R to connect to the Concept Library and download a concept.

**Note**: These steps are only applicable if working within the SAIL Gateway.

## Downloading and installing SAILDBUtils

The SAIL Analytical Services team provide an R library to allow easy connectivity to the SAIL DB2 gateway from R, and to allow common database tasks to be performed more easily.

Install the library by running the following code (please modify the XX to the latest version stored on the R:/ drive):

<table>
 <tr>
  <th>Installing the SAILDBUtils Library</th>
 </tr>
 <tr>
  <td>
<pre lang=R>
source('R:/R_Packages/SAILDBUtils/install_XX.r')</pre>
</td>
 </tr>
</table>

## Saving a DataFrame to the database

A complete example of how to save a dataframe to the database:

## Example of how to save a DataFrame to the Database

```r
library(ConceptLibraryClient);
library(SAILDBUtils);

# Create a connection to the SAIL Database. You will be prompted for username/password
db <- SAILDBUtils::SAILConnect();

# Connect to the ConceptLibrary in SAIL
client <- ConceptLibraryClient::connect_to_API(
  public=FALSE, 
  url="conceptlibrary.serp.ac.uk"
)

# Retrieve the codelist from the latest version of a concept. You will be prompted for a username and password
my.codelist = ConceptLibraryClient::get_concept_code_list('C714', client);

# View the retrieved data frame
my.codelist;

# Get a concept codelist, explicitly specifying a particular version.
my.codelist.version = ConceptLibraryClient::get_concept_code_list_by_version('C714', '2567', client);

# Save a dataframe to the database:
SAILDBUtils::create_table_from_df(
    db_conn=db,
    output_table='sailw1234v.code_table',   # the name of the table you want to create should go here
    df = my.codelist.version                # the concept you wish to save to the database
)
```
