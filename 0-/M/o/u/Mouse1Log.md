

This is the Log for the [[MouseTrack]] Experiment, part of the [[Access Cost]] megaproject.
==Second-guessing==
*What's with 1946? This may have been some kind of pilot or demo subject - there's no log entry that would match this person and the subject number is all wrong. But the date on the file matches the time we were running subjects for real.

===A summary of the significant effects we have found===
[[MikeWood | MikeWood]] 14:22, 6 November 2009 (PST)
*Both conditions optimize after criterion.
*More learners in the long delay condition.
*No real difference between nonlearners

==A second look, fall 2009==

[[MikeWood | MikeWood]] 14:11, 20 October 2009 (PDT)
*Looked at response time as a function of delay condition.
**It seems reasonable that RTs would be longer for the long delay condition. Need to find some way to get around the contribution of simply waiting for stuff to be revealed.
**Controlling for learning is also important.
**If we exclude invalid Ps, RT over the course of the experiment is no different between learners and nonlearners (7.43 vs 7.39)
**Unsurprisingly, higher RTs for long delay (8.65 vs 6.06, p < .001)
*We should look at the RT on each trial as predicted by the number of clicks, delay condition, and the interaction between those two. If condition is still significant even after taking the interaction into account then we have an effect of condition beyond how long it takes to reveal stuff.
**This would work best if we were to isolate a particular stage of learning - say the first 20 trials, right before criterion, 48 trials after criterion, etc. Otherwise there will be a good deal of unaccounted-for noise attenuating the regression coefficients.
**Have now done this analysis - when total delay time is taken into account, the effect of condition disappears (5.67s for long, 5.80 for short, t(91) = 0.364, p > .70)

[[MikeWood | MikeWood]] 14:05, 19 October 2009 (PDT)
*I've been looking into the reason behind the slightly different learner/nonlearner proportions. There are a few odd discrepancies between the text files used in the original analysis and the SQL table.
*'''1032''' does not appear to be a learner but is listed as having a CP at trial 152. This doesn't match up with the number of trials, though - he has exactly 200 as one would expect from a nonlearner. If the CP was at 152 the last trial would be much later than 200.
*'''1099''' is in the text files but not the table - shares a subject number with 1098.
*'''1050''' is not in the table either - it's a duplicate of 1045, so there are two 1045s as well!
*Pending resolution of these issues all analyses are somewhat tentative. It looks like the problem lies with duplicate subject numbers. However I can draw at least one new conclusion and reaffirm one old one:
**'''Among learners, there is no difference in criterion point between delay conditions.''' 
***The means are Trial 79 for short delay, Trial 74 for long delay. This is quite close and the variance is high regardless.
**'''The effect of condition on learning success is significant.'''
***Long delay has 39 learners 10 non, short delay has 26 learners 19 non. p < .05
**'''Valid nonlearners show no difference in overall mean accuracy between conditions.'''
***52% for short delay, 48% for long delay.

[[MikeWood | MikeWood]] 10:35, 19 October 2009 (PDT)
*(Last Friday) - added a SQL table column called Validity. This is a solution to the previous problem of determining who understood the instructions and who did not. Mousetrack was problematic in this sense, as quite a few people - mostly in the long-delay condition, apparently - misunderstood the instructions, and thus believed they could only click once per trial. The currently-implemented version of Validity tracks these people as well as random responders by examining the last 48 trials. If none of these trials contains more than one click on features before responding, that participant is classified as invalid. At this point I am not sure whether this is a good measure; will check that out today (Monday).
*Tried two different measures - one looks at the last 48 trials and categorizes a subject as invalid if they mess up on ALL of them; the other looks at the whole experiment and categorizes them as invalid if they mess up on 50% of the trials or more. They disagree on 7 subjects - 1011, 1013, 1029, 1041, 1046, 1093, 1117. Resolution by inspection!
** 1011 - Nonlearner, got frustrated and went random at the end. Last 48 says he's invalid and is probably right.
** 1013 - Was unidimensional for a long time but eventually started trying multiple features. Not sure about this one. Last 48 says valid and I'm inclined to agree.
** 1029 - See above. Was close to figuring it out at the end. Probably valid.
** 1041 - Random responding more or less the whole time, with one or two trials near the end where they clicked something else. 50% had this one right.
** 1046 - Mostly random with the occasional trial, maybe 1 out of every 10, where they clicked something else. 50% right again.
** 1093 - Started off alright, decided "the hell with this" around the 20th trial and went random. Picked up slightly at the end but only every couple of trials. 50% was correct here - this one should be invalid.
** 1117 - Basically all random except for one trial out of every 20 or so. The 50% measure was right.
*The moral of the story: Putting more weight on the later trials is prudent, but the measure should not be all-or-nothing.
*Combining the two measures, so that '''50% of the last 48''' is the threshold for validity, should result in a generally more accurate measure.
*Have now modified the script to do just that; will replace existing SQL column with the result and see what happens to the analysis.
*The difference is just on the edge of significance. This is a bit different from previous analyses - we seem to have more long delay nonlearners and less learners, as well as fewer short-delay learners and more nonlearners there too. Very odd. Going to check this out and see why there's a difference between what the SQL tables are telling me and what I got from the txt files.

