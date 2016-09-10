Welcome to the Feedback2 Log.  This is a continuation of the [[FeedbackLog]], but this one focuses specifically on material for our Cog Sci 2010 presentation and subsequent paper. (It's now well over a year since the Cog Sci presentation and I still haven't gotten a paper out, so this log is meant to cover that.

Log Manager: Marcus

==Last Week==
--[[Jeff | Jeff]] 13:42, 11 November 2011
*read Feedback paper, sent in articles, one set without eyetracking, the other with
* created new feedback lit review page where I can post analysis of the above articles

[[MarkBlair | MarkBlair]] 13:11, 31 October 2011 (PDT)--
*Met with Derek Bingham, and Carl Schwartz from Stats. Their main suggestion was to treat all the predictors separately (incorrect button, correct button) and to use log durations. 
*Met with Marcus to do the preliminary analyses.  All of these seem straightforward to do, and our tests were encouraging. 


==This Week==
{{todo | get the correct data (log transformed, up to date with Kim's changes) prepared to do analyses | Marcus Watson}} 
{{todo | read the CogSci feedback paper | Jeffry Arnold, MarkBlair}}
{{todo | find anything published on Feedback that might be interesting to us | Jeffry Arnold}}
--[[Jeff | Jeff]] 23:18, 20 November 2011 (PST)
- New Feedback Lit section was created and first review posted, still learning how to edit the wiki so bear with me as i learn to format<br>
==Two Weeks==
*Compile the findings. 
*Add new references. 
*Begin to outline the paper


==Log==
[[Marcus | Marcus]] 21:31, 25 January 2012 (PST)

OK, one more sort of conceptual posting here and I think we're off to the races. We have (tentatively) decided to make the FB paper a comparative study looking at the role of visual attention during FB on a whole bunch of visual categorization tasks. If we find patterns that hold across multiple experiments, this strengthens our claims a great deal. Of course if we don't... well, then we reconsider things.

Predictions: I've realized I have five basic predictions about the relationship between attention to early FB (i.e. before the subject has learned anything much) and performance. These all take the form of "variable x is positively/negatively correlated with performance on correct/incorrect/all trials, in decision/FB/both phases". 

Predictions:
1) Fixations to the correct category label (correct button in our studies) positively predicts performance on all trials, only during the FB phase.
2) Fixations to the incorrect category label (incorrect button) negatively predict performance, only on incorrect trials (by definition), and only during the FB phase.
3) Fixations to the stimulus features positively predict performance on all trials during both the FB and decision phases.
4) Fixations to the irrelevant buttons don't predict performance at all.
5) Fixations to other parts of the screen don't predict performance at all.

The principle to test this is relatively simple. For each prediction, you take the data broken down to the finest levels possible, use the data to predict accuracy/CP, and see if there are any beta weights close to 0. For those variables that do seem to matter, you see if you can combine them at a higher level and still predict the same amount of performance.

So, for prediction 1, take fixation counts (or durations) broken down into phase 3 vs phase 4 (decision vs feedback phase) and correct vs incorrect trials (so 2x2=4 variables in total). If the prediction is correct neither of the decision phase variables should contribute to the overall model, and their beta weights should be tiny, but both the FB phase variables should matter. Then you would compare the variance explained by a model using both the correct and incorrect FB phase variables to a model collapsing across accuracy to produce a single FB phase variable, and you should find that the latter explains just as much variance as the former.

So the specific model comparisons necessary:
1) Basic variables = fixation counts/durations to the correct category label (correct button).
Acc/CP ~ FBCorr + FBInc + DecisionCorr + DecisionInc (prediction - last two variables don't matter)
Then 
Acc/CP ~ FBCorr + FBInc
vs
Acc/CP ~ FBAll
(prediction - univariate model is no worse than the bivariate one)

2) fixation counts/durations to the incorrect category label / error signal (incorrect button)
Acc/CP ~ FBInc + DecisionInc (prediction - only FBInc matters)

3) fixation counts/durations to the stimulus features
Acc/CP ~ FBCorr + FBInc + DecisionCorr + DecisionInc (prediction - all variables matter)
If this is true, see if the following models predict less variance
Acc/CP ~ FBAll + DecisionAll (testing if accuracy differences matter)
Acc/CP ~ CorrAll + IncAll (testing if decision/FB difference matter)
Acc/CP ~ All (single variable collapsing across both accuracy and phase. Prediction - this final one is as good as the 4-variable model)

