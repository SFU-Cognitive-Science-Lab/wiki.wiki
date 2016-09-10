* Back to [[EyeTrackFeedback]]   Check the [[ORIS2-log]]  Check the [[ORIS3-log]]
* [[Feedback2Log]]



===Log Manager: Marcus===
[[User:Marcus|Marcus]] 14:36, 19 July 2010 (PDT)
This page is getting too big and I've gotten some nifty new results, so I'm creating the Feedback 2 Log....
[[Feedback2Log]]

[[User:Marcus|Marcus]] 11:02, 18 July 2010 (PDT)

Mark & I just had a chat and decided on some todos. I'm putting them on the todo page...
OK, maybe I'm not putting them on the todo page because I can't quite figure out how it works.


{{todo|Feedback - check for relationship between phase 4 optimization and learning speed or success, possibly accuracy on subsequent trial|MarkBlair}}
{{todo|Write a script to swap nans in for correct or incorrect trials in raw gnarly data|Marcus Watson}}
{{todo|Look for relationship between ratio of attention to correct incorrect buttons on early trials and learning speed or success -|Marcus Watson}}

Some other things we want to do:

Check for a relationship between fixation patterns on phase 2 and 4

Is looking at irrelevant button predictive of looking at irrelevant features? If so, does this change with learning?

Look for a pattern of some kind in order of fixations to specific buttons and features...


[[User:Marcus|Marcus]] 21:13, 11 July 2010 (PDT)

Ooooh....

I just decided to check if the difference between relevant and irrelevant fixations on correct/incorrect trials holds up for phase 2, when the subjects are actually making their decision.  It sure does.  
Here's a look at the pre-cp trials, phase 2, correct trials only:

[[images/Phase_2_learners_correct_features.jpg]]


And here's the incorrect trials (sorry, wrong title)


[[images/Phase_2_learners_incorrect_features.jpg]]


Neat, huh?

Sadly, I expect this finding isn't too interesting for the Cog Sci Feedback presentation I'm giving in a month.  Because it's not really feedback-specific.  But it will certainly be a very nice part of a very nice paper...

Another interesting thing I just noticed here - note the difference in fixation durations between correct and incorrect - and this is phase 2, so it can't be a matter of processing the error signal.  Probably doesn't mean more than subjects take less time thinking when they're sure about something, but it's still interesting.


[[User:Marcus|Marcus]] 20:44, 11 July 2010 (PDT)
Did a pile of new analyses - both learners and nonlearners, correct and incorrect trials, 200 trials and for the learners, pre/post CP.  One of the coolest things is that it looks like on incorrect trials, learners are more likely to be fixating the irrelevant feature.  Don't know exactly what that means, but we will have to find out.  I still haven't thought about these in enough depth, but here they are.

Attaching a zip file...

[[Media:Learner_vs._Nonlearner.zip‎]]


Oh yeah, an example call would be:
>> Buttons200Inc= Gnarls('Asset', @SelectSubjects, {'learner'}, @SelectRange, {1, 200, 0}, @RelevantFixationExtractor, {4, 2}, @ExcludeNone, {}, @Binner, {200,'nobintruncateend'})

Obviously "learner" changes to "nonlearner" for the nonlearners.  SelectRange changes to {1, 200, 1} for correct trials.  RelevantFixationExtractor changes to {4, 1} for the features.  In order to split by CP, change SelectRange to SelectCP, {1, 1} for pre-cp correct and {2, 0} for pre-cp incorrect, and change binner to {10, 'PushToEnd'} for the pre-cp trials, and 'PushToStart' for the post-cp trials. 

I made a bunch of changes to Binner to make these calls - see the comments at the beginning of the function, I think it's pretty clearly explained.

I also made a new plotter specifically for the output of RelevantFixationExtractor, an example call is:
>> plotRelevantFixes(ButtonsCPCor, 'ButtonsCPCor', {'Correct Button', 'Incorrect Button', 'Other Buttons'})

ButtonsCPCor is the data output from the extractor, then there is the title and the labels for the legend.

Woohoo!



--[[User:MarkBlair|MarkBlair]] 16:14, 10 July 2010 (PDT)
Attached is the published m-file for some analyses.  

The patterns across the three features look very very similar.  Because there is soooo much data, however, some patterns seem to emerge. 
The histograms at the bottom of the attached analysis (along with within-subjects t-tests) seem to show that blocks of 20 trials where 
* 90% < Acc -  number of fixations Irrel < Rel
*  65% < Acc < 85%  - number of fixations Rel < Irr

