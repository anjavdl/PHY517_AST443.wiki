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