With renewed interest in Hover it seems prudent to take a second look at Mousetrack. We did have one interesting result - the greater proportion of learners in the long delay condition. This is a nice match to the newly discovered Hover effects - long delay Ps optimize more and reach criterion sooner in Hover, though the proportion of learners is not different across the Hover conditions.

===Mousetrack===
*Mousetrack optimization looks pretty nice in terms of an upward trend post-criterion, but is not different across the short- and long-delay conditions. In fact there's a nonsignificant trend toward the short delay people being better optimizers. The optimization definition had to change somewhat, as the information we have is not as fine-grained as in Hover or the eyetrack experiments - it's all or nothing; each trial was given an optimization value of 1 if the two relevant dimensions were looked at and the irrelevant dimension was not, and zero otherwise.

[[images/Mousetrack-learner-optimization.PNG]]

*26 out of 44 in the short delay condition learned, while 38 of 48 in the long delay condition learned. This is a significant difference, chi-square test on one DF = 4.37, p < .05.

===Hover===
*In Hover, we had 45/65 learners in short delay and 50/64 in long delay. Not a significant difference.
*We may have some random responders in Hover - quite a few were dropped from Mousetrack, hence the discrepant sample sizes for each category. Due to poor logging it's not clear whether we took any measures to drop these people from the analysis. Random responding might well be more likely in the long delay condition due to general frustration with the task, so if we can find a way to eliminate button mashers we might end up with a different result - if a lot of those nonlearners are ''deliberate'' nonlearners, who knows?

==Analysis Summary==
*The rationale for the study was that a greater time/effort cost for viewing each feature (i.e. a longer delay) would lead to greater optimization.
*Both short and long delay groups optimized after criterion - optimization happened post-error, but not post-feedback.
**So, this is a partial replication of Eyetrack 3.
*There was no effect of group on degree of optimization. The long delay group was not any less likely to click irrelevant dimensions by the end of the experiment. Also, neither group had a greater proportion of complete optimizers or complete nonoptimizers than the other.
**i.e. the main prediction of Mousetrack turned out to be false.
**One possible reason for this is a small effect size. The gap in delay was not very large, so it's possible that a longer long-delay condition and a shorter short-delay condition would lead to a better result.
**Clicking each feature in turn may be a fairly automatic process, done regardless of what the actual feature values are. Many people clicked the irrelevant dimension on every single trial, not optimizing at all. It would be quite possible, even reasonable, to do this for every trial and only try to figure out the category membership of the stimulus after it's all revealed.
*There was an unexpected result - the long delay condition produced many more learners than the short delay condition.
**The effect remains statistically significant even when accounting for the increased RT's for long-delay participants. There is something about having a long delay that improves learning, above and beyond forcing Ps to spend more time on each stimulus.
**Though this effect is statistically significant, we can't really draw strong conclusions from it since we didn't predict it, and just found it post-hoc. We may be able to do something with it in the future though.
*Several random responders had to be droppped - more in the long delay condition, probably because of greater frustration with the time it took for features to reveal themselves.
*Hover ([[images/Hover1Log]]) was designed to fix a few of these problems. We will see how it works out!

==approximate number of learners so far: **62**==
(ask them if they got to the feedback stage with purple buttons)<<**this can't be the right number!**
''it's not -- someone's gotta look at the data to verify learners''
''Mike will do it!''

'''Luvdeep Nov 16'''
*1122 - Booth 8 - 42 min, nonlearner
*1121 - Booth 6 - 32 min, learner
*1120 - Booth 4 - 39 min, learner
*1119 - Booth 9 - 40 min, nonlearner
*1118 - Booth 7 - 22 min, nonlearner
*1117 - Booth 5 - 21 min, learner
*1116 - Booth 3 - 30 min, learner
*1115 - Booth 2 - 40 min, learner