These effects are really small (diffs aprox .2 fixations)

Not really sure what to make of this....



[[media:Creates_a_scatter_of_NumberOfFixations_By_Acc_to_stimulus_features.pdf‎]]


--[[User:Marcus|Marcus]] 15:39, 10 July 2010 (PDT)

Same basic idea as below but now not indexed to learning - just the first 250.  Similar patterns emerge

Feature Durations

[[images/Feature_Durations_250.jpg]]


Feature Counts

[[images/Feature_Counts_250.jpg]]


Button Durations - sorry, wrong colour scheme

[[images/Button_Durations_250.jpg]]


Button Counts

[[images/Button_Counts_250.jpg]]


[[User:Marcus|Marcus]] 19:46, 9 July 2010 (PDT)

Here's some cool stuff.  I've taken the minimum number of pre-cp trials (13), and binned the 96 post-cp trials to 13 as well, stuck them together, and taken a look at fixation counts and durations to features and buttons during feedback.  Aren't they pretty?  So far as I can tell, there are meaningful patterns in all of them except durations to features.  
Some editorializing with each

Feature durations - I see nothing here.

[[images/Feature_Durations_13_bins.jpg]] 

Feature counts - Presumably people have figured out feature 1 earliest, so they look at it less than the other two?  Post-cp, the durations to irrelevant become the smallest, because people have figured out that it is irrelevant?
[[images/Feature_Counts_13_bins.jpg]]


