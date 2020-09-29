## Summary of Git workflow
The ExploreASL Git workflow is inspired by the excellent resources at the bottom of this page. In summary, the **main** branch contains only stable tagged releases, and important bugs are fixed directly with hotfixes, and we will release a new version after each fix. The main development happens in the **develop** branch. The code within the **develop** branch is always in a work in progress state and not extensively tested, but contains the latest features. For each new significant feature/bug/development, we create an issue and branch **develop** to a feature branch with the name of this issue. Once a feature is finished and minimally tested, it is merged with a **develop** branch. Upon completing several features in the **develop** branch, a **release** branch is created. This serves to close new development, do extensive testing and bug fixing. Afterwards, the release branch is merged to **main** to create a new **release**. All bug fixes in the **release** branch are of course merged also back to the **develop** branch, that serves for continuous development of new features also during the release testing. An overview of branches is listed below.

## Permanent branches
* **main** contains tested tagged releases (i.e. ExploreASL versions), as squashed merge commits (from **hotfix** or **release**). The commit title is v\<releasenumber\>
* **develop** contains the complete history of newly developed features/bugs/etc, as series of "chains/series" of commits from individual branches. Commit titles start with _#\<issuenumber\>_.

## Temporary branches
* **feature-#\<issuenumber\>** or **bug-#\<issuenumber\>** or **documentation-#\<issuenumber\>** are branched from **develop** for a single issue and contain a series of commits that address the issue at hand. Commit titles start with _#\<issuenumber\>_.
* **release-#\<releasenumber\>** is branched from **develop** and contains additional commits that fix issues/bugs that appeared while testing the release. After testing, this branch is squashed merged into **main** and rebased merged into **develop**. The commits titles start with _release-#\<releasenumber\>_.
* **hotfix-#\<releasenumber\>** is branched from **main** and contains a series of commits that fix a single issue/bug that urgently needs to be addressed into a new ExploreASL version. After testing, this branch is squashed merged back into **main**, and cherry-picked into **develop** (since **main** & **develop** have dissimilar history/base). The commit titles start with _hotfix-#\<releasenumber\>_.

## Branches that commit directly to develop
Several minor improvements can be directly committed to the develop branch, without branching off or reviewing them
by others:

* CustomScripts (e.g. #8)
* Internal documentation, such as headers or comments (e.g. #7)

## Additional resources
* [GitHub workflow](https://www.toptal.com/git/git-workflows-for-pros-a-good-git-guide)
* [GitHub best practices](https://www.datree.io/resources/github-best-practices)