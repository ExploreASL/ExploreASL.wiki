### Sign existing commits:

   `git checkout <branchname>;`

   `git filter-branch -f --commit-filter 'git commit-tree -S "$@";' <commitID>^..HEAD;`

   `git push -f origin <branchname>;`

### To reset a branch to a previous commit:

   `git reset --hard <commitHash>`

### To also set this on the remote:

   `git push -f origin <branchname>`