Button durations - The duration to the correct button just decreases (and is the smoothest curve, because it's always looked at on almost every trial).  The durations to the other buttons become much more variable post-cp because they generally aren't looked at.  The incorrect button quickly becomes the most important.

[[images/Button_Durations_13_bins.jpg]] 

Button counts - The incorrect button, when it exists, is always looked at pretty much just once.  The correct button just decreases continuously, to just under 1.  The irrelevant buttons just decrease continuously.
[[images/Button_Counts_13bins.jpg]]


[[User:Marcus|Marcus]] 19:54, 16 June 2010 (PDT)

We are back with a vengeance.  We now have the reviewed (but not yet verified) gnarly extractor called RelevantFixationExtractor, which either returns fixations on a given phase to the first relevant, second relevant, and irrelevant features, or to the correct button, incorrect button, and irrelevant button features.  An example call:

Gnarls('Asset', @SelectSubjects, {'learner'}, @SelectRange, {1, 100, 1}, @RelevantFixationExtractor, {4, 1}, @ExcludeNone, {}, @Binner, {100, })

The argument "4" indicates that we are looking at phase 4 (feedback) and "1" indicates that we are looking at features, not buttons.

I haven't done anything too sexy with this yet.  So far, just looked at the first 100 trials for both features and buttons. Here we go:

[[images/Asset_first_100_FB_fixations_to_features.jpg]]


[[images/Asset_first_100_FB_fixations_to_buttons.jpg]]


Notice: people are fixating features way more than buttons (we already knew this).  People don't care about the irrelevant buttons, but at least at this level of resolution there is no indication that they have any interest or knowledge in the relevance of features.  At the start, subjects care more about the category that the stimulus is than about the fact that they got it wrong.  The number of fixations to incorrect buttons never seems to change - it starts at 1 and stays there. Eventually, subjects fixations to correct buttons goes down to the same as incorrect.  

Lots of other analyses pending, obviously.  Right now I'm not sure whether I have issues with the way Gnarly's binner is working, so I'll look at that.



[[User:Marcus|Marcus]] 03:41, 22 April 2010 (PDT)

Haven't done the ANOVA yet, but this looks very much like a replication of one of the results from the Watson & Blair 2008 Cog Sci Society paper...  Although I have to say it looks something like the non-learners are showing the same basic pattern as the learners, just probably to a lesser (and non-significant) extent.  (Pattern being more time spent on FB to incorrect trials.)

[[images/AssetFBFirst10Trials.jpg]]



[[User:Marcus|Marcus]] 07:51, 6 August 2009 (PDT)

Defining criterion points and learning points for ORIS3 and ORIS2 proves to be much more difficult than anticipated. The basic problem: Because subjects do not have perfect discrimination of the stimuli near the category boundaries, they almost never have perfect accuracy even when their accuracy is quite high (unlike, say, Eyetrack3, where accuracy moves from chance to perfect on one trial of a particular category). So it is likely that any criterion based on "x trials correct in a row" will likely be met well after the subject has actually learned the category quite well.  This would not matter too much if we were simply interested in post-learning behaviour, but since we are looking at the learning process as well, it would be nicer if we could identify points that are much closer to being actual learning points.

(Of course this is not how criterion points are typically used in the literature, they are more often used in the sense of "if a subject reaches this point, they must have learned" rather than "this is the point at which the subject learned". But I think for the Optimization paper for Cognition we showed that trying to get this kind of sharpness can be extremely beneficial for understanding.)
At any rate, there are two possible ways around this problem, and I think a combination of the two is in order.  The first is to use a sliding window with a minimum accuracy threshold to find criterion points, rather than a strict number-correct-in-a-row threshold. The second is to ignore trials where the stimuli is very close to the boundary.  Even if we do the latter, subject accuracy doesn't seem to reach 100%, so the sliding window is still necessary - likely subjects are never quite sure about their rules due to the errors they make near the boundaries, and so keep trying to learn on occasion. (actually there might be an interesting comparison with accuracy over the last few dozen trials on stimuli very far from the boundaries and working memory - perhaps low working memory people will actually do better.)

I wrote a script (now reviewed by Michael) called FindSharperBoundaries, which looks for the way in which subjects' accuracies change for stimuli close to the boundary.  For ORIS3, results look nice.  RB subjects whose accuracy over the last 100 trials is >80% actually have very low accuracies for stimuli within 5 of the boundaries, and >90% for stimuli further away.

I suspect the next step is for me to design a sliding window lp finder which ignores stimuli closer than 5 to the boundary, and looks for the first correct trial on which subjects get greater than, say, 80% on that category over the next 10 trials.  Then we run the same kind of analyses we did on the learning points for Eyetrack3 from the optimization paper to make sure that these points are catching something essentially binary.
God I hope that makes sense.  I'd appreciate some feedback.

[[User:Marcus|Marcus]] 07:28, 16 July 2009 (PDT)

After a long and gruelling preparation, we finally began running some analyses in the hope of submitting them to OPAM.  However though these analyses turned up some interesting results, it is not clear exactly how to interpret them without more work.  Basically, there does seem to be a positive correlation between learning speed and time spent on early feedback, especially to incorrect trials.  But this is not completely clear, likely because our choice of criterion is imperfect.  We will be working at this over the next few weeks.  The correlation is positive for both II and RB learners, which suggests that either our assumptions about II are false, or most of our II learners were actually using rules.

The call used to get the results in question was
[iiData, rbData, iiCP, iiNoCP, iiLateCP, iiNoLateCP, rbCP, rbNoCP, rbLateCP, rbNoLateCP] = FixesToFBAnalysis('Oris3', 15, 100)

Then we generated a bunch of giant correlation matrices and looked for connections between variables.



[[User:Marcus|Marcus]] 10:43, 17 June 2009 (PDT)
We are still waiting for those scripts to get finished (i.e. myself and Bill are going through them).  Then analysis will begin!

--[[User:MarkBlair|MarkBlair]] 14:57, 10 June 2009 (PDT)
* We have finished gathering Oris 3 data.  We are working through some scripts before we begin analyses. 


==Early 2009 Data Analysis==
--[[User:KimMeier|KimMeier]] 16:08, 29 January 2009 (PST)
* Just an update. We are redoing analyses.
* Mark Bill Kim and Mike looked at all II people to determine strategy. From Mark: "We determined it by examining their responses for the last hundred trials and determining where the best boundary is to explain their answers. We have high inter-rater reliability on this discrimination. We are going to examine them separately (not excluded) for virtually all analyses, because they will likely show RB effects, even though they were doing a II task."
* Here is a list. These people were in II conditions but clearly relied on a one-dimensional rule to solve. 
2013 
2035 
2037 
2049 
2051 
3003 
3017 
3025 
3037 
3041 
3047 
3053 
3055 
3063 
3065 
* Remember to check for differences between II: implicit strategy vs II: explicit strategy.


FEEDBACK

1 Re do the feedback analyses, just learners.
* stim vs buttons, correct vs incorrect
* across conditions, 200T
* look at both ratio and absolute times
* first 10
* pre-criterion

2 See if anything predicts overall accuracy (include non learners)
* fixation time to C/I, B/S
* RB/II
* first 10, pre-criterion

3 OSPAN
* Predict C/I fix times, B/S
* RB/II as moderator

4 RB/II time spent on corr/incorr buttons? Not sure.

ORIS

1 Re do OSPAN predicting overall ACC (RB/II) with learners only (exclude randoms AND non-learners) (or maybe not non learners after all).
**The interaction is not significant after eliminating all RB strategists, random responders, and <60% people. beta = -.401, t = -.739, p > .05

2 OSPAN, RB/II predicting optimization over whole experiment/in first 10
* Whole experiment: Structure predicts optimization, ospan and interaction do not.
* First 10: Structure, ospan, and interaction are all nonsignificant predictors of optimization.

3 Category structure, CP predicting pre/post CP optimization
----
--[[User:MikeWood|MikeWood]] 11:09, 29 January 2009 (PST)

We had a few different predictions and analyses for Feedback and ORIS. For sanity's sake I'm putting all analyses here on the Feedback wiki page, since we're using the same data for everything. Following is a list of questions and, hopefully, answers!

===Feedback Analysis===
''1. What is the relationship between location, correctness, and condition on fixations during pre-criterion feedback?''

2x2x2 ANOVA. Location (stim vs buttons), correctness (correct vs incorrect trials), and condition (RB vs II). Significant effects were location (F(1,36) = 27.994, p < .001; people looked more at the stimulus than at the buttons), correctness (F(1,36 = 9.879, p < .01; people looked at feedback for longer on incorrect trials than on correct trials), and condition (F(1,36) = 4.424, p < .05; people looked at feedback longer in the rule-based condition than in the information-integration condition). Significant interactions were location*correctness (F(1,36) = 10.195; p < .01; the difference between the time spent looking at stimuli and the time spent looking at buttons was greater on incorrect trials) and, marginally, location*structure (F(1,36) = 4.065; p = .051; the discrepancy between feedback fixation time for rule-based and information-integration category structures is larger for buttons than it is for stimuli).

''2. What is the difference in fixation time spent on the stimulus between early and late learning, incorrect and correct trials, and RB/II structure?''

In a 2x2x2 ANOVA with fix time as the DV, and the three IVs being correctness (incorrect vs correct trials), category structure (RB/II), and learning stage (early vs late – split pre-criterion trials down the middle), only the three main effects are significant. II people spend less time looking at stimulus feedback than RB people (F(1,32) = 4.869, p < .05), everyone spends less time looking at feedback during late learning (F(1,32) = 18.511, p < .001), and everyone looks less at incorrect trials than correct trials (F(1,32) = 6.419, p < .05).

''3. In terms of the incorrect:correct trial stimulus fixation time ratio, can we see a difference in the first 10 trials between learners and nonlearners? Or predict criterion point?''

There is no significant difference between learners and nonlearners, t(62) = 0.296, ns. Among learners, the feedback fixation ratio in the first 10 trials does not predict criterion point, r = -.122, ns. 

Time spent on incorrect trials is not a significant predictor of overall accuracy or optimization. There is no interactive effect with category structure.

''4. Does ospan affect the time spent looking at feedback? Is there an interactive effect with category structure?''

Ospan does not seem to predict the absolute amount of time spent on feedback, regardless of location, learning phase, or the correctness of the trial. Have not yet looked at total time spent for the whole experiment, though – just learners pre-criterion and everyone in the first 10 trials.


===ORIS Analysis===

''1. Does ospan predict accuracy in RB and II conditions?''

Used ordinary least-squares hierarchical multiple regression analyses with dummy coding to represent category structure. Accuracy was the DV; ospan score and structure were entered at the first step, and their interaction at the second. Category structure is a significant predictor of accuracy on its own; B = 0.209, t(67) = 9.201, p < .001. When the interaction term is added, structure is no longer a significant predictor, but the interaction is, B = 0.004, t(66) = 2.179, p < .05. The model as a whole produces an R-square value of .602.

In an information integration category structure, ospan is uncorrelated with accuracy, r = -.028, ns. Under a rule based category structure, ospan score has a strong positive correlation with accuracy; r = .579, p < .001. However, after an outlier (#2032) was removed, the correlation disappeared (.186, ns)

''2. Do ospan and category structure predict optimization over the course of the experiment?''

Waiting on data from Ulric

''3. Does the category structure predict the degree of optimization before and after criterion?''

It was predicted that participants learning an information-integration category structure would begin to optimize before criterion, but would have a final optimization level lower than that of the rule-based category learning participants. To examine this prediction, a 2x2 analysis of variance (ANOVA) was conducted with stage of learning (before criterion, after criterion) as a within-subjects variable and category structure (rule-based, information integration) as a between-subjects variable. The results showed a significant stage-structure interaction, F(1,39) = 11.697, MSE = .043, p < .001. Information-integration participants optimized more before criterion (.46 versus .29) and less after criterion (.72 versus .89) than the rule-based participants did.

It was suggested that this effect may have been due to the point at which criterion performance was achieved for each condition. The rule-based task was easier, meaning that learners in the RB condition generally achieved criterion accuracy earlier than did those in the II condition (M = 28 for RB; 85 for II). If participants gradually optimize over the course of the whole experiment regardless of accuracy, an early criterion point would produce an effect similar to that seen here: lower pre-criterion accuracy and higher post-criterion accuracy.

To account for this possibility, a hierarchical regression analysis was conducted. The difference between pre- and post-criterion optimization scores was regressed first on criterion point, and second on category structure. This allows an examination of the effect of category structure while controlling for criterion point. The effect of structure was rendered barely nonsignificant by this control measure, B = .239, t(38) = 1.874, p = .069.

At each individual stage of learning, structure and criterion point are not significant predictors when used together.

''4. Does RB/II affect optimization ratio in the first 10 trials?''

No. t(67) = -.546, ns.

''5. Does ospan predict optimization?''
Not really. In the regression of mean optimization for the whole experiment on structure and ospan, the interaction term is marginally significant, B = -.014, t(66) = -1.997, p = .05. But looking at each condition individually, ospan is never a significant predictor of optimization. This seems like a weak effect.

In fact, when the one nonlearner outlier from the RB task is removed (2032), the effect disappears entirely. Not even close to marginal.


--[[User:MarkBlair|MarkBlair]] 10:55, 27 January 2009 (PST)Data is now beginning to roll in.  
From Mike's email:
"Here’s the first ORIS analysis. This is just looking at whether we were able to obtain an interactive effect between category structure and ospan score. I’ve eliminated one subject (2030) as a probable random responder – his overall accuracy was an even .50. 

The upshot is that there is a strong effect of category structure (p < .001), a nonsignificant effect of ospan score (p = .064), and an interaction, such that ospan is beneficial for RB but a penalty for II (p = .033). SPSS output follows."

'''Q:Based on my graphing of this data it looks like there is no effect (slightly negative) for Opspan on II.   Did we confirm that the II was significant, or was just the interaction significant? 
'''

Also there is another participant whose overall performance sucks (55% correct over all 200). The regression line doesn't really change when they are removed though. 

==Data Collection==


--[[User:MarkBlair|MarkBlair]] 10:48, 27 January 2009 (PST) 

We collected new data from the 19th to 24th, both Paid and Unpaid.  See the [[ORIS2-log]] for details. 

--[[User:Marcus|Marcus]] 09:57, 20 January 2009 (PST)

I've been playing around with criterion points and learning points.  At the moment am deciding to run with criterion = 12 trials in a row correct and lp = 6 trials in a row of the same category correct.  The data is below.  The criterion was produced by the call: "criterion = findORISCriterion(12)", and the lps by the call "lp = findORISlps(6)".  The table below does not include the actual lps, but rather the difference between them.  This gives us two different measures of the speed of learning: how quickly do S's master the task (criterion), and once S's have mastered part of the task, how long does it take them to master the rest (lpdiff).  

One interesting thing here is that both measures are correlated with category type - the II category structures are slower by both measures.  For criterion, r = -.38, p = .038; for lpdiff, r = .39, p = .03.  (This is after excluding nonlearners - those with criterion = 0.  Interestingly, if you do not do exclude them you lose the correlation with lpdiff, even though all but 1 nonlearner reached both LPs.  This bears thinking about for our analysis of nonlearners...)  

Shit, table messed up.  It's true, trust me...

M

S       Crit    LPDiff  CatStruct (1=II, 2=RB)

2030	0	121	2

2032	0	142	2
3033	0	9	1
2037	0	81	1
2047	0	106	1
2049	0	17	1
2053	0	8	1
2034	1	1	2
2059	1	2	1
6066	2	1	2
2058	3	7	2
2022	5	2	2
2050	5	7	2
2062	5	2	2
2046	6	5	2
2060	8	4	2
2036	13	3	2
2044	13	4	2
2013	15	1	1
2018	15	9	2
6064	15	15	2
2024	18	6	2
2038	24	14	2
2035	26	27	1
2039	26	21	1
2040	30	18	2
2052	33	12	2
2026	44	18	2
2031	49	2	1
2042	51	40	2
2016	57	11	2
2051	67	118	1
2057	87	4	1
2027	91	3	1
2019	98	44	1
2015	122	117	1
2048	167	18	2


--[[User:MarkBlair|MarkBlair]] 22:21, 18 January 2009 (PST) We are slightly behind schedule. The data analysis stuff is taking longer than expected (Big Shock).  We have also decided that we should probably collect more data, so starting Monday 19th we are going to collect for an additional week. This is the start of the term, so we should have no trouble getting more data. We are continuing to write intro stuff, and Mike wrote up a first draft of the methods. 

--[[User:Marcus|Marcus]] 13:54, 9 January 2009 (PST)

We are now planning to write a new FB paper for Cognitive Science Society 2009. The deadline for submission is Feb 1st 2009. This will be a sort of sequel to Watson & Blair 2008. The plan is to make it a Watson, Blair, Wong & Wood 2009. In this paper, we will be looking at differences in feedback processing between rule-based and information integration tasks, and seeing if any of the effects we find correlate with working memory abilities. The data was collected for the ORIS project.

There are several analyses we are currently planning to run. These include:

* 1) The ratio (and absolute numbers) of mean total fixation durations to stimulus features during feedback vs fixations to response buttons during feedback, during all pre-criterion trials.
* 2) Some kind of temporal look at the changes in the ratio of mean total fixation durations to stimulus features during feedback on incorrect vs correct trials. This could be binned into early and late learning (half the pre-criterion trials), but more bins might be prettier.
* 3) A look at the ratio from #2, but only for the first N trials, where N is some small number (it was 10 in the first experiment, but with more subjects we might be able to get it down to 5). Then we do 3 comparisons with this ratio:
** 3a - The ratio during these N trials compared between learners and non-learners.
** 3b - Within learners, get the correlation between this ratio and criterion point.
** 3c - With both learners and non-learners, get the correlation between this ratio and # of LPs. 
* 4) Check for correlations between working memory performance and 1-3. 

