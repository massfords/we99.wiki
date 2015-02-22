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
Core domain and service classes reside in this module. The domain classes are plain Java with JPA annotations that describe their relationships and how to persist them. The domain classes also have Jackson/JAXB annotations to assist with their marshaling/unmarshaling. 

The service classes in this module have interfaces to describe the service plus an implementing class. The reason for the separation is described below. Also note that currently the service interfaces look like the same basic CRUD pattern and as such they could likely be generalized. 

Each service class also has a corresponding Storage interface. This harkens back to the "DAO" layers of my youth. Again, these classes are largely CRUD operations and as such could all derive from the same base using generics. The primary reason to have this separate from the services is that it ensures that the transactions commit before the service call ends. In other words, the service will know if the TX failed before responding to the client.

## we99-ddl
Module for the dynamic generation of the DDL file for our H2 database. Also contains an integration test that exercises all of the core JPA CRUD logic. These tests are merely as a sanity check that you got the annotations correct. We'll likely have more interesting behavior related tests for the services.

## we99-web-ui
The front-end web ui module. This consists of HTML and JS files that provide the user interface for our application. It's defined as a separate module in order to allow the front end team to iterate more quickly with back end services stubbed out. It's also consistent with our model of a flexible deployment strategy since it's conceivable that the front end application could reside on separate servers from the backend, although this won't be the case for our initial deployment.

While maven is used to build this module, most of the work is actually done by grunt/npm. The resulting archive is referenced as a dependency from the we99-web module and overlayed with its resources to form a single web archive.

## we99-web
The web app module. There won't be any Java source in this module's main class path. Instead, it'll contain Integration Tests for our web services. The assets for the front end (JS and HTML files) will be over-layed via the Maven WAR plugin. Currently this happens automatically simply by adding the we99-web-ui WAR as a dependency.