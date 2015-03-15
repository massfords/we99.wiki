# Experiment / Plate Sets
![PlateSets](https://github.com/massfords/we99/blob/master/docs/mockups/ApplicationPages/CreateExpPlateSets.png)

# Experiment / Results
![Results](https://github.com/massfords/we99/blob/master/docs/mockups/ApplicationPages/DoseResponseResultsViews.png) 

## Experiment / Results Details
### Loading Results
To Load the result files for your experiments select Load Results from the Available Experiments page.
![MyExperiments](https://github.com/massfords/we99/blob/master/docs/mockups/ApplicationPages/MockupFiles/Experiments.png) 

### Results Load Settings
The scientist needs to select how the results should be normalized for analysis.
The scientist has 3 Options.

**Normalize within plate**

This option will normalize the data for each plate against the controls on each plate. The 0% activation will be the average of the negative controls and the 100% activation will be the positive control average. Normalizations will be conducted as follows


![activation]
(https://github.com/massfords/we99/blob/master/docs/mockups/ApplicationPages/MockupFiles/activation.png)

![inhibition]
(https://github.com/massfords/we99/blob/master/docs/mockups/ApplicationPages/MockupFiles/inhibition.png)

**Normalize over plate set**

This option will normalize the data for all plates against the controls for all plates.The lowest % activation will be the average of the negative controls and the 100% activation will be the positive control average.

**Do not Normalize**

This option will use the raw data uploaded without normalization.The lowest % activation will be the average of the lowest response value and the 100% activation will be the average of the highest response value.

### Curve Fit Parameters
Curve fitting will be performed using the standard Hill Equation (four parameter logistic curve). Using the hill equation we will use non-linear regression with the Levenberg-Marquardt algorithm.

![HillEquation](https://github.com/massfords/we99/blob/master/docs/mockups/ApplicationPages/MockupFiles/HillEquation.png)

**Response** - is the measured response.

**Bottom** - is the minimum response.

**Top** - is the maximum response.

**EC50** - is the concentration at 50% response.

**X** - is the log of the concentration.

**Hill Slope** - is the Hill coefficient. 

The user can select 

**Best Fit** - float all parameters, allows algorithm to automatically fit any value.

**Lock Fit Parameters** - define parameters for Bottom, Top, and Slope


![UpLoadResults](https://github.com/massfords/we99/blob/master/docs/mockups/ApplicationPages/MockupFiles/UploadResults.png) 

### Analysis Page
After the results are loaded the user can access the Analysis Page. From here the user can view experiment heatmaps and dose response curves. A summary of the compound results is also provided.

![Analysis](https://github.com/massfords/we99/blob/master/docs/mockups/ApplicationPages/MockupFiles/AnalysisAndLoadResults.png) 

### Dose Response Curve
When the user selects the Dose Response Link dose response curves for all the compounds in the experiment can be viewed. Thumbnail images of all the compound dose response curves are provided. The user can select a compound to perform further analysis.

The user can "knock out" outlier points by double clicking on the graph to flag the point for "knock out"
The user also has the option to modify the fit parameters. However this will change the fit settings for all curves.

![DoseResponse]
(https://github.com/massfords/we99/blob/master/docs/mockups/ApplicationPages/MockupFiles/DoseResponseView.png) 

### Heat Maps
When the user selects the HeatMaps Link heatmaps for all the plates in the run can be viewed. Thumbnail images of all the plates in the set are available. The user can select a plate and get an editing view. The user can "knock out" wells by double clicking on the well. In addition the Z prime is provided for the plate and also the plate set. A table of the Z scores for the plate against local controls and for the plate against all controls can be obtained from a dropdown. The user can save the changes.

**Z Prime**
The Z’ (Z-prime) statistic is widely used as a measure of assay quality, showing the separation between the distributions of the positive and negative controls. The Z′-factor describes how well separated the positive and negative controls are, and indicates likelihood of false positives or negatives. Values between 0.5 and 1 are excellent, values between 0 and 0.5 may be acceptable, and values less than 0 indicate the assay is unlikely to be usable in a high-throughput context. On the run page we display a Z′-factor for each plate, as well as one for the run as a whole.

![Z Prime](https://github.com/massfords/we99/blob/master/docs/mockups/ApplicationPages/MockupFiles/ZPrime.png) 

**Z Score**

![Z Scire](https://github.com/massfords/we99/blob/master/docs/mockups/ApplicationPages/MockupFiles/ZScore.png) 

![SingleHeatMap]
(https://github.com/massfords/we99/blob/master/docs/mockups/ApplicationPages/MockupFiles/PlateMapSinge.png) 

**All Heat Maps**
The user can select to view all the heat maps as an omni map or as a series of plate maps arranged in a grid.This gives the user a visual compare of all the heatmaps

![OmniMap]
(https://github.com/massfords/we99/blob/master/docs/mockups/ApplicationPages/MockupFiles/PlateMapMultiple.png) 
 