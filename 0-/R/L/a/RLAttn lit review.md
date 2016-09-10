==Canas, F & Jones, M. Attention and Reinforcement Learning: Constructing representations from indirect feedback. ''Proceedings of CogSci''==

'''Objective'''
* How can reinforcement learners build their own representations to bootstrap?
* Note: this is a companion paper to another article that they released together.

'''Dependent variable'''
* selective attention

'''Strategy'''
* Behavioural experiment to support the idea that we can direct shifts of attention
** Attention acts by reshaping generalization gradients. There's debate about whether attention shifts are monotonically increases or isotropic.
* They aim to unify feedback signals and updating rules from RL literature to guide representation learning mechanisms used for category learning in older models.

'''Experiment'''
* Q: Do internal TD-error signals drive attention learning without immediate reward?
* Two-stage decision making property. Continuous, but completely separable outcomes. E.g. A can take on values 1-10; B can take on values 40-50. No overlap.

* Hypothesis: if attention is a transformation of a ''perceptual space'', then in a 2D stimulus space there will be equal attention to both dimensions if they're equally relevant. This yields a circular (no 'stretching') representation of the stimulus space. If one dimension is more relevant, then the perception of the stimulus space is stretched in that dimension, yielding a ellipse-shaped stimulus space. In an attention-altered representation the stimuli will lie on the opposite side of the decision bound. Similarity-based generalization will lead to higher rates of suboptimal action of these critical stimuli.

'''Conclusion'''
* people can learn to shift attention in a dynamic task if reward isn't presented directly or immediately after response
* previously considered eligibility traces allow for simultaneous updating of the multiple prior eligibility states. 

--[[CaitlynM | CaitlynM]] 16:22, 25 May 2011 (PDT)

==Holroyd, C. B., Baker, T. E., Kerns, K. A., Muller, U., Electrophysiological evidence of atypical motivation and reward processing in children with attention-deficit hyperactivity disorder, Neuropsychologia==
'''Background:'''
*ADHD= patterns of inattention and hyperactivity.
*Current theories suggest this is due to disruptions of the frontal striatal brain systems, especially in an inability to inhibit inappropriate behaviours.
*dysfunction in frontal-striatal area is related to midline dopamine systems, these systems innervate the frontal-striatal area.
'''Evidence:'''
*1) Pharmacological Treatment for ADHD works by blocking dopamine transporters which uptake dopamine from the synapse, allowing more dopamine to build up in the synaptic cleft.
*2) animal model of ADHD suggests midbrain dopamine system dysfunction
*3)Polymorphic sites (dunno what these are) at dopamine related genes are associated with ADHD. DAT is more expressed in children with ADHD leading to lower levels of synaptic and extra psynaptic dopamine. There is also a break in the COMT gene which controls enzymes which break down dopamine.
*Suggestion that the funtion of midline dopamine system codes for reward prediction errors. Firing increases with unexpected rewards and decreases following the absence of an expected reward (Bio plausibility based on Schultz 2002) Reinforcement learning connections (montague, Hyman & cohen) so differences with this system would suggest differences between ADHD and non ADHD kids.
*Literature suggests that kids with ADHD have difficulty adapting to rewards and punishmens, perhaps they seek out rewards as they have a messed up reinforcement system.
*Evidence that phasic dopamine releases in ADHD kids are elevated with rewards and no-rewards 
'''Hypothesis:'''
*Impairments associated with ADHD come from abnormal dopamine reward prediction errors. 
*invesitgate by looking at theory which suggests that dopamine in the ACC modulates the amplitude of ERP called ERN. 
*predict that impaired reward system of ADHD will lead to abnormal feedback ERN.
'''Methodology:'''
*ADHD subjects were asked to complete a virtual maze to gain rewards. Feedback occured at random on trial. This was seen to elicit ERN's in previous research done by Holroyd. They also had a situation where they gave actual money feedback halfway through the experiment to give a physical, tangible reward.
'''Results:'''
*Typical children had feedback ERN which decreased from beggining to end of the experiment, chidlren with ADHD had feedback ERNS which increased.
Discussion:
*ERN in children was the same size between groups.
*Typical kids had ERN decreased over time, ADHD kids was the opposite.
*ERN increase in ADHD appears to have occured because rewards were given half way through the experiment. Authors suggest that ADHD children began by not being motivated and then when they were given the reward their motivation increased. 
*There appears to be a connection to reinforcement learning in which ADHD children are insensitive to feedback because of their dopamine inhibition and require concrete reward not abstract reward. This seems to be relevant to when they are given the reward temporally, rewards that immediately and saliently follow a trial elicit more response then ones which are more abstract and do not occur immediately.
*reward prediction errors in ADHD the signals may be smaller with abstract, non-salient feedback when it is not associated with a reward, but when it is immediately associated with a reward then it is larger. 
--[[Jozef Pisko-Dubienski | Jozef Pisko-Dubienski]] 10:59, 24 May 2011 (PDT)
== Frank MJ (2005): Dynamic dopamine modulation in the basal ganglia: A neurocomputational account of cognitive deficits in medicated and nonmedicated Parkinsonism. '''J Cogn Neurosci 17''':51–72.==

