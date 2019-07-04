= ASSET =

A = Attention Network Test
SS = Symmetry Span Task
ET = Eyetrack3

This project will investigate potential connections between attention scores (alerting, orienting, executive), working memory, and category learning (using eyetracking).

[[ASSET Lit Review]]

# ASSET ManuDraft

= Introduction =

====categorization is important and involves lots of cognitive systems====
Categorization is a core cognitive task that involves accessing information, remembering relationships, focusing on relevant aspects of the stimuli etc. 

====Quick review of Working Memory Span====
Working memory span is seen as a measure of executive attention and has been show to influence the suppression of information not related to the task, goal maintenance, the saccadic planning etc.  <<see the papers by Kane & Engle etc. >>

-Q has anyone looked at the ant vs. wms?   >>Redick (2006) compared ant with OSPAN (I don't know how much this helps) -JT

====Quick Review of ANT====
The ANT as a measure of the three Posner attention networks. Include the Fan stuff, the PBR ANT/task switching paper (Arrington and Yates, 2009). 

====Brief review of WMS & Categorization stuff====

====Why ET3 is a good task====
Describe The ET3 Task - cite findings from this task. 


====Summary of goals and Hypotheses and intro to general methods.====

See [[ASSET Lit Review]]

= Methodology =

ASSET will be analyzed through correlations between the following 3 tasks:

== Attention Network Test ==

A test original proposed by Jin Fan (worked on with Michael Posner). This reaction time task compares the response times of a participant a modified version of an Erikson flanker tasks. The main response is to the direction of a central arrow appearing on the screen after an onset cue. Somethings the arrow is flanked by other arrows in the same direction, or in opposite directions. For more information visit: [http://cslab.psyc.sfu.ca/wiki/index.php/AttentionTests#ANT Attention Test - ANT]

== Symmetry Span ==

This test was originally used by Dr. Engle as a measure of Working Memory Span. Other tests previously used in our lab are the Operation Span task, involving math questions and memorization. Information on Operation Span can be found at: [http://cslab.psyc.sfu.ca/wiki/index.php/RB-vs-II-LitReview#Working_Memory Operation Span - ORIS].

Symmetry Span tasks is of a similar form to the Operation span, but rather than mathematics and memorizing letters - a subject must judge symmetry of an object while remembering a red squares position on a grid.

== Eyetrack 3 ==

Eyetrack 3 was an experiment done in the lab previously. The purpose of incorporating ET3 with the ANT and SS is to find any correlates between them (while double checking our ET3 data is replicable). Eyetrack 3 is a categorization task in which participants must learn specific categories of a cell based on specific stimulus features. For more detail visit: [http://cslab.psyc.sfu.ca/wiki/index.php/EyeTrack#Eye_Track_3 Eyetrack 3]


=Results=

=Experiments=

ASSET: Do the ANT, SymmSpan and ET3 tasks.
*Calculate correlations between tasks

# ASSET Experimenter Notes and Running Logs

ASSET = Attention network test, Symmetry Span, and EyeTrack3

= ToDos Worth ToDoing =

{{todo | Characterize error trials | Kim, Michael Fry}}
* Talk about sensible predictions/differences between the error types (Michael / Kim)
* Add varargins to necessary extractors to recode F1/F2/F3 into F1/OtherRelevant/Irrelevant format (Kim)
* Code a script to get all the data in a big chart (Kim)
* Verify and also help with above (Michael)
{{todo | Review Kim's code | Michael Fry}}
* AbsoluteFixationsExtractor (especially make sure 'recoded' works)
* DistinctFixationsExtractor (especially make sure 'recoded' works)
* DurationProportionExtractor (especially make sure 'recoded' works)
* OptimizationToResponse (same as OptimizationExtractor (which is already verified) but with small change - to response not correct response)
* RTExtractor

= ToDos that are ToDone =
--[[KimMeier | KimMeier]] 11:35, 22 February 2011 (PST) I'm looking at first 7 correct and first 7 incorrect trials (7, because the maximum number of errors made by one subject is 7). Interestingly, while learners generally spend more time during phase 4 on correct trials and on incorrect trials than nonlearners do, the time spent on phase 2 vs phase 4 ''difference'' on correct and incorrect trials is generally the same for learners and nonlearners:

* Mean phase 4 RT in the first 7 correct vs. first 7 incorrect for learners and nonlearners

[[images/ASSETfeedback-RT-First7.png | width=600px]]

* Mean p2-p4 RT difference in the first 7 correct vs. first 7 incorrect for learners and nonlearners

[[images/ASSETfeedback-RTdiff-First7.png | width=600px]]

* Here are some button-related informations. Despite the mean phase 4 RT differences between learners and nonlearners, if you just look at the time they spend on button areas, it appears similar:

[[images/ASSETfeedback-ButtonTime-First7.png | width=600px]]

* Thus, it could be that learners and non learners spend the same amount of time on feedback signals, but less time learning to associate them with actual features. Here's the PROPORTION of phase 4 RT (out of 1) that is spent on button areas:

[[images/ASSETfeedback-ButtonProportion-First7.png | width=600px]]

--[[KimMeier | KimMeier]] 08:43, 21 February 2011 (PST) Mark, Marcus, Michael, and Kim met Wednesday before the reading break. We're going to focus on feedback. I made graphs for each individual, one for correct and one for incorrect trials, reflecting difference scores (phase 2 minus phase 4): fixation counts, duration on each feature, proportion of time on features, and RT. Nothing jumps out at me, maybe in part because correct and incorrect trials are separated on the graphs. I also looked at RT around LPs, and there are of course a lot of nonlearners with NO lps (and a lot of subjects who don't have all four LPs - this is just an initial investigation), but for the ones who do have them here are the mean differences:

[[images/LP-learnersVsNons-RTdiff.png | width=500px]]

Here are the straightforward means for RT during phase 2 and phase 4:

[[images/LP-learnersVsNons-meanRTphase2.png | width=500px]]

[[images/LP-learnersVsNons-meanRT.png | width=500px]]

todo | Meeeeeeeeeeeting | Michael Fry, MarkBlair, Kim, Marcus Watson}}
*Set: Friday, September 24, 10:30 am

todo | Error analysis | Kim}}
* Upload ErrorType column for ASSET.

todo | Compile current ASSET findings for Friday | Michael Fry, Kim}}
*Do it wednesday or thursday - done!
*Kim to add graphs

-- {[[Joe Thompson | Joe Thompson]] 13:42, 28 September 2010 (PDT) 
* Calculate one mean "stability" score per subject.   <-- did
* Test if this score has a relationship with things you might expect to indicate confidence or expertise (CP, optimization, etc).  <--  doesn't
* Log progress at [[images/Fixation Stability]] <--done


--[[KimMeier | KimMeier]] 13:37, 28 September 2010 (PDT) Results of ASSET meeting: Kim and Michael are combining superpowers such that Exp1 = ASSET, Exp 2 = 5to1. Next step: look at errors. We are going to look at the error types in each experiment, and see what kinds of things characterize them. This might lead to a strategy-ish type paper, where we can talk about higher-level strategy stuff, or it might lead to a more low-level eye-movements/access cost/predict errors from eye movements/umm.. thing. Basically, we'll regroup after this. Right now I'm recoding most of the extractors I made during ORIStime (Absolute fixations, distinct fixations, etc.) to collapse features such that the output is recoded as F1, Other relevant feature (I've started calling this R1 and R2, not sure if it'll stick but if you look at my code that's what that means), Irrelevant.

--[[KimMeier | KimMeier]] 08:41, 23 September 2010 (PDT) I'm looking at something to do with responses, but it occurred to me that ASSET's buttons are randomized, so I wanted to have information about the location of the button the subject picked. I added a column called ResponseButtonLocation, created by the script outputResponseButtonLocation.m, the locations are 1:4 such that 1=TL, 2=TR, 3=BL, 4=BR.

--[[KimMeier | KimMeier]] 08:33, 22 September 2010 (PDT) Todo update: [[images/Eyetrack Replication]] is a page that compares ET3, ASSET, 1:1 condition of 5to1, and Hover. It is todone. I am going to run similar error analysis on ASSET as I did with 5to1. I have updated the ASSETTrialLvl with a column called ErrorType. These numbers were generated with outputErrorType('ASSET') which lives in the 5to1 Public folder. We have abandoned looking at individual fixation stability, but are interested in more general scores (eg, one score per subject) to see if they say anything. Joe is doing that in part to learn Matlab. Also todone: I made the todo items more specific!

--[[KimMeier | KimMeier]] 12:06, 23 August 2010 (PDT)
* I am currently looking at errors made in ASSET. I am looking at individual-level stuff, so I made a new page because I don't want to overrun this page with charts. [[images/ASSET Errors]].

--[[KimMeier | KimMeier]] 08:15, 23 August 2010 (PDT) 
* I've written a script that will calculate fixation stability. It is the standard deviation of the Euclidean distances between the gaze points that make up each fixation and the fixation itself. It is a script called calculateFixationSDs and it lives in library/SQLImport. Eventually Gordon will add this to the script that calculates fixations from the gaze data, but for now it is a script that will be run separately. The issue is that I have already applied the fixation offset correction. As I can't use the corrected fixations to calculate distances, I am running the fixationSDs script on the FixLvlBackup. (The ASSETFixLvlBackup table was cleaned so that the five subjects - 1096, 1175, 1281, 1231, 1198 - are no longer on there.) The SDs will be uploaded to the FixLvl.
* I've also written a script that will calculate FeatureXValue relevances for all of the old levelized experiments (new experiments like shssshhhhrrrcif and 5to1 have proper values here). Aaron and I tried to figure out if there was any possible discernible easy-to-extract pattern with regards to the codes and binary values in the stimulus images but we did not see anything simple. So, the script calculates based on.. well, check the script. It's well commented. Currently called ohMyGodWhy.m and living in my individual folder, but I'll give it a less frustrated name and better home soon.. Caitlyn is verifying script. UPDATE: Feature1Value, Feature2Value, and Feature3Value all exist properly in ASSET, Hover, and Eyetrack3 such that 0 0 0 = A1, 0 0 1 = A1, 0 1 0 = A2, etc...
--[[KimMeier | KimMeier]] 10:31, 13 August 2010 (PDT) I'm removing subjects [1096 1175 1281 1231] from the ExpLvl table so we can call nonlearners properly.

--[[AaronAncell | AaronAncell]] 16:09, 3 August 2010 (PDT)todo |  relevant vs irrelevant papers | Aaron Ancell}}
* Sent Mark:
** van der Schoot M, Vasbinder AL, Horsley TM, et al. (2008) The role of two reading strategies in text comprehension: An eye fixation study in primary school children. JOURNAL OF RESEARCH IN READING 31(2), 203-223.
**Kaakinen JK, Hyona J, Keenan JM (2003) How prior knowledge, WMC, and relevance of information affect eye fixations in expository text JEP:LMC 29(3) 447-457.

--[[KimMeier | KimMeier]] 14:06, 3 August 2010 (PDT) I'm redoing the Eyetrack3 analyses for ASSET at [[images/ASSET - Eyetrack Replication]]

--[[KimMeier | KimMeier]] 11:53, 3 August 2010 (PDT) Subject 1198 crashed and doesn't have complete data, shouldn't be on the table. ExpLvl info:
1198  	1  	2  	3  	b  	d  	h  	3  	583.139716261999  	3  	7  	19  	0  	3  	0  	104  	72  	84  	87  	100  	1  	2  	3  	69.5658  	69.1655  	88.3519
Removed her from ExpLvl, TrialLvl, FixLvl, and GazeLvl and adding new RowIDs to these tables.

--[[KimMeier | KimMeier]] 08:46, 3 August 2010 (PDT) As per the oris method, I've looked at different information access strategies. Specifically looking at learners' 96 post-CP trials and whether they tend to check the irrelevant feature (1) or not (0):

 post cp trials : 1-24 25-48 49-72 73-96
  
       0 (don't): 18   40    57    67
       1 (do):    139  117   100   90

Means for each irrelevant square:

 0 28.1667   30.4750   30.8772   31.5075 sym
   63.5255   60.7536   60.7234   58.5241 orient
   34.9718   34.1834   39.7184   37.8564 alert
   99.1181   87.1783   81.9381   82.8565 exec

 1 29.7122   29.2137   28.7700   28.0667 sym
   56.3627   55.9635   55.1664   56.1862 orient
   39.3445   40.4363   38.3443   39.5778 alert
   77.5387   77.5631   78.9154   77.8959 exec

t-test is probably not appropriate here, but the difference between the 67 who don't check irr on last 24 trials (sym:31.51) and the 90 who do check irr on last 24 trials (sym:28.0667) is significant, p = .0016, t(155)=3.21. Given that this is the case, we should expect to see a relationship between optimization scores and sym, but we don't (either checking sym vs 1post-cp optimization bin, or sym vs 4 post-cp optimization bins).
 
--[[KimMeier | KimMeier]] 14:59, 29 July 2010 (PDT) 

[[images/ASSET-MeanPupilMeanAroundLP.png]]

stats: REL and IRR are significantly different from each other. I can't paste the stats at the moment because matlab crashed!


--[[KimMeier | KimMeier]] 07:38, 29 July 2010 (PDT) 
Here's the stat for learner vs nonlearner symmspan score: t(217) = 3.1408, p = .0019. Learner mean: 29.6369 (n = 157, doesn't include subject 1251, who was detected as an outlier, score was 3), nonlearner mean: 26.3175 (n = 63, no outliers).

[[images/Symspanhist.png]]

Correlating accuracy with symm without that outlier, for all subjects, r = .1956 p = .0036. With the outlier, it's still significant, r=.175 p = .0091. Here's the scatter (no outlier):

[[images/Symspanscatter-all.png]]

When you look at the groups separately, there is no symmspan/acc relationship (r = .0178, p=.8 for learners, and r = .078 p = .5 for nonlearners).


