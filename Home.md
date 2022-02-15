# Welcome to the Gridfour wiki! 

Although we are just getting started, we've added articles on using the new
Gridfour Virtual Raster Store (GVRS) API.  GVRS is only part of the Gridfour
library which include tools for processing numerical raster data.
We've currently implemented interpolation logic based on B-Spline algorithms
and are working to include tools such as contouring, statistical analysis,
and other techniques.

You may access this wiki's content by clicking on the
list of articles in the panel on the right side of this page.

* The "GVRS Jump Start" articles provide a _getting-started_ guide for creating applications
  that use the GVRS API.
  data, to storing it in GVRS, the the advanced topic of writing custom data compression.
* The "How-To" articles cover both the GVRS API and other topics in added detail.
* Future articles will provide additional discussion of the utilities provided through
  the Gridfour Software Project. 
   
## Articles on General Topics
In addition to Gridfour-focused topics, our [Gridfour User Notes](https://gwlucastrig.github.io/GridfourDocs/notes/index.html) page also
covers related topics. Even if you are not using Gridfour, you may find information on our
Users Notes page that assists you in working with raster data.  Our notes pages cover
everything from data-compression algorithms for raster products, to rendering techniques, and
even to articles that tell how to extract data from public information sources in formats such as
GeoTIFF and NetCDF.

## Builds and Dependencies
The Gridfour Core module has no external depencies beyond the Java API.  Gridfour binaries (Jar files)
are now available from the Maven Central Repository of your choice.  To include Gridfour
in a maven build, you may use the following specification:

    &#60;!-- https://mvnrepository.com/artifact/org.gridfour/GridfourCore --&#62;
    &#60;dependency&#62;
        &#60;groupId&#62;org.gridfour&#60;/groupId&#62;
        &#60;artifactId&#62;GridfourCore&#60;/artifactId&#62;
        &#60;version&#62;1.0.1&#60;/version&#62;
    &#60;/dependency&#62;

