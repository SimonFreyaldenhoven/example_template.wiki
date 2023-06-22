## Welcome to the example_template wiki! 

This is a simple repository designed to get familiar with Git and the coding principles we use. Much of this document is based on the [gslab manual](https://github.com/gslab-econ/lab-manual/wiki/Introduction). The same authors have a a great background reading: [Code and Data for the Social Sciences: A Practitioner's Guide](https://web.stanford.edu/~gentzkow/research/CodeAndData.pdf) that I recommend to read before continuing.

## Git

We use git as for version control in our projects. Depending on the nature of the project we will use either Github or Gitlab to host the project. The differences between the two are minor. On either platform, we mainly use issues to manage tasks and streamline communication around our projects. Think of these as our "project management" tool.

**Make sure you never commit large files (e.g. datasets).** For any large file we use dropbox or a shared folder on the cluster for more sensitive data. To link the the folder that contains the datasets and make sure the relative paths are the same for everyone we use symbolic links. In particular, we create a junction at the base of the repository called ```datastore``` that links to the respective dropbox folder or shared data folder on the cluster.

For example,  in Windows the following commmand in ```cmd``` will create the correct junction:
`mklink /J <location of this repo>\datastore\ <location of shared Dropbox folder>`

Adding the datastore folder to the ```.gitignore``` file makes sure that the datastore folder and its content is not tracked in git.


_Some Recommended reading to learn more about Git_:
- Recommended starting point is this tutorial from [software carpentry](https://swcarpentry.github.io/git-novice/)
- a more comprehensive resource is the [git book](https://git-scm.com/book/en/v2)
- for when you inevitably make mistakes, [dangitgit](https://dangitgit.com/en) has solutions for helping with common errors

## Workflow

The general workflow we use (also see [here](https://docs.github.com/en/get-started/quickstart/github-flow)) is as follows. 

* We first open an an issue for what we aim to do. This should be a well defined task than can be tackled in a timely manner. Ideally we do not have any "stale issues" that are not actively worked on.  (Instead, we keep a general To-do list in the wiki of a project). Make sure the issue has an informative and concrete title. 

* We next create a branch for this issue (this can be done directly in both Github and Gitlab once the issue is created). All work on an issue should be done on this branch. Any time you commit a change, you should include #(ISSUE NUMBER) in your commit message. That way your commit show up in the issue on Github. Commit frequently, all commits will be squashed into a single commit anyways when we merge this branch (see below)). It also avoids conflicts, as it reduces the risk of others making changes at the same time.
     * see [here](https://cbea.ms/git-commit/) for suggestions on how to write a commit message

* All discussion of intermediary results or the work on his branch in general should happen in the respective issue. This keeps the discussions of different parts of the project focused and separate.

* If you are assigned an issue, try to post an update at least once a week, even if it is just "I have not had a chance to work on this yet", so everyone is in the loop on the progress.

* While working on this branch, it is good practice to frequently pull changes, especially when multiple people are working on the same issue. This helps to avoid conflicts down the line. Whenever new commits are present on the main branch (e.g. after an unrelated Merge Request is completed), it is also a good idea to pull those into the issue branch to avoid conflicts during the merge request.

* When the work is completed, we start a pull request which usually involves a peer review. Only once this review is complete (and any concerns are addressed), the changes are merged back to the main branch. For this merge, we use [Squash and merge](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/incorporating-changes-from-a-pull-request/about-pull-request-merges#squash-and-merge-your-commits) commits to keep the number of commits on the main branch to a minimum.. 

* Delete the issue branch after it is merged and make sure the issue is closed

_Some useful GitHub shortcuts (press `?` on any Github page for a list)_

- press y to grab a [stable link](https://docs.github.com/en/repositories/working-with-files/using-files/getting-permanent-links-to-files)
- highlight a comment and press r to quote that comment in a new reply
- copy the link to a comment or a commit and it will format nicely when you paste it in a new comment
- Ctrl + k for hyperlinking
- Ctrl + e for adding code 
- Add collapsible sections like below for displaying long blocks of code or large figures
<details>
  <summary>Code</summary>

`print("This is collapsed, and is helpful for not crowding the text with code and figures")`

</details>

## Coding Practices

- While working, do a quick "sanity check" every now and then, especially for more complicated code. Does it work as intended on a very small subset of the data, or for a specific combination of parameters, where you know what you should get? missing values can also be a good indication of trouble.
- pick a [naming convention](https://curc.readthedocs.io/en/latest/programming/coding-best-practices.html) for your code, e.g., `function_name`/`Function_Name`/`functionName`/`function.name` and stick to it.
- Use informative names for both scripts, functions, and variables. Good code needs little to no annotation. If you find yourself needing to explain what a function does, rethink how you can write it more clearly. Having said that, use docstrings for any functions whose purpose may not be obvious.
- We use functions, rather than long unorganized scripts. Functions should not typically be overly long (say 200 lines at most). If a function does many things, break it up into smaller parts.
- In general, functions within a script follow a "hierarchical" order: We start with a "main function" (```main```), followed by the functions that are called from ```main```, and any helper functions. That way it is clear from the top of the file what it is the script does.
- Try not to repeat any code (and never copy and paste the same function into two scripts.). Instead, any functions that are used in several scripts will be defined once in a separate script stored under ```source/lib```.
- Every repo will contain a main script that runs all of the code by itself. In this repo, you can find it under `analysis/source/main.py`. This From there you should be able to find your way to whatever part of the code pipeline you are interested in, and can surmise the order in which the code is run.

## Prerequisities

You need to have the following installed on your machine to run this template:

- both ```git``` and ```git lfs``` (the latter is for larger files)
- Python, callable from the command line as ```python``` (If only `python3` is callable, a simple fix is to make a local copy of your `python3.exe` called `python.exe` in the same folder)
- R, callable from the command line as ```Rscript``` (the location of your R installation needs be on your PATH on windows, also see [this link](https://helpdeskgeek.com/windows-10/add-windows-path-environment-variable/))
- Matlab callable from the command line
- A Stata distribution. To make Stata callable, you need to add a plain text file called `path_to_stata.txt` under `analysis\source\lib`, which contains the the path to your Stata distribution. (e.g. on Windows the content of `path_to_stata.txt` may be `C:/Program Files/Stata17/StataMP-64`)
- A Latex distribution
- A symbolic link called ```datastore``` that points to the Dropbox folder for this repo. (e.g. in Windows `mklink /J <location of this repo>\datastore\ <location of dropbox folder>\datastore`). You don't strictly speaking need access to the dropbox folder for this repo, but it illustrates how we ususally handle shared data access. To get started, you could instead create an empty folder called ```datastore``` at the base of the repo.