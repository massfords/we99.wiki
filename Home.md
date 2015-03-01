# Overview
Descriptions and diagrams for the different components of the system.

# Domain model
The core domain model is described [here](https://github.com/massfords/we99/wiki/Data-Model---Plate-Editor).

# Experiment Results

The experimental results potions needs to support a variety of input formats and meta data associated with analysis plates. The PlateResultReader object will take the results as a string and return a list of PlateResult's objects from the information passed into it. The input may contain multiple types of information for each well, however the PlateResultReader object must consolidate those results into a single number which will be stored in the appropriate well. Ad-hoc information about the plate may be included in the PlateResults object which will be stored with the plate.

## UML Diagram

![Plate Results Diagram](https://github.com/massfords/we99/blob/master/docs/uml/results-uml.png)
