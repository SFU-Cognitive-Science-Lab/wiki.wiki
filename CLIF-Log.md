'''Project Page:''' [[CLIF Project]]

'''Running Log:''' [[CLIF Running Log]]

'''Analysis Page:''' [[CLIF Analysis]]

'''CLIF2 Analyses Page:''' [[CLIF2 Analysis]]

'''Results Page:''' [[CLIF Results]]

== Last Week ==


== This Week ==


== Two Weeks ==



== To Done ==

--[[CaitlynM | CaitlynM]] ([[CaitlynM]]) 16:31, 11 December 2012 (PST)
Quick summary of points in the CLIF series of experiments
CLUPF
* Instruction manipulation only; two 100% feedback conditions
* max. 216 trials
* no CP column uploaded as of now; can set CP=9 to align with other experiments
* block feedback?
SSHRC_IF
* 62.5%, 87.5% & 100% feedback conditions
* max. 360 trials
* CP=9? Pretty certain but should double check.
* block feedback?
CLIF
* 62.5%, 75%, 87.5% & 100% feedback conditions
* max. 360 trials
* CP=9?
* block feedback?
CLIF2
* 75% and 87.5% feedback; info re: probability matching at 75% and 87.5% accuracy or not
* max. 360 trials
* no CP column uploaded as of now; can set CP=9 to align with other experiments
* block feedback?


--[[CaitlynM | CaitlynM]] 14:43, 13 April 2012 (PDT) The scripts for the regression are reviewed & verified after today. I'll populate what I've prepped in the regression model and run it by Bill before I actually run the model in R -- I'm nervous about forgetting an assumption or something. 


 | existing scripts out for review}}
 | Run a bunch of stuff, and move on from the old main CLIF finding. Mark's suggestion is to find a way to hold accuracy constant and see what's up with attentional learning in the different probabilistic conditions. We'll have to go back to CLIF1 for this, I think - it has the 100% control condition | Caitlyn McColeman}}

{{todo{provided that the old CLIF effect doesn't replicate, think of other things that these probabilistic data sets are good for. There's a wealth of data here | CaitlynM}}

* data clean up, preliminary analyses, script review, etc.
* prepping literature updates for paper if the results look good
* go through papers from the Psychonomics stuff... There were a few that made me think of CLIF


 | Continue analysis-incl. probability of error after bad feedback | CaitlynM | }}

Coarsely, the accuracy after bad feedback is 65%. The accuracy after good feedback is 67%. However, there is a lot of diversity within and between the four condition crossings. I'll parse this out more.

The gaze level ID stuff is pretty complicated after dropping 8003 for having duplicate data at trial level. I have to drop the primary key constraint for both subject and ID to add another.  This is how I did that: ALTER TABLE CLIF2GazeLvl DROP PRIMARY KEY. The reason this needed to happen is because I cannot drop primary keys with duplicate values, and because really there should only be one primary key for each table. After that runs, I just need to add the new primary key and there shouldn't be any more problems getting into the data properly.

--[[CaitlynM | CaitlynM]] 15:59, 8 February 2012 (PST)

I will use what I'll call an "information point" or IP, which is conceptually almost like CP for analyses. It is the bin marked in the IP7, and IP9 as columns specifying the trial after which the participant is provided with the extra information if they're assigned to the additional information condition.


--[[CaitlynM | CaitlynM]] 15:04, 8 February 2012 (PST)
I had to cut 8003. This subject number was used twice in the same booth and gave me a single subject with around 430 trials which is garbage. I'm dropping the subject from all levels and trying to update the primary key rather than deleting the whole table and reuploading them because that's awful. Here is my little diary of how to do this.

1. copy the table. To do so, I tossed this syntax into SQLPro via privileged login.   CREATE TABLE CLIF2ExpLvl_copy AS (SELECT * FROM CLIF2ExpLvl)

2. delete the primary key column (rowID) from CLIF2ExpLvl through SQLPro

3. Add a new rowID column like using this: ALTER TABLE CLIF2ExpLVL ADD `rowID` SMALLINT UNSIGNED NOT NULL AUTO_INCREMENT PRIMARY KEY. Instead of SMALLINT, other table might need BIGINT because smallINT only counts so many rows before it starts over and offers a duplicate error. I used ALTER TABLE CLIF2GazeLVL ADD ID BIGINT UNSIGNED NOT NULL AUTO_INCREMENT PRIMARY KEY for gaze level.

4. If it all looks good, delete the copy of the data: DROP TABLE CLIF2ExpLvl_copy.


