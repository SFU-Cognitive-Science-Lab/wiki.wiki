mcmcplots

depends: coda
imports: sfsmisc, R2HTML, colorspace


[[PaintAMap]]

Probability of fixation shenanigans:

Found one difference between my script and Fil's script. While my script calculates the probability of fixation for each data point, and then mean the subject results together, Fil's script calculate the probability of fixation for all trials of all subjects.

* Differences: With my script, for subjects with more trials, each trial will get more weight. With Fil's script, for a subject with more trials, the subject's behaviour will get more weight.

* Prelim. Conclusion: I think I should just do the mean at the end. In any case, I can't imagine this producing the differences we see. Especially not for ASSET, where subjects have the same number of trials.

Made the change on my script so that it rounds up for the end bin for each fixation.

* That's how Fil did it. But it doesn't seem right though. Say a fixation should cover 2 to 3.2, then there's a good chance that the next fixation will start from 3.2. According to the rounding than ([floor(start)+1 ceil(end)]), the first fixation will range [3, 4], while the next fixation will start from 4. Four is therefore double counted. If the end is floored, it makes more sense because the first fixation will be [3 3], which covers one bin, which is closer to (3.2-2). In the case of 2 to 3.8, however, it does not perform as well. Perhaps I should just use .5 rounding rather than floor/ceiling functions. In any case, I can't imagine this producing the differences we see.