* Back to [[EyeTrack]]

[[User:Marcus|Marcus]] 11:03, 27 February 2009 (PST)

For the February 2009 revision of the JEP-LMC paper, we were asked to recreate the temporal data graphs.  The calls to do this are as follows:

[data ET2First24] = Gnarls('Eyetrack2', @SelectLearnerSubjects, {}, @SelectRange, {1, 24}, @TemporalGazeToFeatsExtractor, {2, [1 2 3], 50}, @ExcludeNone, {}, @NoBinButAverage, {})

This gives the first 24 trials of ET2.

[data ET3B50] = Gnarls('Eyetrack3', @SelectLearnerSubjects, {}, @SelectCPNew, {3, {'B1' 'B2'}}, @TemporalGazeToFeatsExtractor, {2, [1 2 3], 50}, @ExcludeNone, {}, @NoBinButAverage, {})

This gives the post-CP trials of ET3, category B.  Change 'Eyetrack3' to 'Eyetrack2' and {'B1' 'B2'} as appropriate.

To produce the graphs:

temporalGraphsForPaper(ET2First24)

Change ET2First24 to whatever set of data you want graphed.



This page lists all of the analysis scripts Fil valiantly rocked for EyeTrack and gives a brief description.

== EyeTrack-Related SVN Code ==
As analysis was done, functions that were being re-coded into different analysis scripts eventually got 'factored-out' into reusable modules. All of the code documented here is present on our SVN.
# [[ETCondition]] - This script, given the value of the 'CorrectRegion' column in the .gazedata files for EyeTrack data (i.e. the column that describes the condition the subject was in), tells you what dimensional relevance each stimulus feature was assigned for that subject.

== Analysis List ==
# [[AttentionByCat_EyeTrack|Attention by Category]] - Creates a table that summarizes the allocation of attention to each stimulus features by the stimulus category (i.e. correct answer) for each subject, for the last 72 trials.
# [[ProbFixByCat_EyeTrack|Within-Trial Fixation Probability Distribution]] - Looking at specific trial ranges and grouping by category, we can look at the temporal distribution of fixations over features within a single trial. This script outputs a graph for each category of a stimulus, within a specific trial range this temporal data.
# [[LateOptimization|Late Optimization]] - Optimization after mastery of the categories.
# [[OptimizationScatter|Optimization Scatter Plot]] - Scatter plot of each subject's optimization on two of the stimulus features.