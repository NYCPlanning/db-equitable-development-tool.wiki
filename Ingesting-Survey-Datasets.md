Raw data from two [surveys](https://stats.oecd.org/glossary/detail.asp?ID=2620) are used for this project. These are the only data sources for this project that aren't downloaded via data engineering's data library. These are the [Public Use Microdata Sample (PUMS)](https://www.census.gov/programs-surveys/acs/microdata.html) and [NYC Housing and Vacancy Survey (HVS)](https://www.census.gov/programs-surveys/nychvs.html). 

To learn about the ingestion process for all other source data, refer to the [data library repo](https://github.com/NYCPlanning/db-data-library).

## PUMS
Ingestion of PUMS data is done through an API hosted by the census bureau. Specific variables and geographic regions are specified as parameters in the GET requests sent to the API. The [Microdata Access Tool (MDAT)](https://data.census.gov/mdat/#/) was helpful in the exploratory process to find the correct survey periods, variables, and geographic regions. 

### Limitations of API
Much of the complexity in this process involves hacking around two limits of the API. 

1. The first is that there is a limit on the number of records it will return. This limit isn't clearly stated anywhere, but if all survey responses across all NYC PUMAs are queried at once it returns an error. But it does return records for 1/2 of NYC PUMAs. 
2. The second is that there is a limit on the number of variables. 


### Files used in ingestion process


## HVS