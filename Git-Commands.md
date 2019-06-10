Git and GitHub
Git can keep track of changes made to code, synchronize code between different people, test changes to code without losing the original, and revert back to old versions of code.
GitHub is a website that stores Git repositories on the internet to facilitate the collaboration that Git allows for. A repository is simply a place to keep track of code and all the changes to code.

**Git commands:**
* git clone <url> : take a repository stored on a server (like GitHub) and downloads it
* git add <filename(s)> : add files to the staging area to be included in the next commit
* git commit -m "message" : take a snapshot of the repository and save it with a message about the changes
* git commit -am <filename(s)> "message" : add files and commit changes all in one
* git status : print what is currently going on with the repository
* git push : push any local changes (commits) to a remote server
* git pull : pull any remote changes from a remote server to a local computer
* git log : print a history of all the commits that have been made
* git reflog : print a list of all the different references to commits
* git reset --hard <commit> : reset the repository to a given commit
* git reset --hard origin/master : reset the repository to its original state (e.g. the version cloned from GitHub)

When combining different versions of code, e.g. using git pull, a merge conflict can occur if the different versions have different data in the same location. Git will try to take care of merging automatically, but if two users edit, for example, the same line, a merge conflict will have to be manually resolved.

To resolve a merge conflict, simply locally remove all lines and code that are not wanted and push the results.

**Branching** is a feature of Git that allows a project to move in multiple different directions simultaneously. There is one master branch that is always usable, but any number of new branches can be created to develop new features. Once ready, these branches can then be merged back into master.

When working in a Git repository, HEAD refers to the current branch being worked on. When a different branch is checked out, the HEAD changes to indicate the new working branch.

When merging a branch back into master, there is the possibility for merge conflicts to arise.

**Some Git commands related to branching:**
* git branch : list all the branches currently in a repository
* git branch <name> : create a new branch called name
* git checkout <name> : switch current working branch to name
* git merge <name> : merge branch name into current working branch (normally master)

Any version of a repository that is not stored locally on a device is called a remote. Origin is used to refer to the remote from which the local repository was originally downloaded from.
Some Git commands related to remotes:
* git fetch : download all of the latest commits from a remote to a local device
* git merge origin/master : merge origin/master, which is the remote version of a repository normally downloaded with git 
  fetch, into the local, preexisiting master branch

Note that git pull is equivalent to running git fetch and then git merge origin/master

A fork of a repository is an entirely separate repository which is copy of the original repository. A forked repository can be managed and modified like any other, all without affecting the original copy.

Open source projects are often developed using forks. There will be one central version of the software which contributors will fork and improve on, and when they want these changes to be merged into the central repository, they submit a pull request.

A pull request can be made to merge a branch of a repository with another branch of the same repository or even a different repository. Pull requests are a good way to get feedback on changes from collaborators on the same project.
Note that forks and pull requests are both GitHub specific features.

**Do**
* make smaller, logically self-contained commits
* write nice commit messages, with a concise subject line and a useful description of what change is being made and why
* If you think you screwed up a repository (yours or a shared one), STOP and ask for help on devel@open-mpi.org. Many Git operations are reversible if you don't take too many steps in the wrong direction.
* run git gc on your repository periodically, it will speed up many operations and shrink the space consumed on disk by your .git directory


**Don't**
* change published history
* change published history!
* delete or rename published tags, this is a real pain to unwind
* make large rambling commits that intermix multiple unrelated changes
* make unnecessary whitespace changes in the same commit where you are changing logic
* commit any large binaries to the repository, this will rapidly increase the storage space required for everybody's clones
* use git filter-branch unless you really know what you are doing, and especially don't use it on published history