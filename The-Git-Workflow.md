# Work local - think global.

In order to properly work and update this pipeline one of the following workflows is recommended: 

## The old school way aka. using the command line:

If one wants to use git in the command line a few prerequisites need to be met. 

One needs **a) a remote** git repository **b) a local** git repository and **c) a way to connect** these.\
A remote is either a **HTTPS URL** such as `https://github.com/user/repo.git` or a **SSH URL** such as `git@github.com:user/repo.git`.\
Once set up your **default remote** is called `origin`. In order to **create a remote** repository one calls `git remote add origin <REMOTE_URL>` whilst in your local repository. Now the name `origin` is connected with the `<REMOTE_URL>`. One can check if this worked by calling `git remote` which lists all remotes connected to the local repository.\
Using the **SSH is best practice** as this avoids potential issues with firewalls etc. However, in order to use the SSH connection one **needs a personal access token (PAT)**. This PAT works similar to a password and can be created on the github website. For more information look [here](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens). Once this PAT is set up git will ask for your username and the PAT every time you `git clone`, `git fetch`, `git push` etc.\
For our pipeline setup the **remote branch we ultimately want to push to is ‘development_continuousData’**. However, if there are **experimental changes** where you are unsure whether or not they might break the pipeline and you still want to share these with the labmembers you should push to **your own dev branch**.

Once the remote and the PAT has been set up one uses the **‘normal’ git workflow** in order to push and commit changes from your local repository to the remote repository. An example could look like this: you have a brilliant idea for a new method of removing artefacts and want to share this exciting discovery with the lab. You implement the changes on your local machine and test it to see if it really removes artefacts. Once satisfied you use `git add <FILENAME>` (or `git add .` if you want to add all the changes) followed by `git commit -m "Add fancy new artefact removal"`. Finally once you are ready to push it to the remote you use `git push origin <LOCAL_REPO_NAME>`. 

## The easy way aka. using github:

If setting up the PAT and/or using the command line feel like time you would rather spend thinking about important science stuff or drinking coffee this workflow is for you. Here the idea is to **skip the remote setup completely** and to use the github **website interface**.

You **implement** and test changes to the pipeline **locally** on your own machine. Once satisfied you **open the github repository of the pipeline**, select the ‘development_continuousDate’ branch, navigate to the directory where you want to change/add files (e.g. `/code/functions/`) and click on the **‘Add file’ button**. There you select ‘Upload files’ if you changed an existing file or ‘Create new file’ if you implemented something completely new. Now you can **drag the file** into the interface, add a sensible commit message and finally commit the changes by clicking the **‘Commit changes’ button**. Voilà. 

### Git command line cheat sheet:

If you choose to to use the command line approach here is an exhaustive list of git commands:

-   `git help <command>`: get help for a git command
-   `git init`: creates a new git repo, with data stored in the `.git` directory
-   `git status`: tells you what’s going on
-   `git add <filename>`: adds files to staging area
-   `git commit`: creates a new commit
    -   Write [good commit messages](https://tbaggery.com/2008/04/19/a-note-about-git-commit-messages.html)!
    -   Even more reasons to write [good commit messages](https://chris.beams.io/posts/git-commit/)!
-   `git log`: shows a flattened log of history
-   `git log --all --graph --decorate`: visualizes history as a DAG
-   `git diff <filename>`: show changes you made relative to the staging area
-   `git diff <revision> <filename>`: shows differences in a file between snapshots
-   `git checkout <revision>`: updates HEAD and current branch

-   `git branch`: shows branches
-   `git branch <name>`: creates a branch
-   `git checkout -b <name>`: creates a branch and switches to it
    -   same as `git branch <name>; git checkout <name>`
-   `git merge <revision>`: merges into current branch
-   `git mergetool`: use a fancy tool to help resolve merge conflicts
-   `git rebase`: rebase set of patches onto a new base

-   `git remote`: list remotes
-   `git remote add <name> <url>`: add a remote
- `git remote set-url` changes the URL of the remote
-   `git push <remote> <local branch>:<remote branch>`: send objects to remote, and update remote reference
-   `git branch --set-upstream-to=<remote>/<remote branch>`: set up correspondence between local and remote branch
-   `git fetch`: retrieve objects/references from a remote
-   `git pull`: same as `git fetch; git merge`
-   `git clone`: download repository from remote

-   `git commit --amend`: edit a commit’s contents/message
-   `git reset HEAD <file>`: unstage a file
-   `git checkout -- <file>`: discard changes

-   `git config`: Git is [highly customizable](https://git-scm.com/docs/git-config)
-   `git clone --depth=1`: shallow clone, without entire version history
-   `git add -p`: interactive staging
-   `git rebase -i`: interactive rebasing
-   `git blame`: show who last edited which line
-   `git stash`: temporarily remove modifications to working directory
-   `git bisect`: binary search history (e.g. for regressions)
-   `.gitignore`: [specify](https://git-scm.com/docs/gitignore) intentionally untracked files to ignore