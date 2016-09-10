

= Log =
[[MarkBlair | MarkBlair]] 09:28, 7 July 2011 (PDT)--
Paper Submitted Yesterday to JEP-LMC. Yay!
Decisions take an average of 60 days. 
http://www.apa.org/pubs/journals/xlm/index.aspx

--
todo | Cover letterDONE

Dear Dr. Martin, 

I am submitting the manuscript “Temporal characteristics of gaze-based information access during category learning” for consideration to be published in the Journal of Experimental Psychology: Learning, Memory & Cognition. This paper is intended as a brief report. The main text of the manuscript is 4,654 words, including references. The manuscript contains four figures and three tables. We have also included online supplementary material for readers interested in our work in more detail. This work is original, has not been published elsewhere, and is not under consideration for publication anywhere else. The data were collected according to appropriate ethical standards, and with approval of Simon Fraser University’s ethics review board.

The manuscript describes an eye-tracking study of category learning in which we report two novel findings. First, we show that attentional optimization is reflected not only in trial-level data such as mean dwell time (which has been shown previously), but in the durations of individual gaze fixations. Second, earlier work has shown that participants tend to produce fixations that are increasingly ordered in time (e.g., fixating Feature 1 before Feature 2). The present study demonstrates that this effect is obtained even when no there is no advantage conferred by the task, and further, that stronger temporal patterns are associated with faster RTs. The overall theoretical message is that categorization models should be extended to account for information access behaviors, and that these behaviors are inherently temporal. The work we describe will be of particular interest to researchers studying category learning. Researchers studying attention in real world tasks, reading, perceptual expertise, and information use in decision-making will also find the paper interesting and relevant. As such, JEP:LMC is an excellent outlet for this work.
'''Log Manager:  Mark'''


--[[KimMeier | KimMeier]] 14:48, 31 March 2011 (PDT) In my investigation of ORIS3 people depending on their irrelevant location, we have:
* Irr location 1: 20 subjects (all learners)
* 2: 15 subjects (2 non-learners)
* 3: 21 subjects (1 non-learner)
* No mean accuracy or RT difference between the groups.

--[[KimMeier | KimMeier]] 11:04, 10 March 2011 (PST) Revisiting oris by widening AOIs to 175 (from 150) and running fixation offset tools.
* ORIS 2: offsets of sliding window 51, excluded [2038 3004 3021 3033 3044 3065]
* ORIS 3: offsets of sliding window 51, excluded [1057 1066 1068 1080] 



--[[KimMeier | KimMeier]] 12:08, 10 February 2011 (PST) From an email I sent.

Some basic stuff. I've just checked out ORIS 2 right now.

ORIS2 (RB)
* 3.4% of trials are empty (no data)
* 18.77% of trials end on funcRel=0 (mean duration 284 ms)
* 66% of trials end on funcRel=1 (relevant, mean duration 351 ms)
* 6.3% of trials end on funcRel=2 (irrelevant, mean duration 318 ms)
* 5.4% of trials end on funcRel=3 (irrelevant, mean duration 285 ms)

Looks like most trials end on funcRel 1, and these are longer.

Question: how long are funcRel=1 fixations when they are NOT the last compared to when they ARE the last fixation?
Answer: 44% of all funcRel=1s are the last fixation (this includes single-fixation trials, of which I am sure there are many). Mean of funcRel=1 when last is 351 ms; and when not last, is 295 ms. In other words, yes, funcRel=1 is longer when it's the last fixation.

Question: is that also the case for the irrelevants (2 and 3)?
Answer: No, not really. Means for funcRel=2 (and =3) are 318ms (284 ms) when they're last, and 337 ms (358 ms) when they're not last. Most of them are not last - 82% (84%) are NOT last (or don't occur on single-fixation trials).

ORIS2 (II)
* 2.5% are empty
* 15.2% end on funcRel=0 (mean duration 213 ms)
* 32% end on funcRel=1 (relevant, mean duration 308 ms)
* 35% end on funcRel=2 (relevant, mean duration 285 ms)
* 15% end on funcRel=3 (irrelevant, mean duration 246 ms)

Again, looks like most trials end on funcRel 1 or 2, and these are longer.
* 25% of all funcRel=1s are the last fixation in a trial. When they're not last, mean duration is 277.
* 25% of all funcRel=2s are the last fixation in a trial. When they're not last, mean duration is 267. (A t-test says this is different from 285, keep in mind the skewed samples; and SDs are on the order of 200)
* 22% of all funcRel=3s are the last fixation in a trial. When they're not last, mean duration is 282.

SO, for both of these it looks like the trend is that fixations to relevant features are longer if they are looked at last. But if they're irrelevant, they're shorter. It may be that people are already thinking about the answer when they glance at an irrelevant feature - some people spend decision time looking at the rel feature, maybe others spend decision time looking around at other features.


--[[KimMeier | KimMeier]] 10:17, 7 January 2011 (PST) '''IMPORTANT NOTE.''' Analysis is being redone on everyone with accuracy above chance. 
* Old "CP" column has been renamed to "CPTrial" and new "CP" column contains 1 if they reach the learning criterion (acc above chance) and NULL if they did not (acc not above chance). This will make it a ''million'' times easier to re-run analysis (rather than creating new column name for my new learning criterion). The data was generated with the script identifyORISnonlearners.m in the projects/oris/revision2analyis folder.
* New data in the Figure Creator folder / Revision figures was generated using generatePerformanceCurveData. New figures were generated using the figure creators: createOris2AccCurves and createOris2ProbCurves for Figure 3; createOrisFixationDurations.m (data needs to be generated with fixationdurationblocks) for Figure 4; createOris3AccCurves and createOris3ProbCurves for Figure 6; createOrisFixationDurations.m (data needs to be generated with fixationdurationblocks) for Figure 7

--[[KimMeier | KimMeier]] 14:03, 16 December 2010 (PST) Collecting some things to look at 

The duration of the attentional blink in natural scenes depends on stimulus category
Author(s): Einhauser W (Einhauser, Wolfgang), Koch C (Koch, Christof), Makeig S (Makeig, Scott)
Source: VISION RESEARCH    Volume: 47    Issue: 5    Pages: 597-607    Published: MAR 2007   

Attentional and perceptual factors affecting the attentional blink for faces and objects
Author(s): Landau AN (Landau, Ayelet N.)1,3, Bentin S (Bentin, Shlomo)1,2
Source: JOURNAL OF EXPERIMENTAL PSYCHOLOGY-HUMAN PERCEPTION AND PERFORMANCE    Volume: 34    Issue: 4    Pages: 818-830    Published: AUG 2008   

Prediction Errors and Attention in the Presence and Absence of Feedback
Author(s): Wills AJ (Wills, Andy J.)
Source: CURRENT DIRECTIONS IN PSYCHOLOGICAL SCIENCE    Volume: 18    Issue: 2    Pages: 95-100    Published: APR 2009   


Wills, A.J., Lavric, A, Croft, G. and Hodgson, T.L (2007). Predictive learning, prediction errors and attention: Evidence from event-related potentials and eye-tracking. Journal of Cognitive Neuroscience. 19, 843-854.


2 papers by Le Pelley and Beesler


----------

--[[KimMeier | KimMeier]] 08:10, 19 August 2010 (PDT) Looking for another interesting eyetracking finding for oris. We are likely stripping the WM stuff and submitting to QJEP, PBR, or JEP:LMC (brief report, I believe). Here's a few exploratory things:
* Probability of fixating irrelevant information (in o2RB, I've simply divided in half to account for the 2 features)

[[images/ORIS2prob4bins.png | width=650px]] 
[[images/ORIS3prob4bins.png | width=650px]]
* For correct/incorrect trials:
[[images/ORIS2probByAcc4bins.png | width=650px]]
[[images/ORIS3probByAcc4bins.png | width=650px]]

* Probability curves over the course of the experiment:

Oris2: [[images/O2ProbCurves.png | width=650px]]

Oris3: [[images/O3ProbCurves.png | width=650px]]

-----

--[[KimMeier | KimMeier]] 07:01, 7 July 2010 (PDT) Oris was submitted on July 6. Woohoo! I put our files and a references folder up on the shared CSLab drive under Publications - ORIS 2&3 Mem & Cognition - Submission 2.

Clean up results once Kim and Marcus do analyses: DUE MONDAY | Bill Chen, Kim}}

