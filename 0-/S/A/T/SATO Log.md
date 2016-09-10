'''Project Page:''' [[images/SATO Project]]

'''Running Log:''' [[images/SATO Running Log]]

'''Analysis Page:''' [[images/SATO Analysis]]

'''Results Page:''' [[images/SATO Results]]

===To Do===
todo | Set up the basic findings: participant-by-trial | Caitlyn McColeman

===To Done===

--[[CaitlynM | CaitlynM]] 16:20, 11 June 2012 (PDT)
Ugh didn't log this back in the day. The learning criterion was 12, so CP represents the first of 12 trials correct. Screw you, past Caitlyn for not doing this earlier.



--[[BillChen | Bill]] 17:08, 2 March 2012 (PST) On SATOFixLvl subject=4115 and trialid =300, trialphase=2, a fixation has a duration of 332098591.02 msec. It is removed as an anomaly. Further investigation is needed to determine if the error comes from the eyetracker or the identification algorithm. Original RowID 213385. RowID is reuploaded.

--[[CaitlynM | CaitlynM]] 20:01, 22 January 2012 (PST)
Thanks to a pretty dire server space issue, I pulled the SATO raw data from the server and backed it up on the iMac that Joe uses, on this laptop in addition to the back up on the dedicated back up PowerPC.

Individual 'TrialFixProbTrim0' are running. This gives us the probability of participants' fixating features 1, 2 and 3 over the duration of a trial. The plots I'm running are averaged over the whole experiment for each participant. I'll pour through and pull a couple of examples to post on the analysis page.

[[CaitlynM | CaitlynM]] 12:28, 1 April 2011 (PDT)

 | Run stats on findings listed on results page | Caitlyn McColeman}}
* Behavioural measures done
* Have to work out what to do with eyetracking data in the case of a lot of missing values (this is especially the case for data that consider late-experiment fixations to irrelevant features)
[[CaitlynM | CaitlynM]] 22:26, 22 March 2011 (PDT)

* Updated the probability of fixating irrelevant features plots. The labels were mixed up. Need to touch base about the probability of fixating irrelevant features when there is only one relevant feature. Right now, this plot reflect the probability of fixating either irrelevant feature. It should probably be the case that we halve these probabilities so that it's comparable to the case where there's only one irrelevant feature. I want to talk about justifying this again. Something about it still seems wrong. Namely, if a participant ignores one of the irrelevant features in the later experiment, they'd be grouped with someone who was fixating both irrelevant features. 
[[CaitlynM | CaitlynM]] 22:35, 22 March 2011 (PDT)


DONE | Rerun analyses ToDone with random responders excluded and with the updated fixation identification threshold | Caitlyn McColeman}}
* Currently uploading the functional relevance. [[CaitlynM | CaitlynM]] 13:25, 9 March 2011 (PST)
* Fixation offsets going now [[CaitlynM | CaitlynM]] 18:51, 10 March 2011 (PST)
* Getting the bad gaze trials [[CaitlynM | CaitlynM]] 19:09, 10 March 2011 (PST)


Scripts with GPang over the weekend for review. Thanks Gordan!
[[CaitlynM | CaitlynM]] 15:12, 11 March 2011 (PST)

Feedback RT, Stimulus RT, and Accuracy plots are all updated on the analysis page. [[CaitlynM | CaitlynM]] 13:16, 9 March 2011 (PST)

DONE | Run random responder check for each of the four condition assignments... See if there is anything wild happening | Caitlyn McColeman}}


Looked at the random responders overall. Looks like there are six subjects who perform more than one standard deviation quicker than the OVERALL (all subjects) mean and perform at chance. Stay tuned: I'm going to take a look at which condition these folks are in:

  
If they're all in the speed condition then I'm not too sure what to suggest we do with them. [[CaitlynM | CaitlynM]] 14:09, 25 February 2011 (PST)

Update:
Five of the six subjects (4025 4027 4052 4071 4093 4095) identified in the random responder script are in the accuracy condition (4025 4027 4071 4093 and 4095). There are equal numbers assigned to one and two relevant dimensions, so my thought is that we'd be wise to call these folks all random responders and exclude them from analysis. What say we?

