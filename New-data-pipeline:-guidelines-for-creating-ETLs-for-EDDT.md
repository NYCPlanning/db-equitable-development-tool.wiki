A new ETL (extract, transform, and load) pipeline needs to be created for an EDDT indicator.  For consistency across pipelines, follow the guidelines below.

## **Definitions:** 
* Category: High level group that encapsulates a set of indicators.
* Indicator: Describes information required by the EDDT legislation.  Contains one or more data points.
* Data Point: A number or values that describes one piece of information.  Many data points makeup a single indicator.

## **Workflow:** 
1. Create a new branch for the indicator.
2. Create a new folder for the category, if needed, in the `aggregate` folder.  Naming convention for files is lowercase with underscores.
3. Create a workflow in the appropriate folder to ingest the raw data, transform the attributes to what's required by the indicator specs, and add the fields/data points to the master output file.  All scripts/files associated with the indicator should include the indicator name.
* Follow the field naming conventions outlined [here](https://github.com/NYCPlanning/db-equitable-development-tool/wiki/New-data-pipeline:-field-naming-convention).
* Each row contains information for one geography (i.e. PUMA value should be a unique ID in each PUMA level dataset).  All indicators are reported at the PUMA, Borough, and Citywide level.  No value is reported at a geography that's smaller than PUMA (i.e. NTA or CD).
* Incorporate existing helpers.
* Geocode if necessary.  If the input data has an address and no PUMA field, then use GeoSupport to get the PUMA value.
* Spatially assign spatial data.  If the input data does not have an address, but has a latitude and longitude that's in the tax lot and not on the street centerline, use a spatial join to assign the PUMA.
*  Other spatial data assignment methods.  If the input data does not have an address or a lat/long value that's not on the street centerline, consider using the BIN (building identification number) or BBL (borough, block, lot) values if available.
* Roll up data from PUMA level to report data at Brough and City wide level.
4. Submit the workflow and output of the subset of fields for internal review.  Once approved, branch is merged.
5. Submit the master output file of all datapoints for all indicators in the specified group for review by SME.
6. Final dataset published on Digital Ocean and made available to Digital Services

## **Special datasets:** 
### PUMS
Each datapoint will have the following fields:
* Count
* MOE
* CV
* Percent (if specified)
* Percent MOE (if applicable)