Navigate to the data document page for the document you want to extract. 

# Extract document information
On the left hand side of the page next to the words "Extracted Text" click on the + button if a document does not yet have extracted text, or the edit button if you are editing a document that has already been extracted. In the box that pops up, enter: 

### Prod name
The name of the product associated with the document you are extracting

###  Doc date
The date the document was last updated. This is either the most recent revision date, or the creation date if no revision date is given. This should not be a print date

### Rev num
The revision or version number of the document you are extracting. Not all documents will have a revision number, so this field will often be blank

# Extract ingredient information
Once you extract the document information, you can add ingredients by clicking the big + button in the middle of the page. This will open a box that allows you to fill out data relating to an ingredient. Fill out all relevant fields and click the save changes button at the bottom of the box, then repeat for all remaining ingredients. The ingredient fields are:

### Raw chemical name
This is the name of the ingredient **as it is written on the original document**. Do not write synonyms for that ingredient, or correct misspellings. Case is not important

### Raw CAS
This is the CAS number given for the ingredient you are adding, as it is written on the document. If no CAS is given, leave this field blank. Do not look up CAS numbers for ingredients that don't list one, and do not attempt to add dashes to a CAS if only digits are given

### Minimum
If concentration is given in a range, this is the lower limit. If a single number is given or no concentration is specified, this field should be blank

### Central
This is the concentration if a single number is given. If a range is listed or no concentration is specified, this field should be blank

### Maximum
If concentration is given in a range, this is the upper limit. If a single number is given or no concentration is specified, this field should be blank

### Unit type
The unit type listed for the concentration. In this drop down list, "percent" refers to weight percent, which is the most frequently used unit type. If a document just classifies the concentration as a percent and does not specify what that is in relation to, you can assume it is a weight percent and select "percent". If a value is given for the concentration but no units are specified, select "unknown" for unit type. If no concentration is given, leave the unit type as "---------". If a unit type is listed that is not on the drop down list yet, see Kathie Dionisio

### Ingredient rank
The order the ingredient appears in in an ingredient list. For example, the first ingredient is 1, second is 2, etc. This should always be a digit. This can be left blank if there is not a clear order

### Functional use
The function an ingredient serves within a product (for example: fragrance, cleaning agent, filler, etc.). Most documents do not include a functional use, so this will typically be blank

### Weight fraction type
Leave this as reported, even if concentration is left blank. The only time it should be listed as predicted is when a model is used to predict the weight fraction instead of using composition data from the document

### Component
This field is for if a document has multiple different components associated with it, and each component has its own ingredient section. For example, if there was an MSDS for a shampoo and conditioner combo pack, the ingredient data associated with the shampoo should all have shampoo listed as the component, and the ingredient data associated with the conditioner should all have conditioner listed as the component. This field is typically blank

# Add products
After all ingredients are extracted for a document, click the "ADD PRODUCT" button next to "Linked Products" on the left side of the page. This will navigate you to a new page to fill out product information. If multiple products are associated with a document, you can repeat this document as many times as needed. The fields are:

### Title
The name of the product

### Manufacturer
The manufacturer that makes the product. This is typically at the top of the first page, but it can be left blank

### Brand name
The brand associated with the product (for example, the brand for a product could be "Tide" and the manufacturer would be "Proctor and Gamble". If there is not a brand listed, this can be left blank

### Upc
Universal Product Code. If multiple UPCs are listed on a document, create a different product for each one. If no UPCs are listed, leave this field as the stub that is given

### Size
The size of the product listed on the document (for example: 12 oz, 50 count, etc.). If not listed, leave blank

### Color
The color associated with a product. This is most relevant for products like paints, art supplies, or makeup. If not specified, leave blank

### Data Document Type
Document type (for example: Material Safety Data Sheet (MSDS), Safety Data Sheet (SDS), ingredient disclosure, etc.). This is typically stated at the top of the first page

# PUC and attribute assignment
After adding products, you can assign product use categories and attributes. For instructions on how to do this, see the [SOP for categorizing products into PUCs](https://github.com/HumanExposure/ChemicalExposure-SSC/wiki/SOP-for-categorizing-products-into-PUCs)