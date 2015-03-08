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

# CSV Sample
        # row, col, values, labels measuredAt
        0, 0, 0.0, 0.1, 0.2, A, 2015-01-02T10:20:30.100Z
        0, 0, 0.0, 0.1, 0.2, , 2015-01-02T10:20:30.100Z
        0, 0, 0.0, 0.1, 0.2, , 2015-01-02T10:20:30.100Z
        #
        0, 1, 1.0, ,2015-01-02T10:20:30.100Z
        0, 2, 2.0, ,2015-01-02T10:20:30.100Z
        0, 3, 3.0, ,2015-01-02T10:20:30.100Z
        0, 4, 4.0, ,2015-01-02T10:20:30.100Z
        #
        1, 0, 10.0, ,2015-01-02T10:20:30.100Z
        1, 1, 11.0, ,2015-01-02T10:20:30.100Z
        1, 2, 12.0, ,2015-01-02T10:20:30.100Z
        1, 3, 13.0, ,2015-01-02T10:20:30.100Z
        1, 4, 14.0, ,2015-01-02T10:20:30.100Z

Note: Need to support a label on each sample so the system/user can know how to aggregate the values

# JSON sample
      {
        "wellResults": [
          {
            "coordinate": {
              "row": 0,
              "col": 0
            },
            "samples": [
              {
                "value": 0.0,
                "measuredAt": "2015-01-02T05:20:30.100-05:00",
                "status": "INCLUDED"
              }
            ]
          },
          {
            "coordinate": {
              "row": 1,
              "col": 1
            },
            "samples": [
              {
                "value": 11.0,
                "measuredAt": "2015-01-02T05:20:30.100-05:00",
                "status": "INCLUDED"
              }
            ]
          },
          {
            "coordinate": {
              "row": 0,
              "col": 1
            },
            "samples": [
              {
                "value": 1.0,
                "measuredAt": "2015-01-02T05:20:30.100-05:00",
                "status": "INCLUDED"
              }
            ]
          },
          {
            "coordinate": {
              "row": 1,
              "col": 2
            },
            "samples": [
              {
                "value": 12.0,
                "measuredAt": "2015-01-02T05:20:30.100-05:00",
                "status": "INCLUDED"
              }
            ]
          },
          {
            "coordinate": {
              "row": 0,
              "col": 2
            },
            "samples": [
              {
                "value": 2.0,
                "measuredAt": "2015-01-02T05:20:30.100-05:00",
                "status": "INCLUDED"
              }
            ]
          },
          {
            "coordinate": {
              "row": 1,
              "col": 3
            },
            "samples": [
              {
                "value": 13.0,
                "measuredAt": "2015-01-02T05:20:30.100-05:00",
                "status": "INCLUDED"
              }
            ]
          },
          {
            "coordinate": {
              "row": 0,
              "col": 3
            },
            "samples": [
              {
                "value": 3.0,
                "measuredAt": "2015-01-02T05:20:30.100-05:00",
                "status": "INCLUDED"
              }
            ]
          },
          {
            "coordinate": {
              "row": 1,
              "col": 4
            },
            "samples": [
              {
                "value": 14.0,
                "measuredAt": "2015-01-02T05:20:30.100-05:00",
                "status": "INCLUDED"
              }
            ]
          },
          {
            "coordinate": {
              "row": 0,
              "col": 4
            },
            "samples": [
              {
                "value": 4.0,
                "measuredAt": "2015-01-02T05:20:30.100-05:00",
                "status": "INCLUDED"
              }
            ]
          },
          {
            "coordinate": {
              "row": 1,
              "col": 0
            },
            "samples": [
              {
                "value": 10.0,
                "measuredAt": "2015-01-02T05:20:30.100-05:00",
                "status": "INCLUDED"
              }
            ]
          }
        ]
      }
