## SCM and Release Process for Hotfixes
### Create Hotfix Branch
1. [GitHub] Create a new branch hotfix-??? from master.
2. Pull the new hotfix-??? branch from master. `git fetch origin hotfix-???; git checkout hotfix-???`
If more that one developer is working on the hotfix they can either push and pull the latest hotfix-??? commits to/from origin/hotfix-??? or they can pull latest commits from each other. Either way the latest hotfix-??? commits should be pushed to origin/hotfix-??? regularly.

### Release Hotfix to Production
1. Make sure the latest commit on the hotfix-??? branch has been pushed to origin.
2. [GitHub] Create a Pull Request to merge hotfix-??? to master.
3. [GitHub] Merge the Pull Request using the Merge Commit option.
4. [Heroku] Deploy the master branch to Heroku.
5. [GitHub] Tag a new release from the master branch.
6. Merge the updated origin/master into local/master (this should always result in a fast-forward merge). `git fetch origin; git checkout master; git merge origin/master`.
7. Make sure the latest commit on the develop branch has been pushed to origin.
8. Make sure the local/develop branch is sync'd with origin/develop. `git branch -vv`
9. If required merge origin/develop into local/develop (this should always result in a fast-forward merge). `git checkout develop; git merge origin/develop`
10. Merge the local/master branch into the local/develop branch (this merge may result in conflicts that should be resolved on a case by case basis). `git checkout develop; git merge master`
11. Push the local/develop branch to origin/develop. `git push origin develop`

## SCM and Release Process for Features
### Create Feature Branch
1. [GitHub] Create a new feature branch from develop.
2. Fetch the new hotfix-??? branch from master. `git fetch origin hotfix-???; git checkout hotfix-???`
If more that one developer is working on the hotfix they can either push and pull the latest hotfix-??? commits to/from origin/hotfix-??? or they can fetch/pull latest commits from each other. Either way the latest hotfix-??? commits should be pushed to origin/hotfix-??? regularly.



### XXXXXXXX
1. Make sure the master and develop branches are sync'd with origin/master and origin/develop respectively (master and develop should never be ahead of origin/master and origin/develop). `git fetch origin; git branch -vv`
2. If required sync master with origin/master (this should always result in a fast-forward merge). `git checkout master; git merge origin/master`
3. Ditto for develop with origin/develop.
4. Create a new hotfix-??? branch from local/master. `get checkout master; git checkout -b hotfix-???`
5. When ready commit your changes to the hotfix-??? branch. `git commit -m "Commit Message here..."`
6. Push the hotfix-??? branch to origin. `git push origin hotfix-???`
7. [GitHub] Create a Pull Request to merge hotfix-??? to master.
8. [GitHub] Merge the Pull Request using the Merge Commit option.
9. [GitHub] Delete the hotfix-??? branch.
10. Merge the updated origin/master into master (this should always result in a fast-forward merge). `git fetch origin; git checkout master; git merge origin/master`
11. Merge the updated master branch into the develop branch (this should always result in a fast-forward merge). `git checkout develop; git merge master`
12. Push the updated develop branch to origin/develop. `git push origin develop`
13. Delete the hotfix-??? branch. `git branch hotfix-??? -d`
14. Merge the updated develop branch into all active feature branches (these merges may result in conflicts that should be resolved on a case by case basis). `git checkout [feature-branch-name]; git merge develop`
