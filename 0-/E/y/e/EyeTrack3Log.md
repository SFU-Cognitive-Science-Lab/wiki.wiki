* Back to [[EyeTrack]]


--[[User:Jordanb|Jordanb]] 11:55, 24 October 2011 (PDT)

For the discovery grant this year (2011), I was asked to reproduce the within trial fixation probability graphs used in ET3. Just for future reference, the call to produce within trial fixation probability graphs was:

TrialFixProbTrim0('eyetrack3',{'learner'}, 'Range', {'Last', 72}, 'Category', {'B1', 'B2'})


--[[User:BillChen|Bill]] 17:31, 8 October 2009 (PDT)
Updates that should've been done a few months ago:

* Eyetrack3 SQL tables now have ExpLvl, TrialLvl, and FixLvl.

* FixLvl comes from the old "FixNew" table.
* ExpLvl comes from the old LP and CP table.

Now the more up-to-date update:

* The "A1" "A2" "B1" "B2" columns have been renamed "LPA1", "LPA2", etc. Because that's what they are.

'''May 16th 2008 - Marcus'''
We found a really weird glitch where subject 1030 had two sets of data for all trials < 43 with completely different time stamps.  After some searching, we realized that this was because the subject numbered as 1032 below, who crashed, had actually been run with the subject #1030.  Since the filename was 1032, no difference was noticed by anyone, but when Fil imported the data to SQL his crash-dropper script didn't catch anything because the original 1030 did not crash.

What we assume happened here is that Kynnin renamed the file to 1032 after realizing that this subject number had already been used.  Or something like that.  At any rate, we don't think it's liable to happen again.

As a result, we deleted all the extra data for trials 1-42 from the Eyetrack 3 and Eyetrack3Fix databases.


'''May 14th 2008 - Marcus'''
Ok, it's been a while since we updated this!  After someone who shall remain nameless (Calen) managed to delete all our SQL databases, we had to re-import all the raw data to SQL.  We realized that we hadn't previously recorded which subjects were validity failures or crashers.  So Fil made a new list, which is here:

Crashers: 1001, 1004, 1018, 1019, 1025, 1027, 1032, 1040, 1047

Validity failures: 1001, 1018, 1040


===number of usable subjects so far: '''24'''===
*Subjects are usable if they've reached & completed the feedback stage. Please update this when you add your subject to the wiki.

==Real subjects==
*It seems like all subjects are taking the full 30 minutes or longer... we might want to consider running 40 minute slots just so they aren't waiting, and still giving them 1 credit since its the calibration and consent that seems to take the extra 5-10. Jordan
*Additional note from Kim: Mark asked me to keep track of the successful learners which is why we have that number up there, but I know it's hard to remember to add to it and it's hard to keep track of which ones have been counted. So I ++did this++ to bad learners. So I could count better.

'''Kynnin, Oct 2nd'''
*(subject booked last week)
*++1049++ - 35 minutes. Didn't figure it out.

'''Luvdeep, Sept 28th'''
*1048 - 30 mins.  Figured it out.
*++1047++ - 40 mins.  Didn't get it.  Was confident that one dimension (the brown circle with 2 or 4 segments) did not change.  She crashed the experiment at the end.

'''Bill, Sept 28th'''
*1046 - 20 mins. Didn't explicitly ask but I think she figured it out? Didn't add this one to the usable subject meter.
*1045 - 45 mins. Figured it out. Glasses caused some problems with eyetracker. During a few recalibrations I had to get subject to stare at the middle of the screen and move the chair around until the eyetracker could pick up the eyes again.

'''Gordon Wood, Sept 28th'''
*1044 - 40 mins. Figured it out.

'''Bill, Sept 28th'''
*++1043++ - 35 mins. Rescheduled subject from last week. Eyetracker couldn't pick up subject's eyes most of the time, so it was almost impossible to get the experiment to resume after the recalibrate screen - even though her eyes were in the same place most of the time, and the initial calibration went fine. I gave her a credit and let her go. Hair and contacts have been excluded from possible causes, and her eyelashes weren't too long either. I wonder what else could've been the cause?

'''Bill, Sept 27th'''
*1042 - 30 mins. Figured it out
*1041 - 45 mins. Contact lenses (curvy reflexive ones, i guess) made it hard for eyetracker to pick up subject's eyes. figured it out
*1040 - 36 mins. Figured it out.

'''Christine, sept 27th'''
*1039 - 50 mins. Participant said that the experiment was okay.
*1038 - 25 mins. Participant said that they figured it out.
*1037 - 40 mins. Figured it out.
*++1036++ - 35 mins. Almost figured in out.
*1035 - 30 mins. 

'''Gordon, Sept 26'''
*1034 - 30 minutes. Figured it out. YAY!!!!! 

'''Kim, Sept 26'''
*1033 - 39 minutes. Figured it out.

