* Back to [[ModelingLog]]


== May 2009 Articles Being Reviewed ==

Related Models
*Alexander, W. H. (2007). Shifting attention using a temporal difference prediction error and high-dimensional input. Adaptive Behavior, 15, 121-133.
*Ban, S. W., Lee, I., & Lee, M. (2008). Dynamic visual selective attention model. Neurocomputing, 71, 853-856.
*Buhusi, C. V., & Schmajuk, N. A. (1996). Attention, configuration, and hippocampal function. Hippocampus, 6, 621-642.
*Denton, S. E., & Kruschke, J. K. (2006). Attention and salience in associative blocking. Learning & Behavior, 34, 285-304.
*Hoffman, A. B. (2008). Attention dynamics in category learning.
*Kruschke, J. K. (2003). Attention in learning. Current Directions in Psychological Science, 12, 171-175.
*Kruschke, J. K., Kappenman, E. S., & Hetrick, W. P. (2005). Eye gaze and individual differences consistent with learned attention in associative blocking and highlighting. Journal of *Experimental Psychology-Learning Memory and Cognition, 31, 830-845.
*Matsuka, T. (2004). Attention processes in computatal models of category learning.
*Pauli, W. M., & O'reilly, R. C. (2008). Attentional control of associative learning - A possible role of the central cholinergic system. Brain Research, 1202, 43-53.]]
*Rehder, B., & Hoffman, A. B. (2005). Thirty-something categorization results explained: Selective attention, eyetracking, and models of category learning. Journal of Experimental *Psychology-Learning Memory and Cognition, 31, 811-829.
*Nelson, J.D., Cottrell, G.W. (2007).   A probabilistic model of eye movements in concept formation.  Neurocomputing, 70, 2256-2272.
*Reichle, E. D., Pollatsek, A., & Rayner, K. (2006). E-Z Reader: A cognitive-control, serial-attention model of eye-movement behavior during reading. Cognitive Systems Research, 7, 4-22.
*van Diepen, P. M. J., & d'Ydewalle, G. (2003). Early peripheral and foveal processing in fixations during scene perception. Visual Cognition, 10, 79-100.
*Zhang, L., Tong, M. H., Marks, T. K., Shan, H., & Cottrell, G. W. (2008). SUN: A Bayesian framework for saliency using natural statistics. J Vis, 8, 32 31-20.
*Reichle, E.D., Pollatsck. A., Fisher, D. L., & Rayner. K (1998) Toward a model of eye movement control in reading. Psychological Review. 195, 125-157. 

Maybe Related Models

Unrelated but interesting





=Possible phenomena to model=

==Stimulus-Specific Attention==

*Needs to incorporate an attentional mechanism which is sensitive to the features of a stimulus on a trial by trial basis

==Attentional Optimization==

*Error free optimization
*feedback free
*optimization starts when learning ends
**component learning

==Learning Points==

==Feedback==


=Reviewed Papers=
--[[User:CalenWalshe|CalenWalshe]] 14:22, 15 July 2008 (PDT)

'''Nelson & Cottrell (2007). A probabilistic model of eye movements in concept formation [[Media: eyeConcept.pdf]]'''

Purpose: To build a Bayesian inference engine that could model data from the Shepard Hovland and Jenkins concept learning task. Eye-movements movement data from Rehder & Hoffman (2005) were also modeled with a utility function. They were able to replicate main results. 

Comments: Interesting approach, could be used to model our data. How it differs from what we are seeing is that the model is stimulus invariant in that the fixation utility function is done on a trial by trial basis. There is no utility calculation done after each fixation. The approach can also account for optimization given that the utility of a fixation goes down as the model discovers that a region will not increase the likelihood of correct classification. Not sure what this approach has to say about gradual optimization or optimization without error, will look into that. Moving onto other readings for the moment.

--[[User:CalenWalshe|CalenWalshe]] 13:42, 21 July 2008 (PDT)

"The uniformity of cortical anatomy and phys. suggests that the same processes of representation and adaptation underly both low-level, perceptual, and high-level, cognitive, systems and the learning within each. "

"the model presented in this paper... single learning mech. ... account different forms adaptation... imprinting perceptual category learning, perceptual expertise..."

"if our objective is in studying psychology rather than artificial intelligence is to explain human behavior then there is a need to focus on those models that are most compatible with the neural mechanisms which underly psychological phenomena."




--[[User:CalenWalshe|CalenWalshe]] 14:37, 15 July 2008 (PDT)

'''Reichle et. al. (1998) Toward a model of eye movement control in reading [[Media: E-z_reader_(1998).pdf]]'''

Purpose: To build a model of eye-movements during reading that is consistent with behavior data. To incorporate data about how words are skipped and differential fixation times to certain words. 

