Give me all columns from products:  
```SQL
SELECT * FROM products;
``` 

Get a list of 10,000 chemicals that need DSSTOX curation with Brian:  
```SQL
SELECT dashboard_extractedchemical.id, raw_cas, raw_chem_name     
FROM dashboard_extractedchemical 
WHERE dashboard_extractedchemical.id NOT IN   
    (SELECT dashboard_dsstoxsubstance.extracted_chemical_id   
     FROM dashboard_dsstoxsubstance)  
LIMIT 10000
```

Import the list of curated chemicals from Brian into the `factotum.dashboard_dsstoxsubstance` table.
* With the Excel file change the 