#### Conveyor Belt v1.1
This update of the conveyor belt will detail the shift from Heroku to Firebase as well as step-by-step the commands I ran to get the repo to deployment

##### Firebase
We're using Firebase for this class. Since we're using CI through Travis, all of the firebase deployment will be done automatically. For full coverage, I've included the steps if you wanted to deploy manually.

Everyone should have been given access to the Firebase database. If this is the first time you've used Firebase CLI (Command Line Interface), follow the below steps, otherwise, skip this step.

```
$ npm install -g firebase-tools
$ firebase login
```

Now that you're authenticated, you can deploy any changes you've made! It can be done by typing:
```
$ firebase deploy
```

Feel free to navigate to the Firebase console to see more information: (https://console.firebase.google.com/project/highfive-c6584/overview)

##### Mocha
We're using Mocha to test (at this point). Mocha is a nodeJS based testing framework. All mocha tests are found in the `test` directory in the root of our repo. An example test is below:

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

After writing your tests in the test.js file, you can run them by typing:
```
$ npm test
```

##### Gulp 
We use gulp as a build tool to automate all the tasks we would normally do by hand. All the necessary build information can be found in `gulpfile.js`
You can run these tasks by typing:
```
$ gulp
```

##### apiDoc
We're using apiDoc (similar to javadocs) for automating our documentation. This is done by writing comments in a specific way that then can be interpreted and displayed in a webpage format. One of the tasks Gulp completes is running the apiDoc interpreter. Docs are placed in the `public/doc` folder and can be accessed via the web.

##### Deployment
A commit will trigger Travis to run Gulp, which then runs the apiDoc generation and Mocha tests. If all tests pass, Travis will deploy to Firebase.


##### Questions
As always, if you have any questions, please DM Arthur. This guide is not in any way exhaustive, and if you feel like I should include something not here, please let me know.