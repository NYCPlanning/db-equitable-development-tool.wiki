

1. Create a new branch for the indicator.
2. Create a new folder for the category if needed in the `aggregate` folder.  Naming convention for files is lowercase with underscores.
3. Create a workflow in the appropriate folder to ingest the raw data, transform the attributes to what's required by the indicator specs, and add the fields/data points to the master output file.  All scripts/files associated with the indicator should include the indicator name.
3a. Follow the field naming conventions outlined [here](https://github.com/NYCPlanning/db-equitable-development-tool/wiki/New-data-pipeline:-field-naming-convention).
3b. Incorporate existing helpers.
3c. 
4. Submit the workflow and output of the subset of fields for internal review.  Once approved, branch is merged.
5. Submit the master output file of all datapoint for all indicators in the specified group for review by SME.

