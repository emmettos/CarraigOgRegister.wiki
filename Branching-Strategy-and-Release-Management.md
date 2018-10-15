This project follows the branching model outlined in the following post.

[A Succesful Git Branching Model](https://nvie.com/posts/a-successful-git-branching-model/)

GitHub is considered the "truth" repository (origin) for this project and all local repositories should be cloned from GitHub. 

A few deviations that we make are the following.
1. Hotfix and release branch changes are never directly merged back into the develop branch. Instead, after each deployment the latest master is merged into the develop branch.
2. All branches are created on origin and local commits, on these branches, should be pushed to origin regularly (at least daily).
3. All merges to master (from hotfix or release branches) and merges to develop from feature branches are done on GitHub using Pull Requests. All other merges should be done locally and then pushed to GitHub.

## SCM and Deployment Process for Hotfixes
### Steps to Create a Hotfix Branch
1. [GitHub] Create a new branch hotfix-issue-??? from master.
2. Pull the new hotfix-issue-??? branch from origin. `git fetch origin hotfix-issue-???; git checkout hotfix-issue-???`
If more that one developer is working on the hotfix they can either push and pull the latest hotfix-issue-??? commits to/from origin/hotfix-issue-??? or they can pull latest commits from each other.

### Steps to Deploy a Hotfix to Production
1. Make sure the latest commit on the hotfix-issue-??? branch has been pushed to origin.
2. [GitHub] Create a Pull Request to merge hotfix-issue-??? to master.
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
If more that one developer is working on the the feature they can either push and pull the latest feature commits to/from origin/[feature-branch-name] or they can pull latest commits from each other.

When it has been decided that a feature will definitely be released in the next production release it should be merged into the develop branch.

### Steps to Merge a Feature Branch into the Develop Branch
1. Make sure the latest commit on the feature branch has been pushed to origin.
2. Make sure the latest commit on the develop branch has been pushed to origin.
3. [GitHub] Create a Pull Request to merge the feature branch to develop. NOTE: If GitHub will not create a Pull Request (because of certain merge conflicts) the feature branch should be merged into develop locally and then pushed to origin.
4. [GitHub] Merge the Pull Request using the Merge Commit option.

### Steps to Locally Merge a Feature Branch into the Develop Branch
1. Pull the feature branch from origin. `git fetch origin [feature-branch-name]`
2. Pull the develop branch from origin. `git fetch origin develop`
3. Merge local/[feature-branch-name] into local/develop (this merge may result in conflicts that should be resolved on a case by case basis). `git checkout develop; git merge [feature-branch-name]`
4. Push local/develop to origin/develop. `git push origin develop`.

All ongoing development should be released to production from a release branch. The purpose of the release branch is to prevent the blocking of commits to the develop branch whilst a release is pending. A release branch should be created when it is known that develop branch contains the code that is ready for production. 

### Steps to Create a Release Branch
1. Make sure the latest commit on the develop branch has been pushed to origin.
2. [GitHub] Create a new branch release-vX.X.X from develop.
3. Pull the new release-vX.X.X branch from origin. `git fetch origin release-vX.X.X; git checkout hotfix-???`

### Steps to Deploy a Release to Production
1. Make sure the latest commit on the release-vX.X.X branch has been pushed to origin.
2. [GitHub] Create a Pull Request to merge release-vX.X.X to master.
3. [GitHub] Merge the Pull Request using the Merge Commit option.
4. [Heroku] Deploy the master branch to Heroku.
5. [GitHub] Tag a new release from the master branch.
6. Follow the steps to merge origin/master into origin/develop.
