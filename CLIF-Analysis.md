This is a subset of the [[CLIF Log]] specifically for to-dos/to-dones for data analysis of the IF project.

See also [[CLIF Results]].



= To Do =

* Consider a way to factor our accuracy when looking at an optimization? It was a suggestion presented at the meeting.




= To Done: Instruction Manipulation Version =

--[[CaitlynM | CaitlynM]] 13:09, 5 March 2012 (PST) Food for thought. This stuff remains unverified.

[[images/PFixIrrelAllProj.png | 950px]]


[[images/AccuracyAllProj.png | 950px]]


-- [[CaitlynM | CaitlynM]] 11:15, 5 July 2011 (PDT)

Here are the estimates of feedback accuracy vs. the participants' achieved accuracy for the probabilistic condition and the perfect condition.

[[images/CluPFPerfectInstFBAcc.png | 450px]]

r = 0.77, p<0.001

[[images/CluPFProbInstFBAcc.png | 450px]]

r = 0.55, p=0.01

-- [[CaitlynM | CaitlynM]] 11:15, 5 July 2011 (PDT)
I've also run some quick stats on estimates of feedback accuracy. No difference to report. 

Perfect instruction set median estimate of feedback accuracy is 92.5. Probabilistic instruction set median estimate of feedback accuracy s 90.

Mann-Whitney-Wilcoxan ''U''=254.5, n=44, p=0.371


-- [[CaitlynM | CaitlynM]] 11:45, 4 July 2011 (PDT)

The probability of fixating the irrelevant feature over two blocks.

[[images/PFixOverTimeCLuPF.png]]

-- [[CaitlynM | CaitlynM]] 11:45, 4 July 2011 (PDT)

Here's the accuracy separated into early and late experiment. It's only two blocks because that's a closer comparison to the CLIF blocks that were 120 trials each.

[[images/AccOverTimeCLuPF.png]]

No main effect of condition: F=3.9, p=0.2974
Marginal effect of block: F=9.96, p-0.087

--[[CaitlynM | CaitlynM]] 12:59, 9 June 2011 (PDT)

* Comparisons of accuracy between the follow-up "probabilistic" condition and the original CLIF 100% baseline. These are conceptually the same thing: perfect learning environment preceded by instructions that suggest that the environment could be probabilistic.

[[images/AccuracyComparison.png]]

I ran the Kolmogorov-Smirnov test to see if the distributions are different. It suggests that they are not different, k = 0.1982, p = 0.5688.  Good news. The concern here was that the simplified mapping between the category name and the response might inflate accuracy but we look to be in good shape.



* Probability of fixating irrelevant feature for the two conditions. Haven't run the stats, but it looks like the two conditions are pretty similar. 
[[images/ProbabilityOfFixating.png]]


--[[CaitlynM | CaitlynM]] 14:10, 8 June 2011 (PDT)

* I've been doing some gaze-flaggin'. Doesn't look so great. Selected criterion used for the flagbadgazetrials.m script. Anything with more than 30% of the points dropped in phase two (stimulus presentation) is flagged as a bad gaze trial.

[[images/GazeDropped.png]]


* Some first-step histograms from the follow-up:

[[images/AverageAccuracy.jpg]]

* Mean accuracy for the "perfect" condition = 0.792, SD = .204
* Mean accuracy for the "probabilistic" condition = 0.738, SD = 0.257

* A Kolmogorov-Smirnov test of the distributions: k = 0.2333, p =0.5337 -- no difference between the perfect and probabilistic conditions with respect to average accuracy. 

[[images/FBestimates.jpg]]

* Mean estimate for the "perfect" condition = 83.947, SD = 23.427
* Mean estimate for the "probabilistic" condition = 80.625, SD = 23.281

* A Kolmogorov-Smirnov test of the distributions: k = 0.1404, p = 0.976 -- no difference between the perfect and probabilistic conditions in terms of estimates of feedback accuracy. 

[[images/FBRT.jpg]]


[[images/stimRT.jpg]]



= To Done: Original CLIF =

==Accuracy==

===A Regression with Accuracy as the Dependent Measure===

