## Your own laptop

All of the software required for class is freely available.  If you are running Linux or Mac OS X, you should be able to install it on your own laptop / computer.   For Windows, see below.

## The Astro Student Computing Lab

One of the computers, "uhura", in the Astro Computing Lab has been set up with the required software.  You have received an envelope with you username and password to uhura, which allows you to log into it remotely, e.g. from your laptop.  On Linux, or from a terminal in Mac OS X, type
```
ssh username@uhura.astro.sunysb.edu -X
```
replacing _username_ with your personal username.  The "-X" should allow window formatting.  To test this, open a ds9 window:
```
ds9 &
```
If this does not work, try "-Y" instead of "-X".

## The Math SINC site

The Stony Brook Math Department maintains a lab with 45 Linux PCs:  
https://it.stonybrook.edu/services/sinc-sites/math-physics-sinc-site-cola  
Your log-in to these computers is your NetID.  You can use these computers to log onto uhura remotely.  You could also develop your code etc. on these computers directly, but note that your work has to be saved under your "MySBFiles":  
https://it.stonybrook.edu/services/mysbfiles  
Be sure to check the opening of the Math SINC Lab before heading there.

## _Help! I'm on Windows..._

Trying to install most astronomy software on a Windows machine can be a huge pain. Luckily, there is a relatively simple workaround: install a Linux emulator. [CosmoBox](http://cosmologist.info/CosmoBox/) is a user friendly choice because it comes with python and LaTeX pre-installed and allows you to work data files without loading them into the virtual environment; they get stored on your local machine.  To install, follow the bullet points under "CosmoBox Desktop."  Once you get CosmoBox running, you can refer to the Linux guidelines above!

### Remote login to astro computers from Windows
To setup an SSH connection to uhura from a Windows machine, do the following:

* Download and install PuTTY: click on "putty.exe" [here](http://www.chiark.greenend.org.uk/~sgtatham/putty/download.html)
* Download and install Xming: [here](https://sourceforge.net/projects/xming/files/Xming/6.9.0.31/Xming-6-9-0-31-setup.exe/download) 
* Launch Xming and open PuTTY. Under "host" type _uhura.astro.sunysb.edu_. Under "Category:" on the left hand side, click the "+" sign next to SSH. Then under X11, click the box next to "enable X11 forwarding"
* go back to "Session," type a session name under "Saved Sessions" and click "Save." 
* click "Open" at the bottom of the screen to start your session.  Enter your username and password as directed.
* check that everything is working by typing _ds9_ into the command line.  A new window should appear.

Once your session information is saved in PuTTY, you can login using the following steps:
* Launch Xming and PuTTY
* in PuTTY, click on the name of your saved session and then "Load"
* Click "Open" and enter your username and password