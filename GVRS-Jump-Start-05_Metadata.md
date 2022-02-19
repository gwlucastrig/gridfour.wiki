
**Under construction: Corrections and more content coming soon**

# Introduction

The GVRS metadata features enable applications to attach supplemental information to their products.
Metadata can be used to keep a record of how a product was processed, what it used for data sources,
who created it, or how application developers and data scientists can integrate
it into their own systems.

This article provides background on the ideas underlying the GVRS metadata API
and offers practical examples on how they may be used.


## Metadata at work
Here's an example of metadata at work. Although Google Earth does not support
the GVRS format (at least not yet), I was able to use the geo-referencing
metadata in a GVRS elevation data set to create a GeoTIFF image that
could be shown in a Google Earth display. In the figure below, the base
image from Google Earth is overlaid by a color-coded, shaded-relief elevation product.
I will have more to say about how this depiction was produced later on in this article.
For now, the image provides an introduction to the idea that metadata is
useful not just for documentation purposes, but can also serve in a functional
capability in data-processing workflows.

![Shaded-relief image over Nantes, France](images/GvrsConcepts/Nantes_DEM.jpg)
 