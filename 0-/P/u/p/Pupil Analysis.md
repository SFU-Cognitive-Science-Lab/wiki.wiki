The working memory search is coming to a close. There is one more extractor in the works. It will pull "zero" functional relevance fixations (that is - fixations that were collected, but were not to any particular feature). There will need to be a small (?) modification to the data accumulator to accept output in cell form before this script will run. I think that, at this point, it's more for the purpose of me seeing this project through than for actual analysis. It may be worth taking a peek around nonetheless.
[[User:CaitlynM|CaitlynM]] 12:44, 28 July 2010 (PDT)

Working memory questions/tasks (add to the list as you think of awesome things, folks):
* Get a baseline (e.g. change between phase one and phase two on average. Other ideas are more than welcome)
* Get 'neat' variables
** PD to functional relevance: Is there a difference between relevant/irrelevant fixations and pupil diameter? Does this change over the course of the experiment? (I would think that people with higher working memory may show differential pupil dilation to relevant features more quickly - or at a lower trial number - than people with lower working memory).
** PD to feedback/buttons: Would people with higher working memory expect negative feedback just before learning point? That is, would there be less dilation as a result of surprise, cognitive load in 'figuring out' why they were not correct? At any rate: see what pupils look like during fixations to buttons in phase four.
** Trends in PD approaching criterion point/after criterion point. Would a high/low working memory correspond to a higher/lower difference between PDs before and after criterion?

{todo| Pupil data-ongoing|Caitlyn McColeman}

::*Weird pupil outliers are noted when plotting the data. For example, subject 1154 has a mean pupil diameter of 24.3117905714286 (left eye) and 24.1726814285714 (right eye) through one fixation in trial 137.  This needs to be sorted out before continuing on. It gets crazier: a few pupil diameters are in the hundreds. Given that pupil diameter is a measure of cognitive load or arousal, ASSET must have been REALLY exciting. The Tobii validity code (0) indicates that this is what was measured by the eyetracker.  
* I am going to go through the other experiments to see if this is a common occurrence. Calen's been kind enough to offer to contact the Tobii folks if we need to.
[[User:CaitlynM|CaitlynM]] 16:28, 12 July 2010 (PDT)



=To Done=

I've been working with the feature extractor stuff this afternoon. There is a significant difference in the first pupil diameter in a fixation between fixations to features (relevant or not) and fixations to nowhere in particular. Makes sense given the luminance change. I was sort of excited to see something significant so I thought I'd mention it. 

t = 33.4870; df = 223; p = 5.9166e-089 (!!)
[[User:CaitlynM|CaitlynM]] 15:37, 5 August 2010 (PDT)

Extractor is now reviewed. It separates fixations to relevant, irrelevant, or 'zero' areas of interest as specified by a varargin field. 
[[User:CaitlynM|CaitlynM]] 16:40, 3 August 2010 (PDT)

An extractor to specify fixations to functional relevance has been handchecked and will be submitted to some poor soul for review. This way, we can use all of those pupil data values to analyse any differences between functionally relevant features, irrelevant features and fixations to nowhere in particular.

I correlated all subjects' scores on the following:

*symmSpanScore
*alertingANT
*orientingANT
*executiveANT

With each of:
* mean pupil diameter per fixation per subject over the whole experiment
* minimum pupil diameter per fixation per subject over the whole experiment
* maximum pupil diameter per fixation per subject over the whole experiment
* first pupil diameter per fixation per subject over the whole experiment
* last pupil diameter per fixation per subject over the whole experiment
* standard deviation of pupil diameter per fixation per subject over the whole experiment

... in phase two all to no avail. My hypothesis going in was that people who scored higher on working memory tasks would overall have a larger pupil diameter. The correlations between working memory scores and pupil diameters on each test were insignificant; ''p''s>0.10.

The same was found for the correlations in phase four. No dice.

[[User:CaitlynM|CaitlynM]] 15:27, 27 July 2010 (PDT)

