== Learning Visualization ==

Tuesday Oct 13:

I have commented and cleaned up all the fitting and plotting code. It is all ready to be added to the SVN. -JB






*Current and most pressing goal is to figure out which subjects were actually using an II strategy*

LOGS ARE ALSO LOCATED AT:

[[ORIS3-log]]

Thursday Oct 1:


JB 

I wrote two functions today. The first function decides on the learning category of a subject based on the following criteria:
 
"II subjects were chosen based on the accuracy of the II model, the H model and the I model over the last three. trial blocks. Whichever model got 2/3 highest accuracies for these blocks was chosen as the winner. If there was a tie i.e. 1-1-1 then the last model to win was chosen. This same principle was applied if only two blocks could be used because the first trial block was a tie i.e. the accuracy count could only be out of two instead of three."

This produced the following results:

IIsubjects =

1021
1023
1025
1035
1045
1047
1049
1053
1057


RBsubjects =

1005
1015
1017
1029
1031
1033
1037
1039
1041
1063
1065
1071
1073
1075
1077
1081

I have stored the subject data and categorization data in the file IIsubjects.txt on my Desktop.

The second function I wrote today plots the subject responses with the fitted model bounds overlayed. The function generates a movie for every subject that shows the trajectory of the bounds over 72 trial blocks. I have put example movies on my Desktop. The only thing remaining to be done for this visualization is to generate the bounds from the II models fitted points. I need to speak to Bill and Mike about this.

Additionally, it was requested at the lab meeting that I make a note of the ORIS3 log  that is being simultaneously updated by Bill, with information that pertains to this project.

[[ORIS3-log]]




Sept 29:

We demonstrated the superiority of the H model fit on an H model subject over the II model fit. In terms of the goal of the project, this is basically as much as could be hoped for. We now just need to look for those instances where the H model is doing better than the II model and remove the subjects. We will double check this with Mark, but things look very good at this point.


Sept 22:

The II model associates a probability of a particular response through concentric rings of probability focused around the fitted category mean. By taking the Euclidean distance of the stimulus coordinates from every single one of 25X25 sample z points, the response with the highest summation over these points is taken. This says nothing about the difference between an II structure and an RB structure (i.e. this could fit an RB structure just well as an II structure - any category structure with 4 different centers, and exemplars scattered around that center in a normal distribution). Since the normal distribution is used to account for perceptual noise, this model is essentially a prototype model with perceptual noise. After studying the II algorithm in detail we determined that it should be abandoned. 

This leaves us with the H and I models. These models try to fit responses into categories according to noisy decision bounds. A decision bound is not just a line in space, it is a nebula (a normal distribution on that dimension around that point). The closer it is to the center of the nebula the less certain the model is about how it's going to categorize it (i.e. the closer a stimulus is to a bound, the more z cloud points will reach into another response space and thereby mediate the fit score). We are hoping to find out why these models are not fitting our data even though it really should. We shall come up with a more specific plan tomorrow.




We have an II model fit that appears to work but is a little too opaque to be completely confident in. In order to get a better sense of how reliable the data is, I am attempting to pull subjects out that definitely used a rule. This is ongoing, see log below:

Sept 15:

In another attempt to manipulate the performance of the models, I changed the perceptual noise on the II model back to 10000, which is what the program came with, and ran the models overnight. This time it did not yield an infinity which was nice. The fit values increased a lot, but the accuracy fell of the map. 

What next?

*Another meeting with Gordon,Bill and Mike to finish going through the II model and attempt to understand what they are using this seemingly mendacious matrix for.
*An email to Mashby, asking for a bit more clarification. What would be the questions we would ask?

Sept 14:

After going through the II code with Mike we determined several things:

1. using 8 45's parameter fit values to the II model is not necessarily a useful way of using the model. In fact, when plotted, the Mashby parameters appear to form the mean of the II categories. I am currently running the II model again using the mean values of our II models. Fingers crossed. 

2. All the talk about "inverses of cholesky lower triangular matrices" may have been an irritating obfuscation of what amounts to a pretty simple 2 x 2 matrix of an identity matrix multiplied by the perceptual noise scalar. Whoopdee doo. It's not like the matrix ever changes either - it's literally held constant no matter what the parameter and perceptual noise values are set too. Argh! Seriously not cool Mashby.

