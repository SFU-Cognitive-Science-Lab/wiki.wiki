This log is tied to the visualization log.

July 22

We received a bundle of 4 category RB/II categorization model fits from Darryl @ Mashby. These fits are found in the fourCat_models folder on the jordan Desktop. The fits are all run from a main file called modelFitting_goals3.m
I have modified this file to be able to better handle our data. The modified file is modelFitting_goals31.m

Data is taken from Oris2TrlLvl in a script I made called fourcatvis.m which is in the modeling folder on Jordan Desktop. This file has two main functions at the moment. One is to visualize the 4 categories and make sure that manipulations (manipulations like the removal of the irrelevant feature from our data (Mashby used 2 feature (length/orientation) stimuli)) on the data are showing as orthogonal, the other is do things like format data for modelFitting_goals31.m and perform any necessary manipulations before dumping to a file called woot.dat in the Modeling/data folder.

The model fits themselves are strange. Mashby seems to have been working with a kind of signal detection theory. These model fits take a certain amount of perceptual noise with the input. I arbitrarily set this value to 40, which is about the same proportion as Mashby had i.e. 100/250 as opposed to our 40/90. Places in the fmin function and elsewhere that were taking 150 as input values I switched to 45 as this value seemed to be the bound separating different categories. 

Careful:

Do the II categories match up properly with the model fit expectations? I have confirmed they do for RB by adding this into fourcatvis.m

Questions:

Why do some of the model fits suck so bad?
What can we make of the fit measure? These seem values seem to be pretty all over the place.