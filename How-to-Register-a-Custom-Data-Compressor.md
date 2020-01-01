**Under Construction -- New Content Coming Soon**

# Introduction
One of the motivations for creating the Gridfour G93 API was to assist investigators
who were experimenting with different techniques for compressing raster data.
To that end, G93 makes it easy to register new data-compression classes with
the existing API so that you can add custom compression functions to G93 without
modifying any of the existing API.

Currently, G93 uses two internal compression modules: one based on Huffman codes and
one based on the well-known Deflate library.  For this article, we will explore adding
a new compression module based on BZip2. For general data compression applications,
BZip2 can produce somewhat better results than Deflate, though it does require more
processing time and memory resources to do so.

One reason that BZip2 is not included in the stock Gridfour distribution is that the
Gridfour Project has adopted a _strict_ rule that the Core Gridfour module does not introduce
and secondary dependencies to a Java application. The Core module is pure Java code and
depends only on the standard Java API.  Core has no external dependencies. But, because BZip2
is not part of the standard Java API, adding it to the Core would have required allowing
an external dependency. To work around that restriction the G93 file specification allows an application
to register compression classes that belong to libraries external to Core.

## Implementing a BZip2 Compressor
Suppose we were to write a compression class called CodecBZip2 that depended on the
compression utilities in the Apache Compression Library (commons-compress-1.19.jar or more recent
versions).   The class could be written by implementing the Gridfour interface IG93CompressorCodec:

    public class CodecBzip2 implements IG93CompressorCodec {
        public CodecBzip2(){
        }
        // methods from interface as appropriate
    }

We'll discuss more about the implementation below.  For now, let's look at how the compression could
be added to a G93File object.

    G93FileSpecification spec = new G93FileSpecification(nRows, nCols, 90, 120);
    spec.addCompressionCodec("BZip2", CodecBzip2.class);  // BZip2 is an arbitrary name for the compressor
    spec.setDataCompressionEnabled(true);

    File outputFile = new File("Test.g93");
    G93File g93 = new G93File(outputFile, spec);
    g93.setTileCacheSize(G93CacheSize.Large);
    g93.setIndexCreationEnabled(true);

That's it. When the G93File instance goes to store the data for the file, it will construct an instance
of the CodecBZip2 class using the default constructor, and then use that instance to perform data compression.
Naturally, this approach leads to an set of important requirement for a supplemental compressor:
1. G93 must be able to construct an instance using the default constructor and that instance must be fully
initialized and ready for operations when initialized.
2. The Java Virtual Machine (JVM) must be able to find the class supplied as a supplemental compressor in its classpath.
3. The supplemental compressor must implement the interface IG93CompressorCodec.
