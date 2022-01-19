Some data sources for this project include *replicate weights* assigned to each record. These consist of 80 weights assigned to each record along with the original weight. These are used to quantify the uncertainty of population-level estimates in a bootstrap-like manner. 

You can read about common statistical approaches associated with replicate weights [in this Census Bureau documentation](https://www.census.gov/content/dam/Census/library/publications/2021/acs/acs_pums_handbook_2021_ch05.pdf).

The statistical analysis using the replicate weights is done with the [survey package in R](https://cran.r-project.org/web/packages/survey/survey.pdf). We chose to integrate R as it's a commonly used technology for these sorts of analyses. It's popularity makes it easier to find relevant documentation and examples online.

The NYC Department of Housing Preservation and Development includes R in [it's documentation on how to use replicate weights](https://www.census.gov/programs-surveys/nychvs.html). 

The two data sources that include replicate weights are the Census ACS [Public Use Microdata Sample (PUMS)](https://www.census.gov/programs-surveys/acs/microdata.html) and NYC Department of Housing Preservation [Housing and Vacancy Survey (HVS)](https://www.census.gov/programs-surveys/nychvs.html)