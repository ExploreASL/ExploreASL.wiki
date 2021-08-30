1. Checkout the development branch into a release branch:

   `git checkout develop`

   `git branch <releasebranch>` (e.g. **release-1.2.0**)

   `git checkout <releasebranch>`

   `git push origin <releasebranch>`

   `git branch -u origin/<releasebranch>`

2. Test this new release for MacOS, Linux, Windows, and test compilation/deployed.

3. Fix any issues.

4. Rename version number file:

   `git mv VERSION_1.2.0 VERSION_1.3.0`

5. Edit **CHANGES.md** and **README.md** if relevant.

6. Merge into main (preferably with CLI, alternatively with GUI ([squash-commits-into-one](https://www.internalpointers.com/post/squash-commits-into-one-git)), but this may lack signing). 

   We do this by a merge, which needs a separate commit.

   `git checkout main`

   `git merge -S <releasebranch>`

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

   `git checkout <releasebranch>`

   `git rebase -S develop`

   `git checkout develop`

   `git merge -S <releasebranch> -m 'Merge release-#1.2.1 to develop'`

   `git push origin <develop>`

Delete the <releasebranch> both in the GUI and locally: `git branch -D <releasebranch>`

9. In case you cannot do a rebase, you have to do cherry-picking, which is explained [here](https://github.com/ExploreASL/ExploreASL/wiki/Cherry-picking-for-restoring-branch-bases)