I've been playing around with regression in R. I'm not sure about the assumptions of the regression, or if I'm tackling logistic regression correctly in general, but here is what I'm left with when I use condition, trial number, and feedback accuracy the trial before as predictors of accuracy:

*Condition, trial number and the condition/trial interaction are all significant predictors of accuracy. Feedback accuracy in the previous trial, and all of its associated interactions, are insignificant predictors of accuracy.

*I can extract this model with a bit more reading, but generally my curiosity about the effect of feedback on subsequent trials has been satisfied. Looks like it doesn't do much with respect to accuracy. I'd like to try to regress the probability of fixating irrelevant features using the same predictors, and then use accuracy as a predictor in that model.

[[CaitlynM | CaitlynM]] 17:27, 7 August 2011 (PDT)

===Accuracy: Average over the experiment for each condition===

As would be expected, we can see the distributions starting to shift up as the conditions provide better feedback. Perhaps we have too few subjects to say much about it, but it almost looks to me like there's an interesting bimodal distribution for participants in the 75% condition.

When we get rid of our random responders (versus our "give-uppers"), I'm interested in tossing these values in SPSS and gathering distribution profiles for the four conditions.



====62.5% Condition====

[[images/AccAll-6.png]]

====75% Condition====

[[images/AccAll-7.png]]

====85% Condition====

[[images/AccAll-8.png]]

====100% Condition====

[[images/AccAll-1.png]]


[[CaitlynM | CaitlynM]] 17:28, 29 November 2010 (PST)

===Accuracy: Last four, two and final blocks===

====All Participants====
Here are our accuracies for the last four, last two and very last blocks. Everyone is included in these three histograms:

[[images/accLast1-All.png]]


[[images/accLast2-All.png]]


[[images/accLast4-All.png]]


[[CaitlynM | CaitlynM]] 12:48, 25 November 2010 (PST)

===='''100% Condition'''====

[[images/AccLast1-1.png | px300]]

[[images/AccLast2-1.png | px300]]

[[images/AccLast4-1.png]]

===='''87.5% Condition'''====

[[images/AccLast1-8.png | px300]]

[[images/AccLast2-8.png | px300]]

[[images/AccLast4-8.png]]


===='''75% Condition'''====

[[images/AccLast1-7.png]]

[[images/AccLast2-7.png]]

[[images/AccLast4-7.png]]


===='''62.5% Condition'''====

[[images/AccLast1-6.png]]

[[images/AccLast2-6.png]]

[[images/AccLast4-6.png]]


[[CaitlynM | CaitlynM]] 13:20, 25 November 2010 (PST)


{todo | Meeting Nov 23}
* Meetings will now be weekly after the lab meeting. 

==Probability of Fixating Irrelevant Features==

Just getting starting on our shift to the probability of fixating irrelevant features (rather than jumping right into optimization for a measure of attentional learning).

Here's a hist of probability of fixating irrelevant features. This includes everyone with more than 70% of their gaze collected overall.

[[images/probFixationIrrelOverall.png]]

[[CaitlynM | CaitlynM]] 17:16, 24 November 2010 (PST)

==Probability of Fixating the Features Through a Trial==
I've been playing about with TrialFixProbTrim0, and the associated plotting tools.

Here are a couple of plots to act as visuals as we think through potential questions to ask with this tool. Right now, the plots are just the average over the whole experiment and the last 120 trials; separated into condition.

===Averaged over the experiment===

[[images/ TrialFixProbTrim0-AllSubsCond62.png | 600px]]

[[images/ TrialFixProbTrim0-AllSubsCond75.png | 600px]]

[[images/ TrialFixProbTrim0-AllSubsCond87.png | 600px]]

[[images/ TrialFixProbTrim0-AllSubsCond100.png | 600px]]


===Averaged over the last 120 trials of the experiment===

[[images/ TrialFixProbTrim0-CLIF-Last120-Cond62Avg.png | 600px]]

[[images/ TrialFixProbTrim0-CLIF-Last120-Cond75Avg.png | 600px]]

