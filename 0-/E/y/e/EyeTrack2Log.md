* Back to [[EyeTrack]]

==Subjects==

'''August 9, 2007, MW'''
*1430 - 25 mins - learner

*'''I think Gordon forgot to put down another 1430 and 1431 here'''
*"I totally pushed store! But uh, oops?"

'''August 7th, 2007, GP'''
*1429 - 26 mins. Paid - Figured out the rules at the end. Don't know if he got 24 right in a row, however.

'''August 4th, 2007, MW'''
*1428 - 40 mins, paid - didn't figure it out for a long time, got it towards the end.

'''August 3rd, 2007, CW'''
*1427 - 30 mins. paid.

'''August 3rd, 2007, KS'''
*1426 - 30 mins - Enthusiastic and interested going in. Figured out categories. Was sleepy after a while and had a hard time keeping alert: the lost-eyes warning came up a bunch then. Enjoyed it, though. Wanted to know what we were studying after & ended up chatting about it a bit. (Yay, enthusiastic subjects!)

'''August 3rd, 2007, LM'''
*1425 - 30 mins. Paid.
*1424 - 35 mins. Eyetrack Recalibration screen came up every 3-4 trials - she admitted that she had to blink a lot though when looking at screen. Paid.  

*'''Subjects 1422 and 1423 have already been saved but there is no log of them?'''

'''August 2nd, 2007, CW'''
*1421 - 35 mins. Extracted the pattern. Paid. 

'''August 1st, 2007, BC'''
*1420 - 35 mins. Didn't get the rules. :-< Recalibrate after every few trials although every time the screen pops up the eyes are in the center. May be due to blinking.
*1419 - 35 mins. Paid.

'''August 1st, 2007, CW'''
*1418 - 30 mins. Wants to be notified regarding results. Paid.

'''July 31st, 2007, GP'''
*1417 - 30 mins. Crashed. LoadImage Error: Image Copy Process failed. Line: 3434. Error: -999
*1416 - 20 mins. No questions 
*1415 - 25 mins. Paid.

'''July 26th, 2007, GP'''
*1414 - 25 mins. Was a little confused by the instructions.

'''July 24th, 2007, GP'''
*1413 - 35 mins. No questions. Didn't notice at first that red means incorrect and green means correct.
*1412 - 27 mins. No questions.

'''July 24th, 2007, KM'''
*1411 - 24 mins. Problem with calibration. Couldn't get the upper left dot thing to calibrate properly. I pressed recalibrate about eight times. (Not an exaggeration, I swear!) It just wouldn't calibrate. I don't know how much of a problem that's going to be. I mean, most of it is fine, it was just that one dot.. oh well. I'm running him anyway. Maybe it'll be okay? Maybe? (Kim did you try adjusting the chair height? It might help - Bill) (Yes I did.)
*xxxx - couldn't run the subject because of the stupid fire alarm. BOO!

'''July 19th, 2007, GP'''
*1410 - 25 min - paid. Thought at first that each category is unique to a stimulus. Figured out later that it had to do with dimensions. 

'''July 19th, 2007, MW'''
*1409 - 35 min
*1408 - 30 min - paid
*1407 - 30 min - paid
*1406 - 30 min - paid

'''July 18, 2007, BC'''
*Subject 1405 - 30 mins. Paid subject. Didn't figure out the rules :( Adjusting chair height is a good thing to do if calibration does not work at first.
*Subject 1404 - 35 mins. Figured it out and said she thought the rule would be more obvious.


'''July 17, 2007, GP'''
*Subject 1403 - 20 mins. Crashed. Eyetracker server suddenly died. Subject was unclear on the instructions.
*Subject 1402 - 30 mins. No questions.
*Subject 1401 - 12:32 - 1:22. 50 mins(!). Paid. Had a bit of trouble calibrating. Was not too clear on the instructions.

'''Note - Please begin with subject 1401 and use Eye Track 2.1'''

==Begin ""EyeTrack"" 2.1==

'''July 17, 2007, CW'''
*Old subject files moved into ""EyeTrack"" folder on labspace. 

'''July 13, 2007, CW'''
*A bug was found. The script was only logging the final 95 rather than 96 trials. Annoying to say the least. Fixed.

'''July 13th, 2007, LM'''
*Subject 1307 - 30 mins. Paid.

'''July 12th, 2007, CW'''
*Subject 1306 - Paid. 

'''July 12th, 2007, BC'''
*Subject 1305 - 38 mins. Paid Subject.

'''July 12th, 2007, MW'''
*Subject 1304 - 

'''July 11th, 2007, BC'''
*Subject 1303 - 37 mins. Didn't figured out the rules:( Paid Subject.

'''July 11th, 2007, LM'''
*Subject 1302 - 35 mins.  No questions. Paid Subject.

