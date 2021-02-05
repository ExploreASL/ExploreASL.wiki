## How to resolve merge conflicts

### In case of any conflicts during the merging of feature branches, follow the guideline below:

   Use the following command to get a list of merged (changes to be committed) and unmerged files:

   `git status`

   **There are several types of conflicts:**

   1. _both modified_ : Both branches modified the code - open the file and look for the markers and resolve edits - as described below. Then add the file.
   2. _both deleted_ : Both branches deleted the file, you can use `git rm file` to confirm this.
   3. _both added_ : Both branches added the file and there's a potential conflict. Use `git checkout --ours /path/to/file` to keep the version from the current branch and `git checkout --theirs /path/to/file` to take the file from the merged branch. Then you still need to do `git add /path/to/file` to confirm this.
   4. _added by us_ : Only the current version has the file. Use `git add file` to keep the file from the current version or `git rm file` to remove it as in the merged version.
   5. _added by them_ : Only the merged version has the file. Use `git add file` to keep the file from the merged version or `git rm file` to avoid adding the file.
   
   **To resolve which files to keep:** 

In case of conflicts within the files (both modified), you need to open the file in an editor. The old and new versions are lines enclosed by the following conflict markers:

```
_<<<<<<< HEAD_
_code in the develop branch_
_=======_
_code in the feature branch_
_>>>>>>> feature
```

   Proceed to choose the correct version and delete the incorrect version and all the conflict markers and resolve the conflicts for the files:

   `git add filename`

   In the case you want to select all HEAD/non-head for a single function, you can run `git checkout --ours /path/to/file` or `git checkout --theirs /path/to/file`. In a rebase "ours" and "theirs" is a bit confusing: ours is the temporary branch created during the rebase & contains all shown as HEAD, theirs is the alternative.

   **Finally, once done with all the conflicts, then either:**

   1. You're fixing conflicts during merging, then commit and push the changes.

       `git commit -S -m '#112 Resolved merge conflict by incorporating both suggestions.'`

   2. Or you are fixing conflicts during rebasing, then simply fix and add the conflicting files and continue the rebase

       `git rebase --continue`