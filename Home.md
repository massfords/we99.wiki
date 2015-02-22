# Overview
Descriptions and diagrams for the different components of the system.

# Plate Template Model
Users create Experiments. There is a library of Plate Templates to draw from. Some of these Plate Templates may be fully populated with Doses of one or more Compounds or they may be empty. Each Plate Template has a size and shape as specified by its orientation and number of wells. There are only two different orientations and a fixed number of different well counts. 

A Plate is always created from a Plate Template. The Plate will have a reference back to its Plate Template from which it was derived. This may be used for reporting purposes but at the very least, it avoids repeating information like the number of wells. 

While a Plate is derived from a Plate Template, it is possible for users to override the contents of Wells through the Plate Editor. This includes starting with an empty plate or a fully populated one. The orientation and well count on a Plate is fixed. There is no requirement to use all of the wells in a Plate.

## UML Diagram
![Plate Template Diagram](https://github.com/massfords/we99/blob/master/uml/classes.png)

# Plate Editor
A Plate Editor is a graphical tool used by scientists to edit the configuration of a Plate Template or a Plate.

# Experiment Results

The experimental results potions needs to support a variety of input formats and meta data associated with analysis plates. The PlateResultReader object will take the results as a string and return a list of PlateResult's objects from the information passed into it. The input may contain multiple types of information for each well, however the PlateResultReader object must consolidate those results into a single number which will be stored in the appropriate well. Ad-hoc information about the plate may be included in the PlateResults object which will be stored with the plate.

## UML Diagram

![Plate Results Diagram](https://github.com/massfords/we99/blob/master/uml/results-uml.png)