* Back to [[RB-vs-II]]

----
'''If you're running in the new ORIS please log at [[ORIS3-log]]
----


--[[User:MarkBlair|MarkBlair]] 12:34, 24 April 2009 (PDT)
* We have had the paper accepted - Here are the reviews: [[COGSCI09-Reviews]]
* We are making some small changes to the manuscript, but some of the comments are addressed in the the new ORIS3 design. 

--[[User:KimMeier|KimMeier]] 10:30, 29 January 2009 (PST)
* We need to have 2 rel dimensions in RB in the future.
* We are going to check if II people are using RB dimensions
----
--[[User:KimMeier|KimMeier]] 13:00, 28 January 2009 (PST)
* It seems people are logging everything related to data extraction and analysis on [[FeedbackLog]], so check there for information.
----
--[[User:KimMeier|KimMeier]] 22:19, 23 January 2009 (PST)
* Things are uploaded; Bill is going to double-check everything tomorrow morning. He will send an email out when he knows everything is good!
----
--[[User:KimMeier|KimMeier]] 18:08, 23 January 2009 (PST)
* Removing these subjects from the "new batch" because didn't complete 200 trials: 07, 15, 35, 43, 64, 71
* There were duplicate 3039s so we artificially changed one to 3099 (inside file as well. see below)
----
--[[User:MarkBlair|MarkBlair]] 22:44, 22 January 2009 (PST)
I made figures for ORIS and FEEDBACK2 CSS papers. 
The following is a link to a zipped folder with pdf and eps figures, as well as the .m and 
.mat files [[Media:Oris2CategoryStucture_Plots.zip‎]]

----
Meeting
--[[User:KimMeier|KimMeier]] 13:46, 22 January 2009 (PST)
* Kim will email out people below and explain their tasks to them

* Get Michael to do the figures and to ask Calen how

Figures:
* ORIS: - one image with three randomly selected values from one of the files. - one image showing o0, o45, o90; s0, s45, s90 -decision bound figures (Mark)
* FEEDBACK: - image (screenshot or reconstruction) of feedback to incorrect response being presented. -same for feedback to a correct response  -decision bound figures (Mark)

METHODS:
*Bill, please make (and/or get Aaron to do) a table with category distribution parameters similar to Mashby papers

Measurements:
* Get Jordan to do measurements
* features: equidistant from the centre and how far apart from each other


* Friday eve/night: Kim and Bill in lab with analysis
* Data tables from Bill: Friday night or Saturday

* Mike: will write results, whether he does stats or Mark does stats

* Monday: sit down and talk about results for discussion

* Leeza: make lists

----

'''Raw Data to SQL: A Log + Instruction'''
- by Bill

'''1. Collect files from each booth and put them into a folder'''
- Experiment level (ExpLvl) : Collect all "BoothX.txt" and copy them into the same text file (in the future, probably put them into the same folder).
- Trial level (TrialLvl) : Collect all files from TrialLvl folder and put them under the same folder.
- Gaze files: Collect all gaze files from main experiment folder and put them into a GazeLvl folder.

'''2. Raw data clean-up'''
- This is currently done by hand, which is excruciatingly boring (although I wasn't the one who had to do it.)
- Remove crashers: Look through all TrialLvl files to find people with less than 200 trials. Write those numbers down.
- In ExpLvl, delete rows associated with the crashers. In TrialLvl, and Gaze data, delete files associated with crashers.
- Subject ID typo clean-up. This is tricky. Call 911.

'''3. Import to SQL'''
- Go to the server machine, find SQLImport under the /Shared/ folder. (In the future, SQLImport can be accessed from SVN.) 
- Check SQLImport files to make sure all the configurations are set properly to the experiment to be uploaded.
- In matlab, make sure no files in current directory end with "Fix".
- Run SQLImport script.

Note: currently, the SQLImportFixLvl (the fixation identification script) is making mysterious duplicate rows. We are temporarily fixing this by uploading with primary key "Subject, TrialID, Phase, Start".

'''4. SQL clean-up'''
- There will be four tables. Exp table, trial table, fix table, and gaze table. Currently I have no plan to use the gaze table. In the future, we should probably use gaze tables to confirm data, in case certain important information is lost in the fixation identification process.
- Add fixation location column and functional relevance column to the fix table.
- Set fixations to NULL if they are in trials with GazeCollected lower than .75

Note: RowID
RowID is the primary key in all tables. They must be continuous for certain scripts.

'''5. Eat supper'''
- Go to a local restaurant and order something with chicken in it.

----

'''Subjects week of Jan 19-23'''
* '''Hi guys, please enter any subjects you have below. Start with subject number 3001. Skip any subject numbers ending in a 2 or 6. (after someone does 3001, do 3003, 3004, 3005, 3006, 3007, 3009..... I'm sure you get it.) Thanks! KM'''


'''January 23'''

* 3073-9 - 50min KM
* 3071-5 - Same problem with finding eyes as below (also had glasses), with these additions: I got a measuring tape and held it out to see where her eyes should be; in addition to me showing her where her eyes should be (because it works on me), Bill tried and it worked for him too. Also, she was quite tall sitting down. KM
* 3070-3 - 70min KM --- Subject said that she would have to click and hold down the button to show the stim. Sometimes if you click, the stim pops up and goes away really quickly. I think I saw another subject doing this too but didn't realize why.
* 3069-5 - contacts 30min KM
* 3067-9 - 30min KM
* 3065-3 - contacts 45min KM
* 3064-7 - pseudo-crash: ET calibrated fine but couldn't find eyes during category experiment. Wore glasses. No long bangs in front of eyes. Subject tried without glasses too, to no avail. Worked on me -- twice. Tried to show her where my eyes were and told her to try like that. Still didn't work on subject. Adjusted subject and got her to move head around (slide back, forward, slouch, up, down, etcetcetc) Got Mike to help but still couldn't get it. Tried a few trials and still didn't work.  KM
* 3063-3 - 30mins KM
* 3061-5 - glasses 65min KM
* 3060-7 - glasses 40min KM
* 3059-9 - glasses 65min KM
*3057-7 - glasses. 25 minutes. MF
*3055-5 - no glasses/contacts. 37 minutes. MF
*3054-3 - glasses. 35 minutes. MF
*3053-9 - glasses. 40 minutes. MF
* -3052 was typed into booth 9 but not actually used
*3051-7 - contacts. 40 minutes. MF
*3050-5 - contacts. 35 minutes. MF 
*3049-3 - contacts. 40 minutes. MF
*3048-5 - no corrective lenses. 37min. LL
*3047-3 - no corrective lenses.40min. LL
*3045-5 - no corrective lenses. 40min. LL
*3044-3 - contact lenses. 37min. LL

'''January 22'''
*3043-3 - no glasses/contacts. 55 minutes - did not finish, accidentally minimized and was unable to reopen. MF
*3041-7 - contacts. 38 minutes. MF
*3039-7 - no corrective lenses. 44 minutes JB -------'''!!!'''
*3039-5 - wears contacts. 32 minutes JB      -------'''changed this to 3099 (file name and within file find/replace)'''
*3037-3 - no corrective lenses. 33 minutes. JB
*3035-9 - contacts. 30 minutes did not finish because of calibration issues. MJW/JB
*3034-7 - no corrective lenses. 41 minutes MJW/JB
*3033 - do not use this number. BC
*3031-5 - no corrective lenses. 50 minutes MJW/JB
*3030-3 - wears contacts. 46 minutes MJW/JB
*3029-9 - glasses and long hair. Eye tracker would not calibrate - said not enough gaze data. Ran him anyway for response data. 33 min. MJW
*3028-5 - no contacts. 50 min. MJW
*3027-3 - contacts! 46 min. MJW

''' January 21'''
*3025-3 - wears contact lenses. 36 minutes. JB
*3024-7 - wears glasses. 34 minutes JB
*3023-5 - wears glasses. 1 hour. JB
*3021-3 - no corrective lenses. 45 minutes exactly JB

*3020-7 - wears corrective lenses. Says calibration screen popped up pretty often. 45 mins. AN
*3019-9 - wears corrective lenses. 50 min. AN

*3018-5 - no corrective lenses. 40 min. AN
*3017-7 - wears corrective lenses. 43 min. AN
*3015-9 - no lenses. crashed. did not pick up eyes. 40 min. AN

*3014-3 - wears corrective lenses. 35 min. AN
*3013-5 - no lenses. 45 min. AN
*3011-7 - no lenses. crashed. ran wrong Oris (1.8 instead of 2) program. 25 min. AN
*3010-9 - no lenses. 45 min. AN

''' January 20'''
* 3009-3 - no lenses. 30 min. AN
* 3008-9 - no lenses. had recalibration screen pop up more times than usual. 47min. AN
* 3007-7 - no lenses. crashed was unable to finish. 40min. AN
* 3005-5 - no lenses. 35 min. AN 
* 3004-3 - wears corrective lenses. 35 min. AN
* 3003-9 - wears glasses. 35min. AN

''' January 19'''
* 3002 - wears glasses. 30min. LL
-I'm sorry, When i started the subjects up I only read the message half way. I didn't realise i had to skip 3002...sorry. Maybe something can be done to save the results? LL
* 3001 - wears glasses. said that the calibration screen came up repeatedly and that after a while her eyes hurt. 35min. LL
----
Discounting (known) crashers only, January subjects as of end of Jan 21:
* Even = 11
* Odd = 16
----
Nov/Dec subjects only:
* Even = 23
* Odd = 15
----
--[[User:MarkBlair|MarkBlair]] 22:15, 18 January 2009 (PST)  So, we are behind. The intro isn't really anywhere near done, but we're working on it. We have a week because the data collection won't really be finished until next Friday. 
----
* Subject 6067 (in booth 5, we called it booth 10) -- no lenses, crashed (This is Jordan's) AN

==== Meeting: Setting up analysis ====

Things to look at:
* Do RB and II have different patterns of optimization?
** How to explain the optimization pattern differences statistically: We'll look at graphs and go from there
* Can we use error as a predictor of optimization?
* Does OSPAN score predict anything? (pattern/curve/faster/larger/etc optimization; acc?)
* Set up table with subject/opsan/category/optimization bins/acc bins and try bin to 20 (10 trials each)


* We'll run subjects week of 19-23; Kim will talk to Leeza, Jordan, Michael, Aaron and get them set up
* Calen will make sure eye-trackers are ready for the 19th
* General time line: Intro done by 16th, subject-running 19-23, finish final draft by Jan 30

* --[[User:KimMeier|KimMeier]] 17:24, 8 January 2009 (PST)

----

Subject count as for December 7th: 33
Not counting 6000s yet because not sure what's going on.
Not counting 2001-2017 because of different eye correction criteria
*Hey Bill, I don't know what's up with the 6000's either. Sorry about that. I must have typoed 6063 into the wiki (unless I actually ran that number, that would be weird -- double check for a 2063) and then Calen just used the 6000 level because he was going by what I listed on the wiki. KIM

Subjects not finishing experiments due to time-out or crash:
2020, 2021, 2023, 2025, 2029, 2031, 2041, 2043, 2045, 2061

==== Subject Running ====
'''Nov 28'''
* 6066-9: No contacts
* 6065-5: No contacts. eyes starting hurting and couldn't continue
* 6064-3: No contacts
* 6063-3: Problems. Calen is helping. Problems not solved, subject didn't run. KM
* 2062-9: 40 mins KM
* 2061-5: 25 minutes in, it crashed. No data. KM

* 2060-9: 45 mins KM
* 2059-5: 45 mins KM

* 2058-3: No lenses. Trouble calibrating top right even after many tries. 34 minutes. "As I became better at the task, I don't even think I moved my eyes from the middle. I could just do it really quickly." Calibration screen didn't come up much. KM
* 2057-5: Glasses. Trouble calibrating at first (bottom right had long trails) but after a few tries was fine. Calibration screen came up every 5 or so trials. 51 minutes

* 2056-  - Glasses
* 2054-  - No lenses
* 2053-  - No lenses
* 2052-  - No lenses
* 2051-5 - No corrective lenses. 33 minutes. MW
* 2050-3 - No corrective lenses, 37 min. MW
* 2049-5 - No corrective lenses, 49 min. MW
* 2048-3 - No corrective lenses, 48 min. MW
* 2047-3 - No corrective lenses. 41 min. MW
* 2046-5 - No corrective lenses, 38 min. Many gaze corrections. MW
* 2045-3 - No corrective lenses. Crashed partway through. MW
* 2044-5 -no corrective lenses. 44min. LL.
* 2043-9 -no corrective lenses. The screen froze on recalibration window after about two trials of the organism-no matter how much he moved, the eyes would not be picked up at all. I tried as well, and nothing happened. Just gave him credit and closed the window. LL.
* 2042-3 -no corrective lenses. 36min. LL.
* 2041-5 -no corrective lenses. Wasn't able to finish, because someone was waiting to go in and he was taking too long. I just gave him credits and closed the trial. LL. 
* 2040-3 -no corrective lenses. Inquired about the length of the experiment, which ended 2min after. Felt that he'd picked up on the distinguishing feature of the organelles fairly quickly. 35min. LL.
* 2039-9 -wears glasses. shaggy bangs that sometimes cover top part of the eyes. 43min. LL.
* 2038-5 -no corrective lenses. 40min. LL.
* 2037-3 -no corrective lenses. 46min. LL.

'''Nov 27'''
* 2036-3 - Wears contacts. 43 minutes. MW
* 2035-5 - Wears glasses. 51 minutes. MW
* 2034-5 - No corrective lenses, but really long shaggy hair that may block eyes. 32 minutes. MW
* 2033-9 - No corrective lenses. 40 minutes. TM.
* 2032-5 - Wears glasses.
* 2031-3 - Wears glasses. Recalibration required after many of the trails. TM.
* 2030-9 - Wears glasses. 41 minutes. TM.
* 2029-5 - Wears glasses. Did not finish due to recalibration after trails. TM 
* 2028-3 - No corrective lenses. 50 minutes. TM.
* 2027-9 - No corrective lenses. Woo-hoo! Almost zero recalibrations.  55min. HW.
* 2026-5 - No corrective lenses. 53min. HW.
* 2025-3 - No corrective lenses. Experiment froze at 55 minutes. HW. 
 
* 2024-5 - No corrective lenses. 28 minutes. HW.
* 2023-9 - Wears glasses. did not finish due to recalibration after every trial. HW
* 2022-3 - Wears contact lenses. recalibration every 3 trials. 46min. hw.

'''Nov 26'''
* 2021-5 ERROR: Eyetracker was not online / could not gain calibration at the beginning of stimulus feedback section.  data lost. UW
* 2020-9 glasses. ERROR: Eyetracker was not online / could not gain calibration at the beginning of stimulus feedback section.  data lost. UW 
* 2019-9 - 35 mins. UW
* 2018-3 - 28 mins. subject wears contacts. Problems calibrating top 2 corners even after 8 attempts. UW   

'''Nov 25'''
* 2017-9   - wears contacts. start 12:38p. did not finish, had to go to class. HW
* 2016-5  - wears glasses. No problems. 41min. HW
* 2015-3 -wears glasses. PROBLEM *re-calibration screen came up after ever trial.* 50 min. HW
* 2014-9 - 60Hz did not finish

* 2013-5 - 60Hz seems to work

Actually, on a second thought, I'm changing the eyetracker from 120Hz to 60Hz and see whether it's going to be any better.

I'm letting the next 3 subjects go because I'd rather take a look at the eyetracking problem than collecting bad data.

* 2012-9 - did not complete. screen pop up every time. Subject was able to readjust himself every time, but the eyetracker still requires a new adjustment every time after.

* 2011-5 - internal error. screen pop up every time. NOTE: The subject said the eyetracker could not find his eyes, so I just got him to do it without. Eyetracker seems to get an internal error if the subject keeps hitting the spacebar without getting it to find the eyes.

* 2010-3 - did not complete. screen pop up every time

'''Nov 24'''

''3:30''
* None of the three below subjects worked this time either. I got the following error message boxes in booth 3 and 5 (not in booth 9, but it also stopped working) during track status screen:
  Routine: TET_StopTracking()
  Error Script: 5
  Error Text: Internal error, please report to support@tobii.se.
  TET support will now be disabled.
* There was an [OK] box to click, but the cursor wasn't there - pressed enter, experiment proceeded for one trial, and track status screen pops up again along with this same box again.
* 2009 - Booth 9 - Trouble with top-row calibration. Subject does not wear glasses or contacts. 
* 2008 - Booth 5
* 2007 - Booth 3
* Looks like I forgot 2006, oops. Someone can use that number next.
''2:30''
* 2005 Booth 9 - start 2:30 (Note that I originally tried this subject in Booth 5. I had to switch subject to Booth 9 because skip=true in Booth 5 and I needed to change it. Subject's calibration was fine in booth 9, but not when I tried Booth 5. Subject wears glasses, Clearview had trouble calibrating (large trails; and sometimes, would just not bother calibrating and would close the calibration screen).) Subject did not complete experiment - see 2004 KM
* 2004 Booth 3 -  E-Prime not connected to eyetracker - subject did not finish experiment. We thought we had fixed this problem before this round of subjects came in by changing the details in E-Studio (location / address of eyetracker). When we test it and skip=true it worked for us. Calen tested by going through with WM task there (skip=false), and it still worked. We're not sure why the track status screen freezes for subjects. We didn't make any changes other than recompiling. It worked for Calen, so hopefully it will work for the next subjects. We'll see when we run the next ones. KM
''1:30''
* 2003 Booth 9 - E-Prime not connected to eyetracker - subject did not finish experiment KM
* 2002 Booth 3 - had trouble with top row calibration. Subject wears contacts - this may be why? E-Prime not connected to eyetracker - subject did not finish experiment KM
* 2001 Booth 5 - E-Prime not connected to eyetracker - subject did not finish experiment KM
------
--[[User:KimMeier|KimMeier]] 20:52, 23 November 2008 (PST)
*'''ORIS 2 is ready to run. Changes: orientation stims are 1.5 degree difference instead of 1. II task is slightly easier (means of category distributions are slightly farther apart and tails are longer).'''
* [[ORIS-log]] for reference