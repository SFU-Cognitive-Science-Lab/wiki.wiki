=To Do=

==This Week==

* reviewing code

==Next Week==

==Two Weeks==
*Fame, fortune

=Log=

--[[CaitlynM|CaitlynM]] ([[CaitlynM]]) 17:29, 20 March 2013 (PDT)
As per reviewers' requests, we're switching to linear mixed effects analyses on accuracy and the probability of fixating irrelevant information. 

--[[CaitlynM|CaitlynM]] ([[CaitlynM]]) 17:29, 20 March 2013 (PDT)
Sato has one subject who is in triallvl, but not explvl. This sub was never called via Gnarly, so (s)he is dropped and the rowIDs are updated. 

DONE| Gnarly-fy the human error bias calculator|Caitlyn McColeman, Jordan}}
DONE| Meet Monday, Jan 16 to sort tasks in the Pages manuscripts; get stuff for Calen|Jordan, Mark, Caitlyn McColeman}}


--[[User:CaitlynM|CaitlynM]] 17:00, 18 January 2012 (PST)

Accuracy info. 

[[images/EBAccuracyHeat.jpg| width=800px]]

--[[User:CaitlynM|CaitlynM]] 16:41, 18 January 2012 (PST)

Here's my adaptation of Jordan's nifty heatmap visualizer. Ran it on the probability of fixating irrelevant. I'll change it for the accuracies soontimes. HOVER is still blacked out and will need a bit of time to correct thanks to SQL column name challenges. Not at all the binner's fault like I had previously thought. When we think about what we need, I'll spend some time on axis properties and sorting the data in an appropriate way.

[[images/HumanPFixes.jpg | width=800px]]


--[[User:CaitlynM|CaitlynM]] 14:21, 16 January 2012 (PST)
Here are the plots for the probability of fixating irrelevant features. I have to sort out what's happening to HOVER here - I'll dig around the binner and sort out what's going on. I think that's where the problem is. 

'''Probability of Fixating Irrelevant'''
[[images/PFixIrrel EB.jpg | width=800px]]

--[[User:CaitlynM|CaitlynM]] 14:21, 16 January 2012 (PST) Does this distribution make any sense for ET3?

'''Distribution of avg. Irrelevant Fix Probabilities'''
[[images/PFixIrrel EB-Dist.jpg | width=800px‎]]


--[[User:CaitlynM|CaitlynM]] 13:50, 16 January 2012 (PST)
Just a quick visual for the accuracy stuff. I included SATO for now, but we can cut it out later on.

'''Learning curves'''
[[images/EBEarlyLearningCurves.jpg | width=800px]]

'''Distributions (avg. for experiment)'''
[[images/EBEarlyAccHists.jpg | width=800px]]

--[[User:CaitlynM|CaitlynM]] 15:15, 11 January 2012 (PST)
* Met up today about what to do. We're going to let RLAttN have a bit of a break from us, and we'll write a paper about error bias based on human data from existing experiments. 
* There are three main points that we will tackle:
:1. Describe the predictions of models like RASHNL and ALCOVE insofar as error and attention are concerned. Basically they say attention shifts are due to error.
:2. Detail error bias. Describe why it's a good measure, what it measures and how it is calculated.
:3. We have a bunch of experiments. We will describe them in detail, go all out in the methods and describe why they're normal models that show that error bias is a general thing.



== Lit Reviews ==


'''Craig, S., Lewandowsky, S., and Little, D. (2011) Error Discounting in Probabilistic Category Learning'''

'''Question:''' Is error-discounting (annealing) a valid assumption for models of category learning?

'''Method:''' The authors test the differing responses to error over the course of an experiment by switching the cue validity at particular points during learning. From this it is possible to measure the degree to which subjects change their category response rates on subsequent same stimuli.

'''Results:''' The authors do in fact report that the rates of response switching after error go down over the course of an experiment. The authors take this to mean that the assumption of error-discounting is correct and annealing of learning is valid.

'''Citation:''' Recent work by Craig, Lewandowsky and Little (2011), suggests a dynamic response to error with gradual error discounting occurring over the course of an experiment.

'''Ideas:''' The authors mention that error-discounting might only come into play after other strategies, and specifically they mention 'attentional allocations' here, have been tried out. I'm not specifically sure what this means but maybe we might look for some kind of pattern whereby attention settles down and then some kind of response to error settles down as well?

----


'''Recency Effects as a Window to Generalization: Separating Decisional and Perceptual Sequential Effects in Category Learning (2006) Matt Jones, Bradley C. Love, and W. Todd Maddox
'''
'''Question:''' How can recency effects in decisional and perceptual components be separately measured

'''Method:''' Participants were told to categorize two different types of rectangles that varied continuously in height. Each rectangle had a particular probability of getting A or B corrective feedback. It was possible then, too look at the effect of decisional recency at different snapshots of proximity of stimulus distance on the previous trial. From this it was possible to obtain generalization gradients based on previous stimulus distance.

'''Results:''' The authors claim to have achieved the first demonstration of a perceptual recency effect in category learning and it is contrastive. Stimuli close in parameter space are biased perceptually away from each other. This works in opposition to the decisional recency component which favours assimilation towards the previous category.

