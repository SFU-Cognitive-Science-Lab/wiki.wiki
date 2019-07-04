Experiment Notes for Alccc, Alccc2, Alccc3,

# Alccc1 Experiment Notes

{{todo | Lit reviewed a rehder and hoffman paper on the attention effects of supervised vs. inference learning.. | Jordan}}

{{todo | Lit reviewed a paper on the time course of different levels of related information activations.. | Jordan}}



'''''This week:'''''

{{todo | Specify which subjects should be dropped based on the now finish gaze correction script. | Jordan}}

{{todo | Obtain the error terms from an ANOVA to see if the stat should be run. | Jordan}}



'''''Two weeks from now:'''''

{{todo | Maybe lit review Ashby feedback paper and Ballard and Land reinforcement learning paper.  | Jordan}}
* this is not looking so relevant.

{{todo | Analyze differences in error bias between conditions. | Jordan}}


'''''Feel good completion list'''''

{{todo | Explain duration and location eccentricities. Verify dissociation result.  | Jordan}}
* Done, results below.

{{todo | Develop a follow-up based on the results below. | Jordan}}

{{todo |  Produce basic descriptives of the data | Jordan}}

{{todo | Running the experiment | Jordan}}

{{todo | Preliminary data analysis showing optimization | Jordan}}


== Analysis == 

--[[Jordanb | Jordanb]] 19:40, 23 January 2012 (PST)

Just adding some final descriptive plots of the experiment.

[[images/WithinTrialProbsConf.png]]

[[images/WithinTrialProbsCorr.png]]

[[images/TotalTimeFeatures.png]]


--[[Jordanb | Jordanb]] 16:26, 17 January 2012 (PST)

I discovered the issue that was making the fixation durations look very wonky. Evidently the counterbalancing in ePrime wasn't working correctly but recording as if it was. Re-analysis over all the subjects, including the pilot participants, resulted in the following result:

[[images/312-trials.png]]

When the confirmative condition is time-shifted by two blocks to match accuracy the result gets even weaker:

[[images/Timeshifted.png]]

In trying to decide whether or not this is a result worth following up on, it becomes necessary to see what the individuals are doing. If the result is just the effect of a few individuals, this effect may not be worth chasing. To depict this, I created the following heat maps using heatmapMaker.m:

[[images/ConfirmativeHeat.png]]

[[images/CorrectiveHeat.png]]

Taking the mean of the probability of fixating irrelevant over the whole experiment across all individuals and comparing the two conditions there is a significant difference.

Some other interesting results include:

[[images/MeanFixes312.png]]

[[images/CorrAccvsIrr.png]]

[[images/ConfAccvsIrr.png]]

And the graph indicating problems but an appropriate result given the problems:

[[images/FixProbs312.png]]


--[[Jordanb | Jordanb]] 15:57, 10 January 2012 (PST)

Data analysis has started with what could be an interesting result. On first pass it appears as if there is a dissociation between optimization and learning between corrective and confirmative conditions:

[[images/Optandlearn.png]]

[[images/Rts.png]]

[[images/Meanfixes.png]]

[[images/Fixdurations.png]]

There are important qualifications though.

# There is a strong fixation duration bias to location 2.
# Counterbalancing between locations needs to be double checked.
# Outlier fixation duration people need to be potentially removed from the full analysis. 
# An overall triple-checking of the experiment needs to be performed.

==Notes==

--[[Jordanb | Jordanb]] 01:10, 19 October 2011 (PDT)

I ran a preliminary data analysis to make sure I was getting fixations to features correctly. Judging by the fix scatters, optimization and probability to irrelevant patterns everything should be ok.

[[images/Alccc-opt.jpg]]

[[images/IrrelProb.jpg]]

One point of concern was that I had left blocks at 13 instead of 15 so maybe trial number was 312 instead of 260. I corrected this but at some point I need to think about what to do about this mistake.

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

# Alccc3 Experiment Notes

This is an eyetracking study. Runs in booths 3, 5, 7 and 9.
### Resources == *http://cslab.psyc.sfu.ca/wiki/index.php/ParticipantRunningProcedures

# Alccc4 (MUCAL40) Experiment Notes

== Purpose: ==

1. To establish if the spatial interactions of features at close distances result in qualitatively different gaze patterns, and
2. To establish of the distance/size might explain the perseveration effect found in Alccc/Alccc2 by comparing the perseveration of the far features to the close features

# Alccc6 Experiment Notes

Running log can be found [[Alccc6_Log_(Fafac42)]].

The primary investigation here is the use of a unique category structure:

A 000<br>
A 001<br>
A 010<br>
B 011<br>
B 100<br>
C 101<br>
C 110<br>
D 111

The idea here is see what effect on the fixation durations to Feature 1 stimuli there is based on having more or less categories associated with a particular value of it. There's actually quite a few interesting analyses that can be done here:

3 vs 2 vs 1<br>
3 vs 2+2 vs 1<br>
B vs C<br>

The manipulation is simply large features vs. small features. That's it.

Alccc7 Experiment Notes