* [[FLUF]]
*[[ToDoList]]

==Todo==
{{todo | Identify learners | Kim}}
{{todo | Re-run analyses from last semester on all people | Kim}}

==Log==


=== Preliminary data analyses ===
--[[KimMeier | KimMeier]] 09:24, 7 March 2011 (PST) The total excluded trials (for not having good clean gaze collection) is 10.6% of all trials. not too shabby! This is equally distributed between semesters of data collection so I'm happy about that - things are looking normal.
--[[KimMeier | KimMeier]] 09:07, 4 March 2011 (PST) Here's my accuracy criterion of > .5 accuracy over the first stage (looks like people who fall in this category do still indeed learn well by the end):

[[images/FLUF-AllStage1AccVSEndStage1Acc.png | width=500px]]

=== Post-subject running ===
--[[KimMeier | KimMeier]] 12:13, 3 March 2011 (PST) Using offset of 155, excluding subjects [1026 1062 1080 4006 4024 4069]
--[[KimMeier | KimMeier]] 12:48, 2 March 2011 (PST) FLUF's AOIs are now 200 instead of 140 around centre
* '''Here's what I did:'''
* Put both runs together in same ExpLvl file.
* Renamed booth 5's 4077 and 4078 to 9003 and 9004, respectively. (Gaze, Trial, Exp)
* Moved all Trial and Gaze Lvl files to their folders
* Dropped current tables
* Uploaded GazeLvl
* Determined subjects with gaze below .7:
 4001	0.609176452115788
 4010	0.545087583111141
 4020	0.608458436698124
 4022	0.652314361863635
 4056	0.482166315692190
 4060	0.655966411755885
 4072	0.494198109582725
 4079	0.345284532602982
 4085	0.569480178407685
 4103	0.0899262091221147
 4104	0.652344709059661

* Removed them from Gaze, Trial, Exp (are in own folder)
* Note that FLUF AOIs (worked out last year) are in the file AOIdefns.m in the server's folder /Users/Shared/SvnPublic/library/FixToAOI
* Ran SQLImportFixLvl('FLUF')
 mysqlcheckclr
 [x y dur] = mysqlcheck('SELECT X, y, duration from FLUFFixLvl');
 aoicol = FixToAOI([x y dur], 'FLUF');
 SQLAddColumn('FLUFFixLvl', 'Location', aoicol);
 SQLImportTrialLvl('FLUF');
 SQLImportExpLvl('FLUF');
 funcRel = FLUFLocationToFunctionRelevance;
 SQLAddColumn('FLUFFixLvl', 'FuncRelevance', funcRel);

=== Subject Running ===

'''RUNNING SUBJECTS AGAIN! SPRING 2011'''
----------------
* FLUF (NIRUS48) is in all boxes this semester.
*  Don't run late people unless there is no one coming after the student. Late people can be rescheduled for another date (check the system for a free time and delete the vacancy so no one takes it).
----------------

Log format
* SubjectNumber BoothNumber Gender Glasses/Contacts/None Time(minutes) ExperimenterInitials


* '''ASK''' the subject: '''Did you run in an experiment in this room during Fall 2010?''' If yes, we must cancel the appointment.
* Please primarily use the paper log
* Participant was interested in receiving paper once it is submitted: colleen.hua@shaw.ca (ok GP, but you better write it up quick)

'''Fri Feb 04'''
* 4106 3 F G 30 JT
* 4105 5 F G 60 JPD Eyetracker appeared to stop working. At spacebar screen it would not find eyes. Apparently it returned again in the last block.
* 4104 3 F C 34 JPD 
* 4103 7 F C 29 JPD Heavy eye makeup. She took fake lashes off and eyetracker never found her. No gaze data.
* 4102 3 M N 26 JPD No problem calibrating but worried about eyetracker's position in booths 3 and 5.

'''Thu Feb 03'''
* 4101 5 F N 39 JB
* 4100 3 F G 40 JB
* 4099 5 F G 42 JT
* 4098 3 F N 28 JT

'''Wed Feb 02'''
* 4097-5 M C 59 AJFL
* 4096-3 M C 63 AJFL
* 4095-3 F C 32 AJFL Heavy and Dark makeup 

'''Tue Feb 01'''
* 4092-3 F N 31 BL long eyelashes

