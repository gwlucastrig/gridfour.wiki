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

# Real-valued coordinates for spatial data
TBD