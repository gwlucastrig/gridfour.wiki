**Under construction -- Corrections and more content coming soon**

# Introduction
Gridfour's G93File classes help Java applications manage raster (grid) data in situations
where the size of the data exceeds what could reasonably be kept in memory.  To do so,
it provides an API that allows an application to seamlessly swap blocks of the grid
in and out of memory. The G93 library and file format also provide a way of
storing raster data in files that can be shared between applications or used
across multiple application runs. And, in cases where storage space or
transmission bandwidth is limited, G93 provides built-in data compression
that can reduce storage requirements by a factor of four.

This article gives an introduction to the Java API for G93 and offers
example code showing how to use it in your own applications.  As usual,
code for the applications decribed in this article is available from the
[The Gridfour Software Project](https://github.com/gwlucastrig/gridfour).
You may find the code in the Gridfour demo code tree in the class
[PackageData.java](https://github.com/gwlucastrig/gridfour/blob/master/demo/src/main/java/org/gridfour/demo/globalDEM/PackageData.java ).

## Sample Data
A wiki article that describes how to use an API to manipulate and store data
would surely benefit from have a good source of data to use as an example.
We are fortunate to have two: ETOPO1 and GEBCO_2019. These products
give world-wide Earth surface elevations and ocean depth (bathymetry) values
in a regular geographic coordinate grid.

In the ETOPO1 product, grid points
are given in a regular spacing of 1 minute of arc (e.g. 60 rows or columns for
each degree of latitude or longitude). Thus ETOPO1 includes
(360&#42;60)&#42;(180&#42;60) data values, or about 233 million samples. Storing that
many numeric values in memory requires a lot of capacity, but is not
out-of-reach for a modern computer. The GEBCO product, however, uses a finer
resolution based on a grid spacing of 15 seconds of arc (e.g. 240 rows or
columns for each degree of latitude or longitude).  That spacing results in
a data collection containing 3.7 billion samples.  And while there are plenty
of computers with sufficient memory to hold that much data, it wouldn't leave
much room for anything else.

## A Tiling Scheme
Fortunately, when dealing with such large data sets, applications seldom
need to access the entire collection all at once. So an obvious solution
to the problem of memory use is to store the data on a file and load
(or store) pieces of it on an as-needed basis. This approach is
used in data formats such as the TIFF image specification which
partition large grids into smaller, regularly sized sub-grids
known as tiles (Adobe, 1992, pg. 68).

The figure below illustrates how a tiling scheme works.  A collection of surface
 elevation and bathymetry data could be divided into regular
tiles ten-degrees across. An application requiring access to
information in Europe would load the relevant tiles without needing
to access information from South America.

![Tiling Scheme](images/PackingData/TileScheme.png)
In G93, the size of tiles are arbitrary (though all tiles must be of
a uniform size).  Applications are free to specify tile sizes according
to their needs. In the case of the ETOPO1 data set, the PackageData
demonstration application specifies a grid of 90 rows by 120 columns.
In terms of geographic coordinates, the 1-minute resolution
used in ETOPO1 means that these tiles will cover an area with a span of 
1.5 degrees latitude and 2 degrees of longitude.
This size was chosen after some experimentation because it gives a
good data compression results and provides a convenient size
for access.

Tiling is a core feature of the G93 API and deeply involved
in all its operations.  In fact, even a small grid is treated
as being tiled, though it is completely reasonable to specify
a tile size that matches that of the entire grid.

A few other details about G93 tiling are worth noting:
1. Tiles can be written or read in any order.
2. Not all tiles in the specification need to be populated with
   data. The overhead for empty tiles is small.
3. The G93 compression logic treats each tile as a separate
   block of data that is compressed individually, without
   reference to other tiles.
4. A key feature of the G93 file API is that it maintains an
   in-memory cache to store tiles for rapid access.
 

# Creating a G93 File
The G93 library is a tool for both creating raster files and accessing them.
Writing a G93 file is a 3 step process:

1. A specification is created giving the grid and tile size parameters.
   Other metadata may be specified as needed.
2. The grid specification and a file-path specification are used to
   create a new file for writing data. The initial file is treated as
   an empty collection of tiles and will typically be smaller than 1 kilobyte
   in size.
3. Values are added to the file one grid-point at a time. The internal
   book-keeping and management of tiles is mostly transparent to the
   calling application.
   
The code fragment below is taken from the PackageData example
application (with some simplifications applied for the sake of
this discussion).   PackageData extracts elevation and bathymetry
values from the ETOPO1 and GEBCO products, and stores the information
in a G93 file with optional data compreesion.  Both ETOPO1 and GEBCO
are distributed in a file format called NetCDF.  A wiki-page describing
how to read data from NetCDF files is provided at this site under the title
[How to Extract Data from a NetCDF File](https://github.com/gwlucastrig/gridfour/wiki/How-to-Extract-Data-from-a-NetCDF-File)

The parameters for the number of rows and columns in the grid are based on the
dimensions of the source data.  The number of rows and columns in the
tile were chosen because they seemed well suited to the needs of an application
that might use the G93 file.    

	NetcdfFile ncfile = NetcdfFile.open(filePathToSourceETOPO1);
	Variable z = ncfile.findVariable("z");  // the NetCDF variable for reading values

	int nRowsInGrid = 10800;  // 90 south to 90 north
	int nColsInGrid = 21600;  // 180 west to 180 east
	int nRowsInTile = 90;
	int nColsInTile = 120;

	// Create a specification for the overall grid and tiling.
	G93FileSpecification spec
            = new G93FileSpecification(nRowsInGrid, nColsInGrid, nRowsInTile, nColsInTile);
	

	// Create a G93-formatted file for output
	File outputFile = new File("ETOPO1.g93");
	G93File g93File = new G93File(outputFile, spec); 
	
When a G93 file is created, the metadata from the specification object is used to populate
the header file.  Some of this metadata is immutable and must be fully specified before
the output file is created, other elements can be adjusted after the file is opened.
We will look at some of these setting later on.

## Storing Data
As shown in the code block below, storing data in a G93 file is a relatively straightforward process.
In fact, most of complexity in the code example comes from accessing the NetCDF data
rather than writing the G93.  The example reads data from the source file one
row at a time.  This is the most efficient pattern for accessing the ETOPO1 file.
 	
	// initialize access specifications for NetCDF.
	int[] readOrigin = new int[2];
	int[] readShape = new int[2];

	for (int iRow = 0; iRow < nRowsInGrid; iRow++) {
		readOrigin[0] = iRow;
		readOrigin[1] = 0;
		readShape[0] = 1;
		readShape[1] = nColsInGrid;
		// Read one row of data from the NetCDF file.
		// The data will be stored in a NetCDF "Array" object.
		// Then loop on each column, obtain the elevation/bathymetry data
		// and store it in G93.   ETOPO1 stores data as integers.
		// GEBCO_2019 stores it as doubles.
		Array array = z.read(readOrigin, readShape);.
		for (int iCol = 0; iCol < nColsInGrid; iCol++) {
			int sample = array.getInt(iCol);
			g93.storeValue(iRow, iCol, sample);
		}
	}
	g93.flush();
	g93.close();

The snippet above would work just fine, except that it might be a little
slower than we would prefer.  The reason for this is that each row
stored to the data file requires swapping tiles in and out of memory.
Because there are 21600 columns in the master grid and 120 columns in each tile,
there are 21600/120 = 180 tiles in each row of the tiling scheme. So in order
to keep an entire row of the master-grid data in memory, the G93 API
needs to keep 180 tiles in its cache. But, by default, the G93 cache size
is only 16 tiles in size.  And 16 tiles is not wide enough to hold an
entire row of data. Because the storage process scans
one-row-at-a-time, the cache has to drop and load tiles 180 times per
row.  This approach leads to a lot of redundant reading and writing of tiles.
 
Fortunately, the tile cache size can be adjusted by
using the following adjustment before storing the data.

    g93.setTileCacheSize(G93CacheSize.Large);
	
The adjustment is applied after the G93File is opened, but before the
application starts to access data. The "Large" cache size adjustment
tells G93 to adjust the size of the
cache so that it is large enough to store an entire row (or entire column)
of tiles.  Tiles use 4 bytes per each value stored in memory. Because this
example code specifies a tile size of 90-by-120 grid values, an entire row
of 180 tiles would require 180&#42;90&#42;120&#42;4 = 7776000 bytes (about 7.4 megabytes).
This setting is not onerous, and will dramatically improve the speed
of writing a file. 

How much difference does the setting make?  With the default "Medium" 
cache size, the storage process required 237.2 seconds.  With the
"Large" size setting, it required 9.2 seconds.

Here it is worth emphasizing that the need for a larger cache size
is due to the pattern-of-access applied in packaging the data.
Had the packaging process populated a single tile at a time
(rather than spanning an entire row of tiles), the increased tile
cache size would not have been required. This consideration applies
both when writing data and when reading data for a G93 file.



  
 
 
# References
Adobe Systems Inc.,  1992. _TIFF Revision 6.0, Final-June 3, 1992_.  Accessed December 2019
from https://www.itu.int/itudoc/itu-t/com16/tiff-fx/docs/tiff6.pdf

General Bathymetric Chart of the Oceans [GEBCO], 2019. _GEBCO Gridded Bathymetry Data_.
Accessed December 2019 from [https://www.gebco.net/data_and_products/gridded_bathymetry_data/](https://www.gebco.net/data_and_products/gridded_bathymetry_data/)

National Oceanographic and Atmospheric Administration [NOAA], 2019.
_ETOPO1 Global Relief Model_. Accessed December 2019 from [https://www.ngdc.noaa.gov/mgg/global/](https://www.ngdc.noaa.gov/mgg/global/)

Sonalysts, Inc., 2019. _wXstation_. Accessed December 2019 from [http://www.sonalysts.com/products/wxstation/](http://www.sonalysts.com/products/wxstation/)

University Corporation for Atmospheric Research [UCAR], 2019. _NetCDF-Java Library_
Accessed December 2019 from [https://www.unidata.ucar.edu/software/netcdf-java/current/](https://www.unidata.ucar.edu/software/netcdf-java/current/)

 