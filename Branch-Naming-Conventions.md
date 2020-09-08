Here, we describe details and naming conventions to the workflow that was briefly described in the previous section.

## origin/master

This branch only contains merge commits that get tagged as stable releases, which follow the semantic versioning, e.g. v**2.5.8** 

* The last number (8 here) counts major bug fixes from the release v2.5.0. Releases v2.5.X are all compatible and have the same functionality, save for the fixed bugs. It only marks releases of hotfixes merged from origin/hotfix-#<issue><name>.
* The second number (5 here) counts minor releases and indicates added features that are backwards compatible for all versions v2.X.X (merged from origin/release-<index>, using squash-merge).
* The first number (2 here) counts major releases and indicates that the version contains added features that are not backwards compatible with the previous version (1.X.X) (merged from origin/release-<index> using squash merge).

Note that the commits in both hotfix and release branches always need to be merged into origin/develop.