==Todo==
todo| Mike will make the relevant minor changes |Mike Wood}}
*DUE: April 23rd. 
todo| Proof Mike's Draft|MarkBlair, Michael Fry}}
*DUE: April 26th. 

=== Optimization Sections Old vs New ===

'''Old:'''

We calculated attentional optimization scores for each trial following the formula used in the eye-tracking experiments of Blair, Watson, Walshe, and Maj (2009). First, we measured the total time in which irrelevant and relevant features were visible on each trial. The relevant feature viewing time was then halved in order to correct for the unequal number of dimensions (2 relevant, 1 irrelevant. Finally, we computed the difference between the normalized time spent looking at relevant features and the time spent looking at irrelevant features, and divided the result by their sum. Our measure of attentional optimization thus ranged from -1 (fixating only irrelevant features) to 0 (equal time spent fixating all features) to 1 (fixating only relevant features).

'''New:'''

We calculated attentional optimization scores for each trial following the formula used in the eye-tracking experiments of Blair, Watson, Walshe, and Maj (2009):

      <math>\frac{\frac{t_{rel}}{2} - t_{irrel}}{\frac{t_{rel}}{2} + t_{irrel}}\,</math>

      <math>t_{rel}</math> = total time relevant features were visible
      <math>t_{irrel}</math> = total time irrelevant features were visible

The formula is a formal representation of the intuitive concept of attentional optimization; specifically, comparing the length of time attending to relevant versus irrelevant information. Because the category structure contained two relevant features and one irrelevant feature, <math>t_{rel}</math> was halved for proper weighting. Our measure ranged from -1 (fixating only irrelevant features) to 0 (equal time spent fixating all features) to 1 (fixating only relevant features).


Submitted for Cogsci 2010.
*  Number:  685
*  Title:   The Price is Right: A High Information Access Cost Facilitates Category Learning
*  Authors: Michael Wood, Michael Fry, Mark Blair


--[[User:MarkBlair|MarkBlair]] 12:40, 16 April 2010 (PDT)
Skype meeting between Mike, Michael and Mark to discuss revisions.  
*Changes are all minor
*Mike will make chances

--[[User:MarkBlair|MarkBlair]] 12:40, 16 April 2010 (PDT)
Decision - ACCEPT FOR TALK
Here are the [[HoverReviews]]

===Presubmission===
Submitted for Cogsci 2010.
*  Number:  685
*  Title:   The Price is Right: A High Information Access Cost Facilitates Category Learning
*  Authors: Michael Wood, Michael Fry, Mark Blair

--[[User:MikeWood|MikeWood]] 12:50, 6 February 2010 (PST)Done| Get draft done on Wednesday |MarkBlair, Mike Wood, Michael Fry
--[[User:MikeWood|MikeWood]] 12:50, 6 February 2010 (PST)| Mike will continue to add to the intro  |Mike Wood}}
--[[User:MikeWood|MikeWood]] 12:50, 6 February 2010 (PST)| Mike will reanalyze Exp 1 once data is fine |Mike Wood}}
*No significant results, just a marginal difference in learning rates (p = .08). Not really a good foundation for the experiment. We took it out.
--[[User:MikeWood|MikeWood]] 12:50, 6 February 2010 (PST)| Michael will do the two sections in the GD |Michael Fry}}
--[[User:MikeWood|MikeWood]] 12:50, 6 February 2010 (PST)| find SVN problem and Get Figure script committed|MarkBlair}}

--[[User:MarkBlair|MarkBlair]] 20:01, 3 February 2010 (PST) Mark add Exp 2 Figures|MarkBlair}}
*Made CP X Condition and Opt(110) X Condition graphs using data mike sent over. 
*Got error trying to commit  script and eps versions to the HoverRevamped >FiguresForPCSS folder on the SVN. 
*Email mike pdf versions of the figures. 

--[[User:MarkBlair|MarkBlair]] 20:01, 3 February 2010 (PST) Mark add GD stuff on modelling |MarkBlair}}
*Wrote two paragraphs on modeling stuff. Mike and I went back and forth on a few things, now he is going to clean it up slightly. 

--[[User:Michael|Michael]] 16:15, 2 February 2010 (PST)| Michael will sort out data stuff for exp 1 and missing subject for exp 2 |Michael Fry}}
*Fixed subjects for MouseTrackRaw
*Added CP to MouseTrackRaw using script: addMTCPs()
*Added validity to MouseTrackRaw using script: addMtValid()
*discussed with Mike, for Hover we will just delete 2539 from all analysis

--[[User:MikeWood|MikeWood]] 14:13, 1 February 2010 (PST) Mike - do new optimization thing for Exp 1
*Still no optimization effects but the numbers look a little better.
**Over the course of the experiment, opt for short delay = .410 SD .261, for long delay = .438 SD .279. t(61) = .402, p = .69
**In the first 110 trials, opt for short delay = .317 SD .243, for long delay = .306 SD .245. t(45) = .153, p > .80.


--[[User:MarkBlair|MarkBlair]] 11:27, 1 February 2010 (PST)Had meeting.  Decide on this todo list. 

