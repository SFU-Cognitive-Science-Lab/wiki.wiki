* Back to [[Optimization]]
--[[User:MarkBlair|MarkBlair]] 11:01, 11 June 2009 (PDT)
* This was finally accepted for publication and is now in press. We rule. Check the publications page for the final version. 

--[[User:MarkBlair|MarkBlair]] 22:24, 18 January 2009 (PST) 
* We submitted this once, got decent reviews and have resubmitted (on Jan 11t, 2009). 

--[[User:KimMeier|KimMeier]] 17:41, 5 August 2008 (PDT)
* Making a folder of all articles we cite in the paper. From the draft of the paper I have created [[Optimization_References]] - to keep track of what I have and don't have, and the citations are (for the most part) typed out in full on this page for reference.
** Created a folder of all the PDFs of the articles cited in the optimization paper. [[Optimization References|Here]].

[[User:Marcus|Marcus]] 13:07, 31 July 2008 (PDT)
*The first draft of the paper is done!
*Fixed the bug described below, but we didn't end up using the information in the paper anyways.
**It turns out the bug was not what I thought it was - there are people who only have 3 correct trials prior to learning points.  But post-learning point stuff was buggy in a different way.  Fixed it.
*Added a bit on the mean number of trials between the first and last lp (51).  

[[User:Marcus|Marcus]] 14:51, 28 July 2008 (PDT)
*There was a kind of unusual aspect of optimizaee around all LPs, which showed a dip in optimization on the trial immediately before the LP.  We thought this might just be because that trial was guaranteed to be incorrect, but that does not appear to be the reason.  I checked the pre-LP optimization on all correct and incorrect trials for all learners, and the average was, respectively, -0.0534 and -0.1127.  If this is true, then this suggests that the dip just prior to the LP might actually be something interesting - perhaps subjects are looking at the irrelevant feature carefully and kind of figuring out that it is irrelevant.
* The call was 
>> [data binned] = Gnarls('Eyetrack2', @SelectLearnerSubjects, {}, @SelectAllLPs, {1,1}, @OptimizationExtractor, {2}, @ExcludeNone, {}, @BintoLowest, {})
*The argument for @SelectAllLPs as {1,1} looks at all correct trials, changing it to {1,0} looks at incorrect trials.
*I am concerned that there may be a bug here, however.  Looking at the post-LP trials, everything looks all screwed up - there are a huge pile of NaNs, which shouldn't be possible.  And there don't seem to be enough accurate pre-LP trials - only 3 bins, which means someone only got 3 correct prior to learning.  
*Yup - there's a bug.  The one with only 3 correct prior to learning is 1022, and he has piles more than that.  Booo...