4/5) Neither 4 variable model is predictive at all.

This would work for ASSET and ORIS, but various other experiments have other FB styles so some predictions would have to be modified accordingly. At any rate, this gives me a clearer path for testing models. Will try to have ASSET done for next week.


[[Marcus | Marcus]] 14:46, 8 December 2011 (PST)
After playing around with the data... it seems that the critical variables (at least when we're thinking about counts) include fixations to the incorrect button during FB (obviously, only on incorrect trials), fixations to the correct button during FB (but correct/incorrect doesn't seem to matter), fixations to stim features during FB (stronger on incorrect than on correct trials) and fixations to stim features during the decision, possibly only on incorrect trials. I'm thinking I've simply got the wrong variables encoded, or maybe I need to make some more (grouping across correct/incorrect, etc). I'm still going to hack at this for a while but I need to go invigilate. Note that models using these can predict ~12% of the variance in accuracy, which is nothing to sneeze at, but not exactly jump up and down stuff.


[[Marcus | Marcus]] 10:16, 8 December 2011 (PST)

No point posting the plots until stuff is a bit straighter in my head.

What are we trying to determine? Basically, whether eye movement behaviour in early trials is predictive of learning success, and if so, what aspects of this behavior are predictive. There are several classes of eye movements we need to consider independently, however. First, the difference between Durations and Counts - all the analyses should be independently done for both. Second, eye movements occur within Decision and Feedback phases of the trial - these should not be analyzed separately, as we want to see if one of them makes contribution over and above the other. Third, eye movements to buttons vs features. This breaks down the stimulus in terms of physical characteristics (i.e. all the buttons are similar in shape even though they convey radically different information). There are no buttons during the decision phase (although I suppose we could include the actual response selection phase). Fourth, within buttons you have movements to the Correct Label, the Error Signal, and two Irrelevant buttons. Fifth, you have eye movements during correct trials and incorrect trials.

Somehow, we need to throw all this stuff into a coherent set of analyses. The trouble is that the classes overlap. So here's what I think we do. We get each variable defined as precisely as can be - e.g. you get Counts and Durations to the Correct Label on both Correct and Incorrect trials and during both Decision and FB phases. That's 8 variables right there, and you need the same amount for Irrelevant Buttons, Error Signals, and Stimulus Features - so you end up with more than 30 variables, I think. Then we do two things. First, raw correlations of each of these with accuracy. Second, a multiple regression looking at all of them as predictors of accuracy (allowing interactions? I dunno). (Actually this will be two regressions, one for counts and one for durations.) Then you eliminate chunks of the variables from the multiple regression and see if there's any difference. So, you can drop, e.g., all the variables involving Features and all the variables involving Buttons, and see if dropping any of them changes the amount of variance predicted. And do the same for correct/incorrect trials, for Decision vs FB phases, and for the different types of buttons. There's an order here that makes sense, I'm sure, but I can't quite figure out what it is. The trouble is you have to drill down into each of these classes but somehow control the error - this is the sort of thing that ANOVA does but this ain't an ANOVA so my brain gets muddled. I'm going to try and make this make more sense to me. Ugh.

Oh - one more thing. There are a few predictions here about what shouldn't matter. First, correct/incorrect shouldn't make any difference during Decision phase, since you don't have any information about accuracy. Second, irrelevant buttons shouldn't make a contribution, or they should be inversely correlated with accuracy. Third, button type shouldn't make a difference during response selection (since the buttons aren't any different). These can act as checks on the analyses - if any of these are not true then we're probably doing something wrong, or we're finding something very interesting.


[[Marcus | Marcus]] 12:00, 7 December 2011 (PST)

I got all the correct data a couple of weeks ago and have run a few analyses. It seems to me there is a coherent story to tell, but I'm not 100% sure what it is any longer. I'm about to post various plots which show what I'm talking about.

[[Marcus | Marcus]] 14:43, 6 October 2011 (PDT)
OK, we are going to make a concerted effort to actually make this thing happen. Mark is talking to someone on Friday about how to solve our main analysis issue: including some form of repeated-measures in a regression analysis where some of the predictors (like overall accuracy or CP) are continuous and others (like trial accuracy or AOI) are categorical. Marcus is going to pull out new data, since in the past year there have been plenty of changes to the SQL tables. Then we analyze, then wealth!



