Processing astronomical images requires a number of arithmetic steps such as subtracting one image from another, taking the mean (or the median) of a series of images, determining the mean pixel count value, etc.  In operations on more than one image, the operation is usually defined on a per-pixel basis, i.e. taking the difference between two images means to return the difference in counts for every pixel.

Many software packages exist for these kind of tasks.  We here introduce two methods: the first, based on the HEASARC ftools package, allows you to perform these operations from a Linux command line.  For the second method, we show you how to read an image into a python array; from there, you can use numpy for all the image operations.

### FTOOLS

HEASARC provides a lot of utilities for manipulating FITS images and tables:
https://heasarc.gsfc.nasa.gov/ftools/ftools_menu.html
https://heasarc.gsfc.nasa.gov/lheasoft/ftools/headas/heatools.html
Here we will mainly use [ftpixcalc](https://heasarc.gsfc.nasa.gov/lheasoft/ftools/headas/ftpixcalc.html) and [ftstat](https://heasarc.gsfc.nasa.gov/lheasoft/ftools/headas/ftstat.html).