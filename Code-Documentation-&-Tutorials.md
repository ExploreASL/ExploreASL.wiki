# ℹ️ Code Documentation & Tutorials

If you want to update the ExploreASL [documentation](https://exploreasl.github.io/Documentation/) you should have access to the documentation [repository](https://github.com/ExploreASL/Documentation). You'll need to have both Matlab and Python installed on your local machine.

Get the up-to-date ExploreASL [release](https://github.com/ExploreASL/ExploreASL/releases) or alternatively the ExploreASL version of the documentation you want to update. Clone the ExploreASL documentation repository into the same directory where your ExploreASL installation is. Make sure to have not only the master but also the up-to-date gh-pages branch in your local repository. Create a virtual environment for your local python installation and install both [mkdocs](https://www.mkdocs.org/) and [mike](https://github.com/jimporter/mike). Install `mkdocs-material`. Make sure to follow the mike tutorial, especially this part:

```
git config user.name ci-bot
git config user.email ci-bot@example.com
```

You can modify tutorials within this [directory](https://github.com/ExploreASL/Documentation/tree/master/templates). After everything is done, you just need to run `xASL_adm_DocInitialize` once. It copies the tutorials and also searches for all code comments in Matlab file headers.

Make sure that your local `gh-pages` branch is up-to-date and that you don't overwrite previous versions of the **ExploreASL** documentation. Reverting the following step is not possible. Update `gh-pages` using `mike deploy --push --update-aliases 1.x.x latest`. Update `default` using `mike set-default --push latest`. **No** need to run `mkdocs build` or other commands. Testing can be done using `mike serve`.

### How does mike work?

You basically have a folder in the `gh-pages` branch for every version of the documentation. Running `mike deploy --push --update-aliases 1.x.x latest` does almost everything for you. You'll probably not need any other mike commands at all. The part of `1.x.x` and `latest` just updates the folders `1.x.x` and `latest` in the `gh-pages` branch. Right now `latest` should be the default version, so you don't need to run `mike set-default --push latest`. If you only want to do a pre-release of the documentation for `1.x.x+1` e.g., you can ommit `latest` and just run `mike deploy --push --update-aliases 1.x.x`.
