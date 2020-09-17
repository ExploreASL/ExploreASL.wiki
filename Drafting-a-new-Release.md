1. Checkout the development branch into a release branch:

   `git checkout develop`

   `git branch <releasebranch>` (e.g. **release-1.2.0**)

   `git push origin <releasebranch>`

2. Test this new release for MacOS, Linux, Windows, and test compilation/deployed.

3. Fix any issues.

4. Rename version number file:

   `git mv VERSION_1.2.0 VERSION_1.3.0`

5. Edit **CHANGES.md** and **README.md** if relevant.

6. Squash merge into master (preferably with CLI, alternatively with GUI ([squash-commits-into-one](https://www.internalpointers.com/post/squash-commits-into-one-git)), but this may lack signing). 

   We do this by a merge squash, which needs a separate commit.

   `git checkout master`

   `git merge -S --squash <releasebranch>`

   `git commit -S -m ‘v<versionnumber>’`

   `git push`

7. Create the release in GitHub @[Releases](https://github.com/ExploreASL/ExploreASL/releases)

   By clicking releases-> Draft a new release.

   Tag version should be e.g. v**1.3.0**

   Release title should be e.g. ExploreASL v**1.3.0**

   Then under the description, we copy paste the part of this release from **CHANGES.md**

   Publish release, and this release will be automatically cloned to Zenodo: [Zenodo](https://zenodo.org/account/settings/github/repository/ExploreASL/ExploreASL)

8. Rebase & merge any changes to the **release** into the **develop** branch.
If this can be merged automatically, you do:

   `git rebase -S <releasebranch>`

   `git checkout develop`

   `git merge -S --no-ff <releasebranch> -m 'Merge release-#1.2.1 to develop'`

   `git push origin <develop>`

9. In case of conflicts between the **release** and **develop**, you cannot do rebase and you have to solve conflicts before the final push:

   `git checkout develop`

   `git merge -S --no-ff <releasebranch> -m 'Merge release-#1.2.1 to develop'`

   Use the following command to get a list of merged (changes to be committed) and unmerged files:

   `git status`

   There are two types of conflicts. Either files were created/deleted by certain branches only. Use the commands

   `git rm filename`
   `git add filename`
   
   To resolve which files to keep. In case of conflicts within the files (both modified), you need to open the file in an editor. The old and new versions are lines enclosed by the following conflict markers
   _<<<<<<< HEAD_
   _code in the develop branch_
   _=======_
   _code in the release branch_
   _>>>>>>> release 1.2.2_

   Proceed to choose the correct version and delete the incorrect version and all the conflict markers and resolve the conflicts for the files:

   `git add filename`

   Finally, once done with all the conflicts, commit and push the changes.

   `git commit -S -m '#112 Resolved merge conflict by incorporating both suggestions.'`

   `git push origin <develop>`



