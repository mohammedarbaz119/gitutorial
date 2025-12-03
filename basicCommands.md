# Git

### Git is a distributed version control software to track source code changes, Maintain history of the project and help developers collaborate on a project

### Git tracks project using special hidden folder in tthe projects directory called .git which contains all the history,commmits and versions of files of the current project

### Git tracks history into commits and branches are just pointers to these commits so one branch may ppoint to one commit and anohter branch maybe point to first branch's previous commit like a parent child realtionship so history is like in form of a tree like structure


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
here is a output of git status showing the untracked files which be put in the the staging area

## Staging area is a area where tracked files are kept waiting to be included in the history of the project via a commmit

### git add

git add is used to add the untracked / modified files into the staging area

### git commit 

git commit is used to commit/save the chnages from the staging area to the git project repository

syntax for commit command is 

```bash
git commit -m"write your message here"
```

commit messages should have a meaning like for example what si the commit doing like adding a new feature the project 


### git log 
git log shows the commit history of a repository, it shows for every commit its hash,it message,its author 


### git clone

git clone is used to copy a remote repository into our local git machine

## before pushing or pulling from remote a repo you need a link to the remote repo and you can do that using *git remote* command

### git push

git push is used to push our local repository changes to a remote repository


### git pull 

git pull is used to pull the remote repo chnages into our local repository changes 


### git switch 
git switch is used to switch to different branches in a git repository 
Example :

```bash
git swtich -c b1
```

the -c is used to create the branch if its not made and swtich to it from the current branch we were in


### git merge 

git merge is used to merge changes from the source branch in to the target branch which is the branch in which we are currenlty in 