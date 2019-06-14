# Major design considerations
1. Move to pandas/xarray
2. Focus on netcdf and csv as data storage
3. Strip down to value added functionality in our problem domain.


# Data Structures
##Time and ##TimeDelta:
* Contenders are numpy and pandas times and timeDelta. Believe (check) that only the pandas version wraps both the absolute (timeDelta) and calendar based (dateutil) style.
* Create a vtime() factory function that will hide the back-end implementation better
* Maintain the constructor functions for deltas (seconds(30), ... years(10) ), again to hide the implementation
* Parsed strings should follow pandas/xarray standards.

##Time Series:
Contenders are pandas dataframe (and series) and xarray.DataArray functions api should work interoperably on these provided that the data structure has a "time" dimension.
*Is it true that only xarray adequately contains metadata? 








 