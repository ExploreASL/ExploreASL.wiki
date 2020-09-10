Here, we describe the Git workflow we will use for ExploreASL and also give a simple guide for ExploreASL contributors on how to do all the different steps. We follow a similar model as is given here. In summary, the **master** branch contains only stable tagged releases, and important bugs are fixed directly with hotfixes, and we will release a new version after each fix. The main development happens in the **develop** branch. The code there should function and contain all the latest finished features, but it wasn’t extensively tested. Apart from minor things, all newly developed features are done by branching the **develop** to a feature branch. Once a feature is finished and minimally tested, it is merged with a **develop** branch. Upon completing several features in the **develop** branch, a **release** branch is created. This serves to close new development, do extensive testing and bug fixing. Afterwards, the release branch is merged to **master** to create a new **release**. All bug fixes in the **release** branch are of course merged also back to the **develop** branch, that serves for continuous development of new features also during the release testing. 

Additional resources:
* [GitHub best practices](https://www.datree.io/resources/github-best-practices)
* [Git Workflow for Pros](https://www.toptal.com/git/git-workflows-for-pros-a-good-git-guide)


