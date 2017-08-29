Processing astronomical images requires a number of arithmetic steps such as subtracting one image from another, taking the mean (or the median) of a series of images, determining the mean pixel count value, etc.  In operations on more than one image, the operation is usually defined on a per-pixel basis, i.e. taking the difference between two images means to return the difference in counts for every pixel.

Many software packages exist for these kind of tasks.  We here introduce two methods: the first, based on the HEASARC ftools package, allows you to perform these operations from a Linux command line.  For the second method, we show you how to read an image into a python array; from there, you can use numpy for all the image operations.

### FTOOLS

HEASARC provides a lot of utilities for manipulating FITS images and tables:
https://heasarc.gsfc.nasa.gov/ftools/ftools_menu.html
https://heasarc.gsfc.nasa.gov/lheasoft/ftools/headas/heatools.html
Here we will mainly use [ftpixcalc](https://heasarc.gsfc.nasa.gov/lheasoft/ftools/headas/ftpixcalc.html) and [ftstat](https://heasarc.gsfc.nasa.gov/lheasoft/ftools/headas/ftstat.html).

You can use ``ftpixcalc`` for image arithmetic right on the command line, e.g.
```
ftpixcalc out.fits (a-b) a=img1.fits b=img2.fits 
```
takes the difference between ``img1.fits`` and ``img2.fits``, and writes the result to ``out.fits``.

An easy way to take the average of a number of images is through a line like this:
```
ftpixcalc out.fits (a+b+c+d)/4 a=img1.fits b=img2.fits c=img3.fits d=img4.fits
```
For more complicated operations, such as taking the median of a set of images, the images first have to be combined into a multi-extension fits file.  From this point the "vector operations" in [``calc_express``](https://heasarc.gsfc.nasa.gov/lheasoft/ftools/headas/calc_express.html) become available.