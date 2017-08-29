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
For more complicated operations, such as taking the median of a set of images, the images first have to be combined into a multi-extension fits file.  From this point the "vector operations" in [``calc_express``](https://heasarc.gsfc.nasa.gov/lheasoft/ftools/headas/calc_express.html) become available.  For example, suppose you want to take the median of a set of images ``img1.fits``, ``img2.fits``, ... ``img9.fits``.  You would start by copying the first image into the output image:
```
cp img1.fits out.fits
```
Then, you would make a text file, let's call it ``filenames`` of the remaining files:
```
img2.fits[0]
img3.fits[0]
img4.fits[0]
img5.fits[0]
img6.fits[0]
img7.fits[0]
img8.fits[0]
img9.fits[0]
```
where the ``[0]`` specifies to take the first image extension in that file.  You can then make a multi-extension FITS file via
```
fappend @filenames out.fits
```
(It's good to verify at this point that ``out.fits`` has the number of extensions that you expect!)
