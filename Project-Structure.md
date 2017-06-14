## Overview
```
├── README.md             - README
|                           
├── .codeclimate.yml      - Configuration file for Code Climate
├── .gitignore            - Configuration file for... to ignore certain files???
├── .travis.yml           - Configuration file for Travis CI
├── apidoc.json           - Startup file for Api Docs
├── app.js                - Do not Know what this is for exactly
├── package.json          - Application dependencies 
├── gulpfile.js           - Automation gulp scripts for build and testing???
├── jsdocConfig.json      - Configuration file for Js Docs(We still doing this???)
├── nightwatch.js         - Application dependencies 
|
├── public/               - Front end files
├── bin/                  - Used to start up Echelon website stuff????
├── routes/               - Slack integration found here
└── server/               - Back end files; main application(app.js) and routing
                            found here
```
## Public (any unlisted folders are third-party or legacy files)
```
├── assets              - Folder containing all assets related to front end
|   ├── native          - Custom CSS and Javascript found here
|   └── views           - Views for the application
└── test                - Folder containing all tests for front end
    └── selenium        - Folder containing Selenium script to run tests during
                          deployment

```
## Server
```
├── app.js              - Gets all routes with `requires('./routes')`
├── routes.js           - Main application routes
|
├── config              - Configuration files for database, schemas, and logs
├── models              - Database schema
│   ├── Appointment
│   ├── Company
│   ├── Employee
│   ├── Theme
│   └── VisitorList
├── notifications       - Non-functional; sends email and text notifications
├── routes              - Folder containing routes
│   ├── home.js         - Redirects to visitors.html
│   ├── appointment            
│   ├── company         
│   ├── employee        
│   ├── form            
│   ├── payment         
│   ├── theme           
│   └── visitorList     
├── socket              - Updates patient queue in real time
└── test                - Back end tests
```
## Routing Structure (within server/; sans other files)
```
├── app.js              - Gets all routes with `requires('./routes')`
└── routes              - Folder containing routes
    ├── home.js         - Redirects to visitors.html
    ├── appointment            
    ├── company         
    ├── employee        
    ├── form            
    ├── payment         
    ├── theme           
    └── visitorList 
```