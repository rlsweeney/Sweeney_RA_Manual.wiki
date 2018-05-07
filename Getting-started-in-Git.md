## Setup
1. [Create an account](https://github.com/) on GitHub

2. [Install git](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git) on your computer. 
    - People typically interact with Git and GitHub from the command line (or Git Bash)
    - If you prefer to work with a gui, you can install [GitHub desktop](https://desktop.github.com/). 
    - I have been using [SmartGit](http://www.syntevo.com/smartgit/) (free for academics) and like it so far. 

## Install Git Large File Storage
Git does not do well with large files/ large non-binary files. 
[GitHub will not even track files > 100 MB]

- Install [Git LFS](https://git-lfs.github.com/)
    - can check that it's installed by `git lfs install`
- Pick the files you want to use for lfs. 
    - For example: `git lfs track "*.png" `
- Make sure you track `.gitattributes`
    - `git add .gitattributes`