[[images/ TrialFixProbTrim0-CLIF-Last120-Cond87Avg.png | 600px]]

[[images/ TrialFixProbTrim0-CLIF-Last120-Cond100Avg.png | 600px]]


==Reaction Times==

I'm about to delve into feedback reaction time stuff... Here's a general look at how feedback looks across the conditions.

[[images/FBRTAllConds.png]]

Next steps here are to look at the feedback reaction times relative to a criterion point, to a learning point (given a particular category), and change in feedback reaction times relative to the elapsed experiment (e.g. at block 1 vs block 14).


[[CaitlynM | CaitlynM]] 14:29, 23 November 2010 (PST)

Here's a look at our stimulus reaction times on the whole. It's not super informative (the average reaction time for all subjects over the whole experiment), but we do see that there aren't any crazy differences as of yet. 

[[images/stimRTAllConds.png]]

[[CaitlynM | CaitlynM]] 14:08, 23 November 2010 (PST)


This is a breakdown of our response times (averaged over the block). The purpose of these plots is to try to identify people who are responding randomly. We need a sense of what's going on for other participants in the same condition. The nice people who honestly tried are cyan. The people who rushed through and are potentially random responders are in red.

[[images/stimRTBlock625.png]]

[[images/stimRTBlock75.png]]

[[images/stimRTBlock875.png]]

[[images/stimRTBlock100.png]]

[[CaitlynM | CaitlynM]] 11:21, 23 November 2010 (PST)

==Criterion Calculations==

{todo | Add possible criterion values and the probability of obtaining them by chance | Caitlyn McColeman}

[[images/criterionChance.png]]

Using the inARow script, we get the following probabilities for obtaining each of the potential criterion values (8-14) by chance in 360 trials:



[[CaitlynM | CaitlynM]] 16:49, 20 November 2010 (PST)

P(8)=0.0040

P(9)=0.0010

P(10)=0.0003

P(11)=0.0001

P(12)= 0.0000

P(13)= 0.0000

P(14)=0.0000

[[CaitlynM | CaitlynM]] 16:48, 20 November 2010 (PST)

==Random Responder Control==
==== Potential Random Responder Identification====

I made a quick change to the random responder detector script. Here are the folks who are identified if you consider only the first two blocks. I've bolded the people from the overall detection script who don't match up with those identified in the first two blocks. These bolded participants are our potential give uppers.

11 Total

        2028    8   
        2037    7
        2038    8
        2045    7
        2049    7
        2057    7
        2068    6
        2116    6
        2124    6
        2253    7
        2453    7

[[CaitlynM | CaitlynM]] 13:58, 30 November 2010 (PST)


todo | Identify random responders via magical Kim's magical script | Caitlyn McColeman
Potential random responders are as follows (readable when you hit "edit" above):

17 Total, 6 Marked as potentially giving up.

'''2002'''	8
2028	6
'''2034'''	8
2037	7
2038	8
'''2043'''	1
2045	7
2049	7
2057	7
2068	6
2116	6
2124	6
'''2137'''	7
'''2144'''	6
'''2156'''	6
2253	7
2453	7

In total, our potential random responders consist of:

100% - 1 

87.5% - 3

75% - 7

62.5% - 6

[[CaitlynM | CaitlynM]] 16:39, 20 November 2010 (PST)

==Change Over Block==
====All Participants====
=====Accuracy=====
Here are our accuracy scores (averaged over block) including every participant on the SQL.

[[images/CLIF_AccOverBlocks-All.png]]


[[CaitlynM | CaitlynM]] 12:48, 17 November 2010 (PST)

=====Optimization=====
Here are our optimization scores (averaged over block), called via Gnarly to exclude folks with poor gaze.

(e.g. opt1 = Gnarls('CLIF', @SelectSubjects, {'1'}, @SelectAllTrials, {}, @OptimizationExtractor, {2, }, @ExcludeSubjects, {'gc', 0.7}, @Binner, {15, });)


[[images/CLIF_OptOverBlocks-All.png]]

