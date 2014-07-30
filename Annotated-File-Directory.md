##Annotated File Directory
###High level architecture of important folders and files
```
clurtch
├── app  #Contains all client-side code.
│   ├── css
│   │   ├── app.scss
│   │   └── ionic.scss
│   ├── files.js
│   ├── index.jade
│   ├── js
│   │   ├── App.coffee
│   │   ├── config
│   │   │   ├── appCtrl.coffee
│   │   │   ├── app_run.coffee
│   │   │   ├── bootstrap.coffee
│   │   │   └── common
│   │   │       ├── factories
│   │   │       │   ├── form_factory.coffee
│   │   │       │   ├── observer_factory.coffee
│   │   │       │   └── promise_factory.coffee
│   │   │       ├── features
│   │   │       │   └── pets
│   │   │       │       ├── pet_detail_ctrl.coffee
│   │   │       │       ├── pet_index_ctrl.coffee
│   │   │       │       └── pet_service.coffee
│   │   │       └── services
│   │   │           └── auth.coffee
│   │   ├── directives
│   │   │   ├── clurtch.directives.coffee
│   │   │   ├── ngRater
│   │   │   │   └── ngRater.coffee
│   │   │   └── ngSelect
│   │   │       └── ngSelect.coffee
│   │   ├── factories
│   │   │   ├── app.factories.coffee
│   │   │   ├── business
│   │   │   │   └── Business.coffee
│   │   │   ├── item
│   │   │   │   └── Item.coffee
│   │   │   ├── photo
│   │   │   │   └── Photo.coffee
│   │   │   ├── review
│   │   │   │   └── Review.coffee
│   │   │   └── user
│   │   │       └── User.coffee
│   │   └── modules
│   │       ├── app.modules.coffee
│   │       ├── auth
│   │       │   ├── Auth.coffee
│   │       │   ├── controllers
│   │       │   │   ├── AuthCtrl.coffee
│   │       │   │   └── LoginCtrl.coffee
│   │       │   ├── directives
│   │       │   │   └── AuthDirective.coffee
│   │       │   ├── services
│   │       │   │   ├── AuthService.coffee
│   │       │   │   └── LoginService.coffee
│   │       │   └── views
│   │       │       ├── login.html
│   │       │       └── signup.html
│   │       ├── geo
│   │       │   ├── Geo.coffee
│   │       │   └── GeoFactory.coffee
│   │       ├── states
│   │       │   ├── app.states.coffee
│   │       │   ├── item
│   │       │   │   ├── Item.coffee
│   │       │   │   ├── ItemCtrl.coffee
│   │       │   │   └── item.jade
│   │       │   ├── map
│   │       │   │   ├── Map.coffee
│   │       │   │   ├── controllers
│   │       │   │   │   ├── FindMapCtrl.coffee
│   │       │   │   │   ├── MapCtrl.coffee
│   │       │   │   │   └── MenusMapCtrl.coffee
│   │       │   │   └── views
│   │       │   │       ├── findMap.jade
│   │       │   │       ├── map.jade
│   │       │   │       └── menusMap.jade
│   │       │   └── menu
│   │       │       ├── Menu.coffee
│   │       │       ├── MenuCtrl.coffee
│   │       │       ├── menu.jade
│   │       │       └── modals
│   │       │           └── createItemModal.jade
│   │       └── tabs
│   │           ├── Tabs.coffee
│   │           ├── TabsCtrl.coffee
│   │           ├── items
│   │           │   ├── ItemsTab.coffee
│   │           │   ├── controllers
│   │           │   │   └── ItemsCTrl.coffee
│   │           │   ├── modals
│   │           │   │   └── filterModal.jade
│   │           │   └── views
│   │           │       └── Items.jade
│   │           ├── me
│   │           │   ├── MeTab.coffee
│   │           │   └── views
│   │           │       └── me.jade
│   │           ├── menus
│   │           │   ├── MenusTab.coffee
│   │           │   ├── controllers
│   │           │   │   └── MenusCtrl.coffee
│   │           │   ├── modals
│   │           │   │   └── filterModal.jade
│   │           │   ├── services
│   │           │   │   └── MenusServices.coffee
│   │           │   └── views
│   │           │       └── menus.jade
│   │           ├── review
│   │           │   ├── ReviewTab.coffee
│   │           │   ├── controllers
│   │           │   │   └── ReviewCtrl.coffee
│   │           │   └── views
│   │           │       ├── chooseItem.jade
│   │           │       ├── comment.jade
│   │           │       ├── create-item.jade
│   │           │       ├── create.jade
│   │           │       └── review.jade
│   │           ├── settings
│   │           │   ├── SettingsTab.coffee
│   │           │   ├── controllers
│   │           │   │   └── SettingsCtrl.coffee
│   │           │   └── views
│   │           │       ├── account.jade
│   │           │       └── settings.jade
│   │           └── tabs.jade
│   └── map.jpg
├── assets  #Client dependency files, images, and other static assets.
├── bower.json  #List of client dependencies to install before running.
├── gulpfile.coffee  #Task runner
├── hooks  #Tasks to run when compiling platform.
├── import  #Compiles import_server files in javascript. Ignore this folder.
├── import_server  #Contains all code for running complex database logic. Interacts with neo4j, postgreSQL and import server.
│   ├── app.coffee #Basic node import server.
│   ├── config  #Import server configuration.
│   │   ├── api
│   │   ├── db
│   │   ├── environment
│   │   └── express.coffee
│   ├── controller.coffee  #API endpoints for each import server route.
│   └── routes.coffee  #Import server routes.
├── node_modules  #Server dependency files
├── package.json  #List of server dependencies to install before running.
├── platforms  #Different mobile device types to compile everytime gulp build is run via emulate. Ignore this folder.
├── plugins  #Cordova plugins.
├── run  #Compiles server_coffee files in javascript. Ignore this folder.
├── server_coffee  #Contains all server-side code.
│   ├── app.coffee  #Basic node server.
│   ├── components  #Currently handles error responses.
│   ├── config
│   │   ├── api  #External API keys and configurations.
│   │   ├── environment  #Environment configuration.
│   │   ├── express.coffee  #Express configuration.
│   │   ├── local.env.coffee  #Local environment configuration.
│   │   └── neo4j.coffee  #Neo4j connection.
│   ├── controllers  #API endpoint for each database table.
│   ├── models  #Creates class with helper methods for each database table.
│   ├── routes.coffee  #Server routes.
│   └── views  #Server views. Currently only contains 404 error page.
├── test  #Test suite.
└── www  #Compiles app files in javascript. Ignore this folder.
```