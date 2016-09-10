* Back to [[ToDoList]]
* [[Fixation Stability Lit Review]]

= Todo =
{{todo | Journal of Eye Movement Research: The effect of fixational eye movements on fixation identification with a dispersion-based fixation detection algorithm | Kim}}
* Read and send notes to Marcus. Possible description of new way to calculate.
{{todo | Literature review | Kim}}
* Looking for studies that talk about stability as indicator of cognitive load, OR attentional processing. Currently finding studies about covert attention, or visual processing, but not much cognitive processing.
{{todo | Analyze fixation stability in ASSET data | Kim}}
* Ongoing, depends on the above two things


= Tada =

--[[JoeThompson | JoeThompson]] 13:48, October 18 2010 (PDT) Review Crossland & Rubin (2002) "The Use of an Infrared Eyetracker to Measure Fixation Stability"
*  Compared fixation stability as measured by a laser Ophthalmoscope and as measured by a infrared eyetracker (250hz, head-mounted)
*  A bivariate contour ellipse for each participant while they were asked to fixate on a cross.  
**  Note that this differs from our definition of fixation stability.  Calculating the ellipse, I THINK, makes reference to gaze points, not fixations (I THINK that the authors are using the term "fixation point" as we use "gaze point".  
***  As Kim has pointed out, this makes the measure somewhat unhelpful for us.   Calculating an ellipse would require creating some stable fixations (getting participants to stare at a cross or something).  If you threw a contour ellipse over the various stimuli locations, and checked for fixation stability, the measure would (at best) have to simultaneously track relevant/irrelevant fixation and fixation stability.  
*  The authors allege that when the design invokes talk about milkshakes (I assume as a reward), fixation stability increases.   They cite Snodderly & Kurts (1985, vision research), but I can't seem to find any milkshakes in the methods section (though they did use Macaque neck surgery in order to control head movement! fun!).    I might look more closely later.


--[[JoeThompson | JoeThompson]] 13:48, 25 August 2010 (Review Crossland & Rubin (2002) "The Use of an Infrared Eyetracker to Measure Fixation Stability") 
*Checking the "fixation stability" (Hopefully the quotation marks are unnecessary) of Learners after negative feedback.  If Marcus is right that duration confounds our stability measures, then stability should go down during negative feedback (relative to positive feedback).   If we are measuring stability, I assume that stability should increase, despite an increase in duration.
**Every one of our stability measures classifies learners as having LOWER fixation stability after negative feedback compared to positive feedback.  It seems most likely that it is our measures that are at fault.


--[[JoeThompson | JoeThompson]] 13:48, 25 August 2010 (PDT) Make a script to extract the mean fixation stability for each participant


--[[KimMeier | KimMeier]] 13:08, 25 August 2010 (PDT) Current status: Joe's discovered that fixation stability in people with eye disease etc. is determined by asking them to fixate an area and determining the % of fixations that fall outside that area. Not something we can use, but interesting. I've discovered that the paper Marcus sent me is all about how to calculate scan paths in spite of instability, and deals more with how to get rid of instability than how to get a measure of stability per fixation. However, there are a handful of ideas in there we can use in addition to SD of distances. In addition, in order to rid ourselves of any confounds with duration (eyetracker samples at a resolution of .5ºVA, so more samples = more noise = more unstable), we'll look at stability in the first 75 ms of fixation (this is the minimum threshold for a fixation). I'll write a script that spits out the different measures for first 75ms of a fixation.

--[[KimMeier | KimMeier]] 10:21, 25 August 2010 (PDT) There was an error in my script!!! (In my defense, it's Gordon's fault for not knowing.) Crazy standard deviations were being generated for fixations that included blinks. I've updated the images below with the new versions.

--[[KimMeier | KimMeier]] 08:21, 24 August 2010 (PDT) One commonality we noticed in the data is that stability kind of follows the same trend as durations. To see if duration and stability were tightly linked, I looked at all fixation durations vs stability. Except I couldn't, because our computers can't handle scattering that many data points. So, here's the data from trialphase 2 for all subjects:

[[images/ASSET-durationVstability.png | width=600px]][[images/ASSET-FixationStabilityHist.png | width=600px]]

--[[KimMeier | KimMeier]] 07:53, 24 August 2010 (PDT) Here's the analyses so far. I used the same method for calculating fixation duration in quarters of the experiment as I did for calculating stability here.
* Fixation stability across the experiment:
* [[images/ASSET-FixationStability-Phase2-AllTrials-4blocks.png | width=600px]]
* Looking at correct and incorrect trials only:
* [[images/ASSET-FixationStability-Phase2-CorrectTrials-4blocks.png | width=600px]][[images/ASSET-FixationStability-Phase2-IncorrectTrials-4blocks.png | width=600px]]
* Now just learners, pre- and post-CP:
* [[images/PrePostFixStability-ASSET-CorrectTrialsPNG.png | width=600px]][[images/PrePostFixStability-ASSET-IncorrectTrialsPNG.png | width=600px]]
* I also have data for feedback phase, here are the pictures:
* [[images/ASSET-FixationStability-Phase4-AllTrials-4blocks.png | width=550px]][[images/ASSET-FixationStability-Phase4-CorrectTrials-4blocks.png | width=550px]][[images/ASSET-FixationStability-Phase4-IncorrectTrials-4blocks.png | width=550px]]


--[[KimMeier | KimMeier]] 07:49, 24 August 2010 (PDT) I feel like this is a separate enough issue that it deserves its own page. We are currently looking to see if fixation stability indicates much in the way of cognitive processing. Currently, we are using the following definition for stability: the standard deviation of the Euclidean distances of the x,y position of the fixation and the x,y positions of the gaze points that comprise the fixation. The JEMR paper talks about the same fixation algorithm we use, so it might be promising. The literature is scant (unless I'm not searching the right terms). There are many papers about microsaccades during covert attentional processes, and visual processing, but not much in the way of cognitive processing. The JEMR paper calls it "fixational eye movements" rather than microsaccades (which is probably a good thing - we're looking at things that might not be true microsaccades). I am kind of interested in running a study designed to look at cognitive load and fixational eye movements..