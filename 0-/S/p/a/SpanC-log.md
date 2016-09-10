* back to [[Varied Dimension Categorization]]

'''Log Manager: Michael'''

SpanC = Memory Span and Categorization

= ToDos Worth ToDoing =

{{todo | Make Chart | Michael Fry}}
*Adapt fixDur and probfix to SpanC


= ToDos that are ToDone =

--[[User:Michael | Michael]] 12:43, 30 November 2010 (PST)
*[subject condition classification meanACCFirst100trials meanACCLast100trials numFix durPropFix] done

--[[User:KimMeier | KimMeier]] 09:40, 15 November 2010 (PST) Here's a plot of subjects in spanc showing their RT and accuracy. Subject 7004 was probably a random responder, not a non-learner. You can get this data by running 
 >> output = randomResponderDetector('spanc');

[[SPANC-randomcheck-RTvsACC.png | width=600px]]

--[[User:KimMeier | KimMeier]] 12:42, 12 November 2010 (PST) The SpanC folder on the SVN now includes a script that makes individual plots for each subject. There is also a folder within spanc called "individiualProportionAndAccuracyPlots" or something obvious like that, and it contains the output of this script. Each plot contains the proportion of time a subject spent on each of the three features. The data is binned to 20, so there are 10 bins of 10 trials each for each stage of the experiment. Accuracy is plotted as well. I wrote the script to label the plots clearly with each subject condition (since you might not know what "classification 7" means offhand unless you have robot memory). I've attached one so you can see an example. This doesn't ignore trials on which more than 25% of gaze points were dropped (that's not really worked into gnarly yet, but if you want the data we can get it).

--[[User:KimMeier | KimMeier]] 10:54, 9 November 2010 (PST) "Classification" on the ExpLvl is now SubjectCondition to gel with oris and other kinds of multiple-condition experiments. Warning, your scripts might be sad.

--[[User:Joe Thompson | Joe Thompson]] 11:15, 4 November 2010 }
*Made Chart (Joe's hot script is on bill's computer.  "spancChart" in Spanc directory)


--[[User:Michael | Michael]] 11:15, 4 November 2010 (PDT)todo | Meet Mark (and kim) | Michael Fry}}
*Done: produce a chart: 
* [subject condition classification meanACCFirst100trials meanACCLast100trials]
*Then add probability of fixating a feature & proportion of fixation duration


--[[User:Michael | Michael]] 11:15, 4 November 2010 (PDT)todo | Adding coding scheme on Exp Lvl | Michael Fry}}
*    classification:    vector 1xlength(subjects) with the following scheme
*                       1: 3-3 condition    all features revealed
*                       2: 2-2 condition    relevant features always revealed
*                       3: 2-3 condition    relevant features always revealed
*                       4: 3-2 condition    relevant features always revealed
*                       5: 2-2 condition    one relevant feature covered over whole experiment
*                       6: 2-3 condition    one relevant feature covered during first 100 trials
*                       7: 3-2 condition    one relevant feature covered during last 100 trials

--[[KimMeier]] 12:07, 2 November 2010 (PDT) There is a column on the SpanCTrialLvl called ExcludeP2. This is 0 or 1, 1 if a trial should be excluded for having more than 25% of gaze points dropped. The P2 indicates Phase 2. This flags 6.67% of all trials.

--[[User:Michael | Michael]] 10:21, 21 October 2010 (PDT) Thanks to Kim I was able to reupload FixToAOI() and GenSpanCFunCRel(). So the new fixation is good to go except weird subject 7108
*Fixed 7108

--[[User:KimMeier | KimMeier]] 08:01, 21 October 2010 (PDT) SpanC backup table was made, fixation corrections were checked at sliding windows of 29, 49, 99. They're all not bad, we went with 49. No subjects needed to be excluded. New x,y was uploaded. Next: reassign location, then location to functional relevance.