--[[CaitlynM | CaitlynM]] 13:28, 31 January 2012 (PST)
 | Check for incomplete/random responder files | Caitlyn McColeman}}
 | Fixation level corrections | Caitlyn McColeman}}


--[[CaitlynM | CaitlynM]] 10:32, 27 January 2012 (PST)

When making Gnarly calls, be sure to exclude 8003 and 8036. Their trial numbers are all whack. Looks like they were recycled numbers without having deleted the old data, but I don't want to make any assumptions about the other levels so I'll cut them all together. Into trialSelection : (subject<>8036) AND (subject<>8003)



DONE | Reupload the CLIF2 data. I didn't keep track of duplicates properly when I poking about from home | Caitlyn McColeman}}

--[[CaitlynM | CaitlynM]] 10:03, 23 January 2012 (PST)

Have to drop 8001 from all levels. Only had 24 trials.

--[[CaitlynM | CaitlynM]] 20:21, 22 January 2012 (PST)

The server is getting pretty backed up. I saved a version of CLIF and CLIF old from server/shared on Joe's iMac and on this laptop as back up in addition to the version saved on the dedicated back up machine. If something goes terribly awry, time machine is on. This was necessary to get the 8 GB (!!) of gaze data from CLIF2 on the SQL.


--[[CaitlynM | CaitlynM]] 10:51, 10 January 2012 (PST)
At the experiment level there are a few zeros. These are ones where the participant didn't put in any estimate at all.

[[CaitlynM | CaitlynM]] 14:17, 16 October 2011 (PDT)
 | rerun the fixation level. Define FB AOIs to be called for phase 2 and 4 | Caitlyn McColeman}}
* For CLIF (original)
* For CLuPF
* For CLuPF
The AOIDefns outline the FB regions. I'll just need to specify which region is feedback/response via subject number.


 | edit feedback location relevance for the "you said" vs "professor said" differentiation | Caitlyn McColeman}}
* This is done. Just need to run it by someone else and actually upload it [[CaitlynM | CaitlynM]] 16:58, 11 February 2011 (PST)
* I can't remember if this was done; or done properly. It's going to be captured by the feedback update todo above.


--[[CaitlynM | CaitlynM]] 02:59, 7 June 2011 (PDT)

Follow-up data has been pulled.
With random responders, crashers, and wrong-number-of-trials people dropped, we're left with:

* Total number of subjects = 44
** Probabilistic (n = 24): 
** Perfect (n = 20) 

Participants of note:
* 4042 4044 4045 and 4036 were crashers, or failed to finish
* 4000 4043 4060 were cut because they did not complete the experiment
* Random responders: 4002 4004 4020 4024 4037 4050 4051 4057 4064
* 4038 was used twice, for two participants that finished the experiment
** The earlier participant is now 4138. This one doesn't have gaze data because it was overwritten
** Trial level information had to be manually separated. The two files were merged into one, but it was an easy fix.

done | Revisit the abstract submitted to CogSci and get CLIF in for NOWCAM | Caitlyn McColeman}}

People are running a bit too long. I think we'll have to  cut a block out, so that we'll have 9 blocks of 24.
* Made it 9 blocks. This should be short enough: 216 trials doesn't sound like too few, but cutting a block out should give us enough time.
* For table clarity's sake, I updated the code that we'll have a FeedbackResponse column. It's redundant because we already know the correct response, but it will help our tables to match up for analysis at a later stage. I ran a block as subject "0" myself: Every column is saving correctly.
* Have to move to booth 3 for tomorrow's 1:20pm subject. 

[[CaitlynM | CaitlynM]] 12:50, 28 March 2011 (PDT)


Coding updates once still to do are to-done:
* Gut the present feedback presentation; recode for button-letter mapping updates
* Add buttons to the stimulus presentation.

It's definitely not pretty yet: the buttons are overlapping it's not centering properly. This still needs work, but it looks to be logging correctly, and it is highlighting the responses properly. I have the participant and professor response both showing up as blue highlighted squares.

Also, please note that these new additions are saved as CLuPF.2 right now. Once I'm happy with it I'll overwrite CLuPF (or preferably come up with a less horrendous name and save it as that) 

[[CaitlynM | CaitlynM]] 19:25, 25 March 2011 (PDT)



* Instructions are updated
* Training screens are updated, parsed down, simplified
* Necessary variables for the buttons have been set up
* Story has been modified (charm-ified?)
[[CaitlynM | CaitlynM]] 17:39, 25 March 2011 (PDT)