'''Mike Nov 16'''
*1114 - Booth 5 - 30 min, nonlearner - learned the rule but misclicked and ran out of trials
*1113 - Booth 3 - 30 min, nonlearner
*1112 - Booth 6 - 28 min, learner
*1111 - Booth 2 - 27 min, learner, said he kept clicking everything just because
*1110 - Booth 5 - 19 min, nonlearner
*1109 - Booth 4 - 35 min, nonlearner
*1108 - Booth 3 - 39 min, learner
*1107 - Booth 2 - 35 min, learner
*1106 - Booth 5 - 19 min, learner

'''Marcus with Gordon's able assistance, Nov 15'''
*++1105++ - Booth 5 - 15 min, Non-learner
*++1104++ - Booth 3 - 15 min, non-learner
*1103 - Booth 2 - 10:34 - 30 min, learner

'''Bill Nov 15'''
*1102 - Booth 7 - 22 mins, learner
*++1101++ - Booth 6 - 33 mins, learned it at the end but too late
*1100 - Booth 3 - 35 mins, learner
*++1099++ - Booth 3 - 30 mins, (mistyped 1098, file names changed...) non-learner
*++1098++ - Booth 2 - 16 mins, non-learner. Subject says that he has been in one of our eyetracking experiments.
*1097 - B00th 3 - 22 mins, learner
*++1096++ - Booth 7 - 32 mins, non-learner
*1095 - Booth 2 - 47 mins, "odd" learner - got to purple, reported "the top one is useless for A, but for Bs it seems to make a difference"
*++1094++ - Booth 3 - 38 mins, non-learner. figured out A-B but not 1-2

'''Gordon Nov 15'''
*++1093++ - Booth 5 - 25 mins, didn't learn. Found it confusing
*++1092++ - Booth 2 - 20 mins, didn't learn. Found it confusing.

'''Bill Nov 15'''
*++1091++ - Booth 3 - 30 mins, didn't learn.

'''Gordon Nov 14'''
*1090 - 30 mins, learned. Not optimized.

'''Kim Nov 14'''
*1089 - 30 mins, learned
*1088 - 25 mins, learned
*++1087++ - 30 minutes, didn't learn
*1086 - 40 mins, learned
*++1085++ - 35 mins, didn't learn
*++1084++ - 15 mins, didn't learn
*++1083++ - 45 mins, didn't learn
*++1082++ - 25 mins, didn't learn
*++1081++ - 75 minutes, DID NOT learn. poor guy.
*1080 - 40 mins, learned (but was confused..)
*1079 - 30 mins, learned
*++1078++ - 15 mins, didn't learn
*1077 - 30 mins, learned
*1076 - 30 mins, learned
*1075 - 28 mins, learned
*1074 - 45 minutes, learned?? did i forget to ask him??

'''Gordon, Nov 13'''
*1073 - 30 mins. Learner. Optimizer.
*1072 - 32 mins. Claimed learner. Optimized for B.

'''Jordan, Nov 13'''
*1071 - 34 minutes, didn't seem too confident but said she got it... learner?
*1070 - 28 minutes, I would guess definitely a learner/optimizer. Outlined pretty much what we're trying to do with the experiment to me (although he thought it was predominantly on reinforcement). Said he got it, but made "one stupid mistake" towards the end. Seemed very interested in the study.
*1069 - 35 minutes, Asked if the experiment changed after feedback was removed... says the thinks he got it as long as it stayed the same. Probably a learner.
*1068 - 40 minutes, Says he thinks he did really well, figured it out entirely by the end. Learner.
*++1067++ - 37 minutes, Non-learner; subject said they had trouble determining which stimulus to attend to.. kept thinking they almost had it but never completely got it. 

'''Mike, Nov 9'''
*++1066++ - Nonlearner, 31 minutes
*++1065++ - Nonlearner, 27 minutes (thought she could only click one feature)
*++1064++ - Nonlearner, 36 minutes
*1063 - Learner, 40 minutes
*1062 - Learner, 33 minutes
*1061 - Learner, 31 minutes
*++1060++ - Nonlearner, 38 minutes
*1059 - Learner, 22 minutes
*1058 - Learner, 24 minutes

'''Marcus, Nov 9'''
*++1057++ - Booth 9 - Non-learner
*1056 - Booth 7 - Learner, optimized attention (but maybe right away)
*++1055++ - Booth 5 - probably non-learner
*1054 - Booth 3 - Learner, optimizer

