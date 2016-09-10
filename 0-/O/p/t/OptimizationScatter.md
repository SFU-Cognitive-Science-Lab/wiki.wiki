* Back to [[EyeTrackAnalysis]]

Scatter plots the difference between relevant and irrelevant absolute fixation durations to features 2 and 3 for each subject, for both Eyetrack2 and Eyetrack3.

== Required Components ==
* Requires the [[SQLconnectors|SQL connector]] to be installed on the machine.

== Usage ==
 ScatterEyeTrack(numTrials)
* numTrials: The number of trials from the end to analyze. For results documented below, value was 72.

== Algorithm ==
Similar to the [[LateOptimization|optimization analysis]] run on the EyeTrack data sets, this algorithm looks at identified fixations within the last specified number of trials and sums up durations of these fixations to features 2 and 3 as either relevant or irrelevant, based on the dimensional relevance of the feature fixated to and the current category of the stimulus. For Eyetrack2:
* Category A trials - both features 2 and 3 are irrelevant.
* Category B trials - feature 2 is relevant, feature 3 is irrelevant.
* Category C/D trials - both features 2 and 3 are relevant.
For Eyetrack3 the case was simpler because there is one irrelevant feature per trial so averaging for each subject is a matter of dividing your summed relevant minus irrelevant differences by the number of trials encountered.
Finally, these differences for each feature are then scatter-plotted for each subject, yielding the final result.

== Results ==

== Future Improvements ==
Unnecessary, this is heavenly code right here.