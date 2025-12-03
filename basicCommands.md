# Git

### Git is a distributed version control software to track source code changes, Maintain history of the project and help developers collaborate on a project

### Git tracks project using special hidden folder in tthe projects directory called .git which contains all the history,commmits and versions of files of the current project

## git commands 

``` bash
$ git version
> git version 2.40.0.windows.1 
```
above command is use to check git version

### git help
git help us used to know about a git command if we don't know what the command is about

git help <verb>
Eg:- git help status


### git config
git config is used to add configurations for git to control git's behaviour

for Example

``` bash
git config --global user.name "arbazq"
```
this is used to set the username for git for maybe remote repo access

### git init 

git init is used to intialize a git repository in the current directory 

lets say you want to track a project from now on git init makes a .git folder insde the cuurent directory to track the hisotry of the current directory project


### git status 

git status is used to check the current status of the working directory and staging area


