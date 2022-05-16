Installing Git
`brew install git`

Adding username and email of git user
`git config user.name "Sarah"
git config user.email "sarah@example.com"`

Initialize a git repo using `git init`.

A hidden file called `.git` gets created.

When a file is added or changed, `git status` shows file names which are yet to be committed.

_These files are in the working area._

Add a file using `git add 'filepath'`. 

Add all files using `git add .` 

_Now the files are in staging area._

Once file is modified , and you want to revert the changes use command
`git restore filename`.

To remove a file from staged area, you can use `rm` command.

`git rm filename` removes the file from your local as well.

`git rm filename -- cached` removes only from git staging but keeps it on local.

To ignore certain files like notes, add file name to `.gitignore` file.

To check the commits made to the project use command `Git log`. 

It gives, commit Hash, author , date and the commit message, but does not show the file that is committed.

Can also use `git log --oneline` to see minimum info.

To see the committed file also in the log use option `--name-only` along with `git log`

To see the last 1 commit use `git log -n 1`

To see last 3 commits use `git log -n 3`. To see the files committed during the last 3 commits `git log --name-only -n 3`

**Branch**

Branch is a pointer to a specific commit.

To create a new branch - `git branch branch_name`

To checkout to the new branch - `git checkout branch_name`

To directly create and checkout to a new branch - `git checkout -b branch_name`

To delete a branch -` git branch -d branch_name`

To list all branches - `git branch`

**HEAD**

HEAD refers to where you are currently. 

It points to the last commit on your branch. 

When you shift branches, HEAD moves with you.

command `git log --graph --decorate` to see previous commit history along with the branch they were committed on.

**GIT MERGE**

`git merge branch` merges change from a branch to current branch.

Fast forward merge is performed when there are no extra commits in current branch than the branch that we are merging.

Doesn't create any commit.

No fast forward merge is done if there are new commits than the branch that is merged.




**Rebasing**

Rebasing a branch with master means, placing the branch commits above the commits of master.

`git rebase master` does not preserve the commit details in the master. 

It modifies the hash etc, where as `git merge master` adds a commit with all the changes in the master to your branch along with current changes in your branch. 

The commit info in master is preserved.

**Interactive Rebasing**

Rebase command with flag `i` allows user to combine several commits already made into a single commit. This is called squashing.

`git rebase -i HEAD~3` will allow user to combine last 3 commits to one. 

On using this command, an editor opens with
`pick commit 1
 pick commit 2
 pick commit 3
`

leave 1st commit with pick, and modify other 2 to squash

`pick commit 1
 squash commit 2
 squash commit 3
`
and when another editor opens add a commit message. 

This completes interactive rebasing.



