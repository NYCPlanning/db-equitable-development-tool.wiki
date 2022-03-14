## Median Calculation Work 

This work really builds on top of the foundation from the [Population Fact Finder (PFF)](https://github.com/NYCPlanning/db-factfinder) methodology. Similar to the PFF. the median calculation is done by Linear Interpolation. For a more detailed explanation for linear interpolation, read further [here](https://github.com/NYCPlanning/db-factfinder/wiki/Median-calculations#estimate-calculation).

The main difference between this and PFF workflow is the operation now is performed on pandas dataframe level whereas the PFF is calculated row by row.  

### frequency_per_bin_geo
this function takes,  
PUMS: the raw PUMS dataframe.  
bins: the json data dictionary that contains the range buckets.   
geo_col: the geography that the median will be calculated on 

first the labels for the bins are generated. 

Then using the pandas `cut` function to create the new `PUMS["bin"]` variable that will generate a "bin number" each record belongs to depending on the indicator. Then a `groupby` is used to get the final results for the total sum of frequency for each bin in that geography. 

### geo_bin_counts
the returned results from the previous function is `geo_bin_counts`. It is multi-indexed dataframe with puma and the bins of the geography as indices and the frequency for the bin as its value. Then `cumsum` is used to get cumulative frequency for each bin level within the puma. 

### bins_to_median_MOE
this does what it sounds like. Turning each puma-level cumulative frequency dataframe into median and MOE.

first thing this function does is finding the index of the last bin that cumulative frequency (C) is still lower than half of the total counts (N/2). 
```python
    while C < N / 2 and i <= bin_counts.shape[0] - 1:
        # Calculate cumulative frequency until half of all units are accounted for
        print(f"C is {C}")
        print(f"i is {i}")
        i += 1
        C = bin_counts.iloc[i - 1]["cum_sum"]
    i = i - 1
```

some corner cases are handled through bottom coding, total count is 0 (median is None), and top coding. For more on bottom coding and top coding also refer [here](https://github.com/NYCPlanning/db-factfinder/wiki/Median-calculations#top-and-bottom-coding).

Then finally, we are ready to do the linear interpolation by placing the median within its bin by using the its bin width. 

## MOE 
The definition for a median MOE is also given by PFF copied here below 

`Margins of errors for medians are estimated by calculating a 1 standard error interval around a 50% proportion estimate. First, the Median class calculates the standard error of a 50% proportion (se_50)`

### get_CI_boundary
this functions calculates the boundary bins and also the cumulative percentage for those two bins. 

### get_bound

the [PFF wiki](https://github.com/NYCPlanning/db-factfinder/wiki/Median-calculations#calculate-a-confidence-interval-around-the-median) provides a very detailed explanation for the working of this function.

after the lower bound and upper bound is calculated for the confidence interval, it is then used to converted of MOE with standard procesure of multiplying the .90 CI z-sore 1.645 and divided by two.