'''Kynnin, Sept 25'''
*++1032++ - did not finish (program crash), no useful data - Comments about the experiment: Wishes had remembered the example at beginning. Found it very frustrating. Tried to use paper to organize information, but it lost eyes.
*Crash details: When looking away to write in notebook, lost the subject's eyes. Subject tried to press space bar to continue but the window minimised. (Subject guesses that they missed Space and pressed something else, but not sure what, maybe the Apple key.) Subject clicked on E-prime Run in the windows task bar and got back the experiment window. However, window was a blank white screen with only a mouse cursor visible. (Mouse cursor was stuck on the north-south resizing style.) When I tried to cancel the experiment, it crashed and displayed an "abnormal termination" error dialogue.

'''Fil, Sept. 21'''
*++1031++ - 45 mins, he said he THOUGHT he figured it out but he didn't reach criterion so.
*++1030++ - 40 mins, didn't figure it out...

**Luvdeep, Sept 21'''
*1029 - 50 mins.  Figured it out at the end.
*1028 - 40 mins.  Solved it after a while.  Said the eyetracking screen came up every 5-6 trials. But, the calibration also took longer than it usually does so it could just be this one subject.

'''Mike, Sept, 21'''
*++1027++ - Started 1:15 - Did not Finish.
*1026 - 40 min. Solved it. (Note from Kim: hey guys, don't forget to increment the number at the top when you get a successful subject! THANKS! I've added this one)
*++1025++ - 35 min. Didn't get it (got the difference between B1 and B2, but couldn't differentiate between A's).
*11:30 was a no show, rebooked for 2:00

'''Marcus, Sept 21'''
*++1024++ - 30 min - didn't get it (got the difference between A and B, but not between 1 and 2)

'''Bill, Sept 20'''
*1023 - 23 mins. Solved it. (I think my motivational speech worked, for once) Said it wasn't hard.

'''Gordon, Sept 20'''
*1022 - 60 mins (!) Solved it. I gave subject additional credit for the time it took. - Bill
*++1021++ - 20 mins. Did not learn. 

'''Christine, Sept 20'''
*++1020++ - Finished in 45 min. Don't not complete.
*++1019++ - Failed to complete.


'''Gordon, Sept 19'''
*++1018++ - Calibration was completely bad. Took at least 10 minutes to calibrate right. Subject kept getting the lost eye status page. The experiment itself took at least one hour!! Had to leave for class. Reached learning criterion but did not finish the experiment :(. Gave her two credits because Marcus said so.

'''Kim, Sept 19'''
*1017 (thanks Bill!) - 45 min

'''Calen, Sept 19'''
*1016 - 40 minutes
*1015 - 30 mins. Solved it. 
*1014 - 25 min. Solved it. 

'''Gordon, Sept 18'''
*1013 - 36 min. Subject took 190 trials to reach learning criterion. Was trying to memorize first.   

'''Jordan, Sept 18'''
*Started running subjects at 1:00, gave credit for a 12:30 slot earlier (See Kynnin)
*1009 - Calibration was fine; subject reported she got it. No problems or questions. 25 minutes.
*1010 - Calibration took 6 runs... subject took more than 30 minutes. Said she did get it though.
*1011 - Easy calibration, subject took about 40 minutes to run
*++1012++ - Subject showed up on time, but was late starting.. had to leave at what would've been her half hour due to another research commitment, no data (broke experiment out), but credit given.


'''Kynnin, Sept 18'''
*1007 - 30 minutes, they thought that they had figured out the categories by the end. No questions or comments.
*1008 - 30 minutes, thought figured out categories. Curious about the eyetrack equipment. (Credited by Jordan.)

'''Fil, Sept 17'''
*++1006++ - 30 minutes, figured the As out but not the Bs...

'''MW, Sept 17'''
*1005 - 25 minutes, got it!  Hooray!
*++1004++ - 30 minutes, didn't get criterion, had to leave before termination.
*++1003++ - 35 minutes, didn't get criterion, understood it by the end, had to leave before termination.
*++1002++ - 40 minutes, didn't get criterion.
*++1001++ - I made an executive decision to start with this number.  She had to leave before termination, though :(, so no data.

==Eyetrack 3 Testing==
*Need testing for Eyetrack 3! Put your name and the number you used here when you test!

'''Steve, Sub 9991'''
*The only issues i noticed was that the side buttons on the mouse work for a mouse click,which caused me to mis-select responses at various points throughout the expt.

'''Marcus, subject 201'''
*I felt this experiment was a lot harder than Eyetrack 2, however I'm more seriously sleep-deprived than usual.

Some things that need to change:
*In the new instructions (after you get 18 perfect, or whatever):
*"you have finished your training and are now..."
*"anymore" should be "any more"
*You need a period at the end of sentences
*You need to explain the pink feedback they get for button pushes, something like "when you click on a button, it will turn pink to let you know that your click was recorded, but this does not mean that your response was correct or incorrect."
*Finally, for the final thank you screen, I'd change the font size and color so they match the rest of the experiment. I'm just anal like that.

'''Sep 5, BC'''
*Tested (Subject #12). Oooo that was fun. The rules were easier than the last one, but I kept forgetting the feature correspondence at first. No breaking.

'''Aug 23, KM'''
*Tested (subject #15). Rocked the experiment. Couldn't break it. Instructions were clear.

'''Some Time Ago, GP'''
*Teseted (Subject #10). Didn't break.

[[EyeTrack]]