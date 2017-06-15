## Overview
```
├── README.md             - README
|                           
├── .codeclimate.yml      - Configuration file for Code Climate
├── .gitignore            - File to ignore files not needed for version control
├── .travis.yml           - Configuration file for Travis CI
├── apidoc.json           - Startup file for Api Docs
├── app.js                - Do not Know what this is for exactly
├── package.json          - Application dependencies 
├── gulpfile.js           - Automation scripts
├── jsdocConfig.json      - Configuration file for jsDoc
├── nightwatch.js         - Application dependencies 
|
├── public/               - Front end files
├── server/               - Back end files; main application(app.js) and routing found here
├── tests/                - Home for unit testing and e2e testing
├── routes/               - Original route files for isValidPhone()
├── docs/                 - HighFive team page from first presentation
└── views/                - Artifacts from Express startup
```
## Public 
```
├── assets              - Folder containing all assets related to front end
|   ├── native          - Custom CSS and Javascript found here
|   ├── views           - Views for the application
|   ├── css             - Holds all the css files for Echelon
|   ├── apidoc          - Holds files related to apidoc generation and the html file itself as well
|   └── .../            - All other unlisted folders are third-party or legacy files
├── docs                - Generated documentation from jsDoc
└── js                  - Javascript files for index page (heroku switch artifact)

      
```
## Server
```
├── app.js              - Gets all routes with `requires('./routes')`
├── routes.js           - Main application routes(More details in next section)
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
└── socket              - Updates patient queue in real time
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