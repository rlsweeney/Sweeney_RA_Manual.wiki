If you get stuck, check [this](http://ohshitgit.com/) out. 

## Merging changes from master in to a branch
Say you are working on the branch `rich`, which you created from master a while ago. In the meantime, someone else made changes to other files in the `master' branch. You'd like to get those changes, but aren't ready to submit a pull request yet. 

This is one of those things that is easiest to do from the command line.  
**Steps:**
1. Make sure your local master branch is up to date.    
`git checkout master`   
`git pull origin master`   

2. Go back to your branch and merge to master   
`git checkout rich`   
`git merge master`   

Note that this change only takes place locally, so need to `git push origin` to sync to GitHub. 

## Creating a pull request
After you've committed and pushed changes to your branch, we will often eventually want to incorporate these changes into the master branch. 
[Note: This definitely doesn't have to happen every time you commit. Just after you've got a bunch of changes you're happy with, or if you have some crucial change (say to the data prep code)]

**Steps:**
1. Go to github and checkout your branch. Make sure the most recent commit you want to merge into master has been uploaded.

2. Click on open pull request. Here you want to be pretty descriptive about what exactly is changing / being added.

3. Github will tell you how different these edits are. 
- Often, you are just adding a file, and GH will say the changes can be merged automatically. 
- Other times, the files will differ with no obvious preferred version, and GH will call these "conflicts". 
- After the pull request is submitted, I will review any conflicts and accept. Then, all of the changes will be integrated into master. 

## What to do if your commit doesn't push for some reason
This happens to me mainly if I've accidentally tried to push a file that is above GitHub's size limit (100MB). 
In this case, what you want to do is save the files you do want to keep, reset head hard, and try again with the problematic file removed or ignored. 

**Steps:**
1. Checkout what commit you want to revert to:
`git reflog`

2. Reset to the one you want (probably 1)
`git reset HEAD@{1} --hard`

## Completely kill repository history
- delete all commit history
	- [this](https://stackoverflow.com/questions/13716658/how-to-delete-all-commit-history-in-github) worked perfectly in gitbash