[[Marcus | Marcus]] 14:21, 26 August 2010 (PDT)

Findings, part 2...

About learning speed (correlations of learners eye behaviour vs cp)

# There is no relationship between fixation durations to stim features on phases 2 or 4 and learning speed
# Mean # of fixations to stim features on phase 2 is very slightly predictive of learning speed starting from trials 1:7 (r = -.16, p = .04).  This is consistent until trials 1:20 (I haven't tested further).
# Mean # of fixations to stim features on phase 4 is slightly predictive from trials 1:4, but stops being predictive by 1:19, and isn't thereafter.  I'm not really sure what that means.
# Fixation durations to stim features on phases 2 or 4 doesn't seem to matter at all to learning speed.
# Fixation counts and durations to the buttons on phase 4 doesn't seem to matter at all to learning speed.

Note again: this isn't separating trials by correct/incorrect or features/buttons according to relevance.  That has proved to be important in the past, and is our NEXT EXCITING STEP!!!

Basic summary: fixating more to stim features is correlated with learning speed, but this is more a phase 2 thing than a phase 4 thing.  Not sure at all what that phase 4 thing means.



[[Marcus | Marcus]] 13:33, 26 August 2010 (PDT)

Findings to (potentially) report in paper, part 1...

About learning success (t-tests of subjects with cp vs no cp):
# Number of Fixations to stim features on phase 4 on trial 1 are marginally predictive (t=1.93,p=.0543)
# Mean # of Fixations to stim features on phase 4 on trials 1:2, 1:3, [...], 1:10 are predictive (all ps <.01).
# Mean # of Fixations to stim features on phase 2 are not significant until we get up to trials 1:5 (but 1:6,1:7 [...] 1:10, they are significant, and the t-values are slightly higher than fixes to phase 4)
SO: # of fixations matters.  Right at the start of the experiment, this is only true of fixation to feedback, not of fixations during categorization decision

Similarly...
# Fixation durations to stim features on phase 4 on trial 1 is significant (t = 1.99, p = .047)
# Fixation durations to stim features on phase 4 on trials 1:2, 1:3, [...], 1:10 are all significant or marginally significant (all ps <.05 except for 1:8 and 1:9, when it is .06 and .05, respectively)
# Fixation durations to stim features on phase 2 are not significant at any point during the first 10 trials.

However...

# Number of fixations to buttons is not significant during the first 10 trials, and shows no sign of being so
# Fixation durations to buttons is not significant during the first 10 trials, but is marginal for 1:8 and above.  It is reliably significant after trials 1:13

Note: all of the above is not separating by correct/incorrect, or the relevance of the features or buttons that are being fixated.
Furthermore, all of the above is being done on grouped trials (e.g. the mean across trials 1:10), but the results actually suggest I should be looking at individual trials (e.g. trials 1:10 separately). However the basic flavor of the finding is pretty clear.


Basic summary: Fixation counts and durations are important predictors of learning success, right from the beginning of the experiment. This is particularly true of FB, as opposed to categorization decisions.  

So, the way you attend to feedback is an important aspect of your learning.
 



[[Marcus | Marcus]] 12:43, 29 July 2010 (PDT)

THINGS MARCUS WANTS TO KNOW:
I've basically got two things I want to answer, which are the next steps in my analyses.

First, what are the probabilities of fixating different things at different times?  The different possible fixation types here are: 

1: F1

2: other relevant feature

3: irrelevant feature

4: correct button

5: incorrect button

6: other button

0: other


What I want to do is just get probabilities for each of these.  How likely are they to be:

1st fixation?

1st fixation after fixating 4?

1st fixation after fixating 5?

Of course we can then break these down into correct/incorrect, pre/post cp, etc etc etc.  But the general idea is to look at this kind of sequence information.  (Edit) I actually just started coding this, and realized that I might as well get the probabilities of any of the types of occurring after any of the types - e.g. how likely are you to fixate an irrelevant feature immediately after fixating F1, the other relevant feature, the same irrelevant feature, etc...



Second thing is to look at the effect of X on accuracy.  X is some kind of fixation behavior during feedback - it could be optimization, it could be ratio correct/incorrect buttons, it could be number of fixations, it could be something stemming from the above analysis.  I want to be able to compare this to

