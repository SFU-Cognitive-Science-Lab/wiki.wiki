Identifying and correcting drift during eyetracking experiments

== Preamble: the correction algorithm and how it works ==

During long eyetracking experiments, subjects get bored and move around a little. We can correct for this using fixations during TrialPhase=1. These fixations are made during the beginning of trial when subjects are looking at a fixation cross. As such, we can reasonably assume that most of the fixations during this TrialPhase indicate the "true" centre of the screen. We correct all fixations based on the location of these TrialPhase=1 fixations.

Offsets are calculated based on the frequency of fixations (during TrialPhase = 1) on each axis. hist() creates a frequency distribution vector such that rows 1:ResX count the number of fixations that occurred in each pixel along the x axis. This distribution is smoothed in order to identify the area of maximum fixation concentration. The same is done for the y axis. The difference between the max x,y values and the true value of the centre of the screen determines how much drift occurred. See below for more information.

Offsets are calculated with a sliding window. Window size is the size of the entire sliding window, including the trial in question and trials on either side of the window. For example, if windowSize = 41, the offset applied to all fixations on trial i will be calculated from TrialPhase=1 fixations on trials i-20, trial i, and trials i+20.

Offsets are not perfect, but usually result in a cleaner distribution of fixations. Note that the correction does not apply well to subjects who make very few, or very odd, fixations during TrialPhase=1. This is why you must try different window sizes and inspect the graphs to ensure everything is working properly. You can specify which subjects to exclude from the correction when you run outputCorrectedFixations.m '''NOTE:''' For experiments that have few fixations during TrialPhase=1 (eg, 5to1 or SSHRC_IF), it is good to use a very large window size (you can use anything up to max # of trials). 5to1 will serve as the example in this documentation.

You need to have the following scripts in order to perform this operation:
       fixationScatter.m
       featureScatter.m
       correctionScatter.m
       calculateOffset.m
       outputCorrectedFixations.m
       uploadCorrectedFixations.m
       SQLAddColumn.m
All of these (except for SQLAddColumn) are in library/Fixation Offset Tools. You may follow this page's instructions, or run all of these scripts by running fixationOffsetTools(sExperimentName).

=== Step 1: Verify that the fixation algorithm applies correctly to all subjects. ===

* Run fixationScatter(sExperimentName, windowSize), featureScatter(sExperimentName), and correctionScatter(sExperimentName, windowSize). You will get three graphs for each subject:
** A) one with TrialPhase=1 fixations, showing the current screen centre and the location of the corrected screen centre(s) - smaller window sizes mean more corrections
** B) one with TrialPhase=2 fixations, showing the current fixations on the FixLvl, colour-coded by funcRelevance, with AOIs circled
** C) one with TrialPhase=2 fixations in their corrected locations, colour-coded by NON-corrected funcRelevance, with AOIs circled -- you will be able to see how many fixations you gain when non-coloured fixations fall into a circle, and how many fixation you lose when coloured fixations fall outside the circles
* Check these graphs in order to verify that the correction is not skewing the data far off. The correction should be applied to ALL subjects, including those who only change slightly, EXCEPT for those subjects for which the correction is clearly being improperly applied. Mark down the subjects you wish to exclude from the correction.

==== Example calls ====
 >> fixationScatter('ASSET', 25);
[[images/ASSET-1195-A-phase1fixations-window25.png | width=750px]]
 >> fixationScatter('ASSET', 41);
[[images/ASSET-1195-A-phase1fixations-window41.png | width=750px]]
 >> fixationScatter('ASSET', 95);
[[images/ASSET-1195-A-phase1fixations-window95.png | width=750px]]
* You don't want to pick a window that is too small, or too big. If the window is too small, you might not have enough TrialPhase=1 fixations to do a proper calculation. If the window is too big, you may not be correcting for drift across the experiment.  For ASSET, we went with 41. For 5to1, I used 479 (there are 480 trials) because the experiment didn't encourage a lot of fixations during TrialPhase=1. To get a sense why: ASSET subjects made a mean of 334 TOTAL fixations during trialphase=1, and 5to1 subjects made a mean of 111 total fixations during trialphase=1. ASSET subjects completed on average 183 total trials, while 5to1 completed 480!

 >> featureScatter('ASSET');
[[images/ASSET-1195-B-phase2fixations.png | width=750px]]
* The above is what was on the fixation table before correction. Fixations are colour-coded by functional relevance, so this subject would be recorded as only looking at one feature. Clearly that isn't the case, however! 

 >> correctionScatter('ASSET', 25);
