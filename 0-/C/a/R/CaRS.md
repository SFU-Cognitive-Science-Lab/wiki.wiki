=Categories, Rules and Similarity=

[[CaRSRunningLog]] ||
[[earlyAnalysis]] ||
[[CaRS Lit List]]

A riveting tale of how types of prior knowledge, and stimulus similarity affect training and transfer performance in a category learning task.

==This Week==



==Next Week==



==Two Weeks==

* Point form intro, exp 1 methods 
* Use data to determine interesting manipulations in a second study

=Log=

--[[User:CaitlynM|CaitlynM]] ([[User talk:CaitlynM|talk]]) 10:10, 8 April 2013 (PDT)
I LEARNED A MAGIC TRICK.

One of my least favourite parts of uploading data is sorting through the experiment level to get things in order and ID duplicates. The internet has a secret trick to help with this.

1. using Terminal, change directories to where the data is stored (cd ~/documents/data/CaTSFull)
2. Let's say file1.txt, file2.txt, etc. are what you pull out of the booth. Enter this line into terminal to merge the information in the text file called file.4 like so: sort file1.txt file2.txt file3.txt > file4.txt.
3. Cut a header line from the bottom of the document, and paste it above, and then scan for duplicates/missing numbers/test data that shouldn't be there.


-[[User:CaitlynM|CaitlynM]] ([[User talk:CaitlynM|talk]]) 13:22, 12 February 2013 (PST)

* getting ready to look at fixation orders in CaRS4. Adding a column to the triallvl to mark if any of the fixations were to a feature, which will help to simplify subsequent scripts. To do this, I'm just going to make this SQL call: [sub trialID fixOnFeat]  = mysqlcheck('select subject, trialID, avg(funcRelevance) from cars4fixlvl where trialphase = 22 GROUP BY Subject, TrialID'). Note that the trialphase is 22; which means phase two after initial training, before transfer. 

Create a logical vector where fixOnFeat (i.e. the avg. functional relevance) is >0 to mark cases where there was a fixation to one of the six features.

The resulting logical vector is uploaded to CaRS4TrialLvl (NOT training/transferlvl).


--[[User:CaitlynM|CaitlynM]] ([[User talk:CaitlynM|talk]]) 12:49, 12 February 2013 (PST)
* Just added a column at explvl to exclude people who have <70% of their trials with valid gaze trials (where a valid gaze trials is >75% gaze collected). 


-- [[User:CaitlynM|CaitlynM]] ([[User talk:CaitlynM|talk]]) 16:50, 8 February 2013 (PST)
* just added a column nTrials in CaTS1ExpLvl to indicate how many trials the participant actually completed. Acts as a support to the binary completedExp column (where 1 means that participants completed all 320 trials).

[[User:CaitlynM|CaitlynM]] ([[User talk:CaitlynM|talk]]) 13:37, 29 January 2013 (PST)

Just went into the eprime script to double check this. In the CaTS condition where there is a single salient distractor, the salient distractor is always coded with funcRel = 4. This will slip my mind, hence the note. 

14:10, 17 January 2013 (PST)

* A couple points that should be jotted down for when ya'll decide to write my biography: There was a coding error in the trialAccuracy, which is no biggie since we have participant response and the correct answer and can get the accuracy another way. I deleted the wrong trialAccuracy column and replaced with a logical marker of when response matches correct response. I saved the logical marker in the form of a double, and this will let us use the existing Gnarly functions to take a look at stuff. 

In addition, the CP reflects 16 in a row now. It was previously 9, but now it's all better. Mark wisely pointed out that 9 was kinda stupid for a learning criterion, since we had no way to know that they had learned all of the stims. On average, 16 reflects the two possible values of the 4 different features. 

* There was an error in how the feature relevance saved for 5527. I'll just update that in the database, so that rather than have funcRel = [4 3 0 2] it just reads funcRel = [4 3 1 2]. 

--[[User:CaitlynM|CaitlynM]] ([[User talk:CaitlynM|talk]]) 13:45, 4 December 2012 (PST)
Conditions:
conditionmarker1 means that there is a single salient distractor
conditionmarker2 means that there are no salient distractors
conditionmarker3 means that there are wo salient distractors

--[[User:CaitlynM|CaitlynM]] 00:55, 13 June 2012 (PDT)

Salience test; exp 1

