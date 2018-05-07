## Branch - Commit - Pull Request workflow 
- At any given point in time, the `master` branch contains stable versions of the files we want to keep. 
- When we make changes, we want to create a separate branch to work in before integrating the changes into master. 
- Branches should be "issue" focused
    - However, you can also make branches to play around with some files (for example I might have a branch called `rs_scratch`)
    - It's easiest to just create the branch on GH first then clone 
- Once you're happy with the changes, submit a pull request. 
    - Be sure to clearly document the changes. 
    - I will review them, resolve differences, and integrate into `master`.
- More info on this "branch-commit-pull request" workflow [here](https://guides.github.com/introduction/flow/)
- One important thing to remember: With few exceptions, you always want to create your branch off the master branch. This facilitates merging later. 

## Using issues
- GitHub issues are where we'll create lists of things we need to do. 
- These can contain to-do check boxes or general descriptions of tasks in flux. 
- Ideally each task would map to an actionable set of steps that will culminate in a pull request. 
- We can also use issues to store notes from meetings, model ideas, etc. 
