The Phenotype.ID website (https://phenotype.id/) is also known as the HDR UK CALIBER Phenotype Portal and is a comprehensive, open-access resource providing the research community with information, tools and phenotyping algorithms for UK electronic health records data.

The portal contains phenotyping algorithms based on national structured UK EHR data sources:
* **primary care**: Clinical Practice Reseach Datalink GOLD and AURUM
* **hospitalizations**: Hospital Episode Statistics
* **mortality**: Office for National Statistics
* **research studies**: UK Biobank
Within the portal, there are hundreds of syndromes/diseases listed along with specific data such as Primary Care codes and Secondary Care codes used for the condition, Publication and Implementation information and general Metadata details such as Author. (https://phenotype.id/disease-or-syndrome).  Each of these diseases has been loaded into the Concept Library as a Working Set with the Primary Care and Secondary Code lists associated with the condition each being created as a concept linked to the working set.  These Working Sets and Concepts are updated on a regular basis from the Phenotype.ID website and cannot be amended within the concept library. However they can be exported out of the library for use as well as Forked copies created.

### For Example: Abdominal Hernia
The 1st condition listed on the portal under Disease or Syndrome is Abdominal Hernia
![image2020-6-3_10-27-49](https://user-images.githubusercontent.com/25940388/157899964-f622e85c-a32a-4276-b0f5-b99976dc4fb4.png)

Within the Concept Library a Working Set has been set up for Abdominal Hernia: PHE00001 - Abdominal Hernia

![image2020-6-3_10-26-47](https://user-images.githubusercontent.com/25940388/157900223-10c4de50-4cf7-4529-9af6-143665723d85.png)

Viewing the Working Set shows the details that are available on the Metadata tab within the website of the Phenotype.ID condition.  The description details is an amalgamation of text information available from the Primary Care, Secondary Care and Implementation tabs.

![image2020-6-3_10-51-11](https://user-images.githubusercontent.com/25940388/157900581-614936bc-7afe-44b3-a820-cde1d3fa5820.png)

![image2020-6-3_10-35-38 (1)](https://user-images.githubusercontent.com/25940388/157900403-086cd0dd-6cfb-47ee-9bf9-54fedc64552f.png)

The concepts that make up this working set are Primary Care and Secondary Care codes for Abdominal Hernia.  Looking at the Primary Care Concept as an example, the coding system is referenced and then looking at the codes, the codes on the website are listed. 

Note:  SAIL primary care data only holds 5 digit Read CV2 codes, while Phenotype.ID often has seven digit codes.  so the codes have been loaded as such 14C3.00 loaded as 14C3. with the last 2 digits dropped. If multiple 7 digit codes start with the same five digits in a concept, this code is only included once.

The extra two digits describe synonyms (different descriptions of the same underlying coded concept), so in theory, using just the first five digits should be equivalent–with the caveat that this all depends on how GPs are actually using these codes in practice.  

![image2020-6-3_10-51-11 (1)](https://user-images.githubusercontent.com/25940388/157901916-81b2c7f9-4d53-4bea-b27d-81f73eb0d3ff.png)

![image2020-6-3_10-52-33](https://user-images.githubusercontent.com/25940388/157902022-f3b3b71c-8064-4534-b656-83c43f2dce8a.png)

![image2020-6-3_10-50-19](https://user-images.githubusercontent.com/25940388/157902112-594f30ce-aeed-4694-b9fd-5ad8bfcae660.png)