Note that all of these analyses will have to be done for both rule-based and information integration stuff. 

--[[User:Uwong|Uwong]] 10:35, 29 October 2008 (PDT)
Ran intra trial counts of number of items fixated on during eyetrack3
* Awaiting feedback from Mark and Markus
* Prepping code to run inter trial comparisons of fixation counts

--[[User:Uwong|Uwong]] 14:45, 17 September 2008 (PDT)
Coded, Gnarly extractor to count the number of items subjects fixate on with their eyes.
*Ran an initial data analysis using the script. 
*Found some bugs and fixed them.

--[[User:Uwong|Uwong]] 13:19, 11 September 2008 (PDT)
The new analyses were run comparing correct vs. incorrect trials, no filter vs. filtering out trials where 2 or less AOIs were fixated on.

Found the following results:
* the fixation filter had the greatest effect on decreasing the fixation time differences on correct trials
* the fixation filter had the largest effect on comparisons involving the feedback phases


--[[User:Uwong|Uwong]] 13:17, 27 August 2008 (PDT)
* Discussed graphs generated. However, results were inconclusive
* Questions:
** Why do the results for categories A1 and A2 seem more pronounced than B1 and B2? The logical truth table for these categories is identical. It may simply be that A1 is a more salient descriptor than the other category labels leading to a focus of effort to learn this one first.
** Applying the filter to remove trials where the subject does not fixate on all 3 AOIs seems to cause correct trial results to hover at a result of fixation differences = 0.5. Statistical chance is 0.61.  What is the significance of 0.5?
* Established a number of other cases to analyze for next week that involve comparing the same phase, next trial.

