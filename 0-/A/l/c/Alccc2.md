for Alccc1 click [[Alccc_Log]]

for Alccc2 Running log click [[Alccc2_Log]]

for Alccc3 click [[Alccc3]]

== Alccc2 - Circular Attentional Learning of Colour Coded Categories (Calccc). ==


This experiment is a follow up to the previously run experiment ALCCC. The goal here is to fix some of the issues with the ALCCC experiment while introducing a few extensions that could make inferences from the experiment more robust. Specifically:

- features will be located on the vertices of a triangle like most of our experiments, with the features being maximally distant from one another while preserving an uninterrupted AOI.

- functional counterbalancing will be fixed.

- depending on the number of participants we get, I may do an ET3 structure manipulation as well, thereby having 4 conditions.

- feedback locations are randomized.

- fixation cross is set to one of three locations between features on the circle.

- feature sizes are 10x10 as opposed to 20x10.

- experiment length is now 16 blocks.

 
Continuous colours are desirable not just because it is a needed extension for the model but also to get a sense of how robust this possible effect is. Previous work by Kantner and Lindsay (2011) has suggested that there should be no effect at all for the ability of corrective feedback to improve recognition memory. If this is true, modifying the category structure so that there are no duplicate stimuli could have the effect of increasing the size of the effect. This might be the case because the effect of feedback is changing patterns with people's attention, not performance. 


== Log ==

--[[Jordanb | Jordanb]] 13:59, 5 June 2012 (PDT)

In experiment 1, the main result was the finding of a delay in optimization in the confirmative condition:

[[images/Alccc1-13bin-312.png]]

In experiment 2, while the data are suggestive, the comparable result, i.e. looking at the first 312 trials, was not significant, p=0.19:

[[images/312-13-alccc2.png]]


This then necessitates an alternative attentional measure, to distinguish between conditions. Even the simple behavioural metrics were too close to be able to distinguish, i.e. mean CP differences, mean LP differences, mean std of LPs. 

Taking the difference of difference waves between optimization and then accuracy of the two conditions looked promising. Currently the result is this. When only looking at individual probability of not fixating an irrelevant feature subtracted from the above chance scaled accuracy, i.e. (acc-0.25)/0.75, then bin shifted to line up the criterion points, there is a mean difference in the post-cp values between conditions, p=0.0049:

[[images/312blockShiftedAcc-Irr.png]]

This again shows that there is a delay in the optimization between conditions that cannot be explained by differences in accuracy.

Up until this point all of the statistical work has been done on the first 312 trials, in 13 bins of 24 trials, in order to stay consistent with the results of experiment 1. A sanity check was performed using the same methodology but over the course of the whole experiment, the result was:

[[images/360-15-Alccc2-Acc-Irr.png]]

but the post CP mean difference was not significant p=0.0674

So, do we need the new measure? What about just taking the post CP differences of the old measure?

[[images/360-15-Alccc2-AccIrr.png]]

The condition is significant, p=1.58X10-21, and interaction is significant, p=0.0479.

--[[Jordanb | Jordanb]] 15:32, 10 April 2012 (PDT)

* Finished rewriting the gaze correction scripts. They were informally looked at by Joe who agreed with the logic but didn't verify them. The corrections are not particular helpful, but do report the direction of the overall shifts. 

* The new data for the corrective only participants run during free for all has been uploaded. Currently uploading the locations and locations, then the gazeExcluders, learners and location3 irrelevant markers (after deciding based on the gaze correction scripts if particular people will be included or excluded).

* Had a typo in the free for all version of alccc2 that mislabeled locationrelevance 1,3,2 as 1,2,3 and 3,1,2 as 2,1,3. This has been corrected in the explvl txt file and the correct version is uploaded.
 


--[[Jordanb | Jordanb]] 14:12, 2 April 2012 (PDT)

After transferring files to the server and attempting to begin a residual analysis that would allow me to make an informed decision about performing statistics on the data a few issues were discovered.

* I had a typo labeling two of the relevance locations.
* About 40% of fixations were indeed dropped to location 3.
* Counterbalancing the relevance ended up assigning all of the location 3 irrelevance conditions to the corrective condition.

Fixing the labeling was not a problem. The fixation drop issue is a bit of a problem though, especially when combined with the fact that it only affected one condition. The plan to remedy this is as follows.

# Write a script to allow the gazecorrection functions to work with Alccc2. COMPLETED.
# Compare the fixation numbers for each location after correction. If comparable, problem solved. If not, proceed to step 3.
# Tighten the AOIs just a little bit. Small changes here produce a lot of lost fixations but hopefully the increased fixations from the correction could offset this.
# Record the direction of the gaze corrections. Drop subjects who were corrected upwards. Check if this balances the location fixations. If not, drop minor down shifts as well.
# If all else fails, exclude the location 3 irrelevant participants and bulk up the corrective condition with more participants running location 1 and 2 irrelevant conditions.

The experiment has been modified and is up on all the computers to reflect this plan. Slots are open for free for all.


== Literature Review ==

'''Can corrective feedback improve recognition memory?''' Justin Kantner and Stpehen Lindsay (2011)


'''Question:''' Does feedback improve recognition memory? Are people better able to recognize trigrams 

'''Method:''' Among a number of different manipulations, the core experiment design was to give people lists of CVC trigrams and see if people are better at recognition if they are given corrective feedback during 2/3 of the test phase. 

'''Results:''' No. No no no.

'''Citation:''' A related literature has looked at whether or not there is feedback effect for recognition (yes/no) memory. There is in fact no effect, which would indicate that feedback is again useful primarily where it can apply meaningfully to selective attention.