'''Citation:''' There are interesting questions to ask within the idea of sequential response effects beyond the response to error. Jones et al(2006) separated the differential contrast and assimilation effects produced by decisional and perceptual recency effects in sequential category learning tasks. They found a negative generalization for perceptually similar stimuli while category was held constant, and a positive generalization for category response when the stimuli was held constant in a probabilistic category learning task. 

'''Ideas:''' This whole paper was very weird to me. They are literally saying that we perceive sequential, dimensionally close stimuli as being different from each other, and this gets masked by the tendency to make the same response as the previous stimuli. It's a very tiny effect that is marked by a lateral shift in the conditional response probabilities as the distance between the current and previous stimuli is shortened while the category is held constant. I think this could reflect some kind of strategy for sorting out probabilistic environments, and not a difference in perception.


----




'''Kalish, M; Lewandowsky, S; & Davies, M. (2005). Error-Driven Knowledge Restructuring in Categorization'''. ''JEP:LMC''

'''Experimental Question'''
Why is that that some reports of knowledge restructuring suggest that people can restructure their knowledge when provided with additional information, while other reports suggest that people resist knowledge restructuring to stick with an easier but imperfect strategy?

'''Method'''
Participants are provided with a training set of 144 trials where there is a simple, but sub-optimal rule. After training, there is a transfer phase where participants categorize novel items, and then they are introduced to a new, complex but optimal rule.

'''Results'''
If the training set is a simple rule with just a few exceptions, participants typically don't use the complex rule after it's provided since their simple rule + exception memorization can lead to good performance. Participants who practice more do not use the complex rule without it being presented to them. The folks that do use the complex rule are the ones who are dealing with performance errors ''and'' they're told the complex rule after training.

'''Conclusions'''
There are two main ingredients to allow for knowledge restructuring: possible alternatives, and error. Also, evidence from the partial transfer tasks indicate that there are residual relationships between discounted information in the stimulus. An example is category label, which was partially predictive prior to transfer. The category label is still in awareness.
	In short, knowledge restructuring is only elicited in occasions where a simple rule cannot predict accuracy even if the experiment encourages it. Knowledge restructuring occurs only when both error and alternative strategies are available.

'''Citations'''
Error is important; error is a vital factor in switching strategies during a task; error cannot work in isolation to update strategies.


'''Post-error slowing: An orienting account''' (2011) Wim Notebaert a,*, Femke Houtman a, Filip Van Opstal a, Wim Gevers b, Wim Fias a, Tom Verguts a


----



'''Question:''' Are attentional differences after error trials better explained by orienting accounts or a persistent issue that caused the error.

Method: Kind of like category learning. They use this weird 4 button colour thing where the colours get brighter when they make a mistake and they just see one of 4 coloured squares and respond with an appropriate button. Anyway, they are testing two different ideas. One is that relative frequency of error/correct trials are more to blame than error processing. Second is that irrelevant noises can produce the same effect as errors.

'''Results:''' The relative frequencies and oddball noises produce post-X slowing effects. This apparently serves as evidence for an orienting account.

'''Citation:''' We could mention this as we look at EB pre and post CP. There's nothing we can say about the irrelevant noise.

'''Ideas:''' We need to look at pre and post CP EB in order to see if correct produce slower responses on subsequent trials pre CP and errors produce slower responses post CP.

----


'''Challenge and error: Critical events and attention-related errors.''' (2011) James Allan Cheyne, Jonathan S.A. Carriere, Grayden J.F. Solman, Daniel Smilek

'''Question:''' How do the differential effects of a correct response vs error response on the SART task playout on subsequent trials? 

SART = Sustained Attention Response Task

Numbers are continuously displayed and you have to click each number, as long as it's not a 3 (NOGO). This requires constant attention in order to perform the task.

http://www.mrc-cbu.cam.ac.uk/panel/experiments/sart/


'''Methods:''' The measure of 'Attention' is operationalized here as errors and speeding after a a successful or unsuccessful NOGO trial.

'''Results:''' The results confirm previous work that errors often lead to more errors. Accuracy was better up to 5 intervening go trials away after a correct response to a NOGO than to an incorrect response. Further, the effect that an error had was larger than the effect that a correct had.

'''Citation:''' In some contexts it is thought that errors on a trial can interfere with attentional strategies and consequently, cause more errors on subsequent trials (Cheyne, Carriere, Solman, and  Smilek; 2011). Not all contexts are thought to produce this effect though (Botvinick et al., 2001). Additionally, subjects were significantly faster throughout the duration of the whole experiment after making even a single error.

Ideas: This was a different paradigm than category learning. It's likely that we'll see post-error slowing instead of post-error speeding because subjects can control the pace with which they view stimuli and can potentially re-orient themselves. In fact the authors mention re-orientation as the plausible difference between the SART effect and CRT effect which shows response slowing because a two choice task entails no, GO click bias. They even say this re-orientation could benefit the participant resulting in better accuracy temporarily. The rumination though does seem to persist, at least for 5 no go trials when it comes accuracy and the speeding also persists. That 5-10 second rumination window could imply something for our results. We could also see which had a longer lasting effect? maybe measuring two trials after?