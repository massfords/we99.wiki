# Overall Vision
Our overall vision is to create a web application that can assist scientists with managing the data associated with their experiments. We have decided to develop our project as a Java web application. A web application will easily allow multiple users to access our program from whatever internet-capable device they have available, such a workstation or a mobile device. Our team has significant experience in the Java development environment, so choosing a Java-based framework was considered the most efficient choice.

# Diagram
![architecture diagram](https://raw.githubusercontent.com/massfords/we99/master/docs/architecture.png)

As a standard web app, we expect to see a Model, View, and Controller. This pattern is represented in the diagram where the model is the database that stores all of the data for the plates and the associated experiments. The controller part is the REST web services that provide all of the operations necessary to create and modify experiment data. Finally, the presentation layer is implemented in a HTML and Javascript and interacts with the controllers though standard AJAX/HTTP calls.

# Tech Stack
### Management/Collaboration
**GitHub** - Provide source control and project wiki  
**GatherSpace.com** - Provides online management for requirements [Link](https://www.gatherspace.com/cipra2/screen1.jsp)  
**FeatureMap.co** - Provides online management of project tasks per week [Link](https://www.featuremap.co/maps/alanorcharton/TestMap)  

### Presentation Layer
**AngularJS, HTML5, Bootstrap** - For web page display  
**D3** - Javascript library for dynamic interactions with experiment data  

_Other Services:_  
**Bower** - For front-end dependency control  
**Grunt** - task automation (minify, etc)  
**Yeoman** - generator for common tasks  

### Backend Layer
**Java 8 language**  
**REST service** (JAX-RS) - Provides an interface to the frontend via REST methods  
**RDBMS** (Postgres or MariaDB or SQLlite) - stores general application information such as plates, users, projects, etc  
**NoSQL** (MongoDB) - For storing experiment results, statistical anaylsis results, and other specialized tasks  
**JPA** (For ORM database operations)  
**Web Server** (JBoss or Tomcat or Jetty, ...) - Hosts the web application  

_Other Services:_  
**Apache Commons Math** - For statistical analysis of results    