--[[User:Marcus|Marcus]] 13:43, 10 July 2008 (PDT)
*Got the pre and post LP accuracies.  The call was:
**[data binned] = Gnarls('Eyetrack3', @SelectAllSubjects, {}, @SelectAllLPs, {2}, @AccExtractor, {}, @ExcludeNone, {}, @NoBin, {})
**(you can change @SelectAllSubjects to either @SelectAllLearnerSubjects or @SelectAllNonlearnerSubjects
**The argument for SelectAllLPs is either 1 or 2.  1 is pre-LP trials, 2 is post.  
*For all subjects, the pre-LP average acc is 0.314736915 and the post-LP is 0.921608241.
*Learners pre = 0.291522711, post = 0.978977095
*Nonlearners pre = 0.357296291, post = 0.816432008
**Note that this suggests that learning points are not as good a measure of sudden learning for non-learners as they are for learners.  This may be something to keep in mind for the future.

--[[User:Marcus|Marcus]] 12:38, 10 July 2008 (PDT)
*Spent three days debugging the AnalyzeAroundAllLPs results, then Gordon pointed out to me that there was nothing wrong with them.  Argh.
*So here is the current state of affairs:
**We have decided to leave ET2 out of the optimization paper.  At least six of the 18 subjects - 1404,1411,1412,1416,1430,1431 - have very weird attentional allocations, so weird that Gordon and I spent a month trying to find out where the bug was in our analysis scripts.  It turns out they're just weird.  It is true that 70% of the subjects still optimize, but we have no idea what is up with those six subjects and we felt it weakens the paper.  So we are trying to find some testable hypothesis for why ET2's structure makes it more likely to get weird attentional learning, and if we get one we can run another study on it.
**We have decided to use the proportion-of-time-spent-looking-at-relevant-features measure of optimization rather than the ignoring-irrelevant-features measure.  ET3 gets good results with either, and the proportional one seems closer to what we mean by optimization.  Also, the proportional one gets good results for the sudden changes at LPs.
**There are two graphs in the paper:
***Post-criterion optimization, showing a slow and steady increase of about 20% post-CP.
***Optimization around LPs, showing a sudden jump of about 20% from the trial immediately prior to a learning point to the trial immediately after it.
***The scripts used to generate these results:
****For the post-criterion optimization, Gnarly is called with:
****[data binned] = Gnarls('Eyetrack3', @SelectLearnerSubjects, {}, @SelectCP, {2}, @OptimizationExtractor, {2}, @ExcludeNone, {}, @BinTo, {4})
****For the jump around LPs, the call is:
****[sCats, mSubjectData]=AnalyzeAroundAllLPs('Eyetrack3', '@OptimizationExtractor', 6, 2)
*****VERY IMPORTANT: the AnalyzeAroundAllLPs script is kind of screwed up, the mSubjectData output, when meaned, gives the correct result, but the actual graph put out by the script is not correct - it averages things in the wrong order.
*****We use six trials before and after each learning point because that is the minimum number of trials for which all learners had at least one learning point with that many trials before it.

*Current plan is to work on the paper over the next week.  Very little else in the way of results needs to be produced, currently the only thing I have on my list is to find out the average accuracy on each category pre and post LP.

--[[User:MarkBlair|MarkBlair]] 09:04, 8 July 2008 (PDT)
* Ran stats in SPSS for relevance and for jump between pre and post learning point. Will post output shortly. 


--[[User:MarkBlair|MarkBlair]] 07:29, 4 July 2008 (PDT)
*Currently we (Marcus) is going to produce graphs using both the ignoring-irrelevant-dimensions measure and the proportion-of-time-spent-looking-at-relevant-features measure. For each measure we are going to do learning points and post criterion. Then we can see what we have and finish writing the paper. 


--[[User:MarkBlair|MarkBlair]] 07:24, 4 July 2008 (PDT)
*We have been working on turning the "optimization without error" result into a paper. Analyses have gone slowly. The have been several coding errors and several more cases of weirdness that turned out NOT to be errors at all.


'''June 24, 2008, Gordon Pang'''
* Spent a lot of time in checking the validity of CorrectRegion. The reason for this is because using the CorrectRegion number, we are getting subjects that has trials in which relevant trials were ignored post criterion and the subject still getting the trial correct. It turns out that CorrectRegion is correct and the data is what have analyzed. We are 99% sure of this. The next step is to find out why these subjects have such weird fixations.

'''Unknown Date, Marcus Watson'''
*We are having a serious problem understanding the data we are getting using a new measure of optimization.  After about ten or twelve attempts to debug the script, we were pretty sure that the problem lies in the way we are coding the functional relevance of feature locations.  But after going through the original Eprime code for Eyetrack 2 and 3 that does not appear to be the case.  
There is a column called CorrectRegion in the SQL databases that indicates the functional value of feature locations in the order top-right, top-left, bottom (i.e. anticlockwise starting from the top right).  So 312 would mean that feature 1 is top-left, feature 2 is at the bottom, and feature 3 is top-right.  Or at least this is what it ought to mean, but who knows?
We are still getting crazy results, including finding cases in Eyetrack 2 where subjects' optimization on a trial is -1 (i.e. they are not looking at all at the diagnostic regions) but are still getting the correct answers.  The next step in debugging is to write some code to see how often this is happening.