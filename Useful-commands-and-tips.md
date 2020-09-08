* GitHub uses the VIM editor by default, for editing and exiting you press <ESC>, for exiting and saving you then type :wq.
* Good practice: write the verb in present tense, e.g. fix instead of fixes or fixed in the comments and commit descriptions.
* You can add both a short commit title and a long commit description, of the steps you did. This allows you to create a list in the commit description, avoiding e.g. many separate commits for several unrelated changes in a single function. When creating a PR, this will automatically copy this commit description into the PR description. The commit title and description are added by adding a message (-m ‘’) twice. Though you may need double quotes “”. E.g.:
git commit -S -m 'Fixes #116' -m "* Edit header of saved .tsv-file\n* Cosmetic changes\nUnzip before SPM\n* Clear variables before loading .mat\n* Replace spaces in headers with underscores (which happened automatically apparently upon saving)\n* Remove SPM cellstring warning"
* git fetch -p prune deleted branches from the repo
* git branch -a show all branches from the local repo
* git fetch --all fetch all branches from remote repo
* git checkout <branchname> for a branch that exists on the origin. It is downloaded locally and it automatically tracks the remote repo branch
* git log gives a complete log of the staged local commits
* git status gives a status of local unstaged & staged changes
* git clean -fx removes unstaged and ignored files, that are not in the remote
* We can consider using git log with ‘pretty-format’ for creating a release log
* We use tabs as indentation, each tab having 4 spaces. GitHub’s website by default displays a tab as 8 spaces. This is fixed for our repository by adding the file .editorconfig to the root folder, with the following contents:
Root = true

* [*]

   indent_style = tab

   indent_size = 4