[[CaitlynM | CaitlynM]] 14:21, 25 February 2011 (PST) 


DONE | Check Joe's FeedbackRT Script | Caitlyn McColeman}}
* Checked it over and have no changes to suggest. Uploaded a revised version to the SVN in which the only change is a comment to say that it's been reviewed. [[CaitlynM | CaitlynM]] 14:03, 25 February 2011 (PST)


DONE | Basic RT plots | Caitlyn McColeman}}
* StimRT done. [[CaitlynM | CaitlynM]] 17:24, 23 February 2011 (PST)
* FBRT done. [[CaitlynM | CaitlynM]]


[[images/JoeFast.jpg]]
* SATO has 91 trials with a stimulus RT<50 miliseconds.

Jordan identified these participants as having a trial that started or ended with trialPhase = null: 4020 4035 4073. Are these the subjects that with a wonky stimRT on one of their trials? I think that the presence of a null is a result of the stimRT "catch".
[[CaitlynM | CaitlynM]] 19:03, 22 February 2011 (PST)

Methods section drafted.
[[CaitlynM | CaitlynM]] 12:51, 21 February 2011 (PST)

{todo | SATO/DACON steps as follows: | Joseph Thompson, Aaron Ancell, Jozef Pisko-Dubienski}
* Using Gnarly, get information for the following in six blocks of 50 trials separated across conditions:
** Probability of fixating irrelevant features
** Fixation duration to (ir)relevant features
[[CaitlynM | CaitlynM]] 12:49, 21 February 2011 (PST)



{todo | Check AOIdefns.m | Caitlyn McColeman}
* The AOI definitions are set to the same as (CL)IF AOIs. Just have to check this before we upload fixation level. (Set to SVN)
[[CaitlynM | CaitlynM]] 15:08, 7 February 2011 (PST)
* The location to functional relevance is set too. I want to talk through this with someone before we use it (saved to local server folder). If these are okay we're okay to apply the funcRelevanceAllInOne.m script to fixation level. 
[[CaitlynM | CaitlynM]] 17:10, 7 February 2011 (PST)
* Still want to check with someone else about the AOI definitions just in case something's wonky with the different category structures in SATO (one relevant vs. two relevant dimensions) [[CaitlynM | CaitlynM]] 13:45, 14 February 2011 (PST)