Sept 11:

I built an H model to test out the accuracy of the H-model fit. It sucked, naturally. This is depressing news. It means that we still have no way of identifying subjects who are using a very plausible rule. Some kind of similarity measure is going to have to be developed between H-model type responses and subject responses.

Sept 9:

After reviewing the model fit data from the normalized category structure it looks like many of the same problems are appearing:

            The II model seems to fit every subject that has a high accuracy, reasonably well.
            The H, I and RB models don't fit anything very well at all.
            
To deal with this, I am in the process of constructing H model data to verify the accuracy of the H model fit. If it fits well, than we can be confident in saying that most subjects DID NOT use a rule to perform the categorization. If it fits badly than we'll need to compare this data with all the subjects in order to see how many of them used a similar rule and can thus be pulled out.

Sept 8:

Re-running model fits with the normalized data obtained by Bill and I on the 4th.

Sept 4:

Button randomization was dealt with be reassigning category labels based on coordinate points. i.e.  if x < y && 90 - x > y then A





Current Structure:

Two classes: plotting, fitting

Working calls at the moment:

h = plotting

h.twoCatVid(2059)

h.fourCatVideo(1005)

f = fitting

f.fourCat(1023)

f.fourCatDataPrep('II')

     Files:
            learnerType.m - calculates the type of learner (RB or II) based on the standard deviation of the length of 4 distributed probes
            planeCrop.m - crops hyperplanes in 3space so they don't overlap eachother in nasty ways
            svmCalc.m - a nifty little file I made that creates a support vector machine to calculate a maxidistant plane in 2space
            fits.m - a modified version of Mashby's modelFitting_goals3.m
            fourCatPrep.m - perpares data for fits.m
            catSwitch.m - small function to switch from A B C D to 1 2 3 4
            learnerType - a temporary way of seeing if a subject is using a rule or not in a two category task
            twoCatVideo - the main file for producing videos of subjects doing 2 category categorization i.e. ORIS2
                        

     3rd Party Files:
            separationPlane.m - a third party script for calculating the optimal plane between two data sets
            Everything in 2CategoryModels and 4CategoryModels


2catVideo Algorithm:

1. Dumps Oris2 Trial data into a matrix. Feature1 Feature2 Feature3 Response CorrectResponse<br>
2. Determine the length of this matrix<br>
3. Set a window size and break the length of the matrix up into windoz sized chunks + a remainder.<br>
4. Calculate the optimal plane through all the data.<br>
5. Plot the all the data points and the plot the optimal plane as an isosurface. This allows you to make the optimal plane distinct but kind of opaque.<br>
6. Iterate through these chunks and the remainder.<br>
7. Calculate the decision bound on each sliding window.<br>



'''Goals.'''

Now:

*create a wiki page for graphing techniques.
*auto assign unique identifiers for n-categories (right now only handles the 2 category case) <== Matlab only has limited identifies though....oi
*Leave ghost planes for previous windows in order to see the progress. <== This is tough without being able to change the color of the planes....colormap changes all planes and ezmesh doesnt easily give up handles for figure objects.<br> 
*Allow this to be done for n dimensional feature composed categories <-- This is tough! PCA? Split windows? <br>
*Turn the code in to a properly abstracted class as opposed to jumbled procedural script. <== Kind of done, but need to rename variables.<br>
*4 Category model fits <== obtained. Optimal bounds will be produced from each of the 6 pairs, creating something like a starfish<br>
*Recode the the General Learning Classifier for II modeling and develop/infer a rule for RB modeling<br>

Future:

*Come up with our own model?<br>
*Test for statistical variance between models and human performance.<br>
*What about learning variance in supposedly cognitively plausible models in different domains? How does their variance compare?<br>
*Feed test trials through a connectionist network during training and model the path of that learning through time. How does it compare to the data we have?<br>
*Could this be done for a structured subsymbolic model? <-- Direction for much farther in the future.

Completed:

*Setup learning visualization skeleton<br>
*implement best fit plane equation<br>
*make it pretty and mesh<br>
*make the points clearly identifiable as A or B or n category<br>
*graph in n trial windows. <br>