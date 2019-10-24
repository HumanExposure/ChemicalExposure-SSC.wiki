lkoval 10/18/2019

1. Identify appropriate tables for extraction.  
    * Tables of chemicals that have been detected during sampling or testing. Even if a chemical is only detected in a single sample out of many, it is still considered to be detected. 
    * Tables of chemicals that have been explicitly not detected during sampling or testing. An accompanying note should be added stating the table was for non-detects.
    * For tables that are a mix of detects and non-detects or below the limit of detection, only extract the detects, and make a note that chemicals that were not detected were omitted from extraction.
    * Some tables do not indicate chemical presence, but contain other information that we could potentially find useful such as functional use. These tables are a judgement call and can be valuable, but get a second opinion.  
    * **When in doubt, ask Kathie.**

2. Navigate to the appropriate data source. If an appropriate data source does not exists, create one.
3. Within the data source, create a data group for each individual report from which you are extracting data. 
    * The title of the data group should be the title of the report or a concise descriptor if the title is long. 
    * Description and url are optional, but if you have pertinent information on the document, it is helpful to add it.
    * Group type should be **chemical presence list**.
    * Fill out the rest of the fields with appropriate information.
    * Fill out and upload the registered records file (template can be downloaded if needed). This should include a copy of the document for each table in the document you want to extract. For example, if a report has 5 tables that need to be extracted, the document should be listed in the registered records file 5 times and 5 copies of the document will need to exist wherever everything is being uploaded from.
        * A filename can't be repeated while uploading a single registered records file, so each instance of a repeated document will need to be differentiated somehow, usually by adding an additional number or letter to the end of the filename. This not only needs to be reflected in the filename field in the registered records file, but the actual copies of the documents should be renamed as well. In other words, there should be an identical one-to-one match between the filenames listed in the registered records file and the copies of the documents for uploading. 
        * The title field should be "report title" or "report title- table x" if there are multiple tables being extracted from a single report, or if there is any ambiguity as to what is being extracted.
        * document_type should be a two letter code for what type of document it is. The options are **AC** (academic), **FG** (federal government US), **FO** (foreign government), **JA** (journal article), **SG** (state government), and **UN** (unknown). These options can also be found under *code menu* -> *chemical presence list* on the menu bar on the page for creating a new data group. 
        * url, if applicable/known, contains a link to where the report was found
        * organization is the organization (or journal name) associated with, issuing, or publishing a data document.
    * See the file *example_registered_records_file_to_upload* in the folder listed at the bottom of the page for an example of what a registered records file to upload should look like.
4. After creating a new data group, in the *upload* section of the table at the top, click the *documents* tab and select the folder where all copies of the document you are uploading are located. Click submit, and all the documents should show as matched.
5. Extract the tables
    * On the data document page for each table, put the table caption as the subtitle and make any relevant notes in the notes section.
    * Determine if a script should be written or if it should be extracted by hand. Manual extraction is usually a better choice for short tables or tables that have a non-standard format.
    * For a **manual extraction** you will first need to enter the associated fields for the extracted text on the left before you have the option to enter chemicals. Fill out fields for which you have available information. It is okay to leave fields blank if that information is not present. A general guide to the different fields can be found below.
    * **Script**- all of the fields listed below *must* be a column header in the extracted text file that is uploaded, even if all values are an empty string.
        * chemical specific information. If one or more of the fields is not present, fill in with an empty string. Remove any extraneous symbols:
            * **raw_cas**- cas number
            * **raw_chem_name**- reported chemical name
            * **report_funcuse**- stated functional use or other descriptor of what the chemical is.
        * document/table specific information- these fields should be populated for every single extracted chemical though it will likely be the same information
            * **data_document_id**- data_document_id in Factotum. This can be found on the downloaded registered records file after the registered records file has been uploaded or by hovering over the little blue document icon next to the title on the data group page. See the file *example_downloaded_register_records.csv* in the folder listed at the bottom of the page to see an example of the registered records file that you can download from Factotum.
            * **data_document_filename**- this is the same filename that was on the uploaded registered records file. It can also be found on the downloaded registered records file along with the data_document_id.
            * **doc_date**- date on the document
            * **raw_category**- if document (or specific table) provides some type of classification. If this is not present, fill in with an empty string
            * **cat_code**- fill in with empty string
            * **description_cpcat**- fill in with empty string
            * **cpcat_code**- fill in with empty string
            * **cpcat_sourcetype**- fill in with empty string
        * extracted text should be written to a csv file. You can write a single csv per table or have multiple tables in the same csv since individual chemicals are tied to the data_document_id and filename. See the file *example_extracted_text_to_upload.csv* in the folder listed at the bottom of the page for an example of what the csv might look like. Note that in the example cpcat_sourcetype is included, but this can be disregarded.
        * Only keep a single instance of each unique chemical name/cas combo for each table.
        * An example of a script can be found here: <https://github.com/HumanExposure/data_mgmt_scripts/blob/master/Danish%20CPS/DCPS_52.py>. Note that this script was written before *report_funcuse* was a required field which is why it is not present. More examples can be found here: <https://github.com/HumanExposure/data_mgmt_scripts>
6. Upload the script to the GitHub repository located here: <https://github.com/HumanExposure/data_mgmt_scripts>. You can add the script to an existing folder if it is relevant, or create a new folder. When creating a new folder be sure to include a ReadMe. Send Kathie a link directly to the script and have her register it. You won't be able to proceed until this step has been completed.
7. Once the script has been registered, click on the *extracted text* tab in the table on the data group page. Select your script. Next select the extracted text csv you generated and click submit. The documents associated with the csv should show as extracted. Repeat as many times as needed.



* examples files can be found on the L drive
    * L:\Lab\HEM\Example CP files