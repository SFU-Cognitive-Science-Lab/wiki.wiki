
=CaTS=

* gaze quality

[[images/Gaze.jpg]]

*accuracies
[[images/Untitled.jpg]]

=Following Proposal Format =

--[[CaitlynM | CaitlynM]] 13:32, 29 May 2012 (PDT)
* optimization scores for ALL categories, preliminary & unverified.
[[images/OptimizationCaRS4.png | width=400px]]


==Experiment Three: Salience test==

* MATLAB code SVN: caitlyn/CaRS3/firstFixSalience.m
[[images/FixateFirst.png | thumb | Probability of fixating each feature first]]
[[images/Cars3probfixdiff.jpg]]
* Left: high salience condition; Right: low salience condition

'''Result''' 
* Due to a violation of normality, a Mann Whitney Wilcoxon test was conducted to see if the irrelevant information was fixated more often in the high salient condition in the first ten trials of training
* ''U''=435, ''p''=0.08

==Experiment One: Baseline salience test of experiment features==

===Probability of Fixating Each Feature First===

* MATLAB code SVN: caitlyn/CaRS/fixationOrderSalienceTest.m
[[images/PFixEachFeatFirst.jpg]]
** Takes the proportion of fixating each feature first during the training phase of the experiment

'''Result'''
* No one feature is more likely to be fixated first during the training phase of the experiment
* ''F''(5,115)=1.41, p=0.23. No significant difference found.



===Fixation Durations===
[[images/CaRSFixationDuration.jpg]]
* MATLAB code in SVN: caitlyn/CaRS/salienceTests.m
** Takes the fixation durations for each of the six features during the training phase of the experiment

'''Result'''
* No one feature yields a higher fixation duration during training
* ''F''(5,80)=0.96, p=0.45. No significant difference found







--[[CaitlynM | CaitlynM]] 17:29, 14 May 2012 (PDT)

Via Gnarly lowSal=Gnarls('cars4', @SelectSubjects, {'salienceCode=1','randomresponder=0', ...
    'CP<20'  }, @SelectTrials, trialArgs, @durationExtractor, {22,...
    'sixFeat'}, @ExcludeNone, {}, @Binner, {binz, });
highSal=Gnarls('cars4', @SelectSubjects, {'salienceCode=3','randomresponder=0', ...
    'CP<20'  }, @SelectTrials, trialArgs, @durationExtractor, {22,...
    'sixFeat'}, @ExcludeNone, {}, @Binner, {binz, });

[[images/DurationsCaRS3.png | width=600px]]



--[[CaitlynM | CaitlynM]] 13:08, 12 March 2012 (PDT)

[[images/CaRS2PFixIrrel.jpg | 500px]]

--[[CaitlynM | CaitlynM]] 14:56, 13 March 2012 (PDT)
RTs and accuracies for the whole experiment.

[[images/WholeExp-RTCatA.png | width=400px]]
[[images/WholeExp-AccCatA.png | width=400px]]

--[[CaitlynM | CaitlynM]] 13:25, 16 February 2012 (PST)
When taking into consideration the separation of the relevant features in space, we see an effect of the spatial distance on reaction times and accuracy. Here are the first 40 trials, in eight bins of 5 trials each. 

[[images/ReactionTimesSpatial.png | width=500px]]

[[images/AccuracySpatial.png | width=500px ]]


--[[CaitlynM | CaitlynM]] 16:13, 16 February 2012 (PST)

I thought that considering the distance between the relevant dimensions might help see an effect of similarity if it exists. Nothing was added by considering similarity to the training set here. I'm trusting the effect of similarity less and less each plot I run... (All this stuff needs to be reviewed though). Next step is to look at confirmatory trials only.

[[images/RTwithSimIn.png | width=400px]] [[images/AccwithSimIn.png | width=400px]]

Here are the first forty trials when the category is 'A' - confirmative trials. Consider here that only half of the trials reflected above are confirmatory trials, whereas all of the trials below are confirmatory trials in the first forty trials of the experiment. It's noisy but that is to be expected with so few trials.

[[images/Acc-Spatial-confirmatory.png | width=400px]] [[images/RT-Spatial-confirmatory.png | width=400px]]


--[[CaitlynM | CaitlynM]] 01:01, 18 January 2012 (PST)

[[images/PFixezCaRS.jpg | width=500px]]


--[[CaitlynM | CaitlynM]] 16:16, 16 January 2012 (PST)
I ran a z-transform on the data after I discovered some violations of assumptions for an ANOVA. This is all done via SPSS so take it with a grain of salt, but the interaction (similarity*rule/related) I was looking for comes out after transformation. That being said, this washes out any main effect of similarity.

Without transformation, the p-value of the interaction is .08.

[[images/Screen_Shot_2012-01-16_at_4.09.12_PM.png]]

Saved the data file as ~/Documents/Data/CaRS2/RTs-CorrectCatA.sav on the notebook. Data was pulled via trialRTsSimWithin, specifying 3 bins and category A trials only.


--[[CaitlynM | CaitlynM]] 16:23, 5 January 2012 (PST)

Here are some plots from the trial level. This is the reaction time during the stimulus presentation trial phase. There might be something happening insofar as similarity is concerned during confirmatory trials (lower plot). The trials in which the stimulus is more similar to the training instances result in a consistently slower RT, but I have a feeling that the stats won't see that. There's a violation in the assumption of the homogeneity of variance for the blocks. That being said, it's not really an interesting part of the model so I'm still undecided as to whether or not this is a problem. 



[[images/RTcategoryN_triallvl.jpg | width=500px]]
[[images/RTcategoryA_triallvl.jpg | width=500px]]