[[User:MikeWood|MikeWood]] 13:46, 26 January 2010 (PST)
Other analyses
*Did an ANOVA of pre/post cp optimization with delay condition. Only the main effect of stage was significant; no interaction, no effect of delay.
**Stage: F(1,92) = 500.34, p < .001
**Delay: F(1,92) = 1.068, p > .30
**Stage*Delay interaction: F(1,92) < 1.00, p > .70

[[User:MikeWood|MikeWood]] 13:44, 28 September 2009 (PDT)
*Going through old analysis scripts and recommenting, planning SQLified analysis

[[User:MikeWood|MikeWood]] 16:30, 7 September 2009 (PDT)
Wrote a tentative Method section. Not sure how long this is going to be - depends on the journal, I guess?
*Need to work up some figures.

[[User:Marcus|Marcus]] 14:51, 19 August 2009 (PDT)

Uploaded LPs to the HoverExpLvl.
Will now begin trying to replicate the optimization lp analysis.

The problem with previous results: long-delay participants have greater optimization over the entire experiment, but are also faster learners. So short-delay participants have more pre-learning (i.e. low-optimization) trials.  Post-cp differences are not significant. We should probably look at the lp stuff to see if there are any differences using this sharper method.

Also, we should think about ways to incorporate Hover data into a feedback paper.

At lunch Mike, Mark & I talked about possible other kinds of cost than delay.  We came up with - motor (you have to keep clicking vs just once), emotional (features are positive/negative valence), discriminability (the two feature values are near or far on some continuous dimension), and pretend money/health/whatever, in a video-game like setting.

--[[User:MarkBlair|MarkBlair]] 08:44, 19 August 2009 (PDT)
* Sent results to Jonathan Nelson and got this reply
**hi Mark,

That's really interesting.  So the long delay could assist subjects by
either (1) focusing their attention on relevant features, and/or (2)
somehow influencing processing/memory/etc per se?

Could it be possible to somehow guide additional subjects to either
view only the most useful features, or to view all the features?  It
seems that this (while orthogonally varying the delay) might start to
tease apart what is responsible for the effects.

I have wondered about the relationship between number of trials and
learning time.  I haven't analyzed this in my data.  I have speculated
that some subjects who learn in less total trials may spend more time
on average in each trial.

For the Neurocomputing paper, we assumed that subjects learn just as
much from a particular stimulus feature/dimension, no matter how long
or short they view it, and no matter how many other features they
view.  The imposition of additional costs (such as your delay, or
charging subjects money to view a feature) would seem to be important,
in environments where those costs exist.  The Neurocomputing paper
version of the model could be tweaked to reflect higher fixation
costs, but this would just *slow* learning, which could be exactly
wrong in your case.  It would be interesting to have a model that
presumes
-greater learning on dimensions that are fixated longer,
-greater learning on trials where subjects take more time, and perhaps
-greater learning when the cost to fixate is higher, or there are
fewer irrelevant features.
We didn't actually have data that would tell us how long subjects
fixated particular dimensions, as I recall, but only which dimensions
they fixated in a particular trial.  I think our learning rate
parameter could be adapted to model these effects.

As an aside, when testing various probabilistic learning environments
on myself, I have found that it can take remarkably long to learn when
a dimension is irrelevant." 

--[[User:MarkBlair|MarkBlair]] 14:23, 17 August 2009 (PDT)
* Will put up more details from analysis tomorrow. 
* One correction from below: Delay subjects do NOT fixate longer (once non-learners are removed). 

--[[User:Michael|Michael]] 14:55, 12 August 2009 (PDT)
*Lots of analysis done
*Significant findings:
**Subjects in Delay fixate much longer than no delay
**Subjects in Delay optimize better over course of entire experiment
**Subjects in delay reach CP faster
**There is a significant correlation between total time spent on a trial and criterion point
*All calls recorded in a hover analysis file Mark has

--[[User:Michael|Michael]] 11:43, 12 August 2009 (PDT)
*I've written my own experiment lvl file called CalcFuncRelevance (as the only thing needed on the ExpLvl is the functional relevance of the features)
*I've also written my own map Location2FuncRel (for hover only, based on the ExpLvl i've generated)
*For the ExpLvl i've also uploaded a CP column (using the findCPs.m script, with a criterion of 24), and the delay condition of each subject
*I've written my own trialLvl for hover as well (as the levelizeTable didn't work for hover data) labeled as HoverTrialLvl.m
*And i've written a script to generate optimization data to be analyzed know as HoverOptStats.m
**''Note:'' all of these files are in my personal folder SVN\Individuals\Michael\Hover


--[[User:Michael|Michael]] 14:47, 28 July 2009 (PDT)
*Emailed marcus for the eyetrack3 functional relevance code

--[[User:Michael|Michael]] 13:40, 27 July 2009 (PDT)
*Text of new hover data including all feedback is ready
*Only needs functional relevance and the chart is finished.

--[[User:Michael|Michael]] 14:54, 17 July 2009 (PDT)
*Mike reviewed code yesterday
*Added a 'total duration of feedback' column into output
*Feedback seems to be ready to go upload
*Still need a functional relevance column added mind you,

--[[User:Michael|Michael]] 12:58, 2 July 2009 (PDT)
*Working on the hover feedback code, having some troubles

--[[User:Michael|Michael]] 15:07, 24 June 2009 (PDT)
*Hover data for phase=0 (learning, not feedback) is now up on the PMA
*Need to have functional relevance column added
*Need to add feedback data and functional relevance