a: Accuracy on current trial

b: Accuracy on next trial

c: Accuracy on next trial with same category

d: Accuracy on next trial with same stimulus

In order to do this sensibly, however, I would have to also account for at least three things:

1: The number of trials between this trial and the trial whose accuracy I'm considering (doesn't apply to a or b)

2: The trial number of the trial whose accuracy I'm considering

3: Y, where Y is the same measure of fixation behaviour as X, but applied to phase 2 instead of phase 1.

The idea is to do multiple regressions using 1, 2 and 3 to predict Accuracy on trials a-d.  Then we use the residuals of that, and get the correlation between X and those residuals.  If there is anything there, we have a unique effect of feedback eye movements on learning.  Which would be really cool.



[[Marcus | Marcus]] 16:33, 21 July 2010 (PDT)

Next?  I think the next thing Mark is doing is to find some way of looking at the relationship between phase 4 optimization and next trial accuracy (or next trial of same cat or same stim).  I'm thinking I should look at: on trials with more than 2 fixations to the correct button, what do people do in the middle?

Oh, and Mark was saying I should eliminate random responders from the analyses below - this is true.



[[Marcus | Marcus]] 16:28, 21 July 2010 (PDT)

OK, I'm not sure my brain is working properly, but I did my first stats for this paper and they look good. I calculated the difference between # of fixations to correct and incorrect buttons, and took the mean over the first five trials.  They are nicely different for learners and nonlearners: .71 and .26, respectively, and the t-test has t = 2.8, p = .005.

Doing it on the first trial alone is marginally significant (p = .08). 

This is not simply based on more fixations to the correct buttons, as that doesn't differ between groups (p = .33).  However it could be due to the nonlearners looking more at the incorrect button, as there is a difference there (nonlearner mean = 1.24, learner mean = .98, t = -2.5, p = .01). But I don't think it is, as neither fixations to correct or incorrect buttons differ between groups across the first 20 trials (ps of .19 and .25, respectively), but the difference between the two does differ (t = 3, p = .002).  Woohoo!

At any rate, I think we have a straightforward finding here, similar in spirit to our 2008 paper's main finding, but one that specifically focusses on eye-tracking.

Sadly, there is no relationship between this difference and CP within the learners. I checked for the average over the first 10 and 20 trials as well.  Nothing, and looking at the scatters not even much of a hint , although the correlation is always negative.



[[Marcus | Marcus]] 15:39, 21 July 2010 (PDT)

I just updated the files in my thing below to use the new fixation data and to be normalized...


--[[MarkBlair | MarkBlair]] 14:11, 20 July 2010 (PDT)
* Here is the histogram for correlations between Opt2 and Opt4.  What I see is that it is definitely positive (mean is .34). This means that attentional allocations are not complimentary from phase 2 to phase 4, but instead are duplications. 
This is first 200 and All trials, not just inc or corr. 

[[images/CorrelationBetweenOptPhase2andOptPhase4.png]]

I'm lagging on doing the logistic regression to see if opt4 predicts next trial accuracy. I'm not sure how to get a pval, yet. 


[[Marcus | Marcus]] 14:53, 19 July 2010 (PDT)

Ha - Mark's going to kill me because of the non-normalized axes on those things below.  Sorry.  Will change - have done so now.

[[Marcus | Marcus]] 14:42, 19 July 2010 (PDT)

Pretty pictures to start things off!

To produce these, I used the call 

[learnerButtons100Cor, nonlearnerButtons100Cor, learnerFeats100Cor, nonlearnerFeats100Cor,learnerButtons100Inc, nonlearnerButtons100Inc, learnerFeats100Inc, nonlearnerFeats100Inc] = FeedbackFirst100AccuracyAndLearningPlots;

This produced the graphs contained here: 
[[images/Asset_Learner_Vs_Nonlearner_Phase_4.zip]]  

The highlights are the differences between two graphs, where it looks like right at the start of the experiment, and for a significant amount of time afterwards, learners are paying more attention to the correct category label on incorrect trials than nonlearners.  And here those two graphs are....



[[images/Asset_Learner_Buttons_Incorrect.jpg]]

[[images/Asset_Nonlearner_Buttons_Incorrect.jpg]]