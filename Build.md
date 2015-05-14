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
To run the distribution build (slower because it uses minification on the frontend resources), use  
`    mvn clean install -Pyo` 

This will produced an optimized war file in we99/we99-web/target. You can deploy this war file in any Java EE web server. An example of a possible tomcat deployment is provided at this [link](https://drive.google.com/file/d/0BzlnhvBngbfIYUYxUTNNXy15Vm8/view?usp=sharing). Just unzip and run the tomcat startup script in the bin directory. Requires Java 8 to be installed.    
**Note:** The Jetty deployment (see maven instructions below) is actually faster than the Tomcat deployment for various reasons. It is recommended you use Jetty if you desire the most optimal performance.  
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