Produce and polish all graphs and charts: DUE TUESDAY | Bill Chen}}

Check References and repair as necessary": DUE TUESDAY | Bill Chen}}

Send out for comments:DUE TUESDAY | Bill Chen}}

Clean up and complete replies to reviewers: DUE WEDNESDAY | Marcus Watson, MarkBlair}}

Make Changes based on comments: DUE WEDNESDAY | Bill Chen, Kim}}

One final read-through for typos: DUE WEDNESDAY  | MarkBlair, Kim, Bill Chen, Marcus Watson}}

Submit Revision: DUE WEDNESDAY | MarkBlair}}



todo |  find active learning citation, actively seeking out information | Aaron Ancell}}--[[AaronAncell | AaronAncell]] 15:49, 29 June 2010 (PDT)
*small reviews are here: [[images/RB-vs-II-LitReview#Active_Learning]]


--[[KimMeier | KimMeier]] 12:03, 29 June 2010 (PDT)  I put some papers up on [[images/RB-vs-II-LitReview#Fixations]]: Land 2009; van der Schoot 2008; Kaakinen Hyona Keenan 2003; Underwood Foulsham 2006. It turns out there's a literature on fixations to relevant and irrelevant passages in text (relevance depends on what perspective subjects were told to take). Generally, fixations to irrelevant or unimportant information are shorter than fixations to relevant or important information. On top of that, one WMC study did a reading span test and found that this is the case for low and mid spans, but for high spans, there is no difference.
* I did a quick analysis for our stuff. This is for the entire experiment, each subject's REL mean minus IRR mean. I made scatters so we could see, but basically, there's no fixation-WM relationship with differences.

[[images/O2rbWMvsFixDurationDIFF.png]] 
[[images/O2iiWMvsFixDurationDIFF.png]]
[[images/O3rbWMvsFixDurationDIFF.png]]
[[images/O3iiWMvsFixDurationDIFF.png]]
* ORIS 2 RB: r=0.1568 p=0.3995,   II: r=-0.1043 p=0.6358,   ORIS 3 RB: r=-0.2364 p=0.2661,  II: r=0.0396 p=0.8575

--[[MarkBlair | MarkBlair]] 09:25, 29 June 2010 (PDT)
*Rewrote the intro to address Kims insights
*Discussion draft is done (though it still needs work)

--[[KimMeier | KimMeier]] 07:57, 29 June 2010 (PDT) I am going to be rewriting the RBII section of the GD. First though I am looking through literature to find out what we know so far about fixations to relevant and irrelevant things since that is one of the neater findings of our paper. 

--[[MarkBlair | MarkBlair]] 10:16, 26 June 2010 (PDT) 
* Draft of discussion is almost done.

--[[MarkBlair | MarkBlair]] 10:16, 26 June 2010 (PDT)
* Sent out email bugging everyone to log....

--[[KimMeier | KimMeier]] 15:23, 24 June 2010 (PDT)
 Fixation durations means
 ORIS 3
 
 RB
    304.0717  285.0641  266.2348  259.6217 relevant
    297.1796  264.7482  214.9229  198.5048 irrelevant
 II
    281.8465  261.0824  250.6093  243.2126 relevant
    283.0958  226.0647  210.7922  192.2147 irrelevant




--[[MarkBlair | MarkBlair]] 16:43, 23 June 2010 (PDT)
* made draft of intro.  Lots of smoothing necessary, but I think it says basically what we want to say.  Now for the discussion!
--[[KimMeier | KimMeier]] 11:05, 23 June 2010 (PDT) If you are running optimization numbers for any ORIS experiment, please load Oris2Exclude2.mat for ORIS2, and Oris3Exclude.mat for ORIS3. These are the updated/new corrections things, update your svn to get them. @OptimizationExtractor {2, (subjects), (corrections)} 

--[[KimMeier | KimMeier]] 07:27, 23 June 2010 (PDT) oris3
 	Blocks 1-4			last block:
 	most common strategy		acc	opt	rt	
 RB
 
 0	0	0	0	0	na	na	na
 1	2	2	5	5	0.735	tbd	1192.066
 2	7	15	15	17	0.872	tbd	1842.507
 3	15	7	4	2	0.783	tbd	2613.043
 
 II
 
 0	0	0	1	0	na	na	na
 1	4	1	1	3	0.752	tbd	944.850
 2	4	16	18	20	0.846	tbd	1538.544
 3	15	6	3	0	na	na	na

--[[KimMeier | KimMeier]] 15:54, 22 June 2010 (PDT) oris2
 	Blocks 1-4			last block:
 	most common strategy		acc	opt	rt			
 RB
 
 0	4	2	3	2	0.980	0.333	606.758
 1	15	26	25	28	0.966	0.963	663.261
 2	0	1	2	0	na	na	na
 3	12	2	1	1	0.980	0.463	2564.375
 
 II
 
 0	0	1	1	1	0.660	-0.250	498.047
 1	7	8	10	7	0.741	0.417	791.250
 2	2	6	7	10	0.856	0.818	1147.844
 3	14	8	5	5	0.884	0.334	2093.531



todo | Conduct Remaining Analyses: DUE WEDNESDAY | Kim, Bill Chen}}
*  Average amount of time for relevant and irrelevant fixations (ANOVA) - are RB really longer than II?
* RTs - total RT by condition, first (10 or 50) last (10 or 50), look at absolute # of fixations as they drop



'''Mean Fixation Durations:'''--[[AaronAncell | AaronAncell]] 17:14, 21 June 2010 (PDT)

''Making Tea:'' 0.42 seconds
* Land, M., Mennie, N. and Rusted, J. (1999) "The roles of vision and eye movements in the control of activities of daily living." Perception, 28, p. 1311-1328.

''Reading:'' 0.2-0.25 seconds
* Rayner, K. (1995) "Eye movements and cognitive processes in reading, visual search, and scene perception" In J. M. Findlay, R. Walker, & R.W. Kentridge (Eds.), Eye movement research: Mechanisms, processes and applications (pp. 3-22). Amsterdam: North Holland.

''Music reading:'' 0.37 seconds
*Reported in Land et al. (1999) citing Furneaux, S. (1996) The Role of Eye Movements During Music Reading D Phil Thesis, University of Sussex, Brighton.

''Looking at pictures of mammals, human subjects versus chimpanzee subjects:''
*Fixation durations on face:
**Chimpanzee subjects: ~0.30 seconds
**Human subjects: ~0.70 seconds
*Fixation durations on body:
**Chimpanzee subjects: ~0.25 seconds
**Human subjects: ~0.30 seconds
*Fixation duration on background:
**Chimpanzee subjects: ~0.25 seconds
**Human subjects: ~.275 seconds
***Kano, F. and Tomonaga, M. (2009) "How chimpanzees look at pictures: a comparative eye-tracking study." Proceedings of the Royal Society B, 276, p. 1949-1955.

''Looking through results of a Google search for a piece of information or a webpage:"  0.289 seconds
*Rele, R. and Duchowski, A. (2005) "Using Eyetracking to Evaluate Alternative Search Results Interfaces." Human Factors and Ergonomics Society Annual Meeting Proceedings, p. 1459-1463.

''Doing a visual search task on a large aerial photo:'' Study done by MITRE for the National Geospatial-Intelligence Agency
*Experts: 0.189 seconds
*Novices: 0.260 seconds
**Kurland, L., Gertner, A. Bartee, T., Chisholm, M. and McQuade, S. "Using Cognitive Task Analysis and Eye Tracking to Understand Imagery Analysis." Technical Report: MITRE CORP BEDFORD MA.

''Performing a simple computer task using an employee management system:'' 0.283-0.298 seconds
*Tasks included using an employee directory to find a phone number, customize a portlet by subtracting items, removing a portlet, etc.
**"Goldberg, J., Stimson, M., Lewenstein, M., Neil, S. and Wichansky, A. (2002) "Eye Tracking in web search tasks: design implications" Proceedings of the 2002 symposium on eye tracking research and applications, p. 51-58.

''Driving:''
* Safe urban road: 0.389 seconds
* Dangerous rural road: 0.623 seconds
**Chapman, P., Underwood, G. (1998) "Visual Search of Driving situation: Danger and Experience." Perception, 27, p. 951-964.






--[[KimMeier | KimMeier]] 12:19, 21 June 2010 (PDT) Average fixation durations over quarters of the experiment.


[[images/O2rb.png]]
[[images/O2ii.png]]
[[images/O2all.png]]
[[images/O3rb.png]]
[[images/O3ii.png]]
[[images/O3all.png]]

--[[MarkBlair | MarkBlair]] 18:54, 19 June 2010 (PDT)

* IDEA: When we discuss the fixation times and durations, we should compare to reading, and to tea-making or other kinds of tasks. How long do people fixate in these kinds of tasks? 

--[[MarkBlair | MarkBlair]] 16:32, 19 June 2010 (PDT) 
*Cleanup up TODO list. 

--[[MarkBlair | MarkBlair]] 16:16, 19 June 2010 (PDT) 
worked on document. 
* added sections to o3 results
* striped out DAO references from the intro
* striped out DAO references from the discussion
* misc. small changes

--[[KimMeier | KimMeier]] 15:03, 18 June 2010 (PDT)
To do:
*  Average amount of time for relevant and irrelevant fixations (ANOVA) - are RB really longer than II?
* RTs - total RT by condition, first (10 or 50) last (10 or 50), look at absolute # of fixations as they drop
* Description of number (1, 2, 3) of dimensions accessed/ used (consider looking at plots)
* Modelling - RASHNL, how do attention shifts relate to changes in acc? CP & OP for models too
* Euclidean distance for first 50 trials 

--[[KimMeier | KimMeier]] 09:56, 18 June 2010 (PDT)
*[[images/FixationtimeMeans-ORIS2-rb.png]][[images/FixationtimeMeans-ORIS2-ii.png]]
*[[images/FixationtimeMeans-ORIS3-rb.png]][[images/FixationtimeMeans-ORIS3-ii.png]]


--[[KimMeier | KimMeier]] 15:12, 15 June 2010 (PDT) Updates: Today we looked at change data. It's very messy and sensitive to noise. We talked about the differences between diffing binned data (bin the data, and get the diffs between those bins) vs. binning diff data (diff on the individual trials, then bin that data). It seems that the former looks cleaner but is rather insensitive to things, while the latter is more sensible but very very sensitive to noise and fluctuations. (That's only simplifying things - Bill can probably write a better thing about this.) In the meantime I have also done some graphs so we can compare raw data vs. binned data vs. smooth(9) (note that smooth 10 forces smooth 9 because smooth needs to be an odd number) data vs. smooth(21) data. See images below. I like smooth 21 because it preserves a lot of the beginning-stuff as well as shows a strong trend much similar to the binned data. It's not as sensitive to single errors made. (For more information on smooth check matlab - it is essentially a lowpass filter) Filtering data in this way seems sensible, next is to diff the smoothed data.

*  [[images/O2II2035RAW.png]]
*  [[images/O2II2035SMOOTH10.png]]
*  [[images/O2II2035BINSOF10.png]]
*  [[images/O2II2035SMOOTH21.png]]

--[[KimMeier | KimMeier]] 13:43, 14 June 2010 (PDT) I made some scripts that will output individual graphs of proportion spent on each feature (either duration or absolute number). They make plots of each subject with either proportion of fixation time to each feature (proportion duration), or the proportion of absolute number of fixations to each feature (proportion number). They are booth smoothed to 15. CPs are marked on each graph. To make these graphs you can call plotAllDurationProportions(binsof) and plotAllNumberProportions(binsof) where binsof = the number of trials you want in each bin (I used 1 so that I wouldn't bin to anything). These scripts plot smoothed data, but they are currently set up so you can comment the necessary sections if you want to stop it from smoothing the data and simply plot binned data. They're up on the SVN. These scripts use the scripts DurationProportionData(binsof) and NumberProportionData(binsof) respectively. Because when you do a gnarly call with the proportion extractors, the information is given in a 1x3 cell (each corresponding to feature 1 data, feature 2 data, and feature 3 data), I wrote these scripts so that it would be grouped by subject rather than by feature. For each condition it gives you an nx1 where each n is a matrix of one individual subject's fixations to 1, 2 and 3 over time. These are up on the svn now too.


--[[MarkBlair | MarkBlair]] 11:53, 11 June 2010 (PDT)Marcus and Mark met and discussed the data. We agreed that refocusing is the best idea. 
*mark is going to look at changes in acc compared to changes in durations..


--[[KimMeier | KimMeier]] 13:42, 9 June 2010 (PDT) Mean proportion of fixation duration to each feature in each condition
[[images/ProportionFixationso2rb.png | 750px]]
[[images/ProportionFixationso2ii.png | 750px]]
[[images/ProportionFixationso3rb.png | 750px]]
[[images/ProportionFixationso3ii.png | 750px]]


--[[KimMeier | KimMeier]] 09:58, 9 June 2010 (PDT) Absolute number of fixations to relevant and irrelevant features
[[images/AbsoluteRelIrrelo2.png]]
[[images/AbsoluteRelIrrelo3.png]]


--[[KimMeier | KimMeier]] 08:50, 8 June 2010 (PDT) ORIS meeting June 7.  Looks like WM has a relationship with overall optimization (for II) and pre-criterion optimization (for II, and for everyone, but not for RB alone) in o2. Although the regression models didn't pick up the condition difference, so we originally thought condition didn't matter, we can see now that it's not really so clear-cut. In o3, WM has a relationship with CP, overall accuracy, OPminusCP, and pre-criterion optimization (but probably because of relationship to CP) - all of these for everyone, and for RB, but not for II alone. So it looks like a picture is KIND OF emerging - in Experiment 1, there's optimization-related WM stuff for II categories, and in Experiment 2 there's accuracy-related WM stuff for RB categories. These are interesting trends but what's the story going on? Additionally, have some problematic data for DAO, because of the new fixation tables, we now have significantly greater than 0 optimization for subjects in o2 RB. Before, we only analyzed 26 RB subjects, but with the new fixation tables we were able to include two more people because they now have enough pre-criterion optimization data to look at. Including them doesn't change the mean pre-cp opt (.11) but it does lower the SD slightly. As a result, it's now significant. This is not *really* a problem in the sense that if DAO doesn't "exist" then we don't want to claim it does. However, need to think about how we frame this problem. Our data is still important in the sense that no one has done this before. Some notes:

- Make sure Experiment 1 II corrections are being applied to the right trials

- Look at absolute # of fixations to irrelevant dimensions as a new optimization measure

- Talk about what correlations to test

- Test them

Overall: potentially less focus on DAO, more focus on "no one has looked at this before"

* To-dos currently: Kim is creating two data extractors (one to tell you if a participant fixated or did not fixate on relevant or irrelevant features; one to output the absolute number of features fixated irrelevant). Then Bill will do opt correction correction. 

--[[MarkBlair | MarkBlair]] 11:16, 3 June 2010 (PDT)  ORIS meeting 2ndJune .  Attending: Mark, Kim, Bill
- The model fits were not good fits, generally, although if you take the subjects that fit well it jives with our story. We will not include this in the Results section, but will report this in our cover letter. (ORIS 2 is done, ORIS 3 will be done)

- Keep the same regression analyses with interactions but also include the individual r tests. (they kind of conflict, so we will be re-writing these sections rather than editing them)

- OP error was identified. Will be fixed tomorrow morning (trials are off by a few - same general pattern of results). Kim is uploading new OP tomorrow morning.

- CP ORIS3. is it possible to have a CP that are marginally significantly different while having nearly identical overall task accuracy? We need to explain. Bill will verify my createORIS3spss script to make sure the real numbers are being pulled off the table, and second, looking at the table and CP generating script.

Kim and Bill will convene tomorrow - Bill will give Kim a to-do list for tomorrow morning and they will meet around 10ish.

--[[KimMeier | KimMeier]] 10:15, 3 June 2010 (PDT) Making scatter of CP vs accuracy over last 50 trials for both exps

--[[KimMeier | KimMeier]] 07:45, 3 June 2010 (PDT) New OP values have been uploaded - all using [o2OP] = findORIS2OPs(.3,6) and [o3OP] = findORIS3OPs(.3,6). That means OPs are the first of the trials where subjects get greater than .3 optimization six times in a row. We looked at how doing more/less affects the data, and even going up to 12 in a row doesn't move the OP numbers much at all.

--[[KimMeier | KimMeier]] 15:39, 29 May 2010 (PDT) CPOcrit on the sql table now reflect the first of six consecutive trials that have optimization above .3 (skips NaN trials). The columns accfitslope, accfitinflection, optfitslope, optfitinflection reflect Bill's modelling numbers. He is currently working on a new set because there are quite a few subjects getting extreme values (1 or 200 for o2, 1 or 360 for o3). He will upload that soon. Currently, OP and CP fit generally well with opt inflection and acc inflection:

 ORIS 2:
 OP vs opt inflection   RB .9769, p<.001   II .8355 p<.001
 CP vs acc inflection   RB .85, p<.001     II .40, p=.065
 
 ORIS 3:
 OP vs opt inflection   RB .6415, p<.001   II .9537, p<.001
 CP vs acc inflection   RB .9179, p<.001   II .6247, p=.0019

The new numbers will exclude fewer people so we can get a better sense of how it fits.

--[[KimMeier | KimMeier]] 12:06, 28 May 2010 (PDT) I am going through potential criteria for OPs. It was on the log, but there's a lot of pictures. See [[images/ORIS2 OP Tests]]

--[[KimMeier | KimMeier]] 12:37, 26 May 2010 (PDT) Mark and I began working on the response letter. Some points: check cited WM papers for their general Ns and effect sizes; look again for all studies looking at working memory and category learning; look for WM's role vs task difficulty, revisit Engle & Kane 2004; double check Sobel, Gaissmaier, Ricks, for the effects they found. Think about strategies.

Bill has OK'd the data so I am now running some basic stats!


--[[KimMeier | KimMeier]] 09:10, 26 May 2010 (PDT)
* [[images/State-trace analysis]] explains the method for anyone interested.
* createORIS2spss and createORIS3spss are up on the SVN in the oris project folder.
* I have written a script (verifyFixTimes) that will check any experiment's gaze durations against fixation durations. Currently it identifies trials that have longer FixLvl durations than valid GazeLvl durations. It has identified that we do in fact have trials that are longer on the fix level than gaze. There tends to be multiple trial errors for the same subject. Here are the first handful of ORIS2 subjects (with associated trials):
** 2013: 4 7 8 9 10
** 2016: 120
** 2024: 18 25 35 69 108 125
** 2026: 187
** 2028: 3 74 80 82 87 94 98 99 100 101 102 103 105 111
** 2030: 62
** 2032: 31 50 52 53 68 71 78 117 120 122 141 176 194
** 3033: 3 5 6 7 12 15 3051 139 172 
** 2034: 198
** 2037: 81 96 129
** 2038: 10 21 22 25 28 32 35 8 49 109 111112 118 119 125 134 136 158 159 169 172 173 197 198 199 200
* etc...
* A total of 167 trial errors (in 35 subjects) in ORIS2, and 115 trial errors (in 25 subjects) in ORIS3. 

I hand checked a few trials, here are the differences between Gaze < Fix:
* 2013(8) - 327.3742ms
* 2016(120) - 129.1764ms
* 2024(108) - 114.4422
* 2030(62) - 30.6334
* 2032(78) - 30.5412
* 3033(139) - 15.6547
* 2034(198) - 884.6927
* 2037(129) - 31.3432
* 2038(197) - 48.0737

I wrote a script (verifySpecificTrials) which takes the OUTPUT of the above script, and checks TOTAL gaze (includes valid and invalid trials) against Fixation Duration, JUST FOR TRIALS IDENTIFIED BY THE ABOVE SCRIPT (otherwise this would take ages) -- on the server's workspace you'll find a matrix with [Subject Trial# TotalGaze TotalFixation Differencebetweenthem] - one for each ORIS2 and ORIS3. In all cases, the gaze level is longer than the fixation level, so we basically just need Bill or Gordon to verify that these trials are the way they are because of the blink thing implemented. At this point we can begin ORIS analyses.


--[[KimMeier | KimMeier]] 09:44, 14 May 2010 (PDT) I have a document outlining the relationships between WM, CP, OP, OP-CP for everything (scatters, hists, etc) but based on old OP numbers outlined below. The new OP numbers will be determined with the same method, but Bill/Calen are currently examining the fixations upload script (details should be somewhere on another log) so they are no longer correct. They're correct-ish, though, as the fixations script will not change the numbers much at all. Also, looked at Acc minus Opt for ORIS3 (oris 2 is not functional right now, functional relevance/locations aren't matched up) and optimization on correct/incorrect trials. I will need to redo things when the fixations things are settled so I won't bother posting them yet.
* '''State trace analysis update:''' Scott Brown and authors have a tutorial here: http://science-it.newcastle.edu.au/~sdb231/publications_page.html that is extremely useful. In summary, state trace analysis is done on experiments that are designed for state trace analysis. It's a three-factor design: state factors (indicator variables/performance measures - could be acc, opt, etc), dimension factors (manipulated variables/conditions - could be RB, II, etc), and trace factors (designed to trace performance - needs to have a monotonic affect on your performance measures - could be exposure durations, etc.... the point is we don't have any of these to trace performance on). As such, state trace is not applicable to our data. It would be interesting to design an experiment using state trace analysis for sure, but I believe the reviewer was not pointing us to the Newell and Dunn paper as a suggestion that we use this to analyse our data, but only to argue that evidence is "not clear cut".

--[[KimMeier | KimMeier]] 08:28, 12 May 2010 (PDT) For o2 RB subjects, mean(CP-OP) is -6.7667. For II subjects, mean(CP-OP) is 36.9545. These are significantly different, t(50)=4.1648, p<.0001. We expect this, given we are looking for delayed attentional optimization in RB but not II. In RB, some people are not completely delaying (scores above 0; still need to think about the appropriateness of .4 as an opt point criterion value). Everyone except one crazy person starts optimizing before reaching CP in II. Histograms:
* [[images/Hist-rb-CPmOP.png]]
* [[images/Hist-ii-CPmOP.png]]
* Without that II crazy person, II mean CP-OP is 44.5238. Now, does working memory contribute to this score? No. Scatters:
* [[images/Scatter-rb-WMvsCPmOP.png]]
* r = -.1729 p = .3610
* [[images/Scatter-ii-WMvsCPmOP.png]]
* r = -.0407 p = .874
* Ignoring condition, r = -.1504 p = .2872. How about simply WM against OP?
* [[images/Scatter-rb-WMvsOP.png]]
* r = .1531 p = .4192. After removing two outliers (OP>3std), r = .3715, p = .0516. 
* [[images/Scatter-ii-WMvsOP.png]]
* r = .3030 p = .1704. After removing one outlier, r = .2564, p = .2618.
* Ignoring condition, r = .2143 p = .1270. Removing 3 outliers, r = .2435, p = .0918. (Sorry those images aren't identical sizes/scales, I did them quickly. Plus, matlab saves image sizes based on the size of your window. odd)


--[[KimMeier | KimMeier]] 12:56, 11 May 2010 (PDT)
* In ORIS2ExpLvl there is a column called CPOcrit (CP-suffix so that I can call it easily from gnarly). These numbers were generated with the script findORIS2OPs. All 200 trials were binned to 25 (this bins have 8 trials) -- I'll call these "opt blocks". The number in this column reflects the trial# of the beginning of the optblock in which subject got an opt score above 0.40 (hence the term "crit" - based on criterion rather than change). Originally I was going to look at the largest increase in optimization. However, because of noise, the largest increase may not be the first increase. It's possible to do something that looks at the earliest large increase of course, but an eyeball of the data suggests that most people's first substantial increase takes their optimization score over .40 anyway. Currently looking at acc surrounding these optimization points.
* Using LEARNERS ONLY (although everyone has a CPOcrit), with this as an anchor point:

            Pre        Post
 
 RB   Acc: .8047 Acc: .9653
      Opt: .3441 Opt: .9259
 
 II   Acc: .6673 Acc: .8147
      Opt: .2828 Opt: .6782

* EDIT: '''CPOcrit now is blocks of 4 trials''' rather than 8 trials. New numbers:

            Pre        Post
 
 RB   Acc: .7672 Acc: .9640
      Opt: .2567 Opt: .9066
 
 II   Acc: .6203 Acc: .8061
      Opt: .2223 Opt: .6602



--[[KimMeier | KimMeier]] 12:16, 7 May 2010 (PDT)
* Accuracy, Optimization, and Accuracy minus Optimization (AMO graphs - opt is scaled from 0to1 instead of -1to1) on the SVN, Oris2PlotAllTrials and Oris3PlotAllTrials
* ORIS 2:
* [[images/O2AccAllTrials.png]]
* [[images/O2OptAllTrials.png]]
* [[images/O2AccMinOptAllTrials.png]]
* ORIS 3:
* [[images/O3AccAllTrials.png]]
* [[images/O3OptAllTrials.png]]
* [[images/O3AccMinOptAllTrials.png]]

--[[KimMeier | KimMeier]] 10:22, 7 May 2010 (PDT)
* Marcus and I talked about looking at information around the CP. Below is ORIS2 data followed by ORIS3 data. The graphs are centered around participants' CPs. They show the five trials before the CP, the CP block of 13 (oris2) or 9 (oris3) correct trials in a row, and 20 trials after this.
* ORIS 2:
* [[images/O2AccAroundCP.png]]
* [[images/O2OptAroundCP.png]]
* [[images/O2AccMinOptAroundCP.png]]
* ORIS 3:
* [[images/O3AccAroundCP.png]]
* [[images/O3OptAroundCP.png]]
* [[images/O3AccMinOptAroundCP.png]]

--[[KimMeier | KimMeier]] 10:06, 6 May 2010 (PDT)
* Problem: trying to sort out non-learners. Paper says: 68 ss total, 54 learners. This leaves 14 non-learners. SPSS sheet from Mike's computer has 11 non-learners. ORIS2ExpLvl has 17 non-learners. I am logging this problem because we need to make sure the solution is logged.
* Solution-ish: 71-17=54 learners on table; 65-11=54 learners on SPSS sheet; not a discrepancy. The subjects on the table but not in SPSS are: 2030, 2032, 3069, 3019, 3067. These all have overall acc < .57. 2030 and 2030 are people with bad gaze data < .75 (on cursorx) 3019 has .77, but as said, is a random responder. 

--[[KimMeier | KimMeier]] 09:12, 5 May 2010 (PDT) 
* I have two documents going currently: a response letter (with notes on who is doing what) and a revision of the document. See me for them if you want them. In the meantime I'll be editing them and checking in with Bill re:progress, and sharing with everyone on Thursday.
* Stats: in order to sort out the proper p values, I am redoing some stats because I can't find output files. Will email Mike, also redoing and documenting.

--[[KimMeier | KimMeier]] 13:22, 3 May 2010 (PDT) Two useful resources, maybe:
* See p. s18/s19 – tasks account for generally the same variance. ''Engle RW (2010) Role of Working-Memory Capacity in Cognitive Control CURRENT ANTHROPOLOGY 51 S17-S26.''
* "simple and complex span typically have correlations with higher order cognitive abilities that are similar in magnitude, especially when controlling for other variables (such as scoring). In particular, simple and complex span tasks demonstrate similar predictive utility when variance from long lists in simple span is included in the data. Across both experimental and differential perspectives, the evidence reviewed here suggests that simple and complex span largely measure the same basic processes; thus, the notion that STM and WM are largely different constructs is not warranted (see also Colom, Rebollo, et al., 2006). Rather, our review suggests that the variance common to simple and complex span is responsible for their predictive power (see also Kane et al., 2004)." Unsworth & Engle 2007 psych bulletin

Quick review of people citing Aospan article by Unsworth et al. in reverse chronological order, used ONLY Aospan:
* Uses Aospan only vs. mindfulness training program. ''Jha AP et al. (2010) Examining the Protective Effects of Mindfulness Training on Working Memory Capacity and Affective Experience EMOTION 10(1) 54-64.''
* Uses Aospan only vs. text comprehension. ''Sanchez CA, Wiley J (2010) To Scroll or Not to Scroll: Scrolling, Working Memory Capacity, and Comprehending Complex Texts HUMAN FACTORS 51(5) 730-738.''
* Uses Aospan only vs. trait anxiety, worry, and task-switching. ''Johnson DR (2010) Attention Set-Shifting and Its Relationship to Anxiety and Emotion Regulation EMOTION 9(5) 681-690.''
* Uses Aospan only vs affect, aggression, and a shooting task. ''Kleider HM, Parrott DJ (2009) Aggressive shooting behavior: How working memory and threat influence shoot decisions JOURNAL OF RESEARCH IN PERSONALITY 43(3) 494-497.''
* Uses Aospan only vs. trait anxiety, dual-task performance. '' Johnson DR, Gronlund SD (2009) Individuals lower in working memory capacity are particularly vulnerable to anxiety's disruptive effect on performance ANXIETY STRESS AND COPING 22(2) 201-213.''
* Uses Aospan only vs. prediction task. ''Gaissmaier W, Schooler LJ (2010) The smart potential behind probability matching COGNITION 109(3) 416-422.''
* Uses Aospan only vs. psychotropic placebo, misinformation monitoring ''Parker et al (incl Engle) (2008) Psychotropic placebos reduce the misinformation effect by increasing monitoring at test MEMORY 16(4) 410-419.''
* Uses Aospan only vs visual search ''Sobel KV, Gerrie MP, Poole BJ, Kane MJ (2008) Individual differences in working memory capacity and visual search: The roles of top-down and bottom-up processing PSYCHONOMIC BULLETIN & REVIEW 14(5) 840-845.''
* Uses Aospan only vs. false memories ''Gerry MP Garry M (2007) Individual differences in working memory capacity affect false memories for missing aspects of events MEMORY 15(5) 561-571.''


--[[KimMeier | KimMeier]] 10:32, 8 March 2010 (PST) I put the PDFs of our references on the external. CSLab\Publications\ORIS 2&3 Mem & Cognition\References


--[[CalenWalshe | CalenWalshe]] 12:35, 1 February 2010 (PST) | pre wordy still section | Bill Chen}}

--[[CalenWalshe | CalenWalshe]] 12:35, 1 February 2010 (PST) | Grammar: clean up AOSPAN description, optimization definition with penalty, wordy still wordy section, conclusion | Mike Wood}}