I thought of looking at LPs instead of CPs for subjects because first LP *might* be a more nuanced way of measuring learning speed. However, this doesn't have a relationship for anyone. Nonlearners have a marginal relationship for first LP (over half of them have one), r = .2541, p = .078, but that's about it (and it doesn't quite make sense because it means bigger SS, later learning).

--[[KimMeier | KimMeier]] 12:34, 28 July 2010 (PDT)

symmspan and...
 orienting:   r= -.135   p= .0465
 mean accuracy (all trials, 1 bin):   r= .1956   p= .00358
 mean SD (of pupil diameter) on relevant features (all trials, 1 bin):   r= .1342 p= .0483
 mean SD (of pupil diameter) on relevant features (incorrect trials, 1 bin):   r= .1591   p= .0195
 mean SD (of pupil diameter) on irrelevant features (incorrect trials, 1 bin):   r= .1370   p= .0432
 opt on correct (1 bin) minus incorrect (1 bin) trials (difference score):   r= .1461   p= .0307
alerting and...
 subject number:   r= .1699   p = .0118
 IRR minus REL fixation durations on incorrect trials (difference score):   r= .1622   p=.0167
orienting and...
 nothing (aside from symmspan)
exec and...
 mean number of fixations per trial (all trials, 1 bin):   r= -.1348, p= .0479
 mean RT on incorrect trials (1 bin):   r= -.1541   p= .0238
 IRR minus REL mean SD (of pupil diameter) in incorrect trials (difference score):   r= .1594   p= .0196

Data generated using AllASSETSubjectsChart.m, which makes two matrices: chartWithOutliers and chartWithNoOutliers; these are saved in the .mat file called AllASSETSubjectChart.mat. chartWithNoOutliers is just nanOutliers(chartWithOutliers) - I renamed Michael's removeOutliers script because there already was a removeOutliers script somewhere else. (nanOutliers just replaces values that are more than 3SDs different from the mean with NaN). These correlations are using corr('rows', 'pairwise'). There are definitely other correlations coming up but they are not with anything WM-related. Next I'll check out what those are, and I'll also do a feedback-specific thing. Also - the only one I like is the symmspan and mean accuracy correlation.

--[[KimMeier | KimMeier]] 06:59, 27 July 2010 (PDT) We're working to identify random responders. See scatter below from Marcus - no obvious ones when you take the entire experiment. Michael and I tried this on first 50 trials, first 30 trials, and it's just not obvious by RTs who is randomly responding - there are no surprisingly quick people. Then we tried to identify people who were responding at one button location (people who aren't trying might respond by clicking the same button every time) but we didn't detect anyone at all. These hists compare change in RT over the experiment (first vs last for 10, 25, and 50) - as far as I can tell this doesn't easily detect anyone either, and there's no point in throwing away people who don't obviously deserve to be chucked (unless we think of any other ideas!). There are people who clearly don't change much from the beginning to the end of the experiment, but there are also people who get slower, so I don't think this helps much.

[[images/ASSET-RThist-lastminusfirst10.png | width=500px]][[images/ASSET-RThist-lastminusfirst25.png | width=500px]][[images/ASSET-RThist-lastminusfirst50.png | width=500px]]

--[[KimMeier | KimMeier]] 12:50, 26 July 2010 (PDT) Fixation durations to pre-post:

[[images/ASSET-FixationDuration-Phase2-AllTrials-PrePost.png | width=600px]][[images/ASSET-FixationDuration-Phase4-AllTrials-PrePost.png | width=600px]]


[[images/ASSET-FixationDuration-Phase2-CorrectTrials-PrePost.png | width=600px]][[images/ASSET-FixationDuration-Phase4-CorrectTrials-PrePost.png | width=600px]]


[[images/ASSET-FixationDuration-Phase2-IncorrectTrials-PrePost.png | width=600px]][[images/ASSET-FixationDuration-Phase4-IncorrectTrials-PrePost.png | width=600px]]


--[[KimMeier | KimMeier]] 10:16, 26 July 2010 (PDT) Those four crazy people with less than reasonable OVERALL accuracy: 1096-9, 1175-9, 1218-5, 1231-7. Given that the table is stripped of people with bad gaze data, it may be more common, but that's what we found. Ran through the experiment with one of those subject numbers and it is recording properly. Checking tendencies (proportions not percentage):

Subject 1096 (0 correct trials) tends to respond Bs (half each B1/B2) to A1 and A2 (never an A), responses A2 to B1, and responds A1 to B2 stims.
 A1: A1 0%,     A2 0.02%,  B1 0.51%,  B2 0.47%
 A2: A1 0%,     A2 0%,     B1 0.52%,  B2 0.48%
 B1: A1 0.1%,   A2 0.86%,  B1 0%,     B2 0.04%
 B2: A1 1%,     A2 0%,     B1 0%,     B2 0%
 
Subject 1175 (0 correct trials) tends to respond B2 to A1, B1 to A2, and As (half each A1/A2) to B1 and B2 (never a B).
 A1: A1 0%,     A2 0.041%, B1 0%,     B2 0.96%
 A2: A1 0.041%, A2 0%,     B1 0.96%,  B2 0%
 B1: A1 0.49%,  A2 0.51%,  B1 0%,     B2 0%
 B2: A1 0.5%,   A2 0.5%,   B1 0%,     B2 0%
 
Subject 1218 (1 correct trial) tends to respond B1 to A1 and A2, and A2 to B1 and B2.
 A1: A1 0%,     A2 0%,     B1 0.88%,  B2 0.12%
 A2: A1 0%,     A2 0%,     B1 0.88%,  B2 0.12%
 B1: A1 0.02%,  A2 0.96%,  B1 0.02%,  B2 0%
 B2: A1 0.22%,  A2 0.76%,  B1 0.02%,  B2 0%
 
Subject 1231 (11 correct trials) tends to respond randomlyish.
 A1: A1 0.061%, A2 0.041%, B1 0.47%,  B2 0.43%
 A2: A1 0.12%,  A2 0.1%,   B1 0.36%,  B2 0.42%
 B1: A1 0.54%,  A2 0.33%,  B1 0.062%, B2 0.062%
 B2: A1 0.76%,  A2 0.2%,   B1 0.04%,  B2 0%

[[Marcus | Marcus]] 22:33, 25 July 2010 (PDT)
Here's a scatter of acc vs phase 2 rts for all subjects.  Obviously, we have some random responders, but it's not entirely clear what the cutoff should be.

[[images/Acc_vs_RT.jpg]]




--[[KimMeier | KimMeier]] 11:47, 23 July 2010 (PDT) As per Marcus request, here is the same information but also for correct and incorrect trials. Similar information, but a different pattern, is up at [[images/5to1 Data Analysis#Fixation Durations]]


[[images/ASSET-FixationDuration-Phase2-AllTrials-4blocks.png | width=600px]][[images/ASSET-FixationDuration-Phase4-AllTrials-4blocks.png | width=600px]]


[[images/ASSET-FixationDuration-Phase2-CorrectTrials-4blocks.png | width=600px]][[images/ASSET-FixationDuration-Phase4-CorrectTrials-4blocks.png | width=600px]]


[[images/ASSET-FixationDuration-Phase2-IncorrectTrials-4blocks.png | width=600px]][[images/ASSET-FixationDuration-Phase4-IncorrectTrials-4blocks.png | width=600px]]

--[[KimMeier | KimMeier]] 14:48, 21 July 2010 (PDT) I just did a script for equal/unequal condition in 5to1 and it was super easy to adapt for ASSET. Fixation durations for stimulus phase and feedback phase. I used CP>0 for learners and CP is NULL for nonlearners, so I might not be excluding subjects I'm supposed to exclude:

[[images/ASSET-FixationDuration-Phase2-4blocks.png | width=750px]]
 learner REL means = 301.1850  301.9707  289.8481  282.2694
 learner IRR means = 303.6426  273.6153  241.8500  232.2585
                 p =   0.5220    0.0000    0.0000    0.0000

 nonlearner REL means = 275.7219  274.8157  266.6028  260.5193
 nonlearner IRR means =  278.6364  270.7138  262.6011  245.7896
                    p =   0.4342    0.4900    0.4969    0.0183

 learn vs nonlearn REL p =  0.0137    0.0139    0.0470    0.0526
 learn vs nonlearn IRR p =  0.0297    0.7812    0.0266    0.2224
And for the feedback phase:
[[images/ASSET-FixationDuration-Phase4-4blocks.png | width=750px]]
 learner REL means = 284.1443  259.9883  236.6255  224.1083
 learner IRR means = 289.3265  249.1776  213.3157  207.4980
                 p =   0.0605    0.0401    0.0000    0.0005

 nonlearner REL means = 253.3104  224.1184  220.8404  214.7389
 nonlearner IRR means = 252.6656  224.3779  210.1517  211.0709
                    p = 0.8657    0.9585    0.0633    0.4084

 learn vs nonlearn REL p =  0.0004    0.0003    0.0758    0.2923
 learn vs nonlearn IRR p =  0.0000    0.0171    0.7401    0.7121
Given that feedback's significant differences are at the beginning of the experiment, this kind of implies that nonlearners are not spending enough time on features..

--[[KimMeier | KimMeier]] 12:25, 21 July 2010 (PDT) I uploaded ASSET's new X,Y fixations and new Locations and new funcRelevances. The old information is on ASSETFixLvlBackup. The new information was generated using a window of 41 (see [[images/Fixation Offset Tools]] if you need more info about that). I did not exclude any subjects -- the correction was applied to everyone.

--[[MarkBlair | MarkBlair]] 09:18, 20 July 2010 (PDT)
* Continuing work on the script for basic analysis.  
* Some interesting patterns are developing, though none with ANT or SYMSPAN. 
* I've identified more subjects that may need to be excluded for oulying scores on Excutive and Orienting (Alerting outliers have already been removed. 

--[[Michael | Michael]] 14:17, 12 July 2010 (PDT) todo | Verify Michael's scripts | Gordon Pang}}
*Done, "looks right"
*Removed 1222

--[[KimMeier | KimMeier]] 10:09, 8 July 2010 (PDT) I made some scatters for ASSET subjects (fixations during trialphase=1) and emailed the problematic people below to Gordon and Michael. Here's an example, subject 1016: 

[[images/FixationScatter-ASSET-1016.png | width=600px]]

And an example for a really bad shifter:

[[images/FixationScatter-ASSET-1195.png | width=600px]]

--[[GordonPang | GordonPang]] 18:45, 6 July 2010 (PDT)
The following subject might have their gazes shifted:

1016 1038 1039 1152 1171 1178 1179 1181 1195 1198 1248 1261 1283 1288

The following subjects could bear looking at:

1001 1019 1090 1124 1176 1206 1214 1214 1262

Will check up on those later. Help would be appreciated.

Note: I have only looked at learners. There will most likely be more in nonlearners

--[[KimMeier | KimMeier]] 13:25, 6 July 2010 (PDT)
* I added these columns: Location1Relevance, Location2Relevance, Location3Relevance so that Gordon can paste features in TrialViewer easier (ASSET is special). Also adding Location1Feature Location2Feature Location3Feature - in 5to1 and SIF, these are c (cell) s (stick) e (eye). In ASSET they are the same really, but because they are different resolutions, they are going to be given new names so that they grab different files. These new names are b (blob) h (hotdog) d (disc). I just realized that the 5to1/SIF features might conflict with ORIS features which are o (orientation) w (warp) s (size) and the s might conflict, I'm not sure where to log this concern..

--[[Michael | Michael]] 12:56, 5 July 2010 (PDT) 
*Gordon says Marcus' feedback script has been verified. 
*The bad gaze subjects have been deleted from the tables. This resulted in -10 people, 8 of which were learners.
*Subject 1016 is under review - looks likely to be fixation location errors.

--[[Michael | Michael]] 14:02, 28 June 2010 (PDT) 
*Figure out whats up with 1016
**Gaze collected is 95%, LPs and CP correct, Optimization script seems to be working correctly, the fixations just aren't mapped to relevant locations.

--[[Michael | Michael]] 13:47, 28 June 2010 (PDT)
*The following subjects were found to have bad gaze data using a new findBadSubjects.m script i've commited to the svn
**1036 1040 1097 1105 1127 1133 1232 1235 1246 1274


--[[Michael | Michael]] 11:40, 22 June 2010 (PDT)
*We now have a new CreateASSETDataChart.m on the SVN which produces a chart with the rows: 
   [subject symmSpanScore alerting orienting executive ANTErrors CP preLPOpt
    postLPOpt numOfFixations OPA1 OPA2 OPB1 OPB2 OPA OPB LPA1-OPA1 LPA2-OPA2
    OPB1-LPB1 OPB2-LPB2]

--[[Michael | Michael]] 13:14, 21 June 2010 (PDT)todo | Add columns into master ASSET data analysis file | Michael Fry}}
*Added OPA1 OPA2 OPB1 OPB2 OPA OPB numOfFix
*Note:The following is the percentage of non reached OPs for the OPA1...OPB above
             OPA1-NR   OPA2-NR   OPB1-NR   OPB2-NR   OPA-NR     OPB-NR 
             0.4431    0.4371    0.4551    0.4611    0.3473     0.3473
   NR=not reached

--[[MarkBlair | MarkBlair]] 20:03, 19 June 2010 (PDT)
*Posted also in [[images/ASSET_Lit_Review]] along with pdf of report
*Summary of the data clustering paper by Scott yang ( the math student that Paul Tupper hooked us up with.
Scott performed two types of clustering. 1. He cluster subjects based on reaction times over the course of the experiment. 2. He identified common patterns of fixation sequences. Both of these types of cluster used several steps of data porocessing, but neither were unreasonable.
He used kmeans and hierarchical clustering to do the RTs. Finding several interesting patterns, such as a cluster of participants that spent a long time at the beginning but ended up the fastest group, and another cluster that didn't speed up at all. 
He also found interesting eye gaze patterns. The most common pattern was to look at a single feature, but the next most common pattern was to look back and forth between two features, while another pattern was to look at evereything.  
Scott mentioned using kolmogorov complexity as a measure that would require minimal processing because it did not need to compare sequences of the same length. 
Take home: data mining tools can be of real value when investigating large quantities of high demensional data. We should, in the long term, investigate these tools.

A
[[Michael | Michael]]
*Met Mark, working on getting additional columns in asset data file

[[Michael | Michael]] 15:05, 4 June 2010 (PDT)
*Fixed FuncRelevance for Marcus to run feedback

--[[Michael | Michael]] 09:22, 18 May 2010 (PDT)todo | Get new ANT numbers after clarification from Fan | Michael Fry}}
*Numbers up and ready

--[[Michael | Michael]] 00:06, 15 April 2010 (PDT)todo | Check ANT results from other papers | Michael Fry}}
*April 12
*Talk to people who been doing ANT article reviews

--[[Michael | Michael]] 00:06, 15 April 2010 (PDT)todo | ANT manual checking | Michael Fry}}
*April 12
*ANT measures double check
*hand-check with some computational help

--[[Michael | Michael]] 13:35, 9 April 2010 (PDT)
*Received email from Fan, correct ANTanalysis script - differences need be calculated across flanker types, not all RTs in a cue condition
*Ready to rerun soon

--[[Michael | Michael]] 13:55, 8 April 2010 (PDT) 
*Emailed Jin Fan to clarify ANT value calculations
*Threw up previous data results
*cycled through checking data by hand, its clean, waiting on email from Fan to ensure correctness

--[[MarkBlair | MarkBlair]] 13:59, 29 March 2010 (PDT) I reran (hoping for an different result?) the correlations for the v.1 table ([subject ssTotal alerting orienting conflict CP averagePreLPOpt averagePostLPOpt]). 

The code is published in html on the SVN: Public/projects/ASSET/html/AssetDataAnalysis.html

Basically, three unfortunate things: 
1.  all three ANT measures are correlated. 
2.  Symm span is not significantly correlated with ANT Conflict p = .058, which, by all theoretical accounts it should be. 
3. None of the individual difference scores - ANTs and SymSplan are related to performance variables in the categorization task. 

Next step: 

We need to look at a wider range of variables in the task. 


