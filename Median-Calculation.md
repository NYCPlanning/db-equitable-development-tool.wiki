## Median Calculation Work 

This work really builds on top of the foundation from the in the Population Fact Finder in its methodology. Similar to the PFF. the median calculation is done by Linear Interpolation to find the . For a more detailed explanation for linear interpolation, read further here.

### freuqnecy_per_bin_geo
this function take the PUMS sample data,
PUMS: the raw PUMS dataframe 
bins: the json data dictionary that contains the 
geo_col: the geography that the median will be calculated on 

first the labels for the bins are generated. 

Then using the pandas `cut` function to create the new `PUMS["bin"]` variable that will generate count in each of those buckets. 



The main difference between this and original workflow is the operation now is performed on dataframe level instead of the row level as before.  