* data_document_id
  * The Factotum document ID associated with this file
  * You can get a list of the document IDs and filenames for all unextracted documents in a group by navigating to the extracted tab on a datagroup page and clicking the Download extracted text CSV template. You can also click the Document records button on the datagroup page to download a list of all document IDs, filenames, and other document metadata for both extracted and unextracted documents.

* data_document_filename
  * The name of the file being extracted

* prod_name
  * The name of the product associated with the document you are extracting

* doc_date
  * The date the document was last updated. This is either the most recent revision date, or the creation date if no revision date is given. This should not be a print date

* rev_num
  * The revision or version number of the document you are extracting. Not all documents will have a revision number, so this field will often be blank

* raw_category
  * A short description of what type of product the document is for. For example, "shampoo" could be a raw category

* raw_cas
  * The CAS number for the ingredient being extracted

* raw_chem_name
  * The name of the ingredient being extracted

* report_funcuse
  * The function an ingredient serves within a product (for example: fragrance, cleaning agent, filler, etc.). Most documents do not include functional use data, so this will typically be blank

* raw_min_comp
  * If concentration is given in a range, this is the lower limit. If a single number is given or no concentration is specified, this field should be blank

* raw_max_comp
  * If concentration is given in a range, this is the upper limit. If a single number is given or no concentration is specified, this field should be blank

* unit_type
  * A code for the unit type listed for the concentration. This will either be a number corresponding to a specific unit type, or blank if there is no concentration specified.

| Code | Unit type | Description |
| :--- | :----: | ---: |
| 1 | weight fraction | weight fraction as a decimal |
| 2 | unknown | when text was extracted the unit type was not harvested |
| 3 | percent | weight fraction as a percent (ie 3%) |
| 4 | ppm | parts-per-million |
| 5 | psi | pound per square inch |
| 6 | volume | unit is a measure of volume |
| 7 | nCi |  |
| 8 | mg per m3 |  |
| 9 | g per m3 |  |
| 10 | Iron (Fe) by 3 |  |
| 11 | MPN/g TS |  |
| 12 | gm |  |
| 13 | mol percent |  |
| 14 | percent volume |  |
| 15 | other (note units in QA or document notes) |  |
| 16 | percent ppm | Siri MSDS indicated, for chemicals, 'Fraction by weight: N % ppm'; unclear what this unit type means |

* ingredient_rank
  * The order the ingredient appears in in an ingredient list. For example, the first ingredient is 1, second is 2, etc. This should always be a digit. This can be left blank if there is not a clear order

* raw_central_comp
  * This is the concentration if a single number is given. If a range is listed or no concentration is specified, this field should be blank

* component
  * This field is for if a document has multiple different components associated with it, and each component has its own ingredient section. For example, if there was an MSDS for a shampoo and conditioner combo pack, the ingredient data associated with the shampoo should all have shampoo listed as the component, and the ingredient data associated with the conditioner should all have conditioner listed as the component. This field is typically blank

[Example of an SDS extraction script](https://github.com/HumanExposure/data_mgmt_scripts/blob/master/Schaeffers/schaeffersExtract.py)


