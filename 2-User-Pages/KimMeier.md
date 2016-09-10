=== Learning about probabilities ===
I am learning math. I don't know where else to put this. Notes here for my brain when I need to relearn this in a month. Following Nelson's (2005) example of alien gloms and fizos (Appendix A).
* Aliens: can be a glom or a fizo. More gloms. These are two categories, with two binary features: wearing a hula hoop (or not); drinking tea (or not). Not perfectly diagnostic.
* 1:1: Can be A1 through B2 equally (.25). These are four categories, with three binary features: F1, F2, F3. Perfectly diagnostic.
* 5:1: As above but not equal (5:1..).

'''Probabilities.''' From Nelson: "These parameters are listed here, together with specific example values: the prior probability that an individual creature is a glom, P(glom) = .7, and four feature probabilities, P(hulaWorn  | glom) = .1, P(hulaWorn  | fizo) = .9, P(drinksTea  | glom) = .3, and P(drinksTea  |  fizo) = .5."

'''Prior probabilities:''' Only one is given in the alien example as the second can be inferred. There are four cats in ET3 so need to include more. These differ between 1:1 and 5:1. The assumption is that A is the common category in 5:1.

 p(glom) = .7     p(A1) = 6/24 = .25     p(A1) = 10/24 = .4167
                  p(A2) = .25            p(A2) = .4167
 p(fizo) = .3     p(B1) = .25            p(B1) = 2/24 = .0833
                  p(B2) = .25            p(B2) = .0833

'''Feature probabilities:''' There are 2 cats X 2 features in the alien example = 4 feature probabilities. There are 4 cats X 3 features in the ET3 structure = 12 feature probabilities. When I refer to F1, I mean F1 = 1. Otherwise, F1 = 0. These do NOT differ between 1:1 and 5:1.

 P(hulaWorn | glom) = .1          P(F1 | A1) = 0      P(F2 | A1) = 0      P(F3 | A1) = .5
 P(hulaWorn | fizo) = .9          P(F1 | A2) = 0      P(F2 | A2) = 1      P(F3 | A2) = .5
 P(drinksTea | glom) = .3         P(F1 | B1) = 1      P(F2 | B1) = .5     P(F3 | B1) = 0
 P(drinksTea  | fizo) = .5         P(F1 | B2) = 1      P(F2 | B2) = .5     P(F3 | B2) = 1

'''Law of total probability:''' Here I try to understand how to apply law of total probability to ET3.

 P(hulaWorn) = [P(hulaWorn | glom) x P(glom)] + [P(hulaWorn | fizo) x P(fizo)] 
             = [.1 x .7] + [.9 x .3] 
             = .34
In other words, the total probability of wearing a hula is .34.

Not given, but being actively learned by myself:
 P(drinksTea) = [.3 x .7] + [.5 x .3] = .21 + .15 = .36 -- oh wow, it is so obvious why once I write it out by myself.