'''Prupose'''
Provide a computational model which accounts for the modulatory role of dopamine on cortical-striatal-cortical circuits which are involved in probabalistic learning and probability reversal tasks.  The model hopes to account for task performance in Parkinson's disease (on and off L-DOPA).

'''Results'''
The model makes interesting predictions about BG architecture, the consequences of certain lesions, etc.

'''Relevance'''
Defend biological plausibility of reinforcement learning model:

Probability reversal tasks require recognizing a shift in the probabilities (predictions that were previously likely are now unlikely).  It may require an element of task shifting, which is also impaired in PD.  May want to distinguish the following:
-learning from an error signal
-learning qua operant conditioning
-Using negative feedback to modify learning processes, or initiate a new learning process.

Franks computational model uses a reinforcement learning algorithm (LEABRA) that, as i understand, is error driven to some degree or another (the E in LEABRA stands for error driven).  A modulatory-dopamine system is added to this basic system.  


'''secondary interest'''
Someone suggested that our model behaves in interesting ways when negative feedback was turned off.

simplified architectural accounts of cortical-striatal-cortical circuit architecture allow for a kind of dissociation between negative and positive reinforcement (though perhaps only to a DEGREE). Bursts of Dopamine might facilitate positive feedback learning while momentary drops could facilitate learning from negative feedback.

Why hopes are dashed:
Frank's model didn't do anythign interesting when the indirect pathway was removed.  Learning simply degraded.

[[Joe Thompson | Joe Thompson]] 10:17, 17 May 2011 (PDT)



== Waltz, J. A., Frank, M. J., Robinson, B. M., & Gold, J. M., (2007) Selective Reinforcement Learning Deficits in Schizophrenia Support Predictions from Computational Models of Striatal-Cortical Dysfunction, ''Biological Psychology, 62, 756-764''==
'''Purpose:'''
*The authors wanted to explore or not the neurological dysfunctions in schizophrenic patients lead to impairments in reward-punishment learning.
*Previous research had established that Schizophrenic patients show weaknesses in feedback learning tasks and associative learning tasks, but normal results when the patients did procedural or habit learning tasks. The researchers hypothesized that this difference resulted from the shift from quick reinforcement learning in the former tasks contrasted with slower more gradual learning in the latter tasks. 
*Previous research with parkinsons disease patients medicated with el dopa showed that unmedicated patients were impaired in positive feedback tasks but were superior at negative feedback tasks.
*Researchers suggest that basal ganglia learning is gradual, however the go and nogo signals (positive and negative feedback respectively) impact the quicker reinforcement learning stuff going on in the frontal cortex. They are supposed to send signals up striatal-cortical pathways that update working memory.
*Some specific SZ stuff on the basal ganglia and dopamine.
'''Methods:'''
* Something known as the Probabalistic Stimulus Selection Task (PSS). In this experiment three stimulus pairs were presented in a sort of random order (pseudorandom?). When an individual reached a criterion point then they were done. The researchers then ran another experiment after the stimuli had been learned, one without any feedback. This was to test whether or not someone learned through positive or negative feedback by presenting novel combinations of stimulus pairs.

