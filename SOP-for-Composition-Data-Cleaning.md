lkoval
8/21/2019

For when all raw data is in the _raw_central_comp_ field and unit type is **percent**:

* If composition data is a range in the format **x-y**, **x** is placed in the _lower_wf_analysis_ column, **y** is placed in the _upper_wf_analysis_ column, and an empty string is placed in the _central_wf_analysis_ column.
* If composition data is in the format **<x** then **x** is placed in the _upper_wf_analysis_ column, **0.0** is placed in the _lower_wf_analysis_ column, and and empty string is placed in the _central_wf_analysis_ column.
* If the composition data is in the format **>x** then **x** is placed in the _lower_wf_analysis _column, **100.0** is placed in the _upper_wf_analysis_ column, and an empty string is placed in the _central_wf_analysis_ column.
* If the composition data is a single number **x** without "<" or ">", it is placed in the _central_wf_analysis_ column, and an empty string is placed in the _lower_wf_analysis_ column and the _upper_wf_analysis_ column.    
* After being placed in the correct column, all numerical values are cast as floats, then each value is divided by 100. Note that in Python 3, which is used here, the "/" operator returns a float regardless of whether the dividend and/or divisor is an integer. 

General Notes:

* All extra white space and unnecessary symbols, such as "%", are removed. 
* All uninterpretable composition data, such as **1<3**, are removed. 
* All non-numerical and non-empty strings are removed.