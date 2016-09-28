# Your own laptop

All of the software required for class is freely available.  If you are running Linux or Mac OS X, you should be able to install it on your own laptop / computer.   For Windows, see below.

# The Astro Student Computing Lab

One of the computers, "uhura", in the Astro Computing Lab has been set up with the required software.  You have received an envelope with you username and password to uhura, which allows you to log into it remotely, e.g. from your laptop.  On Linux, or from a terminal in Mac OS X, type
```
ssh username@uhura.astro.sunysb.edu -X
```
replacing _username_ with your personal username.  The "-X" should allow window formatting.  To test this, open a ds9 window:
```
ds9 &
```
If this does not work, try "-Y" instead of "-X".