'''July 11th, 2007, FM'''
*Added absolute fixation & fixation duration by category stats to [[FixToPatterns]]. Added filesize and processing time displays to [[MasterFile]]. Added statistics of skipped gazes due to validity failure and skipped gazes due to too short fixation durations to [[FixationFile]] script. 

'''July 10th, 2007, GP'''
*Subject 1301 - Fil told me to run beta because the final file is nowhere to be found. 16 mins. No questions.
*Edited [[SubjectsFile]]/[[FirstFixations]]/[[MinTrials]] to work with new data. Bin and [[GraphPercentage]] still works perfectly 

'''July 10th, 2007, FM'''
*Edited [[FixToPatterns]] file to work with new data, also added relative fixation & fixation duration by category stats to script command-window output. 

'''July 9th, 2007, CG'''
*Subject 1300 - 30 mins. Paid subject.

'''July 6th, 2007, FM''' 
*Edited FixationsFile to work with new conditions and data, fixed a minor bug in [[MasterFile]] that Gordon noticed.  Will update Patterns file Tuesday. 

== Beta Testing Ends - Data Collection Begins==

'''July 5th, 2007, KM'''

We may/may not want to deal with this, with the calibration screen:
*If I press space bar when only one eye is showing (ie, I've got one of my eyes closed), then it will continue on to the next trial. (Will pop a new calibration screen up after the trial.)
*If I press space bar when NO eyes are showing (ie, I close my eyes.. then I realized I couldn't see what was happening, so I physically moved out of the way) the calibration screen disappears. Just shows a blank black screen with your mouse. I //thought// I had broken it (YESSSS) but turns out if I reposition myself so that the eyetracker can see my eyes, the red fixation pops up again.
*If I close my eyes or move my head during the break between blocks, I get a trial, then a trackstatus screen. Chances are subjects are going to be moving their heads or closing eyes during block breaks, so we might want to have the calibration screen pop up right after the break. Otherwise, it'll be popping up after the first trial after the break, and I'm guessing that means that the trial was not tracked properly. (I don't know exactly how it works..)
*Another "issue" I noticed that may not be a problem - again, don't know exactly how it works. I imagine there's a good reason for having the subjects click on the fixation point in the centre - to get their gazes in the centre of the screen. But I noticed that as I'm clicking in the centre, I'm simultaneously saccading to the A-diagnostic dimension. Is this a problem? I tried to figure out if I was saccading BEFORE the click, at the same time as the click, or right after the click, but it's hard to do when I'm thinking about it. Anyhow, I imagine a lot of subjects might do this once they've figured it out and are trying to perform as quickly as possible. Not sure if this is a problem, thought I'd mention it!

'''July 4th, 2007, LM'''
*Beta tested today between subjects.  Tried hitting random keys and clicking very fast all over the place.  It was fine except for the apple key which when hit terminated the program with an internal drawing error.  Also, the eye track checker came up for me a lot again (every 3-4 trials on average).  This could possibly be because I wear contact lenses which correct for astigmatism? 

==Eye Track Beta Testing 1.0==

'''July 3rd, 2007, FM''' 
*Edited [[MasterFile]] from EyeTrack1 to conform to data layout used in EyeTrack2. 

== Alpha Testing End==

Here are my suggestions and things I noticed (omitting what Marcus already e-mailed about earlier) during my alpha run of [[EyeTrack]]:
*I noticed there is still debugging text being shown in the E-Prime console window.  Should probably get removed.
*Calen, I know the change to popup the TrackStatus window is now based on the relative number of validity failures compared to the total number of eyetracker gaze points, but for some trials (specifically the ‚ÄòA‚Äô category ones) that are very short (see one feature, click and click on A), I think the cutoff for the number of failures is too low.  Maybe we need to incorporate some sort of inversely-proportional linearly-changing cutoff value, so the longer a trial is, the lower the proportion of validity failures allowed, but the shorter the trial is the larger the proportion of validity failures allowed.  I hope that made sense.
*Finally, and I think most importantly, add breaks! I did not have a single moment during the entire run where I could relax for one minute and safely look around, rest my eyes, stretch, whatever knowing that the eye-tracker was almost constantly observing me.
*And I fully agree with all of the suggestions Marcus made.

Overall though I think this will work much better.  With the stimulus disappearing when the buttons show up, I think the data will be much cleaner and easier to analyze, and the effects we predicted will be much more obvious.

'''Marcus'''

These are just some notes I took during piloting earlier today:
#Change white on black to yellow on black text - it's easier to read.  Don't switch to blue halfway through, unless there's some reason I was too silly to notice.
#Not "in this study you will take on the role of...".  Just "You are".
#"Once you have made your decision", not  "once you have made your selection"
#Change the colours of the letters in the answer boxes during feedback as well as the outlines of the boxes.
#The cheater detection (for too-quick clicking) is too sensitive - I got it several times when I was just responding fast to an "A"
#The instructions in general need changing, but you already knew that... 
==Alpha Test Begin==

[[EyeTrack3Log]]