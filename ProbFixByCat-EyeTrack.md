* Back to [[EyeTrackAnalysis]]

Looking at specific trial ranges and grouping by category, we can look at the temporal distribution of fixations over features within a single trial. This script outputs a graph for each category of a stimulus, within a specific trial range, this temporal distribution of fixations over features.

== Required Components ==
* The [[SQLconnectors]] must be installed on the machine.

== Usage ==
 [first last] = ProbFixByCat(Phase, numTrials, res, expname)
* Phase: The within-trial phase that you want to analyze. For EyeTrack, the phases are...
# The fixation cross.
# The stimulus display.
# The button display / response collection.
# The feedback display.
* numTrials: The number of trials from the beginning and the end that you want to look at.
* res: The resolution of the X axis of the graphs. Basically, the number of bins from the beginning of a trial to the end. This number if used in normalization, since not all trials have the same length they need to be normalized to one length. This is the length we are normalizing to.
* expname: The name of the experiment you want to analyze. ONE OF 'Eyetrack2' OR 'Eyetrack3'.

== Algorithm ==
This script works by running through the identified fixations for each relevant trial that we want to look at. Each fixation is then added as a row into a massive matrix, and the start and duration of this fixation relative to the overall trial/phase start and duration determines the 'bins' that the fixation falls into for that trial. Each such bin (or columns), for the specific row related to the fixation, is then set to 1 (since we're dealing with probabilities). This matrix has separate dimensions for each category and each dimension. Then these columns (or bins) are all summed up over the rows and divided by the number of trials for the relevant category. Finally, we end up with row vectors corresponding to the probability distribution of a fixation over a specific dimension during a trial of a specific category. These vectors are plotted and voila, graphs.

== Results ==
Eyetrack 2:
[[images/ET2ProbFix_72Trials.gif | width=900px]]

Eyetrack 3:
[[images/ET3ProbFix_72Trials.gif | width=900px]]

== Future Improvements ==
* Improve the graph output.