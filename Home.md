## Welcome to the example_template wiki! 

This is a simple repository designed to get familiar with Git and the coding principles we use.

### Things to add:

- general description of coding principles
- workflow (issue -> branch -> Pull Request -> review -> squash merge) (pulling frequently from main)
     - Grabbing stable links, posting issue summary comments, deleting branch
- how to make symbolic links

### Merge Request Workflow

1.  Make comments in review, make changes.
2.  Grab a [stable link](https://docs.github.com/en/repositories/working-with-files/using-files/getting-permanent-links-to-files) to the issue branch, which you can use in your summary comment. (In branches where we have issue-specific folders, we grab a stable link to the issue sub as well, and remove the issue sub before the next step.)
3.  [Squash and merge](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/incorporating-changes-from-a-pull-request/about-pull-request-merges#squash-and-merge-your-commits).
4.  Remove the issue branch.
5.  Post a summary comment under the issue thread, include the stable link to the issue branch (also to the issue sub, but this is not always applicable). Include the hash of the commit where the changes were merged into main.
6.  Link to that comment under the thread for the pull request.
    
Workflow from Jesse Shapiro and based off of [gslab manual](https://github.com/gslab-econ/lab-manual/wiki/Introduction)

### Prerequisities

- Python, callable from the command line as ```python3```
- R, callable from the command line as ```Rscript```
- (Stata, Matlab tba)
- A Latex distribution (draft tba.)
- A symbolic link called ```datastore``` that points to the Dropbox folder for this repo (Link to be added)