--[[CalenWalshe | CalenWalshe]] 12:35, 1 February 2010 (PST) | Intro to Exp 2 | Marcus Watson}}

--[[CalenWalshe | CalenWalshe]] 12:35, 1 February 2010 (PST) | Clean up the end of the introduction - describing our categories and our task | MarkBlair}}

--[[CalenWalshe | CalenWalshe]] 12:35, 1 February 2010 (PST) | Email Lewandowsky for the most recent status of his paper | MarkBlair}}

--[[CalenWalshe | CalenWalshe]] 12:35, 1 February 2010 (PST) | New black and white figures once the numbers are confirmed by Bill | MarkBlair}}

--[[CalenWalshe | CalenWalshe]] 12:35, 1 February 2010 (PST) | 100px in VA | Kim}}

--[[CalenWalshe | CalenWalshe]] 12:35, 1 February 2010 (PST) | Kim section | Kim}}

--[[CalenWalshe | CalenWalshe]] 12:35, 1 February 2010 (PST) | Appendix | Kim}}


--[[MarkBlair | MarkBlair]] 11:45, 29 January 2010 (PST) I updated the FigureCreator script to be black and white, as well as to use the new improved (in the sense that we're pretty sure it's not wrong) data. 
I committed the script to the SVN Projects>Oris>FigureCreatorsForOrisManuscript. The script 'OrisManuscriptGraphsCreator.m'  takes the data from a spreadsheet (made by mike and modified by me) and makes these four figures. All associated files are in that folder. 

