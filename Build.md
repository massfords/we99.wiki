# Build Framework
We're using Maven to build this application. There are multiple modules as outlined on the modules page. All of our dependencies should be available from Maven Central. 

Building the system with all tests is done as follows:

`   mvn clean install`

# Front End Build

## Requirements:
The front-end build uses npm, grunt, bower, and yeoman. If these tools are not installed, do the following:
1. Install node.js
2. Make sure npm is on your path
3. Enter this command:
**npm install -g grunt-cli bower yo generator-karma generator-angular**

## Build steps
To build everything go to the parent directory module we99 and do **mvn clean install**

## Deploy
You can deploy the web application by going to the web-ui directory and using mvn clean jetty:run
Start a browser and go to http://localhost:8080/we99

The default user is we99.2015@gmail.com
See email chain for password

## Common Tasks
### Adding new javascript libraries
Adding new javascripts to the project can be done with bower. Bower is a tool for installing and managing front-end dependencies. To add new libraries, use the following commands in the ./we99/we99-web/src/main/webapp
**bower install <whatever> --save**
(installs <whatever> into bower_components. The --save option permanently adds the package to the bower dependency list)
**grunt wiredep**
Injects all bower dependencies (both css and js) into index.html  
### Adding new routes and views