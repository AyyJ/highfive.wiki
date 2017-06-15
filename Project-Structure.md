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
├── server/               - Back end files; main application(app.js) and routing found here
└── .../                  - All other files are meant for a separate project????
```
## Public 
```
├── assets              - Folder containing all assets related to front end
|   ├── native          - Custom CSS and Javascript found here
|   ├── views           - Views for the application
|   ├── css             - Holds all the css files for Echelon...?
|   └── .../            - All other unlisted folders are third-party or legacy files
├── css                 - Folder holding the .css files...?
└── .../                - All other files meant for separate project???
        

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