--[[User:Uwong|Uwong]] 17:53, 20 August 2008 (PDT)
*Generated graphs as per our discussion last day.
*Next step will be to see if we can try and make something of them...

[[User:Marcus|Marcus]] 17:43, 20 August 2008 (PDT)

More scatter plots!  Yay!
There appears to be a good correlation between time spent on fb to incorrect trials during the first ten trials, and trial # on which criterion point was reached:

[[images/CPvsIncFixationsTrials1-10.jpg]]

(Anyone with a CP of 200 is a non-learner).  Drawing a line at about 4000ms pretty nicely separates the learners who learn in less than 50 trials from those who don't.  The call to produce this was:
scatterCPvsIncFixs('Eyetrack3', 4, -1, [1 10])

Unfortunately there's a less pretty correlation between number of LPs reached and time spent on fb to incorrect trials.  Getting all four LPs is correlated with time, but there doesn't seem to be much of a correlation with partial learners:

[[images/LPvsIncFixationsTrials1-10.jpg]]

The call was:
scatterLPvsIncFixs('Eyetrack3', 4, -1, [1 10])


There are various other graphs showing that there does seem to be some correlation between time spent on correct trials and on phase 2 (initial stim presentation) and learning.  But this seems far less than that on incorrect trials during fb.  So this is probably pretty good.




