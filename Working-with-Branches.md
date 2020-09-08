Here, we present an example on how to work with a feature branch, that is created from a develop branch and then merged back into it. However, similar principles can be used for hotfix and release branches.

Several steps are presented here:
1. Creating a new branch
2. Working in an existing branch
3. Final testing of a branch
4. Creating a pull request for merging back
5. Merging branches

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


