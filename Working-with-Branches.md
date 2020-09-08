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

   ```git commit -S -m ‘#<issue> <brief & concise commit message>’``` (note that you want to sign your work by the option ```-S```)

   Also note that there needs to be a space ‘ ‘ between the issue and the commit message, for GitHub to link this commit to an issue.

7. Push your work to keep the remote and local repositories in sync, so others can see what you are working on.

   ```git push``` should be enough when the tracking has been previously set, otherwise use:

   ```git push origin <branchname>```

## 3. Final testing of a branch