--[[MarkBlair | MarkBlair]] 11:45, 29 January 2010 (PST) Bill, you are bad for not logging!

--[[BillChen | Bill]] 14:34, 13 January 2010 (PST)
findORISCriterion.m under the SVN ORIS folder did not give us the right criterion.
findORISCriterionFromMarcusComputer has also been assume to be incorrect.

Do not use until further notice.


--[[BillChen | Bill]] 15:10, 22 December 2009 (PST)

Since this is somehow not logged: We got rid of, in all the SQL tables, 12 subjects with less than average 75% gazecollected, and 14 subjects with less than 360 trials.

There were 82 subjects in total, 9 "useable" nonlearners, 47 useable learners.

--[[BillChen | Bill]] 12:16, 19 November 2009 (PST)

One possible explanation for what Ospan predicted in ORIS2 and 3:

ORIS2:
- Easier tasks so WMC doesn't help (DeCaro found WMC helping learning in similar category structures, but their stimuli seem more complicated)
- Extra WMC is utilized for double checking (people with more WMC could afford to be more cautious and so they did) therefore lead to lower optimization precriterion. Once they got it, they didn't need to double check anymore, therefore opt was the same as low-span postcriterion.

ORIS3:
- Harder tasks so WMC helps
- No extra WMC to be utilized