Comments: The basic version of the model includes the following component processes. 

1. familiarity check - determines whether the lexical system contains an entry for the word
2. lexical completion - collecting entry from lexicon
3. labile saccadic program - a saccadic program that can be canceled if [[determined unnecessary]] 
4. nonlabile saccadic program - a program that will result in a saccade, (cannot be cancelled?)
5. execution of saccade
6. attention shift to next word

Check [[Order of Process and State Transition Diagram for E-Z Reader]] to see how these processes interact. They use a finite state grammar to model the state transitions. 

The model attempts to capture some of the parallelism such as the programming of a labile saccade and lexical completion occurring in parallel.

Usefulness: A finite state grammar could potentially be used to model fixations of our studies. The state of lexical completion could be analogous to some form of category representation access. Our model would need to include specific production rules that would be sensitive directly to what is returned from lexical completion. My understanding of the e-z reader is simply that it models what happens once lexical completion terminates, not necessarily what happens under different query results. 

Also, our current interpretations might not need to include any covert attentional component... although future studies might?




--[[User:CalenWalshe|CalenWalshe]] 16:14, 5 August 2008 (PDT)

'''Wolfgang, M.P. & Randall C.O. Attentional control of associative learning - A possible role of the central cholinergic system

What follows is an outline of the model they propose. The description is to be used in modifying the model to run ET3 category structure. 

* 3 layer network neural network model
**input layer
**hidden layer - internal representation layer
**output layer - response layer

*Uses Leabra Framework for activation dynamics and learning
**(integration of learning algorithms + features of cortex)
**Error-driven weight changes use generalized recirculation algorithm (GeneRec) (Leabra framework)

*GeneRec
**each trial two phases
***phase 1
****Best guess
***phase 2
****Correct output presented to network and error calculated bestguess and 		correct response

*One to one projections allow the network to learn about salience of different inputs 

*Unit activations on the hidden layer determine how much attention features of a stimulus get 

*output and hidden connections are only modified if the hidden layer was active
**If feature is ignored no information about it is leant


*Competition for attention
**excitatory self projections
**competitive inhibition
**all happens in the hidden layer

--[[User:MikeWood|MikeWood]] 18:10, 10 May 2009 (PDT)

'''Alexander, W. H. (2007). Shifting attention using a temporal difference prediction error and high-dimensional input.

Purpose: To extend the TD (temporal difference) model of associative learning to include the capacity for selective attention, hopefully getting around some errors common to previous iterations of TD.

Comments: TD is essentially a model of reward prediction. Its error term mimics the activity of DA neurons in the primate VTA, so it has attracted a good deal of theoretical attention as a physiologically vindicated model of reinforcement learning. However, there are situations where its various inputs produce conflicting ideas about what to do - for instance, in the current paper, the model was implemented in the form of a computer agent that had to navigate its way toward a red dot in the middle of a display. Due to the way the environment was set up, the regular TD model was unable to navigate after a few trial blocks - it would receive a "move up" cue from seeing a green line and a "move down" cue from a red box, for instance, and end up stuck in a corner of the environment, unable to move toward the reward.

The author proposed that this was basically a problem of selective attention - green lines are a very poorly predictive cue in this environment, and should be ignored. To remedy this, he created and unleashed an actor-critic model whereby the actor implemented TD and the critic included a simplified version of EXIT with the exemplar layer removed, so the selective attention module was essentially a series of weighted connections between input and gain nodes. The performances of the two models - with and without the EXIT-derived attentional module - were then compared. The attentional model was able to successfully ignore the irrelevant green cues and focus on the red cues, allowing it to break out of the perseverative loop of the TD model and successfully move toward the appetitive stimulus.

Usefulness: This is a model of real-time reinforcement learning rather than category learning, so its applicability would be limited. Though there are some parallels between this kind of operant conditioning and information-integration learning, the critic module has been stripped of the exemplar layer usually found in EXIT, which would almost certainly impair its applicability in a category learning paradigm.

--[[User:MikeWood|MikeWood]] 14:58, 13 May 2009 (PDT)

'''Denton, S.E. & Kruschke, J.K. (2006). Attention and salience in associative blocking.'''

Purpose: To extend animal research findings regarding the effect of salience on blocking to humans, and to elucidate the mechanisms behind such effects by examining the ability of different computational models of category learning to match human data.

Comment: Blocking occurs when the association between a cue A and an outcome O is learned, A->O. When the cue B is later added such that A.B->O, an association between B and O does not develop. The exception is when B is much more salient than A; in that case, B becomes strongly associated with O and A loses its association. This combination of effects, previously observed only in animals, has stymied attempts at modeling using either simple associative learning or the unexpected-outcome approach of Rescorla and Wagner.