[[User:Marcus|Marcus]] 13:26, 14 August 2008 (PDT)

Here's the scatter plot.  Produced by the call:
ScatterCorrVsIncFixations('Eyetrack3', 4, [1 10])
(I drew the lines by hand)

[[images/ScatterET3CorrVsIncTrials1-10.jpg]]

[[User:Marcus|Marcus]] 10:53, 14 August 2008 (PDT)

We (Mark, Ulric, Marcus) had a meeting yesterday during which we made some short term plans and some long term plans.

In the long term, we think that the next study we will run will involve a comparison of the role of feedback on correct/incorrect trials in information-integration and simple rule-based tasks.  The nice thing about this is that our next study on optimization is a comparison between optimization on these two types of tasks as well, so we get another two-for-one.  The idea is that information-integration may have more of a role for correct trials, as someone (presumably Ashby) found that correct trials were necessary for learning. So the results we found for our task, where attention to feedback on incorrect trials was strongly predictive of learning success, may not be the same on these.

In the short term, we need to find some more results in order to get a journal article out of the presentation/paper we did for the Cognitive Science Society (Watson & Blair 2008).  Ulric and Marcus are on the case.  
*Marcus is going to look through old scripts for something that will make a scatter plot of learners and non learners where one axis is mean fixation time to stim features on correct trials, and the other is incorrect trials, during the first N trials of the experiment.  This should be modified to have two lines - one that best separates the learners from the non-learners according to their mean fixation on incorrect trials, and one that best separates them according to the ratio of their correct/incorrect fixations.

