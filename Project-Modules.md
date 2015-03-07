# Build Framework
We're using Maven to build this application. There are multiple modules as outlined below. All of our dependencies should be available from Maven Central. 

Building the system with all tests is done as follows:

`   mvn clean install`

# Modules

## we99-parent
Parent module that aggregates all of its children. This is a good place to define properties or common dependencies for use in multiple child modules in order to avoid repeating yourself.

## we99-test
Contains some helper classes useful for unit and integration testing. This is mostly either a wrapper around some functionality in Jackson for doing JSON diffs or some simple syntactic sugar helper methods to make it a little less Java code to accomplish something.

## we99-domain
Core domain and service interfaces reside in this module. The domain classes are plain Java with JPA annotations that describe their relationships and how to persist them. The domain classes also have Jackson/JAXB annotations to assist with their marshaling/unmarshaling. 

## we99-domain-impl
Service implementations and supporting implementation classes live here. 

Each service implementation class also has a corresponding Storage interface. This harkens back to the "DAO" layers of my youth. Again, these classes are largely CRUD operations and as such could all derive from the same base using generics. The primary reason to have this separate from the services is that it ensures that the transactions commit before the service call ends. In other words, the service will know if the TX failed before responding to the client.

## we99-ddl
Module for the dynamic generation of the DDL file for our H2 database. Also contains an integration test that exercises all of the core JPA CRUD logic. These tests are merely as a sanity check that you got the annotations correct. We'll likely have more interesting behavior related tests for the services.

## we99-web-ui (merged into we99-web)
The front-end web ui module. This consists of HTML and JS files that provide the user interface for our application. It's defined as a separate module in order to allow the front end team to iterate more quickly with back end services stubbed out. It's also consistent with our model of a flexible deployment strategy since it's conceivable that the front end application could reside on separate servers from the backend, although this won't be the case for our initial deployment.

While maven is used to build this module, most of the work is actually done by grunt/npm. The resulting archive is referenced as a dependency from the we99-web module and overlayed with its resources to form a single web archive.

## we99-web
The web app module. There won't be any Java source in this module's main class path. Instead, it'll contain Integration Tests for our web services. The assets for the front end (JS and HTML files) will be over-layed via the Maven WAR plugin. Currently this happens automatically simply by adding the we99-web-ui WAR as a dependency.

# Folder Structure
Maven provides a default layout for the directories in modules. All of the modules in WE99 adhere to this layout and therefore don't require any special configuration. The one exception are for cases where there are generated files from plugins that don't place the files in the expected output directories.

## Standard JAR Module Layout

Resource | Description
---------|------------
`src` | parent folder for source code and resources
`src/main` | source and other files needed by the application at runtime
`src/main/java` | root folder for your java source files
`src/main/resources` | root folder for any non-source files like config files. This folder is included in your class path and may contain nested folders
`src/test` | source and other files needed by the application during its test phase
`src/test/java` | root folder for your java source files
`src/test/resources` | root folder for any non-source files like config files. This folder is included in your class path during the test phase of the build. Note that resources in this folder are loaded a **ahead** of resources in the main class path.

## Standard WAR Module Layout
Same as the JAR Layout above except that you typically don't see any source code in `src/main/java`. The reason for this is that while classes placed in this path are available at runtime, they are not easily available to other applications that need to access them. Best practice in Maven is to put your Java source into a JAR module so it's possible to add that JAR to another module as a dependency and reuse the code. WAR's can be added as a dependency as well but that works differently as noted below.

Resource | Description
---------|------------
`src/main/resources` | Files in here wind up in the WAR's WEB-INF/classes folder. The Servlet Spec mandates that containers load resources from this path ahead of any JAR's in WEB-INF/lib
`src/main/webapp` | Becomes the root of the webapp

---

# Note: The information here is out of date. The HTML/JS WAR and Servlet WAR have been combined. Stay tuned for updates.

## WE99 Specific Layout
For the most part, WE99 follows the Maven Conventions. However, there are a few details worth highlighting to understand how the app comes together during the build. 

First, we're using the Maven WAR Plugin's [Overlay](http://maven.apache.org/plugins/maven-war-plugin/overlays.html) feature. This behavior is configured automatically when a WAR module has a dependency on another WAR module. So far, we have not needed to change the default behavior of the overlay feature.

Second, we're using the Jetty in order to provide a local web container that we can use for our integration tests and also for standard alone testing from our dev boxes. The integration test application of Jetty creates an embedded instance as part of the WebAppIT test class. This instance only supports testing of the JAXRS services since it does not apply the UI files into its web path. Testing of the full application locally can be done with the Maven Jetty Plugin from the command line of the we99-web module. This plugin will analyze the dependencies for the WAR and create a special resource path such that source files from the current module are served directly from their source directory and any resources applied from an overlay are staged in a tmp directory and served from there. This is illustrated in the table below:

Resource | Description
---------|-------------
`src/test/resources/jetty/jetty-context.xml` | This contains a config to limit the scanning of dependencies at start time in order to have Jetty come up faster. The details are in a JIRA issue that's referenced in the source file
`src/test/resources/jetty/jetty-env.xml` | Provides a config point for JNDI resources. This is where we configure the database.
`target/tmp` | tmp directory created by the plugin
`target/tmp/*_war[n]` | full contents of the dependent WAR's contribution. 

The pattern for dependent WAR tmp directories is based on the dependency's Maven Coordinate + counter. Thus, given a single dependency like so:

        <dependency>
            <groupId>edu.harvard.we99</groupId>
            <artifactId>we99-web-ui</artifactId>
            <version>0.1-SNAPSHOT</version>
            <type>war</type>
        </dependency>

You'll get a tmp directory named:

`we99-web-ui-0_1-SNAPSHOT_war1`

Since the HTML/JS files are served from this tmp directory, changes made to the original source files will not be seen by Jetty until a clean restart. However, it's possible to script an update that could be run manually much in the same way that a UI developer might push their changes to an external container. Given that you know the source and destination folders, perhaps a special grunt task could assemble and push the files.