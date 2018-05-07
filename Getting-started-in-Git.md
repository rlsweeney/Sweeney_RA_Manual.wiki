1. [Create an account](https://github.com/) on GitHub

2. [Install git](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git) on your computer. 
    - If you prefer to work with a gui, you can install [GitHub desktop](https://desktop.github.com/). 
    - I have been using [SmartGit](http://www.syntevo.com/smartgit/) (free for academics) and like it so far. 

3. Clone the repository onto your desktop  
**Important: Do not save github repos to Dropbox.** 
    - I use the structure `C:\Gitdir\Projects\`

**[NOTE FOR THE FIRST TIME YOU DO THIS]**
- we will be working with both GitHub and Dropbox
- we therefore need to tell GH where our respective dropbox folders are
Steps:
    - you need to create a "setup.R" file in your local copy of the repository telling R where this folder lives on your computer.
    - setup_template.R contains the code necessary
    - create a copy of this file in the main folder, change the path, and resave it as setup.R
    - it is important that you do not sync this folder with GH!
    - can do this by adding "setup.R" to the .gitignore file

4. When working locally, make sure you're on the right branch
    - typically never going to be working directly in `master`
    - instead create a branch (for example) called `Rich` and work there
    - i find it easiest to create these on GitHub first

5. After working locally, commit your changes and push to GitHub
    - a message is required when you commit
    - it's ok to make these very simple when it's just on your branch

6. Once you have changes you want to keep, submit a pull request
    - for pull requests, its important to make the commit messages very descriptive and clear

## Install Git Large File Storage
Git does not do well with large files/ large non-binary files. 
[GitHub will not even track files > 100 MB]

- Install [Git LFS](https://git-lfs.github.com/)
    - can check that it's installed by `git lfs install`
- Pick the files you want to use for lfs. 
    - For example: `git lfs track "*.png" `
- Make sure you track `.gitattributes`
    - `git add .gitattributes`