* We're changing everything for the follow up. Sorta.
** Going to make changes in the instructions to make it more "charming"
** Going to simplify the mapping between response and category labels by using button-type reminders in the four corners. Professor feedback will be presented by changing the button's colours (?)
** The feedback screen will still say "you:" and "professor:" with the respective responses in the corners. However, to cover our bases, we're going to have the button-mapping represented for both "you" and "professor" response during feedback. This will be done by having four buttons shown in the top left and top right corners, with the responses highlighted and the first letter of the category label within the buttons.
[[CaitlynM | CaitlynM]] 14:11, 25 March 2011 (PDT)


DONE (Pending approval and a couple more beta testers) | Code the follow up study: A comparison of two different instruction sets for 100% feedback | Caitlyn McColeman}}
* Coding is well on its way. Have to update the files called into the experiment. [[CaitlynM | CaitlynM]] 10:36, 16 March 2011 (PDT)
* A few people have alpha tested. Going to implements some changes for Beta testing starting this afternoon. [[CaitlynM | CaitlynM]] 09:04, 21 March 2011 (PDT)

* Idea that needs to go somewhere: Let's revisit the idea of multiple sources of feedback? Expert A on the left/expert B on the right? Marcus and I touched base today and brought this up again. [[CaitlynM | CaitlynM]] 12:50, 16 March 2011 (PDT)



* There are three instances of contrasting perfect/vs potentially imperfect feedback. 
* Have to update the folder structure, image storage.



* Started coding up the follow up. I called it CLuPF ('category learning under perfect feedback') mostly because I found it funny. We can pick another name later. Here are a few decisions we need to make:
** We probably want the instructions to be as close as possible to CLIF, but I think it's worth adding a couple sentences that reinforce the possible feedback quality (professor COULD be wrong vs. professor's perfect) where we didn't talk about feedback in CLIF
** For the sake of continuity, is it okay to use the old stimuli? 
** How many trials?
[[CaitlynM | CaitlynM]] 16:24, 10 March 2011 (PST)

* Average run time in CLIF: 37 mins, SD = 11 mins (360 trials). [[CaitlynM | CaitlynM]] 16:24, 10 March 2011 (PST)


DONE | meet to decide on a most appropriate (set of) follow-ups | Aaron Ancell, MarkBlair, Caitlyn McColeman}}
DONE | Meeting Friday 11:30 | people}}

Mark, Aaron and I touched base to talk about what next steps we can think of for CLIF. Here's where we are:
* Set up a short experiment in which we compare two conditions of 100% feedback: One experiment's instructions suggest that the feedback is probabilistic while the other does not.
** Is there a general conservative strategy adopted when we suggest that feedback might suck?
** If so, this could be an experiment one followed by CLIF
* An idea for later experiments: 
**Compare the effect of general CLIF (minus 62.5 condition?) with and without a deterministic element. This deterministic element can take the form of block accuracy, or perhaps certain feedback every 5 (?) trials.
**Conduct an experiment in which people are given a "you're doing the best you can" or accuracy percentage message based on either a FB-response accuracy measure or a cue-response accuracy measure. This may tap into deeper category structure knowledge versus response recognition.
[[CaitlynM | CaitlynM]] 12:21, 4 March 2011 (PST)

'''Followup Ideas:'''
*two 100% condition experiments, one where people are told feedback might be imperfect. Q: is people's performance influenced by merely telling people that feedback might be probabilistic?
*changing the feedback accuracy over the course of the experiment. Q: do people catch on to improved FB accuracy?
*switch relevance midway through experiment. Q: do people in lower feedback conditions catch on to switch faster because they attend to more irrel information
*looking at cues versus labels
*running it again with and without block accuracy. Q: does adding determinate indicator of performance eliminate effect on attentional learning?
*adding determinate feedback on certain trials: Q: same as above
*manipulate access cost. Q: does this lead to people in lower FB conditions optimize more
*look at fixation order. Q: is the irrelevant fixated at a regular place in the order?
*tell people "you're doing as well as you can". Q: do people optimize?
*--[[AaronAncell | AaronAncell]] 14:10, 9 February 2011 (PST)
* gradually change FB quality
* probabilistic cues vs. probabilistic feedback
* have people choose when they receive deterministic feedback - it could cost them something from a 'bank'
[[CaitlynM | CaitlynM]] 14:13, 11 February 2011 (PST)


{todo | Review and suggest changes to ideas for the introduction by Wednesday night | Aaron Ancell}
[[CaitlynM | CaitlynM]] 13:20, 11 January 2011 (PST)

