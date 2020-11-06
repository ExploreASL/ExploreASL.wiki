Here, we describe details and naming conventions to the workflow that was briefly described in the previous section.

#### Reminder November 2020: GitHub will change the default name of the *master* branch to *main* starting next year. We started modifying the wiki accordingly, but right now you still have to use *master*.

## origin/main

This branch only contains merge commits that get tagged as stable releases, which follow the semantic versioning, e.g. v**2.5.8** 

* The last number (8 here) counts major bug fixes from the release v**2.5.0**. Releases v**2.5.X** are all compatible and have the same functionality, save for the fixed bugs. It only marks releases of hotfixes merged from ```origin/hotfix-#<issue><name>```.
* The second number (5 here) counts minor releases and indicates added features that are backwards compatible for all versions v**2.X.X** (merged from origin/release-<index>, using squash-merge).
* The first number (2 here) counts major releases and indicates that the version contains added features that are not backwards compatible with the previous version (**1.X.X**) (merged from origin/release-<index> using squash merge).

Note that the commits in both hotfix and release branches always need to be merged into origin/develop.

## origin/develop

This branch is used for continuous development and integration. Contains the latest work, it should work without major bugs, but does not have to be stable or extensively tested.

Receives merges/pull requests from ```feature-#<issue><name>``` & origin/main (should not be a squash-merge, to keep the feature commit history intact).

## origin/release

This branch is used for testing releases when they are through development, allowing to continue developing while a release is being fully tested in all possible deployment ways/environments/data.

It is branched from origin/develop and receives merges/pull requests from origin/main. 

The release branch is only used for bugfixing and never for new features. The commits to the release branch can be continuously merged also back to the development branch. The release branch should not be further branched.

## origin/hotfix-#<issue><name>

This branch contains something that needs quick fixing inside the main, eventually causing the release version to increase in the minorest version indicator. Needs to be fully tested, same as the release branch. Should not be further branched.

## origin/feature-#<issue>_<name>

This branch contains a new feature that can be slowly developed, eventually causing the release to increase in the second or major version indicator. Needs to be tested with a single pipeline run. Once finished, it is merged to the develop branch, where it waits for the next release.