It may be interesting to try to identify a point where the four different conditions significantly diverge. For example, we have an early 'split' in the 100% and 62.5% condition, but the divergence is smaller and later between the 75% and 87.5% feedback conditions. Given that the four conditions are all equally different in absolute difference, it would be interesting if the curves or relationships of optimization, accuracy, correctness-of-estimate, etc. are exaggerated  between some of the feedback quality differences while not in others. 

If it's the case that 62.5% - 75% is more different than 75% - 87.5% for more than one measure, we may have some interesting things to say.


[[CaitlynM | CaitlynM]] 17:27, 15 November 2010 (PST)



I added a "badGaze" column to the SQL table. This way, we can have a quick way to exclude subjects in Gnarly and we will still retain all of the behavioral information. It is the last column on CLIFExpLvl.
[[CaitlynM | CaitlynM]] 17:45, 14 November 2010 (PST)

Average optimization of the four feedback conditions:

[[images/OptAllCondsBadGazeOut.png]]

stats =

    gnames: {4x1 cell}
         n: [38 42 40 37]
    source: 'anova1'
     means: [0.2640 0.4116 0.4580 0.6627]
        df: 153
         s: 0.4135

F = 5.95
prob>F = 0.0007

[[CaitlynM | CaitlynM]] 13:40, 9 November 2010 (PST)


Average accuracies of the four feedback conditions:

[[images/AccAllConds.png]]

[[CaitlynM | CaitlynM]] 10:11, 9 November 2010 (PST)

I ran a quick one-way ANOVA on these values which, as would be expected, comes out significant. Follow up question: Does the difference (if one exists) of the optimization scores diverge in lower feedback conditions from the accuracies? It would be evidence of attentional learning in the absence of performance improvement.


stats = 

    gnames: {4x1 cell}
         n: [38 42 40 37]
    source: 'anova1'
     means: [0.3770 0.4956 0.6550 0.7278]
        df: 153
         s: 0.2283

F = 18.21

Prob>F = 3.71886 e-010		




Average accuracy vs. estimate of FB

[[images/ AccEstCLIF.png]]

By October 22

* Exclude dropped subjects (for gaze, blatant random response)
* No one dropped; but a bad gaze list was created.
[[CaitlynM | CaitlynM]] 17:29, 12 October 2010 (PDT)

Average criterion points
* 100% Condition: 54.4
* 87.5% Condition: 105.36
* 75% Condition: 85.35
* 62.5% Condition: 172.88
[[CaitlynM | CaitlynM]] 13:39, 22 October 2010 (PDT)

* Organize the ExpLvl, TrialLvl and GazeLvl data on the server
* Upload to SQL 
[[CaitlynM | CaitlynM]] 13:20, 22 October 2010 (PDT)


* Select a criterion point
** for gaze: 0.7
** for learners/non learners: LP = 8; CP = 9 (just like IF)
[[CaitlynM | CaitlynM]] 14:37, 21 October 2010 (PDT)

Gaze collected:

[[images/GazeHist_AllIncluded.png]]

At a criterion of 0.7, we'd lose 23 participants (14%). At a criterion of 0.75, we'd lose 28 (17%). 



Here is our distribution of accuracies with everyone involved. 

[[images/AccHist_AllIncluded.png]]

In all honesty, the accuracy hist is making me a little nervous.


Here is our distribution of reaction times to phase two (stimulus):


[[images/StimRTHist_AllIncluded.png]]

I think this looks okay.


Here are our phase four reaction times (feedback)


[[images/FBRTHist_AllIncluded.png]]


[[CaitlynM | CaitlynM]] 14:24, 19 October 2010 (PDT)

{todo | After in-lab alpha and beta testing, define the AOIs for fixation level uploads | Caitlyn McColeman}
* AOI definition script updated with the CLIF values.
[[CaitlynM | CaitlynM]] 14:28, 24 September 2010 (PDT)

There is a trial extractor for selecting trials after incorrect feedback to approach some analysis questions. It is called SelectAfterBadFeedback.m, and it will need to be looked over before we use it for anything official or life changing.

[[CaitlynM | CaitlynM]] 16:57, 22 September 2010 (PDT)