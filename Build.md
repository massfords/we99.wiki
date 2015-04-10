# Build Framework
We're using Maven to build this application. There are multiple modules as outlined on the modules page. All of our dependencies should be available from Maven Central. 

Building the system with all tests is done as follows:

`   mvn clean install`

## Building with code coverage
The project is setup with Atlassian Clover in order to provide code coverage and complexity metrics. While this is a commercially licensed tool, it offers excellent configuration options in order to avoid including generated methods in the analysis. 

`   mvn clean clover2:setup verify clover2:aggregate clover2:clover`


# Front End Build

## Requirements:
The front-end build uses npm, grunt, bower, and yeoman. If these tools are not installed, do the following:  
1. Install node.js  
2. Make sure npm is on your path  
3. Enter this command:  
**npm install -g grunt-cli bower yo generator-karma generator-angular**  

## Build steps
To build everything go to the parent directory module we99 and do **mvn clean install**

# Distribution build
To run the distribution build, use mvn -Pyo install  
  
This build runs extra grunt tasks to mini-fy our frontend files and run unit tests. It is a work in progress so don't be surprised if it is buggy for a while.  
## Deploy
You can deploy the web application by going to the _web-ui_ directory and using **mvn clean jetty:run**  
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
The project layout is based on the default layout from the yeoman angularJS generator. To add new files to the web application, you can use any of the yo commands listed at this [page](https://github.com/yeoman/generator-angular#generators)
For example, to create a new route for newthing you can do  
**yo angular:route newthing**  
  
This will create a route for newthing in app.js, and also generate the html and js files for the view and controller  

After the generator finishes, feel free to rename or relocate files if they are not to your liking. Please make sure that you update the references if you move anything. For example, if you move an html partial file to a subdirectory, you should update app.js so that the html view path is correct.  