MATLAB scripts: salienceTests.m & firstFixSalience_CaRS1.m

R scripts: fixationFirstSalTest.R & salienceTestDuration.R



--[[User:CaitlynM|CaitlynM]] 13:00, 12 June 2012 (PDT)
* The fixation level table is all set now. The fixation level problem where the boundaries weren't being selected is corrected; the offset tools have been run again with a window size of 11; and the functional relevance and location are assigned to the corrected fixation locations.


* fixationOrderSalienceTest & salienceTests for CaRS1. 


--[[User:CaitlynM|CaitlynM]] 12:41, 1 May 2012 (PDT)

Looks like I didn't make any note of this earlier, and I should probably jot it down to avoid confusion later. For the CaRS series, there are three experimental phases (1=training, 2=trial and 3=transfer) and there are three trial phases (1=fixation, 2=stimulus presentation, 4=feedback). To put this all in the same gaze/fixation level table, I used a dummy code where trialphase = 12 means that it's a training trial and the stimulus is on screen and trialphase = 24 means that the data is from the trial phase during feedback. 

--[[User:CaitlynM|CaitlynM]] 11:13, 1 May 2012 (PDT)

The post CP data is a good choice. I was a bit worried that there was a CP confound in that one group might have learned later than another. This is not the case. Tested using CPcheck.m.

--[[User:CaitlynM|CaitlynM]] 13:30, 25 April 2012 (PDT)

'Kay so: 
This data looks like a lot of noise when I was looking at the change of RTs over time. However, when I limit the data to post CP trials, it looks like there might be an interaction effect between salience (high or low) and spatial separation (max vs minimally separated). I'm going to look into this more systematically, and with cautious optimism.

My thoughts, if this works out: it looks like the effect of spatial separation and of salient, novel features influence the reaction time. These are both elements of the expeirmental design that weren't controlled by Hahn and colleagues. This is the easy story.

I think the interesting story hinges on whether there is a main effect of salience, or only an interaction effect (if any). 

--[[User:CaitlynM|CaitlynM]] 15:47, 20 April 2012 (PDT)

The features fixated script will work when the "late"  location 1-6 feature is on the screen. The training features aren't recorded for CaRS3, given that all of the interesting questions are at trial/transfer level.

--[[User:CaitlynM|CaitlynM]] 13:30, 20 April 2012 (PDT)

Fixation offsets are FINALLY done. I don't see any subjects that need to be excluded. Goign to upload these corrected fixations with a window size of 11.


--[[User:CaitlynM|CaitlynM]] 10:16, 13 April 2012 (PDT)

Three duplicate participant IDs in CaRS3: 4030, 4033 and 4042. The 4030 from booth 7 is renamed to 4530, the 4033 from booth 3 is renamed to 4533 and the 4042 from booth 5 is 4542.

--[[User:CaitlynM|CaitlynM]] 15:38, 3 April 2012 (PDT) 

* Got word from Tom. Wants to meet next week after Easter.
* Should add a condition where there is only a single salient irrelevant feature
* Mark suggested that the colour change on the feedback buttons might be too subtle. My concern with changing feedback to make it easier to see is that people may not make a fixation to the feedback button if it's really easy to attend to the button covertly. I'm going to see how it looks when I pull data later. I'll take a peek at feedback RTs.


--[[User:CaitlynM|CaitlynM]] 13:17, 26 March 2012 (PDT)

Check the instructions to ensure that the outline of relevance matches what is happening in experiment. The salient features are added to the pasteImage scripts, and the condition assignment is set. Once the instructions are set up I'm ready for alpha testers.

--[[User:CaitlynM|CaitlynM]] 13:13, 26 March 2012 (PDT)

Coding the salience test - CaRS3. This tests the salience of the brighter features. Just have to run a few people through this to make sure that those brighter  features are actually drawing people's gaze. Running into a bit of a surprise problem here with ePrime: there is a critical limit of 8000 lines which seems to be related to the amount of the code that's within strings. This is causing an error: "script is too long to compile".

It works when I shorten the script a bit; will have to be careful about how I'm adding code from here on in. The code really could afford to be streamlined a bit anyways.

--[[User:CaitlynM|CaitlynM]] 11:30, 23 February 2012 (PST)
I ran the power analysis for this stuff. Looks like I need about 40/group to find a large effect in a 1-way ANOVA, which is okay by me (and by my credit allocation). For future reference, the power analysis was run in R using the pwr package and this line:

