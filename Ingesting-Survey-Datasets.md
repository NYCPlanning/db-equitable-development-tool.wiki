Raw data from two [surveys](https://stats.oecd.org/glossary/detail.asp?ID=2620) are used for this project. These are the only data sources for this project that aren't downloaded via data engineering's data library. These are the [Public Use Microdata Sample (PUMS)](https://www.census.gov/programs-surveys/acs/microdata.html) and [NYC Housing and Vacancy Survey (HVS)](https://www.census.gov/programs-surveys/nychvs.html). 

To learn about the ingestion process for all other source data, refer to the [data library repo](https://github.com/NYCPlanning/db-data-library).

## PUMS
Ingestion of PUMS data is done through an API hosted by the census bureau. Specific variables and geographic regions are specified as parameters in the GET requests sent to the API. The [Microdata Access Tool (MDAT)](https://data.census.gov/mdat/#/) was helpful in the exploratory process to find the correct survey periods, variables, and geographic regions. 

### Limitations of API
Much of the complexity in this process involves hacking around two limits of the API. 

1. The first is that there is a limit on the number of records it will return. This limit isn't clearly stated anywhere, but if all survey responses across all NYC PUMAs are queried at once it returns an error. But it does return records for half as many records at a time.
2. The second is that there is a limit of 50 variables per GET request.

The solution to these limitations is to make multiple GET requests and combine the data afterwards. To get around the limit on number of records each query is split into two geographic regions, the first being the Bronx and Queens and the second the other three boroughs. To get around the variable limit each query is split into three "variable sets". The first variable set is termed "variables of interest" (the actual survey items being queried) and the other two are sets of replicate weights. Thus prepping a single source dataset requires 6 separate GET requests (2 geographic regions x 3 variable sets).


### Files used in ingestion process
?How to make cool file tree visualization like in RDP?

- `PUMS_data.py` Class to coordinate entire process. All logic is executed on initialization. Bundling the data with the year and variable types is helpful for testing. 
    - Replicate weights are optional so variable set can be tested with faster run times. All indicators require replicate weights.
    - Variables are organized into "variable_types" which roughly match the different categories. 
    - Caching is implemented to save time as waiting for GET requests can several minutes
- `query_manager.py` this is responsible for taking a list of variable types and final year of survey along with flags for debugging/testing and returning a set of URLS. 
- `PUMS_request` this takes a url and returns a dataframe
- `PUMS_cleaner` additional processing. For most categorical variables it recodes variable column labels from short names to human readable. Some categorical variables it assigns to a more general category. 


## HVS
The HVS process is significantly simpler. The complexity comes from the unusual input file types. The [data](https://www2.census.gov/programs-surveys/nychvs/datasets/2017/microdata/uf_17_occ_web_b.txt) represents survey responses as a block of digits and the schema is a set of [stata import program](https://www2.census.gov/programs-surveys/nychvs/datasets/2017/microdata/stata_import_program_17.txt). The code to parse the input is in `ingest/HVS/HVS_ingestion.py`.