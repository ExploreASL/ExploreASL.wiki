### Advanced Cherry-Pick and Squash Merge Examples

## Example 1: Cherry-Picking from master

Let's assume you mistakenly committed directly to the master branch. You haven't defined a GitHub issue and there is no separate feature branch for your issue, yet.

1. Create a new issue within the GitHub web interface. You get an issue number, for example #123.
2. Go to you local ExploreASL repository.
3. Go to the develop branch using ```git checkout develop```
4. Create a new feature branch for your issue using ```git branch feature-#123_MyIssue```
5. You should now see your local feature branch if you type in ```git branch```
6. 