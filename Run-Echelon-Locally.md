![https://github.com/AyyJ/highfive/blob/dev/public/assets/images/echelonblack.png](https://github.com/AyyJ/highfive/blob/dev/public/assets/images/echelonblack.png)
# How To Setup Echelon Locally

**Step 1**~ Open up a terminal and ’git clone’ the repository, like so:
```console
$ git clone https://github.com/AyyJ/highfive.git
```

**Step 2**~ Navigate to the home directory of the repo.  

 * Before completing the next step make sure you have NPM installed. If not here is a tutorial detailing how to do so:
  
   [http://blog.teamtreehouse.com/install-node-js-npm-mac](http://blog.teamtreehouse.com/install-node-js-npm-mac)

   * This also details installation of ‘homebrew’, which you will also need.


**Step 3**~ In the home directory run the command below:
```console
$ npm install 
```
* This will provide all the files necessary to get the project running. It should take a minute to complete.

**Step 4**~ Next run this command below:
```console
$ npm start 
```
* This will start the node server app and connect to the mongoDatabase. Wait until you see
 in the terminal ‘Connected to mongolab’ before going on to the next step.

**Step 5**~ Open up a browser and use this URL:
[http://localhost:4941/index](http://localhost:4941/index)
* This should take you to the front page of Emissary.
* Currently Echelon is tested on Chrome, Safari and IE11.