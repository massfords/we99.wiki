#Data Model for the Plate editor

# DIAGRAM
![Plate-Editor UML](http://i.imgur.com/h7SJ7jO.png)
[Full Size](https://camo.githubusercontent.com/b397e7d51c9edd0fb357fb9d027afc66aa80cc12/687474703a2f2f692e696d6775722e636f6d2f6837534a376a4f2e706e67)

# EMPLOYEE
EMPLOYEES are assigned to EXPERIMENTS and prepare PLATES.
Experiment createdate was when the project was started.

# EXPERIMENT
An EXPERIMENT has a createdate and is conducted on multiple plates. Likewise a PLATE can run multiple experiments where different experiments sharing the same plate but in different wells. The WELLS thus identify which experiment they belong to. If you want to know which experiments the plate has, it would be identified through the wells. (If we decide that we want the plates to have quicker access to which experiments they belong to, we can make a direct link between experiment and wells)

# PLATE, PLATE TYPE, APPARATUS, APPARATUS TYPE
A plate is identified by its barcode. Createdate was when it was first prepared and testdate was when it was put into the apparatus. <<ASSUME PLATE ONLY GOES INTO 1 APPARATUS.>> The plate is of a specific type created by a manufacturer. Model, material, and dimensional details are in PLATETYPE. Plate type are rectangles with 'wellCol' columns of wells and 'wellRows' rows of wells. Thus, the total number of wells is wellCol x wellRows. Additional dimensions are described in the dimensions field (this can be split if we think it's worthwhile otherwise it will be a string in the form LxWxH.)
An APPARATUS runs experiments on the plates. The APPARATUS TYPE specifies the classification of APPARATUS to help group apparatuses by purpose.

# WELLS, WELL ADDRESS, WELL TYPES, SUBSTANCE, WELLSUBSTANCE
Plate consist of many WELLS that each have their own unique Id. They are located by plateId, wellCol, and wellRow which is grouped together into a WELL ADDRESS. Each well has a WELLTYPE which specifies whether it is experimental, control (+/-), empty, etc.
SUBSTANCES are the mixtures that are put into wells. the WELLSUBSTANCE table helps connects substances to individual wells. A mixture of multiple existing substances are still considered a new substance. Each well is connected to a well substance. along with connecting wells to substances it also tracks the concentration of the substance and the code identifying the substance for the plate.