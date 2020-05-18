# 1. Create a new Data Source
If you want to create a group in an existing source, skip to step 2.

Navigate to the Data Sources page in Factotum and click the New Data Source button in the upper right hand corner of the page. Fill in the fields:

### Title (required)
Title of the source being created.

### Url
URL to the source's main page.

### Estimated records (required)
A rough estimation of how many documents are in the source.

### State (required)
A drop down list of the state of the source (awaiting triage, in progress, complete, or stale).

### Priority (required)
A drop down list of what priority the source is (high, medium, or low).

### Description
A brief description of the source and what kind of data it may have.

Once all fields are filled out, press Submit. These fields can be edited later. 


# 2. Create Data Group
Navigate to the source page that the new group is going in and press the + New Data Group button. Fill out the fields:

### Name (required)
Name of the group being created.

### Description
A brief description of the group and any relevant notes about it.

### URL
The URL that the documents were downloaded from.

### Group type (required)
Drop down box to select the group type (e.g. chemical presence, composition, etc.).

### Downloaded by (required)
Drop down box to select the user that downloaded the documents.

### Downloaded at (required)
Select the date the documents were downloaded on.

### Download script
Drop down box to select the script used to download the documents. If the documents were downloaded manually, leave this blank. If they were downloaded via script but that script does not appear on the list, upload the script to the [data_mgmt_scripts Github page](https://github.com/HumanExposure/data_mgmt_scripts), then send the link to the script to Kathie to register.

### Data source (required)
The source the group belongs in. You shouldn't have to change this.

### Csv
This is a csv with a row for each document being uploaded. You can download a template to fill out by pressing the Registered Records CSV Template at the bottom of the page. The column headers are:
* filename
  * Required
  * The name of the file being uploaded
* title
  * Required
  * Title of the document being uploaded (this could be the article title, product name, etc.).
* document_type
  * Required 
  * This is a two-character code. Click on the CODE menu button at the top of the page in Factotum to view the different document_type codes and enter the one that is the most appropriate for the document being uploaded. 
  * The code must be an option under the group type that was selected.
* url
  * The URL to the original document or page the document was downloaded from
* organization
  * The organization associated with the document (e.g. journal, manufacturer, etc.).
* subtitle
  * An optional subtitle can be added when appropriate (For example, a title could be a report title and table number, and the subtitle could be the table name)
* epa_reg_number
  * EPA registration number
  * This primarily applies to documents about specific pesticides or disinfectants, and will typically be blank for other documents.

Save the csv, press the Choose File button at the bottom of the page in Factotum and select the csv, and then press submit to create the group.

# 3. Match documents
Navigate to the newly-created group. Click on the Document tab in the box in the middle of the page. Select the folder where the documents are located and press submit. If there are more than 600 documents in the folder, you will have to split the folder up and match the documents in folders with fewer than 600 documents. You can create multiple folders and match the documents in batches if necessary. 