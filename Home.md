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

The experimental results potions needs to support a variety of input formats and meta data associated with analysis of both the plates and the wells. In the most basic case a well is analyzed into a vector -- represented by the data property in the WellResult. However additional data items could be included as results of the analysis. These could take the form of string literal features, or image files. These can be stored in the relevant properties byteData and features. In addition specific values might need to be excluded due to unreliability. This is handled through the excluded boolean flag.

On the plate level additional information should also be stored within the PlateResult object. For example in some cases details about a machine processing the samples could need to be stored. These may include data points like the make and model of the machine doing the processing, or even the specific serial number of the machine doing the processing. Storage of these types of ad-hoc data items is accommodated through the features map of the PlateResult object.

In order to support a variety of machines, and data input formats new PlateResult objects will be created through a concrete implementation of the PlateResultReader interface. The interface takes a byte[] which could be the contents of a file, data from a url, socket level communication, or pretty much anything. From that an implementation must process that stream of data into a results object which it then returns.

Finally the front end will want to generate processed forms of the result data to present to the users of the system. The front end will want a json object that matches the DataSet object in order to render the data for the end user. In order to customize the results according to user requests the front end will pass in a json object matching the ResultFilter object with a description of how it wants the data normalized (if at all). The PlateFacade object will then process the request into the relevant DataSet object.

## UML Diagram
![Plate Template Diagram](https://github.com/massfords/we99/blob/master/uml/results-uml.png)