* Check over the gaze level to see if the trial phase corrections make sense. Can talk to Caitlyn to see what the gaze level should look like. [The correction script output has been looked over (thanks all!). The script itself still needs to be verified, I think. [[CaitlynM | CaitlynM]] 09:57, 14 February 2011 (PST)]
**Get A single SATOGazeLvl with the corrected TrialPhases.
:::[We have a proper GazeLvl now - Copied over from the "GazeLvlFinal" working copy so it will work with other scripts. [[CaitlynM | CaitlynM]] 09:57, 14 February 2011 (PST)]
*4080 is a crasher whose data is still up. [Gone. [[CaitlynM | CaitlynM]] 09:57, 14 February 2011 (PST)]
* Provided gaze level's okay, upload the fixation level. [Uploaded [[CaitlynM | CaitlynM]] 09:54, 14 February 2011 (PST)]
* Check fixations using fixation offset tools. [We're in good shape. With a window size of 145, I excluded two subjects from the correction: 4058 and 4087. [[CaitlynM | CaitlynM]] 13:44, 14 February 2011 (PST)]


{todo | Trial phase corrections | Caitlyn McColeman}
* About 25% through participants. We'll have to check this over before we use the new trial phase information.
* The script has run through. I may send this to the SATO team to check over the gaze level to see that it makes sense.
[[CaitlynM | CaitlynM]] 09:12, 10 January 2011 (PST)
* Checked on the results from the script we left running on Friday. There was an error at 4023 so I'm trying it again to see what went wrong. As a result, we don't have subjects 4023-4035. Correction is currently running.
[[CaitlynM | CaitlynM]] 16:27, 13 February 2011 (PST)


*Got an accurate count of the # of StimRT and FixRT errors
**  7 errors where StimRT puts us in the next trial.  2 errors where FixRT puts us in the next trial (one gaze point).  One subject is a lingering Crasher.
*** These are the errors with null trials. ALL AND ONLY THESE TRIALS SHOULD CONTAIN Nulls in TrialPhase.      
        Subject     Trial         Error Type   Note
        4000         239           3           StimulusRT=0
        4008           1           2
        4008           3           2
        4020           1           2
        4023           5           2
        4035           1           2
        4052         171           3           StimulusRT=0
        4072           6           2
        4073           1           2
        4076           1           2
        4078           2           2
        4093          92           1
        4096         127           3           StimulusRT=7.8
        4118         176           1
        4131           3           2
%Gaze Error Types
    %1- Fixation RT + Min(TeTTime) is too big:  trial probably has one gaze
    %point
    %2- StimRT+FixRT+Min(TeTTime) is too big:  It may or may not take you
    %into the next trial.
    %3- Trial has less or more than three trial phases, but is not a type 1
    %or 2.
   
    **re-uploaded 4024's Gazedata.
**4093 is has bad data, especially trial 92, with one gaze point.
**4118 has some bad data, trial 176 has one gaze point

{todo | Update SQL upload scripts, e.g. FuncRel subscripts | Caitlyn McColeman}

The probability of fixating irrelevant features script is drafted up. Just have to get it reviewed. When we have a fixation level up we'll have a script for analysis.
[[CaitlynM | CaitlynM]] 14:01, 7 February 2011 (PST)


It's been brought to my attention that I've been totally behind on this log. Sorry all (and thanks for the reminder). Here's the story of SATO: The Experiment With Many Lessons.


When we coded SATO up, we hadn't properly defined a variable to mark the end of the stimulus presentation phase. What this meant is that when the data was pulled from ePrime, it said that there was only trial phase 1 and 4 which corresponds to fixation and feedback phases, respectively. This will be okay because have a correct fixationRT, fixation onset time, stimulusRT and stimulus onset time (not feedbackRT which is typically calculated using said missing variable). Given that we know the full length of the trial, we can calculate the missing data since a trial consists of only three phases (fixation, stimulus and feedback). I set up an algorithm to do this a little while ago, and Joe has been industriously working on making it work out. (Three cheers for Joe!)


When I pulled the data to look at how things were going after our first day of running, the responses were not logging. I corrected the code so the remainder of our subjects are collecting responses correctly. For all subjects we do have trial accuracy, so this doesn't hold us back from any basic analyses using the whole group. We are left with an empty column for the subjects whose responses are not collected, so we'll have to address that. My idea as of now is to convert the value for the Response column to equal the Correct Response when TrialAccuracy is 1. That way, when the subjects are wrong, we'll have "Null" and when they're right we'll have what they responded.


I think, as a function of this being a sort of rushed coding project with a few frustrating errors, that I'll toss together a little "So You're Done Beta Testing" checklist. Hopefully it will help us avoid errors like this in the future.


[[CaitlynM | CaitlynM]] 23:26, 6 February 2011 (PST)



{todo | Delete the left-over data from the fire alarm pseudo-crash}

Currently uploading data.

Only some minor errors while running. Good work team!

4142 is a duplicate number...
4024 was accidentally entered as 2024...

I've renamed the 2024 files to list subject number as 4024. The subject named 4142 in booth five will now be known as 4342. 

[[CaitlynM | CaitlynM]] 13:00, 6 December 2010 (PST)



Gaze is not great.
Nine of our first 55 subjects have less than 70% gaze collected (16%). Thirteen have less than 75% gaze collected (24%). 

[[images/gazeCollected.png]]

[[CaitlynM | CaitlynM]] 17:31, 14 November 2010 (PST)

Correcting subject number 2024 to 4024.
* Gaze - Done
* Trial - Done
* ExpLvl - Done
[[CaitlynM | CaitlynM]] 15:33, 14 November 2010 (PST)

{todo | Check on the first day's participants: Are things saving/running correctly? | Caitlyn McColeman}
* [[images/SATO Coding]]