--[[GordonPang | GordonPang]] 11:14, 29 March 2010 (PDT)
*CPs =findCPs('ASSET', 25)
**Already done
*Location = fixToAOIs([x y], 'ASSET')  <--where [x y] are columns from sql ASSETFixLvl
**tested, not verified due to insufficient math background
*LPs = findASSETLps(6, 'ASSET')
**file not found

*SelectSubject, selectAroundLP, optimizationExtractor, Binner
**Working as intended

--[[TaylorClarke | TaylorClarke]] 23:06m 22, March 2010 (PDT)todo | Get the following articles | Taylor Clarke}}

These ones and more are linked in [[Eye-Tracking: Applications and Research]].

Siegle, G. J., Granholm, E., Ingram, R. E., & Matt, G. E. (2001). Pupillary and reaction time measures of sustained 
processing of negative information in depression. Biological Psychiatry, 49(7), 624–636.

Takahasi, K., Nakayama, M., and Shimizu, Y. (2000). The response of eye-movement and pupil size to audio instruction
while viewing a moving target.Proceedings of ETRA 2000, Florida, USA, November 6-8

Cowan, N., Elliott, E. M., Saults, J. S., Morey, C. C., Mattox, S., Hismjatullina, A., et al. (2005). On the capacity
of attention: Its estimation and its role in working memory and cognitive aptitudes. Cognitive Psychology, 51,
42–100.

On Labspace: Beatty, J. (1982). Task-evoked pupillary responses, processing load, and the structure of processing resources.
Psychological Bulletin, 91, 276–292. - REVIEWED April 12, 2010


--[[Michael | Michael]] 17:32, 18 March 2010 (PDT)todo | Update SVN | Michael Fry}}
*NOW!


--[[Michael | Michael]] 13:48, 18 March 2010 (PDT) todo | overview double checking of SymmSpan and CP/LP numbers | Michael Fry}}
*done

--[[Michael | Michael]] 15:15, 2 March 2010 (PST)  | Send out symmSpan files and instructions to double check ANTExpLvl data | Michael Fry}}
*do it!


--[[Michael | Michael]] 12:38, 5 February 2010 (PST) | Data analysis | Michael Fry}}
*fix rowID errors & optimization script, Bill fixed TrialPhase, data ready to analyze!

--[[Michael | Michael]] 12:38, 5 February 2010 (PST) | Basic LPOptimization, ANT, SymmSpan chart |  Michael Fry}}
*Note: Some learners reached LPs before 6 exposures, thus such LPs not averaged for optimization
*File: CreateASSETChart.m

= Data Analysis =


= New stuff in FB log =
I put up a graph showing a possible replication of the main result from the Watson & Blair Cog Scit 2008 paper. 


= PreLP Optimization thoughts = 
[[Marcus | Marcus]] 16:24, 14 April 2010 (PDT)


OK, some exciting analysis results...

