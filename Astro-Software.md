# Unix, Linux, Mac OS X

Most astronomical software is run on some variant of Unix.  On a Mac, you can access the underlying "X" system through the Terminal (under Utilities) or X11 (or [XQuartz](https://www.xquartz.org/)).  

If your laptop is not running Linux or Mac OS X, you can use the SB Math Sinc computers:  
https://it.stonybrook.edu/services/sinc-sites/math-physics-sinc-site-cola  
Your log-in is your NetID.

We are also installing a number of these software packages on a machine in the Astro Student Computing Lab.  Let me know if you are interested in using this.

### bash

The bash shell (your default command line environment on many systems) is in itself a pretty powerful programming language.  A description is found here:  
http://www.tldp.org/LDP/abs/html/

### awk and sed

Your Unix / Linux / Mac comes with ```awk```, another built-in programming language:  
https://www.gnu.org/software/gawk/manual/gawk.pdf  
as well as ```sed```, a stream editor:  
http://www.grymoire.com/Unix/Sed.html

# Windows
Trying to install most astronomy software on a Windows machine can be a huge pain. Luckily, there is a relatively simple workaround: install a Linux emulator. [CosmoBox](http://cosmologist.info/CosmoBox/) is a user friendly choice because it comes with python and LaTeX pre-installed and allows you to work data files without loading them into the virtual environment; they get stored on your local machine.  To install, follow the bullet points under "CosmoBox Desktop."  Once you get CosmoBox running, you can refer to the Linux guidelines above!

### Remote login to astro computers
To remotely login to the astro computers, you will first need to obtain a computer account. Once you are given a username and password, do the following:
* Download and install PuTTY: click on "putty.exe" [here](http://www.chiark.greenend.org.uk/~sgtatham/putty/download.html)
* Download and install Xming: [here](https://sourceforge.net/projects/xming/files/Xming/6.9.0.31/Xming-6-9-0-31-setup.exe/download) 

To start your first session, launch Xming and configure PuTTY as follows:
 * Under "Host Name" typ

***

# Programming

### python

Python is becoming ubiquitous in astronomy (and many other fields!).  Many astro packages have been written for, or ported to, python.  The easiest way to install python is via the anaconda platform:  
https://www.continuum.io/downloads  
After anaconda installation, you can install some of the astro packages via  

    conda install numpy
    conda install astropy
    conda install -c pkgw pyraf=2.1.10

(Note that pyraf requires a working iraf installation, see below.)  
A helpful feature of python is that a lot of documentation is available on the web.

### github

github is a platform for code repositories, which makes it easy for multiple people to work on one piece of software, while keeping track of changes and version.  In addition, it comes with wiki pages for documentation, and "issues" for discussion threads.  Code can be accessed via command-line, in the browser, or apps.  
https://github.com/  
Here is a starter tutorial video:  
https://www.youtube.com/watch?v=2g9lsbJBPEs  
along with a "Getting Started" repository:  
https://github.com/drphilmarshall/GettingStarted

***

# Astro Software

### ds9

Versatile tool for viewing fits files (images).  
http://ds9.si.edu/site/Home.html

### Source Extractor

Source Extractor is used to extract object catalogs from astronomical images.  
http://www.astromatic.net/software/sextractor  
http://astroa.physics.metu.edu.tr/MANUALS/sextractor/Guide2source_extractor.pdf  
The website http://www.astromatic.net/ also hosts many other useful astronomy software packages.

### topcat

Helpful for interactive viewing of large catalogs, including in fits or VOTable format.  Can interface with ds9 via the samp protocol.  
http://www.star.bris.ac.uk/~mbt/topcat/

### IRAF

Iraf used to be THE software package for astronomy.  It has lots of features, but is quite cumbersome to work with.  
http://iraf.noao.edu/  
Most (all?) iraf packages have been ported to python via ```pyraf```.

### IDL

IDL used to be the other standard software package in astronomy.  Quite powerful, but also quite expensive.
http://www.idlcoyote.com/  
The Math SINC site has IDL licenses that can be used for this lab.

***

# (Web-based) helpful tools

### astrometry.net  

Input an image of the sky, and astrometry.net will tell you exactly what part of the sky it is showing.  If given an input FITS image, it will return a FITS image with the correct astrometric header, so that pixel coordinates are mapped to (R.A., Dec.) coordinates.  astrometry.net can also be installed locally on your computer.  
http://astrometry.net/  

### StarAlt

Web tool to help plan observations.  
http://catserver.ing.iac.es/staralt/index.php

### Heavens Above

Has lots of useful information beyond satellite information, such as twilight times, and a full sky viewer.  
http://www.heavens-above.com/  

### Simbad

Astronomical database:  
http://simbad.u-strasbg.fr/simbad/

### NED

Database for extragalactic objects:  
https://ned.ipac.caltech.edu/

### AAVSO Finding Charts

The American Association of Variable Star Observers has a nice finding chart tool:  
https://www.aavso.org/apps/vsp/