'''Results:'''
*SZ (schizophrenic patients) participants were impaired in learning probabilistic contingencies. More then 50% of the SZ patients also failed to reach a criterion point in the first experiment. 
*In 80% and 70% reward conditions, control subjects did better then SZ subjects, in the 60% condition SZ subjects started to do better than control subjects. 
*Feedback had a reduced impact on SZ patients future choices in acquisition. Patients were less likely to repeat reinforced stimuli and were less likely to choose alternative stimuli when they received an error signal.
*SZ patients didn't do well with the second phase of the experiment (its really confusing what this means)

'''Discussion:'''
*This paper really just suggests that dopamine could be the neurotransmitter of choice when we deal with learning, especially when it is reinforced by positive or negative feedback. The problem is that this study doesn't really focus on the same things we do. it seems to care more about the working memory paradigm and less about any sort of categorization stuff. Also the model does not work quite the same way as ours does (according to Joe) however it could still be useful in the long term.--[[Jozef Pisko-Dubienski | Jozef Pisko-Dubienski]] 13:50, 11 May 2011 (PDT)

== Pascale, W., Dickinson, A., & Schultz, W., Dopamine Responses Comply with Basic Assumptions of Formal Learning Theory==
'''Purpose:'''
* Experimenters explored how neuronal firing correlated with the ideas of prediction error, that is how does a surprising or unpredicted stimuli affect how we learn something?
* Suggest that the principal reward system of the brain involves dopamine, that these neurons respond phasically to rewards which matches up with the coding of prediction errors, and that neuronal modelling suggests that dopamine neurons respond to stimuli and are effective teaching signals for associative learning, using the temporal difference reinforcement model.
* Experiment was done on monkeys using a blocking paradigm experiment. Basically you have a stimulus A+ which is followed by a reward and a stimulus B- which is followed by no reward. During future trials X and Y stimuli are added simultaneously with A and B. This leads to a situation where you could have an AX+ Stimuli which lead to a reward, but was already presumably predicted, and a BY+ stimuli where the reward would be unexpected. The X and Y stimuli were then presented alone to see if the monkeys had learned to associate them with reward states.

'''Results:'''
*Monkeys responded to the Y stimulus when presented alone but not to the X stimulus, this suggested that the prediction error difference had resulted in their learning of the predictability of Y. Because X was associated with a stimuli that already gave a reward there was no error prediction learning, however because the connection between B and a no reward was opposite of what they found with the BY stimuli and a reward, the monkeys learned that Y was associated with a reward.
* With the initial A and B stimuli, individual dopamine neurons were activated by stimulus A, and were either stronger for A then B or did not fire for B at all, thus discriminating between the two stimuli.
*Activations in response to stimulus B lead to depressions which lead to biphasic responses seen in other studies.
*When A and B had been learned, the dopamine response to A followed by Reward and B followed by no reward hovered around a baseline, whereas A followed by No reward led to a depression of neurons and B followed by an unexpected reward lead to an excitation. 
*When you have an AX stimulus, there is no significant activation, whereas when you have an unexpected BY response there is a reward activation.
*Results supported the idea that X had been blocked, its pretty basic so I am not going to go into detail.

