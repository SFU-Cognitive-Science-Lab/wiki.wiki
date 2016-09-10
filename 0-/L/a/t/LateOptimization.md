* Back to [[EyeTrackAnalysis]]

Looks at optimization of gaze allocation during and following criterion trials (for EyeTrack experiments, mainly).

== Required Components ==
* The [[SQLconnectors]] must be installed on the machine.

== Usage ==
 [et2percentage et2irrelfixations et2irrelnums et3] = Optimization(numTrials)
* numTrials: The number of trials from the end to analyze. Should use '''96''' for this, generally.

== Algorithm ==
Determines if any fixations within a trial's stimulus display fall on any irrelevant features for each experiment. This is done slightly differently between EyeTrack2 and EyeTrack3: the number of irrelevant features any subject encounters in a given block is variable in EyeTrack2, whereas in EyeTrack3 it is not. The fixations to irrelevant features are counted and summed for each subject for both experiments, and then for EyeTrack2 divided by the total number of irrelevant features presented to the subject, and for EyeTrack3 is simply divided by the number of trials in each block (since there is one irrelevant feature per trial in EyeTrack3 every time).

== Results ==


[[images/Optimization.gif]]

#SPSS output for ET2 optimization analysis - [[images/ET2_OPTIMIZATIONAFTERMASTERY.PDF ]]
#SPSS output for ET3 optimization analysis - [[images/ET3-OPTIMIZATIONAFTERMASTERY.PDF‎ ]]

== Future Improvements ==
No ideas at the moment.