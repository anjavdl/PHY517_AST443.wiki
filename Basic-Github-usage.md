## Getting Started

A good way to familiarize yourself with github is to work through the no-coding-necessary "Hello, world" tutorial:  
https://guides.github.com/activities/hello-world/

To use git's many functionalities from the command line, you'll want to add an SSH key to your account:  
https://help.github.com/articles/generating-an-ssh-key/

## Checking out a repository

On the page of the repository you would like to check out, click on the green "Clone or download" button, select "Use SSH", and copy the shown line to your clipboard, e.g. 
```
git@github.com:anjavdl/git_test.git
```
You can now "clone" the repository from your command line:
```
git clone git@github.com:anjavdl/git_test.git [local name]
```
where the third argument needs to be replaced by the line you copied from the repository.  The fourth argument is optional; you can specify how you would like to name the repository on your computer.  The default is to use the name of the directory, in this case ``git_test``.

## Committing changes to your local copy

You can now edit the files on your local copy of the repository.  Adding new files is done via
```
git add <filename>
```
Git really works with two repositories: one of them is your local copy, and the other one lives on the git servers.  To commit your edits to the local repository, use ``git commit'':
```
git commit -m "Useful description of the changes you made" [filename]
```
The part behind ``-m`` is for the comment that accompanies your commit.  If no ``-m`` argument is given, ``git`` will launch your favorite text editor to prompt you for a description.  Good descriptions of your edits are an important part of good coding practices!  
Note that you can specify to commit only individual files through the last argument.  By default, all files that have been modified (and that are version-controlled through git) will be committed. 

## Committing changes to the repository _without_ review

In general, code changes should be made through pull requests, and should involve somebody checking your code.  However, there may be instances where it's ok to directly commit your changes to the repository.  This is done with
```
git push [filename]
```
Note that you need to have ``committed`` your changes locally first!

## Branches and Pull Requests

One of git's most useful features are "pull requests".  Imagine that you have added a new feature to somebody's coding project, and you think it is now ready to become part of the main code - this is when you "request" that they "pull" the code from your repository into the main project.  Pull requests give you the opportunity to have somebody review the code before merging, and to discuss the changes.  
Pull requests are made from one ``branch`` of a repository to another one.