'''Discussion Stuff:'''
* Activity of single dopamine neurons conform to the basic assumptions of formal learning rules.
* Learning depended upon reward prediction error not stimulus-reward associations.
* Establishes the idea that there is a neurobiological basis for error driven learning rules, derived from behavioural analysis.
* Results suggest that dopamine encodes the prediction error of formal theories of associative learning. 
* Looked more like reinforcer-error learning then attentional theories, I don't understand this part well.
--[[Jozef Pisko-Dubienski | Jozef Pisko-Dubienski]] 11:22, 10 May 2011 (PDT)
** '''THIS IS THE SAME PAPER, JUST WITH A DIFFERENT CITATION AS I AM A FOOL, I DO NOT THINK THAT THERE ARE ANY DIFFERENCES IN THE WRITE UP AND THEY BOTH SAY THE SAME THING BUT I WILL GIVE YOU THIS FOR COMPARISON'''
'''Waelti, P., Dickinson, A., & Schultz, W., (2001) Dopamine Responses Comply with Basic Assumptions of Formal Learning Theory, ''Nature, Volume 412'','''
'''Purpose:'''
*The researchers looked at the biological plausibility of formal learning theories, within the context of actual experimentally derived dopamine releases. Specifically they looked at how prediction errors changed dopamine responses.
'''Method:'''
*Experimenters used the blocking paradigm experiment in order to look at how monkeys responded to prediction errors. The blocking paradigm basically breaks down as such.
**1) Experimenters employ a stimuli (A) which predicts the reward and a stimuli (B) which predicts the lack of reward. These are kept constant to the monkeys learn which one predicts which response, hence these two stimuli should not lead to prediction errors if they are followed by the predicted response.
**2) During further training two different stimuli (X and Y) were presented at the same time as the first two stimuli (A and B). This lead to a situation in which AX at the same time lead to a reward (With A already predicting a reward) and BY lead to a reward (a situation which would be unexpected)
**3) After this step the X and Y stimuli were produced on their own to see which one had been reinforced positively.
'''Results:'''
* Activity of single dopamine neurons in the brains of primates appears to be governed by error prediction rules.
* Learning depended upon a prediction error and not on a stimulus-response situation.
* Authors suggest that this is argument for a neurological basis of error-driven learning rules.
* Dopamine responses were seen for the BY category where rewards were not expected, but not with the AX situation where rewards were already predicted.
* Dopamine activation was higher with just Y then it was with just X.
* Learning seems to be dependent upon prediction errors signalled by dopamine at the time of response.
* correlation between neurological events and behaviours.
--[[Jozef Pisko-Dubienski | Jozef Pisko-Dubienski]] 16:35, 16 May 2011 (PDT)
==Shifting Attention Using a Temporal Difference Prediction Error and High-Dimensional Input. Alexander,WH.==

*Purpose: 

An actor-critic model of learning is designed that integrates current models of attention and TD learning. 

*What is the task environment the model is behaving in? 

The model takes in visual input from a task environment which is a 30x30 pixel array with a central few pixels that are red. the red is pleasant to the model. 

The model is able to see a 20x20 window of this environmentment and uses this input to decide its actions. 

The model moves towards the red. 

*How is the model evaluated? 

The model is evaluated based on its optimality in regard to number of steps it takes to get to the red. 

*What is the input to the model? 

takes in four colour maps (red, green, blue, yellow). These colour maps are generated from the  environment. 

*How is the model structured? 

It is an actor-critic model with an attentional system that has been adapted from exit. 

The attentional network (EXIT) modulates the gain on the input coming into the system. 

The attentional network learns to pay attention to red, based on the reward that is provided. 

Basically, the movement that is selected at the next iteration is the maximum predicted value. 

Attention shifts occur at each time step in order to reduce the prediction error.

==Oliva, A. & Torralba, A. (2007). The Role of Context in Object Recognition. Trends in Cognitive Sciences==
Basic idea. 

Context is an important aspect of scene/object identification. 

Supporting facts. 

Accuracy @ identifying an object was increased if it was presented after an appropriate scene. 

Two views. 

1. The statistical relationships between objects helps object processing.
Investigated via. contextual cueing. Learnt contingincies (temporal, spatial statistics between objects) 

2. The statistical relationship of the object to the summary statistical features of the scene help object processing. 
Investigated by showing that general information not directly in the display is extracted and represented. 

[[CalenWalshe | CalenWalshe]] 23:10, 24 October 2010 (PDT)

== R. E. Suri and W. Schultz (1999). A neural network model with dopamine-like reinforcement signal that learns a spatial delayed response task. Neuroscience (91) 3, pp. 871–890. ==

http://webdocs.cs.ualberta.ca/~elliot/SuriSchultz1999_Neuroscience_NNModel.pdf

Study investigated the efficacy of a dopamine-like TD reinforcement signal for learning a behavioural task that is typical of the prefrontal cortex and basal ganglia functions, BY modeling a teaching signal to replicate the natural repsonses of monkey dopamine neurons. (More complex than previous study, see ref. 50.); and BY studying how the TD learning model in this task was similar to the learning of a monkey in the lab in learning a spatial delayed response task (SDRT). 

'''SDRT:''' 
* comprises spatial discrimination, stimulus-response association, expectation of external signals, movement prep, and working memory
* assesses some functions of the prefrontal cortex and basal ganglia