[[Marcus | Marcus]] 12:44, 12 November 2009 (PST)

Did a quick analysis to check our main finding of pre-learning optimization.  I looked at subjects' optimizations prior to their first LP, which is the earliest possible measure of learning we have. In fact, for ORIS3 this is even earlier than it should be, because our LPs kind of suck and clearly allow subjects to reach them way too early (thus there are a number of subjects whose first LP is trial 1). So by using pre LP 1, I think we are definitely looking at stuff that is going on prior to much knowledge of the category structures.  

Anyways, for RB subjects they have a mean optimization of .14 pre LP1, and for II subjects an optimization of .23.  Both are significantly different from 0, but not from each other.

I would say this removes the last shadow of a doubt from the claim that we have genuine optimization before category learning.


--[[KimMeier | KimMeier]] 15:51, 5 November 2009 (PST)
Analysis based on survey data.

FOR SUBJECTS IN BOTH CONDITIONS
* Knowing irrelevant: no significant difference between RB and II (t < 1)
* '''Knowing a rule: .91 RB, .65 II -- t = 2.054, df = 30.56, p < .05 (unequal variances)'''
* Knowing irrelevant: no significant differences for optimization (pre-CP, post-CP, last 100, all).
* Knowing rule: no significant differences for optimization (pre-CP, post-CP, last 100, all).

