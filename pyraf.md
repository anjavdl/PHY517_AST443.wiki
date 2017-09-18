## Introduction
[Pyraf](http://www.stsci.edu/institute/software_hardware/pyraf) is an environment within python to use the astronomical software package [iraf](http://iraf.noao.edu/).  Iraf itself dates back to when astronomers first started using CCDs - the first release was more than 30 years ago!  Installing, setting up, and using iraf is somewhat cumbersome; pyraf provides a more familiar and user-friendly interface.  In particular, it is much easier to write scripts in python/pyraf than in iraf.  Pyraf is being developed and maintained at Space Telescope Science Institute (STScI).

## Set-up
Pyraf and iraf are installed on the analysis machines in the Astro Computing Lab.  If you are on a Linux system, you can install pyraf on your computer following [these instructions](http://www.stsci.edu/institute/software_hardware/pyraf/current/download).  Note that iraf has to be installed as well.

Pyraf expects a file ``login.cl`` to be in ${HOME}/iraf (or in ${HOME}).  It will write to both ${HOME}/iraf and ${HOME}/pyraf - the latter is created on first start-up, but the former has to be created by the user.  To make ${HOME}/iraf and create the login file, run the following:
```
cd
mkdir iraf
cd iraf
mkiraf
```
Confirm terminal type ``xgterm``. You can now start pyraf from any directory.