'''Mon Jan 31'''
* 4091-7 F C 45 LM
* 4090-3 F G 36 IY  Bangs, some problems with calibration accuracy
* 4089-7 F C 37 JBM
* 4088-3 M N 36 JBM
* 4087-7 M N 64 JBM had a bit of hesitation understanding what he was supposed to be doing.
* 4086-3 F N 30 JBM

'''Fri Jan 28'''
* 4085-3 F C 30 LM
* 4084-5 F C 35 BL
* 4083-3 F N 57 JT  bangs... and a little confused about instructions.
* 4082-5 M N 35 JT
* 4081-3 F N 34 JT
* 4080-3 M N 31 JT

'''Thu Jan 27'''
* 4078-3 F C 50 GP  Started at 4078 because there was a calibration for 4077. (why not start at 4080??) [Renamed note: to 9004]
* 4079-7 F C
* 4078-5 F N LC
* 4077-3 F C LC
* 4077 5 F N    IY  Bangs, In Clearview 4076 was taken so 4077 was selected [Renamed note: to 9003]
* 4075 3 F N 30 IY  Bangs May have been just hitting random buttons towards the end of the experiment
* 4074 7 F C 35 IY  May have inputted wrong Clearview information, possibly wrong booth number as well in NIRUS
* 4073 3 F G 43 IY  Bangs
* 4072 5 F C 38 IY  Bangs
* 4071-3 F C 26 JT  Bangs...
* 4070-7 F N 34 JT  Bangs...
* 4069-5 F N 48 JT
* 4068-3 F N 26 JT

'''Wed Jan 26'''
* 4067 7 F C 46 AJFL
* 4066 3 F N 46 AJFL
* 4065 5 F N 40 AJFL - typed in booth 3 on NIRUS
* 4064 5 F N 43 AJFL
* 4063 7 F N 47 AJFL
* 4062 3 M N 53 AJFL
* 4061 9 M N 11:19-
* 4060 7 F N 11:09
* 4059 5 M N 26 MF
* 4058 3 F N 36 MF

'''Tues Jan 25'''
* 4057 5 F N 45 JPD
* 4056 3 M G 36 JPD
* 4055 5 F C 1:39 BL 
* 4054 9 F N 1:26 BL 
* 4053 7 F N 42 BL Has long bangs
* 4052 5 M N 32 BL
* 4051 3 M N 38 BL

'''Mon Jan 24'''
* 4050 9 F N 27 LM
* 4049 7 M G 38 LM
* 4048 5 M N 39 LM
* 4047 9 M N 43 IY
* 4046 7 M N 24 IY
* 4045 5 M N 35 IY
* 4044 9 F N 34 JBM
* 4043 7 F N 52 JBM
* 4042 5 F N 36 JBM
* 4039 9 F C 63 JBM
* 4037 5 F N 37 JBM
* 4030 5 F C 40 JBM



'''Fri Jan 21'''  (4021-4026 recovered from paper log - JT)
* 4041-7 F G 38 LM
* 4040 [Note: this number was never used]
* 4039 3 F N -- LM  Crashed to desktop 15min in.
* 4038 7 F N 29 BL
* 4037 3 F N    BL  Crashed trial 169.
* 4036 9 F G 51 BL
* 4035 5 F G 30 BL
* 4034 9 M N 32 BL
* 4033 7 M N 53 BL
* 4032 5 F N 25 BL  Never perfect Calibration (missed 1) 
* 4031 3 F C 55  BL 
* 4030 3 M C --  JT  BL Crashed by Windows key
* 4029 9 F C 43  JT Extreme problems reading the instructions/very tired afterwards
* 4028 7 F C 32  JT   Problem reading instructions
* 4027 5 F N 59  JT 
* 4026 9 F C 28  JPD   No Cal for top 3 points or bottom centre (probably no gaze data?)
* 4025 7 F G 39   JPD
* 4024 5 M N 39   JPD
* 4023 9 F N 30   JPD
* 4022 7 F N 35   JPD  Trouble calibrating/eyeliner/bangs   (?/left eye in particular? see paper log)
* 4021 5 F C 37   JPD  Eyeliner  


