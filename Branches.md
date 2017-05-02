## Branches Technical Overview
This article was adapted from Austin's CSE 112 wiki repo found [here](https://github.com/CSE112-GoldTeam/web-app/wiki/Git-Workflow).

We will be utilizing the following branches:

##### `feature-name` branch
* All development will be done within this branch. It's proper form that team members will develop locally and only push after ensuring basic unit tests pass. In addition, please make sure you monitor **Trello** to ensure you are not working on a task or area of the code someone else is
* Once development between backend and frontend is complete, it's merged into the `dev` branch.
    
##### `dev` branch
* The `dev` branch's main purpose is to provide an almost ready version of our project. You can also think of this branch as our "staging" branch. This branch will be where end-to-end testing is completed as well as documentation. The testing team also will write more functions here. The idea is that main development is complete by this branch.
* A pull request is required to merge this branch into `master`.

##### `master` branch
* The `master` branch is our production code. This code should always reflect a finished product and should be treated as "presentation ready" at all times.

## Technical Steps

##### Testing Team Startup
If you're on the testing team and are creating a new branch, follow the below steps. **If you're developing on a feature branch, skip to after the break.**
1. `git checkout dev` to switch you to the develop branch.
2. `git pull origin` to ensure your local repo is up to date with Github.
3. `git checkout -b feature-name` will create a new branch off of develop with the name "feature-name" (change this to the actual feature and don't name it "feature-name"
4. Write initial unit tests and commit.
5. `git push -u origin feature-name` will push your local branch to Github.

##### Developer Startup
After the branches are created, you can following the below steps:
1. `git checkout feature-branch` to switch you to the feature branch
2. `git pull origin` to ensure you have the most up-to-date code
3. Write your code
4. `gulp` to start the Gulp script which will run unit tests that the testing team wrote. If your tests pass, you can commit and push, otherwise fix the errors.
5. `git push origin feature-name` will push your local changes to Github (we leave out `-u` since your local branch already exists on Github).

##### Move from `feature-name` to `dev`
The move from `feature-name` to `dev` is only completed when the backend and frontend team have decided that the feature is complete and is ready for further testing and documentation. A member of the frontend or backend team will complete the following commands:
1. `git fetch` and then `git merge origin/dev` will bring your branch up-to-date with any changes made on the develop branch since you started.
2. Fix any merge errors
3. `git push origin feature-name` to push your local changes to Github

##### Move from `dev` to `master`
The move from `dev` to `master` is only completed when the testing and documentation team have decided that the feature or features have been exhaustively tested and documented. A member of the testing or documentation team will complete the following commands:
1. [Create a pull request](https://help.github.com/articles/creating-a-pull-request/).
2. Code Climate and Travis CI will run. Any failures will fail the request and you must go back and fix the errors.
3. If there is anything you need to change then make those changes locally and commit them.
4. `git push origin dev` will push your local changes to Github.
5. `git fetch` and then `git merge origin/master` will bring your branch up-to-date with any changes made on the develop branch since you started.
6. Fix any merge errors
7. `git push origin dev` to push your local changes to Github
8. A member of the leadership team will review as outlined in the Conveyor Belt 2.0 wiki article and approve or deny the pull request.

*The following is directly from Austin's wiki article, but still is relevant for our team*

## Commits
Each commit should reflect a small, isolated change. Avoid having one commit cover an entire feature. For example, if the feature you're working on is user registration you might have the following commits:

1. Added HTML for registration page.
2. Styled registration page.
3. Created API for registering new user.
4. Added Angular controller to handle user registration.

## Working with a partner on branches
Let's say there are two people X and Y working together on a feature branch. Here's what their process would look like to start the new branch:

1. X and Y both make sure they're up to date with Github using `git checkout develop` and then `git pull`
2. X then creates a new feature branch using `git checkout -b branch-name`
3. X pushes the branch to Github using `git push -u origin branch-name`
4. Y gets the new branch info using `git fetch` and then checkouts out the branch with `git checkout -b branch-name origin/branch-name`

Now that they have a shared branch here's how they work on it together:

1. X makes some changes to files.
2. X adds those files using `git add file-name`
3. X commits those files with `git commit -m 'commit messages goes here'`
4. X pushes their changes to Github with `git push origin branch-name`
5. Y gets X's updates with `git pull` and resolves any merge issues (see [here](https://help.github.com/articles/resolving-a-merge-conflict-from-the-command-line/) for help on how to do that)

## Using Forks
[The Github Guide](https://help.github.com/articles/fork-a-repo/)