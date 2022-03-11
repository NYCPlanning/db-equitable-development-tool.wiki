## Median Calculation Work 

This work really builds on top of the foundation from the in the Population Fact Finder in its methodology. Similar to the PFF. the median calculation is done by Linear Interpolation to find the . For a more detailed explanation for linear interpolation, read further here.

### frequency_per_bin_geo
this function take the PUMS sample data,
PUMS: the raw PUMS dataframe 
bins: the json data dictionary that contains the 
geo_col: the geography that the median will be calculated on 

first the labels for the bins are generated. 

Then using the pandas `cut` function to create the new `PUMS["bin"]` variable that will generate a "bin number" each record belongs to depending on the indicator. Then a `groupby` is used to get the final results for the total sum of frequency for each bin in that geography. 

### geo_bin_counts
the returned results from the previous function is `geo_bin_counts`. It is multi-indexed dataframe with the bin of the geography as indices and the frequency for the bin as its value. Then `cumsum` is used to get cumulative frequency for each bin within the puma. 

### bins_to_median_MOE
this does what it sounds like. Turning each puma-level cumulative frequency dataframe into median and MOE.





The main difference between this and original workflow is the operation now is performed on dataframe level instead of the row level as before.  