{todo |  Using Vellmeyer & Rheinberg (2005) as a starting point, take a look at some feedback literature  | Jozef Pisko-Dubienski, Caitlyn McColeman}
[[CaitlynM | CaitlynM]] 16:58, 11 February 2011 (PST)

I'm currently using this to calculate degrees of visual angle. Neat-o.
http://tinyurl.com/473hxwh
[[CaitlynM | CaitlynM]] 19:01, 23 January 2011 (PST)

Mark and I met today to talk about analysis items. The results section will see quite a few updates in the next two-four days. Main ideas: To block more trials together to give a clearer picture (move from 15 blocks of 24 trials to 3 blocks of 120 trials) for accuracy and an attentional learning measure. That attentional learning measure may end up being optimization. 

With respect to writing the paper, we should focus on the fact that we're looking at attentional allocation in probabilistic learning environment. Whether or not we can say imperfect feedback is different from multiple cue probability learning will depend on finding a difference in the stimulus and feedback phases - we're going to look to see if this difference is in reaction times.

Part of the introduction may end up following an analogy to Ross & Markman's ''Psychological Bulletin'' (?) report that suggests cues and features are not actually the same thing despite how it may seem so. Following this, we may be able to say that multiple cue probability learning and learning with imperfect feedback are not exactly the same thing even though it seems so (to some people). I, quite obviously, still have to read this paper.

[[CaitlynM | CaitlynM]] 18:30, 12 January 2011 (PST)


I've started chipping away on an introduction for our goal of submitting for CogSci. I have it in the template format to give us a sense of how much room we have.
[[CaitlynM | CaitlynM]] 13:17, 10 January 2011 (PST)

{todo | Share the present methods draft | Caitlyn McColeman}
https://docs.google.com/document/d/1-zex194vjAMuy9IoLCpvB5Aw5IQFfr02Xl6JCOPkHXU/edit?hl=en&authkey=CMjD2t0P
[[CaitlynM | CaitlynM]] 16:37, 3 December 2010 (PST)

* Here are the general requirements for CogSci 2011: http://cognitivesciencesociety.org/conference2011/submissions.html
[[CaitlynM | CaitlynM]] 11:23, 3 December 2010 (PST)


'''Meeting: Nov 30 2010''' Aaron "Allstar Grad School Applicant" Ancell, Mark "Got the Letter" Blair and Caitlyn met to discuss the following

''Some ideas''
* Start ruminating on ideas for the next project. We're still liking the idea of manipulating on imperfect feedback at the "periphery" of the category boundary while using a quasi-continuous feature value.

''Action Items''

* We're going to cut the seventeen people who are identified in the random responder script
{{todo | Check the random responder graphs against the identified random responders | Aaron Ancell}}
{todo | Reupload tables without the random responders (pending completion of the above todo | CaitlynM)}
* Experiment and trial levels done. Gaze level currently uploading. We'll have to rerun the fixation offset scripts so please hold off on using the fixation level table. Reminder: Clear mysqlcheck('CLIF calls'). Any call made to CLIF will be to an old table. [[CaitlynM | CaitlynM]] 12:20, 6 December 2010 (PST)
** After the table's set up, we can run some basic ANOVAs to compile a list of some general findings. This will mark the beginning of a results draft.
* Look up the Cog Sci requirements, act accordingly

** Pending the CogSci requirements
{{todo | Start poking around the introduction using probabilistic cuing literature | Caitlyn McColeman}}
* Run ALCOVE and RASHNL with the imperfect feedback
** Does the model get to the "same place" but more slowly (sort of like we see in the asymptotic learning with human data), or does it never really get up to the same performance as when run with perfect feedback?





'''Meeting: Nov 23 2010'''
Aaron "The Ancellator" Ancell, Mark "Crush Dog" Blair and Caitlyn sat down to talk shop.

''Some points''

* Keep in mind qualitative differences. The absolute difference between our categories 12.5%, but if people are being super different between condition pairs then we may have some interesting things to say. For example, what would a model fail to capture? Would a model of attentional learning provide any further insight?
* The main question for CLIF: "How much does error influence learning" and we can follow this up in a subsequent study with "what sorts of errors influence learning" (for example by having stimuli exemplars near the boundary and checking how error affects that)
* Could it be that people in poorer learning environments "settle" on a learning rule that will consistently get them 50% or so? E.g. single dimension.
* A CP separates learners from non learners. How do we separate non learners from give-uppers?