FOR SUBJECTS IN RB CONDITION
* Knowing irrelevant: no significant differences for optimization (pre-CP, post-CP, last 100, all).
* Knowing rule: no significant differences for optimization (pre-CP, post-CP, last 100, all).

FOR SUBJECTS IN II CONDITION
* '''Knowing irrelevant: 1.00 II-strategy, .69 RB-strategy -- t = 2.309, df = 12, p = 0.040 (unequal variances)'''
* Knowing a rule: no significant differences between strategy (.57 II and .69 RB, t < 1)

* '''Knowing irrelevant: didn't know: pre-CP opt = .48, did know: pre-CP opt = .19 (p = 0.078)'''

* Knowing irrelevant: no significant differences for optimization (post-CP, last 100).
* Knowing rule: no significant differences for optimization (pre-CP, post-CP, last 100).


--[[BillChen | Bill]] 14:55, 5 November 2009 (PST)
*Kim will write the method section
*Marcus will look at the data more
*Mark and Bill will start writing an introduction

[[MikeWood | MikeWood]] 14:27, 3 November 2009 (PST)
Took a second look at the analyses, with assumption checking and all that good stuff.

1. Regression of CP(9) on ospan, condition, and their interaction.
*This was slightly up in the air for a bit; when all three predictors are included in a regression model, condition becomes a significant predictor. However, there was significant multicollinearity; the VIF was over 20 and the Tolerance was extremely low. By centering the ospan predictor and the interaction term, the assumption of independent predictors was (mostly) satisfied, VIF was back in the normal range, and condition was again nonsignificant. So this one checks out. With all three predictors (centered): t(44) = -3.18, p < .005.
*There were no weird residuals (>2 SDs) so we can be fairly confident that the regression coefficients are not attenuated (or inflated) by outliers.
2. No effect of condition on CP(9)
*Not a complicated analysis. For RB, N=31, M=58.29, SD=10.75. For II, N=25, M=60.28, SD=13.67. t(54)= 0.61, p > .50.
3. No effect of condition on pre/post-CP optimization
*Also checks out. I suspected there might be some kind of suppression relationship going on with CP seeing as CP is correlated with pre-CP optimization, but condition remains extremely nonsignificant even when controlling for it.
4. Pre-CP optimization greater than zero.
*Yeah there's nothing complicated here. Mean = 0.29, SD = .328, t(46) = 6.11, p < .001.
*Should we include optimization over the experiment by non-learners in this figure? The whole thing is pre-CP for them.
'''Additional analyses?'''
*Ospan is negatively correlated with pre-CP optimization. r = -0.341, p < .05
**This relationship is not the artifact of an interaction; the ospan term remains significant if condition and centered interaction are added.
**Goes nonsignificant if CP is included.
*Ospan does not predict post-CP optimization on its own, but in a regression model that factors out the contributions of condition and the interaction of the two, it becomes significant (p = .043). Again it's negatively correlated, independent of condition.
**This appears to be due to a marginally significant interaction (p = .12) that masked the relationship. Going to have to do some reading on this.
*Something is weird with Subject 1070. Learner, but with very negative optimization both before and after criterion - very odd, and might be throwing off a lot of our analyses. Going to look at the individual subject data to see if there's anything especially odd going on.
**Had a decent number of errors, but no more than a lot of other subjects. But looking at the data it seems like the calibration might be off - if the fixation locations are accurate then this person spent several seconds each trial just staring at nothing. There were several correct trials where he'd spend half a second looking at the irrelevant feature, another half a second looking at nothing, then respond correctly. Totally impossible unless he's doing some kind of weird covert attention thing or the eyetrack data is screwy.


