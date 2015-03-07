# Diagram
![diagram](https://raw.githubusercontent.com/massfords/we99/master/docs/uml/results-uml.png)

# Core Entities

## PlateResult
Models the results for a specific Plate. There are DateTime fields to track when the data was created and last modified. There is also a simple comments field that could be expanded to offer more capable discussion threads.

## WellResult
Models the data gathered from a single Well. Each WellResult has a single Coordinate to identify what Well it represents and supports multiple Samples

## Sample
A single sample of data taken at the specified point in time. A single WellResult could have multiple Samples taken at different times. Another use case is that Samples could represent different types of measurements.

TODO: Need to add a type field on Sample to allow us to determine how different Samples might related. Are the same thing measured at different times or different things measured at different times or possibly different things measured at the same time.