* pwr.anova.test(k=2, n= , f=0.4, sig.level=0.05, power=0.95)



--[[User:CaitlynM|CaitlynM]] 08:01, 21 February 2012 (PST)
I just added a column called relevanceSpread via the function spatialSpreadColumnMaker.m. The distance between relevant features is coded as follows:
* 0 - a couple features are adjacent, and one is off in space
* 1 - all relevant features are adjacent
* 2 - all relevant features are maximally spread out

This will just simplify any subsequent analyses for that weird accuracy-is-better-when-stuff-is-further-apart accidental finding that came up during the similarity investigation.


|sort out the RT issue. If there's actually nothing, then figure out why and come up with ideas|Caitlyn McColeman}}
|meet w/ Mark about RT stuff, talk through next steps, go over existing data|Caitlyn McColeman}}
|talk to Tom about committee stuff|Caitlyn McColeman}}
|re-read the big papers and formalize the design and follow-ups|Caitlyn McColeman}}

--[[User:CaitlynM|CaitlynM]] 11:20, 24 January 2012 (PST)

I typo'd. I have to reupload the CaRS2ExpLvl because I accidentally duplicated it. Either re-upload or remove the duplicate cases.


PROGRESS/ON-GOING | Analysis for early results

DONE - either removed or coded for at explvl |reupload all levels with the random responders, crashers, non-finishers, etc removed|Caitlyn McColeman}}
DONE|add experiment level columns with the special cases that came up during the test run|Caitlyn McColeman}}


--[[User:CaitlynM|CaitlynM]] 08:22, 24 December 2011 (PST)
DONE|check for random responders via the random responder detector at trial level|Caitlyn McColeman}}
* Also removed subject 1545 from training, trial and transfer levels without reuploading the levels. The index will be off until I get access to something beyond Palaeolithic internet connection speed.


--[[User:CaitlynM|CaitlynM]] 15:09, 15 December 2011 (PST)

Mark's suggestion for the fixation offset algorithm was to use an 11-trial window for all three of the experiment phases. This will keep things consistent, and based on prior poking around it will do the trick in terms of correcting the fixations that are shifted about.

DONE|added cases for CaRS and instructPix into all of the fixation upload and correction scripts. Upload both experiments' fix lvl upon completion|Caitlyn McColeman}}
* CaRSFixLvl done
* WIll upload InstructPix fix lvl after meeting tomorrow Dec 9th


DONE|upload data for experiment, training, trial and transfer and gaze level|Caitlyn McColeman}}

DONE|check for crashers, those who didn't complete and remove from dataset|Caitlyn McColeman}}

Rather than deleting from the dataset I will make a note at experiment level for those who didn't complete the whole experiment. That way I can still look at training and trial level information from those who didn't finish.

Of the 128 subjects that made it to transfer level, these are the eight who didn't complete the entire experiment:
* 1500
* 1501
* 1510
* 1511
* 1512
* 1613
* 4507
* 4551

--[[User:CaitlynM|CaitlynM]] 15:56, 8 December 2011 (PST)

DONE|remove, correct duplicates at all levels|Caitlyn McColeman}}

The follow repeats have been corrected and recoded from 1xxx to 4xxxx:
* 1550->4550
* 1562->4562
* 1549->4549
* 1551->4551
* 1620->4620
* 1507->4507
* 1618->4618
* 1619->4619

--[[User:CaitlynM|CaitlynM]] 15:19, 28 November 2011 (PST)

Created a script called featureImgToFix which will code the feature image that a participant saw when they fixated abstract feature 1-6. For reference: it codes fixations to non-features/non-buttons as 'X'. All the feature fixations are coded using their image short names (e.g. 'c': cerebellum and 'o': old cell).



--20:50, 17 November 2011 (PST)

Salience stuff:

1. Fixation durations during the first 12 trials based on feature type only (not considering rule relevance). Looks good at first pass. Outliers already excluded via the removeOutliers.m script.

[[File:CaRSTrainDurations.jpg]]

--[[User:CaitlynM|CaitlynM]] 00:08, 17 November 2011 (PST)

