### To fix a corrupted/wrongly based branch by cherry-picking

Note that if the branch to be fixed is associated with a PR, the PR needs to be closed and recreated after these steps.

1. Make sure to fetch & pull all for both base branch (e.g. **develop**) & branch you want to fix.

2. Checkout the branch: `git checkout <branchname>`

3. Rebase the branch from base branch: `git rebase -S <basebranch> <branchname>`

   This step is not required, but can make any merging later easier. If there are too many conflicts, this step can be omitted.

4. Rename the branch into temporary branch: 

   `git checkout <branchname>;`

   `git branch -m TempBranch`

5. Note the commit-IDs you want to pick/keep (in the GUI or by `git log --pretty=format:"%h - %an, %ar : %s"`)

6. Delete the branch remotely (you may need to close a PR).

7. Checkout <basebranch> & create new branch with desired name (can be the same as the old branchname):

   `git checkout <basebranch>;` 

   `git branch <branchname>; `

   `git checkout <branchname>;`

8. Pick/choose the commits that you want to keep in the new branch: 

   `git cherry-pick -S <commitID>`

   `<commitID>` can also be a range:

   `git cherry-pick -S <commitID>^..<commitID>`

   Then the commits that are included are those from (and including) the first `<commitID>`, until (and including) the second `<commitID>`. You can find these commitIDs by the log:

   `git log --pretty=format:"%h - %an, %ar : %s"` (remember the VIM exit command `<ESC> :wq`)

9. Do any edits you want.

10. Push this to the remote: `git push origin <branchname>`

11. Delete the temporary branch: `git branch -D TempBranch`

12. Recreate or reopen the PR that was closed in .6. (if desired/applicable).
