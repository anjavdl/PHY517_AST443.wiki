## The Astro Student Computing Lab

~~Data analysis sessions and tutorials will take place in the Astro Computing Lab in ESS.  You will receive an envelope with your username and password to these computers at the beginning of the course.  There are enough computers so that every group can use one, but not enough for all students, so please bring your laptop if you have one.~~ _Things are different in Covid-times, so you will mostly be using the lab computers by logging in remotely._  

The computers in the Astro Computing Lab all run Linux, with which you should be familiar from PHY 277.  If you are a bit rusty on your Linux command line shells, you may find a "cheat sheet" such as [this one](https://image.isu.pub/090512182655-0429aa8f37f546af9770298480657ef3/jpg/page_1.jpg) useful.

#### Your log-in

You will receive either an e-mail, or a sheet of paper with your username and initial password.  **Do not give this paper to anybody else, or leave it lying around.**  With this account, you can log into any computer in the computing lab, directly or remotely (remote access is describe below). Your first action should be to change your password (see below).  

#### When using the astro lab computers in person

The fastest (and recommended) desktop manager on our systems is ``MATE``.  To select it, click on the settings wheel on the screen where you enter your password.
**Please make sure to log out when you are done!**  Do not just leave the computer with the screen locked.  
**Do not restart the computer!**  

#### Set-up, home and data directories

The first time that you log into a specific machine in the lab (e.g. ``spock``), it will set up basic configuration files in your account's home directory on that machine, ``/home/<username>``.  This will make subsequent log-ins to the same machine faster.  **Everything else in /home/username will be deleted every night.**  To not lose your files, keep them on ``/kirk/home/<username>`` or ``/astrolab/Spring_21/<username>``  (both of these are visible from all machines).

#### Changing your password

The first time that you log in, you should change your password.  To do so, log into ``kirk`` by typing the following into a terminal:
```
ssh username@kirk.astro.sunysb.edu
```
replacing _username_ with your personal username. Use the ``passwd`` command.  **Make sure to select a complex password and to keep it password safe!**  Our computers are under constant attack from outside - please do not make the system vulnerable.  

#### Data computers

The two most powerful machines in the Astro Computing Lab, ``uhura`` and ``vulcan``, have been set up with all of the required software.  You can work on them by logging in remotely, e.g. from one of the other computers in the lab, or your own laptop (see below). 

#### Where to put your data

We have a large disk to contain your data, which is separate from your ``home`` directory.  The disk space allocated to
is mounted under
```
/astrolab/Spring_21/username
```
where again you have to replace _username_ with your personal username.  The ``astrolab`` disk is visible from both ``uhura`` and ``vulcan``.

**Also make sure to back-up your data, and your scripts(!), somewhere else, e.g. your google drive!**

### Remote log-ins

You can use your own laptop to remotely access (via ``ssh``) the computers in the lab (you will want to log into ``uhura`` or ``vulcan`` directly), or one of the computers in the lab to log onto ``uhura`` / ``vulcan`` / ``kirk``, etc.  The instructions depend somewhat on your operating system (the computers in the lab all run Linux):

#### Linux

To log in _with window formatting_, type:
```
ssh username@uhura.astro.sunysb.edu -X
```
The "-X" should allow window formatting.  To test this, open a ds9 window:
```
ds9 &
```
If this does not work, try "-Y" instead of "-X".  <!--For instructions on how to set up ssh with window formatting on Windows, see below.-->

#### Mac OS

Mac is also ``X``-based, but needs to have ``X11`` (the window system that Linux uses) installed.  In newer Mac OS versions, you need to install this yourself by installing [XQuartz](https://www.xquartz.org/).  In ``XQuartz`` you can open a ``Terminal`` (in the ``Applications`` menu), from which you can use the same commands as described above for Linux systems.

#### Windows

See below.

## Your own laptop

You can use your own laptop to log into ``uhura`` and ``vulcan``, see above.  In addition, all of the software required for class is freely available.  If you are running Linux or Mac OS X, you should be able to install it on your own laptop / computer.   For Windows, see below.


## The Math SINC site

The Stony Brook Math Department maintains a lab with 45 Linux PCs:  
https://it.stonybrook.edu/services/sinc-sites/math-physics-sinc-site-cola  
Your log-in to these computers is your NetID.  You can use these computers to log onto uhura remotely.  You could also develop your code etc. on these computers directly, but note that your work has to be saved under your "MySBFiles":  
https://it.stonybrook.edu/services/mysbfiles  
Be sure to check the opening of the Math SINC Lab before heading there.-->

## _Help! I'm on Windows..._

### Remote login to astro computers from Windows
To setup an SSH connection from a Windows machine, do the following:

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

### Installing Linux software on a Windows machine

The cleanest solution is to partition your hard drive and install Linux in parallel with Windows.  Alternatively, you can try an emulator:

#### CosmoBox

Trying to install most astronomy software on a Windows machine can be a huge pain. Luckily, there is a relatively simple workaround: install a Linux emulator. [CosmoBox](http://cosmologist.info/CosmoBox/) is a user friendly choice because it comes with python and LaTeX pre-installed and allows you to work data files without loading them into the virtual environment; they get stored on your local machine.  To install, follow the bullet points under "CosmoBox Desktop."  Once you get CosmoBox running, you can refer to the Linux guidelines above!

#### Downloading VMware via Stony Brook onthehub  
_(instructions courtesy Logan Becker)_

1. Go to: [https://stonybrook.onthehub.com/WebStore/ProductsByMajorVersionList.aspx?cmi_cs=1&cmi_mnuMain=df783b53-081b-de11-9c12-0030485a8df0](https://stonybrook.onthehub.com/WebStore/ProductsByMajorVersionList.aspx?cmi_cs=1&cmi_mnuMain=df783b53-081b-de11-9c12-0030485a8df0)
2. Click on option VMware on the top
3. Click on first image (blue box)
4. Add item to cart (it is free, you may have to sign in using SB info)
5. Go to cart and purchase (again it is free)
6. Download it, you will also need the product key which is found by
  * Being signed in to onthehub (place you just downloaded it from)
  * go to Your Accounts
  * Click on VMware
  * View Details and boom
7. Now go to http://www.ubuntu.com/download/desktop
8. Download ubuntu and save it somewhere you can get easily remember
9. Go to downloaded VMware and follow installation instructions 
10. On VMware, hit Create New Virtual Machine
11. Follow instructions and when it asks for what you want to boot it on, select the downloaded ubuntu file
12. Then just follow rest of instruction and you should be good! 

13. IF you get an error about not being able to start a Virtual machine, then go to BIOS and find something that talks about Virtual Machine and enable it. 