'''Thu Jan 20'''
* 4020 7 F N 35min GP
* 4019 9 M N 40min GP
* 4018 5 F N 45min GP
* 4017 7 F C 30min GP Horrible Calibration 
* 4016 7 F C 49min JT
*4015 5 F N 37min JT  Bangs/Trouble with instructions
*4014 7 M C 28min JT
*4013 7 F C 30min JT
*4012 5 M G 43min JT
*4011 5 F C 46min JT  Trouble Distinguishing Organelles

'''Wed Jan 19'''
* 4010-7 F N 44min Calibration issues of hair and leaning forward. AL
* 4009-3 M N 42min AL
* 4009-5 F C 17min Crashed at 17th trial. AL
* 4008-3 F C 35min AL
* 4007-5 F N 62min AL
* 4006-3 M G 44min AL
* 4005-7 F N 37min AL
* 4004-5 M C 55min AL

'''Tues Jan 18'''
* 4003-9 F G 2:27-3:15
* 4002-5 M N 2:24-3:00
* 4001-7 M N 2:10-2:38    Trouble calibrating the eyetracker, could not find the subjects eyes. Finally calibrated but I am still worried that this is a bad calibration. Saved calibration as 9001
* 4000-3 M ? 1:57-2:44    Calibration saved as 4000-2 as there was already a calibration for 4000-1









* Hi, guys! Absolutely everything is counterbalanced with subject number. In order to reduce the number of skipped subject numbers and duplicate subject numbers I have made a paper log. Please use that to look up what subject number to run. Also, some people aren't paying attention to the story part of the instructions that explains they must learn through feedback. Especially, people who have a bit of trouble with english. I cannot change the experimental procedure, so PLEASE remind students to read the instructions carefully.

=== Post AND Pre Subject Running ===


--[[KimMeier | KimMeier]] 11:52, 23 November 2010 (PST) UPDATE! More subjects needed. Because of the variability in the first stage of the experiment, I am going to consider running more subjects. In the interest of time, this is being dropped to be picked up again in January. I will also look at Kruschke's 1996 Connection Science paper before starting up again to get a sense of what people do to irrelevant/relevant information changes. I have a methods section written up, and the basic analysis plan is to look at fixation durations to specific locations, eg, locations that were REL in stage 1, and IRR in stage 2 (you know, REL -> REL, REL -> IRR, IRR -> REL).

--[[KimMeier | KimMeier]] 08:30, 23 November 2010 (PST) I realized that I didn't exclude the bad trials from the previous graphs. Here is what it looks like. Note this weights all fixations equally. I did another graph that weights by subject (eg graphs a mean of subject means) and it looks similar, except location is still weird. Conclusion: Daryl Bem is right.

[[images/FLUF-control-Block1vs9badExcluded.png | width=400px]][[images/FLUF-feature-Block1vs9badExcluded.png | width=400px]][[images/FLUF-location-Block1vs9badExcluded.png | width=400px]]


--[[KimMeier | KimMeier]] 10:01, 22 November 2010 (PST) I'm just kind of playing around with this right now 


Here are durations for F1 (blue), F2 (green), F3 (red). The graphs are for Control, Feature, and Location groups. The experiments are 100% identical, literally, in terms of the code for all participants in all groups in this. There appears to be a lot of variation. I think the typical solution to this is more subjects. Hmm.


[[images/FLUF-control-Block1vs9.png | width=400px]][[images/FLUF-feature-Block1vs9.png | width=400px]][[images/FLUF-location-Block1vs9.png | width=400px]]


here are the general means for stage 1 performance:

[[images/FLUF-F1Stage1-barweb.png | width=400px]][[images/FLUF-F2Stage1-barweb.png | width=400px]][[images/FLUF-F3Stage1-barweb.png | width=400px]]


--[[KimMeier | KimMeier]] 11:16, 19 November 2010 (PST) Instead of using CP, I'm considering using an accuracy criterion instead. CP is not going to be used for anything in this experiment, I think. What I'm essentially doing here is comparing two different stages, and setting a particular CP trial thus seems unnecessary. But what accuracy is good? Hmm! Even 50% accuracy indicates some kind of learning, but I think I want people who have LEARNED. Here's a hist:

[[images/FLUFStage1Accuracy.png | width=500px]]

