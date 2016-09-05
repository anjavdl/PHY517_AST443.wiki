# Unix, Linux, Mac OS X

Most astronomical software is run from some variant of Unix.  On a Mac, you can access the underlying "X" system through the Terminal (under Utilities) or X11 (or [XQuartz](https://www.xquartz.org/)).  On Windows, it's probably best to install a Linux emulator.

### bash

The bash shell (your default command line environment on many systems) is in itself a pretty powerful programming language.  A description is found here:  
http://www.tldp.org/LDP/abs/html/

### awk and sed

https://www.gnu.org/software/gawk/manual/gawk.pdf

http://www.grymoire.com/Unix/Sed.html

***

### StarAlt

Web tool to help plan observations.  
http://catserver.ing.iac.es/staralt/index.php

### ds9

Versatile tool for viewing fits files (images).  
http://ds9.si.edu/site/Home.html

### topcat

Helpful for interactive viewing of large catalogs, including in fits or VOTable format.  Can interface with ds9 via the samp protocol.  
http://www.star.bris.ac.uk/~mbt/topcat/

### python

Python is becoming ubiquitous in astronomy (and many other fields!).  Many astro packages have been written for, or ported to, python.  The easiest way to install python is via the anaconda platform:  
https://www.continuum.io/downloads  
After anaconda installation, you can install some of the astro packages via  

    conda install numpy
    conda install astropy
    conda install pyraf
    conda install pyfits

A helpful feature of python is that a lot of documentation is available on the web.

### github

github is a platform for code repositories, which makes it easy for multiple people to work on one piece of software, while keeping track of changes and version.  In addition, it comes with wiki pages for documentation, and "issues" for discussion threads.  Code can be accessed via command-line, in the browser, or apps.  
https://github.com/