Denton and Kruschke were able to replicate the blocking and overshadowing effects quite nicely in humans. To determine what a potential mechanism for this effect might be, they compared several different classes of models of associative learning to see which provided the best fit for human data. A modified version of the EXIT model (that allows for varying feature intensity rather than simply present/absent) included either attentional learning and weight decay (an implementation of forgetting, which is another potential explanation for the observed effects), attentional learning only, weight decay only, or neither. The full model provided the best account of the data, closely fitting the observed human data. While the attention-only model did not fit quite as well, it fit the qualitative pattern of results, whereas the models that did not include the EXIT-style attention model did a fairly bad job of it. 

Usefulness: Minimal. The focus of the paper is not on modeling per se, but simply trying to replicate and explicate the blocking and overshadowing effects in humans. The models used are essentially slightly modified versions of EXIT, which is nothing especially new.

[[User:MikeWood|MikeWood]] 10:52, 19 May 2009 (PDT)

'''Rehder, B. & Hoffman, A.B. (2006). Thirty-Something Categorization Results Explained: Selective Attention, Eyetracking, and Models of Category Learning.'''

Purpose: To determine whether human learning of the 5-4 category structure is best modeled by exemplar (GCM) or prototype (MPM) accounts of categorization. Since the behavioural side has been argued over extensively, R&H took a novel approach by using an  eyetracker to measure selective attention and examine the predictions of the two models with regard to dimensional weights.

Comment: The GCM provided a much better fit to the data; MPM predicted that the irrelevant dimension would be more or less ignored, but the results showed that people still attended to it somewhat, as predicted by the GCM. This may be due to a short number of trials, or to the fact that ignoring the irrelevant dimension did not produce much of an accuracy advantage, indicating that error-driven learning may not be taking place (though this may be better explained by our Eyetrack results).

Excellent and instructive combination of eyetracking and model fitting. The measures of selective attention are somewhat different from our own; the authors looked at number of fixations and absolute duration rather than a normalized measure of fixation duration. Makes a few novel predictions.

Usefulness: High. R&H had a good idea about using different measures of selective attention from the eyetracker, and also seemed eager to use the behavioural data along the lines of Minda and Smith (2002). This would help to discourage skeptical reviewers who want to challenge the validity of eyetracking as a measure of selective attention...

[[User:MikeWood|MikeWood]] 15:22, 19 May 2009 (PDT)

'''van Diepen, P.M.J. & d'Ydewalle, G. (2003). Early peripheral and foveal processing in fixations during scene perception.'''

Purpose: To investigate some predictions made by the sequential-attention theory of eye movement control, using an eyetracker and some crafty programming.

Comment: It is generally assumed that foveal information is processed before peripheral information, which only comes into the picture (so to speak) later on. If this is so, then initially masking the periphery of someone's vision for a short period of time (< 100 ms) should have minimal effect on their fixation patterns, as they only worry about what's going on in peripherally after they've identified whatever is in the fovea.

Contrary to this prediction, brief peripheral masking was found to decrease saccadic amplitude and increase the total number of fixations made when identifying objects embedded in a scene. The authors hypothesized that the decreased amplitude was the result of parafoveal fixation candidates having a kind of "head start" in the competition to attract the next saccade while the more peripheral components of the scene were masked, and that the decreased amplitude necessarily led to an increased number of fixations necessary to cover the scene.

Usefulness: There's very little in the way of modeling here.

[[User:MikeWood|MikeWood]] 16:17, 21 May 2009 (PDT)

'''Zhang, L., Tong, M.H., Marks, T.K., Shan, H., & Cottrell, G.W. (2008). SUN: A Bayesian framework for saliency using natural statistics.'''

Purpose: To construct a mathemetical model of low-level perceptual salience that takes into account previously viewed visual scenes.

Comment: The SUN model uses Bayesian statistical methods to determine high-salience points in pictures based on previous experience. From the idea that visual detection works best on unusual objects, the authors set it up so that objects with a low initial probability of appearing are considered to be more salient. SUN was fed a series of photographs, and then put to work on a variety of novel visual scenes, with a comparison to fixation patterns of humans doing free viewing of the scenes. It was an excellent approximation, doing just as well as previous models that were much more complex. SUN has the advantage of also being neurologically and computationally plausible, as all statistical computations are done offline rather than constantly on the basis of the presently presented scene.

It's also in accord with results from visual search - among other things, after being trained on natural scenes, it picks out a diagonal contour target among vertical lines as being highly salient in a visual search task, while a vertical contour among diagonal distractors is less salient. This is in accord with human data.

Usefulness: Gargantuan! This is a very powerful model that seems easy to implement (matlab code is available online) and appears to be an excellent gauge of initial salience.