I want to include everyone who's learned stuff, but on the other hand I'm not sure if that's a good idea. For now, I'm going to use a .5 cutoff, and then talk it out with someone smart.. there are only 9 blocks in this stage, so if it takes you a few blocks to learn, of course you can have .5 accuracy overall but still do well in the end. The script are easy to modify (all that is needed is an update to the "learner" column on FLUFExpLvl). Looking at a hist of the accuracy over the last two blocks of stage 1, it seems many of those mean .5 and above people really are doing well by the end:

[[images/FLUF-compareAccOnStage1.png | width=500px]]

Not only is this a pretty graph, it's good to see that people are learning. Only one little dude who had below (but not much more below) .5 accuracy ended up shooting up high by the end of the experiment. I could figure out a way to frame this to get him in, but I think I feel like using .5 will be a principled way of doing this. Also: I'm very sick, so if this and all of the things I do today turn out to be weird, I apologize to my future self.


--[[KimMeier | KimMeier]] 14:31, 18 November 2010 (PST) Just looking at who I had to exclude for bad gaze. Turns out of the 11 people, one is in the control group, four are in the feature group, and six are in the location group. The 1 vs. 6 difference bothers me but I don't think I should worry about it too much. 11 is a small number.

--[[KimMeier | KimMeier]] 10:58, 18 November 2010 (PST) todo | Plan of attack
* Here it is:
* Write the methods
* Write the analysis scripts
* Look up vision/attention literature (eeg, but also other stuff) on spatial learning relevant to this
* Write the results
* Intro and Discussion


--[[KimMeier | KimMeier]] 10:16, 15 November 2010 (PST) This is a scatter of things. Here is the output of the random responder detector:
 output = randomResponderDetector('fluf');
 scatter(output(:,2), output(:,3));
 
 The following subjects are 1 standard deviation (932.5926) quicker than the mean (2416.6332)
 AND have TrialAccuracy no greater than chance:
        1035
        1058
        1064
        1065
        1067
        1071

[[images/Fluf-random-check.png | width=700px]]

