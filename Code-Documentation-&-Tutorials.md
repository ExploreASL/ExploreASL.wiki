# ℹ️ Code Documentation & Tutorials

## Installing necessary software

If you want to update the ExploreASL [documentation](https://exploreasl.github.io/Documentation/) you should have access to the documentation [repository](https://github.com/ExploreASL/Documentation). You'll need to have both Matlab and Python installed on your local machine. Create a virtual environment for your local python installation and install both [mkdocs](https://www.mkdocs.org/) and [mike](https://github.com/jimporter/mike). Install `mkdocs-material`. Make sure both user-name and email are set globally for git:

```
git config --global user.name jan-petr
git config --global user.email j.petr@hzdr.de
```

## Structure of the Documentation repository

The [Documentation repository](https://github.com/ExploreASL/Documentation) of ExploreASL contains two branches **master** and **gh-pages**. The **master** branch contains the source MD-files used to deploy the Documentation and the **gh-pages** contains the actual web pages displayed on the web. Both branches are under version control. The difference is that the **master** branch contains the latest version of the Documentation and to access older versions, you need to go back in history - all release versions corresponding to ExploreASL of the same version number are tagged. There are three directories: **docs** contains the complete Documentation in MD-format (automatically generated with our Matlab script). **site** contains deployed version of Documentation in HTML (automatically generated using **mike**), and **source** contains MD-files that you can manually edit. **gh-pages** branch, while versioned controlled, the most up-to-date version contains Documentations for all ExploreASL version so that users could access any selected Documentation version through web. Each version has its own separate directory (e.g. 1.3.0 or 1.9.0 or latest) and it is up to the developer to make sure that a correct version is deployed to the correct folder.

## How to update the Documentation
Get the latest ExploreASL [release](https://github.com/ExploreASL/ExploreASL/releases) that you are going to update and clone it to ROOT/ExploreASL. Clone the ExploreASL documentation repository into ROOT/Documentation. Make sure that both branches of the **Documentation** (**master** and **gh-pages** branches) are up-to-date in your local repository.

You can modify tutorials within this [directory](https://github.com/ExploreASL/Documentation/tree/master/source). After everything is done, you just need to run `xASL_adm_DocInitialize.m` once from the ExploreASL package. It copies the tutorials from **source** to **docs** and it also searches for all code comments in Matlab file headers in the ROOT/ExploreASL and copies them to ROOT/Documentation/docs.

Update `gh-pages` branch using 
```
mike deploy --push --update-aliases 1.x.x latest
```
This command takes the Documentation in **docs**, deploys it to **sites** and it also copies them to the folder **1.x.x** and **latest** of the gh-pages branches and pushes them. Note that it overwrites the previous documentation for the version 1.x.x and also the latest documentation. Also note that **latest** is simply a special directory, so run this command only if you are updating the latest version. If you are updating older version of the Documentation, you just add the version and don't add the **latest**
```
mike deploy --push --update-aliases 1.x.x
```

The **gh-pages** are updated and pushed and the Documentation is readily available. You can then push all the changes in **source**, **docs**, and **site** to the master branch, and tag the version as a release if appropriate. Note that you can also checkout an older version in the master branch. Run mike deploy to update gh-pages of that particular version - in that case, you don't push the master branch edits.

You can set the default by the following command (though it shouldn't be necessary):
`mike set-default --push latest`. 

**No** need to run `mkdocs build` or other commands. Testing can be done using `mike serve`.

