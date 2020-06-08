lkoval

**_Purpose_**: To clean and standardize the format of raw composition data. Cleaned data are weight fractions scaled from 0-1.

**_Raw Data Fields_** (downloaded file to clean): _extracted_text_id_, _ExtractedChemical_id_, _raw_cas_, _raw_chem_name_, _raw_min_comp_, _raw_central_comp_, _raw_max_comp_, and _unit_type__title_

**_Cleaned Data Fields_** (cleaned file to upload): _ExtractedChemical_id_, _lower_wf_analysis_, _central_wf_analysis_, and _upper_wf_analysis_

**Note**: The raw data can be downloaded from the data group page as "Raw composition records". Since the records are for the group as a whole, it is good practice to make sure that QA is complete and looks sufficient for all extraction scripts that were used to extract data for the group. Determining what qualifies as sufficient is subjective; when in doubt, ask Kathie. We are only concerned with raw data that have a _unit_type__title_ of either **percent** (make sure it is by weight, not volume) or **weight fraction**. Any data with another _unit_type__title_, including blanks, can be omitted from cleaning. It isn't uncommon to have multiple units in a single file in which case just filter the data to only include chemicals whose compositions are **percent** and/or **weight fraction**. Note that cleaned data are uploaded by _ExtractedChemical_id_, not by _extracted_text_id_. As a result, you can omit this field along with _raw_cas_ and _raw_chem_name_ when cleaning the data.

Example cleaning scripts can be found [here](https://github.com/HumanExposure/data_mgmt_scripts/tree/master/composition%20cleaning%20scripts)

For when raw data has the _unit_type__title_ **weight fraction**:
* Immediately double check this!! In the past, we've discovered errors where percentages, particularly small percentages, were listed as weight fractions during extraction. This occurs more often then I've witnessed composition data actually be reported as weight fractions on the original document. If the composition data truly are weight fractions scaled from 0-1, then the data can simply be translated to the appropriate **Cleaned Data** column.
* The rest of this SOP generally applies to _unit_type__title_ **percent**.
 
For when raw data has the _unit_type__title_ **percent**:

* If composition data is a range in the format **x-y** and is in the _raw_central_comp_ column,  **x** is placed in the _lower_wf_analysis_ column, **y** is placed in the _upper_wf_analysis_ column, and an empty string is placed in the _central_wf_analysis_ column.
* If composition data is in the format **<x** and is in the _raw_central_comp_ column, then **x** is placed in the _upper_wf_analysis_ column, **0** is placed in the _lower_wf_analysis_ column, and and empty string is placed in the _central_wf_analysis_ column.
* If the composition data is in the format **>x** and is in the _raw_central_comp_ column, then **x** is placed in the _lower_wf_analysis_ column, **100** is placed in the _upper_wf_analysis_ column, and an empty string is placed in the _central_wf_analysis_ column.
* If the composition data is a single number **x** in the _raw_central_comp_ column without any additional symbols, it is placed in the _central_wf_analysis_ column, and an empty string is placed in the _lower_wf_analysis_ column and the _upper_wf_analysis_ column.
* If the single number **x** is in the _raw_min_comp_ column and the single number **y** is in the _raw_max_comp_ column, then **x** is placed in the _lower_wf_analysis_ column, **y** is placed in the _upper_wf_analysis_ column, and and empty string is placed in the _cenrtal_wf_analysis_ column.     
* After being placed in the correct column, values are divided by 100 to obtain the weight fraction.  

**General Notes:**

* All extra white space and unnecessary symbols, such as "%", are removed. 
* All uninterpretable or illogical composition data, such as "1<3", are removed. 
* All alphabetic strings are removed.
* Factotum will not allow **0** as a value in the _central_wf_analysis_ field. You can remove these instances from the cleaned data set.
* Make sure all final cleaned composition values are between 0-1. Sometimes there are errors on the original document that cause negative comp values and comp values that are greater than 1. Remove these case from the cleaned data set.
* If the cleaned data are in the _lower_wf_analysis_ and _upper_wf_analysis_ fields, make sure the value in the _lower_ field is less than the value in the _upper_ field. Sometimes there are errors on the original document. Remove these case from the cleaned data set.
* Regardless of the process used to clean the data, make sure the _ExtractedChemical_id_ is maintained for each chemical that has its composition data cleaned. This is how the cleaned data is matched to the correct chemical when uploaded to Factotum.
* Often when converting numerical strings to floats, Python will return a value with many decimal places, frequently trailing zeros that aren't present on the original document. Factotum won't accept all these decimals so if you experience this, you need to round off the final wf data. I usually round off at 10 digits since I have yet to come across raw composition data that extends to this many decimal places. 


**Example Cases** 
* For **min x**, **over x**, **x+**, etc., **x** is placed in _lower_wf_analysis_ field, an empty string is placed in the _central_wf_analysis_ field, and **100** is placed in the _upper_wf_analysis_ field
* For **max x**, **upto x**, **under x**, etc., **0** is placed in _lower_wf_analysis_ field, an empty string is placed in the _central_wf_analysis_ field, and **x** is placed in the _upper_wf_analysis_ field
* When on the original document wf data takes the form of **x±y**, **a** is placed in the _lower_wf_analysis_ field where **a=x-y**, an empty string is placed in the _central_wf_analysis_ field, and **b** is placed in the _upper_wf_analysis_ field where **b=x+y**
* For **x to y** or **>x-<y**, **x** is placed in the _lower_wf_analysis_ field, an empty string is placed in the _central_wf_analysis_ field, and **y** is placed in the upper_wf_analysis_ field
* When the comp value notes that the **percentage** is by weight (as opposed to volume or other criteria) such as **x by wt** or **x (wt/wt)**, **x** is placed in the appropriate field and the descriptors are removed.
* For **>x-y**, **x** is placed in the _lower_wf_analysis_ field, an empty string is placed in the _central_wf_analysis_ field, and **100** is placed in the upper_wf_analysis_ field
* For **<x-y**, **0** is placed in the _lower_wf_analysis_ field, an empty string is placed in the _central_wf_analysis_ field, and **y** is placed in the upper_wf_analysis_ field
* For **approx x**, **about x**, **near x**, etc., an empty string is placed in both the _lower_wf_analysis_ and _upper_wf_analysis_ fields, and **x** is placed in the _central_wf_analysis_ field
* Remove cases such as **x/y**. It is unclear whether this indicates a range of values or a point value as a fraction.
* Remove cases such as **min.x** or **approx.x**. It is unclear whether this indicates **min. x** or **min .x** 
* Unless x=0, remove cases like **x-<y**
* The data source 3M contained some documents where the composition data read **x-y (typically z)**. For these instances, just the range value (**x-y**) was extracted and **x** and **y** were placed in _lower_wf_analysis_ and _upper_wf_analysis_, respectively. 3M is the only source where this was observed and a note was made on the source page.
