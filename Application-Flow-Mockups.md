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
Curve fitting will be performed using the standard Hill Equation (four parameter logistic curve). Curve fitting is performed using non-linear regression with the Levenberg-Marquardt algorithm.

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
![Analysis](https://github.com/massfords/we99/blob/master/docs/mockups/ApplicationPages/MockupFiles/AnalysisAndLoadResults.png) 
### Dose Response Curve




![DoseResponse]
(https://github.com/massfords/we99/blob/master/docs/mockups/ApplicationPages/MockupFiles/DoseResponseView.png) 