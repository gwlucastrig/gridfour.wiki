**Under Construction: Additional content coming soon**

# Introduction
The previous article in this series introduced techniques for reading data from GVRS files.
In this article, we will look at techniques that let us obtain descriptive information
about the underlying structure of that data.  Knowing information about the size of a raster,
product coordinate systems, and options for processing data will allow us to make
better use of the GVRS API and GVRS files.


# The GVRS file-specification API #
When an application creates a new GVRS file for storing data, it provides
information about grid size, data types, and other options using the GvrsFileSpecification
class. The first thing the GVRS API does when creating a new file is to transcribe
information from that specification into its output file.  That information remains
in place after the application is done writing data to its output and closes the file.

Later on, when an application opens that GVRS file for reading, the first thing the API does
is to extract the specification information from the file and create a new instance
of the GvrsFileSpecification class.



The code snippet below opens the ETOPO1 GVRS file that was introduced in the
previous article.  It extracts a safe copy of the file-specification
object, and uses it to print some descriptive information about the file.

    File file = new File("ETOPO1_comp.gvrs");
    try (GvrsFile gvrs = new GvrsFile(file, "r")) {
      GvrsFileSpecification spec = gvrs.getSpecification();

      int nRows    = spec.getRowsInGrid();
      int nColumns = spec.getColumnsInGrid();
      long nCells  = spec.getNumberOfCellsInGrid();

      String productLabel        = spec.getLabel();
      boolean compressionEnabled = spec.isDataCompressionEnabled();
      boolean checksumsEnabled   = spec.isChecksumEnabled();
      boolean gcs                = spec.isGeographicCoordinateSystemSpecified();

      System.out.format("Rows:                %10d%n", nRows);
      System.out.format("Columns:             %10d%n", nColumns);
      System.out.format("Cells in Grid:       %10d%n", nCells);
      System.out.println("");
      System.out.format("Product Label:       %s%n", productLabel);
      System.out.format("Compression Enabled: %s%n", compressionEnabled);
      System.out.format("Checksums Enabled:   %s%n", checksumsEnabled);
      
      // get the bounds of the real-valued (model) coordinate specification
      double x0 = spec.getX0();
      double x1 = spec.getX1();
      double y0 = spec.getY0();
      double y1 = spec.getY1();
      System.out.println("");
      if (gcs) {
        System.out.println("Geographic Coordinate System Range of Values");
        System.out.format("   latitude:   %15.6f to %15.6f%n", y0, y1);
        System.out.format("   longitude:  %15.6f to %15.6f%n", x0, x1);
      } else {
        System.out.println("Cartesian Coordinate System Range of Values");
        System.out.format("   x:  %15.6f to %15.6f%n", x0, x1);
        System.out.format("   y:  %15.6f to %15.6f%n", y0, y1);
      }
    }  

The results are shown below:

	Rows:                     10800
	Columns:                  21600
	Cells in Grid:        233280000

	Identification:      ETOPO1_Ice_c_gmt4.grd
	Compression Enabled: true
	Checksums Enabled:   false

	Geographic Coordinate System Range of Values
	   latitude:       -89.991667 to       89.991667
	   longitude:      -179.991667 to      179.991667

 ## Understanding read methods and get methods
The previous article in this series showed how to obtain data for individual raster cells in a GVRS file
using a "read" method as shown in the code snippet below:

    File file = new File("ETOPO1_comp.gvrs");
    try (GvrsFile gvrs = new GvrsFile(file, "r")) {
        GvrsElement zElement = gvrs.getElement("z");
        float value = zElement.readValue(1500, 1000);
    }

But the code for obtaining the GvrsFileSpecification from an open GVRS file used a "get" method, not a "read".
The reason for this is that the data for a file-specification object is read from the file in the GvrsFile constructor
when it first accesses the file. The getSpecification() method does not actually read data from the file.
It simply gets a safe-copy of the GvrsFileSpecification object that was already read. But when an application
attempts to obtain data from a GVRS file, it may need to perform a file-read operation (unless the
data is already in the GvrsFile object's internal cache).

In the GVRS API, the names of methods give hints about what they do. Methods named "read" or "write" access the
underlying data file.  Methods named "get" or "set" only access objects.  There's a another kind of method that
we call a "map" operation.  These perform coordinate transformation. We will discuss them more below.


