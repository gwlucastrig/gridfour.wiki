**Under Construction: New content coming soon**

# Introduction
This wiki page describes the integer indexing and real-valued coordinate systems used in the Gridfour software library.

# Integer indices for non-spatial data operations
For applications that do not require a geometry-based operations, a raster data set can be viewed as a simple two-dimensional
array. In such cases, the data contained in the raster product can be accessed using integer indices. The figure below
illustrates a typical layout of a non-spatial data grid. The the variable <i>i</i>
is used to indicate row and <i>j</i> to indicate column.  Variables <i>z<sub>i,j</sub></i> give the values for each data cell.
For reasons of software efficiency, the Gridfour library often uses arrays of one-dimension rather than two. In such cases the data is
organized in row-major order. The small numbers to in the upper-left corner of each data cell in the figure represent the
order of elements within the raster grid. This ordering scheme is also used when data is serialized for storage or
transmission between applications.


![Integer indices for raster data](images/CoordinateGrids/IntegerIndexing.png)

# Real-valued coordinates for spatial data
Many applications apply a spatial interpretation to raster data sets. In such cases, we extend the variables <i>i</i> and <i>j</i> to real-valued counterparts, <i>i&prime;</i> and <i>j&prime;</i>.  An "anchor point" designated <i>(x<sub>0</sub>, y<sub>0</sub>)</i> is attached to the center of the cell in the first row and first column of the grid. Cells are assigned as uniform width, <i>w</i>, and height, <i>h</i>.
The figure below shows an example of the assignments of coordinates to a raster product with a spatial basis.

![Attaching real-valued coordinates to a grid](images/CoordinateGrids/RealValuedCoordinates.png)

## The center-point sample interpretation of data values
The figure above shows points at the center of each raster cell. The Gridfour software library often (but not always) assumes that the data
in a raster product with a spatial basis represents a continuous surface. The data values are treated as being tied to points
located at the center of each grid cell. These points are assigned integral coordinates. Points falling between data samples are
assigned non-integral coordinates.

The center-point interpretation of data values is useful for interpolation, data-smoothing, digital filtering,
and other applications that perform operations over a continuous surface.

## Real-valued coordinate systems used in the GVRS API
The Gridfour Virtual Raster Store (GVRS) API supports 3 real-valued coordinate systems:
* <b>Grid Coordinates:</b> define a grid with an anchor point at (0,0) and cell of unit width and height. Grid coordinates
are used to perform lookup operations on raster data sets.
* <b>Cartesian Coordinates:</b> Text to follow
* <b>Geographic Coordinates:</b> Text to follow 