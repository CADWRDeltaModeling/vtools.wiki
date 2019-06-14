# Major design considerations
1. Move to pandas/xarray
2. Focus on netcdf and csv as data storage. De-emphasize dss.
3. Strip down to value added functionality in our problem domain.


# Data Structures
## Time and TimeDelta:
* Contenders are numpy and pandas times and timeDelta. Believe (check) that only the pandas version wraps both the absolute (timeDelta) and calendar based (dateutil) style.
* Create a vtime() factory function that will hide the back-end implementation better
* Maintain the constructor functions for deltas (seconds(30), ... years(10) ), again to hide the implementation
* Parsed strings should follow pandas/xarray standards.

## Time Series:
Contenders for the main backend are pandas dataframe (and series) and xarray.DataArray.  
* pd.Dataframe seems to be natural for csv tables (data that has been reduced to 2d) and DataArray for multidimensional data.
* Functions api should work interoperably on these provided that the data structure has a "time" dimension, giving good multidimensional results as far as scaling will allow. 
* Mostly we should follow CF for things like units. Seems like only xarray adequately contains metadata slot? 
* CF conventions leaves a couple items not well-defined for our purposes:
1. sampling interval for data that are advertised as "regular" 
2. the CF way of expressing cell averages with cell_methods is a bit clunky for our main case, which is averages over prescribed regular intervals. In this case it is nice to just say whether the stamp is at the beginning or end of the interval and skip the cell boundaries attribute. Need to figure out how longer averages are typically done ... I tend to favor stamping January data on January 1, but we have to test converters carefully because this could cause a lot of issues with DSS data.

* Data Sources
Main data sources will be:
1. CSV which often converts nicely to pd. data frame and doesn't have metadata.
2. netcdf, which often converts nicely to xarray dataset or dataarray and does have metadata

Writing to csv for 2D data arrays using pandas is trivial and we don't have to micromanage this, just make it convenient for some of the more popular cases. We should make sure the time formats are standardized for our own work, but maybe this isn't something we need to dictate. Should we have a way of describing name-value pair or units metadata for csv, or just agree to drop it? There is a W3 convention on it.

Use cases:
1. DSS data: derived from dumped dss files. Decide handling of period ops and time stamp conventions.
2. SCHISM station output
3. All the read_ts() formats (NOAA, USGS, CDEC, etc), most can be re-handled with pd.read_csv. Should we continue with the sniffers or just expect the reader to know what they are loading?
4. DSM2 outputs?
5. netCDF files:
   a. SCHISM atmospheric 
   b. UGRID???? Or should we punt to other peoples tools?
   c. Univariate series written using templated metadata so that we don't have to write every little detail concerning, say, DWR or USGS generated metadata.
























 