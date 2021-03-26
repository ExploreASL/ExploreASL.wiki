### Sign existing commits:

Check out the corresponding branch. Be aware that filter-branch is a powerful tool, which can mess up a lot of things.

   `git checkout <branchname>;`

To sign off all commits since a specific one, type in the line below. Insert the corresponding commitID for `<commitID>`.

   `git filter-branch -f --commit-filter 'git commit-tree -S "$@";' <commitID>^..HEAD;`

   `git push -f origin <branchname>;`

### To reset a branch to a previous commit:

   `git reset --hard <commitHash>`

### To also set this on the remote:

   `git push -f origin <branchname>`

### Alternative option

To sign off the last `n` commits, you can try this option instead:

```
git rebase -S -i HEAD~n
```
