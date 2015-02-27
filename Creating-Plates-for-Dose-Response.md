# Process To Create Dose Response Plates
Here are the two possible ways to create dose response plates:

## Method 1 - Multiple Plates different doses of compound

Start with the plate template.
You have a cells filled with Compound labels (A1, A2, B1,B2 etc) could also be (Comp1,Comp2...)

Say we were measuring over 10 different doses:
* Merge the plate template with the compound list.
* First compound on list goes into all the A1 slots, second compound goes into A2 etc.
* Set the initial dose for the compounds.
* Clone the "filled" plate 10 times
* For each plate clone decrease the dose of all compounds by the dilution factor.
* End up with 10 plates with identical compounds - each plate with a different dose of the compounds.

## Method 2 - Multiple doses per plate
Again imaging using 10 different doses of each compound.

Start with the template.
* Compounds represented with labels.
* This time you'd have 10 A1's and 10 A2's etc on a single plate.
* To each label you'd probably need an index to represent the dosage level eg. index 1 through 10 (higher number less dose)
* When you merge the compounds to create a "filled" plate you'd add the compound AND the dose.
* The dose would be related to the index. 
* You could have an initial dose and a dilution factor so that each dose was reduced using the index. Index 1 is initial dose. Index 2 is half the initial dose. Index 3 is a third of the initial dose.

