## 📘 Advanced Cherry-Pick and Squash Merge Examples

#### Example 1: Cherry-Picking from develop

Let's assume you mistakenly committed directly to the develop branch. You haven't defined a GitHub issue and there is no separate feature branch for your issue, yet.

1. Create a new issue within the GitHub web interface. You get an issue number, for example #123.
2. Go to you local ExploreASL repository.
3. Go to the develop branch using ```git checkout develop```
4. Create a new feature branch for your issue using ```git branch feature-#123_MyIssue```
5. You should now see your local feature branch if you type in ```git branch```
6. Go to your feature branch using ```git checkout feature-#123_MyIssue```
7. Push your feature branch to the remote repository by typing in ```git push origin feature-#123_MyIssue```
8. You can also link git using ```git branch -u origin/feature-#123_MyIssue```
9. You can check if everything worked correctly so far using ```git branch -vv```
10. Now we do the cherry-picking. Search for you commit on GitHub and copy the commit ID. 
11. Then type in ```git cherry-pick -S insert_the_really_long_commit_id```. 
12. If you want to change the commit message as well, then type in ```git cherry-pick -S insert_the_really_long_commit_id```
12. You're in the edit mode of a program called vim. To insert press ```i```.
13. Go to the start of the file and type in ``` #123 New commit message```. It is important to start the line with a blank space, or the commit message will be treated as a comment.
14. Close vim using ```CTRL```+```C``` and type in ```:wq```
15. There should be a list with you as the author showing all the files you changed.
16. Now push to the remote repository using ```git push```
17. Go back to develop ```git checkout develop```
17. Check that everything's up to date ```git fetch --all```
18. Reset the master branch to previous commit ```git reset --hard HEAD~1```
19. Now force push everything back ```git push -f```







