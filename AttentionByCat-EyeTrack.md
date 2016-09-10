* Back to [[EyeTrackAnalysis]]

Creates a table that summarizes the allocation of attention to each stimulus features by the stimulus category (i.e. correct answer) for each subject, for the last 72 trials.
== Required Components ==
* The current version of this script requires a free MATLAB script available from The Mathworks File Exchange called [http://www.mathworks.com/matlabcentral/fileexchange/loadFile.do?objectId=10803&objectType=file barweb]. This is what the script uses to make the pretty graph.
* As well, the [[SQLconnectors]] must be installed properly on the machine.

== Usage ==
 [header data] = AttentionByCategory(ExperimentName)
* ExperimentName: ONE OF 'Eyetrack2' OR 'Eyetrack3'

This will run the analysis on the data for the experiment specified by the ExperimentName variable. The header of the comma-delimited data files the script creates is output to the header variable. The data, by subject, is sent to the data variable.

== Algorithm ==
A summary of the main steps that the algorithm executes to spit out the tables it does.
# Retrieve a list of post-criterion trial ranges for each subject.
# For each subject:
## Determine the dimensional relevance of each feature (using subject's condition information) and retrieve the fixations from phase 2, between the appropriate post-criterion trials.
## Calculate the number of trials of each category that the subject went through during post-criterion.
## Sum up durations of fixations for subject to various features, for each category.
# Divide summed up durations by stored trial numbers to yield an average per subject.

== Results ==
EyeTrack 2:
[[images/AttnByCat_ET2.gif | width=600px]]

EyeTrack 3:
[[images/AttnByCat_ET3.gif | width=600px]]

These are comma-delimited files containing the average fixation durations on features per trial for the final 72 trials, for each subject.

Subjects data table, Eyetrack 2:
* [[images/AttnByCat_Eyetrack2.csv]]
Subjects data table, Eyetrack 3:
* [[images/AttnByCat_Eyetrack3.csv]]

SPSS output with the above files used as input.
SPSS output Eyetrack 2:
* [[images/ATTBYCAT-ET2-WITHPOWERESTIMATE.PDF]]
SPSS output Eyetrack 3:
* [[images/ATTBYCAT-ET3-WITHPOWER.PDF]]

== Future Improvements ==
Marcus made a good point that this type of analysis is required for pretty much any experiment involving categories. Should generalize this analysis to work with any experiment.