Specified subjects a bit:
* phase four; learners only: Nothing except for standard deviation to irrelevant features and symm span score correlated. (I believe that this is totally a fluke. The same correlation, but to relevant features has a p-value of >.3. Aaron's run across this before, too.


* '''Pupil Diameters in Fixations to Relevant/Irrelevant '''
''Non Learners''
* Overall; first 25 trials (relevant vs. irrelevant): No significant difference.
p =  0.3154
* Overall; last 25 trials (relevant vs. irrelevant): No significant difference.
p = 0.5191

''Learners''
* Overall; first 25 trials (relevant vs. irrelevant): No significant difference
p = 0.5974
* Overall; last 25 trails (relevant vs. irrelevant): No significant difference
p = 0.8282


My idea here was to see if learners' pupillary dilation was different than non-learners when fixating (ir)relevant features; and to see if this changes over time. Not so much. 


{{todo|Working memory|Team}}
* Pupil diameter work has been set as priority: Will this information help us help Mark with his working memory talk?
* Kim and I (Caitlyn) are chipping away at a script to upload the following information to any experiment (particularly ASSET's) FixLvl SQL table
** minimum, maximum, mean, start(first gaze sample), end (last gaze sample) and standard deviation (of pupil diameter throughout each fixation. There will be one of each column for each eye.
** running the code for ASSET now. Hopefully done by end of the day? 
::[[User:CaitlynM|CaitlynM]] 15:28, 22 July 2010 (PDT)

* An extractor script is off to Mr. Gordon Pang to verify. Provided that it works out well, the script will work via Gnarly to give us any of the pupil data columns at fixation level (e.g. mean, start, standard deviation, etc). It will open up some analysis options with respect to feature relevance. There's an option to leave the relevance varargin blank, too: That way we can use this extractor to replace the current pupil extractor on the SVN.
[[User:CaitlynM|CaitlynM]] 11:41, 26 July 2010 (PDT)


*another paper on WM and category learning. Link to previous review [http://cslab.psyc.sfu.ca/wiki/index.php/Neuro:_Imaging_and_Patient_Dissociations#Waldron.2C_E.M._.26_Ashby.2C_G.F._.282001.29._The_effects_of_concurrent_task_interference_on_category_learning:_Evidence_for_multiple_category_learning_systems._Psychonomic_Bulletin_and_Review.2C_8.281.29.2C_168-176. here]
--[[User:AaronAncell|AaronAncell]] 11:42, 23 July 2010 (PDT)

*looked at a paper on pupil dilation and working memory. Short review [http://cslab.psyc.sfu.ca/wiki/index.php/Contemporary_Method#Heitz.2C_Schrock.2C_Payne_.26_Engle_.282008.29_.22Effects_of_incentive_on_working_memory_capacity:_Behavioral_and_pupillometric_data..22_Psychophysiology.2C_45.2C_p._119-129. here]
*previous review of this article is [http://cslab.psyc.sfu.ca/wiki/index.php/Heitz_et_al.%2C_2007 here]
--[[User:AaronAncell|AaronAncell]] 11:18, 23 July 2010 (PDT)

*Looked at a paper on memory load and pupil dialation. Short review is [http://cslab.psyc.sfu.ca/wiki/index.php/Contemporary_Method#van_Gerven.2C_Paas.2C_van_Merrienboer_.26_Schmidt_.282004.29_.22Memory_load_and_the_cognitive_pupillary_response_in_aging..22_Psychophysiology.2C_41.2C_p._167-174. here]
--[[User:AaronAncell|AaronAncell]] 10:15, 23 July 2010 (PDT)


Mean pupil diameter to the seven features across the whole experiment where features 1-3 are stimulus features and features 4-7 are buttons.

*feature 0: Mean = 3.2018, SD = 0.3939 (no feature fixated)
*feature 1: Mean = 3.2632, SD = 0.3934
*feature 2: Mean = 3.3007, SD = 0.4038
*feature 3: Mean = 3.2879, SD = 0.3849
*feature 4: Mean = 3.2094, SD = 0.3823
*feature 5: Mean = 3.2128, SD = 0.3799
*feature 6: Mean = 3.2180, SD = 0.3807
*feature 7: Mean = 3.2161, SD = 0.3879
[[User:CaitlynM|CaitlynM]] 15:52, 22 July 2010 (PDT)

{todo|Collapse across exp.|Caitlyn McColeman}
* The mean pupil diameter for all subjects on the first trial is 3.3189, SD=0.4071. The mean pupil diameter for all subjects on the last trial is 3.1635, SD=0.069.


The mean PD in the first phase of ASSET (left eye) is:
*M = 3.0992 SD = 0.3555
The mean PD in the second phase:
*M = 3.2358 SD = 0.3961
The mean PD in the third phase:
*M = 3.2024 SD = 0.3753
The mean PD in the fourth phase:
*M = 3.3273 SD = 0.3942



*Talked to Michael. Going to look for mean PD per fixation.
**A mean pupil diameter per fixation script is done. Bill looked over what I had. It will run overnight and I'll hand check tomorrow before I upload to SQL.
** Crashed. Going to try with some changes over the weekend. The script now breaks its job into groups of 20 subjects.
** Worked over the weekend.
::*Mean Pupil diameter per fixation for ASSET over the whole experiment = 3.243, SD=0.3936 (left eye); 3.248, SD=0.3872(right eye).
::*Right pupil vs. trial number correlation is -0.1344; left pupil: -0.1412
::*Right pupil vs. phase correlation coefficient: 0.1274; left pupil vs. phase correlation coefficient: 0.1280;