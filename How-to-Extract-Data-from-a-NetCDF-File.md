**Under construction -- Content Coming Soon**

Many important and useful public sources of geophysical data are distributed in the
_Network Common Data Format_ or NetCDF. NetCDF is a well supported and flexible
standard that can be adapted to a wide range of data products including both
vector and raster (grid) data types. Examples of the use of NetCDF for rasters
include digital elevation models, satellite imagery, and even ocean currents.
But NetCDF's flexibility brings a level of complexity that sometimes makes
it hard to get started with the NetCDF software libaries.

This article will attempt to assist software developers using NetCDF by presenting
an example implementation of a Java application that uses the NetCDF to
access two geophysical data products: ETOPO1 and GEBCO_2019. Both these
products provide global-scale collections of elevation and ocean-depth (bathymetry)
information.  ETOPO1 features over 233 million data points arranged in a geographic
coordinate system (a latitude/longitude grid) at regular intervals of 1 minute of arc
(equivalent to about 1.85 kilometers at the equator). GEBCO_2019 features more than
3.7 billion data points arranged with a grid spacing of 15 seconds of arc
(equivalent to about 0.46 kilometers).

The figure below illustrates the difference in resolution for the two data sets.

![Resolution of ETOPO1 versus GEBCO 2018](images/ExtractingDataFromNetCDF/Resolution_ETOPO1_GEBCO_2019.png)

The full source code for the Java application described in this article
is available as part of the "demo" module at  [The Gridfour Software Project](https://github.com/gwlucastrig/gridfour).
in the class [ExtractData.java](https://github.com/gwlucastrig/gridfour/blob/master/demo/src/main/java/org/gridfour/demo/globalDEM/ExtractData.java )

Let's get started.  Opening a NetCDF file using the Java API is easy. The code block below shows how:

    // inputPath is a Java string giving the path to a file such as
	//    1.   ETOPO1_Ice_c_gmt4.grd    
	//    2.   GEBCO_2019.nc
    NetcdfFile ncfile = NetcdfFile.open(inputPath);
	
Just like any other file-access API in Java, the NetCDF file functions can throw
I/O exceptions.  Fortunately, the NetCDF authors avoided the temptation to implement
custom exceptions (with a few exceptions), so exception-handling code for NetCDF
is largely the same as for any Java file-based API. For simplicity, the code snippets
in this article omit the exception-handling elements.



The NetcdfFile class implements access methods for reading and writing data in a NetCDF file.
The main mechanism for accessing this data is a NetCDF-defined class named "Variable".
Like conventional vari
Part of the flexibility of a NetCDF file is its ability to store multiple data sets
within a single file all with differnt names, data types, and raster definitions.
Each data set is associated with one or more Variables.