[[KimMeier | KimMeier]] 17:57, 2 November 2009 (PST) Kim is going to look up references on task difficulty, performance, strategy and have some info on Tuesday. 

[[MikeWood | MikeWood]] 14:15, 2 November 2009 (PST)
*Hand checked optimization and CP across many different subjects - have found no problems. Optimization calculations seem right, and the CPLate column in the ORIS3ExpLvl table corresponds to CP(9). When there was a discrepancy between Gnarly and the SQL check scripts, it turned out Gnarly was right.
*We should be good to go ahead with confirming the analysis - need a doublecheck from Kim first?

--[[MarkBlair | MarkBlair]] 11:00, 30 October 2009 (PDT)

Key First-Pass Findings. 

1. Ospan predicts CP(9); No effect of condition, no interaction. 

2. No effect of condition on CP(9). 

3. No effect of condition on Pre/Post CP opt. 

4. Pre CP opt is greater than 0.


--[[MarkBlair | MarkBlair]] 08:22, 30 October 2009 (PDT)

The first pass of data analysis has been done, and there seems to be enough to go on. 
Bill is going to be first author on the paper, probably aimed at Memory and Cognition. 
Marcus, Mike and Kim (probably) and myself will be on the paper. 

Note: Kim has confirmed that she'll help with the paper. -Bill, Oct 30th, 2009

'''Todo:'''
Kim, and Mike - confirm the data are accurate by handchecking several subjects on each of the key measures - CP(9), Ospan, PreCPOpt, PostCPOpt etc. 

Mike - once data have been verified, run key analyses again, verifying that assumptions have been met and that results are correct. 

Bill - coordinate all efforts, and otherwise manage the project. 

Bill - compile list of RECENT work (stuff not in the Oris2Paper). 

Mark, Marcus, Bill - Work on an outline for introduction. 

Mark - outline main findings from yesterday's analysis [done--[[MarkBlair | MarkBlair]] 08:42, 31 October 2009 (PDT)]


[[Marcus | Marcus]] 10:37, 22 October 2009 (PDT)

We did all the checks in the entry below.  The data is legit, but not particularly exciting as of yet.



[[Marcus | Marcus]] 14:00, 9 October 2009 (PDT)

Some random thoughts on things we need to do:

check accuracy pre and post LP - if there isn't a big difference there's a big problem

check optimization during the first 10 trials - if it isn't close to 0 there's a problem

make a new trialselector for trials around lp -shouldn't be very difficult


--[[BillChen | Bill]] 10:55, 9 October 2009 (PDT)

Log for yesterday:

We have II subject classification from models (IIStrat, 1 = II, 2 = H or I strategy, 0 = RB condition) up at SQL.

We have LPs for each category up in SQL. Boundary is 5. Learning point criterion is 6.

Pre-LP point optimization from H or I is close to RB, and lower than II, but this is no longer true when non-LPlearners (people without all four learning points) were excluded (damn). Well non-LPlearners were excluded, optimization for pre-LP optimization in all conditions is around .3, which is oddly high (as high as the Eyetrack3 post-CP optimization).

We'll try to confirm the figures and keep on looking for interesting things.

--[[BillChen | Bill]] 18:05, 24 September 2009 (PDT)

Modeling:

We have differential decent to good fits with H and I models for each subject.

The fminsearch doesn't seem to be able to change to parameter for the prototype model. We're looking into it. Mike think it's not tolerant enough and that there's definitely something fishy about this.

-LC

--[[BillChen | Bill]] 16:42, 24 September 2009 (PDT)

Bounadry Exclusion:

We have a function that looks at the accuracy of excluded and non-excluded trial given any distance from boundary.

The mean accuracy on non-excluded trials on RB is consistently lower than that of II, and the standard deviation of mean accuracy between subjects is much higher. So my guess is that RB has more people that performed badly. Hopefully our new learning criterion will rule out those people, and get RB and II accuracy closer together.

-LC

Edit: "Bounadry" is the cool way of saying "boundary". - Oct 09 09

--[[BillChen | Bill]] 14:11, 18 September 2009 (PDT)

Marcus said we should only look at accuracies of trials at the end to determine the distance-to-boundary for trial exclusion in LP.

Currently my script looks at the last 60 trials. If we want to test lots of different ones I could change that into a variable.

The script gets a distance as an input and outputs the mean amount of trials being excluded in that 60 trials across subjects, the mean accuracy of trials excluded, and the mean accuracy of trials not excluded. I also have some code to separate these results into rb group and ii group (they have been rather close so far).

