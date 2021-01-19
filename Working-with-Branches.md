Here, we present an example on how to work with a feature branch, that is created from a develop branch and then merged back into it. However, similar principles can be used for hotfix and release branches.

Several steps are presented here:
1. Creating a new branch
2. Working in an existing branch
3. Final testing of a branch
4. Creating a pull request for merging back
5. Merging branches
6. Cherry-picking from a branch

## 1. Creating a new branch

1. Create a new issue in the GitHub web GUI.

2. Go to the develop branch to branch from there:

   ```git checkout develop```

3. Create new feature branch, where ```<branchname> == feature-#<issue>_<featurename>, e.g.```

   ```git branch <branchname>``` (e.g. git branch feature-#23_FixingRegistration)

4. Checkout this new feature branch

   ```git checkout <branchname>```

   (Note that 3 & 4 can be combined by ```git checkout -b <branchname>```)

5. Push this branch to the remote repository (best is to keep the local and remote branch name the same)

   ```git push origin <branchnameRemote>```

6. Set the local branch to track your remote branch - that way you can more easily pull and commit ```git branch -u origin/<branchnameRemote>```

7. Verify that your local branch(es) is/are tracking the remote ones:

   ```git branch -vv```

   You can see that the branch has [```origin/<branchname>```] behind their ```<branchname>```

## 2. Working in an existing branch

1. Either create a new branch as described in the step 1, or choose an existing branch in the remote Git repository. List branches with:

   ```git branch -a```

2. Checkout a remote branch 
   
   ```git checkout <branchname>```

   If you created the branch, the tracking to remote was already set and local version already exists, it only switches to it. If you’re switching to a new remote branch, then this command will automatically create a local branch version and set the tracking.

3. Do your work

4. Before staging or committing your work, pull first to avoid conflicts

   ```git checkout <branchname>```

   ```git pull```

5. Stage your work

   ```git add``` (alternatively you can use ```git add -u``` which stages all untracked changes, but check first using git status that you’re not staging stuff you don’t want to stage)

6. Commit your work

   You can add a commit title and detailed message using `-m 'title' -m 'message'`. The command should have the following structure:

   ```git commit -S -m ‘#<issue> <brief & concise commit message>’``` (note that you want to sign your work by the option ```-S```)

   Also note that there needs to be a space ‘ ‘ between the issue and the commit message, for GitHub to link this commit to an issue.


7. Push your work to keep the remote and local repositories in sync, so others can see what you are working on.

   ```git push``` should be enough when the tracking has been previously set, otherwise use:

   ```git push origin <branchname>```

## 3. Final testing of a branch

1. If you’re ready to test your work, first check again that you’re tracking all (relevant) remote branches (see steps 1.6-1.7)

2. Merge your work locally to **develop** (Don’t push yet! Otherwise you cannot ask someone to review your changes)

   `git checkout develop`

   `git pull`

   `git merge --no-ff <branchname>`

3. Test your work by running the TestDataSet (testing with 1 full pipeline run should be fine, more extensive testing will be done in the release branch)

4. Reset your local develop branch from origin thus reverting the merge from step 2, then you can issue a pull request for your feature branch

   `git fetch --all`

   `git reset --hard origin/develop`

   Note that you might need to be in the root folder of the repository for this (avoiding path errors).

## 4. Creating a pull request for merging back

1. Go to GitHub. Create a pull request to merge your new completed feature branch into develop.

2. Click on the create pull request.

3. Link the issue created at step 1 - this is done by writing the following to the comment field:

   `closes #<issue>`

   And push create pull request again.

4. Assign one of the moderators (Henk or Jan) to review it in the menu on the right.

5. Wait till the moderators approve and merge the branches.

## 5. Merging branches

Once you approve and test the branch after a pull request, you can merge the branches
Let’s say we have a `<featurebranch>` that we want to merge into **develop**.

1. Update both branches locally (`git fetch --all`; `git checkout <branches>`; `git pull`)

2. `git checkout <featurebranch>`

3. When automatically wanting to close a PR, make sure that it is linked to this branch in the website GUI.

4. Decide whether you do a rebase & merge, or squash & merge:

   * For **feature** branches into **develop**, choose rebase and merge. If there are commits within the feature branch that do not follow the xASL notation (`#<issue> commit message`), you have to choose squash-merge.
   * For **hotfix** and release branches merged to **main**, choose squash and merge. See details [here](https://github.com/ExploreASL/ExploreASL/wiki/Drafting-a-new-Release).
   * All edits in **hotfixes** and **releases** need to be merged also into **develop** (preferably not squashed). See details [here](https://github.com/ExploreASL/ExploreASL/wiki/Drafting-a-new-Release).

5. For rebase, first in the <featurebranch> do a rebase (if a rebase is not possible, we need to fix by cherry-picking):

   `git rebase -S develop <featurebranch>`

   Then push this to the remote (this helps the detection of merging by github in case of a rebase):

   `git push origin <featurebranch>` (you may need to use `-f`)

6. Then merge the `<featurebranch>` into develop. Use: 

   `git checkout develop`

   `git merge -S --no-ff <featurebranch> -m 'Closes #<issue>'`

7. In case of any conflicts:

   Use the following command to get a list of merged (changes to be committed) and unmerged files:

   `git status`

   There are several types of conflicts:
   1. _both modified_ : Both branches modified the code - open the file and look for the markers and resolve edits - as described below. Then add the file.
   2. _both deleted_ : Both branches deleted the file, you can use `git rm file` to confirm this.
   3. _both added_ : Both branches added the file and there's a potential conflict. Use `git checkout --ours /path/to/file` to keep the version from the current branch and `git checkout --theirs /path/to/file` to take the file from the merged branch. Then you still need to do `git add /path/to/file` to confirm this.
   4. _added by us_ : Only the current version has the file. Use `git add file` to keep the file from the current version or `git rm file` to remove it as in the merged version.
   5. _added by them_ : Only the merged version has the file. Use `git add file` to keep the file from the merged version or `git rm file` to avoid adding the file.
   
   To resolve which files to keep. In case of conflicts within the files (both modified), you need to open the file in an editor. The old and new versions are lines enclosed by the following conflict markers
   _<<<<<<< HEAD_
   _code in the develop branch_
   _=======_
   _code in the feature branch_
   _>>>>>>> feature

   Proceed to choose the correct version and delete the incorrect version and all the conflict markers and resolve the conflicts for the files:

   `git add filename`

   In the case you want to select all HEAD/non-head for a single function, you can run `git checkout --ours /path/to/file` or `git checkout --theirs /path/to/file`. In a rebase "ours" and "theirs" is a bit confusing: ours is the temporary branch created during the rebase & contains all shown as HEAD, theirs is the alternative.

   Finally, once done with all the conflicts, then either
   1. You're fixing conflicts during merging, then commit and push the changes.

   `git commit -S -m '#112 Resolved merge conflict by incorporating both suggestions.'`

   2. Or you are fixing conflicts during rebasing, then simply fix and add the conflicting files and continue the rebase

   `git rebase --continue`

8. Update the remote: `git push origin <developbranch>`

9. In the GUI (remote), delete the merged feature branch

10. Locally, also delete the merged feature branch: `git branch -D <featurebranch>`

## 6. Cherry-picking from a branch
Cherry-picking can be used to move single or multiple commits from across branches, without merging the full history. The necessity for this can be tested by being unable to do a rebase. The steps of cherry-picking are the same as what is explained [here](https://github.com/ExploreASL/ExploreASL/wiki/Cherry-picking-for-restoring-branch-bases) to fix a wrongly-based branch.
