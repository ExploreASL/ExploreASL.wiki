## 📗 To fix a corrupted/wrongly based branch by cherry-picking

Note that if the branch to be fixed is associated with a PR, the PR needs to be closed and recreated after these steps.

1. Make sure to fetch & pull all for both base branch (e.g. **develop**) & branch you want to fix.

2. Checkout the branch: `git checkout <branchname>`

3. Rebase the branch from base branch: `git rebase -S <basebranch> <branchname>`

   This step is not required but can move all commits that need cherry-picking as the most recent commits.

4. Rename the branch into a temporary branch: 

   `git checkout <branchname>;`

   `git branch -m TempBranch`

5. Note the commit-IDs you want to pick/keep (in the GUI or by `git log --pretty=format:"%h - %an, %ar : %s"`)

6. Delete the branch remotely (you may need to close a PR).

7. Checkout <basebranch> & create a new branch with the desired name (can be the same as the old branchname):

   `git checkout <basebranch>;` 

   `git branch <branchname>; `

   `git checkout <branchname>;`

8. Pick/choose the commits that you want to keep in the new branch: 

   `git cherry-pick -S <commitID>`

   `<commitID>` can also be a range:

   `git cherry-pick -S <commitID>^..<commitID>`

   You can force the change of the commit message by using the option `-e`

   `git cherry-pick -e -S <commitID>` 

   Then the commits that are included are those from (and including) the first `<commitID>`, until (and including) the second `<commitID>`. You can find these commitIDs by the log:

   `git log --pretty=format:"%h - %an, %ar : %s"` (remember the VIM exit command `<ESC> :wq`)
* You can also keep this log open while doing the cherry-picking in another terminal screen.

* If you need to fix any conflicts or use the -e option to change the commit message, it will open an editor with the commit message on the first line. Be careful - lines starting with # are considered as comments and are ignored. So you need to add a character, whitespace, or a word in front, e.g.:
  * original commit: `#20 Switched order quantification & masking`
  * cherry-picked/conflict-fixed commit: ` #20 Switched order quantification & masking`
  * Note the there's a blank space at the start of the commit message, because otherwise the entire message might be treated as a comment only. See if this works
  * or alternatively do this (but only if the method above doesn't work): `Cherry-picked #20 Switched order quantification & masking`

* In the VIM conflict fixing window: use i to insert text, :wq to exit and save, or google VIM cheatsheet)

9. Do any edits you want. See [HERE](https://github.com/ExploreASL/ExploreASL/wiki/Working-with-Branches#5-merging-branches) for tips for resolving conflicts. 

10. Push this to the remote: `git push origin <branchname>`

11. Delete the temporary branch: `git branch -D TempBranch`

12. Recreate or reopen the PR that was closed in .6. (if desired/applicable).

For advanced examples check out the next [page](https://github.com/ExploreASL/ExploreASL/wiki/Advanced-Cherry-Pick-and-Squash-Merge-Examples).
