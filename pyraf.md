## Introduction
[Pyraf](http://www.stsci.edu/institute/software_hardware/pyraf) is an environment within python to use the astronomical software package [iraf](http://iraf.noao.edu/).  Iraf itself dates back to when astronomers first started using CCDs - the first release was more than 30 years ago!  Installing, setting up, and using iraf is somewhat cumbersome; pyraf provides a more familiar and user-friendly interface.  In particular, it is much easier to write scripts in python/pyraf than in iraf.  Pyraf is being developed and maintained at Space Telescope Science Institute (STScI).

## Set-up
Pyraf and iraf are installed on the analysis machines in the Astro Computing Lab.  If you are on a Linux system, you can install pyraf on your computer following [these instructions](http://www.stsci.edu/institute/software_hardware/pyraf/current/download).  Note that iraf has to be installed as well.

Pyraf expects a file ``login.cl`` to be in ${HOME}/iraf (or in ${HOME}).  To make ${HOME}/iraf and create the login file, run the following:
```
cd
mkdir iraf
cd iraf
mkiraf
```
Confirm terminal type ``xgterm``. You can now start pyraf from any directory. On first start-up, it will create the directory ${HOME}/iraf/pyraf for its cache.

## Usage

Similar to python, you need to load the packages you want to use.  Iraf's packages are organized into a directory-like structure; type ``?`` to see a list of the sub-packages under the current package.  You can load a package (but not the sub-packages) by typing its name.  For example, to load the package ``images`` and then the sub-package ``imutil``, you would type:
```
images
imutil
```

## IMPORTANT

* Pyraf expects all images to have the extension ".fits".  Rename your images if necessary.
* You can still execute bash commands from within pyraf, just prepend them with "!".  For example:
```
!ds9 &
```
will bring up a ds9 window