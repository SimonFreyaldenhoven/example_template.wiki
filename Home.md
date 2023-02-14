## Welcome to the example_template wiki! 

This is a simple repository designed to get familiar with Git and the coding principles we use. Much of this document is based on the [gslab manual](https://github.com/gslab-econ/lab-manual/wiki/Introduction). The same authors have a a great background reading: [Code and Data for the Social Sciences: A Practitioner's Guide](https://web.stanford.edu/~gentzkow/research/CodeAndData.pdf) that I recommend to read before continuing.

## Git

We use git as for version control in our projects. Depending on the nature of the project we will use either Github or Gitlab to host the project. The differences between the two are minor. On either platform, we mainly use issues to manage tasks and streamline communication around our projects. Think of these as our "project management" tool.
**Make sure you never commit large files (e.g. datasets).** For any large file we use dropbox. To link the shared dropbox folder and make sure the relative paths are the same for everyone we use symbolic links, We create a shortcut at the base of the repository called ```datastore``` that links to the respective dropbox folder.

For example,  in Windows:
mklink /J <location of this repo>\datastore\ <location of shared Dropbox folder>

The ```.gitignore``` file makes sure that the datastore fodler and its content is not tracked in git.

### Git Resources

Some Recommended reading to learn more about Git:
- Recommended starting point is this tutorial from [software carpentry](https://swcarpentry.github.io/git-novice/)
- a more comprehensive resource is the [git book](https://git-scm.com/book/en/v2)
- for when you inevitably make mistakes, [dangitgit](https://dangitgit.com/en) has solutions for helping with common errors

### Workflow

The general workflow is as follows. 

* We first open an an issue for what we aim to do. This should be a well defined task than can be tackled in a timely manner. Ideally we do not have any "stale issues" that are not actively worked on.  (Instead, we keep a general To-do list in the wiki of a project). Make sure the issue has an informative and concrete title. 

* We next create a branch for this issue (this can be done directly in both github and gitlab once the issue is created). All work on an issue should be done on this branch. Any time you commit a change, you should include #(ISSUE NUMER) in your commit message. That way your committ show up in the issue on Github.

* While working on this branch, it is good practice to frequently pull changes from the main branch, This helps to avoid conflicts down the line. All discussion of intermediary results or the work on his branch in general should happen in the respective issue. This keeps the discussions of different parts of the project focused and separate.

* When the work is completed, we start a pull request which usually involves a peer review. Only once this review is complete (and any concerns are addressed), the changes are merged back to the main branch. For this merge, we use [Squash and merge](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/incorporating-changes-from-a-pull-request/about-pull-request-merges#squash-and-merge-your-commits) commits to keep the number of commits on the main branch to a minimum.. 

* Delete the issue branch after it is merged and make sure the issue is closed

### Some useful GitHub shortcuts (press ? on any github page for a list)

- press y to grab a [stable link](https://docs.github.com/en/repositories/working-with-files/using-files/getting-permanent-links-to-files)
- hightlight a comment and press r to quote that comment in a new reply
- copy the link to a comment or a commit and it will format nicely when you paste it in a new comment
- Ctrl + k for hyperlinking
- Ctrl + e for adding code 
- Add collapsible sections like below for displaying long blocks of code or large figures
<details>
  <summary>Code</summary>

`print("This is collapsed, and is helpful for not crowding the text with code and figures")`

</details>
    
### Things to add:

- how to make symbolic links


## Research Practices

- always know the level of the data you are working with (is it unique at the date level? The person-date level? Something else?)
- check for missing values or duplicate unique ids before joining
- pick a [naming convention](https://curc.readthedocs.io/en/latest/programming/coding-best-practices.html) for your code, e.g., `function_name`/`Function_Name`/`functionName`/`function.name`
    * more important than using a particular convention is that you *have* a convention and you **stick** to it

## Prerequisities

- both ```git``` and ```git lfs``` (the latter is for larger files)
- Dropbox
- Python, callable from the command line as ```python3```
- R, callable from the command line as ```Rscript```
- (Stata, Matlab tba)
- A Latex distribution (draft tba.)
- A symbolic link called ```datastore``` that points to the Dropbox folder for this repo (Link to be added)