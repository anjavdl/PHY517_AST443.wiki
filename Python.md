### Introduction

Python is an interpreted, object oriented, high-level programming language. An interpreted programming
language is different from a compiled language in a number of ways, but in practice it means that you need to
define all of the classes and functions at the top of the code, before you use them. In compiled languages some
things can appear out of order, because the compiler reads through the whole source code before making the
compiled program. Interpreted languages are read line by line by the interpreter, so things cannot be out of
order in the code.

### Calling python
There are a number of ways of working with python, in particular:
1. interactively on the command line (shell mode)
2. with python programs / scripts
3. through jupyter notebooks
4. through [Google Colab](https://research.google.com/colaboratory/) notebooks

#### Shell mode
In shell mode, you simply type the command ``python`` or ``python3`` into a terminal, which will print some details about the version of python you have installed, the date, and the commands for how to get help, credits, and licensing information. The terminal
will show ``>>>``, which means you can now type in python commands and the interpreter will execute those commands.  Note that on the Computing Lab machines, ``python`` invokes python2.7, so you need to call ``python3`` to get python3.

#### Python programs / script
The second way to use python is in script mode. You write a text file containing all of the python
commands you want python to execute, in the order that you want them done. After you save this file,
which is called a script, you type python into a terminal with your script filename as the first argument,
and the python interpreter reads the script and executes it line by line.  An example is the [rdj2aau.py](https://github.com/anjavdl/PHY517_AST443/blob/master/exoplanet/rdj2aau.py) script that you can use to convert a list of RA, Dec, JD to azimuth, altitude, and UT date.  In this case it takes two additional filenames for the input and output files:
```
python rdj2aau.py in.txt out.txt
```
#### Jupyter notebooks
[Jupyter notebooks](https://jupyter.org/) are a great way to keep code organized and documented.  Jupyter can be used with several kernels, including python.  Please see [here](https://github.com/anjavdl/PHY517_AST443/wiki/jupyter) for further instructions specific to this class.

#### Google Colab
[Google Colab](https://research.google.com/colaboratory/) lets you run python code (in notebook format) on Google's computers.  This means that there is no need for you to install python on your own computer.  It also makes it easy to share your notebook with others through Google Drive and/or github, and thus to work collaboratively on code.  Our experience shows that if you need a particular python package for your project, it is much easier to ``install'' it on Google Colab than your own computer or the Computing Lab.

### Python tutorials for this class
[General python tutorial](https://github.com/anjavdl/PHY517_AST443/blob/master/tutorials/Python%20Primer%20notebook.ipynb)  
Data file for python tutorial: [test_data.txt](https://github.com/anjavdl/PHY517_AST443/blob/master/tutorials/test_data.txt)
<!--[spec-4561-55614-0126.fits](https://github.com/anjavdl/PHY517_AST443/blob/master/tutorials/python_tutorial/spec-4561-55614-0126.fits)-->

[Python notebook](https://github.com/anjavdl/PHY517_AST443/blob/master/tutorials/FITS%20images%20in%20python.ipynb) on reading FITS files, numpy, plotting histograms.   
Fits files: [00000025.BIAS.FIT](https://github.com/anjavdl/PHY517_AST443/blob/master/tutorials/00000025.BIAS.FIT) , [00000026.BIAS.FIT](https://github.com/anjavdl/PHY517_AST443/blob/master/tutorials/00000026.BIAS.FIT)

Older tutorials in python 2.7:
[Python primer](https://github.com/anjavdl/PHY517_AST443/blob/master/documents/python_primer.pdf), [notebook](https://github.com/anjavdl/PHY517_AST443/blob/master/tutorials/python_tutorial/Astro_Lab_Python_Tutorial.ipynb)

### Installing python on your laptop

Python is available for all common operating systems.  The easiest way to install it is through [anaconda](https://docs.continuum.io/anaconda/).  Anaconda includes all the packages needed for this lab, in particular numpy and astropy.  Anaconda does take up significant disk space, so instead you could install miniconda along with the packages you need.

<!-- ### Python on uhura
By default, ``python`` on uhura starts ``python2.7``.  To get a ``python3.5`` shell, first issue
```scl enable rh-python35 bash```
Once this is done the command ``python`` will bring up python 3.5.   Kill the shell with ``ctrl-d`` to get back to python 2.7.5 . -->

### Other python resources
Excellent tutorials and resources are available on the webpage for [Prof. Zingale's python class](http://bender.astro.sunysb.edu/classes/python-science/).