--[[User:Michael | Michael]] 12:41, 23 September 2010 (PDT)todo | Add Func Rel Column | Michael Fry}}
*Code complete, awaiting review (not assigned yet, sit down with Kim Wednesday around 1)
*funcRel values range from 1-10
**1 - one of two features which linearly separate the space
**2 - the other of two features which linearly separate the space
**3 - the third dimension which may be used in conjunction with the others to separate the space in 3D (but not necessarily)
**4 - button A
**5 - button B
**8 - static covering a funcRel = 1
**9 - static covering a funcRel = 2
**10- static covering a funcRel = 3

--[[User:Michael | Michael]] 12:25, 21 September 2010 (PDT) 

--[[User:Michael | Michael]] 12:25, 21 September 2010 (PDT) Come up with data deciphering design | Michael Fry}}
*Design finished, coding has been done for funcRel - funcRel values range for 1-10

--[[User:Michael | Michael]] 14:06, 14 September 2010 (PDT) 
*Looking through subject stim data, calculating what dimensions differentiate stimuli types.

--[[User:Michael | Michael]] 13:34, 9 September 2010 (PDT)
*Uploaded base SpanCFixlvl (x y duration trialid trialphase subject etc.)
*Uploaded AOI based off of ORIS2 AOIs
*Talked to Mark, Bill, Kim about functional relevance scheme

--[[KimMeier | KimMeier]] 07:18, 11 August 2010 (PDT) 
* Subjects renamed: 7080-5 to 8080, 7081-7 to 8081, 7082-9 to 8082, 7088-5 to 8088, 7089-5 to 8089, 7090-7 to 8090.
Collection info:
* Subjects not completed, not on SQL: 7087-3, 7015-7, 7045-7, 7070-9. 
* Subjects who crashed and restarted the experiment, not on SQL: 7045-9, 7070-3.
* Subjects with bad gaze data (<70% collected in phases 2 and 4), not on SQL: 8080, 7027 (glasses), 7022, 7052, 7114, 7089, 7103, 7034 (contacts), 7020, 7023 (neither).
 %  Subject
 35 7027
 54 7034
 54 7023
 55 7103
 56 7089
 63 7114
 66 7052
 67 7020
 68 7022
 69 8080
* Gaze, Trial, and ExpLvls are up. FixLvl needs to be uploaded - to do this, we need AOIs, funcRel, etc. Then need to run fixation offset tools.

--[[User:Michael | Michael]] 09:25, 18 May 2010 (PDT) Subjects finished running
*Awesome everyone!

--[[User:Michael | Michael]] 15:53, 16 March 2010 (PDT)todo | Alpha Fixes | Michael Fry}}
*All alpha test fixes have been completed including: instruction fixes, image clean-up, fewer fixation checks, break updates

--[[User:Michael | Michael]] 15:53, 16 March 2010 (PDT)todo | Alpha Testing | Michael Fry}}
*On like Donkey Kong
*Explain Item 1.

--[[MarkBlair]] 12:09, 15 March 2010 (PDT) We decided NOT to run ANT or SymmSpan. We will wait to see the data, and incorporate the ANT or WMC in the next experiment. 
--[[MarkBlair]] 12:09, 15 March 2010 (PDT) We decided to keep the 4 condition structure, just to see what the data look like.  We needn't report the data if it is not interesting. 

--[[User:Michael | Michael]] 12:27, 8 March 2010 (PST)todo | Final Fixes | Michael Fry}}
*category structure - fixed instructions but categories still messed

--[[KimMeier]] 11:39, 5 March 2010 (PST) Made a smoother image, emailed it to Michael, also put it in Booths 3 and 5 (renamed the other one to OLD)

--[[Michael]] 15:13, 2 March 2010 (PST)toDo | Final Fixes | Michael Fry
*Subject column