Training method notes:
* Rule based: Have three rule-related features described independently; then 12 category exemplars during training[DONE] ''' Still need to remove the old circled-features training slides now that the new individual explanation set is up '''
* Prior knowledge: Have three theme-related features described independently (x2 themes: six trials); then 3 neutral features described (x2 values: six trials); then three category A exemplars.

--[[User:CaitlynM|CaitlynM]] 19:42, 14 November 2011 (PST)
For when I'm uploading this stuff, here's the directory structure on the running machines.

Lvl 1 - CaRS.es2, running icon, etc.
:Lvl 2 - Training
:: Lvl 3 - Trial
:Lvl 2 - Trials
:: Lvl 3 - TrialLvl
:Lvl 2 - Transfer
:: Lvl 3 - TransferPhase
Lvl 1 - GazeLvl files 

--[[User:CaitlynM|CaitlynM]] 16:56, 10 November 2011 (PST)
There was some weird stuff happening at the gaze correction screen. Turns out a hack was to add text to the inline prior to the trackStatus package call. The idea is that there is some canvas or something that is preopened, and prior to adding text it was making it such that the gaze correction screen had a white background. This is sorted out thanks to some guidance by Bill.

Also, the issue where I wasn't getting enough data points at the fixation level is fixed up. The order of the stop tracking and the fixation onset variable calculation is to blame.

DONE|Solve timing issue at trial phase (Tuesday afternoon); run some RPS participants in explicit rule condition for salience testing (N=25 or so?)|Caitlyn McColeman}}

--[[User:CaitlynM|CaitlynM]] 15:48, 7 November 2011 (PST)
CONDITION 1 DONE|Code exp. 1 - the prior rule manipulation. Have beta version by Oct 28|Caitlyn McColeman}}
* Pushed back thanks to a lot of unexpected delays in coding. It's pretty obvious that the salience test will fail as is, and so I will work on the features a little more. The logistics of the experiment are pretty complicated, but everything is falling into place slowly. The skeleton for the two main sections is in place, and the framework for the transfer task is pretty straightforward (.. famous last words). 


-- [[User:CaitlynM|CaitlynM]] 21:41, 24 October 2011 (PDT)

The experiment has three main parts, all of which I want to have an eyetracker on. For the sake of clarity later, I'll follow this notation:
* eyetracking/repeated variables related to training will be xx_Tr, related to testing will be xx_Te and related to transfer will be xx_Trans. This will help in organizing what will be some pretty crazy output tables.
** The naming notation is used for variables like "response" and "RT" that will repeat through the three different parts.
** The gaze level is going to be effing nuts. For this reason, there will be a table for each portion of the experiment for gaze, fixation and trial levels. They'll all be linked via ExpLvl.


-- [[User:CaitlynM|CaitlynM]] 19:09, 24 October 2011 (PDT)

''' Feature Values ''''

*Opted to go for 50px features