On the bug free first test run with distance at 5 (5 included on exclusions):

Trial excluded:
RB 7.4 out of 60, II 8.1 out of 60

Accuracy on excluded:
RB 75% II 85%

Accuracy on trial not excluded:
RB 54% II 52%

We could probably raise the distance a little. Also I need to verify my results.


--[[BillChen | Bill]] 14:57, 15 September 2009 (PDT)

Two Main Things So Far:
* Modeling:
** Use modeling to separate subjects using II and RB learning strategies in II condition.
** Use modeling to show our manipulation of II and RB worked similar to Ashby and Maddox's manipulations
** Progress so far: We are closer to understanding what the models are doing. We have verfied functions to prepare data for the models.
** Current problems: The fit values do not fall nicely into distinct groups. And in general, we don't know how the models work nor how the model fitting works.
** To do: Go through model parameters in more details.
* Factor out the effect of discriminability in accuracy
** Make learning points that exclude trials during which the subject made an incorrect response purely due to his/her inability discriminate between feature values.
** Progress so far: We have verified functions to get learning points.
** To do: Determine a good exclusion criterion. Factors to consider: accuracy of trials excluded (keep low), number of trials excluded (keep low). Next step: Determine a good learning point. Factors to consider: number of subjects excluded (keep low); number of trials excluded (keep low).

--[[MarkBlair | MarkBlair]] 09:53, 24 August 2009 (PDT) 
* still working on it.  I'm slow at coding and was sick all weekend. Ug. 

--[[MarkBlair | MarkBlair]] 14:59, 19 August 2009 (PDT)
* After discussing it with Marcus, we decided to calculate LP differently. Because participants are having trouble discriminating stimuli near the boundary. 
We decided to filter out trials with stimuli near the boundary (within about 7 units). Outside this point subjects get about 90% correct. 
I'm now writing a script "findORISlpsDistanceFilter.m" that will do this. It's in the ORIS folder.

--[[MarkBlair | MarkBlair]] 13:35, 17 August 2009 (PDT)
* I did a first pass analysis of Oris3 data (a couple weeks ago).  
**Basically, Nothing was significant across groups and nothing was significant with opspan.
**Here is the link to a pdf version. It's huge because SPSS dumps tons of useless crap in the output by default.
***[[images/Oris3AnalysisOutput.pdf]]
*We are looking for a better criterion (there were several poor learners ~60% who reached criterion by chance. 
* We are also hoping to filter out some non-II people from the data as well. 

[[Marcus | Marcus]] 07:52, 6 August 2009 (PDT) See my discussion of learning points on the [[images/FeedbackLog]].

--[[KimMeier | KimMeier]] 14:18, 15 July 2009 (PDT) For future moments when we forget: use ospantotal, rather than ospanscore.

--[[KimMeier | KimMeier]] (information from an email sent out July 8, 2009 that I forgot to log)
* I have survey responses for 21 II subjects and 31 RB subjects. 

Overall:
* 38/52 (73%) were able to identify an irrelevant dimension (we haven't checked if it's the CORRECT irrelevant dimension, but I would say it's safe to tentatively say so).
* 39/52 (75%) were able to explicitly state the rule they used (we don't know if it's the CORRECT rule, but they thought they were using a rule nonetheless).

Of the II subjects:

* 19/21 were able to identify an irrelevant dimension '''(90.5%)'''.
* 15/21 were able to state a rule (71.4%).

* 1 subject was unable to identify irrelevant, unable to state rule (4.8%).
* 1 subject was unable to identify irrelevant, able to state rule (4.8%).
* 5 subjects were able to identify irrelevant, unable to state rule (23.8%).
* 14 subjects were able to identify irrelevant, able to state rule (66.6%).

Of the RB subjects:

* 19/31 were able to identify an irrelevant dimension '''(63.3%)'''.
* 24/31 were able to state a rule (77.4%).

* 4 subjects were unable to identify irrelevant, unable to state rule (12.9%).
* 8 subjects were unable to identify irrelevant, able to state rule (25.8%).
* 3 subjects were able to identify irrelevant, unable to state rule (9.7%).
* 16 subjects were were able to identify irrelevant, able to state rule (51.6%).

Here is a rough first impression: Over 90% of II subjects identified an irrelevant while 63% of RB identified an irrelevant. One might expect, then, to see more optimization in the II condition than in the RB. May or may not be important: Approximately the same %s in RB vs II were able to state rules. This suggests to me that subjects are essentially doing the same thing in both conditions. That is, we'll find about the same # of rule-users, memorizers, crazy weirdos, etc. in each condition and that category structure condition did not affect the strategy used.

--[[MarkBlair | MarkBlair]] 10:18, 3 July 2009 (PDT)
* Checked (but not verified) the new trial selectors that Michael coded. They still have dates in their names. We should change that once they are verified. 

--[[BillChen | Bill]] 22:25, 2 July 2009 (PDT)
* Today, got unverified optimization and accuracy data using Gnarly.
** via SelectSubjects.m, SelectRange.m, OptimizationExtractor.m, ExtractSpecified.m, ExcludeNone.m, NoBin.m in Gnarly module root folders
* Today, moved SelectRangeRevisedJune09.m and OptimizationExtractorRevisedJune09.m to module root folders, and renamed them (removed revised phrase).
* Yesterday, got FuncRelevance column on ORIS3FixLvl uploaded
** via LocationToFunctionRelevance in /Users/Shared/SVNBaby!/individuals/marcus/
* Yesterday, got Location column on ORIS3FixLvl uploaded
** via FixToAOI.m and AOIdefns.m in /Users/Shared/SVNBaby!/individuals/calen/Tubular/
** via SQLAddColumn.m in /Users/Shared/SVNBaby!/library/SQLAids/
* Two days ago, uploaded currently best version of SQLImport to "individuals/bill/prepublic" folder.
* Two days ago, synched up FixToAOI.m and AOIdefns in /Users/Shared/SVNBaby!/individuals/calen/Tubular/ to the ones in /Users/Shared/SVNBaby!/library/FixToAOI/FixToAOI.m
** Note to self: ask calen if Tubular folder can be deleted.
* Three days ago, uploaded ORIS3FixLvl with dispersion = 46. Was having strange "taking way too long" problem due to using a different version in my "/backup" folder. Need to find out what the difference was. Now uploaded:
** via SQLImportFixLvl.m in /Users/Shared/SQLImport/
* On June 18, recalculated dispersion, decided to use 46 as opposed to 42 (previously used value for ORIS2). Logged [[images/DispersionCalculation]]

[[Marcus | Marcus]] 15:53, 17 June 2009 (PDT)
I changed the Button3Label column to Button4Label and vice versa.  This makes the location coding the same as is used by the AOIdefns script (top left, top right, bottom right, bottom left).

--[[BillChen | Bill]] 19:53, 17 June 2009 (PDT)
Marcus and I tried to figure out how FixToAOI.m works. We were outwitted by Fil's clever coding and left confuzzled by his lack of comments. After struggling with it for a bit, we decided to just run test cases with it. It worked for the extreme and boundary cases we had.

--[[MarkBlair | MarkBlair]] 14:34, 10 June 2009 (PDT)
Data collection is finished. 
We are currently working on the analysis. Marcus and Bill are working on a functional relevance script and the fixations script. 
Bill is officially in charge of maintaining the log.