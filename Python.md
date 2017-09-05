### Introduction

Python is an interpreted, object oriented, high-level programming language. An interpreted programming
language is different from a compiled language in a number of ways, but in practice it means that you need to
define all of the classes and functions at the top of the code, before you use them. In compiled languages some
things can appear out of order, because the compiler reads through the whole source code before making the
compiled program. Interpreted languages are read line by line by the interpreter, so things cannot be out of
order in the code.

### Calling python
There are 3 main ways of working with python:
1. interactively on the command line (shell mode)
2. with python programs / scripts
3. through jupyter notebooks

#### Shell mode
In shell mode, you simply type the command ``python`` into a terminal, which will print some details about the version of python you have installed, the date, and the commands for how to get help, credits, and licensing information. The terminal
will show ``>>>``, which means you can now type in python commands and the interpreter will execute those commands.

#### Python programs / script
The second way to use python is in script mode. You write a text file containing all of the python
commands you want python to execute, in the order that you want them done. After you save this file,
which is called a script, you type python into a terminal with your script filename as the first argument,
and the python interpreter reads the script and executes it line by line.  An example is the [rdj2aau.py](https://github.com/anjavdl/PHY517_AST443/blob/master/exoplanet/rdj2aau.py) script that you can use to convert a list of RA, Dec, JD to azimuth, altitude, and UT date.  In this case it takes two additional filenames for the input and output files:
```
python rdj2aau.py in.txt out.txt
```

#### Jupyter notebooks
[Jupyter notebooks](https://jupyter.org/) are a great way to keep code organized and documented.  Notebooks have individual cells, which can be in the kernel language (in this case, python), or in markdown (the language also used by github).  A single cell can be run by hitting command-enter or shift-enter (the latter automatically advances to the next cell).  A cheat-sheet for Markdown syntax can be found [here](https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet). Note that markdown cells support LaTeX equations.  To start jupyter, type
```
jupyter notebook
```
on your command line.  This will open a browser window, from which you can navigate to the notebook of choice.  On uhura, jupyter only works with chrome, so you need to start it with
```
jupyter notebook --browser="google-chrome"
```
To exit jupyter, hit ``ctrl-c`` twice in the terminal from which you started it.  Not doing so will slow down the computer you're running on.

### Python tutorials for this class
[General python tutorial](https://github.com/anjavdl/PHY517_AST443/blob/master/tutorials/python_tutorial/Astro_Lab_Python_Tutorial.ipynb)  
Data for python tutorial: [test_data.txt](https://github.com/anjavdl/PHY517_AST443/blob/master/tutorials/python_tutorial/test_data.txt) , 
[spec-4561-55614-0126.fits](https://github.com/anjavdl/PHY517_AST443/blob/master/tutorials/python_tutorial/spec-4561-55614-0126.fits)

[Python notebook](https://github.com/anjavdl/PHY517_AST443/blob/master/tutorials/FITS%20images%20in%20python.ipynb) on reading FITS files, numpy, plotting histograms.   
Images: [00000025.BIAS.FIT](https://github.com/anjavdl/PHY517_AST443/blob/master/tutorials/00000025.BIAS.FIT) , [00000026.BIAS.FIT](https://github.com/anjavdl/PHY517_AST443/blob/master/tutorials/00000026.BIAS.FIT)

[Python primer](https://github.com/anjavdl/PHY517_AST443/blob/master/documents/python_primer.pdf)

### Installing python on your laptop

Python is available for all common operating systems.  The easiest way to install it is through [anaconda](https://docs.continuum.io/anaconda/).  Anaconda includes all the packages needed for this lab, in particular numpy and astropy.  Anaconda does take up significant disk space, so instead you could install miniconda along with the packages you need.

### Python on uhura
By default, ``python`` on uhura starts ``python2.7``.  To get a ``python3.5`` shell, first issue
```scl enable rh-python35 bash```
Once this is done the command ``python`` will bring up python 3.5.   Kill the shell with ``ctrl-d`` to get back to python 2.7.5 .

### Other python resources
Excellent tutorials and resources are available on the webpage for [Prof. Zingale's python class](http://bender.astro.sunysb.edu/classes/python-science/).
