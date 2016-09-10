== Rehder B & Hoffman A. (2005). Eyetracking and selective attention in category learning. Cognitive Psychology, 51(1), 1-41. ==

http://dx.doi.org/10.1016/j.cogpsych.2004.11.001

* They define different types of subjects (we would have optimizers and non-optimizers)
* Fit each subject into a sigmoid function
* Normalize into one point to compare them (?)
* Overlay them
* Ta-da!

=== More in-depth explanation: ===
* Rehder & Hoffman are looking at structures used by Shepard et al. (1961). Specifically, they are looking at category structures Type I, Type II, Type IV and Type VI. These types use 1, 2, 3, and 3 diagnostic dimensions respectively, with Type I being the easiest classification and Type VI being the most difficult.
* Using different stimuli but identical structures, subjects were assigned to one of the four structures and observed with an eyetracker. 
* Eyetracking variables:
** '''number of dimensions fixated''' (anywhere from 0 to 3)
** '''proportion fixation time''' (a value from 0 to 1 reflecting time spent fixating each dimension divided by the total time spent fixating all 3 dimensions)
** '''relative priority''' (a value from 0 to 1. Greater relative priority score is given to dimensions the earlier in the trial they are fixated. The first fixation of the trial was given a weight of n, the second fixation was given a weight of n − 1, and the last fixation was given a weight of 1.)
=== Looking at the Type I (only one diagnostic category needs to be checked) participants... ===
* First, they look at a single subject's performance on number of dimensions fixated, proportion fixation time, relative priority, and errors. All subjects seemed to fit the same basic pattern. '''(Kim's note: I would imagine all of our participants will also show the same basic pattern as well? -- images that were fixated longer during phase one will result in higher accuracy of recognition in phase two.)'''
* Data shows that they do not gradually learn, they suddenly learn. To quantitatively show the sudden changes in performance for their four variables, they fit a sigmoid function to the participant's four dependent variables: ''' y=initial+diff/(1+exp(-m(t-b))) '''
** y is the dependent variable being fit
** initial is the initial asymptote of the sigmoid
** diff is the magnitude of the change of the sigmoid from its initial asymptote to its final asymptote
** m is a measure of whether that change occurs slowly or rapidly
** b is the inflection point of the curve
** t is trial number
** For the error fit, set initial = 0.50 and diff = −0.50 reflecting initial guessing and eventual learning.

Here is an example of how they used their observed data and fit the sigmoid function for each participant.

[[images/Rehderhoffmanfig.gif]]

* They did this fitting procedure for all of the Type I participants.
* "We first present the fits to the number of dimensions fixated for each Type I participant. To make these fits comparable, the fits were aligned with one another by translating each participant’s trial number so that 0 corresponded to the value of the b parameter, that is, the inflection point of the sigmoid."
[[images/Rehderhoffmanoverlay.gif]]
* The average sigmoid in the Type I condition was calculated by averaging the parameters of the 18 sigmoids, and the average sigmoid is shown superimposed on the individual curves.
* They did this to show sudden restriction of eye movements to the single relevant dimension. "The typical participant began by fixating 2.61 dimensions, ended fixating 2.61 − 1.45 = 1.16 dimensions, and made the transition at about trial 19." '''Kim's note: I really have no idea what most of this means, but can we do something that shows what typically happens to a feature when it is rarely fixated (irrelevant dimension) and what typically happens when it is often fixated (relevant dimension)?'''

That's it for now....?

So I'm guessing they want to conclude from the sigmoid from the averaged parameter that people generally went from fixating on three dimension to one dimension.