Okay, for 1:1 condition (I know it's a simple weighting, really, and that total likelihood of each occurring is 50% since we have equal presentation of these binary features and simply looking at the structure will tell you this, but brute and annoying repetition will train my brain to remember this):

 P(F1) = [P(F1 | A1) x P(A1)] + [P(F1 | A2) x P(A2)] + [P(F1 | B1) x P(B1)] + [P(F1 | B2) x P(B2)] 
       = [0 x .25]  +  [0 x .25]  +  [1 x .25]  +  [1 x .25]
       = 0 + 0 + .25 + .25
       = .5 (makes sense)

 P(F2) = [P(F2 | A1) x P(A1)] + [P(F2 | A2) x P(A2)] + [P(F2 | B1) x P(B1)] + [P(F2 | B2) x P(B2)] 
       = [0 x .25]  +  [1 x .25]  +  [.5 x .25]  +  [.5 x .25]
       = 0 + .25 + .125 + .125
       = .5 (yep, makes sense again!)

 P(F3) = [P(F3 | A1) x P(A1)] + [P(F3 | A2) x P(A2)] + [P(F3 | B1) x P(B1)] + [P(F3 | B2) x P(B2)] 
       = [.5 x .25]  +  [.5 x .25]  +  [0 x .25]  +  [1 x .25]
       = .125 + .125 + 0 + .25
       = .5 (wow)

Now, for 5:1 condition (under the assumption that A is the common category)
 P(F1) = [P(F1 | A1) x P(A1)] + [P(F1 | A2) x P(A2)] + [P(F1 | B1) x P(B1)] + [P(F1 | B2) x P(B2)] 
       = [0 x .4167]  +  [0 x .4167]  +  [1 x .0833]  +  [1 x .0833]
       = 0 + 0 + .0833 + .0833
       = 0.1666

 P(F2) = [P(F2 | A1) x P(A1)] + [P(F2 | A2) x P(A2)] + [P(F2 | B1) x P(B1)] + [P(F2 | B2) x P(B2)] 
       = [0 x .4167]  +  [1 x .4167]  +  [.5 x .0833]  +  [.5 x .0833]
       = 0 + .4167 + .0833
       = .5

 P(F3) = [P(F3 | A1) x P(A1)] + [P(F3 | A2) x P(A2)] + [P(F3 | B1) x P(B1)] + [P(F3 | B2) x P(B2)] 
       = [.5 x .4167]  +  [.5 x .4167]  +  [0 x .0833]  +  [1 x .0833]
       = .4167 + 0 + .0833
       = .5

What we've done is change the probability of F1 = 1. Usually, it isn't. The other features show up with same frequency in both conditions, clearly.

'''Usefulness of a query.''' The usefulness of querying hulahoop status can be calculated with this formula:
 usefulness(queryHula) = [P(hulaWorn) x usefulness(hulaWorn)] + [P(hulaNotWorn) x usefulness(hulaNotWorn)]
So in ET3 we might ask, say, how useful is it to query the F1 location. (recall F1 above means F1=1; I am specifying ~F1 for when F1 = 0, as in, the hula is not worn).
 usefulness(lookF1) = [P(F1) x usefulness(F1) + [P(~F1) x usefulness(~F1)]
Now, this will all depend on stuff. Nelson goes through diagnosticity, log10 diagnosticity, information gain, KL distance, probability gain, and impact. He gives equations, and I'm going to work through them. I am interested in probability gain, but I am doing all of them. (to learn math.)

'''Probability of a category given a feature.''' One other thing. For some of these calculations I need to know P(cat | feature). The probability that something is a glom, given it is wearing a hula hoop:

 P(glom | hulaWorn) = [P(hulaWorn | glom) x P(glom)] / P(hulaWorn) = [.1 x .7] / .34 = .21

So I already know that if you have F1=1 you're definitely not in A cats, and if F1=0 you're definitely not in B cats, but I am going to repeat this over and over and over until I don't have to look at the formula. here is the math with the formula

 P(cat | feat) = [P(feat | cat) x P(cat)] / P(feat) 

 Probability of A1, given F1 is 1
 P(A1 | F1)      1:1 = [0 x .25] / .5               5:1 = [0 x .4167] / .1666
                   = 0 / .5                           = 0 / .1666
                   = 0                                = 0
 
 Probability of A1, given F1 is 0
 P(A1 | ~F1)     1:1 = [1 x .25] / .5               5:1 = [1 x .4167] / .8334
                   = .25 / .5                         = .4167 / .8334
                   = .5                               = .5
 
 Probability of A2, given F1 is 1
 P(A2 | F1)      1:1 = [0 x .25] / .5               5:1 = [0 x .4167] / .1666
                   = 0                                = 0
 
 Probability of A2, given F1 is 0
 P(A2 | ~F1)     1:1 = [1 x .25] / .5               5:1 = [1 x .4167] / .8334
                   = .5                               = .5
 P(B1 | F1) = .5
 P(B1 | ~F1) = 0
 P(B2 | F1) = .5
 P(B2 | ~F1) = 0
 
 P(A1 | F2) = 0

 P(A1 | ~F2)     1:1 = [1 x .25] / .5               5:1 = [1 x .4167] / .5
                   = .5                               = .8334 
 P(A2 | F2)      1:1 = .5                           5:1 = .8334
 P(A2 | ~F2) = 0
 
 P(B1 | F2)      1:1 = .25                          5:1 = .0833
 P(B1 | ~F2) same as above
 P(B2 | F2) same as above
 P(B2 | ~F2) same as above
 
 P(A1 | F3)      1:1 = .25                          5:1 = .4167
 P(A1 | ~F3) same as above
 P(A2 | F3) same as above
 P(A2 | ~F3) same as above
 P(B1 | F3) = 0
 P(B1 | ~F3)     1:1 = .5                           5:1 = .04165
 P(B2 | F3) same as above
 P(B2 | ~F3) = 0
Yay

'''Probability Gain.''' Hula example:
 probabilityGain(hulaWorn) = max[P(fizo | hulaWorn), P(glom | hulaWorn)] - max[P(glom), P(fizo)]
                           = max[.794, .21] - max[.7, .3] = .794 - .7 = .094
The issue I am confused with is how to make this a four-category case.

===Summer 2010 Log===
* Because ORIS is over, I'm logging my daily tasks again. (Before today you could pretty much assume I worked on ORIS all day every day)

'''Aug 23'''
* Start 700
* Beginning with feature value decoder script.

'''Aug 18'''
* Start 645 End 400
* Found more papers about gaze and strategy but have not read them all yet. Looked at optimization and probabilities after correct and incorrect post-cp trials for 5to1. Talked to Marcus and Mark about ORIS and ASSET - for ORIS, going to look for a new ET finding, for ASSET - need to change featurevalues on triallvl, then calculate error statistics. Also going to look at SDs for fixations for asset.


'''Aug 17'''
* Start 645 End 330
* Mostly read papers today: Nelson paper and papers going up on lit review about strategies and eye movements.

'''Aug 16'''
* Start 645 End 400
* Forgot to log the other days (12 and 13), worked my regular hours, put info up on [[Eyetrack Replication]] for 5to1, Hover both conditions. Made a few extra graphs too. Yesterday ended with me figuring out how to make animated gifs in matlab in order to make hists for bins so I can see how individuals change over the course of the experiment. Starting with binned data generally but I'm going to look at pre/post cp stuff and possibly LP stuff. Interested in optimization but even more, probability of fixating the irrelevant feature.

'''Aug 11'''
* Start 630 End 400
* Going to be updating the ET3/ASSET comparison page with 5to1 data. Interested in adding a bit more, list hists of CPs in all three, etc..

'''Aug 10'''
* Start 700 End 400
* Forgot key, couldn't get computer from locker! Read papers, looked over conference proceedings, and uploaded SpanC data.

'''Aug 9'''
* Start 800 End 400
* Finished data for Mark's talk. Cleaned up scripts.

'''Aug 6'''
* Start 645 End 400
* Looking at some 5:1 data, graphs/images for Mark's talk.

'''Aug 5'''
* Start 645 End 400
* ASSET talk stuff

'''Aug 4'''
* Start 645 End 400
*to do:
** fixation probability graphs
** more [[ASSET - Eyetrack Replication]] 
** 5to1 glasses/contacts count
** alumni


'''Aug 3'''
* Start 645 End 400
* Asset things, did feature-access-strategy thing, probability of fixation (rather than dichotomize modes) of irrelevant during postcp trials vs sym span, [[ASSET - Eyetrack Replication]]


'''July 30'''
* Start 645 End 330
* Asset-type analysis on oris

'''July 29'''
* Start 645 End 400
* Learners only (ASSET)

'''July 28'''
* Start 700 End 345
* Asset chart with all subjects, WM correlations with phase 2 and phase 4

'''July 27'''
* Start 600 End 300
* Asset RRs and string extractor, asset WM stuff.

'''July 26'''
* Start 900 End 500
* Pre-post durations, asset stuff.

'''July 23'''
* Start 700 End 400
* Pupil things (extractor, data on ORIS fixlvl), fixation duration graphs (correct/incorrect)

'''July 22'''
* Start 645 End 400
* Worked mostly on pupil stuff with Caitlyn, did some fixation duration things

'''July 21'''
* Start 700 End 400
* [[Fixation Offset Tools]] are done, and offsets uploaded for 5to1 and ASSET. Re-doing my optimization #s etc. for 5to1.

'''July 20'''
* Start 700 End 330
* Fixation Offset tools, did some reading, mostly though Fixation Offset Tools are done/verified and new fixations are up. Will do asset's functional relevance tomorrow morning.

'''July 19'''
* Start 700 End 330
* Implemented sliding window, edited scripts to accommodate new, completed fixationoffset tools. run on 5to1.

'''July 16'''
* Start 700 End 300
* Basically finished the analysis and import tool for fixations, but we're implementing a new fixation algorithm that does sliding window. Working on that.

'''July 15'''
* Start 645 End 320
* Working on fixation tools some more. Implementing our new idea, Michael made a dense area identifier. Other new idea was using hist and smooth on the x,y axis and grabbing max to identify the area of highest density. This works well, I am almost done putting together a complete package for running the offsets.

'''July 14'''
* Start 700 End 330
* working on fixation correction - implementing stuff from yesterday's meeting. Did this most of the day. Made a mini trial viewer (just lets you see fixations, not stims) because it was easy to adapt some of the fixation correction tools to make it.
--[[User:KimMeier | KimMeier]] 08:16, 14 July 2010 (PDT) I don't know where to log this so here? Working on offsets, calculating the fixation offsets for ASSET using the trialphase=1 offset looks pretty good, but not so great for 5to1 or for sshrc_if, probably because people are not looking at that fixation cross as consistently. In the future I think we should make gaze-contingent displays if we're using the controller (that is, they have to be looking at that cross while they press the button to advance to the next screen) -- if that's even possible? That'll solve that problem. Will look through the 5to1 and sshrcif plots to see if there will be an easy way to fix this -- it looks like the problem is that it's generally calculating offsets that are too large and this shifts the fixations too much.

'''July 13'''
* Start 700 End 330
* Working on a fixation duration script that can calculate rel/irrel durations and be used generally. Worked with Michael and Gordon on fixation correction scripts.

'''July 9'''
* Start 700 End 325
* OPs for 5to1 up. All ExpLvls changed 0 to NULL for CPs etc, scripts edited. More basic data analysis on 5to1. Learned new matlab things (structures) - will be able to make better 5to1 scripts!

'''July 8'''
* Start: 645 End 330
* Updated ASSETTrialLvl to have Feature1Value Feature2Value Feature3Value as the other experiments do (this information was in a string on the GazeLvl). Made fixationScatter.m which will plot all fixations during trialphase=1, ran on asset and 5to1. Made individual plots for 5to1 subjects showing duration proportion over time (plot5to1DurationProportionwithAcc.m). Made fixationDistance.m which will eventually identify fixation offset people but I will talk to Gordon before going further so I can figure out how to make it useful. Added Location1Relevance Location2Relevance Location3Relevance to Eyetrack3ExpLvl.

'''July 7'''
* Start: 645 End: 1230
* Housekeeping: update 5to1 and Oris logs, gathered Oris figures and references and put them on oris section of the shared drive
* 5to1 Fixations table, locations, and functional relevance are all up. 5to1 responses have been converted from their button numbers to actual category labels based on the subjects' conditions. Going to work on OPs.
* Ran a call for the ASSET data necessary to create Feature Values on the trial lvl. It's taking hours because it's so much information - running on the Computer of Philosophy, will finish it tomorrow because I think it will run a long time.


------





===equation===
<math>optimization = \frac{\overline{X}_{rel}-\overline{X}_{irrel}}{\overline{X}_{rel}+\overline{X}_{irrel}}</math>








===Goals for Summer 2010===
* Programming: make a better FixProbByCat script, make a trial viewer
* Stimuli: Edit new stimuli (cockpit? animal?)
* Research: 5to1 publishable, new experiment?
* Learning: Eye movements / saccades & networks 
 


--------------

Papers to become reacquainted with: Rayner 1998, Corbetta et al 1998; Shepard Findlay Hockey eye movements and spatial attention;

-------------


-------------
===When you're coding, FEATURE means organelle. NOT relevance or anything like that.===
-- still confused, need to ask Bill. What does Feature1Value refer to. If it is a 0 it is cell0.png and if it is a 1 it is cell1.png. But then there would never be any counterbalancing? For A/B distinction, 0 will always be A and 1 will always be B no matter what the organelle is (cell0.png, stick0.png, eye0.png will always mean A and never B). Is that something that ALSO needs to be counterbalanced? OR is it enough that we counterbalance the locations and functional relevance?
 
LOCATION: clockwise 1 2 3 starting from top.

FUNCTIONAL RELEVANCE: means what is relevant for a given trial. So if A1 is 000 and 001, and B1 is 100 and 110, the functional relevance for A1 and B1 is 110 and 101 respectively. Correct? The 000 and 001, 100 and 110 -> refer to Feature1Value, Feature2Value, and Feature3Value. ? (how does feature1 know it is going to be a cell, feature 2 know it is going to be the eye, etc)

Still not sure how to set location. First assign each location its organelle (somehow I have to cycle through 6 cases cse ces sec sce esc ecs [as in cell, stick, eye]). Then the location of the character in the string is the location that organelle is going to go on the screen. Then if we stick with the table 000 001 010 011 etcetcetc location 1 is always going to be A/B distinction with 0 meaning A and 1 meaning B, and location 2 is always going to be A's 1/2 distinction with 0 meaning A1 and 1 meaning A2, and location 3 is always going to be B's 1/2 distinction with 0 meaning B1 and 1 meaning B2. What gets counterbalanced is not the location (?) of the expected eye movements -- just the kind of organelle assigned to it.


IS this correct? I need more help if it isn't. !! 

-----------------


===Tasks to dole out:===
* Curiosity paper. Nobre - following up on links to overt studies. Foraging literature. How to calibrate eyetracker page. SVN page. Code bank page. 



------------------
===Calls made today 8020 related. (press edit to see proper)===

[acc binned] = Gnarls('8020', @SelectSubjects, {'Learner'}, @SelectCP, {2}, @AccExtractor, ...
{}, @ExcludeNone, {}, @NoBin, {});
[acc binned] = Gnarls('8020', @SelectSubjects, {'Learner'}, @SelectCP, {2}, @AccExtractor, {}, @ExcludeSpecificSubjects, {1,9004}, @NoBin, {});
acc
acc(3, :) = []
s9001 = sum(acc(1, 2))
s9001 = sum(acc{1, 2}(:, :))
s9002 = sum(acc{2, 2}(:, :))
s9006 = sum(acc{3, 2}(:, :))
s9007 = sum(acc{4, 2}(:, :))
s9008 = sum(acc{5, 2}(:, :))
s9009 = sum(acc{6, 2}(:, :))
s9011 = sum(acc{7, 2}(:, :))
s9013 = sum(acc{8, 2}(:, :))
s9014 = sum(acc{9, 2}(:, :))
s9015 = sum(acc{10, 2}(:, :))
s9016 = sum(acc{11, 2}(:, :))
s9017 = sum(acc{12, 2}(:, :))
s9018 = sum(acc{13, 2}(:, :))
s9019 = sum(acc{14, 2}(:, :))
[accCatA binned] = Gnarls('8020', @SelectSubjects, {'Learner'}, @SelectCP, {2, 'Cat', 'A1', 'A2'}, @AccExtractor, {}, @ExcludeNone, {}, @NoBin, {});
[accCatA1 binned] = Gnarls('8020', @SelectSubjects, {'Learner'}, @SelectCP, {2, 'Cat', 'A1', 'A2'}, @AccExtractor, {}, @ExcludeNone, {}, @NoBin, {});
[accCatA2 binned] = Gnarls('8020', @SelectSubjects, {'Learner'}, @SelectCP, {2, 'Cat', 'A2'}, @AccExtractor, {}, @ExcludeNone, {}, @NoBin, {});
s9001As = sum(accCatA1{1, 2}(:,:)) + sum(accCatA2{1, 2}(:, :))
temp = (accCatA1{1, 2}(:) == 0)
s9001As = sum((accCatA1{1, 2}(:) == 0)) + sum((accCatA2{1, 2}(:) == 0))
s9002As = sum((accCatA1{2, 2}(:) == 0)) + sum((accCatA2{2, 2}(:) == 0))
s9006As = sum((accCatA1{3, 2}(:) == 0)) + sum((accCatA2{3, 2}(:) == 0))
s9007As = sum((accCatA1{4, 2}(:) == 0)) + sum((accCatA2{4, 2}(:) == 0))
s9008As = sum((accCatA1{5, 2}(:) == 0)) + sum((accCatA2{5, 2}(:) == 0))
s9009As = sum((accCatA1{6, 2}(:) == 0)) + sum((accCatA2{6, 2}(:) == 0))
s9011As = sum((accCatA1{7, 2}(:) == 0)) + sum((accCatA2{7, 2}(:) == 0))
s9013As = sum((accCatA1{8, 2}(:) == 0)) + sum((accCatA2{8, 2}(:) == 0))
s9014As = sum((accCatA1{9, 2}(:) == 0)) + sum((accCatA2{9, 2}(:) == 0))
s9015As = sum((accCatA1{10, 2}(:) == 0)) + sum((accCatA2{10, 2}(:) == 0))
s9016As = sum((accCatA1{11, 2}(:) == 0)) + sum((accCatA2{11, 2}(:) == 0))
s9017As = sum((accCatA1{12, 2}(:) == 0)) + sum((accCatA2{12, 2}(:) == 0))
s9018As = sum((accCatA1{13, 2}(:) == 0)) + sum((accCatA2{13, 2}(:) == 0))
s9019As = sum((accCatA1{14, 2}(:) == 0)) + sum((accCatA2{14, 2}(:) == 0))
[accCatB1 binned] = Gnarls('8020', @SelectSubjects, {'Learner'}, @SelectCP, {2, 'Cat', 'B1'}, @AccExtractor, {}, @ExcludeNone, {}, @NoBin, {});
[accCatB2 binned] = Gnarls('8020', @SelectSubjects, {'Learner'}, @SelectCP, {2, 'Cat', 'B2'}, @AccExtractor, {}, @ExcludeNone, {}, @NoBin, {});



Kim's availability/hours: Monday 6:30-10:15, Wednesday 6:30-1:00ish, Thursday 6:30-10:15. Tues/Fri if needed but really not preferred. 

===ideas===
* Honours. If I want to look into '''conflict monitoring''' -- what kind of hypotheses might I be able to test behaviourally/eyetrackingly? Eyetracking would provide a much finer grained measure of performance than the traditional behavioural measures used (RT and accuracy).
** So the conflict monitoring hypothesis is basically: a particular brain mechanism, the ACC, is an active monitorer of conflict (particularly response conflict -- three classic examples of response conflict include Stroop, undetermined stem completion, ERN response in flanker tasks). When ACC signals indicate high conflict, compensatory mechanisms are set into motion to improve performance, reduce response conflict. 
** ACC activity should track ''level of conflict'' rather than exertion of cognitive control. It's found to be active in tasks that require greater cognitive control (eg Stroop) which is why [[Optimization:_Neuroscience#Posner_Book_Chapter | Posner and DiGirolamo]] suggested the ACC was directly involved in executive control. But under the CM hypothesis, the ACC is more likely to be the part of the network that kick-starts other areas into exerting more control. ACC also doesn't track degree of error per se -- though degree of error IS associated with level of conflict. But the ACC is active in other non error tasks too.
** The level of conflict should correspond with compensatory behaviours. '''Basically what I'm getting at is that attending to relevant information, and (or alternatively) actively ignoring irrelevant (possibly intervening, conflicting) information is a compensatory behaviour, and I might see this in eye movement patterns.'''
** When subjects experience HIGH CONFLICT they can pretty much do one of two things: increase cognitive control, or abandon the strategy. Non-learners in our ET3 task pretty much abandoned a strategy (not really, they might have been persisting with a bad strategy, I guess, but they also might have just given up which is pretty much abandoning it). But what about learners who took longer to learn? Did they experience more conflict than quick learners? If so, did they compensate their behaviour such that they optimized their eye movements better than quick learners? -- '''check optimization data if there is any relationship between trials to criterion and opt score. Might design study to investigate eye movement optimization in high/low conflict categorization. Hard to control for difficulty?'''
** The other thing that we might be able to look into -- called the Gratton effect in Botvinick et al (2004) Posner chapter. Responses on INCOMPATIBLE trials of a flanker task are faster and more accurate if they are preceded by an INCOMPATIBLE trial rather than compatible. The idea here is that the incompatible T1 causes high response conflict, facilitating compensatory behaviours that work to increase attention/cog control, so T2 performance is better. '''What implication might this concept have for eye movement behaviour?'''



* Check ET3 data. I want to find out if there are optimization differences in late learners vs early learners.
** Either group into two (early learners and late learners) or check each learner CP (correlation?)
** Check: optimization at CP. Optimization over entire post-CP phase. Optimization over post CP phase binned to 3 and see if there are late vs early differences in any of those bins.


* Things I think are important to look into:
** Models of ACC control
** Parietal/occipital alpha rhythms during learning ([[Luu P & Pederson SM. (2004)]])
** Conflict monitoring







-----
===EEGLAB recommended matlab demos===
--[[User:KimMeier | KimMeier]] 16:14, 5 March 2009 (PST)
In the Help Content, select menu item "Help Demos" and run the following demos:

    Mathematics - Basic Matrix Operations (done)
    Mathematics - Matrix manipulations (done)
    Graphics - 2-D Plots
    Programming - Manipulating Multidimentional arrays
    Programming - Structures

In the Help Content, read and practice at least the following sections:

    Getting Started - Matrices and Arrays - Matrices and Magic squares
    Getting Started - Matrices and Arrays - Expressions
    Getting Started - Matrices and Arrays - Working with Matrices
    Getting Started - Graphics - Basic plotting functions
    Getting Started - Programming - Flow Control
    Getting Started - Programming - Other data structures
    Getting Started - Programming - Scripts and Functions

Each section or demo (if read thoroughly) should take you about 10 minutes, for a total here of about 2 hours. We encourage you to watch these demos and read these sections over several sessions.

'''Notes on importing stuff'''
*--[[User:KimMeier | KimMeier]] 15:47, 9 January 2009 (PST)
* Made a folder called '''ORIS2all''' that contained information from all three booths in three folders:
** ExpLvl: Contained '''ORIS2Booth.txt''' which has the information from all booths copied into one file.
** GazeLvl: Contained all the .gazedata files from all the booths.
** TrialLvl: Contained all the ORIS2-subject#.txt files from all the booths.

* Copied to a new folder called ORIS2, and cleaned up the files. Took out all of the TrialLvl files that didn't complete the experiment (200 trials), took out all the gazedata files that were small/crashed (based on file size and info from the log), and made sure they corresponded (ie, only subjects that completed every trial and didn't crash). Organized ORIS2Booth.txt so that it went in numerical order with only these subjects, deleting the rows of subs who didn't finish.
** We renamed the file names 3033, 6064, and 6066 to 2033, 2064, and 2066 but didn't change any of the files themselves (other than entries in ORIS2Booth.txt)

* Files copied into Users/Shared on Server. These files are in a folder just called ORIS2.
* When you run SQLImport, the experiment name is the folder name (ie, ORIS2).
* We are putting it into the database called "test" but eventually it goes into the "Experiments" database.
* Primary Key refers to the unique number that identifies the row in a data table.

----

=== old to-do list mostly out of date===

'''EEG Piloting'''
* I piloted and Marcus sent to Brian Murphy.
* We need to re-do this, probably with Mike, but we have to wait for LABLAB to fix their equipment.
* (On Hold)

'''EEG Experiment Design'''
* Done-ish - instructions need proofing by someone else and the design may change.
* ???

'''EEG Analysis Ideas'''
*  [[Ideas for ERP analysis]]
* Done - for now. Will probably change once we finish talking to Brian.

'''EEG Literature Review'''
* [[EEGLitReview]] and [[EEG: N2PC]]
* Review is done for now.

'''New experiment: Feedback, errors, attentional optimization, and WMS in RB and II tasks'''
* Summary of Ashby & Maddox 2005 (review including RB and II stuff) - [[Summary: Human Category Learning]]
* Summary of Ashby et al 1998 (review of COVIS) - in progress at [[Summary: COVIS]]
* BAM: [[RB-vs-II-log]]
* More review after our results

'''Neurooptimization'''
* article cited PDFS ([[Optimization_References]]) are now on labspace
* wait ... ... ...

'''Figure out what studies we are going to be running'''

===schedl===

''' Aug 29'''
* Continually forgetting to keep track. Anyway, right now I'm working on [[RB-vs-II-log]] stuff, started a log for us. Went through OSPAN changing textdisplays to textlines. Now I need to have Bill or someone walk me through it and we'll figure out how to integrate into our experiment I suppose.

''' Aug 18 '''
* Forgot to keep track last week. Did optimization stuff mostly? And got RPS ready?
* [[Summary: Human Category Learning]]
* [[Summary: COVIS]] Summary of Ashby et al 1998's Psych Review article about multiple systems

''' Aug 6 '''
* Optimization refs cleaned up in paper

''' Aug 5 '''
* Sent abstract. Did this page: [[Optimization_References]] I'm collecting the PDFs from the paper.
* Completely slipped my mind to ask Marcus for the key to the EEG lab while he's away, so not sure what I can do there...

''' Aug 1 '''
* Went over Optimization draft and read the Pauli & O'Reilly paper. Abstract for Optimization to come.

'''31'''
* Worked for Shamina.

''' 30 '''
* Calen's brain is still bad. It seems he is thick-skulled..

''' 28/29 '''
* Edited single-stim RSSA with Marcus such that response is requested after stimulus presentation. We piloted me, but it was quite terrible - the blocks felt way too long because we increased the stimulus presentation time as well as added a response/feedback component that used to be sort of part of the stim presentation. TOO LONG, my eyes hurt, blocks were about a minute and a half in the first one but more like three minutes in this one - toooo long. We'll have to edit it shorter. I can run again.
* Took a look at Brian Murphy's poster at [[New BCI Analysis Technique]] - reading it over, I'm worried that this sort of thing won't be able to distinguish between the low-level, less than 500ms activity we want. I'm actually thinking that location-based MIGHT work better, if we ended up randomizing locations of features? hm.

''' 21-24 '''
* Didn't run Calen yesterday and he wasn't in today so maybe run him Friday?
* Run Mike Friday morning
* Ran Bill in Covert single-stim RSSA. Accuracy was rather low but avg'd and did gav. Generally his didn't have that same ear-negativity. Didn't look at it too closely yet..
* Today I wrestled with difference waves. I took a bunch of screen shots. I'm going to put them up on a page tomorrow.

''' Mon July 21 '''
* Mostly optimization writing with Mark and Marcus.
* Bill is booked for tomorrow at 10 and Calen tomorrow at 1pm.

''' Sun July 20 '''
* Read and summarized Posner's chapter: [[Optimization:_Neuroscience#Posner_Book_Chapter]]

''' Fri July 19 '''
* Looked at optimization/neuro stuff: at [[Optimization:_Neuroscience#ACC_.2F_history]].

''' 17th/18th '''
* Oops, didn't log my tasks these days. Finished and ran in EEG location pilot; we didn't find great results between category A and category B stimuli (one category is attend to the ipsilateral-to-feature-one location, the other is attend to the contralateral-to-feature location). Took less than 30 mins to do the actual task, though I knew the category structure from the start - no learning. Will increase the number of blocks and run someone in the location pilot soon.

''' Weds July 16 '''
* Coding experiment stuff. What we did is under [[EEGLog1]].

''' Tues July 15 '''
* EEG location-RSSA pilot coding.
* Reading Maddox and Ashby; looking at other stuff: thinking about ACC + eye movements and saccades; switching from executive (learning) to orienting (learned, optimizing) (and ties in to Maddox differences between perceptual attention and decisional attention)

** Pierrot-Deseilligny C, Milea D, Muri RM Eye movement control by the cerebral cortex;
** Stuphorn V, Taylor TL, Schall JD Performance monitoring by the supplementary eye field NATURE 408(6814) 857-860
*** Intelligent behaviour requires self-control based on the consequences of actions. The countermanding task is designed to study self-control; it requires subjects to withhold planned movements in response to an imperative stop signal, which they can do with varying success. In humans, the medial frontal cortex has been implicated in the supervisory control of action(1-3). In monkeys, the supplementary eye field in the dorsomedial frontal cortex is involved in producing eye movements, but its precise function has not been clarified(4). To investigate the role of the supplementary eye field in the control of eye movements, we recorded neural activity in macaque monkeys trained to perform an eye movement countermanding task. Distinct groups of neurons were active after errors, after successful withholding of a partially prepared movement, or in association with reinforcement. These three forms of activation could not be explained by sensory or motor factors. Our results lead us to put forward the hypothesis that the supplementary eye field contributes to monitoring the context and consequences of eye movements.
** A large-scale distributed network for covert spatial attention - Further anatomical delineation based on stringent behavioural and cognitive controls. Gitelman DR, Nobre AC, Parrish TB, et al. BRAIN 122 1093-1106 JUN 1999 Times Cited: 292
* Coding, info on [[EEGLog1]]

''' Mon July 14 '''
* Looked at who cites Sarter et al 2006 and who they cite; nothing great has come up, searching for other general overviews of ACC functioning in error monitoring - also rapid performance/learning.
* Currently looking at [[Quilodran R, Rothe M & Procyk E. (2008)]] as well as the de Haan, Morgan & Rorden paper about covert and overt orienting behaviours Mark gave me
* FINISHED (ish) RSSA pilot!

''' Sun July 13 '''
* Posted new stuff (most importantly, Sarter / ACC involvement in error detection) under [[Optimization#Neuro.2Fbio_angles]]

''' Thurs July 10 '''
* Made [[EEG Stimuli]]
* Running and analyzing Jordan this afternoon
* Also putting stim images into eprime code
* Going to work on coding while running Jordan in LABLAB
* Friday is optimization day - will put up enough on Friday/Weekend and discuss with Mark on Monday
* Another to-do: consider writing methodology into [[EEGManuscriptDraft]] now that we have our stims, task, and structure ready

''' Weds July 9 '''
* Created [[EEG Stimuli]], as examples
* Met with Marcus & Mark re: eeg discussion
* Discussion = hammered out stimuli presentation details, began coding in e prime! Kim and Marcus discussed while Marcus coded; and the rest is (hopefully) up to me! Will be finished my part tomorrow (unless something crazy happens - but it involves creating stimuli in the right size/format/directory and figuring out how to place them on top of the background)
* Update to [[EEGLog1]]

''' Tues July 8 '''
* EEG stims have new colors based on Jessica's suggestion that the old colors were too close together and might not be processed in color areas. The new colors have the same brightness and saturation as the stimulus background. Here they are: [[images/Example1.png]][[images/Example2.png]]

* More for my list to read re: papers that use n2pc as a tool.
To do today:
* Run Gordon in EEG at 1pm
* Meet with Mark about optimization if he can meet before 1 or after 3:15
* Read Woodman paper re using N2pc to index points in time during a search

''' Mon July 7 '''
What did I do yesterday? Met with Jess & Marcus, list of exps that use N2pc as a tool


''' Fri July 4 '''
* Corresponding with Jess to figure some stuff out. Need expert feedback on our stims; I'm reading a lot about the importance of '''filtering''' rather than just ''localizing'' and maybe we need distractors but I'm not sure.
* Reading Luck & Hillyard 1994: Spatial filtering during visual search. These guys are so smart. EEG experiments have incredibly creative strategies in order to figure out under what sort of conditions erp components are elicited.
* [[EEG:_N2PC#Spatial_filtering | Luck & Hillyard 1994: Spatial filtering is here]] and also [[Ideas_for_ERP_analysis#Location-based_.28N2pc.29 | some information in Ideas for ERP analysis]].
* Now I'm off on a hunt to find N2pc-related papers that are not necessarily ''about'' the N2pc and all sorts of investigations on when it appears, but experiments that ''use'' N2pc information to figure out what subjects are doing to a display. '''It is hard.''' Searching for papers that use N2pc as a tool rather than papers about N2pc is proving a little difficult because often it doesn't seem like people put that in their abstracts so it doesn't come up often in search. '''Note to us: if we use N2pc as a measure of what people are doing, we need to write that in our abstract!'''
** First-pass list to cull:
*** Electrophysiological evidence of central interference in the control of visuospatial attention. Brisson B, Jolicoeur P.
*** Implicit memory influences the allocation of attention in visual cortex. Johnson JS, Woodman GF, Braun E, et al.
*** Effect of cue-target interval on the N2pc. Robitaille N, Jolicoeur P
*** Electrophysiological correlates of similarity-based interference during detection of visual forms. Conci M, Gramann K, Muller HJ, Elliott MA
*** The temporal flexibility of attentional selection in the visual cortex (i'm curious about this in terms of optimization more than the eeg stuff - noting it down i will look at it later
*** Parietal activation during visual search in the absence of multiple distractors
*** Influence of cognitive control and mismatch on the N2 component of the ERP: A review
*** The N2pc component and stimulus duration
*** Electrophysiological evidence of the capture of visual attention

''' Thurs July 3 '''
* Today I'm working for Shamina but will stop by Jessica's office to see if she has something yet
* News from Jessica is bad. Her best guess is that there is something wrong with event codes. Personally I have no idea what or how to fix it, but we'll figure it out! I mean, I've seen Marcus's code, and my non-expert opinion is that it looks PERFECT..

''' Weds July 2 '''
* Read Hopf et al 2000: Neural sources
* [[EEG:_N2PC#Neural_sources | Hopf et al 2000: Neural sources summarized here]]
* Luck & Hillyard 1994: Spatial filtering during visual search
* Nothing from Jess yet

''' Mon June 30 '''
* Finally updated my to-do list so it hopefully doesn't look like I'm doing nothing.
* Kiss et. al was summarized at home but at home the internet is broken so it'll go up once I force my roommate to fix it for me.
* Read Luck & Hillyard 1994 Electrophysiological correlates of feature analysis
* [[EEG:_N2PC#Electrophysiological_correlates_of_feature_analysis_during_visual_search | Summarized Luck & Hillyard 1994 here]]

''' Sun June 29 '''
* Fixed event codes (the format I sent Jess originally wasn't quite correct). She'll be able to look at them Monday or Tuesday and I'll talk to her then.
* Trying to think of another type of pilot that we could do for the N2pc since the experiment has changed so drastically. My guess is that the best thing to do would be to run people who know the category structure right off the bat, so that we can tell if it'll work once our subjects become learners.

''' Thurs to Sat: NOWCAM! '''

==== Weds June 25 ====
* Note to self: update to-do list.
* Event codes exported, having Marcus check if I've created the proper format.
* Event codes DONE DONE DONE finally why was that so hard. Sent to Jessica. Knowing her she's probably analyzed it already like five minutes before I even sent it.
* Summarize Kiss, Van Velzen, Eimer 2008 - lots of good info about N2pc.

==== Tues June 24 ====
* Work for Shamina day, in lieu of Thursday this week (NOWCAM). Still, discussed some exps including EEG, optimization, perceptual discrimination.. updated EEG log yay. Reading more of the below papers, will start writing summarizations tonight or tomorrow morning.

==== Mon June 23 ====
* Finished summarizing Hopf et al Attn to Features on [[EEG: N2PC]]
* Summarized Wolber & Wascher 2003 on [[EEG: N2PC]]
* Now reading: 
** Kiss, Van Velzen, Eimer 2008: The N2pc component and its links to attention shifts and spatially selective visual processing [done june 25]
** Hopf, Luck, Girelli, Hagner, Mangun, Scheich, Heinze 2000: Neural sources of focused attention in visual search [done july 2]
** Luck & Hillyard 1994: Spatial filtering during visual search
** Luck & Hillyard 1994: Electrophysiological correlates of feature analysis [done june 30]

==== Sun June 22 ====
* Finished reading Hopf et al Attn to Features Precedes Attn to Locations
* Read Weber & Wascher Visual Search Strategies [done june 23]

==== Fri June 20 ====
* Spent some more agonizing time trying to figure out analysis. They don't look like ERPs to me. There are baseline differences. Pre-stimulus baseline differences between attentional cues (motion, color, shape) would make sense, but not differences between, say, motion-left and motion-right, since the stimulus presumably isn't even on the screen yet. What's up with that. Also, tried to export topo maps as movs for Jessica to watch but it didn't work; tried to print ERPs as PDFs but that didn't work either! I'll see if Marcus can fix it but I don't know! In the meantime data has been exported to a Jessica-friendly format and we will bring it to her this afternoon.
* Discussed with Bill task difficulty & optimization ideas. For eyetrack+memory, perceptual difficulty can be achieved by obscuring our stimuli, and should result in worse memory in a recognition phase. Increasing working memory demands will not result in poorer recognition. We discussed possible stimuli stuff but recognized many confounds. Bill continued to think about it while I:
* Brought data to Jessica. The event codes were not set properly in the export, but this can be remedied by Marcus (gave him a note and the files to fix up). In the meantime we imported the data into BESA and averaged across all conditions. They looked like ERPs! However, these were all (shape, motion, color; left/right). After Marcus brings her event codes we can separate it properly and hopefully it looks okay. Unfortunately I do not have high hopes. Yue's lab should have an electrically shielded room and it is too bad that the budget of the grant for the EEG did not include shielding. Oh well!


*** '''Ideas for further experiments.''' How is optimization/learning affected if:
**** In a phase 1 feedback; phase 2 no feedback eyetrack experiment, we set a stimulus presentation time limit on phase 1? On phase 2? On both phases? Varying time limits (1000ms, 2000ms, what?)
**** In a feedback eyetrack experiment, we only have stimulus representation on trials that subjects get wrong, but not on trials they answer correctly? Other way around?

==== Thurs June 19 ====
* Created N2pc page. Summarized Kasai & Kondo 2007; Hopf et al 2002; started reading another Hopf et al article
* Spent some agonizing time with Marcus trying to figure out Grant's eeg data. Nothing good yet. High hopes for tomorrow.

==== Weds June 18 ====
* Ran Grant's EEG. Couldn't analyze it properly but will do that with Marcus tomorrow.
* Started reading more n2pc papers. I don't think they're worth summarizing for our project but it's helping me get familiarized with the component, differences between late and early n2pcs, contexts in which it appears, etc.. will probably start a new page tomorrow about it. I have found some references I'm going to start chasing up on that look promising. Nothing specific about n2pcs being generated from feature-specific areas, but I'm guessing that will just show up in the results section of papers (rather than localizing the n2pc as being the focus of the papers themselves) so I'll keep digging. 
* Also did drafts of EEG stims. Got to think of colors to use for color dimension. Need to be more similar. Two greyish colors? Brown/orange?

==== Thurs June 17 ====
* Beginning search of N2PC related literature to add to [[EEGLitReview]]
* Hopf JM, Vogel E, Woodman G, Heinze HJ, Luck SJ. (2002). Localizing visual discrimination processes in time and space. Journal of Neurophysiology, 88(4), 2088-2095. http://jn.physiology.org.proxy.lib.sfu.ca/cgi/content/full/88/4/2088
* Find everything Woodman & Luck do!
* Attention to features precedes attention to locations in visual search: Evidence from electromagnetic brain responses in humans Author(s): Hopf JM, Boelmans K, Schoenfeld MA, et al. Source: JOURNAL OF NEUROSCIENCE   Volume: 24   Issue: 8   Pages: 1822-1832   Published: FEB 25 2004 http://www.jneurosci.org.proxy.lib.sfu.ca/cgi/reprint/24/8/1822
* Electrophysiological correlates of attention-spreading in visual grouping; Visual search strategies are indexed by event-related lateralizations of the EEG