It accounts for 6 of my 12 non-learners. Looking closer at these six, RTs in the first block of trials are 1560ms (#1035), 4178ms (#1058), 3849ms (#1064), 3949ms (#1065), 1236ms (#1067), 3472ms (#1071). In other words I think four of these guys at least tried for the first block..

--[[KimMeier | KimMeier]] 10:53, 9 November 2010 (PST) Cond is now SubjectCondition to gel with oris and other kinds of multiple-condition experiments

--[[KimMeier | KimMeier]] 12:51, 26 October 2010 (PDT) Using CP of 9. 12 people do not reach CP. So, I have these learners: 23/28 (feature condition), 20/21 (location condition), 21/27 (control condition). Here's a quick look at the data. I need to remove outliers because I think they're mucking it up. Also need to decide exactly how I am going to look at this. I think I might need to look at locations rather than funcrel for second stage, eg, how long are fixations to the location of a previously relevant feature or something like that. [EDIT weeks later: I just realized I forgot to exclude CPs outside of stage 2. That would be a good reason for this being weird. Yay I hope that is the good reason.]

[[images/FLUF-FixationDuration-Phase2-controlCondition-13blocksALLTRIALS.png | width=600px]]
[[images/FLUF-FixationDuration-Phase2-locationCondition-13blocksALLTRIALS.png | width=600px]]
[[images/FLUF-FixationDuration-Phase2-featureCondition-13blocksALLTRIALS.png | width=600px]]



--[[KimMeier | KimMeier]] 11:18, 26 October 2010 (PDT) I want to use only subjects who learn within Stage 1 (that is, within the first 216 trials). There are 4 categories. inarow probability using 9 is .0005, using 8 is .0024. 65/76 subjects have exact same CPs with both criteria. Of the other subjects, only 1 is discounted as a non-learner. Think about analysis: if I'm going to compare pre-post data, or block data from learners? Hmm.

--[[KimMeier | KimMeier]] 08:00, 21 October 2010 (PDT) Checking corrections for a sliding window of 49, 99, and 155. At 49, fourteen subject have bad re-offsets. Using 99, only 8 of these subjects would need to be excluded from applying the offset. If I use 155, four subjects would still need to be excluded (offsets just don't work at all on 1026, 1062, 1076, and 1080 because of the nature of their phase 1 data). The other four subjects really are helped by using an offset of 155 (rather than excluding them from offsets at all) so I'll use the sliding window of 155.
 output = outputCorrectedFixations('FLUF', 155, [1026 1062 1076 1080]);
 uploadCorrectedFixations('FLUF', output);
 mysqlcheckclr
 [x y dur] = mysqlcheck('SELECT X, y, duration from FLUFFixLvl');
 aoicol = FixToAOI([x y dur], 'FLUF');
 SQLAddColumn('FLUFFixLvl', 'Location', aoicol);
 funcRel = FLUFLocationToFunctionRelevance;
 SQLAddColumn('FLUFFixLvl', 'FuncRelevance', funcRel);

--[[KimMeier | KimMeier]] 12:41, 15 October 2010 (PDT) Subjects identified as bad gaze deleted. 
 mysqlcheckclr
 [x y dur] = mysqlcheck('SELECT X, y, duration from FLUFFixLvl');
 aoicol = FixToAOI([x y dur], 'FLUF');
 SQLAddColumn('FLUFFixLvl', 'Location', aoicol);
 SQLImportTrialLvl('FLUF');
 SQLImportExpLvl('FLUF');
 funcRel = FLUFLocationToFunctionRelevance;
 SQLAddColumn('FLUFFixLvl', 'FuncRelevance', funcRel);

--[[KimMeier | KimMeier]] 11:06, 15 October 2010 (PDT)
I don't know where to log this. Here's data about this fall's running session. Please put this in your pattern detectors and let us know what's up with these crashes.
* Booth:
3: 5 crashes
5: 1 crash
7: 1 crash
9: 3 crashes

*Date:
Sept 20
Sept 22
Sept 24 (x 2)
Sept 29
Sept 30
Oct 5
Oct 6
Oct 8 (x 2)

*Time of day ish:
10 AM: 3 crashes
11 AM: 5 crashes
4 PM: 2 crashes

*Xth subject to run in that booth of that day:
1st: 3
2nd: 3
3rd: 1
4th: 1
5th: 2


--[[KimMeier | KimMeier]] 11:23, 5 October 2010 (PDT) These subjects are below .7 gaze, removing them
 1012	0.349896446164382
 2009	0.427664820728405
 1042	0.453802913543756
 1015	0.579223871267242
 1040	0.606425223689817
 1006	0.623856092810923
 1079	0.629016165589153
 1066	0.638693026376916
 1003	0.641967994696345
 9011	0.657771589160595
 9042	0.696481873612777


--[[KimMeier | KimMeier]] 07:23, 28 September 2010 (PDT) Notes on running so far: I only have 3 crashes: 1003-3, 1020-3, and 1038-3. Re-using these subject numbers and moving the crash files into a subfolder. --[[KimMeier | KimMeier]] 07:02, 30 September 2010 (PDT) 1063-5 crashed at trial 96. The number was reused in same booth, which means it saves in the same TrialLvl file. I deleted the stuff from the first subject but it occurred to me I might need to look at the gaze Lvl to see if that happened there too.


=== Subject-running ===
----------------
* FLUF (NUGEV26) is in box 3&5. Don't run late people (10 mins counts as late) unless there is no one coming after the student. Late people can be rescheduled for another date (check the system for a free time and delete the vacancy so no one takes it).
----------------

* Hi, guys! Absolutely everything is counterbalanced with subject number. In order to reduce the number of skipped subject numbers and duplicate subject numbers I have made a paper log. Please use that to look up what subject number to run. Also, some people aren't paying attention to the story part of the instructions that explains they must learn through feedback. Especially, people who have a bit of trouble with english. I cannot change the experimental procedure, so PLEASE remind students to read the instructions carefully.
'''Friday Oct. 1'''

* 1080 12:33 (booth 5) M
* 1079 12:25 (booth 3) F
* 1078 11:34-12:28 M N
* 1077 11:32-12:20 F N
* 1075 F C 47 JPD
* 1076 F C 38 Bad calibration, really tough time getting it to calibrate, in the end took a calibration that had no good calibration for the top left box. JPD
'''Thurs Sept 30'''
* 1074 3 F C (4:26, 4:57) GP
* 1073 5 F G (3:38, 4:05) GP
* 1072 5 M N 25 JT
* 1070 5 M N 40 P had some trouble with instructions  JT
* 1071 3 F N 35 problem calibrating eye-tracker, was not finding eyes.  JD/JT
* If someone crashes, run the number in a different booth OR move their data (triallvl and gazelvl) into the crash folder.
*1069-5, F, N, (12:35,  1:04) SH
*1068-3, F, N, (12:31,  1:06) SH
*1067-3, F, G, (11:45, 12:07) MF.
*1066-5, F, N, (11:43, 12:11) MF.

'''Wed Sept 29'''
* 1063-5 F G Crash RE-RUN. CW (crash replacement)
* 1065-5 F G 31 CW
* 1064-3 M C  28 CW
* 1063-5 F n crashed 15 minutes into experiment. No error message, just a black screen followed by the desktop. AA
* 1062-3 M n 26 AA
* 1061-5 F C 35 ZB
* 1060-3 M N 35 ZB
* 1058-3 F C 41 Used subject number 1058 fluf as 1058 was taken for saving calibration. JPD
* 1059-5 F N 27 Wearing mascara, no problem calibrating but might be an issue. JPD

'''Tues Sept 28'''
* 1053-5 F g 34 AA
* 1052-3 F c 24 AA
* 1051-5 M n 35 AA
* 1038-3 F n 50 KM (crash replacement)
* 1020-5 F n 35 KM (crash replacement)
* 1003-3 F g 40 KM (crash replacement)

'''Mon Sept 27'''
* 1050-5 F c 36 JT 
* 1047-3 ? ? 30 SH
* 1048-3 ? ? 53 SH
* 1049-3 ? ? 40 SH
* 1042-5 F n 46 JT [NOTE: RENAMED TO 9042]
* 1026-3 M c 28  Heat complaint JT
* 1025-3 F c 35 ZB
* 1024-5 F c 35 ZB
* 1021-5 F glasses 30 exited the room 10 mins in to ask a question ZB

'''Friday Sept 24'''

*1046-5 F n 40 mins KM
*1045-3 F n 55 mins KM/CM 
*1044-5 F c 35mins. When she exited eyetracker was making revving sounds. KM
*1043-3 M n 40 CM/KM 
*1042-3 M, C  40; saved calibration as "1042F" because there was a preexisting calibration called "1042". He was confused about not being told the categories prior to starting the experiment. CM
*1041-5 F, G  12:40
*1040-5 F, C  43 CM
*1039-5 F, N 42 Wanted more training, did not understand after the 2 training trials what exactly she was doing or if they affected her as she got them both wrong. JPD
*1038-3 F, G 27 DID NOT FINISH made it to the two-third mark and then on the calibration screen pressed spacebar and crashed. JPD
*1037-5 F, C 31 JPD
*1036-3 F, C 40 Asked what to do in the task, was unsure once she reached the actual experiment. JPD
'''Thursday Sept 23'''
*1035-5, F, n, (4:32, 4:58) GP
*1034-3, F, g, (4:16, 5:10) GP
*1033-3, F, c on left eye, (3:32, 4:12) GP
*1032-5, F, n, (3:24, 4:04) GP
*1031-3, F, n, (2:36, 3:09) MF
*1030-5 F, n, (1:30, 2:08) MF
*1029-3 F, g, (1:26, 2:02) MF
*1028-3 M, n, 40 SH
*1027-5 F, c, 35 JT
*1026 - Disappearing number?
*1025-3 F, c, 28 JT 
*1024-5 F, g, 30 JT calibration never perfect  DOUBLE CHECK THAT I PUT HER AS 1024 not 2024



'''Wednesday Sept 22'''
*1023-5 M c 41 CW clearview would not go to the regular post calibration screen just exited straight back into the main view.
*1022-3 F g 32 CW Pressed the spacebar and crashed the experiment, restarted her though with the same subject number. she crashed at about 5 mins in. 
*1021-3 M n 45 CW Pressed the spacebar and crashed the experiment [Log note: there was no 1021 anywhere, he may have meant 1020 as 1020 crashed]
*1019-3 F n 32  AA
*1018-5 F c 57 JPD
*1017-3 M n 22 JPD
*1016-5 F n 31 JPD
*1015-3 M n 51 JPD Was pretty happy at the end, told me that he realized that there were only 2 that you needed to look at in order to do the task.

'''Tues Sept 21'''
* 1014-3 F n 24 JB
* 1013-5 F n 24 JB
* 1012-3 F c 33 JB
* 1011-5 F n 39 AA. [NOTE: RENAMED TO 9011]
* 1010-3 F n 35 AA.
* 1009-3 F c 53 AA.
* 1008-5 F n 39 AA.
* 1011-3 F c 25 KM
* 1010-5 M n 35 KM [NOTE: RENAMED TO 9010]
* 2009 (oops) -3 F n 25 KM
* 2008 (oops) -5 F c 30 KM

'''Mon Sept 20'''

* 1007-3 M n 45 SH
* 1006-5 F n 35 SH
* 1005-3 F n 40 SH
* 1004-5 F n 28 ZB 
* 1003-3 F n 35 ZB - said she was pressing the space bar and the program closed, maybe there is a glitch?
* 1002-5 F n 45 ZB
* 1001-3 F n 50 KM




------------------------------

=== Pre-Running ===

--[[KimMeier | KimMeier]] 15:25, 17 September 2010 (PDT) Preliminary analysis on you people. Not enough data for the control condition. Bins 1-9 are Stage 1. Bins 10-13 are Stage 2. Notice the difference between the two on Bin 10! Although, when you look at correct trials only, it's a little less clear. Also notice the axis limit difference (had Matlab do auto). This is so not scientifically sound. Excited for subjects!
[[images/FLUF-FixationDuration-Phase2-locationCondition-13blocks.png | width=800px]]
[[images/FLUF-FixationDuration-Phase2-locationCondition-13blocksCORRECTONLY.png | width=800px]]
[[images/FLUF-FixationDuration-Phase2-featureCondition-13blocks.png | width=800px]]
[[images/FLUF-FixationDuration-Phase2-featureCondition-13blocksCORRECTONLY.png | width=800px]]


--[[KimMeier | KimMeier]] 15:24, 17 September 2010 (PDT) FLUF has been piloted and it's ready to go. 
 100 location Mark
 101 feature  Caitlyn
 102 control  Zorry
 118 location Jordan
 119 feature  Jozef
 172 location Joe
 173 feature  Aaron

Thanks everyone!!!

--[[KimMeier | KimMeier]] 11:28, 10 September 2010 (PDT) I went with one BlocProc, and if trial < 217 it gets from S1, and > 216 it gets from S2. I think this'll work fine. I need to carefully write the FixToAOI script so it knows what's up.

--[[KimMeier | KimMeier]] 08:21, 9 September 2010 (PDT) Post-discussion with Mark about counterbalancing: subjectnumber mod 3 determines condition, sn/3 mod 6 determines relevance assignment (changes every 3 subjects, 6 cases), sn/18 mod 6 determines image assignment (changes every 3*6 subjects, 6 cases). Controls are constant: 5=A, 6=B, 7=C, 8=D. There will be 9 stage 1 blocks (of 24 trials = 216 trials) and 4 stage 2 blocks (of 24 trials = 96 trials). Post-discussion with Bill about data structures: ExpLvl needs information about what's up with Stage1 and what's up with Stage2, so instead of ExpLvl having "Feature1Location" it's going to be "Feature1LocationS1" and Feature1LocationS2". I'll have two different block procedures, one for S1 and one for S2. I'll try to keep notes on other things as they arise.

--[[KimMeier | KimMeier]] 09:46, 30 August 2010 (PDT) FLUF begins! I've been kicking this idea around - I believe fixation duration is super interesting (who doesn't?!) and deserves its own experiment. I'm going to work on this after we get ORIS off, and concurrent with ASSET. All the scripts are essentially prepared and only need to be adapted, so I plan to get this off ASAP - I think even with ASSET going this one can be wrapped up and submitted in time for the NSERC application. It's intended to be a brief paper. Made the project page ([[FLUF]]) and working on stims. I'm making completely new but exactly the same stimuli - because CLIF will be running at the same time there could be some potential conflict. Step one is to make this experiment have the same structure as our typical experiments, but look very different. [[FLUF Stimuli]] has first draft of stimuli and why I've made changes to what our typical experiment looks like.