* Blood cell; inside repetition. The "degree" values selected to be recoded as BI[1-6] are: BI[0:15:75]
* JavaScript specifications: for(nPixel = 0; nPixel <= 90; nPixel++){

	app.activeDocument.width.convert("px");
	app.activeDocument.height.convert("px");
	
	var newWidth = new UnitValue(60 - nPixel * 0.65, "px");
	var newHeight = new UnitValue(60 - nPixel * 0.65, "px");	
	


* Cerebellum thing; inside repetition. The "degree" values selected to be recoded as CI[1-6] are CI[15:15:90].
* JavaScript specifications: for(nPixel = 0; nPixel <= 90; nPixel++){

	app.activeDocument.width.convert("px");
	app.activeDocument.height.convert("px");
	
	var newWidth = new UnitValue(60 - nPixel * 0.65, "px");
	var newHeight = new UnitValue(60 - nPixel * 0.65, "px");	
	

* Mitochondria; warp. The "degree" values selected to be recoded as MW[1-6] are MW[0:15:75].  Features are selected from the surface area retention folder. The idea behind it is that as the stimulus warps it gets smaller, but if we extend the second dimension while shrinking the first then we can keep the size constant and have the warp be critical difference. I will pay especially close attention to this during the salience testing... I'm not feeling too confident about it working out well.
* JavaScript specifications: 

var newWidth = new UnitValue(60+nNumber*.65, "px");
var newHeight = new UnitValue(60-nNumber*.65, "px");
	

* Old cell; warp. The "degree" values selected to be recoded as OW[1-6] are OW[0:15:75]. Same surface area idea as the mitochondria applies.
* JavaScript specifications: 

var newWidth = new UnitValue(60+nNumber*.65, "px");
var newHeight = new UnitValue(60-nNumber*.65, "px");

* Paramecium; rotate. The "degree" values selected to be recoded as PR[1-6] are MW[0:15:75]. 
* JavaScript specifications: 
    app.activeDocument.activeLayer.rotate(nDegree *2 );
    app.activeDocument.resizeImage(60, 60, 300, ResampleMethod.BICUBICSMOOTHER);

* Eye; rotate. The "degree" values selected to be recoded as ER[1-6] are ER[0:15:75].
* JavaScript specification:
    app.activeDocument.activeLayer.rotate(nDegree *2 );
    app.activeDocument.resizeImage(60, 60, 100, ResampleMethod.BICUBICSMOOTHER);
** I doubt this will be an issue, but I should note that there are 100 dots per inch for the eye versus the 300 for the other features. 



--[[User:CaitlynM|CaitlynM]] 18:16, 24 October 2011 (PDT)

I made features that were 130px and 80px but both looked to be too big. I have a set I just prepped that are 60px. I'll code them in and see how they look. It should make perceptual discrimination pretty frigging tough, which would reduce the risk of covert attenders messing my stuff up.


=== Ongoing List of Things to Check For During Salience Testing ===
* Dwell proportions (or time)  to different images, locations and images falues
* Dwell proportion (or time) relative to the type of manipulation (warp, rotate or inside repetition)

--[[User:CaitlynM|CaitlynM]] 16:12, 20 October 2011 (PDT)
* Determined manipulations and naming conventions for the features.
** Each feature changes in 90 possible ways via the JavaScript changes. I need six values for each feature, so I will grab every 15 degrees of change; and recode it to 1-6 which should correspond to the 15th manipulation and the 90th out of JavaScript. This will ensure that visual discrimination is tough, but that the features span a good part of the possible values and that differentiation is possible.
** Each feature will be coded using the following naming convention so that a) I can understand it later and b) it's easy to code in ePrime:
::* 1. manually rename files every 15 degrees from 1-6
::* 2. rename the files such that the first character is the first initial of the image and the second character is the type of manipulation.
::* 3. Put 'em together.
:::* e.g. BI2 = Blood cell; inside repetition; 30 degrees. PR1 = Paramecium; rotate; 15 degrees.
* For the prototype-style task, I will use features that are equally separated in either the first or the last half of the allowed stimulus space for the rule-based style task. For example, if prototype abstract value is 0, then the feature value will be 3 and the corresponding feature value will be 6 for abstract value 1. Alternatively: 0=1 and 1=4. This is to avoid arguments that there is a confound in how easily differentiable the stimuli are. This will the be mean of the differentiation of the stimuli for the rule based task. And really, it doesn't matter if there's a confound because I'm not interested in a main effect of category structure. 



