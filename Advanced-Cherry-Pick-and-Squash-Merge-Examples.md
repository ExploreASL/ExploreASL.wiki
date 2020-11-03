### Advanced Cherry-Pick and Squash Merge Examples

#### Example 1: Cherry-Picking from master

Let's assume you mistakenly committed directly to the master branch. You haven't defined a GitHub issue and there is no separate feature branch for your issue, yet.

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
11. Then type in ```git cherry-pick -e -S insert_the_really_long_commit_id```
12. You're in the edit mode of a program called vim. To insert press ```i```.
13. Go to the start of the file and type in ```cherry-pick #123```
14. Close vim using ```CTRL```+```C``` and type in ```:x```
14. There should be a list with you as the author showing all the files you changed.
15. Now push to the remote repository using ```git push```
16. Go back to master ```git checkout master```
17. Check that everything's up to date ```git fetch --all```
18. Reset the master branch to previous commit ```git reset --hard HEAD~1```
19. Now force push everything back ```git push -f```

#### Example 2: Squash merge multiple commits back to master which were accidentally pushed to master

We used the **All-Contributors Bot** which generated pull-request directly to the master branch. After merging we wanted to squash merge and sign those commits. This is how we did it.

1. Go to the master branch ```git checkout master```
2. Check that everything's up-to-date (```git pull``` & ```git fetch --all```)
3. Create a temporary copy of the master branch using ```git branch master_tmp```
4. Check your branches (```git branch```)
5. Go to the temporary master branch ```git checkout master_tmp```
6. Check the git log using ```git log``` and copy the commit ID you want to reset to (the last commit before the unwanted commits).
7. Go back to the master branch ```git checkout master```
8. Reset the master branch to the commit ID of your choice ```git reset --hard insert_the_really_long_commit_id```
9. You can check the ```git log``` again to see if everything worked correctly.
10. Now go to your temporary master branch ```git checkout master_tmp```
11. Push the temporary master branch to the remote repository ```git push origin master_tmp```
12. Go back to the real master branch ```git checkout master```
13. Force push your changes ```git push -f```
14. Do the squash merge ```git merge -S --squash master_tmp```
15. Check the ```git status```
16. Set your new squashed commit message with your corresponding issue ID ```git commit -S -m '#123 My Changes'```
17. Push your changes ```git push```






