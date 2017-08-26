### General

The bash shell (your default command line environment on many systems) is in itself a pretty powerful programming language.  A description is found here:  
http://www.tldp.org/LDP/abs/html/

### Setting up your bash shell on uhura

You need to tell your bash environment where the various executables (and other files) are located on uhura.  To do so, copy the following into your ``.bashrc`` file:
```
export PATH=${PATH}:/usr/local/bin
export PATH=${PATH}:/usr/local/astrometry/bin
export PATH=${PATH}:/usr/local/stscl_iraf/bin
export PATH=${PATH}:/usr/local/heasoft621/ftools/x86_64-unknown-linux-gnu-libc2.17/bin

export TEXINPUTS=.:/usr/local/latex/aastex_v611/:$TEXINPUTS
```
After you have done this, type ``. ${HOME}/.bashrc`` for these changes to take effect for your current session.  Alternatively, log out and log back in - the ``.bashrc`` file is loaded on start-up.