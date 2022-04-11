 
# Introduction

Recently, the Gridfour project implemented a multi-threaded approach to performing
data compression when writing raster products to files using the GVRS API.
The Gridfour library implements three separate compressors:
 
1. Huffman coding
2. Deflate (the algorithm used in "zip" files)
3. Lewis-Smith Optimal Predictors (LSOP).

All three compressors can reduce the size of a raster data set. In general,
Deflate works better than Huffman, and LSOP works better than Deflate.
Also, in general, the more powerful compressors require more processing
time than their weaker counterparts. But, depending on the nature of the
data, there are times when that extra processing does not necessarily yield
better results. Sometimes the nature of the data is such that the
more effective compressor turns out to be Huffman, or Deflate, rather than
LSOP.

Because there is no reliable way to predict which compressor will work best,
the GVRS API tries all three. When storing data, it compares the results
for each of the compressors and and picks the one that produces the smallest
output. Thus the processing-time cost of data compression is the aggregate cost
of all three compressors.

Using the optional multi-threaded approach, the GVRS API attempts to reduce
the time required to compress data by running the three compressors
in parallel.  The table below gives times-to-compress results from tests conducted
using the PackageData.java application which is included in the Gridfour software distribution.
The tests were run on a medium-powered laptop computer with a fast Solid-State Disk drive (SSD)
and multiple CPU's. Both the ETOPO1 and GEBCO 2020 products give world-wide surface elevation and ocean bathymetry
data. GEBCO 2020 has a higher resolution and contains a substantially larger number
of grid cells than ETOPO1, thus it requires more processing time.

In both cases, the use of multi-threading reduces the time to process
by nearly 50 percent.

| Product    |   Grid Size   |    Single-Thread   |   Multi-Thread  |
|------------|---------------|--------------------|-----------------|
| ETOPO1     | 10800 x 21600 |    120 seconds     |    61 seconds   |
| GEBCO 2020 | 43200 x 86400 |   1985 seconds     |  1056 seconds   |



## How different compressors affect time-to-process

The Gridfour compressors tend to be CPU-intensive processes. In fact, when we tested
the time to store the ETOPO1 data in uncompressed format running on the 
same machine that produced the results above, the data set required only 7.5 seconds
for processing. So fully almost 94 percent of the run time for ETOPO1 was spent
compressing the data.

Running the compressors through a profiler (from the Netbeans IDE),
we recorded the following times for processing ETOPO1:

| Compressor  |  Time (sec)  |
|-------------|--------------|
| Huffman     |    21.3      |
| Deflate     |    38.8      |
| LSOP        |    46.7      |

When both ETOPO1 and GEBCO 2020 were processed in single-thread mode, the overall
contribution of data compression to the total time required to process the data
was the sum of the individual times for processing.  When the three compressors
ran in parallel, the two faster compressors (Huffman and Deflate) would finished
before LSOP, but the compression process could not complete until all three finished.
Thus, the total time to process was driven by the time required
for the longest-duration processor.
 