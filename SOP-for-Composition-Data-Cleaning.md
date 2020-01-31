lkoval
8/21/2019

For when all raw data is in the _raw_central_comp_ field and unit type is **percent**:

* If composition data is a range in the format **x-y**,  **x** is placed in the _lower_wf_analysis_ column, **y** is placed in the _upper_wf_analysis_ column, and an empty string is placed in the _central_wf_analysis_ column.
* If composition data is in the format **<x** then **x** is placed in the _upper_wf_analysis_ column, **0.0** is placed in the _lower_wf_analysis_ column, and and empty string is placed in the _central_wf_analysis_ column.
* If the composition data is in the format **>x** then **x** is placed in the _lower_wf_analysis_ column, **100.0** is placed in the _upper_wf_analysis_ column, and an empty string is placed in the _central_wf_analysis_ column.
* If the composition data is a single number **x** without "<" or ">", it is placed in the _central_wf_analysis_ column, and an empty string is placed in the _lower_wf_analysis_ column and the _upper_wf_analysis_ column.    
* After being placed in the correct column, all numerical values are cast as floats, then each value is divided by 100. Note that in Python 3, the "/" operator returns a float regardless of whether the dividend and/or divisor is an integer. 

**General Notes:**

* All extra white space and unnecessary symbols, such as "%", are removed. 
* All uninterpretable composition data, such as "1<3", are removed. 
* All alphabetic strings are removed.
* Make sure all final cleaned composition values are between 0-1. Sometimes there are errors on the original document that cause negative comp values and comp values that are greater than 1. Remove these case from the cleaned data set.

**Example Cases** (updated 1/31/2020- lk)
* When **min x**, **over x**,  etc. are found in the _raw_central_comp_ field, **x** is placed in _lower_wf_analysis_ field, an empty string is placed in the _central_wf_analysis_ field, and **100** is placed in the _upper_wf_analysis_ field
* When **max x**, **upto x**, **under x**, etc. are found in the _raw_central_comp_ field, **0** is placed in _lower_wf_analysis_ field, an empty string is placed in the _central_wf_analysis_ field, and **x** is placed in the _upper_wf_analysis_ field
* When on the original document wf data takes the form of **x±y**, **x-y** is placed in the _lower_wf_analysis_ field, an empty string is placed in the _central_wf_analysis_ field, and **x+y** is placed in the _upper_wf_analysis_ field
* When **x to y** is found in the _raw_central_comp_ field, **x** is placed in the _lower_wf_analysis_ field, an empty string is placed in the _central_wf_analysis_ field, and **y** is placed in the upper_wf_analysis_ field
* When the comp value notes that the percentage is by weight (as opposed to volume or other criteria) such as **x by wt** or **x (wt/wt)**, **x** is placed in the appropriate field and the descriptors are removed.