*Ulric is going to modify his script slightly to allow the option of replacing all fixations during phase 4 with NaNs if not all features were fixated.  This might allow us to eliminate "quick-click" results.  The reason for doing this is that our initial results show that the difference between phases 2 and 4 is greater on correct than on incorrect trials, which goes against the (very tentative) idea that hypothesis-changing on incorrect trials ought to lead to greater differences.  It could be, though, that a lot of the greater difference is due to people clicking very quickly through feedback to correct trials, and not fixating anything at all, or just one or two features.  This would automatically produce a large difference between phase 2 and 4.  

We'll see.

--[[User:Uwong|Uwong]] 10:55, 12 August 2008 (PDT)
ComparePhaseFixationsExtractor:
*Fixed a bug. NaNs were included in the results. This is no longer the case.
*Regenerated graphs using the corrected code.

--[[User:Uwong|Uwong]] 09:17, 30 July 2008 (PDT)
ComparePhaseFixationsExtractor:
*Added option to select only correct trials or incorrect trials
*Generated about 30 pre, post criterion graphs for Marcus. The results still don't really look too exciting

--[[User:Uwong|Uwong]] 09:08, 22 July 2008 (PDT)
Feedback/Response phase comparison script progress:
*Test cases were built into the script
**All tests run indicate that the script was running correctly
*Generated a set of graphs for Marcus
**So far the scripts did not indicate any thing of interest
*I think the next step will be to look again at the overall method of analysis and deviate from Marcus' original algorithm if necessary

--[[User:Uwong|Uwong]] 17:41, 9 July 2008 (PDT)
Feedback/Response phase comparison script progress:
*Managed to finish off the feature that allows inter-trial comparisons using the same category
*Started generating graphs.  Marcus looked over a few and thought they look odd
*I am now trying to figure out how to verify what I have done
*Reading the Watson & Blair paper again is probably a good idea

[[User:Ulric Wong|Ulric Wong]] 10:11, 8 July 2008 (PDT)
*Progress so far on the Feedback/Response phase comparison script:
**Marcus' original script has been moved to the Gnarly framework. The script is now DataExtractor called ComparePhaseFixationsExtractor.m
**Ran initial tests to ensure that the results are the same
**Added option for general inter-trial comparisons
***Attempting to finish inter-trial comparisons that allows comparison with other trials in the same category. (eg. Previous trial that also has CRESP = A1)