''' Bill, Nov 8 '''
*1043 - Booth 3 - crashed, seems like a learner.
*1044 - Booth 4 - 50 min, learner, optimizer
*++1045++ - Booth 7 - non-learner
*++1046++ - Booth 3 - non-learner
*1047 - Booth 3 - 50 min, learner, non-optimizer
*++1048++ - Booth 4 - non-learner
*1049 - Booth 9 - learner, optimizer
*++1050++ - Booth 2 - non-learner(used 1045 twice and changed filenames to 1050)
*1051 - Booth 2 - learner, optimizer
*++1052++ - Booth ? - skipped by accident
*1053 - Booth 2 - 22 min, learner, optimizer

''' Gordon, Nov 8th '''
*12:37 pm
*1039 - Booth 3 - 40 mins, said she learned category.
*++1040++ - Booth 4 - 50 mins, did not learn.
*++1041++ - Booth 5 - 10 mins, did not learn. When asked, she said that the instructions were fine. However, looking at the data(wasn't clicking to reveal stimuli during the first half of the experiment), it was evident that she was confused by the instructions. Also, Bill and I noticed that during the feedback stage, the whole organism isn't shown. (I didn't think the concealed feedback was a problem back then; but it could be better if we had some sort of a more informative feedback. That said, I do agree with Mike that it could back fire. - Bill)

*1042 - Booth 6 - 40 mins, said she learned category.

'''Christine, Nov 8th'''
*9:30 am
*++1038++ - Booth 4 - 28 mins. Didn't learn.
*1037 - Booth 2 - 35 mins, He said he learned after a while.
*1036 - Booth 3 - 30 mins, she said that she learned. 
*1035 - Booth 6 - 33 mins, she said that she learned. 
*1034 - Booth 5 - 33 mins, she said that she learned. 
*++1033++ - Booth 4 - 33 mins, Didn't learn.
*1032 - Booth 2 - 33 mins, she said that she learned. Found it easy towards the end. 
*++1031++ - Booth 3 - 45 mins. Didn't learn.
*1030 - Booth 2 - 33 mins, she said that she learned but commented that she was not sure what she got right or wrong.
*1029 - Booth 3 - 28 mins, said he learned.

'''Luvdeep Nov 7'''
*1028 - booth 7 - 25 mins, said she learned.
*1027 - booth 2 - 25 mins, said she got a lot right in the middle but then started getting most wrong again. Says she learned?

'''Kim Nov 7'''
*++1026++ - 40 mins, didn't learn
*1025 - 30 minutes, said he learned
*1024 - 30 mins, said he learned
*1023 - 35 mins, said learned
*1022 - 55 minutes, said "kind of" learned
*1021 - 40 minutes, said she learned
*1020 - 33 mins, said learned
*++1019++ - 15 minutes. Didn't learn.
*1018 - 32 minutes, says she learned
*1017 - 38 minutes, says she learned
*1016 - 34 minutes, says she learned
*++1015++ - 50 minutes, didn't learn


'''Jordan Nov 6'''
*++1014++ - said she kinda got it... took 40 minutes. Wasn't absolutely sure about it... going to say non-learner?

'''Mike Nov 2'''
*++1013++ - 49 mins, nonlearner.
1012 - 18 mins, learner. Hit criterion after 20 (!) trials.

'''Bill Nov 1'''
*++1011++ - 18 mins(?!), Said she got it. Commented that it was tiring. Edit: A non-learner. I seriously hope she's going to do well on her midterms.
*1010 - 33 mins, Said she got it. Commented "It's the most I ever have to think."

'''Gordon Nov 1'''
*1009 - 42 mins, said he think he learned. 
*1008 - 22 mins, said she learned. 
*1007 - 25 mins, said he learned. Wanted to know the purpose of the experiment.

'''Christine Nov 1'''
*++1004++ - 25 mins, said she didn't learn & that the experiment was a bit confusing. 
*1005 - 30 mins, said she learned. She thought that she was getting better towards the end.
*1006 - 30 mins, said she learned. 

'''Kim Oct 31'''
*1003 - 30 mins, said he learned
*1002 - 25 mins, said she learned
*1001 - 45 mins, said she learned

'''Bill Oct 26'''
*101 (me) - Long click delay, 35 mins from what I can recall. In the middle of the experiment it was lagging a bit, for whatever reason. Don't think we should worry about it. The experiment may actually have the Warping effect on the majority of subjects (subjects screaming in pain during and after the experiment).

'''Mike Oct 19'''
*7 - Long click delay, 60 mins, unsuccessful. Learned the rule but ran out of time (had 10 right in a row when the experiment ended).
*8 - Long click delay, 55 mins, successful learner! Data looks very VERY clean - almost no attention to irrelevant dimensions after criterion.
*9 - Long click delay, 50 mins, unsuccessful. Could differentiate between A and B, and had B1/B2 right, but didn't even look at the individuating dimension for A1/A2 most of the time. Weird!