= The Real Deal =
Outline of how to run Spanc: [http://cslab.psyc.sfu.ca/wiki/index.php/ParticipantRunningProcedures#Instructions_for_running_SpanC Spanc Running Procedures]

Data Entry Blank Template:

    * S#-B# - Sex, vision. (start time, end time) Total time: . XX.

'''April 13'''
*7118-9 - male, neither. (2:32-2:58). Total time: 26min. MF.
*7117-5 - male, contacts. (2:28-2:53). Total time: 25min. MF.
*7116-7 - female, contacts. (2:06-2:44). Total Time: 38min. MF.
*7115-3 - male, neither. (2:03-2:40). Total time: 37min. MF.

'''April 12'''
* 7114-5 - male, contacts. (14:03, 14:34) Total time: 31min. TC.
* 7113-3 - female, contacts. (13:44, 14:12) Total time: 28min. TC.
* 7112-5 - female, neither. (10:40, 11:11) Total time: 31min. TC. '''NOTE:''' Subject ran in booth 3 but I entered it as 5. You're welcome.

'''April 9'''
* 7111-9 - male, contacts. (11:14, 11:31) Total time: 17min. AC. '''NOTE:''' Could not calibrate for top left corner.
* 7110-7 - female, neither. (11:01, 11:26) Total time: 25min. AC.
* 7109-5 - female, neither. (10:48, 11:25) Total time: 37min. AC.
* 7108-3 - female, neither. (10:45, 11:18) Total time: 32min. AC.

'''April 8'''
* 7107-9 - female, contacts. (11:36, 12:10) Total time: 34min. AC.
* 7106-7 - female, neither. (11:34, 12:06) Total time: 32min. AC.
* 7105-5 - male, glasses. (11:20, 11:46) Total time: 26min. AC.
* 7104-3 - male, contacts. (11:12, 11:52) Total time: 30min. AC. '''NOTE:''' Difficult calibration. Repeated attempts still left 2-3 points in need of recalibration.
* 7103-3 - male, contacts. (10:08, 10:38) Total time: 30mins. AA.
* 7102-7 - female, contacts. (10:05, 10:30) Total time: 25mins. AA.
* 7101-5 - female, neither. (10:00, 10:26) Total time: 26mins. AA.
* 7100-3 - male, glasses. (9:30, 10:04) Total time: 34mins. AA.

'''April 7'''
* 7090-5 - female, neither. (11:58, 12:26) Total time: 28mins. AA.
* 7089-3 - female, contacts. (11:36, 12:20) Total time: 44mins. AA. '''NOTE:''' After repeated attempts I could not get even a semi-decent calibration. May have been because subject had colour contacts.

'''April 6'''
*7088-5 - female, neither, (3:30, 4:00) 30 mins. JB.
*7087-3 - female, neither, (3:20, 3:46) 26 mins. JB. CRASHED.
*7082-7 - female, glasses, (2:55, 3:22), 27 mins. JB
*7081-5 - female, neither, (2:51, 3:25), 34 mins. JB
*7080-3 - female, neither, (2:25, 2:55), 30 mins. JB.      
*7099-9 - female, contacts, (2:03, 2:36), 33 mins. MF.
*7098-5 - female, glasses, (1:50, 2:21) 31 mins. MF.
*7097-7 - female, neither, (12:43, 1:16) 33 mins. EW
*7096-5 - female, glasses, (12:42, 1:09) 27 mins. EW
*7095-9 - female, contacts, (12:33, 12:57) 24 mins. EW
*7094-3 - female, neither, 24 mins. EW
*7093-5 - female, glasses, 22 mins. EW
*7092-3 - female, neither, 26 mins. EW
*7091-9 - female, contacts, 29 mins. EW
*7090-7 - female, glasses, 22 mins. EW
*7089-5 - female, glasses, 34 mins. EW
*7088-3 - female, neither, 32 mins. EW

'''April 1'''
* 7087-9 - female, neither. Total time: 21min. AC.
* 7086-5 - female, neither. Total time: 31min. AC.
* 7085-3 - male, neither. Total time: 40min. AC.
* 7084-3 - male, neither. (10:31, 11:00) Total time: 29mins. AA.
* 7083-5 - female, neither. (10:27, 10:54) Total time: 27mins. AA.
* 7082-9 - male, contacts. (10:03, 10:39) Total time: 36mins. AA.
* 7081-7 - male, contacts. (9:57, 10:32) Total time: 35mins. AA.
* 7080-5 - male, glasses. (9:31, 9:59) Total time: 28mins. AA.
* 7079-3 - male, glasses. (9:28, 10:18) Total time: 50mins. AA.

'''March 31'''
* 7078-9 - female,  glasses. (12:07, 13:39) Total time: 32mins. AA.
* 7077-7 - male,    neither. (11:59, 12:40) Total time: 41mins. AA.
* 7076-5 - Female, contacts. (11:40, 12:18) Total time: 38mins. AA.
* 7075-3 - Female, contacts. (11:36, 12:01) Total time: 25mins. AA. '''NOTE:''' Subject ran in 5-1 right before Olympic break. Spent several minutes trying to get a decent calibration but could not get the top row of points calibrated.

'''March 30'''
*7074-3 - male, glasses, (4:00, 4:24). 24 mins. JB
*7073-9 - males, glasses  (3:58, 4:38). 40 mins. JB
*7072-7 - male, contacts (3:36, 4:12) 36 mins. JB
*7071-5 - male, neither (3:30, 4:02) 22 mins. JB
*7070-3 - male, neither. (3:27, 3:47) 20 mins. JB
**'''Note:''' Crashed in booth 9 at 3:25 after running for 8 minutes, tried again in booth 3
*7069-3 - female, neither. (2:47, 3:16) 29 mins. MF
*7068-9 - female, neither. (2:34, 3:14) 40 mins. MF
*7067-7 - male, contacts. (2:31, 3:15) 44 mins. MF
*7066-5 - male, contacts. (2:01, 2:45) 44 mins. MF
*7065-3 - male, neither. 25 mins. MF
*7064-5 - female, neither. 40 mins. EW
*7063-9 - female, contacts. 18 mins. EW
*7062-7 - female, neither. 37 mins. EW
*7061-3 - female, glasses. 40 mins. EW
*7060-5 - female, neither. 46 mins. EW
*7059-3 - female, glasses, 23 mins. EW
*7058-7 - female, contacts, 27 mins. EW
*7057-9 - female, neither, 21 mins. EW
*7056-5 - female, contacts, 26 mins. EW
*7055-3 - female, contacts, 26 mins. EW

'''March 29'''
* 7054-7 - female, neither. 24mins. TC.
* 7053-5 - male, glasses.  28mins. TC
* 7052-5 - female, contacts. 20mins. TC.
* 7051-5 - male, neither. 33mins. TC.

'''March 26'''
* 7050-5 - male, neither.    Total time: 34mins. AC.
* 7049-9 - female, contacts. Total time: 21mins. AC. 
* 7048-3 - female, contacts. Total time: 37mins. AC.
* 7047-5 - male, glasses.    Total time: 23mins. AC.
* 7046-3 - female, neither.  Total time: 36mins. AC.

'''March 25'''
* 7045-7 - female, glasses. Total time: 13mins. PROGRAM CRASHED after 80 trials - Same problem as logged on March 19/10. Moved subject to booth 9.
** 7045-9 - female, glasses. Total time: 17mins. AC.
* 7044-5 - female, glasses. Total time: 47mins. AC.
* 7043-3 - male, contacts.  Total time: 22mins. AC.
* 7042-3 - female, neither. Total time: 20mins. AA.
* 7041-7 - female, neither. Total time: 26mins. AA.
* 7040-5 - female, neither. Total time: 64mins. AA.
* 7039-3 - female, neither. Total time: 37mins. AA.

'''March 24'''
* 7038-5 - female, contacts. Total time: 32mins . AA. '''Note:''' Subject spoke very little English so ''may'' not have understood the instructions. I tried to explain it to her as simply as possible and she seemed to get it, but I'm unsure if she really got it.
* 7015-3 - male, glasses. Total time: 22mins . AA. '''Note:''' Reusing S# 7015 because original 7015 crashed (see log for March 19). Got an alright calibration, but his thick framed glasses made it tough.

'''March 23'''
* 7037-5 - M, glasses, 53mins. JB.
* 7036-3 - M, neither, 25mins. MF.
* 7035-7 - F, contacts, 27mins. MF.
* 7034-5 - F, contacts, 33mins. MF.
* 7033-3 - F, contacts, 25mins. MF.
* 7032-7 - F, contacts, 21mins. EW.
* 7031-5 - F, neither, 33mins. EW.
* 7030-9 - M, contacts, 27mins. EW. (May have been high?)
* 7029-3 - M, neither, 34mins. EW.
* 7028-7 - M, neither, 24mins. EW. NOTE!! I accidentally pressed room 5 instead of 7 in the exp. sorry!
* 7027-9 - F, glasses, 31mins. EW.
* 7026-5 - F, neither, 49mins. EW.
* 7025-3 - F, contacts, 30mins. EW.
* 7024-9 - F, neither, 23mins. EW.

'''March 22'''
* 7023-7 - M, neither. 45mins. TC.
* 7022-5 - F, contacts. 53min. TC.
* 7021-5 - F, neither. 31mins. TC.
* 7020-5 - F, neither. 66mins. TC.
* 7019-7 - M, neither. 25mins. TC.
* 7018-7 - F, contacts. 33mins. TC.
* 7017-5 - F, neither. 53mins. TC.

'''March 19'''
* 7016-9, M, glasses, 49mins, AC.
* 7015-7, F, glasses, 13mins, 13mins, AC. - program "minimized" and could not be restored after 25 trials during two different attempts to run the experiment. Released participant as all other rooms were occupied. Eye-tracker fan laboring. 
* 7014-5, M, contacts, 45mins, AC.
* 7013-3, M, neither, 40mins, AC.
* 7012-9, M, neither, 27mins, AC.
* 7011-7, F, contacts, 36mins, AC.
* 7010-5, F, glasses, 34mins, AC.
* 7009-3, M, contacts, 37mins, AC.

'''March 18'''
* 7008-5 - F, contacts. 28mins. AC. - could not calibrate top right corner, otherwise VG calibration - 
* 7007-3 - M, neither. 37mins. AC.
* 7006-7 - Female, neither.  Total time: 34mins. AA.
* 7005-5 - Male,   neither.  Total time: 27mins. AA.
* 7004-3 - Male,   neither.  Total time: 25mins. AA.

'''March 17'''
* 7003-9 - Female, neither.  Total time: 30mins. AA.
* 7002-7 - Male,   neither.  Total time: 29mins. AA.
* 7001-5 - Male,   contacts. Total time: 25mins. AA.
* 7000-3 - Male,   glasses.  Total time: 33mins. AA.

'''March 16'''
*Start with number 7000

= Alpha and Beta Testing =
'''Others to have run:'''
*Andrew, Gordon, Jordan, Calen, Kim, some random participant who shall remain nameless

--[[TaylorClarke]] 16:38, 15 March 2010 (PDT)
* Ran subject as #33, filled out checklist, sounds like he didn't learn the categories.

--[[KimMeier]] 11:38, 5 March 2010 (PST)
* Subject 13 Booth 5: warp top, orientation left, size bottom. ....basically same comments as below except performance was worse. Phase 1: all features. Phase 2: o feature was gone and I feel like I performed below chance! Features are pasted slightly to the left and up of where they should be, and they still do seem quite large. I want to second my complaint about the gaze correction screen - every single trial it popped up.

--[[KimMeier]] 07:45, 30 December 2009 (PST)
* Subject 13: what I saw: warp top, orientation left, size bottom. Usually if size was big = A, small = B, but could use orientation to help me. I couldn't get perfect though!
* The whole thing took me less than 25 minutes. Are we sure this should be a 1.5h RPS study? Is there supposed to be a testing phase, or just one phase of training?
* error when I finished: Error: the data file did not convert. and then another error message: error occurred reading text file - invalid variable name. line # 5448, error # 78.
* paste is not perfect but I think you said you knew that
* features seem quite big
* AN EYE GAZE CORRECTION SCREEN EVERY TIME! This is way more maddening than I realized. I ran at 120. Can we have a special version for glasses people where a correction screen only comes up, say, once every 4 trials. Or, if X number of correction screens come up then stop showing them. I think it really interferes with learning! And it drives people crazy! 

--[[GordonPang]] 16:01, 28 July 2009 (PDT)
*Ran in SpacC as subject 21
*Some instruction concerns.

--[[Michael]] 15:02, 1 December 2009 (PST)
*Ran as participant 12
*took a long time learn

[[AdamBurnett]] 21:06, 1 December 2009 (PST)
*Ran as participant 23
*concerned about feature detector "crash" screen
*actual crash upon completing

= Pre-Alpha/Beta =

--[[Michael]] 15:02, 1 December 2009 (PST)
*Finalized Alpha version of SpanC, white background, finished instructions
*Wait for Alpha reception to see how it goes
*Points known left to change: 
**The background -> make it smoother.
**120 hz eye tracking?

--[[Michael]] 14:46, 28 July 2009 (PDT)
*Worked with Bill to fix counterbalancing and static stimuli.
*Working on instructions

--[[Michael]] 13:30, 20 July 2009 (PDT)
*Bill's help lead to more advances in SpanC. Things left to do:
**Instructions
**Fix the static stimuli generation
**Control counterbalancing/record information
**Other things yet to be discovered
*Received Symmetry Span from Zach Shipstead, need to change code to record data on computer


--[[Michael]] 14:55, 17 July 2009 (PDT)
*Uploaded spanc stimuli to the computer
*Talked to bill about some issues
*Bill's helping me this afternoon
*Finished a White-text on Black-background version of ANT which is easier for the eyes
**files in '\SVN\projects\Attention-Network-Test-(ANT)\White-Text-Black-Background\'
*Emailed Dr. Engle's lab for a symmetry span task

--[[Michael]] 12:42, 6 July 2009 (PDT)
*Worked on SpanC adaptation of ORIS2 code
**Debugged a lot of the naming issues/subroutine issues

--[[Michael]] 16:05, 23 June 2009 (PDT)
*ANT analysis script and instructions on how to use it are now on the SVN
*The files can be found in directory: '\SVN\projects\Attention-Network-Test-(ANT)'
**Attention.es(2) -> ANT program
**ANTanalysis -> The matlab code to analyze data
**AnalysisInstructions -> Outlines how to organize and analyze data

--[[Michael]] 14:03, 15 June 2009 (PDT)
*The Matlab analysis code for the ANT is almost ready
**Ran into a snag with averaging over unbalanced columns, but its good to go now, just need the loop
*Once it's done it'll be posted with sexy instructions for all

--[[Michael]] 12:32, 13 June 2009 (PDT)
*Oris2 is half-way converted to code for SpanC
*Files created thus far will be posted tothe lab space soon (when i get there on monday) <-temporary log

--[[MarkBlair]] 09:54, 13 June 2009 (PDT)
*Stimuli are created. They are Oris 3 stimuli essentially. 
*Michael and I are working on getting the ANT ready. 
*We recreated the spreadsheet scoring obtained from Dr. Jin Fan (original publisher of ANT - 2002), but had some problems with mismatching data. 
*We are continuing to work on verifying our script. 
--
*Found ANT code online from Dr. Jin Fan's website
*Ongoing - Find research to cite for SpanC - click link for reviews [[SpanC Lit Review]] 
*4/30/09 - Managed to fix the converted e-prime 1.x code to e-prime2
*4/28/09 - First attempt to convert e-prime 1.x code to e-prime 2
*4/27/09 - First look at e-prime 1.x code and beginning of the vision of SpanC