[[User:MarkBlair|MarkBlair]] 07:19, 4 July 2008 (PDT)
*We are getting back to Feedback (Cog Sci is only 3 weeks away) after working on getting [[EyeTrack]] re-submitted and getting portions of [[Optimization]] written up. 


'''May 14, 2008'''
Gordon, Calen and Marcus have been working on a generic time-series analysis tool, which will be used for this project but also hopefully for others.  We call it Project Gnarly: [[GnarlyLog| Log of Project Gnarly]]

This will allow us to investigate how participants' performance on any arbitrary measure changes over a series of trials, where the number of trials in the series may vary from participant to participant.  For example, we could look at pupil diameter during the response phase on pre-criterion trials.  In this case, the number of trials varies from around 20 to 180.  The subjects' data is binned into the number of bins that is equivalent to the shortest number of trials from any participant (so in the previous example, each subject's data would be binned into about 20 bins).

Our first successful code showed the progression of mean time spent fixating to stimulus features by learners during incorrect and correct trials, over all pre-criterion trials.  It looks very pretty.

Marcus coded a scatter plot tool that relates mean fixation duration to stimulus features during an arbitrary phase, pre-criterion.  It shows a very strong relationship between amount of time spent fixating to stim features during fB on incorrect trials and speed of learning - those who spend more than 3 seconds focussing on stim features during FB to incorrect trials pre-criterion are >95% likely to learn in less than 50 trials!  This is a more nuanced confirmation of results from Halff, Bourne and Strength & Zentall which we discussed in the Watson & Blair 2008 Cognitive Science Society Proceedings paper.  They showed similar results when they manipulated the amount of time subjects spent viewing FB, we show that these effects hold when the amount of time spent is determined by the users themselves.


'''Sometime in April'''
Marcus & Gordon (and maybe Fil) redid all the analyses for Watson & Blair 2008, the scripts have all been placed on the SVN.


'''March 25, 2008'''
Marcus has written a script that finds subjects' learning points for each of the categories independently.  This may be an advantage over our previous analyses, which defined a single learning criterion that essentially treated everything before the subject had learned ALL categories as pre-learning.  The advantages are: 1) this avoids the problem of having some "pre-learning" trials where subjects have actually learned a given category, which should make any pre vs. post learning effects stronger, 2) it increases the number of post-learning trials, which potentially increases the statistical power of our post-learning effects (assuming the results don't increase the variability too much), 3) it allows us to meaningfully define partial learners (who get some but not all categories), which allows for a lot of more sophisticated analyses of learning behaviours, as well as allowing us to distinguish people who are totally out to lunch from those who manage to learn something, 4) it is a necessary step to look at the kinds of hypotheses people are forming about the different categories.

The initial results look nice.  

The next step will be to redo all the analyses from the Blair, Watson, Walshe & Maj 2008 paper and the Watson and Blair 2008 paper using learning points, to see what kind of differences this gives us.  Also, we will be creating some graphs of individual subjects' trials with learning points added, so we can potentially eyeball some new effects.

There were also some errors in the feedback analyses we submitted in Watson & Blair 2008, and we have also slightly altered our fixation algorithms, so Mark is redoing the stats for that paper.

'''March 7, 2008'''
We analyzed eyetracking data from ET2 and ET3. We submitted a paper to the Cognitive Science Society 2008 meeting, but that was before we started logging things properly.  We are currently beginning a re-analysis of all the data.

[[FeedBackLitReview]]

== Feedback Analyses ==

[[GnarlyLog| Log of Project Gnarly]]
**This is a collection of modules which helps streamline the analysis process of Eyetracking data. The end product should be able to do any time series data from eyetracking data even when the time series is of different length for different subjects. The motivation for this is to create a set of scripts which can be used to analyze any eyetracking experiments without having to keep recoding a new script for each analysis. A side benefit is that since everyone is using the same set of scripts, there will be no confusion of where the data came about.


[[ScatterPlots| Log of ScatterPlots Analyses]]
**The ScatterPlots analyses compared the speed of learning (trial at which criterion was reached) or the amount learned (number of learning points reached) vs the mean amount of time spent fixated to stimulus features during feedback either pre-criterion, pre-learning points, or within a specified range of trials.


----

Data were collected under the [[EyeTrack]] Project. See [[EyeTrack2Log]] and [[EyeTrack3Log]].