''Action items''
* Use probability of fixation (to irrelevant features) rather than optimization when looking at attentional learning
** Look at fixation probability over block (like the optimization and accuracy curves that are up now)
* Add a CP=9. '''Donezo''' [[CaitlynM | CaitlynM]] 11:56, 25 November 2010 (PST)
* Hists, hists, hists...
** Accuracies over the last four blocks (last couple blocks and last block too). '''Done''' [[CaitlynM | CaitlynM]] 13:58, 25 November 2010 (PST) 
*** Done for all subjects - not broken up into conditions yet. [[CaitlynM | CaitlynM]] 12:49, 25 November 2010 (PST)
*** Okee dokee - broken down into the separate conditions. We can take the hists off of the analysis page if they start to get in the way. [[CaitlynM | CaitlynM]] 13:58, 25 November 2010 (PST)
** Accuracy distributions for each condition '''Done''' [[CaitlynM | CaitlynM]] 17:22, 29 November 2010 (PST)
** RTs for the first couple blocks (and by condition)
* Chip away at methods draft. '''Draft One''': A rough first draft is sketched out. [[CaitlynM | CaitlynM]] 17:22, 29 November 2010 (PST)
* Look at machine learning literature to develop a context for feedback manipulations.


[[CaitlynM | CaitlynM]] 16:49, 24 November 2010 (PST)


