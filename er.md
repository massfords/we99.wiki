#Brief Description of ER Diagram

** NAMES ARE FLEXIBLE, (e.g., 'machine' should probably be renamed) **

# DIAGRAM
![alt tag](http://i.imgur.com/iLvHFqB.jpg)

# EMPLOYEE
EMPLOYEES are assigned to PROJECTS and prepare PLATES.
Project createdate was when the project was started.

# PROJECT
A PROJECT have date from multiple plates and likewise a PLATE can run experiments for multiple PROJECTS (different experiments sharing the same plate but in different wells).

# PLATE, PLATE TYPE, MACHINE, MACHINE TYPE
A plate is identified by its barcode. createdate was when it was first prepared and test date was when it was put into the machine. ASSUME PLATE ONLY GOES INTO 1 MACHINE. The plate is of a specific type created by a manufacturer. Model, material, and dimensional details are in PLATETYPE. Plate type are rectangles with 'wellCol' columns of wells and 'wellRows' rows of wells. Thus, the total number of wells is wellCol x wellRows. Additional dimensions are described in the dimensions field (this can be split if we think it's worthwhile otherwise it will be a string in the form LxWxH.)
A MACHINE runs experiments on the plates. The MACHINE TYPE specifies the classification of machine to help group machines by purpose.

# WELLS, WELL TYPES, SUBSTANCE, WELLSUBSTANCE
Plate consist of many WELLS that each have their own unique Id. They are located by plateId, wellCol, and wellRow. Each well has a WELLTYPE which specifies whether it is experimental, control (+/-), empty, etc.
SUBSTANCES are the mixtures that are put into wells. the WELLSUBSTANCE table helps connects substances to individual wells. A mixture of multiple existing substances are still considered a new substance. Each well is connected to a well substance. along with connecting wells to substances it also tracks the concentration of the substance and the code identifying the substance for the plate. (Alternative code assignments can be considered such as making it specific to a PROJECT/SUBSTANCE combo or making it specific to a SUBSTANCE universally. I assumed the most flexibility). Well and WellSubstance should remain split as they will likely be the largest tables by an order of magnitude.