=== Coding Log ===
* I need to have one training block and three blocks of trials. It's going take some thought as to how to consolidate this all in one eprime file. If I can't bring it all into one file I'll seperate it into two experiments. That's how I am thinking about it anyway.
* The structure and the variables are initialized, lists are set up, and the calls to images folders and eyetracking packages are roughly set up
* The backstory is that the participant is hired into a space laboratory in the year 2047: the font and the introductory slides are all themed to hopefully keep people engaged.
* Images and the six feature values need to be added to the experiment machines. I want to fiddle with the images a little bit more before I bring them in [Completed for initial run]. Another issue for the images is how to implement binary changes for the prototype category versus the 6-way feature variation in the rule/similarity category structure [Discussed above]. 
* Created a new ePrime function called leftTextLine which basically gives you an option to write left jestified text. 
* Implemented image backgrounds for the first couple of instruction screens for the sake of the theme
* Coded the button, feature, location and value assignments
* Coded the variables to be saved at various levels of the experiments, largely based on old code. I'll have to update this to reflect the additional features and make sure that the condition manipulations are reflected appropriately. '''Note to self: ensure that the binary valued features indicated which of the feature files were used for the abstract 1 and 0 code OR make it so that they are as different as they can possibly be. Make sure to log that'''.
* Background rotations done. ''' Need to make a change to that the same background is used in both stimulus presentation and feedback'''
* [Need to prepare a set of 80x80.] Done; they're 60px but look much better than the 80px images do. features just in case the existing 130x130 features are too big/easily discriminable. Also: have to make sure the the surface area retention idea is a good one. By surface area retention, future Caitlyn, you mean the JavaScript code that does this: 
var newWidth = new UnitValue(130+nNumber*1.02, "px");
var newHeight = new UnitValue(130-nNumber*1.02, "px");
:from the warpStimResizeScript.jsx architecture.

* Need to add three variables to the code so that the rule based values are selected randomly from six possible values. Then, in the initiating slide, have the values set to the list via variables|| Done, sorta. Since the features are all counterbalanced and randomized, I am setting the constants such that the value for the rule compliant items samples a different part of the stimulus space. My conversion for later is as follows: for, in Hahn et al's experiment when Feature 6 =1; in my experiment Feature 6 = 5. Logically, it's the same thing, but for reference later this is what is happening in practice.

* Check the naming conventions for data saved at the various experiment stages. Specifically, make sure that the gaze level is providing the right phases and that the trials are not overwriting the training record. [Done x1; check after initial data pull][Done for Nov 15 data]

*  Make sure that training exemplars properly match up with what the intial rule provision exemplar looks like [Done -for rule condition]

* Add circles around the pre-training example to emphasize the relevant features [Done]

* Similarity column not saving. Can extract this info from the raw data, but it'd be much nicer just to have an easy reference column. Add to save the file chunk at trialLvl[Done. Of course, there will be no similiarity column in the training portion; but there is for the category learning portion of the experiment]	

* Clean up the asymmetries and ugliness in the feature circles that came up after fixing the side length variable in PasteFeature[DONE thanks to dropping the circled-feature slides ]

* Implement the pale irrelevant features for the training session extension[DONE]
* Make the training session explicit, so that people expect to see the same answer a few times[DONE]
* Make all slides self timed - the location description one trips people out[DONE]
* Make the conjunctive rule even clearer... People didn't seem to be too on board with the idea that all three features have to be the same as in the training session for the category to be A.[DONE]
* Fix the accuracy saving at trial level to save an upload step later on.[DONE]
* Add two second delays so people don't accidentally skip through important slides. [DONE]


DONE|Code the second condition details. More info in coding log.|Caitlyn McColeman}}
* Small changes to code based on earlier questions
** Make it so the categories aren't so emotional salient. Leave it as A or not A, rather than making a story about danger.

DONE|Code the transfer phase for CaRS so that it works for both conditions|Caitlyn McColeman}}
* Test the data storage after the transfer phase is done with the proposed analysis scripts
* Continue running




|Code Salience experiment in ePrime. Complete by Oct 12th|Caitlyn McColeman}}
* Not completed, but decided to use pilot data to check salience after learning about previous salience tests. Just check dwell time based on features in the first few trials.


--[[User:CaitlynM|CaitlynM]] 20:53, 7 October 2011 (PDT)

* Over the last couple days I hacked my way through JavaScript and sorted out how to make continuous features. I don't need continuous, but I do need up to six values on one of the dimensions, so probably the cleanest way to to do that is to have an objective rotation/warp value to separate the dimension value. That way, it's possible to report something like (separated by a 15 degree rotation)
* The experiments I'm planning are based on six features. The features need to be on a background that isn't a three-pronged microorganism, so I made a circular-animal cell looking thing. 
** I will have to test the new features for salience. I'd like to do so using a few of my RPS credits.
** To be kind of thorough about this, I'm going to toss old FLUF features, old CLIF features and the new guys I made into the mix for the salience experiment. If the new guys are too crazy, but the old features work okay then I'll go that route. Ideally, I'll have a list of "most-least" salient, they'll be pretty closely clumped and I can choose the six features that fall in the middle of the salience ranking. 
** Compare different sizes: the two I'm looking at are 130x130 pixels or 80x80. The latter looks better so far: I think that 130px is too big/easy to discriminate and covert attention will be too easy.
** Correct the luminosity across (at least) new features: http://www.thephotoforum.com/forum/beyond-basics/208072-there-way-photoshop-find-average-luminance-value-image.html. It's a simple step that will make the methods look stronger.
::* Side thought: Maybe there are papers out there about salience testing? Look into this, but otherwise this whole process might be cool short for a theory and methods short somewhere.