## High Five Conveyor Belt v2.0
Conveyor Belt v2.0 takes what we learned from the in-class presentations and builds on what we had in v1.1. This wiki article will outline what tools we are now using, what changes were made in this iteration, a high-level overview of the expected flow, and brief overview of branches. For more specific and technical details, see the wiki article for that tool/process.

#### Tools Utilized:
 * Version Control: **Github (https://github.com/ayyj/highfive)**
 * CI: **Travis CI (https://travis-ci.com/AyyJ/highfive)**
 * Unit Testing: **Mocha**
 * End to End Testing: **Nightwatch**
 * Code Quality & Coverage: **Code Climate**	
 * Project Documentation: **jsDoc**
 * Team Documentation: **Github Wiki**
 * Deployment: **Firebase (https://highfive-c6584.firebaseapp.com/)**
 * Project Assignment: **Trello**
 * Build Tool: **Gulp**
 * Communication: **Slack**
 * Meetings: **In-person and Google Hangout**
 * Bug Tracking: **Github Issues**

#### Changes in This Version
In v2.0 we made the following changes:
  * Feature -> Dev -> Master branching model
    * In v1.1 we pushed directly to `master`. While this wasn't a big concern, it was annoying to receive a million notifications through Slack with every push and it also isn't the correct form for actual software engineering. In v2.0 we moved to having feature branches for each major `feature` which then gets merged into a `dev` branch for testing and documentation before it's finally reviewed and merged into our `master` branch. The `master` branch acts as our production branch which will always be ready for grading.
  * Move from Asana to Trello for Task Management
    * We learned Asana wasn't ideal for what we wanted because it was hard to visualize what we had to do and where it was in the pipeline
  * Addition of End to End Testing, Code Quality and Coverage testing, Issue/Bug Tracking, and a Team Wiki

#### Development Flow
1. Project or Feature is Assigned
    * Depending on the project, a member of the team will break this project/feature into atomic tasks that can be made into 
    cards using **Trello**. [Click here for Trello guidelines and flow](https://github.com/AyyJ/highfive/wiki/Trello).
2. Testing Team Creates Feature Branch with Unit Tests
    * To follow TDD (Test Driven Development) patterns, the testing team will write preliminary unit tests using **Mocha** and push those to a newly created `feature-name` branch. This branch can then be used to develop and check implementation with unit tests.
3. Backend and Frontend Teams Implement Feature
    * Now that there is a feature branch, the backend and frontend teams can get to work on actually making this a reality. Generally speaking, the frontend and backend is typically not in an area of high conflict and development for each can happen in parallel. In the event that the there is a potential conflict, the backend and frontend team will look to **Trello** to see what's currently being worked on to ensure no merge conflicts arise. If this scenario is unavoidable, it will be left to the committing team member to resolve any merge conflicts.
    * All work is done on a local checkout of the `feature-name` branch. When the team member feels they are ready to commit and push their updates, they will run **Gulp** by typing `gulp` in the root to run basic linting and unit tests. If all tests pass, the team member can then commit their changes to the `feature-name` branch.
    * The backend and frontend teams are in constant communication during this process and when they decide that the feature is complete, they will follow **Trello** guidelines and push their changes to the `dev` branch. 
4. Changes are Committed to `dev` branch
    * All pushes to the `dev` branch initiate **Travis CI** to run the unit tests again, basic linting, and deploying to a staging URL through **Firebase**. 
    * Now that the feature is complete, the testing team can run end-to-end testing using **Nightwatch JS** and develop more exhaustive unit test cases using **Mocha**. 
    * The Documentation team can now begin to write documentation using **jsDocs**. 
    * These changes should have no overlap, but in the event of a merge conflict, it will be up to the committing team member to resolve the conflict.
    * Once tests are complete, either a member of the testing team or a leadership team member will initiate a pull request to merge `dev` with `master`
        * __Note: It's important that the initiating team member change all staging URLs and references to the production information. Failure to do so could result in an embarrassing presentation__
5. A Pull Request is Initiated
    * All pull requests are reviewed by a member of the leadership team. In the event of a leader being unavailable, another member of the team may complete this task. 
    * A code review is then required before approving the request. The code review consists of the following parts:
        * Manual verification of **Code Climate**
        * Manual verification of passing tests using **Travis CI**'s interface
        * Verification of no reference to staging materials
        * Checks to ensure code is within style guidelines
    * If the code review passes, the team member then approves the request and the `feature-name` branch is deleted (only if the project is complete).
    * If the code review fails, the appropriate team is notified via Slack and new **Trello** tasks are created. (Repeat Steps 1-5)
6. The `master` Branch Has Been Updated
      * Upon a successful pull request and push, **Travis CI** will be triggered and then begin to build the project. This will consist of the following actions:
          * Gulp Script is Ran
              * ESLint Ran
              * Mocha Tests Ran
              * Automate Generation of jsDocs
          * Passing tests will trigger deployment to **Firebase**
          * Failing any part of the build process will fail the build and we are notified to correct the issue via **Slack**.
7. Maintenance
    * Maintenance is expected as it's important to continue to create a better product. Any new update will start at Step 1 and will follow the same build process. This is to ensure quality is maintained at every stage and no bugs are introduced into production code.

#### Branch Overview
For the actual commands and more technical details, see the main branch article [here](https://github.com/AyyJ/highfive/wiki/Branches).

##### `feature-name` branch
    * Throughout this article, the name "feature-name" is used. This is to designate that the branch name will be reflective of the actual feature name. In our Week 3 sprint, we implemented `isValidPhone()` and `formatPhone()`. The feature name branch would be something like `validphone` or `phonefunctions`. In complicated projects, features may be broken up into more than one branch. 
    * All development will be done within this branch. It's proper form that team members will develop locally and only push after ensuring basic unit tests pass. In addition, please make sure you monitor **Trello** to ensure you are not working on a task or area of the code someoen else is
    * Once development between backend and frontend is complete, it's merged into the `dev` branch.
    
##### `dev` branch
    * The `dev` branch's main purpose is to provide an almost ready version of our project. You can also think of this branch as our "staging" branch. This branch will be where end-to-end testing is completed as well as documentation. The testing team also will write more functions here. The idea is that main development is complete by this branch.
    * A pull request is required to merge this branch into `master`.

##### `master` branch
    * The `master` branch is our production code. This code should always reflect a finished product and should be treated as "presentation ready" at all times.

#### Frequently Asked Questions

To be updated