[[images/ASSET-1195-C-phase2corrected-window25.png | width=750px]]
 >> correctionScatter('ASSET', 41);
[[images/ASSET-1195-C-phase2corrected-window41.png | width=750px]]
 >> correctionScatter('ASSET', 95);
[[images/ASSET-1195-C-phase2corrected-window95.png | width=750px]]
* Features look good for this subject no matter what window you pick!

* Here's an example of patterns to which the correction does not work:
[[images/5to1-1904-A-phase1fixations-window241.png | width=750px]]
* The above subject began fixating on the feature location rather than the fixation cross during TrialPhase=1. Designing experiments to "encourage" subjects to look at the fixation cross during this phase will help eliminate this problem, because it will increase the number of fixations to the centre of the screen (even if they do continue looking at the feature). However, because it may not completely eliminate the problem, it's important to hand-check.

=== Step 2: Apply the fixation algorithm to all fixations. ===


* Run output = outputCorrectedFixations(sExperimentName, windowSize, excludeTheseSubjects) - this script will calculate the offset values for each subject, except those you are excluding. Make sure you looked at the correctionScatters to see which subjects do not get the correction properly. Then, note those subjects as they are passed into outputCorrectedFixations. The script will give you the corrected fixations (or uncorrected, if you've excluded the subject) for each RowID on the experiment's FixLvl. This is so you can simply remove the X and Y columns in the FixLvl, and upload with new fixations. The output of this script is an Nx3 matrix, where N = the total number of rows on your FixLvl and the columns are 1: new X column 2: new Y column 3: RowID.

* Run uploadCorrectedFixations(sExperimentName, correctedFixations). This will delete the old X and Y columns of your FixLvl, and upload with new X and Y columns. This script is designed to take data in the format that outputCorrectedFixations spits out. Make sure you have BACKED UP your original FixLvl table. Also, run this script on the Server computer.

==== Example calls ====

 NinjaTurtles = outputCorrectedFixations('5to1', 479, [1014 1076 1084 1099 1102 1122 1904]);
 uploadCorrectedFixations('5to1', NinjaTurtles);

==== More about the fixation correction script ====

More about the correction. The correction is calculated using the script calculateOffset. You never need to call this script directly (unless you want to). It comes in this format:
 [ShiftX ShiftY] = calculateOffset(x,y,trial,maxTrial,ResX,ResY,windowSize)
x, y, and trial are all TrialPhase=1 fixations from the FixLvl for a single subject. maxTrial is that subject's total number of trials (do NOT determine this through max(trial) as there are cases where subjects don't have TrialPhase=1 fixations on their last trial). ResX and ResY are the X,Y values of your experiment's screen resolution. windowSize is the desired size of your sliding window. Here is how you use it:
 ResX = 
 ResY = 
 windowSize = 
 
 % Calculate offset based on TrialPhase = 1 fixations with your sliding window
 
 [x y trial] = mysqlcheck(['SELECT X, Y, TrialID FROM ' sExperimentName 'FixLvl WHERE TrialPhase=1 AND Subject=' num2str(subject) ]);
 maxTrial = mysqlcheck(['SELECT MAX(TrialID) FROM ' sExperimentName 'TrialLvl WHERE Subject=' num2str(subject) ]);
 [ShiftX ShiftY] = calculateOffset(x, y, trial, maxTrial, ResX, ResY, windowSize);
 
 % Apply offset by getting ALL the trials for the subject during the experiment..
 
 [x y trial rowID] = mysqlcheck(['SELECT x, y, TrialID, RowID FROM ' sExperimentName 'FixLvl WHERE Subject = ' num2str(subject)]);
 
 % .. and then applying the offset for each trial!
 
 for j=1:maxTrial
     x(trial == j) = x(trial == j) + ShiftX(j,1);
     y(trial == j) = y(trial == j) + ShiftY(j,1);
 end
See script comments and summary above for more information if you need it. The beginning and end trials are padded with the first sliding window trial (eg, if windowSize is 41, the first trial to get a correction is 21, and trials 1-20 will get the same correction as trial 21).

=== Step 3: New location and functional relevance. ===
* Go into the PMA and delete the columns "Location" and "funcRelevance".
* Run FunctionalRelevanceAllInOne(sExperimentName).
* You are done!