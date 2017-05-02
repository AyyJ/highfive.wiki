## High Five Conveyor Belt v1.0

#### Tools Utilized:
 * Version Control: **Github (https://github.com/ayyj/highfive)**
 * CI: **Travis CI (https://travis-ci.com/AyyJ/highfive)**
 * Testing: **Mocha**	
 * Documentation: **apiDoc**
 * Deployment: **Firebase (https://highfive-c6584.firebaseapp.com/)**
 * Project Assignment: **Asana**
 * Web Framework: **Express**
 * Build Tool: **Gulp**
 * Communication: **Slack**
 * Meetings: **In-person and Skype**
 * Bug Tracking (eventually): **YouTrack (https://highfive.myjetbrains.com/youtrack)**

#### Abstract Process:

_A task is assigned_

1. Task created in Asana and assigned to the appropriate team (backend/front end)

2. Team member completes task or reassigns based on situation 

3. Once finished, team member marks as complete

 	* Before marking complete, unit tests must be written

	* Changes are pushed to repo

 	* Successful build occurs

4. After pushing to repo, via Travis, Gulp and Mocha:

 	* Unit tests will run

 	* Automation of build will occur

 	* Deployment of code, if no issues, will happen

5. Notification is pushed via Slack and email to all members that build was successful or if it failed

 	* If failed, move to step 1

#### Technical Steps

###### Initalize Repo

```
$ git init
$ git remote add origin https://github.com/ayyj/highfive.git
$ git pull origin master
```

###### First Time Setup
We're utilizing a few different tools, so it may be handy to run the following commands: (note, these commands are run from a *nix command line, with homebrew installed)

```
$ npm install express-generator g
$ npm install --save mocha
$ npm install --global gulp-cli
$ npm install --save gulp gulp-apidoc jshint gulp-jshint gulp-mocha 
$ sudo gem install travis
```

**NOTE: These commands are lifted from the TA tutorial, and I'm not 100% sure if all of them are required for each instance of the repo or if simply pulling the repo will satisfy these installs. Either way, I'd recommend running through the tutorial to get familiarity with what's happening**

###### Update tests

Tests are found in the `/test/` directory in the `test.js` file. For reference, I've included the example the TA's left below:

```
var assert = require('assert');
describe('Array', function() {
  describe('#indexOf()', function() {
    it('should return -1 when the value is not present', function() {
      assert.equal(-1, [1,2,3].indexOf(4));
    });
  });
});
```

You can check the validity of the test by running 
```
$ npm test
```

###### Update functions

Functions are found in the `/routes/` directory. See the examples in that directory for more information. 

If you're adding a new route, you must also change the `app.js` file to include the new route, and to use it.

```
var hello = require('./routes/hello');
...
...
app.use('/hello', hello);
```

###### Automation using Gulp

Gulp should not have to be reconfigured unless we're using a new tool that needs to be added to the dependencies, but if necessary, the file is `gulpfile.js` in the root directory. You can try it out by running: 
```
$ gulp
```

###### Continuous Integration

We're utilizing Travis CI for our automation of the deployment process and it should already be set up to trigger a deployment. We're also utilizing Firebase for our development environment.

###### Coding Standards

As much as we would like to create our own coding standards from stractch, that's requires a lot of time and energy. Instead, we will be adopting Google's guidelines for Javascript. That's linked below:

[https://google.github.io/styleguide/javascriptguide.xml](https://google.github.io/styleguide/javascriptguide.xml)

#### Accounting for Mistakes

This guide is very heavily based on the tutorial from the TA's. I've completed a test build where we deployed a version of the example, with no unit tests, but these steps should work. If you notice that a required step isn't listed, feel free to update this README or notify us in Slack.