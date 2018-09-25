This project follows the branching model outlined in the following post.

[A Succesful Git Branching Model](https://nvie.com/posts/a-successful-git-branching-model/)

GitHub is considered the "truth" repository (origin) for this project and all local repositories should be cloned from GitHub. 

A couple of deviations that we make are the following.
1. Hotfix and release branch changes are never directly merged back into the develop branch. Instead, after each deployment the latest master is merged into the develop branch.
2. All branches are created on origin and local commits, on these branches, should be pushed to origin regularly (at least daily). 

## SCM and Deployment Process for Hotfixes
### Steps to Create a Hotfix Branch
1. [GitHub] Create a new branch hotfix-??? from master.
2. Pull the new hotfix-??? branch from origin. `git fetch origin hotfix-???; git checkout hotfix-???`
If more that one developer is working on the hotfix they can either push and pull the latest hotfix-??? commits to/from origin/hotfix-??? or they can pull latest commits from each other. Either way the latest hotfix-??? commits should be pushed to origin/hotfix-??? regularly.

### Steps to Deploy a Hotfix to Production
1. Make sure the latest commit on the hotfix-??? branch has been pushed to origin.
2. [GitHub] Create a Pull Request to merge hotfix-??? to master.
3. [GitHub] Merge the Pull Request using the Merge Commit option.
4. [Heroku] Deploy the master branch to Heroku.
5. [GitHub] Tag a new release from the master branch.

After each deployment origin/master should be merged into origin/develop without an associated Pull Request (IE. this merge should not be done on GitHub).

### Steps to Merge origin/master into origin/develop
1. Fast forward local/master to origin/master. `git fetch origin; git checkout master; git merge origin/master`.
2. Make sure the latest commit on the develop branch has been pushed to origin.
3. Make sure the local/develop is sync'd with origin/develop. `git branch -vv`
4. If required fast forward local/develop to origin/develop. `git fetch origin; git checkout develop; git merge origin/develop`
5. Merge local/master into local/develop (this merge may result in conflicts that should be resolved on a case by case basis). `git checkout develop; git merge master`
6. Push local/develop to origin/develop. `git push origin develop`

## SCM and Deployment Process for Ongoing Development
Any changes that will be definitely included in the next release can be made directly on the develop branch. Changes where the release date is unknown or it is unsure whether they will ever even make it to production should be made on a feature branch.
 
### Steps to Create a Feature Branch
1. Make sure the latest commit on the develop branch has been pushed to origin.
2. [GitHub] Create a new feature branch from develop.
3. Pull the new feature branch from origin. `git fetch origin [feature-branch-name]; git checkout [feature-branch-name]`
If more that one developer is working on the the feature they can either push and pull the latest feature commits to/from origin/[feature-branch-name] or they can pull latest commits from each other. Either way the latest feature commits should be pushed to origin/[feature-branch-name] regularly.

When it has been decided that a feature will definitely be released in the next production release it should be merged into the develop branch.

### Steps to Merge a Feature Branch into the Develop Branch
1. Make sure the latest commit on the feature branch has been pushed to origin.
2. Make sure the latest commit on the develop branch has been pushed to origin.
3. [GitHub] Create a Pull Request to merge the feature branch to develop.
4. [GitHub] Merge the Pull Request using the Merge Commit option.

All ongoing development should be released to production from a release branch. The purpose of the release branch is to prevent the blocking of commits to the develop branch whilst a release is pending. A release branch should be created when it is known that develop branch contains the code that is ready for production. 

### Steps to Create a Release Branch
1. Make sure the latest commit on the develop branch has been pushed to origin.
2. [GitHub] Create a new branch release-vX.X.X from develop.

### Steps to Deploy a Release to Production
1. Make sure the latest commit on the release-vX.X.X branch has been pushed to origin.
2. [GitHub] Create a Pull Request to merge release-vX.X.X to master.
3. [GitHub] Merge the Pull Request using the Merge Commit option.
4. [Heroku] Deploy the master branch to Heroku.
5. [GitHub] Tag a new release from the master branch.
6. Follow the steps to merge origin/master into origin/develop.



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
