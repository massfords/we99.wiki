# Special Features
We're tasked with having one or more special features. This page is a simple listing of different ideas.

# Interactive Visualization
Allow the user to remove plot points from an Experiment's results. They will see the raw data from the processing in a scatter plot where we fit a curve to the data. The user can select points in the UI and remove them which will cause the graph to render the curve line again. 

We will track which points were removed and enable users to provide comments as to why they were removed and when.

# Audit Trail
We could track whenever a Plate / Well / Dose / Experiment changes. This would allow users to know when something in the system has changed and may be necessary for internal reporting or perhaps regulatory agency requirements. 

Assuming that we have some type of relational database, we should hook into the changes at the transaction level so the audit trail is captured in the same atomic operation as the data is changed. Note: there's a good library from Hibernate for this called Envers. 

# Data Interchange Format
Provide a layer for the user to configure a mapping of data into the system and possibly out of it. The basic interchange format could be a CSV for plates/wells/doses and we could offer a simple declarative script that could be configured to support multiple formats. We could have the same mechanism in place for importing the results of experiments as well. 

There are a number of decent CSV libraries that offer declarative mapping between CSV and DB/Java Beans. BeanIO is one such framework. There are also some pretty basic approaches we could deploy here.

# Four Eyes Protocol
Changes to experiment results or perhaps the plate configuration before an experiment should require a second person to review or approve the change. This would assume that we have an authentication model in place so we know which users own an Experiment and thus which users would be eligible to approve the change.