After Kim (@#$@#!!!) checked out her results for 5to1, we were a little concerned because she seems to have found that in that experiment, subjects are getting significant optimization in the 6 pre-LP trials (and having checked out her data, she seems to be right).  This contradicts our finding in the Blair Watson & Meier Cognition 2009 paper, in which subjects show no optimization in these trials.

So I redid those analyses for Asset, since it is identical to the experiment used in the Cognition paper (the 5to1 study uses slightly different stimuli - smaller and higher-resolution - and different controls - gamepad instead of mouse).  Asset basically gives us a more trustworthy version of the data from the Cognition paper, since it has 167 learners instead of 20.

Results are very similar to the Cognition paper.  Pre-LP optimization IS significantly higher than 0 if we only look at the average of the 6 trials pre-lp. (mean = .054, t = 2.8, p = .0057).  However this appears to be strictly due to the 3 trials immediately pre-LP.  If we take ALL pre-LP trials, not just a max of 6 per category, then the mean is not significantly different from 0.

My interpretation: our definition of LPs does capture an essentially all-or-nothing sudden moment of learning for the Asset/Eyetrack3 type of category structure, but it is not absolutely perfect. That is, some people have learned before they get 6 in a row of their category correct (they make a stupid mistake, or whatever).  

Cool stuff which supports this: histograms, motherfucker!

There are 167 learners in Asset, almost all of them have at least 1 LP with 6 pre-lp trials of that category, and some of them will have all 4. So the total number of pre-LP trials (within 6 of the LP) is 167*n*6, where n > 1 and n < 4 (haven't bothered to figure out what the total is). Now, we take the distributions of optimizations across all these trials.  Here it is for trial -6 (6 trials before the LP):

[[images/Opt_Histogram_LP-6.jpg]]


And here it is LP-2:

[[images/Opt_Histogram_LP-2.jpg]]


And here it is at the LP:

[[images/Opt_Histogram_LP-0.jpg]]


Two trials after:

[[images/Opt_Histogram_LP+2.jpg]]


Six Trials after:

[[images/Opt_Histogram_LP+6.jpg]]


What does this mean?  Well, there is clearly a bimodal distribution in all of these: some people have perfect optimization, everyone else does not.  The number of people who get perfect increases steadily as we get closer to LP, and continues to increase afterwards.  These people I would interpret as having learned (see below for how to check this).

The other distribution appears to be centered around 0 pre-LP, and then at LP starts getting negatively skewed, and this skewing increases steadily.  Hmmmm...

Tests we need to do here: see who is getting those perfect optimizations. See if getting a perfect optimization once is correlated with getting it again, and with accuracy on that trial.  Then look at the non-perfect optimizations, and see whether individual scores are correlated across trials - if I get .7 on trial LP-6, do I also get around .7 on trial LP-2?  If not, that suggests that the normal distribution is completely random noise.

Also: Pre-CP optimization is correlated with Pre-CP accuracy, but Pre-LP optimization (across all the trials, not just the 6 prior to the LP) is not correlated with Pre-LP accuracy.  So once you start getting perfect, you start getting high optimization, and since CP includes a lot of post-learning trials, that is reflected in the correlation. The Pre-LP measure cuts out (a lot of) those trials, and shows that there really isn't much of a correlation between attentional allocations and success pre-learning.


== Weird Fixation Level Business ==
*Marcus says: We have weird weird fixation durations. Some of them last from 10-180000 seconds long....
*Bill says: I agree, it is messed up, please spell "probably" correctly. Plus did you check the gaze Lvl?
*Michael says: Yes, it is messed up. I just checked the gaze level, it is not messed up. The crazy length durations happen on trials that have total length of around 6 seconds (for the entire trial)
*Bill says: I will look into it. There appears to be some weird happenings going on between trialPhase fixation tables
*Michael says: Yes, this is very strange. Perhaps Gordon should look into it, like the trial-viewer he was supposed to do 2 months ago...

== New and Old Result Comparisons ==

  ANT means: 
              ''from sql call: [x y z] = mysqlcheck('select alertingANT, orientingANT, executiveANT from assetexplvl where cp>0')''
  
              Alerting    Orienting    Executive
        Avg   41.4        54.4         78.4
        SD    39          30           42

  Jin Fan Original Numbers:
  
             Alerting    Orienting    Executive   
        Avg  47          51           84           
        SD   18          21           25


  PostCPOptimization binned to 4:
  Bin 1        Bin 2         Bin 3       Bin 4
  0.35218      0.44148       0.4741      0.50546

  ET3 Comparison of postCPOpt binned to 4:
  Bin 1        Bin 2         Bin 3       Bin 4
  0.31                                   0.51

--[[Michael | Michael]] 14:44, 7 April 2010 (PDT)


= Previous Research Analyses = 

*Correlate all networks - others found no correlation
*
== Jin Fan et al. (2001)  Assessing the heritability of attentional networks ==

'''Goal:''' Check heritability of attentional networks for monozygote twins (MZ) and dizygote twins (DZ). MZ subjects n=26, DZ subjects n=26.

              Alerting    Orienting    Executive    ReactionTime
    MZ   Avg  42          60           71           482 
         SD   16          14           25           50 
 
    DZ   Avg  38          52           90           513
         SD   15          19           38           78
 
    Combine   40          56           80           498
         SD   16          17           34           67

--[[Michael | Michael]] 14:44, 7 April 2010 (PDT)

== Jin Fan et al. (2002) Test ing t he Efficiency and Independence of Attentional Networks ==

'''Goal:''' Examine the ANT (First time) and respective networks. Subjects n=40.

             Alerting    Orienting    Executive   
        Avg  47          51           84           
        SD   18          21           25


    Reaction times:   
             NoCue    CentreCue    DoubleCue  CorrCue
    
    Cong     530      490          479        446
    Incong   605      585          574        515
    Neutral  529      483          472        442

'''Note:''' Posner 2007 Research on Attention Networks as a Model for the Integration of Psychological Science citing these numbers

--[[Michael | Michael]] 14:44, 7 April 2010 (PDT)

==Hussain, F., Wood, S. (2009). Modelling the Efficiencies and Interactions of Attentional Networks==

'''Goal:''' Effectiveness of ACT-R 6.0 in comparison to ACT-R 5.0 and human subjects.

'''ACT-R 5.0'''

          Alerting    Orienting    Executive   
        Avg  60          40           92           

    Reaction times:   
             NoCue    CentreCue    DoubleCue  CorrCue
    
    Cong     526      486          466        441
    Incong   621      580          562        522
    Neutral  527      487          467        441

'''ACT-R 6.0'''

          Alerting    Orienting    Executive   
        Avg  60          38           92           

    Reaction times:   
             NoCue    CentreCue    DoubleCue  CorrCue
    
    Cong     521      483          459        441
    Incong   592      557          531        527
    Neutral  520      482          464        441

'''Modeling Alzheimer's'''

          Alerting    Orienting    Executive   
      Human  40          91           155           
      Model  46          69           119


    Reaction times:   
             NoCue-H  Uncued-H  Cued-H    Alert-H   NoCue-M  Uncued-M   Cued-M   Alert-M
    
    Cong     851       817      729       761       947      982        889      958
    Incong   545       545      488       520       680      680        599      614
    

= Data Analysis Preparation (Setting up SQL) =

--[[Michael | Michael]] 14:44, 7 April 2010 (PDT)
*'''Will be eliminated for outlying ANT scores:''' 1222, 1279, 1065, and 1120


--[[Michael | Michael]] 15:41, 22 January 2010 (PST)
*Fixed the RowID for all tables, also figured out how to work with changes to optimization. Currently waiting on a TrialPhase column for ASSETFixLvl (need help from bill) and then we're good to go!

--[[Michael | Michael]] 18:03, 19 January 2010 (PST)
*After deleting subjects, RowID is no longer auto_incremented correctly, error must be troubleshot before continuing. Moreover, the Optimization script is not working correclty, it also must be fixed.


--[[Michael | Michael]] 11:22, 11 January 2010 (PST)
*Added CP (findCPS.m) and whether subjects were 120hz (hand made from log) to ASSETExpLvl

--[[Michael | Michael]] 13:45, 7 January 2010 (PST)
*Ran FixToAOI on ASSETFixLvl, added Location Column to ASSETFixLvl

--[[Michael | Michael]] 20:03, 4 January 2010 (PST)
*Bill set up the GazeLvl, using GazelvlImport and the gaze data provided
*Ran levelizetable to get a fixation table
*Did ANT analysis (used e-data aid + matlab files in folder) to get ANT information (text file in folder with instructions)
*Collect 'SymmSpanAccErrorTotal	SymmspanScore	SymmSpanTotal	SymmSpanSpeedErrorTotal	SymmSpanErrorTotal' for SymmSpan Columns using data-aid
*Combined ANT and SymmSpan information for an EXPLvl, imported onto SQL
*Added locationAorB, LocationA1orA2, LocationB1orB2 to ASSETExpLvl
*Still to do: Create TrialLvl, and add location & FuncRel to ASSETFixLvl




== Data Pruning and Clean-up ==

*The following had poor gaze data: 1036 1040 1097 1105 1127 1133 1232 1235 1246 1274

* The following subjects were deleted from analysis due to crashes, recording errors, confusings, and failure to follow directions: 1003, 1008, 1009, 1012, 1014, 1015, 1021, 1022, 1026, 1027, 1028, 1058, 1064, 1076, 1077, 1079, 1081, 1094, 1103, 1134, 1146, 1168, 1182, 1187, 1203, 1225, 1229, 1253, 1286, 1293


* The following subjects were recorded at 120 Hz:


* The following should be noted:
** Funny ANT Numbers: Alerting: 1222 Orienting: 1195 Executive: 1279, 1231, 1120, 1096, and 1065
** Upon data upload, 1103 and 1165 had no ANT scores (No E-data file, perhaps crash?)
** Upon data upload, 1174 had no ET file (crashed), 1173 had missing gazeFile
** Logged as lots of eye calibration screen: 1004, 1017
** Different experiment order: 1011
** Wrong booth number input: 1029
** Might have put wrong number for ANT: 1035
** Different booths: 1039 (3: ANT SS, 7: ET) 1075 (7: ANT SS 9: ET) 1120 (5: ANT SS 7: ET) 1122 (7: ANT SS 5: ET) 1130 (9: ANT SS 7: ET)
** File is missing, not included in analysis: 1055 1174
** File subject number typoes: 1060 1199 1289
** There were two 1066 subjects. We deleted one that was recorded in booth 9 on the 19th because we could not identify the subject.
** Ate a hamburger: 1110 
** Booth 5's ANT 1228 should be deleted, but Booth 9 is fine.

--[[Michael | Michael]] 16:58, 19 January 2010 (PST)
*Deleted subjects: 1002	1004	1032	1046	1048	1052	1053	1067	1080	1083	1084	1085	1121	1123	1156	1158	1167	1183	1188	1201	1230	1236	1242	1265	1289 for either having a SymmSpanTotal=0 or AverageReactionTimeANT=0 (caused by too many errors)

== Original Check on September 30th for Learnings - any participant with an average length of trials not equal to 99 ==

'''Conclusion:''' 13 non-learners in 42 non-crashers

 Subject		Trial Mean
 1001	Mean Trial	118.00
 1002	Mean Trial	99.00
 1003	Mean Trial	99.00
 1004	Mean Trial	111.00
 1005	Mean Trial	99.00
 1006	Mean Trial	77.50
 1007	Mean Trial	99.00
 1010	Mean Trial	74.00
 1011	Mean Trial	81.50
 1013	Mean Trial	81.00
 1016	Mean Trial	83.50
 1017	Mean Trial	85.50
 1018	Mean Trial	71.00
 1019	Mean Trial	130.50
 1020	Mean Trial	99.00
 1021	Mean Trial	64.00
 1023	Mean Trial	91.00
 1024	Mean Trial	129.50
 1025	Mean Trial	83.50
 1027	Mean Trial	79.50
 1028	Mean Trial	99.00
 1029	Mean Trial	63.00
 1030	Mean Trial	99.00
 1031	Mean Trial	69.00
 1032	Mean Trial	84.00
 1033	Mean Trial	122.00
 1034	Mean Trial	99.00
 1035	Mean Trial	99.00
 1036	Mean Trial	99.00
 1037	Mean Trial	87.00
 1038	Mean Trial	96.50
 1039	Mean Trial	100.50
 1040	Mean Trial	95.00
 1041	Mean Trial	110.50
 1042	Mean Trial	73.00
 1043	Mean Trial	99.00
 1044	Mean Trial	99.00
 1045	Mean Trial	95.00
 1046	Mean Trial	71.50
 1047	Mean Trial	99.00
 1048	Mean Trial	82.50


= The Real Deal =
Refer to ASSET Running procedures: [http://cslab.psyc.sfu.ca/wiki/index.php/ParticipantRunningProcedures#Instructions_for_running_ASSET ASSET running log]

Data Entry Blank Template: 
*S#-B# - Sex, vision. ANT: (,) SymmSpan: (,) ET3: (,)  Total time: . XX.


'''Dec 4'''
*1296-9 - Female, glasses. ANT: (15) SymmSpan: (10) ET3: (28)  Total time: 1.16. TC.
*1295-7 - Male, neither. ANT: (14) SymmSpan: (9) ET3: (25)  Total time: 1.12. TC.
*1294-5 - Female, glasses. ANT: (14) SymmSpan: (9) ET3: (22)  Total time: 1.06. TC.
*1293-9 -F, g. ANT (-) SS (13) ET3 (56) total: - .LL
**'''Note:''' Did not finished ANT because she accidentally pressed space bar-which exited the program and gave an error (she exited error, so I couldn't write down #). 
*1292-7 -F, n. ANT (22) SS (12) ET3 (44) total: 1h 18min. LL.
*1291-5 -M, n. ANT (23) SS (10) ET3 (38) total: 1h 11min. LL 

'''Dec 3'''
*1290-9 - Female, Neither. ANT: (22) SymmSpan: (10) ET3: (24)  Total time: 1.06. TC.
*1289-7 - Female, Neither. ANT: (23) SymmSpan: (12) ET3: (30)  Total time: 1.13. TC.
*1288-5 - Female, Neither. ANT: (35) SymmSpan: (14) ET3: (1.07)  Total time: 2.04. TC.
*1287-9 - Female, glasses. ANT: (12:12,12:36) SymmSpan: (12:42,12:52) ET3: (1:00,1:29)  Total time: 1h17,. SR.
*1286-7 - Female, glasses. ANT: (12:08,12:29) SymmSpan: (12:35,12:46) ET3: (12:55,1:27)  Total time: 1h19m. SR.
**'''Note:''' Subject had an exam and had to leave early so did not finish
*1285-5 - Male, neither. ANT: (12:01,12:24) SymmSpan: (12:31,12:41) ET3: (12:49,1:34)  Total time: 1h35m. SR.
*1284-9 - Female, Neither. ANT: (10:30, 10:52) SymmSpan: (10:52, 11:04) ET3: (11:13, 11:38) Total time: 58m. MF
*1283-7 - Female, Glasses. ANT: (10:29, 10:51) SymmSpan: (10:51, 11:03) ET3: (11:10, 11:37) Total time: 61m. MF
*1282-5 - Female, Neither. ANT: (10:28, 10:50) SymmSpan: (10:50, 11:03) ET3: (11:08, 11:33) Total time: 60m. MF



'''Dec 2'''
*1281-5 - Male  - Contacts - 3:28, 3:51. 3:51 - 4:04. 4:13 - 4:43. (TT 1:15) - JB
*1280-7 - Female - Glasses - 3:30, 3:56. 3:56 - 4:08. 4:15 - 4:52 (TT 1:22) - JB
*1279-9 - Female - 3:18, 3:42. 3:42 - 3:51, 3:56 -4:27 (TT 1:09) - JB  

*1278-5 - Female, neither. ANT (1:03,1:25 = 22m) SymmSpan: (1:26,1:36 = 10m) ET3 (1:46,2:08 = 22m)  Total time: 1h05m. AB.
**'''Note:''' ANT said that subject "1277-5" already existed, so I put in "1278-5" instead.
**'''Note:''' ClearView error: "could not get enough eyetracking data", so I moved her to booth 7... which still seemed to have problems recording data from the lower right corner.
*1276-9 - female, neither. ANT (11:32, 11:55) SymmSpan: (11:55, 12:06) ET3 (12:11, 12:35)  Total time: 1h02m. AA.
*1275-7 - female, glasses. ANT (11:32, 11:54) SymmSpan: (11:54, 12:03) ET3 (12:08, 12:39)  Total time: 1h07m. AA.
*1274 - 5 - Female - Contacts 10:01-10:25, 10:26- 10:39, 10:44 - 11:34   JB
*1273-9. F, n. ANT (8:39, 9:02) SS (9:03, 9:12) ET3 (9:18, 9:37) total: 58min. LL
*1272-7. F, n. ANT (8:31, 8:56) SS (8:57, 9:10) ET3 (9:15, 9:44) total: 1h13min. LL
*1271-5. M, n. ANT (8:31, 8:54) SS (8:55, 9:06) ET3 (9:13. 9:47) total: 1h17min. LL
*1270-9. F. none ANT (23) SS (11) ET (7:50, 8:37) Note: Big Brother told me that this subject moved around a lot. KM
*1269-5. M none ANT (24) SS (11) ET (25) KM

'''December 1'''
*1268-5 - Male, neither. ANT (4:01,4:24 = 23m) SymmSpan: (4:25,4:34 = 9m) ET3 (4:45,5:02 = 17m)  Total time: 1h01m. AB.
*1267-7 - Male, contact. ANT (3:56,4:19 = 23m) SymmSpan: (4:20,4:31 = 11m) ET3 (4:41,5:39 = 58m)  Total time: 1h43m. AB.
*1266-9 - Female, neither. ANT (3:54,4:17 = 23m) SymmSpan: (4:18,4:29 = 11m) ET3 (4:36,5:32 = 56m)  Total time: 1h38m. AB.
*1265-9 - male,   glasses. ANT (2:33,2:54=21m) SymmSpan: (2:55,3:06=11m) ET3 (3:10,3:48=38m)  Total time: 1h15m. AA.
*1264-7 - male,   glasses. ANT (2:33,2:56=23m) SymmSpan: (2:56,3:06=10m) ET3 (3:13,3:49=36m)  Total time: 1h16m. AA.
*1263-5 - female, neither. ANT (2:33,2:55=22m) SymmSpan: (2:55,3:09=14m) ET3 (3:15,3:59=44m)  Total time: 1h26m. AA.
*1262-7 - Female, neither. ANT (12:57,1:23=26m) SymmSpan: (1:24,1:35=11m) ET3 (1:42,2:16=34m)  Total time: 1h19m. MJW.
*1261-9 - Female, neither. ANT (12:55,1:18=23m) SymmSpan: (1:19,1:29=10m) ET3 (1:35,2:11=36m)  Total time: 1h16m. MJW.
*1260-5 - Female, neither. ANT (12:54,1:17=23m) SymmSpan: (1:18,1:27=9m) ET3 (1:33,2:10=37m)  Total time: 1h16m. MJW.
*1259-9 - Male, neither. ANT (11:33,11:57=24m) SymmSpan: (11:58,12:08=10m) ET3 (12:15,12:45=30m)  Total time: 1h12m. MJW.
*1258-7 - Male, glasses. ANT (11:27,11:48=19m) SymmSpan: (11:49,11:55=6m) ET3 (12:01,12:22=21m)  Total time: 55m. MJW.
*1257-5 - Male, glasses. ANT (11:30,11:51=21m) SymmSpan: (11:52,11:59=7m) ET3 (12:04,12:26=22m)  Total time: 56m. MJW.
**Crashed on part 1, restarted about 2 minutes in. It was just an unresponsive blank screen.

'''November 30'''
*1256-5 - Female, glasses. ANT (5:00,5:23 = 23m) SymmSpan: (5:24,5:37 = 13m) ET3 (5:49,6:24 = 35m)  Total time: 1h24m. AB.
*1255-9 - Female, contacts. ANT (4:57,5:22 = 25m) SymmSpan: (5:23,5:37 = 14m) ET3 (5:45,6:30 = 45m)  Total time: 1h33m. AB.
*1254-7 - Male, glasses. ANT (4:52,5:15 = 23m) SymmSpan: (5:16,5:26 = 10m) ET3 (5:37,6:10 = 33m)  Total time: 1h18m. AB.
**'''Note:''' Subject complained that SymmSpan was very confusing and that he misunderstood the instructions
*1253-9 - Male, contacts. ANT (3:45,4:07 = 22m) SymmSpan: (4:08,4:16 = 8m) ET3 (4:26,4:48 = 22m)  Total time: 1h3m. AB.
**'''Note:''' ET3 Crashed 22 minutes in: (Error Script 5)
*1252-7 - Male, neither. ANT (3:36,3:59 = 23m) SymmSpan: (3:59,4:11 = 12m) ET3 (4:20,4:45 = 25m)  Total time: 1h9m. AB.
**'''Note:''' Subject said he had done an experiment like ET3 ("with the cells") before in a previous semester.
**'''Note:''' Subject complained about being "so drowsy" at the end of ANT
*1251-5 - Male, glasses. ANT (3:28,3:55 = 27m) SymmSpan: (3:56,4:08 = 12m) ET3 (4:17,4:57 = 40m)  Total time: 1h29m. AB.
*1250-7 - Female, contacts. ANT (23) SymmSpan: (8) ET3 (25)  Total time: 1.06. TC.
*1249-5 - Male, neither. ANT (29) SymmSpan: (8) ET3 (27)  Total time: 1.11. TC.
*1248-7 - Female, contacts. ANT (12:32,12:55) SymmSpan: (1:00,1:08) ET3 (1:16,1:34)  Total time: 1:02. SR.
**'''Note:''' Was rather fast, can we check if she did it correctly?
*1247-5 - Female, contacts. ANT (12:32,12:55) SymmSpan: (1:00,1:12) ET3 (1:28,1:49)  Total time: 1:17. SR.
**'''Note:''' Eye tracker crashed during the training phase, it was on 60hz, so I just restarted the program

'''November 27'''
*1246-9 - Female, contacts. ANT (22) SymmSpan: (13) ET3 (49)  Total time: 1.33. TC.
*1245-7 - Female, contacts. ANT (22) SymmSpan: (11) ET3 (36)  Total time: 1.19. TC.
*1244-5 - Male, neither. ANT (22) SymmSpan: (10) ET3 (49)  Total time: 1.30. TC.

*1243-9 - F, neither. ANT (26) SS (11) ET3 (29) Total: . 1h 6minLL. 
*1242-9 - F, neither. ANT (27) SS (15) ET3 (27) Total: . 1h 9minLL. 
*1241-9 - M, neither. ANT (23) SS (12) ET3 (28) Total: . 1h 3minLL. 
*1240-9 - M, glasses. ANT (23) SS (11) ET3 (28) Total: . 1h 2minLL. 
*1239-7 - F, contacts. ANT (23) SS (12) ET3 (35) Total: 1h10min. LL. 
*1238-5 - M, neither. ANT (22) SS (12) ET3 (37) Total: 1h11min. LL.


'''November 26'''
*1237-9 - Female, contacts. ANT (27) SymmSpan: (13) ET3 (42)  Total time: 1.31. TC.
*1236-7 - Male, glasses. ANT (22) SymmSpan: (9) ET3 (21)  Total time: .59. TC.
*1235-5 - Male, neither. ANT (22) SymmSpan: (12) ET3 (38)  Total time: 1.16. TC.
*1234-9, F, neither ANT: (12:08,12:31) SymmSpan: (12:36,12:48) ET3 (12:55,1:32)  Total time: 1:24. SR.
**'''Note:''' Started participant on ANT in booth 3 because a previous P was running over time. I moved her to 9 for the other 2 parts
*1233-7, F, neither, ANT: (12:01,12:26) SymmSpan: (12:32,12:45) ET3 (12:52,1:30)  Total time: 1:29. SR.
*1232-5, F, neither ANT: (12:00, 12:22) SymmSpan: (12:30,12:40) ET3 (12:46,1:32)  Total time: 1:32. SR.
*1231-7, F, ANT: (10:35, 11:00), SymmSpan: (11:01, 11:12), ET3: (11:17, ), Total time: . MF
*1230-9, F, ANT: (10:32, 10:55), SymmSpan: (10:56, 11:12), ET3: (11:21, 11:52), Total time: . MF
*1228-5, M, ANT: (10:31, 10:53), SymmSpan: (10:54, 11:04), ET3: (11:09, N/A), Total time: N/A. MF
**'''Note:'''The previous entries were not in the correct order, So booth 5s ANT on subject 1228 should be switch to 1229
**'''Note:'''The experiment stopped working - he said he bumped the table rather hard and it caused the screen to go black - couldn't finish

'''November 25'''
*1228-9,F, contacts. 3:33-3:57. 3:57-4:06. 4:12-4:45  TT: 1:12
*1227-7,F, glasses. 3:32-3:57. 3:57-4:06. 4:14-4:37   TT: 1:05
*1226-5,F, contacts. 3:31-3:57. 3:57-4:07. 4:17-4:46 TT: 1:15
*1225-9 - Female, neither. ANT (1:04,1:26 = 22m) SymmSpan: (1:26,1:38) ET3 (1:47,2:21 = 34m)  Total time: 1h17m. AB.
**'''Note:''' She didn't notice that she was getting feedback. Had to leave at 2:20 before finishing ET3 to go write a midterm.
*1224-7 - Male, glasses. ANT (1:01,1:25 = 24m) SymmSpan: (1:26,1:36 = 10m) ET3 (1:44,2:29 = 45m)  Total time: 1h28m. AB.
*1223-5 - Male, neither. ANT (12:59,1:22 = 23m) SymmSpan: (1:23,1:33 = 10m) ET3 (1:40,2:16 = 36m)  Total time: 1h17m. AB.
*1222-9 - female, neither.  ANT (11:35, 11:59) SymmSpan: (12:00, 12:11) ET3 (12:21, 12:52)  Total time: 1h17m. AA.
*1221-7 - female, neither.  ANT (11:35, 11:59) SymmSpan: (12:00, 12:10) ET3 (12:18, 12:50)  Total time: 1h15m. AA.
*1220-5 - female, contacts. ANT (11:35, 11:58) SymmSpan: (11:58, 12:09) ET3 (12:15, 12:53)  Total time: 1h18m. AA.
*1219-7: F, glasses. ANT (23) SS (10) ET3 (46) LL/MJW/KM
*1218-5: F, none. ANT (24) SS (9) ET3 (23) LL/MJW
*1217-9: M, none. ANT (23) SS (10) ET3 (31) Total time: 1h10min. LL.
*1216-7: F, none. ANT (23) SS (11) ET3 (29) Total time: 1h10min. LL.
*1215-5: F, glasses. ANT (21) SS (10) ET3 (28) Total time: 1h5min. LL.
**Loud drilling outside the room (subjects around are 1214 ET; 1215 ANT) and when 1216 in SS/ET3 and 1217 in ANT/ET3
*1214-7: M, contacts. ANT (23) SS (13) ET: (34) KM
**Participant is crabby, has been up since 3am, doesn't seem to be able to follow instructions very well. Got scolded for using cell phone during ANT.
*1213-5: F, none. ANT: (23) SS (10) ET (21) KM

'''November 24'''
*1212-9 - Male, neither. ANT (22m) SymmSpan: (10m) ET3 (39m)  Total time: 1h12m. AB.
*1211-7 - Female, neither. ANT (23m) SymmSpan: (9m) ET3 (37m)  Total time: 1h22m. AB.
**'''Note:''' Seemed overly eager to get it over with: starting clicking through the instructions -while- I was trying to explain things, even when I told her to hold on.
*1210-5 - Female, neither. ANT (23m) SymmSpan: (9m) ET3 (36m)  Total time: 1h20m. AB.
**'''Note:''' Couldn't get a good calibration.
*1209-9 - Female, neither.  ANT (23) SymmSpan: (11) ET3 (25)  Total time: 1h05m. AA.
*1208-7 - Female, contacts. ANT (22) SymmSpan: (9) ET3 (32)  Total time: 1h07m. AA.
*1207-5 - Female, neither.  ANT (22) SymmSpan: (10) ET3 (19)  Total time: 1h07m. AA.
*1206-9 - Female, glasses. ANT (25) SymmSpan: (8) ET3 (24)  Total time: 1h4m. XX.
*1205-5 - Male, neither. ANT (25) SymmSpan (12) ET3 (20)  Total time: 1h13m. XX.
*1204-9 - Male, neither. ANT (22) SymmSpan: (10) ET3 (21)  Total time: 1h4m. MJW
*1203-7 - Male, neither. ANT (22) SymmSpan: (13) ET3 (36)  Total time: 1h20m. MJW. 
**'''Note:''' This guy said he was cross eyed. The eyetracker absolutely freaked out when I tried to calibrate him. Wouldn't expect good ET3 data.
*1202-5 - Male, neither. ANT (18) SymmSpan: (15) ET3 (26).  Total time: 1h6m. MJW.


'''November 23'''
*1201-9 - Male, contacts. ANT (21m) SymmSpan: (9m) ET3 (36m)  Total time: 1h15m. AB.
*1200-7 - Female, neither. ANT (27m) SymmSpan: (9m) ET3 (39m)  Total time: 1h27m. AB.
**'''Note:''' Subject complained of being too hot in the room.
*1199-5 - Female, contacts. ANT (24m) SymmSpan: (13m) ET3 (44m)  Total time: 1h33m. AB.
**'''Note:''' Got mixed up and accidentally recorded subject as 1200-7 for ET3.
*1198-9 - Female, neither. ANT (22) SymmSpan: (9) ET3 (25)  Total time: 1.07/DNF. TC.
'''Note:''' ET3 crashed 25 minutes in.
*1197-7 - Female, contacts. ANT (24) SymmSpan: (11) ET3 (24)  Total time: 1.09. TC.
*1196-5 - Male, neither. ANT (23) SymmSpan: (9) ET3 (29)  Total time: 1.09. TC.
*1195-9 - Female, glasses. ANT (21) SymmSpan: (11) ET3 (29)  Total time: 0:55. SR.
*1194-7 - Male, neither. ANT (21) SymmSpan: (10) ET3 (32)  Total time: 1:19. SR.
*1193-5 - Female, neither. ANT (21) SymmSpan: (9) ET3 (31)  Total time: 1:14. SR.


'''November 20'''
*1192-5 - Female, glasses. ANT (24) SymmSpan: (9) ET3 (28)  Total time: 1.08. TC
*1191-7 - Male, neither. ANT (23) SymmSpan: (11) ET3 (24)  Total time: 1h3min. LL 
*1190-9 - Female,neither. ANT (23) SymmSpan: (12) ET3 (50)  Total time: 1h32min. LL
*1189-5 - Female,contacts. ANT (23) SymmSpan: (12) ET3 (35)  Total time: 1h18min. LL
'''Note:''' There was loud drilling noises during ET3.

'''November 19'''
*1186-9 - Female, contacts. ANT (23) SymmSpan: (11) ET3 (31)  Total time: 1.11. TC.
*1186-7 - Female, contacts. ANT (23) SymmSpan: (10) ET3 (22/DNF)  Total time: 58. TC.
'''Note:''' ET3 crashed, not sure why. Subject said it was during a calibration screen. 
*1186-5 - Female, neither. ANT (22) SymmSpan: (11) ET3 (35)  Total time: 1.15. TC.
'''November 18'''
*1185-9 - female, contacts.  ANT (25m) SymmSpan: (12m) ET3 (44m)  Total time: 1h31m. AB.
*1184-7 - male, neither.  ANT (26m) SymmSpan: (14m) ET3 (38m)  Total time: 1h27m. AB.
*1183-9 - female, glasses.  ANT (23) SymmSpan: (13) ET3 (36)  Total time: 1h20m . AA.
*1182-7 - female, contacts. ANT (25) SymmSpan: (11) ET3 (crashed at 15 mins in)  Total time: 0h57min . AA.
'''Note:''' TET-Eyetracker error came up 15 minutes into ET3. ET3 then froze so I had to stop the experiment. Eyetracker disconnected, did a hard reset (unplugged it) to reconnect it so Adam could run his subject. 
*1181-5 - male,   neither.  ANT (26) SymmSpan: (11) ET3 (44)  Total time: 1h23m. AA.


'''November 17'''
*1180-9 - female, contacts. ANT (22) SymmSpan: (14) ET3 (3:24, 3:53)  Total time: 1h15m. AA.
*1179-7 - female, glasses.  ANT (25) SymmSpan: (10) ET3 (3:20, 4:05)  Total time: 1h27m. AA.
*1178-5 - male,   glasses.  ANT (26) SymmSpan: (10) ET3 (3:28, 3:54)  Total time: 1h16m. AA.

'''Novermber 16'''
*1177-5 - Male, glasses. ANT (3:40,4:04 = 24m) SymmSpan: (4:05,4:16 = 11m) ET3 (4:28,5:00 = 32m)  Total time: 1h20m. AB.
**'''Note:''' Bad calibration. He suggested that he try taking off his glasses, insisting he could still see fine, but the calibration without glasses was just as bad as -with- glasses. We decided to go with glasses-on in the end.
*1176-7 - Female, neither. ANT (3:30,3:54 = 24m) SymmSpan: (3:55,4:04 = 9m) ET3 (4:14,4:57 = 43m)  Total time: 1h27m. AB.
*1175-9 - Female, neither. ANT (3:25,3:50 = 25m) SymmSpan: (3:51,4:03 = 12m) ET3 (4:11,4:35 = 24m)  Total time: 1h10m. AB.
*1174-7 - Female, glasses. ANT (22) SymmSpan: (9) ET3 (44 DNF)  Total time: 1.24. TC.
**'''Note:''' Had to let participant go as she had class at 3.30 and had not finished ET3 yet.
*1173-9 - Female, glasses. ANT (22) SymmSpan: (13) ET3 (39)  Total time: 1.21. TC.
*1172-9 - Female, neither. ANT (12:34,12:56) SymmSpan: (1:02,1:11) ET3 (1:26,1:55)  Total time: 1:21. SR.
*1171-7 - Female, contacts. ANT (12:30,12:53) SymmSpan: (12:58,1:09) ET3 (1:16,1:53)  Total time: 1:23. SR.
*1170-5 - Female, glasses. ANT (12:25,12:49) SymmSpan: (12:56,1:10) ET3 (1:20,1:03)  Total time: 1:38. SR.


'''November 12'''
*1169-7 - Female, glasses. ANT (24) SymmSpan: (13) ET3 (30)  Total time: 1.24. TC.
*1168-5 - Female, contacts. ANT (24) SymmSpan: (16) ET3 (21)  Total time: 1.14. TC.
**'''Note:''' Participant said she was finished, but when I went in I found the experiment still in the task bar. Suspect she alt-tabbed or something. We should unplug the keyboards on experiment start.

*1167-9 - female, contacts. ANT(10:38-11:00) Symmspan: (11:01-11:09) ET3 (11:17-11:47) Total time: 1h9min. LL
*1166-7 - female, glasses. ANT (10:33-10:56) Symmspan: (10:56-11:08) ET3 (11:13-11:42) Total time: 1h9min. LL
*1165-5 - female, contacts. ANT (10:28-10:47) Symmspan: (10:48-10:57) ET3 (11:02-11:29) Total time: 1h1min. LL 

*1164-9 - Male, glasses. ANT (2.30,2.52) SymmSpan: (2.53,3.03) ET3 (3.12,3.46)  Total time: 1.16. TC.
*1163-7 - Male, neither. ANT (2.25,2.49) SymmSpan: (2.49,3.00) ET3 (3.08,3.46)  Total time: 1.21. TC.
*1162-5 - Female, contacts. ANT (2.25,2.49) SymmSpan: (2.50,3.02) ET3 (3.10,3.45)  Total time: 1.20. TC.
*1161-7 - Female, neither. ANT (12:01,12:25) SymmSpan: (12:26,12:38) ET3 (12:43,1:27)  Total time: 1h26m. JB.
*1160-5 - Female, neither. ANT (12:00,12:22) SymmSpan: (12:22,12:32) ET3 (12:39,1:07)  Total time: 1h7m. JB.


'''November 10'''
*1159-5 - Female, neither. ANT (3:56,4:22) SymmSpan: (4:23,4:36) ET3 (4:47,5:19)  Total time: 1h23m. AB.
*1158-7 - Female, neither. ANT (3:55,4:19) SymmSpan: (4:20,4:35) ET3 (4:43,5:24)  Total time: 1h29m. AB.
*1157-9 - Female, contacts. ANT (3:54,4:17) SymmSpan: (4:18,4:26) ET3 (4:35,5:05)  Total time: 1h9m. AB.
*1156-7 - male, neither. ANT (2:33, 2:55) SymmSpan: (2:55, 3:06) ET3 (3:15, 3:43)  Total time: 1h10m. AA.
*1155-5 - male, neither. ANT (2:33, 2:54) SymmSpan: (2:55, 3:05) ET3 (3:14, 3:41)  Total time: 1h08m. AA.

'''November 9'''
*1154-5 - Male, neither. ANT (3:31,3:53) SymmSpan: (3:54,4:02) ET3 (4:11,4:35)  Total time: 1h4m. AB.
*1153-7 - Male, neither. ANT (3:26,3:50) SymmSpan: (3:50,4:01) ET3 (4:08,4:39)  Total time: 1h13m. AB.
**'''Note:''' When subject left, I noticed the light was off: he either turned it off during ET3, or right when he finished.
*1152-9 - Male, neither. ANT (3:19,3:42) SymmSpan: (3:43,3:54) ET3 (4:01,4:25)  Total time: 1h6m. AB.
*1151-5 - Female, glasses. ANT (2.00,2.24) SymmSpan: (2.24,2.35) ET3 (2.44,3.18)  Total time: 1.18. TC.
*1150-7 - Male, neither. ANT (14min) SymmSpan: (12min) ET3 (,)  Total time: . XX.
*1149-9 - Female, neither. ANT (15 min) SymmSpan: (15min) ET3 (,)  Total time: . XX.

'''November 7'''
*1148-9 - Male, glasses. ANT (1.25,1.48) SymmSpan: (1.49,2.06) ET3 (2.15,2.54)  Total time: 1.29. TC.
*1147-7 - Female, neither. ANT (1.20,1.46) SymmSpan: (1.47,1.59) ET3 (2.10,2.35)  Total time: 1.15. TC.
*1146-5 - Male, contacts. ANT (1.20,1.44) SymmSpan: (1.45,1.59) ET3 (2.06, DNF)  Total time: infinite!. TC.
**'''Note:''' Subject did not complete ET3 after more than an hour.
*1145-7 - Female, contacts. ANT(10:43,11:05) SymmSpan (11:06,11:17) ET3 (11:24,12:13). Total time: 1hr30min. LL
*1144-5 - Male, neither. ANT(10:33,10:58) SymmSpan (10:59,11:14) ET3 (11:22,12:26). Total time: 1hr53min. LL

'''November 5'''
*1143-9 - Female, neither. ANT (2.37,3.00) SymmSpan: (3.01,3.12) ET3 (3.33,3.58)  Total time: 1.21. TC.
**'''Note:''' Eye tracker disconnected at calibration and had to be restarted.
*1142-7 - Female, neither. ANT (2.31,2.53) SymmSpan: (2.53,3.03) ET3 (3.10,3.34)  Total time: 1.03. TC.
*1141-5 - Male, glasses. ANT (2.30,3.55) SymmSpan: (2.55,3.05) ET3 (3.18,3.42)  Total time: 1.12. TC.
**'''Note:''' Calibration iffy, Calen got it to work though.
*1140-5 - Female, neither. ANT (12:05,12:30) SymmSpan: (12:35,12:47) ET3 (12:56,1:22)  Total time: 1:17. SR.
**'''Note:''' Couldn't get a good calibration.

'''November 4'''
*1139-5 - male, contacts. ANT  (1:03,1:27) SymmSpan: (1:27,1:39) ET3 (1:47,2:26)  Total time: 1h28m. AB.
*1138-7 - male, glasses. ANT (12:57,1:20) SymmSpan: (1:21,1:28) ET3 (1:36,2:05)  Total time: 1h8m. AB.
**'''Note:''' Couldn't get a good calibration.
*1137-9 - female, contacts. ANT (12:53,1:16) SymmSpan: (1:17,1:31) ET3 (1:41,2:18)  Total time: 1h25m. AB.
*1136-7 - female, vision. ANT (11:40, 12:00) SymmSpan: (12:01, 12:08) ET3 (12:13, 12:48)  Total time: 1h08m . AA.
*1135-5 - female, vision. ANT (11:40, 12:02) SymmSpan: (12:02, 12:10) ET3 (12:16, 12:39)  Total time: 0h59m. AA.
*1134-5 -female. neither. ANT(8:29,8:53) SymmSpan (8:54,9:02) ET3(,) Total time: 1hmin. LL.
**'''Note:''' She couldn't do ET3 because clearview wasn't working. All times were booked for the rest of the day so I couldn't reschedule her for the last part

'''November 3'''
*1133-9 - female, contacts. ANT (2:40, 3:03) SymmSpan: (3:03, 3:11) ET3 (3:20, 3:50) Total time: 1h10m. AA.
*1132-7 - female, neither. ANT (2:40, 3:04) SymmSpan: (3:04, 3:14) ET3 (3:31, 3:52)  Total time: 1h12m. AA.
*1131-5 - male  , contacts. ANT (2:40, 3:02) SymmSpan: (3:02, 3:12) ET3 (3:36, 3:53) Total time: 1h13m. AA.
**'''Note:''' I had a very hard time getting an even passable calibration. The eyetracker consistently missed his eyes for certain points, so I just did the best I could. 

'''November 2'''
*1130-9 - Male, neither. ANT (3:36,3:58) SymmSpan: (3:59,4:09) ET3 (4:18,4:41)  Total time: 1h5m. AB.
**'''Note:''' Clearview had an error (stupid: I failed to notice clearview was already running) in booth 9, so I moved him to do ET3 in booth 7.
*1129-9 - Female, neither. ANT (2.01,2.29) SymmSpan: (2.30,2.41) ET3 (2.47,3.15)  Total time: 1.14. TC.
*1128-9 - Female, glasses. ANT (12:35,12:57) SymmSpan: (11:03,1:12) ET3 (1:19,1:52)  Total time: 1:17. SR.
*1127-7 - Male, glasses. ANT (12:34,12:55) SymmSpan: (11:09, 1:14) ET3 (1:25,2:00)  Total time: 1:26. SR.
*1126-5 - Male, contacts. ANT (12:34,12:57) SymmSpan: (11:02,1:12) ET3 (1:22,1:51)  Total time: 1:17. SR.

'''October 30'''
*1125-7 - Male, neither. ANT (1.33,1.56) SymmSpan: (1.57,2.07) ET3 (2.13,2.53)  Total time: 1.20. TC.
*1124-5 - Female, neither. ANT (1.33,1.56) SymmSpan: (1.56,2.09) ET3 (2.17,2.40)  Total time: 1.07. TC.

'''October 29'''
*1123-9 - Male, glasses. ANT (2.39,3.03) SymmSpan: (3.04,3.14) ET3 (3.21,3.51)  Total time: 1.12. TC.
*1122-7/5 - Male, glasses. ANT (2.32,2.56) SymmSpan: (2.57,3.07) ET3 (3.13,3.44)  Total time: 1.12. TC.
**'''Note:''' Subjects 1121 and 1122 swapped booths for ET3 due to experimenter error.
*1121-5/7 - Male, contacts. ANT (2.29,2.55) SymmSpan: (2.56,3.08) ET3 (3.18,3.46)  Total time: 1.17. TC.
*1120-7 - Female, no glasses. ANT (12:03,12:26) SymmSpan: (12:34,12:44) ET3 (12:58,1:28)  Total time: 1:25. SR.
*1119-5 - Male, glasses. ANT (12:02,12:25) SymmSpan: (12:33,12:45) ET3 (12:56,1:29)  Total time: 1:27. SR.
**'''Note:''' Subject was not wearing glasses at the start, but was wearing them when he walked out. 

'''October 28'''
*1118-7 - male, neither, ANT (1:01,1:31) SymmSpan: (1:32,1:49) ET3 (1:56,3:00)  Total time: 2h01m. AB.
*1117-5 - female, glasses. ANT (12:56,1:20) SymmSpan: (1:21,1:30) ET3 (1:40,2:08)  Total time: 1h12m. AB.
*1116-9 - female, glasses. ANT (12:49,1:12) SymmSpan: (1:13,1:24) ET3 (1:34,2:01)  Total time: 1h12m. AB.
*1115-7 - female, contacts. ANT (11:34, 11:58) SymmSpan: (11:59, 12:09) ET3 (12:22, 1:00 )  Total time: 1h26m. AA.
*1114-5 - male  , contacts. ANT (11:34, 11:58) SymmSpan: (11:59, 12:08) ET3 (12:18, 12:48)  Total time: 1h14m. AA.
*1113-5 - female, neither. ANT (9:57,10:19) SymmSpan: (10:21,10:31) ET3 (10:38,11:06)  Total time: 1h 9m. MJW.
*1112-5 - female, glasses. ANT (8:33,8:56) SymmSpan: (8:56,9:09) ET3 (9:15,9:48) Total time: 1h 15min. LL.

'''October 27'''
*1111-9 - female, glasses. ANT (4:15, 4:38) SymmSpan: (4:41, 4:49) ET3 (5:00, 5:31)  Total time: 1h16m. AB.
*1110-7 - female, neither. ANT (3:56, 4:22) SymmSpan: (4:27, 3:37) ET3 (4:47, 5:20)  Total time: 1h24m. AB.
**'''Note:''' Participant -may- have eaten a WhiteSpot hamburger with cheese during ANT, even though I specifically told her she could not.
*1109-5 - male, neither. ANT (3:53:, 4:17) SymmSpan: (4:17, 4:31) ET3 (4:40, 5:35)  Total time: 1h42m. AB.
*1108-9 - female, Neither. ANT (2:40, 3:02) SymmSpan: (3:04, 3:13) ET3 (3:21, 4:13)  Total time: 1h33m. AA.
*1107-5 - male  , Neither. ANT (2:40, 3:02) SymmSpan: (3:03, 3:14) ET3 (3:24, 3:51)  Total time: 1h11m. AA.

'''October 26'''
*1106-7 - Male, neither. ANT (2.11,2.33) SymmSpan: (2.34,2.44) ET3 (2.58,3.24)  Total time: 1.13. TC.
**'''Note:''' During ET3 the subject press spacebar or apple or something and crashed to desktop, so restarted him.
*1105-5 - Male, neither. ANT (2.10,2.31) SymmSpan: (2.32,2.42) ET3 (2.52,3.21)  Total time: 1.11. TC.
*1104-9 - Male, contacts. ANT (12:49, 1:10) SymmSpan: (1:12,1:22) ET3 (1:26,2.03)  Total time: 1.14. GP/MW/CW.
*1103-7 - Female, contacts. ANT (12:48, 1:04) SymmSpan: (1:05,1:16) ET3 (1:25,2.05)  Total time: 1.17. GP/MW/CW.
*1102-5 - Female, glasses. ANT (12:47,1:11)  SymmSpan: (1:13,1:27) ET3 (1:31,2:01).  Total time: 1:14. GP/MW/CW.



'''October 23'''
*1101-5 - Female, neither. ANT (24) SymmSpan: (12) ET3 (44)  Total time: 1:33. SR.
*1100-9 - Female, neither. ANT (23) SymmSpan: (13) ET3 (47)  Total time: 1:37. SR.
*1099-7 - Male, contacts. ANT (22) SymmSpan: (11) ET3 (31)  Total time: 1:22. SR.

'''October 22'''
*1098-5 - Female, contacts. ANT (23) SymmSpan: (10) ET3 (27)  Total time: 1.10. TC.
*1097-7 - Female, contacts. ANT (22) SymmSpan: (15) ET3 (34)  Total time: 1.19. TC.
*1096-9 - Female, neither. ANT (21) SymmSpan: (10) ET3 (26)  Total time: 1.05. TC.
*1095-7 - Female, contacts. ANT (21) SymmSpan: (11) ET3 (35)  Total time: 1:25. SR.
*1094-5 - Male, glasses. ANT (25) SymmSpan: (11) ET3 (30)  Total time: 1:19/NA. SR.
**'''Note:"" During ET3 the subject reported pressing spacebar by accident, and then the screen went to black and I could not get the visuals to reappear.

'''October 21'''
*1093-7 - Female, contacts. ANT (1:03,1:26) SymmSpan: (1:27,1:39) ET3 (1:48,2:20).  Total time: 1h17m. AB.
*1092-5 - Female, neither. ANT (12:54,1:19) SymmSpan: (1:20,1:30) ET3 (1:40,2:27).  Total time: 1h31m. AB.
*1091-7 - female, neither. ANT (11:36,12:03) SymmSpan: (12:03, 12:11) ET3 (12:19, 1:00)  Total time: 1h24m. AA.
*1090-5 - female, contacts. ANT (11:36,12:03) SymmSpan: (12:03, 12:10) ET3 (12:17, 12:49)  Total time: 1h13. AA.
*1089-5 - Male, glasses. ANT (10:15 ,10:38) SymmSpan: (10:44, 10:55) ET3 (11:08, 11:35 )  Total time: 1h10m . AF.
*1088-9 - Female, contacts. ANT (8:35,8:58) SymmSpan: (8:58,9:08) ET3 (9:13,9:49)  Total time: 1h 14min. LL.
*1087-7 - Female, neither. ANT (8:34,8:57) SymmSpan: (8:57,9:13) ET3 (9:18,9:57)  Total time: 1h23min. LL.
*1086-5 - Male, neither. ANT (8:34,8:57) SymmSpan: (8:57,9:05) ET3 (9:11,9:48)  Total time: 1h 14min. LL.

'''October 20'''
*1085-9 - Female, No glasses/contacts. ANT (4:07, 4:31) SymmSpan: (4:32, 4:45) ET3 (4:53, 5:22)  Total time: 1h15m. AB.
*1084-7 - Female, Contacts. ANT (4:02, 4:26) SymmSpan: (4:27, 4:37) ET3 (4:49, 5:13)  Total time: 1h11m. AB.
*1083-5 - Female, Contacts. ANT (4:01, 4:26) SymmSpan: (4:26, 4:35) ET3 (4:45, 5:15)  Total time: 1h14m. AB.
*1082-7 - Female,Neither. ANT (2:34, 2:57) SymmSpan: (2:58, 3:09) ET3 (3:20, 3:48)  Total time: 1h14m. AA.
*1081-5 - Male, Contacts. ANT (2:34, 2:58) SymmSpan: (2:59, 3:09) ET3 (3:17, 3:39)  Total time: 1h05m. AA.
**'''Note:''' Tried repeatedly to get a good calibration, but simply could not.


'''October 19'''
*1080-5 Male, no glasses/contacts. ANT (3:28,3:52) SymmSpan: (3:52,4:09) ET3 (4:19,4:58)  Total time: 1h30m. AB.
*1079-7 Female, contacts. ANT (3:31,3:55) SymmSpan: (3:55,4:05) ET3 (4:16, 4:44)  Total time: 1h13m. AB.
**'''Note:'''During ANT, she claimed the controller's left button wouldn't work, but as soon as I got there, she said it was working again.
**'''Note:'''Took 3 tries to get a decent calibration.
*1078-5 - Male, no glasses/contacts. ANT (1:42,2.04) SymmSpan: (2.05,2.15) ET3 (2.22,2.56)  Total time: 1.14. TC.
*1077-9 - Female, no glasses/contacts. ANT (12:36,12:57) SymmSpan: (1:03,1:11) ET3 (1:21,)  Total time: . SR.
*1076-5 - Female, contacts. ANT (12:25,12:48) SymmSpan: (12:53,1:03) ET3 (1:09,1:39)  Total time: 1:14. SR.


'''October 16'''
*1075-7/9 - Female, neither. ANT (3:14,3:41) SymmSpan: (3:42,3:53) ET3 (4:19,4:53) Total time: 1h 39m. BH.
**'''Note:'''She was sick today. Eyetracker error after about 10 minutes in booth 7, but she was willing to restart in booth 9.
*1074-5 - Female, neither. ANT (3:10,3:32) SymmSpan: (3:33,3:50) ET3 (3:54,4:20) Total time: 1h 10 min. BH.
*1073-9 - Female, neither. ANT (10:31,10:55) SymmSpan: (10:57,11:09) ET3 (11:14,11:56) Total time: 1h 25min. LL. 
*1072-7 - Female, neither. ANT (10:27,10:50) SymmSpan: (10:50,11:00) ET3 (11:06,11:39) Total time: 1h 12min. LL.
*1071-5 - Female, neither. ANT (10:20,10:43) SymmSpan: (10:44,10:54) ET3 (11:02,11:27) Total time: 1h 7min. LL.
**'''Note:'''Has very minimal prescription glasses but usually doesn't wear them.

'''October 15'''
*1070-9 - Female, neither. ANT (3.25,3.49) SymmSpan: (3.50,4.04) ET3 (4.12,4.46)  Total time: 1.21. TC.
*1069-7 - Female, glasses. ANT (3.05,3.28) SymmSpan: (3.29,3.40) ET3 (3.49,4.18)  Total time: 1.13. TC.
*1068-5 - Female, neither. ANT (3.04,3.27) SymmSpan: (3.28,3.39) ET3 (3.47,4.17)  Total time: 1.13. TC.

*1067-9 - Female, Contacts. ANT (12:03,12:26) SymmSpan: (13:30,12:41) ET3 (12:52,1:25)  Total time: 59m. SR.
*1066-7 - Female, Contacts. ANT (12:01,12:25) SymmSpan: (12:31,12:42) ET3 (12:49,1:22)  Total time: 57m. SR.
*1065-5 - Male, no contacts/glasses. ANT (11:54,12:17) SymmSpan: (12:21,12:32) ET3 (12:44,1:18)  Total time: 1:24m. SR.
**'''Note:''' Had some difficulty with calibration with the bottom left it took 5 tries before it looked fine

'''October 14'''
*1064-9 - Female, Glasses. ANT (11:38, 12:00) SymmSpan: (12:01 12:12) ET3 (12:29, 12:49)  Total time: 1h:11m (but see note). AA.
**'''Note:''' Eye-tracker failed to connect when I started clearview so I had to reset the eyetracker before I could calibrate. ET3 froze 20mins in so the subject was unable to complete the experiment. No error message, the program just stopped responding. Had to ctl-alt-del my way out.
*1063-7 - Female, Glasses. ANT (11:38, 12:01) SymmSpan: (12:02,12:14) ET3 (12:21,  1:0X)  Total time: 1h29m. AA.
*1062-5 - Female, Neither. ANT (11:38, 12:00) SymmSpan: (12:00,12:09) ET3 (12:16, 12:46)  Total time: 1h08m. AA.
*1061-7 Female, glasses. ANT(10:08, 10:31) SymmSpan: (10:40, 10:50) ET3 (10:56, 11:35) AF
*1060-5 - Female, nothing. ANT(9:54,10:15). SymmSpan: (10:20, 10:30) ET3 (10:40, 11:10) AF
*1059-5 - Female, no contacts or glasses. ANT(8:40,9:03) SymmSpan: (9:04,9:15) ET3 (9:21,9:47) Total time: 1h7min. LL.
**'''Note:'''I've always ran in half-lights. Sorry. I hope it wont' cause too much trouble.

'''October 13'''
*1058-3 - Female, nothing. ANT (2:24,2:48) Symmspan (2:48,3:01) ET3 (3:06,3:19) in 3, then (3:24,3:29) in 9. MJW
**Crashed in booth 3 shortly into ET3, restarted in Booth 9. The usual TET error. Looks like it might be on 120Hz from the calibration screen? 
**Crashed again in booth 9. Same TET error!
**There was one weird calibration error - in both booths her lower left corner was always a HUGE line the first time, and fine the second time.
*1057-7 - Female, contacts. ANT (2:19,2:43) Symmspan (2:43,2:53) ET3 (2:59,3:26) Total time 1h7m. MJW
*1056-5 - Male, contacts. ANT (2:15,2:38) Symmspan (2:39,2:49) ET3 (2:54,3:22) Total time 1h7m. MJW

'''October 9'''
*1055-5 - Female, ???. ANT (, ) SymmSpan: (, ) ET3 (, )  Total time: . BH.

'''October 7'''
*1054-5 - Female, Glasses. ANT (11:35, 11:57) SymmSpan: (11:57 12:09) ET3 (12:15 , 12:55)  Total time: 1h20m . AA.
**'''Note:''' I had a very hard time getting a good calibration. I managed to get a decent one, but not spectacular. 
*1053-3 - Female, Neither. ANT (11:35, 11:56) SymmSpan: (11:56, 12:06) ET3 (12:17, 12:43)  Total time: 1h08m . AA.

'''October 5'''
*1052-5 - Female, neither. ANT (3:24, 3:47) SymmSpan: (3:48, 3:57) ET3 (4:07, 4:39)  Total time: 1h15m. AB. 

'''October 2'''
*1051-9 - Female, neither. ANT (1.37,2.00) SymmSpan: (2.02,2.13) ET3 (2.21,2.43)  Total time: 1.06. TC.
*1050-7 - Female, contacts. ANT (2.05,2.26) SymmSpan: (2.27,2.42) ET3 (2.52,3.43)  Total time: 1.38. TC.
**'''Note:''' Subject misunderstood ANT instructions, had to re-run in that part.
*1049-5 - Female, contacts. ANT (1.35,1.59) SymmSpan: (2.01,2.13) ET3 (2.24,2.57)  Total time: 1.22.TC.

'''September 30'''- NOTE: Running time information lost to DB/Wiki oddness - remembered total run times though :/
*1048-9 - Female, neither. ANT (?) SymmSpan: (? ET3 (?)  Total time: 1h2min . AF.
*1047-7 - Male, Glasses. ANT (?) SymmSpan: (?) ET3 (?)  Total time: 56m . AF.
*1046-5 - Female, neither. ANT (?) SymmSpan: (?) ET3 (?)  Total time: 56m . AF.

'''September 29'''-All subjects run today on 60Hz
*1045-5 - Female, neither. ANT (2:31, 2:57) SymmSpan: (2:58, 3:08) ET3 (3:16, 4:00)  Total time: 1h29m . AA.
*1044-3 - Female, neither. ANT (2:31, 2:55) SymmSpan: (2:56, 3:06) ET3 (3:13, 3:38)  Total time: 1h7m . AA.


'''September 28''' -Subject run on 60Hz
*1043-5 - Female, contacts. ANT (12:22, 12:44) SymmSpan: (12:49,12:57 ) ET3 (1:07,1:41)  Total time: 1:19. SR.

'''September 25''' -All subjects run today on 60Hz
*1042-7 - Female, no glasses/contacts. ANT (8:29,8:50) SymmSpan: (8:52,9:03) ET3 (9:07,9:31)  Total time: 1:02. BH.
*1041-5 - Female, contacts. ANT (8:28,8:49) SymmSpan: (8:51,9:05) ET3 (9:09,10:59)  Total time: . BH.
*1040-9 - Male, glasses. ANT (3:21,3:45) SymmSpan: (3:46,3:55) ET3 (4:00,4:28)  Total time: 1:07. BH.
*1039-3/7 - Female, no glasses/contacts. ANT (3:15,3:38) SymmSpan: (3:39,3:55) ET3 (3:56,4:30)  Total time: 1:15. BH.
**'''Note:''' Started her in booth 3 because previous subject was going over time (parts 1 and 2). Switched to booth 7 for eyetracking.
*1038-5 - Female, no glasses/contacts. ANT (2.56,3:19) SymmSpan: (3:20,3:32) ET3 (3:37,4:23)  Total time: 1:33. BH.
*1037-9 - Male, no glasses/contacts. ANT (1.47,2.09) SymmSpan: (2.13,2.25) ET3 (2.32,3:18)  Total time: 1:31. TC.
*1036-7 - Female, contacts. ANT (1.36,2.00) SymmSpan: (2.11,2.20) ET3 (2.36,10:29)  Total time: 1:53. TC.
*1035-5 - Female, contacts. ANT (1.30,1.50) SymmSpan: (1.54,2.04) ET3 (2.10,2.36)  Total time: 1.06. TC.
**'''Note:''' There is chance that I entered the wrong subj# for ANT. If there is a duplicate 1025, the newest one should be 1035.
*1034-9 - Female, no glasses/contacts. ANT (10:37,11:03) SymmSpan: (11:03,11:19) ET3 (11:27,12:06)  Total time: 1h29m. LL.
**'''Note:''' Participant came out during ET3 to take a break when the screen advised to rest the tired eyes
*1033-7 - Female, contacts. ANT (10:34,10:57) SymmSpan: (10:57,11:06) ET3 (11:15,11:42)  Total time: 1h8m. LL.
*1032-5 - Female, contacts. ANT (10:32,10:53) SymmSpan: (10:54,11:02) ET3 (11:10,11:35)  Total time: 1h3m. LL.

'''September 24''' -All subjects run today on 60hz
*1031-9 - Male, Glasses. ANT (11:35, 11:58) SymmSpan: (12:04,12:11) ET3 (12:20,12:42)  Total time:  1:07m. SR.
*1030-5 - Male, no glasses/contacts. ANT (11:32, 11:56) SymmSpan: (12:01,12:12) ET3 (12:22 ,12:43)  Total time: 1:11m. SR.
*1029-7 - Male, no glasses/contacts. ANT (11:34, 11:57) SymmSpan: ( 12:02, 12:12) ET3 (12:26,12:57 )  Total time: 1:23m. SR.
**'''Note:''' Accidentally put in the wrong booth number, but caught it right after I clicked ok so I quit out of the program and started it again, I'm not sure if this will create duplicate results or not

'''September 23''' -All subjects run today on 120hz
*1028-5 - Female, Glasses. ANT (11:43, 12:07) SymmSpan: (12:08, 12:19) ET3 (12:26, 1:08)  Total time: 1h25m. AA.
**'''Note:''' Same error came up at 12:43 and recurred on every subsequent trial. Asked subject to finish the experiment clicking through the error on every trial.
*1027-3 - Female, Contacts. ANT (11:40, 12:08) SymmSpan: (12:09, 12:20) ET3 (12:31, 1:14)  Total time: 1h24m . AA.
**'''Note:''' Same error came up at 1:13 (almost the very last trial).
*1026-7 - Female, Neither. ANT (11:38, 11:59) SymmSpan: (12:00, 12:09) ET3 (12:15, 12:30)  Total time: 0h52m . AA.
**'''Note:''' Error. Same as last. "E-Run ERROR: TET_StartTracking() Error Script: 5 Error Text: Internal Error, please report to Tobii TET support will now be disabled." came up at 3:36 (21 minutes in to the experiment) and recurred on every subsequent trail. Stopped subject after 15 minutes.

*1025-7 - Female, No Glasses. ANT(10:06, 10:43) SymmSpan: (10:47, 10:55) ET3 (11:05, 11:31 )AF
*1024-5 - Female, No Glasses. ANT (10:06, 10:43) SymmSpan: (10:47, 10:55) ET3(11:05, 11:42 ) AF
*1023-3 - Female, No Glasses. ANT (10:06, 10:44) SymmSpan: (10:47, 10:56) ET3 (11:05, 11:38 ) AF
**'''Note:'''I really hope the ET data is usable because I am quite proud of my calibrations today. ;)

'''September 22''' - All subjects in booth 5 are 60hz, 3, 7, 9 are 120hz
*1022-5/3 - Female, Glasses. ANT (3:56, 4:19) SymmSpan: (4:20, 4:31) ET3 (4:40, 5:32)  Total time: 1h36m. AB.
**'''Note:''' Ran ET3 in Booth 3 (requested by Bill)
**'''Note:''' Error Script: 5 occurred 50 minutes into ET3 - wasn't able to finish.
*1021-7 - Male, Contacts. ANT (2:38, 3:00) SymmSpan: (3:00, 3:08) ET3 (3:15, 4:01)  Total time: 1h23m. AA
**'''Note:''' Great Calibration. "E-Run ERROR: TET_StartTracking() Error Script: 5 Error Text: Internal Error, please report to Tobii TET support will now be disabled." came up at 3:36 (21 minutes in to the experiment) and recurred on every subsequent trail.
*1020-3 - Female, Contacts. ANT (2:37, 3:01) SymmSpan: (3:01, 3:12,) ET3 (3:19,3:48)  Total time: 1h11m. AA
**'''Note:''' Tried repeatedly to get a good calibration for the bottom middle point but simply couldn't. The rest of the calibration was good. Reported that eyetracker lost eyes almost every trial. 


'''September 21'''
*1019-3 - Female, Contacts. ANT (3:37, 4:01) SymmSpan (4:02, 4:12?) ET3 (4:22,5:07)  Total time: 1h30m. AB.
**'''Note''' - unbelievably good calibration.
*1018-7 - Female, Glasses. ANT (3:28, 3:54) SymmSpan (3:55, 4:06) ET3 (4:17,5:04)  Total time: 1h36m. AB.
**'''Note''' - virtual eyes "flickered" rapidly during calibration; couldn't get a good calibration despite a number of attempts.
*1017-5 - Female, Contacts. ANT (3:24, 3:47) SymmSpan (3:48, 3:57) ET3 (4:09,4:48)  Total time: 1h24m. AB.
**'''Note''' - subject reported calibration screen coming up every trail during ET3.
*1016-5 - Female, contacts. ANT (2.04,2.26 ) SymmSpan: (2.31,2.40) ET3 (2.50,3.20)  Total time: 1.20. TC.


*1015-3 - Female, no glasses/contacts, ANT (12:32,12:57) SymmSpan: (1:01,1:12) ET3 (1:20,1:35) Total time: 1:03/NA. SR.
**'''Note''' -The eyetracker crashed during ET3
*1014-7 - Female, no glasses/contacts, ANT (12:28,12:53) SymmSpan: (12:54,1:04) ET3 (1:15,1:35) Total time: 1:07/NA. SR.
**'''Note''' -The eyetracker crashed during ET3
*1013-5 - Female, glasses, ANT (12:27,12:50) SymmSpan: (12:51,1:02) ET3 (1:12,1:46) Total time: 1:19. SR.
*1012-7/9 - Female, contacts, ANT (8:44,9:10) SymmSpan: (9:15,9:30) ET3 (9:50,10:17 ERROR) Total time: 1:33/NA. BH.
**'''Note''' - Eyetrack crashed in booth 7 within first 10 trials (9:35-9:45 am), so we tried again in booth 9. There, we got a Tobii-related error mid-experiment and gave up.
*1011-5 - Male, contacts, ANT (8:30,8:55) SymmSpan: (10:10,10:24) ET3 (9:05,10:10) Total time: . BH.
**'''Note:'''Confusion about experiment order. He said he'd run in the first two experiments, and I thought he'd clicked onto the next icon himself. After running him in Eyetrack I realized there was no way he could have done both experiments in that amount of time, so I asked him to look at the instructions for part two. They didn't look familiar, so I ran him in part two. Sorry :(
**'''Note:''' Had some trouble getting the eye-trackers up & running this morning.
'''September 18'''
*1010-5 - Female, no glasses/contacts, ANT (3:20,3:49) SymmSpan: (3:53,4:02) ET3 (4:10,4:43) Total time: 1:23. BH.
*1009-9/7 - Female, no glasses/contacts,  ANT (3:19,3:42) SymmSpan: (3:46,4:06) ET3 (4:15, n/a) Total time: 0:54/NA. BH.
**'''Note:''' Was uncomfortable with booth door closed, so I let her keep the booth door a crack open.
**'''Note:''' ET3 - had multiple eyetracker issues in which the machines literally stopped recording - no infrared lights/tracking - issues in both booth 9 and 7.
*1008-3/7 - Female, no glasses/contacts, ANT (2:45,3:05) SymmSpan: (3:11,3:25) ET3 (3:35, n/a) Total time: 0:50/NA. BH.
**'''Note:''' ANT went to black screen 
**'''Note:''' ET3 in booth 3 didn't work
**'''Answer:''' I (Michael) had not installed ASSET on booth 3 as the eyetracker wasn't working. Once Gordon had fixed booth 3 - others tried get ASSET on booth 3 to test it, but they weren't aware that set up would be more complicated, so there were errors.
**'''Note:''' ET3 in booth 7 server disconnected
*1007-9 - Female, contacts. ANT (13.40,14.03) SymmSpan: (14.07,14.21) ET3 (14.34,15.17)  Total time: 1:37. TC.
*1006-7 - Female, glasses. ANT (13.38,14.02) SymmSpan: (14.09,14.21) ET3 (14.32,3:25-BH)  Total time: 1:47. TC.
*1005-5 - Female, no glasses/contacts. ANT (13.37,14.03) SymmSpan: (2.10,2.22) ET3 (14.37,3:37-BH)  Total time: 2. TC.
*1004-9 Male, glasses. ANT (10.26,10:50) SymmSpan: (10:53,11:04) ET3 (11:12, 11:52) Total time: 1:26. LL.
**'''Note:''' Participant kept getting recalibration screen after every trial. The white dots were fluctuating a lot, but were stable when he took off the glasses, so I let him continue with the glasses off. He said the screen didn't come up again. 
*1003-7 Female, contacts. ANT (10:23,10:47) SymmSpan: (10:50,11:01) ET3 (11:08, 12:05) Total time: 1:42. LL.
**'''Note:''' Participant received message saying cannot find eyes and came out to tell me - she did finish 
*1002-5 Female, no glasses/contacts. ANT (10:22,10:44) SymmSpan: (10:47,10:57) ET3: (11:04,11:35) Total time: 1:13. LL.


'''September 17'''
* 1001-9 - Female, no glasses/contacts. ANT: (11:27,11:50) SymmSpan: (11:53,12:02) ET3: (12:12,12:56) TotalTime: 1:29. SR.

= Changes while live =


--[[Michael | Michael]] 13:52, 25 September 2009 (PDT)
*Changed all booths to 60hz do to crashes

*1. I would change the eye correction test to include gaze points with only one eye, so that there would be less error even at 120Hz, 
but that would make us lose all 17 good subjects. It would've been a reasonable change earlier, but I guess we don't want to lose those subjects?

*2. I could implement the kill eye correction after a certain amount of pop-ups like in ORIS3. We'll lose the 7 good subjects ran at 60Hz, as well as a certain amount of still possible errors in the future. Hopefully a lot less.

*Changed Eyetrack 3 so that it only checks status when it has 20% errors instead of 10%. This should greatly reduce the crashes (but not prevent them outright)


= Beta Testing =

--[[SamR | SamR]] 18:49, 9 September 2009 (PDT)
*Ran as subject 24
*'''Note:''' on ET3 the eyetracker lost connection with server
*'''Note:''' On ANT there was a black screen on the 4th trial of block 3


--[[Michael | Michael]] 14:57, 12 August 2009 (PDT)
*Edited ANT SymmSpan and ET3 with suggested beta changes.

--[[AdamBurnett | AdamBurnett]] 15:20, 31 July 2009 (PDT) ANT, SymmSpan, Booth 5. Subject #23

--[[KimMeier | KimMeier]] 11:11, 6 August 2009 (PDT) Tested ANT and ASS in booth 5. Wrote lots of stuff for Michael again. :) #13

--[[Jordanb | Jordanb]] 11:11, 6 August 2009 (PDT) Tested ANT and SymmSpan in booth 7. Managed to crash it a few times. :) #19

--[[Michael | Michael]] 14:57, 12 August 2009 (PDT)
*Changed ET3 to have a white background by creating a mask and changing the centreImage sub scripts in the code
*Also edited textline to allow for proper background mixing
*Changed layout of the practice experiment - recoded with actually experiment code (much cleaner)
*added a displayExpImage subscript to present the correct stimuli

= Alpha Testing =


--[[Michael | Michael]] 16:28, 30 July 2009 (PDT)
*Did all Alpha changes to ANT and SymmSpan, still working on ET3 - need to get a white background

[[MikeWood | MikeWood]] 15:53, 29 July 2009 (PDT) Piloted ANT, SymmSpan, ET3, Booth 7, Subject #15

--[[AdamBurnett | AdamBurnett]] 13:48, 29 July 2009 (PDT) Piloted ANT, SymmSpan, ET3, Booth 5. Subject #23

--[[amf3 | AngelinaFabbro]] 12:45, 29 July 2009 (PDT) Piloted ANT, SymmSpan, ET3, Booth 7. Subject #14
*''Note:'' ET3 crashed - click would not advance experiment
--[[GordonPang | GordonPang]] 16:02, 28 July 2009 (PDT) Piloted ANT, SymmSpan, ET3, Booth 5. Subject #21
*''Note:'' SS crashed
--[[KimMeier | KimMeier]] 08:58, 28 July 2009 (PDT) Piloted in ANT, SymmSpan, ET3, Booth 5. Subject #13




= Pre - Alpha/Beta = 

--[[Michael | Michael]] 13:12, 28 July 2009 (PDT)

ANT development: check the SpanC log [[images/SpanC-log]]

--[[Michael | Michael]] 13:12, 28 July 2009 (PDT)

ET3: Same as previous version, except: 1) it outputs what category buttons were top left, bottom left, top right and bottom right. 2) it has a trial marker showing the tester the trial number

--[[Michael | Michael]] 13:12, 28 July 2009 (PDT)

Symmetry Span: 
*Received from Zach Shipstead, Dr. Engle Lab - Changed image sizes and clarified instructions
*Had to rewrite most of the code to fix resolution/image issues when moved onto the Macs
**Changed pixel values that were hardcoded, edited images, edited slides/images/feedback things - lots of work

# ASSET Errors

= Newer stuff =

--[[KimMeier | KimMeier]] 10:59, 29 October 2010 (PDT) Another way to look at it
==== Mean number of fixations subjects make ====
* ASSET:
[[images/EFFER-ASSET-Correct-NumberOfFixationsPrePost.png | 400px]][[images/EFFER-ASSET-Within Errors-NumberOfFixationsPrePost.png | 400px]][[images/EFFER-ASSET-Other-Congruent Errors-NumberOfFixationsPrePost.png | 400px]]
* 1to1:
[[images/EFFER-1to1-Correct-NumberOfFixationsPrePost.png | 400px]][[images/EFFER-1to1-Within Errors-NumberOfFixationsPrePost.png | 400px]][[images/EFFER-1to1-Other-Congruent Errors-NumberOfFixationsPrePost.png | 400px]]
* 5to1:
[[images/EFFER-5to1-Correct-NumberOfFixationsPrePost.png | 400px]][[images/EFFER-5to1-Within Errors-NumberOfFixationsPrePost.png | 400px]][[images/EFFER-5to1-Other-Congruent Errors-NumberOfFixationsPrePost.png | 400px]]

==== Proportion of time on feature ====

* ASSET:
[[images/EFFER-ASSET-Correct-DurationProportionPrePost.png | 400px]][[images/EFFER-ASSET-Within Errors-DurationProportionPrePost.png | 400px]][[images/EFFER-ASSET-Other-Congruent Errors-DurationProportionPrePost.png | 400px]]
* 1to1:
[[images/EFFER-1to1-Correct-DurationProportionPrePost.png | 400px]][[images/EFFER-1to1-Within Errors-DurationProportionPrePost.png | 400px]][[images/EFFER-1to1-Other-Congruent Errors-DurationProportionPrePost.png | 400px]]
* 5to1:
[[images/EFFER-5to1-Correct-DurationProportionPrePost.png | 400px]][[images/EFFER-5to1-Within Errors-DurationProportionPrePost.png | 400px]][[images/EFFER-5to1-Other-Congruent Errors-DurationProportionPrePost.png | 400px]]

==== Probability of fixating each feature ====

* ASSET:
[[images/EFFER-ASSET-Correct-ProbFixationPrePost.png | 400px]][[images/EFFER-ASSET-Within Errors-ProbFixationPrePost.png | 400px]][[images/EFFER-ASSET-Other-Congruent Errors-ProbFixationPrePost.png | 400px]]
* 1to1:
[[images/EFFER-1to1-Correct-ProbFixationPrePost.png | 400px]][[images/EFFER-1to1-Within Errors-ProbFixationPrePost.png | 400px]][[images/EFFER-1to1-Other-Congruent Errors-ProbFixationPrePost.png | 400px]]
* 5to1:
[[images/EFFER-5to1-Correct-ProbFixationPrePost.png | 400px]][[images/EFFER-5to1-Within Errors-ProbFixationPrePost.png | 400px]][[images/EFFER-5to1-Other-Congruent Errors-ProbFixationPrePost.png | 400px]]


--[[KimMeier | KimMeier]] 08:30, 20 October 2010 (PDT) Finally I am back at it.

==== Mean absolute number of fixations subjects make. ====
* Correct trials:
[[images/PrePostAbsFixes-Error0-F1.png | 400px]][[images/PrePostAbsFixes-Error0-Other Relevant Feature.png | 400px]][[images/PrePostAbsFixes-Error0-Irrelevant Feature.png | 400px]]
* Within-category errors:
[[images/PrePostAbsFixes-Error1-F1.png | 400px]][[images/PrePostAbsFixes-Error1-Other Relevant Feature.png | 400px]][[images/PrePostAbsFixes-Error1-Irrelevant Feature.png | 400px]]
* Other-category congruent errors:
[[images/PrePostAbsFixes-Error2-F1.png | 400px]][[images/PrePostAbsFixes-Error2-Other Relevant Feature.png | 400px]][[images/PrePostAbsFixes-Error2-Irrelevant Feature.png | 400px]]
* Other-category incongruent errors:
[[images/PrePostAbsFixes-Error3-F1.png | 400px]][[images/PrePostAbsFixes-Error3-Other Relevant Feature.png | 400px]][[images/PrePostAbsFixes-Error3-Irrelevant Feature.png | 400px]]


==== Duration of time spent on each feature. ====
* Correct trials:
[[images/PrePostDurationProportion-Error0-F1.png | 400px]][[images/PrePostDurationProportion-Error0-Other Relevant Feature.png | 400px]][[images/PrePostDurationProportion-Error0-Irrelevant Feature.png | 400px]]
* Within-category errors:
[[images/PrePostDurationProportion-Error1-F1.png | 400px]][[images/PrePostDurationProportion-Error1-Other Relevant Feature.png | 400px]][[images/PrePostDurationProportion-Error1-Irrelevant Feature.png | 400px]]
* Other-category congruent errors:
[[images/PrePostDurationProportion-Error2-F1.png | 400px]][[images/PrePostDurationProportion-Error2-Other Relevant Feature.png | 400px]][[images/PrePostDurationProportion-Error2-Irrelevant Feature.png | 400px]]
* Other-category incongruent errors:
[[images/PrePostDurationProportion-Error3-F1.png | 400px]][[images/PrePostDurationProportion-Error3-Other Relevant Feature.png | 400px]][[images/PrePostDurationProportion-Error3-Irrelevant Feature.png | 400px]]


==== Probability of fixating each feature. ====
* Correct trials:
[[images/PrePostFixationProbability-Error0-F1.png | 400px]][[images/PrePostFixationProbability-Error0-Other Relevant Feature.png | 400px]][[images/PrePostFixationProbability-Error0-Irrelevant Feature.png | 400px]]
* Within-category errors:
[[images/PrePostFixationProbability-Error1-F1.png | 400px]][[images/PrePostFixationProbability-Error1-Other Relevant Feature.png | 400px]][[images/PrePostFixationProbability-Error1-Irrelevant Feature.png | 400px]]
* Other-category congruent errors:
[[images/PrePostFixationProbability-Error2-F1.png | 400px]][[images/PrePostFixationProbability-Error2-Other Relevant Feature.png | 400px]][[images/PrePostFixationProbability-Error2-Irrelevant Feature.png | 400px]]
* Other-category incongruent errors:
[[images/PrePostFixationProbability-Error3-F1.png | 400px]][[images/PrePostFixationProbability-Error3-Other Relevant Feature.png | 400px]][[images/PrePostFixationProbability-Error3-Irrelevant Feature.png | 400px]]


==== Optimization. ====
[[images/PrePostOptimization-Error0.png | 400px]] [[images/PrePostOptimization-Error1.png | 400px]] [[images/PrePostOptimization-Error2.png | 400px]] [[images/PrePostOptimization-Error3.png | 400px]]

==== Optimization to response. ====
[[images/PrePostOptimizationToResponse-Error0.png | 400px]] [[images/PrePostOptimizationToResponse-Error1.png | 400px]] [[images/PrePostOptimizationToResponse-Error2.png | 400px]] [[images/PrePostOptimizationToResponse-Error3.png | 400px]]

==== Response time ====
[[images/PrePostMeanRT-Error0.png | 400px]][[images/PrePostMeanRT-Error1.png | 400px]][[images/PrePostMeanRT-Error2.png | 400px]][[images/PrePostMeanRT-Error3.png | 400px]]















--[[KimMeier | KimMeier]] 11:40, 29 September 2010 (PDT) Wrote a really long (as in, long time to execute) script that will output a ton of data. Currently running and debugging. Hope to be able to log stuff by this afternoon! 
* update: script takes a longlong time, and I'm running into problems I don't understand that show up only in very specific instances. Emailed Marcus for help. That's what he gets for being so helpful all the time.
* update again: I wrote a script called RTExtractor and it works. Using ExtractSpecified does not work. Emailed Gordon/Marcus. Script should work now and I'm running it. Takes a looong time.
--[[KimMeier | KimMeier]] 11:44, 5 October 2010 (PDT)Michael is verifying my scripts. 
 | }


== Graphs of error response proportions ==
--[[KimMeier | KimMeier]] 10:22, 27 September 2010 (PDT) Here is a summary of the different kinds of error-responses you can find in ASSET and 5to1. The terminology you need to know corresponds to the TrialLvl columns "ErorType" in 5to1 and ASSET and is as follows:
* ErrorType = 0 (correct trials)
* ErrorType = 1 :: within-category error (eg, correct is A1 but responded A2)
* ErrorType = 2 :: other-category congruent error (eg, responded according to the irrelevant feature's value)
* ErrorType = 3 :: other-category incongruent error (eg, didn't respond like I described above)


Here are some graphs illustrating the proportions of the response types (apologies for the unequal axes). Note that this is error/alltrials, not error/allincorrecttrials.
[[images/ASSET-ErrorProportions-5bins.png | 700px]]
 bin means: 
 type 1   0.3093    0.2162    0.0783    0.0139    0.0186
 type 2   0.1445    0.0338    0.0091    0.0023    0.0038
 type 3   0.1153    0.0232    0.0037    0.0007    0.0012
[[images/5to1-ErrorProportions-equalprop-5bins.png | 700px]]
 type 1   0.2168    0.1172    0.0448    0.0247    0.0136
 type 2   0.0858    0.0206    0.0119    0.0075    0.0048
 type 3   0.0531    0.0078    0.0039    0.0015    0.0019
[[images/5to1-ErrorProportions-unequalprop-5bins.png | 700px]]
 type 1   0.1232    0.0575    0.0371    0.0292    0.0288
 type 2   0.0543    0.0156    0.0112    0.0054    0.0080
 type 3   0.0375    0.0014    0.0004    0.0008    0.0012

== tbd ==

= Older stuff =

* Within = subject answered incorrectly within the same category group (eg, correct is A1, subject responded A2). Congruent = subject answered in the wrong category group, but congruent with what the irrelevant feature indicated (eg, correct is A1 but responded B2, and irrelevant feature indicated B2). Incongruent = subjects answered in the wrong category group, and not congruent with what the irrelevant feature indicated (eg, correct is A1 but responded B2, and irrelevant feature indicated B1).

'''Post-criterion errors:''' Lots of people make 0 (65 people), so there are only a total of 249 errors to look at in this range.

      TotalErrors  WithinGroup    OtherCongruent  OtherIncongruent
  CP   249          198 (82.5%)     40 (16.7%)      11 (4.6%)

'''Post-LP errors by LP number (from LPn to end of experiment):'''
 LP  TotalErrors  WithinGroup    OtherCongruent  OtherIncongruent
  1   2597         2162 (83.2%)    283 (10.9%)     152 (5.9%)
  2   1551         1386 (89.3%)    127  (8.2%)      38 (2.5%)
  3   695          588  (84.6%)    84  (12.1%)      23 (3.3%)
  4   not everyone has a fourth LP so this crashes my script.
(I could get it later if I'm interested specifically but this is just a simple check for now)

Between LPn-CP errors would be a very similar pattern, as all you have to do is subtract the post-CP errors above.

'''Between LP errors'''
 LP   TotalErrors  WithinGroup    OtherCongruent  OtherIncongruent
 1-3   1902         1574 (82.7%)   199 (10.5%)     129  (6.8%)
 1-2   1046         776  (74.2%)   156 (14.9%)     114 (10.9%)
 2-3   856          798  (93.2%)   43   (5%)       15   (1.8%)

I'm glad to see a consistent congruent-incongruent difference as I expected. I'm actually quite surprised that the errors made are vastly to the same category group. This suggests that people are clicking prematurely, that is, in time to see F1, but before they've seen a second feature. In any case, I bet you ''would'' expect to see less attention on Other Relevant Feature on these errors. That seems like it might be a bigger problem in 5to1, where it's even easier to respond. I'm going to look at 5to1 now.

'''Errors, 5to1 (eq condition, CP > 0)'''
         TotalErrors  WithinGroup    OtherCongruent  OtherIncongruent
 LP1-end  1546         1235 (79.9%)    236 (15.3%)      75 (4.9%)
 LP2-end  1139         938  (82.4%)    158 (13.8%)      43 (3.8%)
 LP3-end  520          367  (70.6%)    121 (23.3%)      32 (6.1%)
 LP4-end  408          269  (65.9%)    108 (26.5%)      31 (7.6%)
  CP-end  338          212  (62.7%)    98  (29%)        28 (8.3%)
 LP1-LP4  1138         966  (84.9%)    128 (11.2%)      44 (3.9%)

Interesting. Same pattern. Again, very happy to see the congruent-incongruent difference, but surprised that most errors are within the same group.

'''Errors, 5to1 (uneq condition, CP > 0)''' not divided up by errors on common/rare
         TotalErrors  WithinGroup    OtherCongruent  OtherIncongruent
  CP-end  593          459  (77.4%)    122 (20.6%)     12 (2%)
  LP1-end 1482         1124 (75.8%)    306 (20.6%)     52 (3.5%)
  LP2-end 1245         979 (78.6%)     238 (19.1%)     28 (2.2%)