'''behavioural experiment:''' 
* reward: modeled free reward; reward for novel and unconditioned stimuli; and changed stimulus-reward interval. 
* task setup: three-step intermediate task learning process. 
** step 1: spatial choice task
** step 2: instructed spatial task
** step 3: spatial delayed response task. 
*several hundred runthroughs
	
'''Model architecture:''' 
* modified TD algorithm based on actor-critic architecture; resembles general basal ganglia architecture. 
* extended model to match the Effective Reinforcement Signal with natural dopamine responses.
* specifically, extended to include novelty and generalization responses, as well as temporal aspects in reward prediction. 
* used similar learning schedule as behavioural experiment. 
	
'''Results:''' 
* confirmed that the Effective Reinforcement Signal can match dopamine response characteristics. 
* supports hypothesis that dopamine responses could be used as reinforcement signals for different behavioural task learning. 
** dopamine neurons process error -- they don't just respond to rewards. 
* modified algorithm proved able to learn in the same general way as monkeys.

== W. Shultz (2002). Getting Formal with Dopamine and Reward. Neuron, 36(2), pp 241-263. ==

[http://www.sciencedirect.com/science?_ob=ArticleURL&_udi=B6WSS-4712P20-6&_user=10&_coverDate=10/10/2002&_rdoc=1&_fmt=high&_orig=search&_origin=search&_sort=d&_docanchor=&view=c&_acct=C000050221&_version=1&_urlVersion=0&_userid=10&md5=01ebd323f95bc5765f4fe745c3cf02a3&searchtype=a Available here]

This article has a whole bunch of biological info I didn't read, but the sections on [http://www.sciencedirect.com/science?_ob=ArticleURL&_udi=B6WSS-4712P20-6&_user=10&_coverDate=10/10/2002&_rdoc=1&_fmt=high&_orig=search&_origin=search&_sort=d&_docanchor=&view=c&_acct=C000050221&_version=1&_urlVersion=0&_userid=10&md5=01ebd323f95bc5765f4fe745c3cf02a3&searchtype=a#toc31 the relationship to learning theory] and especially [http://www.sciencedirect.com/science?_ob=ArticleURL&_udi=B6WSS-4712P20-6&_user=10&_coverDate=10/10/2002&_rdoc=1&_fmt=high&_orig=search&_origin=search&_sort=d&_docanchor=&view=c&_acct=C000050221&_version=1&_urlVersion=0&_userid=10&md5=01ebd323f95bc5765f4fe745c3cf02a3&searchtype=a#toc32 more extensive models of reinforcement learning] stood out. Some points from those sections: 

* Dopamine responses map better to the [http://en.wikipedia.org/wiki/Rescorla%E2%80%93Wagner_model Rescoria-Wagner model] than other models, but it is currently unclear whether this model applies to other neuronal activities. 

* Studies comparing TD learning models with dopamine role take place in highly organized environments; would be interesting to see how they work in more "real life"-like environments with eg. irrelevant data, and abrupt state transitions. 

* In more complex systems, different models/functions may have to be added to account for: 
** discriminating between different rewards
** agent sensitivity to outcome devaluation
** motivation (Dickinson, A. and Balleine, B., 1994. Motivational control of goal-directed action. Anim. Learn. Behav. 22, pp. 1–18.)

* would also be interesting to compare where these different models compare viz synaptic plasticity (I take this to mean how they all chain together, upstream vs. down)

== Holroyd CB, Coles MG. (2002). The neural basis of human error processing: reinforcement learning, dopamine, and the error-related negativity. Psychol Rev. 109(4), pp. 679-709. ==

* NOTE: this is actually a really clearly-written, accessible article that helped explain a lot of general stuff. 

[https://docs.google.com/viewer?url=http://www.cnbc.cmu.edu/ibsc/papers/HolroydColes2002.pdf Available here]

The authors specifically relate reinforcement learning to humans. They bring together two previously separate research topics: how an inferred high-level error-processing system in humans may map to to dopamine system used by the basal ganglia and prefrontal cortex. 

* the high-level error-processing system is inferred from error-related negativity (ERN) behaviour seen in EEGs;
* both this and dopamine behaviour seem to be affected by the same stimulus -- namely evaluating ongoing events, learning, etc. 
* the anterior cingulate cortex seem to be important to both models as a motor control filter -- determining which motor command gets access to which motor systems, with results changing over time thanks to learning. 
** specifically, it is the anterior cingulate cortex that is trained to perform better over time due to TD signals, and also elicits an ERN from negative TD errors. 

Here's a diagram of their proposed model: 

[[images/ERN-Model.png]]

'''Method'''

# Develop a computational model (TD model) to simulate ERN behaviour, and run it against two tasks. 
# Run the same two tasks against humans and compare results.
(THANK YOU JAMES FOR THE ABOVE)

*'''1st Experiment:'''

*The Authors designed a probabilistic learning task in which a subject was shown a stimuli and then required to make a two choice decision. They were then given feedback. The feedback was presented in one of three ways.
**1. 100% Mapping: For two of the six stimuli, One of the six stimuli presented was mapped to the left button, and one of the six to the right button. This was 100% as if the subject had determined which stimuli was mapped to the left and which to the right and answered correctly they would always receive the correct feedback.
**2. 50% Mapping: For two of the other six stimuli feedback was delivered at random regardless of how someone responded, so 50% of the time on one stimuli it would be correct and 50% of the time it would be wrong.
**3. Always correct/ Always Incorrect: For the last two of the stimuli, the fifth and the sixth stimuli, the feedback was the same regardless of what the participant responded. The fifth stimuli is always rewarded and the sixth stimuli is always punished.

*The simulation (Model) was set up so that there is an input layer of 6 units which are mapped to the six stimuli. They are fully connected with the five motor controllers (sorry if this doesn't make much sense but I don't fully understand it). When the trial began an input module determined what the stimulus was and then told this info to the motor controllers. Each motor controller in turn had two units which selected for either right or left button presses, the choice was determined by probabilistic means as the unit which received the highest activation was most likely selected. A control filter (In this model, representing the Anterior Cingulate Cortex) Selected one of the motor controllers probabilistically and then used that response for output behaviour. An adaptive critic receives info from the input layer, the output layer and feedback presented at the end of trial and then compares the value of events and outputs a TD error when there is a change in value. This error is propagated in the adaptive critic in a feedback loop, where it helps make further predictions of the environment; the motor controllers where the stimulus control mappings were changed and then finally to the control filter where it trained the filter to select the best motor controller for the current environment. Biologically, the motor control filter maps to the ACC, the motor controllers are supposed to be neural command areas which project onto the ACC and the adaptive critic is the Basal ganglia. The TD error that the basal ganglia (Adaptive critic) produces is then carried by the mesencephalic dopamine pathways and ERN's are produced when the dopamine pathways relay the TD error to the ACC. There are some more technical details but I did not understand them so I shall leave them out.

*'''Results'''

*Human and model results corresponded very well between two of the three conditions and marginally well for the third. In the 100% condition the accuracy increased across blocks and ERN's were larger in response stage rather then the feedback stage. The authors hypothesize that this is due to the system (and presumably the human) having learned the correct mappings in the 100% stimuli relied less on feedback and more on their own mental representation to determine the outcome of the trial. So basically you negatively reinforce because you "Know" that you made a mistake, regardless of the feedback, as you have a mental representation of what you should have done. In the 50% condition the ERN (read dopamine reinforcement) was elicited by feedback and not response. The system waited until the feedback stage before determining the outcome of the trial and reinforcing itself. In the always correct/always incorrect stimuli there was a disjunction between what humans did and what the model did. Both humans and model had very low ERN's to both response and feedback , but in the model this ERN decreased to zero as the experiment was run wheras in humans the ERN remained constant at the low level, never dropping to zero as the model predicted it should. 

--[[Jozef Pisko-Dubienski | Jozef Pisko-Dubienski]] 11:16, 3 May 2011 (PDT)

== Montague, P. Read, Hyman, Steven E., Cohen, Jonathan D. (2004). Computational roles for dopamine in behavioural control. Nature 431, pp. 760-767 == 

[http://www.nature.com.proxy.lib.sfu.ca/nature/journal/v431/n7010/full/nature03015.html Available here] (must be logged in w/SFU ID)

This is a 2004 review article on the state of using TD learning models to represent dopamine/brain functions. Some interesting points: 

* research suggests that dopaminergic neurons showing phasic changes to reward delivery suggest that a "prediction error" used to evaluate summed future reward is being tabulated
** observable pause and burst responses in dopamine neuron firing suggest positive/negative reward-prediction errors
** also represented in research re: appetitive approach behaviour; drug addiction

* refined/extended actor-critic models have been able to address the [http://en.wikipedia.org/wiki/Kent_C._Berridge#Addiction Berridge and Robinson] model, goal-oriented learning, and habit learning
** (see Dayan, P. & Balleine, B. W. Reward, motivation and reinforcement learning. Neuron 36, 285–298 for an extended actor-critic computational model that addresses habit learning. May not be of direct interest, as it has been suggested that habit learning is handled by different neural systems than goal-directed learning.)

* LOTS of work done correlating fMRI output with actor-critic models, eg: 
**  Berns, G. S. , McClure, S. M. , Pagnoni, G. & Montague, P. R. Predictability modulates human brain response to reward. J. Neurosci.
** O'Doherty, J. P. , Deichmann, R. , Critchley, H. D. & Dolan, R. J. Neural responses during anticipation of a primary taste reward. Neuron 33, 815–826 (2002).
** O'Doherty, J. P. , Dayan, P. , Friston, K. , Critchley, H. & Dolan, R. J. Temporal difference models and reward related learning in the human brain. Neuron 38, 329–337 (2003).
** McClure, S. M. , Berns, G. S. & Montague, P. R. Temporal prediction errors in a passive learning task activate human striatum. Neuron 38, 339–346 (2003).
**  O'Doherty, J. P. et al. Dissociable roles of ventral and dorsal striatum in instrumental conditioning. Science 304, 452–454 (2004).

* brain structures ID'd as responding to reward stimuli: orbitofrontal cortex (OFC), amygdala (Amyg), nucleus accumbens (NAc; part of the ventral striatum), sublenticular extended amygdala (SLEA; part of the basal forebrain), ventral tegmental area (VTA), and hypothalamus (Hyp)
** all have topographically organized reciprocal connections to VTA
** ventral striatum has particularly strong reward responses, even to abstract/proxy stimuli such as money
** responses in the NAc will react to changes in reward predictability; 

* critic signals correlated to action selection vs. passive reward: 
** O'Doherty, J. P. et al. Dissociable roles of ventral and dorsal striatum in instrumental conditioning. Science 304, 452–454 (2004).
** shows that dorsal striatum is involved in action selection

* how to represent learning of sequences of actions (eg. driving to the store for milk) that cooperate towards an extended goal? 
** generally accepted that PFC is responsible for extended goal representation and behaviours
** recently suggested that dopaminergic signals from the VTA are responsible for updating the PFC representations
** so new RL models take this into account: "Dopamine Gating Hypothesis", where PFC will not "open the gate" to new representations unless it receives a dopamine signal
** recent work suggests that basal ganglia is responsible for gating effect
** computational models of basal ganglia show that system can learn tasks where hierarchical updating of goals is necessary

== Baker and Holroyd. (2009). Which Way Do I Go? Neural Activation in Response to Feedback and Spatial Processing in a Virtual T-Maze. Cerebral Cortex ==

http://cercor.oxfordjournals.org/content/early/2009/01/02/cercor.bhn223

Neurophysiological. Examined how fERN (feedback Error Related Negativity) and n170, both components of the ERP, impact learning to find rewards. 

fERN: 
* feedback indicating absence of reward influenced fERN only when outcome was not predicted by an earlier stimulus

** when outcome was predicted, it was the predictive cue and not the feedback that influenced fERN

n170: 
* ERP component thought to be generated by MTL
* spatially sensitive to the right MTL physically
* also sensitive to the spatial location of the reward

Conclusion: 
* dopamine theory of the fERN confirmed (rERN and fERN are products of prediction error signals carried by dopamine system, signalling that something's gone bad)
* dopamine and MTL systems contribute towards navigational learning

== MT Todd, Y Niv & JD Cohen (2008) - Learning to use working memory in partially observable environments through dopaminergic reinforcement - NIPS 2008. ==

https://www.princeton.edu/~yael/Publications/ToddNivCohen2008.pdf

They present a simple RL model that includes working memory. Models both the basal ganglia Gating function and the PFC memory function. 

* Gating Framework: series of models that explain how dopamine RL signals work to access the working memory "gate". 
** Previous Gating models aren't TD; theirs is
** Their Gating model synthesizes the actor/critic model with a Partially Observable Markov Decision Process (POMDP)
*** (POMDP addition is useful as it fails to be optimizable at high complexity, and can be tested in that way against humans)
** Reduces the Gating model to a 4-parameter pure RL model

'''Model'''

Consists of a critic, a motor actor, and several gating actors. 
* critic learns to evaluate internal state and based on TD will generate a PE. 
* motor actor chooses actions to send to environment based on current policy & internal state
* gating actors correspond 1-1 with memory element. At each time step, chooses whether to maintain or replace memory based on policy and current state. 

Model based on REINFORCE rather than Monte-Carlo algorithm. 
* REINFORCE is modified for expected discounted future reward. 
* For algorithm(s), see http://www.springerlink.com/content/g553755k783h5g64/fulltext.pdf. 
* Also used used TD(λ)

[[images/Pseudocode.png]]

'''Discussion'''

Their model suggests that domapinergic PE signals can shape working memory representations in PFC. 

Model learns to behave optimally in benchmark 12-AX task.


== Daphna Joel, Yael Niv, and Eytan Ruppin; Actor–critic models of the basal ganglia: new anatomical and computational perspectives; ==
Neural Networks Volume 15, Issues 4-6, June-July 2002, Pages 535-547 doi:10.1016/S0893-6080(02)00047-3  

purpose:
-(this is a literature review)
-to model the decision-making behavior of bees
-In depth discussion on neural basis of basal ganglia

Main Points:
-uses heterosynaptic Hebbian learning rules (synapse can be updated when either the previous neuron, or the next neuron, or neither neuron was active).  Means that the behavior for reacting to one stimuli can change due to a completely different stimuli.  
-uses neuromodulation of synaptic plasticity ("gating of synaptic plasticity between two neurons by the activity of a third neuron")similar to DA-dependent plasticity described in corticostriatal synapses 
Findings:

http://www.sciencedirect.com/science?_ob=ArticleURL&_udi=B6T08-4625JTR-3&_user=955653&_coverDate=07%2F31%2F2002&_rdoc=1&_fmt=high&_orig=gateway&_origin=gateway&_sort=d&_docanchor=&view=c&_acct=C000049301&_version=1&_urlVersion=0&_userid=955653&md5=4f81c487604e3e5389f3848ff5f80653&searchtype=a

-Betty Leung


==Y Niv (2009) - Reinforcement learning in the brain==
Y Niv (2009) - Reinforcement learning in the brain - The Journal of Mathematical Psychology, 53(3), 139-154. PDF 
fm: http://www.princeton.edu/~yael/


New challenges:
-studying how we generalize from experiencing novel stimuli
-in hierarchical actions where it is made of smaller action modules, how do we learn to combine different modules into new actions
-timing issues w/ TD models, which are noisy.  Is the noise also present in the neurons too?
-need better models for inhibition, extinction

==Nakahara, H., Itoh, H., Kawagoe, R., Takikawa, Y., & Hikosaka, O. (2004). Dopamine Neurons Can Represent Context-Dependent Prediction Error. Neuron. 41, 2669-280.==
''Purpose'''
* Reward prediction taking context into account explained through dopamine and TD models

'''Methods'''
* 2 experiments: context dependent and non dependent(50% chance) reward administration
* Monkeys watching light stimulus on the screen and getting reward on some trials. In the second experiment monkeys need to do a saccade in the right direction to get a reward if it is a rewarded trial
* each experiment is accompanied by actor-critic model simulation

'''Model details'''
* 2 models analyzed: contextual and conventional
* 2 free parameters: discount factor and learning constant (set at 0.9 and 0.3)
* In contextual model, c (context) is added to the TD equation (implementing of memory)
**TD =V(s', c) + r - V(s, c),

'''Results'''
* DA to reward(experiment) over PRN(postreward trial number) has the same shape as TD to reward(in simulation) -> TD works as DA
* In the second experiment(context dependent) DA neurons appear to us conditional probability in predicting reward
* Contextual model is better than conventional in simulating the reward prediction, when reward did not come at random but required implementing of memory/context


--Katerina Stepanova