{todo |  As per suggestions from our meeting, I'll use a window size of 125 to see what the situation is with that  | Caitlyn McColeman}


* Updating the functional relevances (with corrected fixations)
[[CaitlynM | CaitlynM]] 14:27, 8 November 2010 (PST)


{todo |  Begin Analysis  | Caitlyn McColeman}


{todo |  Drop crazy 2253 gaze situation, and reupload fixation level based on Kim's fixation offset algorithm | Caitlyn McColeman}
* Reset 2253 with proper .gazedata file. 
* Dropped gaze level, will reupload with proper numbers. [[CaitlynM | CaitlynM]] 13:10, 7 November 2010 (PST)
* Applied fixation offset script. It's running now.
[[CaitlynM | CaitlynM]] 12:25, 8 November 2010 (PST)


Went through scatters for window sizes 45 and 99 for fixation offset. Generally speaking, we'll gain a lot of gaze points by correcting for drift. That being said, we have a few people that would more hindered than helped by implementing the fixation offset:
*2029 -- Okay at window size = 145.
*2037
*2040 -- Okay at window size = 145.
*2095
*2104 -- Okay at window size = 145.
*2128
*2134 -- Okay at window size = 145.
*2146 -- Okay at window size = 145.

SQL Exclusion Vector for fixationOffset script: [2037 2095 2128]

[[CaitlynM | CaitlynM]] 12:01, 3 November 2010 (PDT)

Fixation scatters are complete... Going to sort out which subjects should be excluded from the fixation offset algorithm.
[[CaitlynM | CaitlynM]] 15:05, 1 November 2010 (PDT)

Subjects' gaze quality falling below criterion (0.7) (where the numbers on the right are the condition marker and the proportion of gaze collected):

2004	6	0.4149

2013	7	0.6811

2025	7	0.5289

2026	8	0.1727

2029	7	0.6194

2030	8	0.6701

2031	1	0.5957

2057	7	0.5895

2060	6	0.3513

2068	6	0.5251

2071	1	0.5699

2080	6	0.5593

2081	7	0.4252

2087	1	0.6814

2090	8	0.5986

2092	6	0.5493

2098	8	0.4401

2106	8	0.4570

2137	7	0.5808

2152	6	0.5270

2154	8	0.6075

2156	6	0.5905


	

* 22/156 subjects are below criterion (14%)
**Of that, three are in the 100% condition (of 37 total - 8%)
**six are in the 87.5% condition (of 40 total - 15%)
**six are in the 75% condition (of 41 total - 15%)
**seven are in the 62.5% condition (of 38 total - 18%)

* 2253 Gaze level information contains trialLvl data. Super weird. Going to have to revisit the rowIDs.

[[CaitlynM | CaitlynM]] 17:11, 31 October 2010 (PDT)

Note for the next time:

To use the FixToAOI script, set x y and duration as variables selected via mysql to the corresponding columns in the SQL table. In MATLAB, use fixtoaoi([x y duration], 'CLIF') to make the call. Even better? Use the functional relevance all-in-one script.

[[CaitlynM | CaitlynM]] 16:18, 31 October 2010 (PDT)


Subject numbers FINALLY match up across all three levels
[[CaitlynM | CaitlynM]] 14:08, 29 October 2010 (PDT)

{todo |  Sort out subject number repetitions - October 13 | Caitlyn McColeman}
[[CaitlynM | CaitlynM]] 14:25, 19 October 2010 (PDT)

Just doing some damage control prior to uploading the data. Here are a couple of points for our reference later on:
* 2042-9 and 2055-9 are to be renamed 2442 and 2455 respectively. 
* For crashes and subjects who did not complete the task, our diligent runners reused their subject numbers for new people later on. We can see these on the [[CLIF Running Log]]
* 2075 is the subject that Calen ran. I believe that the 2075 marked by Joe T and Gord-o P was actually 2078. The TET time and the day saved suggests that this is the case: 2075 is earlier than 2078.
* There are two subjects 2058: one in booth 7 and on in booth 5
::* 2058-7 stays 2058
::* 2058-5 becomes 2458
* The subject entered as 6085 is actually logged at 2085, based on the dates that the subject was run, and the fact that we don't have an entry for 2085. I'm going to change the so it reads 2085. Same story for 2053: We have a 5053 run on September 27, but not a 2053. Also going to change this.
** Efffffff.... So this gives us three cases where we have 2053s. What's going to happen:
::* 2053-7 becomes 2253-7
::* 2053-9 becomes 2353-9
::* 5053-9 becomes 2453-9
* 1081 named 2481.
* 1029 named 2429.

[[CaitlynM | CaitlynM]] 13:56, 13 October 2010 (PDT)

{todo |  Go through our previous literature searches and look specifically for papers about probabilistic learning.}
* I've looked at some of our feedback literature in preparation for writing up an NSERC NOI... I'm taking this down mostly because there is no proper time course for this to-do, in all honesty

[[CaitlynM | CaitlynM]] 12:59, 29 September 2010 (PDT)


The code is moved over to booths 3 & 5 with the necessary subfolders and images. The shortcut hasn't been posted on the desktops in these booths because I don't want to create unnecessary confusion. I'll add a shortcut when running FLUF is complete.

[[CaitlynM | CaitlynM]] 12:54, 29 September 2010 (PDT)

'''Early Run Check'''

* Uploading fixation table to SQL
[[CaitlynM | CaitlynM]] 14:27, 24 September 2010 (PDT)

For participants 2001-2016.

''Experiment Level''

* Button assignments okay
* Feedback location okay
* Condition assignment okay
* Feature location okay
* Location relevance okay
* Recording estimate of FB accuracy okay (even when someone enters a '%')
[[CaitlynM | CaitlynM]] 09:33, 22 September 2010 (PDT)

''Trial Level''

* Feature values look to be coding properly (0,1)
* Correct responses are randomized within block
* Participant response, accuracy are recording
* Feedback response looks good
[[CaitlynM | CaitlynM]] 09:33, 22 September 2010 (PDT)

''Gaze Level''

The gaze is collecting well-ish so far:

[[images/EarlyGazeCheckOne.png]]

[[images/EarlyGazeCheckTwo.png]]

[[images/EarlyGazeCheckFour.png]]


===Coding CLIF===

{todo |  Complete coding, alpha test, corrections}


{todo |  Make sure that the changes made during alpha testing are okay in time for beta testing  | Caitlyn McColeman}
* Alpha testing begins September 9th/10th.
[[CaitlynM | CaitlynM]] 11:36, 17 September 2010 (PDT)

Some changes:
* Made the "oops! Wrong button" screen less annoying by having feedback about which button the user presses, and reminding them which button they were asked to press originally. Also, the word "oops" is longer involved which is a pretty lovely improvement. [[CaitlynM | CaitlynM]] 16:23, 16 September 2010 (PDT)
* Button teaching: added feedback after the third (corrected the error).
: * Button teaching: added feedback to say "you pressed" after practice goes
* typo in the "remember that ... " screen. Extra space, no period in  second line: corrected
* Fix up and clarify the feedback estimate screen
: * This screen now tells people that 'just guessing' is 25% and specifies the relationship between an actual percentage accuracy and their assessment of the professor. 

[[CaitlynM | CaitlynM]] 16:23, 16 September 2010 (PDT)

{{todo |  Streamline code  | Caitlyn McColeman}}
* There are a lot of clunky things going on, as well as a number of 'commented out' bits of code that needn't be there. I'll try to get them out of the way for when the rest of the CLIF team wants to look though things.

{{todo |  Update code after suggestions from the alpha testing | Caitlyn McColeman}}
: * Make it clearer that the professor ''can'' be perfect

* Etc.
: * Remove the redundant calibration screen at the end of the experiment.
: * Is there a way to save the data from the training sessions?


* Alpha testing is complete. Going to make a couple minor edits, but we're good to go!
[[CaitlynM | CaitlynM]] 14:04, 14 September 2010 (PDT)

'''Alpha testing corrections'''
* Added a "free practice" screen
* Update the 'save-to' paths folders

{todo |  Put CLIF 1.1 and a running shortcut on the computers where we'll be alpha testing  | Caitlyn McColeman}
* By the end of the day.
[[CaitlynM | CaitlynM]] 13:28, 9 September 2010 (PDT)

* Eagle Eye Ancell identified a problem with randomization. We ingeniously solved this by un-commenting the code that did exactly what we needed to. It is set up for alpha testing in booths 5 and 7. [[CaitlynM | CaitlynM]] 14:31, 9 September 2010 (PDT)

* Please run with CLIF 1.1 (currently in booth seven). This is the most up-to-date version
[[CaitlynM | CaitlynM]] 10:19, 9 September 2010 (PDT)


{todo |  rework backstory and thereby instruction screens}

* Kept things pretty constant to what we had before, but made some changes throughout the instructions to make the story about a professor rather than a boss.
* Tried to go through and make everything gender neutral. It probably doesn't matter.

[[CaitlynM | CaitlynM]] 11:06, 31 August 2010 (PDT)


{todo |  add a nice happy go-lucky debrief}

* Added a couple of screens at the end which basically say, 'other people found this hard too' and 'everything is confidential'. 
* Not as happy go lucky as it could be, but it's rainy today.

[[CaitlynM | CaitlynM]] 11:06, 31 August 2010 (PDT)


{todo |  trial feedback so that we can have sensible and useful AOIs}
The trial feedback is now moved so that it is in the top left or top right corner. We may want to consider the bottom left/right corner because I think tracking becomes a bit poorer in the top quarter of the screen, oui?
* I just made the response and the feedback a bit larger (28 pt. font). This helps make it a  bit more readable when it's offset to the corner. [[CaitlynM | CaitlynM]] 15:53, 7 September 2010 (PDT)
* Whether feedback is on the left/right is based on whether subject number is even or odd. I believe that this is the only variable dependent on subject number so we shouldn't have any confounds. [[CaitlynM | CaitlynM]] 16:48, 7 September 2010 (PDT)

[[CaitlynM | CaitlynM]] 10:39, 31 August 2010 (PDT)


I just made a small change to Bill's textline script. It allows us to specify both the x and y coordinates of the text presentation. If you need it, it's saved in the user script as "horizontalTextLine". I want to clear it by Mr. Chen before I go ahead and destroy his script... Eventually, there will be a specification for x-coordinate in the actual textline script itself.

This means that we can play around with how the feedback is presented in Trial Phase Four. It looks like we could really maximize our space by having the feedback toward the corners like Aaron and I talked about earlier. We'll get it looking pretty and see what ideas people have.

I believe that it's going to be important to counter balance which side the feedback is presented.

[[CaitlynM | CaitlynM]] 17:51, 27 August 2010 (PDT)


{todo |  make sure that the structures necessary for saving data are in place and that old variables names are updated.}
* Looks good now. We'll have to run through and make sure things are saving as they're expected to.

[[CaitlynM | CaitlynM]] 11:12, 27 August 2010 (PDT)


{todo |  finish up the training screens with respect to inline/slide names and how the response is coded}

In the interest of having a code that is usable for future pursuits I changed instruction screen to be contingent on the buttons during the training process rather than the categories. I believe that this will make our lives easier later on. Also, training screens will follow this notation:

* Instructions (e.g. "Press button X")
:* Inlines. Titles are xInstructiony; where x = the number of times that button has presented during training and y is the button.
* Feedback Screen (e.g. "You screwed up and hit the wrong button")
:* Inlines. Titles are xFeedbacky
* Flags (e.g. if you messed up we take you back a step in the experiment to redo that training trial)
:* Labels. Titles are xToy

I have implemented this in the CLIF code. Currently there are four instances of each category during training. We'll alpha test and ask around to see if that's enough. 

[[CaitlynM | CaitlynM]] 15:35, 26 August 2010 (PDT)



For future reference (because this provided way too many frustrations for as simple as it is):

*When combining strings and variables using textline, follow a format such that the strings and variables are concatenated prior to using the textline parameters.

e.g. two strings are "Today I feel" and "which means". Two string variables are "x" and "y". In an inline, put the following:

:Textline "Today I feel" & x & "which means" & y, <<textline parameters as specified in user code>>

I was trying to put the parameters only after strings, which was silly in hindsight and caused a lot of troubles.

[[CaitlynM | CaitlynM]] 12:35, 26 August 2010 (PDT)


--[[AaronAncell | AaronAncell]] 10:47, 25 August 2010 (PDT) 
*Moved the script that sets FB condition into initialize whereas previously it was a separate inline under EXPLvlProc. 
** '''NOTE:''' This creates a potential problem in the FBacc will no longer be randomized across blocks, so it will either have to be moved back, or else a line of code at block level will be required to rerandomize the accuracy string each block. 
*** I am going to comment out what was moved up, because I like the idea. However - I am getting odd mismatches that shouldn't be happening. When calling the buttonXCategory value, I cannot get it to consistently match up with the actual category name. My thought is that it is going crazy with our current randomization strategy. I will bring the randomization to where we had it during the IF project, and if it's not responsible for all the oddness then we can toss it back up. [[CaitlynM | CaitlynM]] 09:50, 26 August 2010 (PDT)
*** May not be a problem since the EPrime randomly selects the trials anyway.
*** However, have to make sure that the trials are randomized such that incorrect feedback doesn't always correspond to the same categories. 
*Added the 75% FB condition.
*Changed the file path for user scripts from C:/SSHRC to C:/CLIF



Hokay, so.
This is going to get kind of messy. There is a cyclical relationship between renaming the category buttons (e.g. "Q" -> "S" for Sodium), changing the button assignments to random and the training screens. I'd suggest that we try to work on this in a systematic way. First: Change the names, next: update the button assignments, finally: fix up the 'experience' screens (feedback, training, examples, and other things that the participant actually sees). 

[[CaitlynM | CaitlynM]] 15:16, 25 August 2010 (PDT)


{todo |  Remove block accuracy}

* The block is removed. It's easy to add it back in if we decide that it's necessary. 

[[CaitlynM | CaitlynM]] 11:36, 26 August 2010 (PDT)


{todo |  replace QRST with SLPC} - S = sodium; L = lithium; P = potassium; c = calcium.

* This is done in the structural bits (lists, setting attributes, etc.). Still need to go through the response collections in the practice/training block.

[[CaitlynM | CaitlynM]] 11:36, 26 August 2010 (PDT)


{todo |  worry about controller counterbalancing syncing up with condition now that we have 4 rather than 3 conditions}
* As per suggestions from Kim, we may just opt to randomize the controller buttons. The counterbalancing idea stems from experiments were categories were names like A1/A2 and the order of the buttons mattered in a different way. For our categories (Hydrogen, Nitrogen, Sodium, Potassium) there aren't any practical effects of order (aside from chemists who may go all test tubular on us) [[CaitlynM | CaitlynM]] 13:15, 25 August 2010 (PDT)
* Reminder for later: Changing the button assignments means that we need to consider how people receive training on the button presses. [[CaitlynM | CaitlynM]] 13:23, 25 August 2010 (PDT)

[[CaitlynM | CaitlynM]] 11:53, 26 August 2010 (PDT)


{todo |  make sure people look at the fixation cross}

* Use the idea of a low frequency fixation flash. Currently six slides alternate yellow and purple fixation crosses. The purple fixation crosses are presented for 500ms and allow an input of 'two' to jump past the other fixation crosses. We'll have to run through it to see if these are the right colours, the right duration and the right number of slides to make sure people fixate the cross.

[[CaitlynM | CaitlynM]] 11:51, 26 August 2010 (PDT)

===Organizing CLIF===
[[CaitlynM | CaitlynM]] 11:11, 25 August 2010 (PDT)
* Set up an SVN folder, necessary wiki logs


[[CaitlynM | CaitlynM]] 15:07, 9 September 2010 (PDT)
* Updated the [[ParticipantRunningProcedures]] log for the folks who will be helping us run CLIF.
* Made a few (25) copies of the debrief form to get us started
* Set up booths 5 & 7 for alpha testing

[[CaitlynM | CaitlynM]] 11:16, 10 September 2010 (PDT)
{todo |  Sign up for RPS credits}
* Our idea as of now is to sign up for 200-250 participants. Hopefully we'd get about 200 usable participants here.
* Kim is on top of the whole lab's RPS credit sign up.

[[CaitlynM | CaitlynM]] 11:17, 10 September 2010 (PDT)
{todo |  Get a running procedure page set up}
* Include a reminder to ask participants if they had run for us already this semester. It may seem silly early on, but it's an important habit to get into for later in the semester.
* Just adopted the IFProject running procedure. Made some small changes.