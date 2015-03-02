# Overall Vision
Our overall vision is to create a web application that can assist scientists with managing the data associated with their experiments. We have decided to develop our project as a Java web application. A web application will easily allow multiple users to access our program from whatever internet-capable device they have available, such a workstation or a mobile device. Our team has significant experience in the Java development environment, so choosing a Java-based framework was considered the most efficient choice.

# Diagram
![architecture diagram](https://raw.githubusercontent.com/massfords/we99/master/docs/architecture.png)

As a standard web app, we expect to see a Model, View, and Controller. This pattern is represented in the diagram where the model is the database that stores all of the data for the plates and the associated experiments. The controller part is the REST web services that provide all of the operations necessary to create and modify experiment data. Finally, the presentation layer is implemented in a HTML and Javascript and interacts with the controllers though standard AJAX/HTTP calls.

# Technology choices

## Model
The data components in the application are modeled as plain Java Beans. The beans are named using domain in accordance with domain specific terms in order to better associate the data models with real world tasks needed to be done by the domain experts.

The domain model uses the standard JPA annotations in order to be able to create a declarative persistence layer for the application. While this persistence layer is primarily focused on a relational database implementation, it's not strictly required. It's conceivable for the customer to swap the persistence layer out at a future point in favor of another implementation without having to undertake a complete rewrite. This is the declarative nature of the persistence model. At best, it is loosely coupled to a relational database.

## Controller
The controller portion of the application is implemented via REST services. The service classes are implemented using the JAXRS standard specification. As such, they will run in any JAXRS compliant container. Furthermore, the services can be exercised by any REST client capable of producing the documented JSON and sending it to the documented URI's. 

One added benefit of using the standard JAXRS annotations is that we can leverage the capabilities provided by one popular implementation (Apache CXF) in order to provide strongly typed client API's in order to assist with future integrations. Obviously future integrators are free to choose any library that suits their needs, but if they happen to choose Apache CXF or a similarly compatible library, then they can use our interfaces directly in order to generate dynamic proxies to invoke our services. 

## View
The view component of the application is an application based on Angular JS. This framework is an open source HTML 5 framework from Google. The application will have knowledge of the set of permissions in the application and render the UI accordingly. It will exercise the service components and allow the user to interact with the plates and experiment results. All of the interactions from the client to the server will be accomplished through the standard REST service interfaces. 

## Components
Both the front-end and back-end are design by contract. The REST services provide sufficient annotations and documentations to enable the implementations of a full application. The front-end will extract each of its service calls to a well defined service interface that could be swapped for a different implementation.

## Database Vendor
The default database vendor is the H2 project. This is a SQL 92 compliant database that has wide support across major libraries like Hibernate and the Java Persistence Architecture. The key thing to consider with a database vendor is whether you're locked into the database vendor through some vendor specific API. Specifically, is there some touch point with the vendor where the host application is interacting with the DB host in an interface that is not part of a standard interface like JDBC or JPA. 

Being vendor agnostic is a key design principle with WE99. We'll avoid any vendor specific queries or other enhancements. No vendor specific SQL, no stored procedures, and no assumptions about the platform executing our queries. This vendor agnostic layer is provided largely for free via the Java Persistence Architecture API. We can encode our DB access into our entities via annotations and an abstract query language that has late binding to a vendor specific query language at running. 

The initial deployment of WE99 is designed to scale vertically as opposed to horizontally. This could change by rethinking the persistence layer to introduce an abstraction layer for JPA. This indirection would make it easier to swap out a traditional RDBMS with a NoSQL approach if needed. While there's still some work to do to support this, it's isolated to the service implementations and not part of the core interface with the presentation layer.

# Tech Stack
### Management/Collaboration
**GitHub** - Provide source control and project wiki  
**JIRA** - Provides online management for requirements [Link](https://westeast99.atlassian.net/secure/Dashboard.jspa)  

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
**RDBMS** (H2) - stores general application information such as plates, users, projects, etc  
**JPA** (For ORM database operations)  
**Web Server** (JBoss or Tomcat or Jetty, ...) - Hosts the web application  

_Other Services:_  
**Apache Commons Math** - For statistical analysis of results    