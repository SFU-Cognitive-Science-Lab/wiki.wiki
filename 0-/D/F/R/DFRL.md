== Dynamic Field Reinforcement Learning ==

This project introduces reinforcement learning to the neural dynamics of the UCM.

'''''Last Week:'''''

Using Asana now for To Dos


'''''This week:'''''

Using Asana now for To Dos


'''''Two weeks from now:'''''


{{todo | Implement reward w/tdError function. | Jordan}}
* working on this now.

{{todo | Implement feedback processing | Jordan}}

{{todo | Implement a reward and state based manipulation | Jordan}}

{{todo | Implement a 'G' like node. | Jordan}}


'''''Feel good completion list'''''

{{todo | Comment the visual field code better and finish Strogatz chapter | Jordan}}

{{todo | Finish visual field wrapping. | Jordan}}

{{todo | Make a confirmatory feedback branch of the model. | Jordan}}


{{todo | Sync time-steps to saccade execution time to get realistic trial time comparisons. | Jordan}}
* Done

{{todo | Sort out saccade/fixation issue. | Jordan}}
* Done. Graphs are up.

{{todo | Finish detailed lit review of Kakade and Dayan (2002) | Jordan}}
* Done

{{todo | Finish lit review of attentional shroud paper | Jordan}}
*Done.

{{todo | Separate lambda from tau in the field equations | Jordan}}
*Done.

{{todo | First read of attentional shroud paper | Jordan}}

{{todo | Introduce an impatience parameter that controls self-decision timing in the DFT model. | Jordan}}
* This parameter and the category neurons will feed into a motor neuron that summates that activation and ends the trial with a click when a threshold is reached.

{{todo | Make a git repo on the server for the DFT code. | Jordan}}
* Done. ssh://server@cslab.psyc.sfu.ca:22/Users/server/Documents/git/dft.git

{{todo | Resolve probability of fixation issue | Jordan}}
* Zeros were not being summed in my analysis script.

{{todo | Finish commenting the code | Jordan}}
* Done.

{{todo | Simulate the model on Westgrid to obtain average model behaviour | Jordan}}
* This was done and the graphs are below.


{{todo | Provide graphs to Mark for grant | Jordan}}
* Need to do this better in the future.

{{todo | Test the results of the self-decision changes on WestGrid.. | Jordan}}
* Done. Results below.

{{todo | Take the 700 time step cap off. | Jordan}}
* Done. Results below.


== Log ==

--[[Jordanb | Jordanb]] 12:37, 9 June 2012 (PDT)

To be clear, the IOR 5 graph that looks somewhat decent is a result of the June 5 git update. It has the rule system on, lateral pref on, and IOR set to 5. The plot itself is actually quite interesting because if we imagine a learning system as distinct from an attention system based on reinforcement learning this is the kind of plot we would expect.  The learning system is operating at differential speeds between conditions but the attention system is optimizing based on primarily confirmative feedback (we know this because the accuracy at the point of optimization is very low). Including a plot like this for comparison purposes on the thesis would be instructive so that people can get a sense of the different kinds of predictions different systems make. It's also instructive in the sense that the ability to distinguish utility of feature locations comes out early from a simple Hebbian based lateral distinction mechanism. In some way this mechanism could describe the value function of a reinforcement learner. 

This is not to say that these curves are the only ones that could be produced with a reinforcement learner, especially given that learning is happening in a very particular way in Tempus, but the separation of the performance from the attention has to account for fitting the two together in a realistic way. Tempus on the other hand is generating optimization from the same weight matrix that controls performance, which makes the fitting process more about the joint harmonization of performance with attention parameters. This process constrains the number of models that can produce good learners while at the same time deploying human-like attention. 
--[[Jordanb | Jordanb]] 12:37, 9 June 2012 (PDT)

Tested the IOR differences on optimization.

At a connection strength of 5:

[[images/DftIOR5.png]]

And at 2:

[[images/DftIOR2.png]]

This leaves the problem of scaling the effect.

In mid May, learners were obtained in the confirmative condition from the implementation of several forms of Hebbian learning and a number of parameter considerations. These learners showed no form of optimization whatsoever though. It wasn't until lateral inhibition on the connections from the preference neurons to the visual field was implemented that some form of optimization could be seen:

[[images/AggregateDFT.png]]

The issue from here was getting the confirmative condition to learn faster and having the optimization correspond to learning in a way that made sense. It's clear that the lateral inhibition mechanism is responsible for the optimization in a way that is disconnected from the overall performance of the model. A number of different settings and combinations of settings were attempted: faster learning rate, increased connection strength between categories and click neuron, higher fixed point click neuron threshold, simple lateral inhibition on feature to category weights, varying levels of self excitation on the feature neurons…none of this seemed to work and usually only hurt the performance of the model.

Yesterday I implemented a very complicated piece of code that started out as 'intelligent lateral inhibition on the output strength of the feature to category weights' but I think is more aptly described as an 'emergent rule system'. The problem this system is trying to solve is domination of one category over another with overlapping features. When one category is learned faster than the others, it interferes with the models ability to even try the other category at all. So what this system does is weight individual feature to category associations by the lateral feature associated with the same preference in the alternative features. What this means is that if feature 1 being 0 is associated with feature two being either 0 or 1, then those 0 or 1 values will be activated by each other to the extent that feature is a distinguishing feature and to the extent that that lateralized component is distinguished. At a high-level, this means that categories have an internal pressure to segregate their components and find those points of distinctiveness if they share features with other categories. The result of this is better learning of the model but still less than ideal optimization:

[[images/DftRule.png]]

What I believe to be the final step in tying the attentional performance of the model to its accuracy involves a more gradual increasing of pressure on the preference neurons as the weights accumulate and a better ability to overcome the IOR. So currently I am running simulations with lower IOR levels to see the effect. Preliminary results indicate more extreme optimization but I'm unsure if it's following the right temporal pattern.

--[[Jordanb | Jordanb]] 15:41, 10 April 2012 (PDT)

After considerable thinking, code commenting and testing, I believe the best way to solve this problem is to essentially completely restrict the spatial field to 200:400 of the overall size and make any movements to the left or right, wrap those points on the field. This is very complicated and I will make a post shortly that explains the approach I'm going to take with this.


--[[Jordanb | Jordanb]] 04:45, 22 December 2011 (PST)

Summary: The latest update which has just been pushed to the Git origin correctly scales Tempus to human like saccade and fixation timings. There is good accuracy and the motor-click neuron is correctly implemented using a double-well potential function. The influence of the feature hypothesis layer had to be toned down a little as it appears to have been creating too much conflict, resulting in many misfired saccades.

Details: The self-decision component needed to be changed to use a double well potential function. Previously I had created a bit of a kludge for this by observing the behaviour the neuron and having it click at a particular activation in addition to one category neuron being active at a particular level 6 times in a row. Mapping out the isolated threshold needed to reach the active attractor using the function plotted here:

[[images/Threshold-calculation.png]]

resulted in picking the value 2 as the threshold for the motor-click neuron. When I actually went to use this value it didn't work properly. This is because external input to the neuron, modeled as the category nodes and impatience parameter, appeared to modify its attractor towards 4. Choosing this value worked in any event.

A separate issue was highlighted by the impatience parameter and the c_sacc weight. Time shifting tau was having completely unpredictable effects on the behaviour of the model. I was able to narrow down a big problem which was that the degree of shifting on the visual field is pegged to the timestep of the saccade. So, if you messed with the timesteps of the saccade, as tau would do, you would end up screwing up the landing of a particular saccade. Once I made these proportional, saccades started hitting their targets again. Paul pointed out that what this meant was that tau was not being included in the saccMetricsIntegrator function that uses c_sacc. This was remedied.

Further, tau was not being included in the impatience parameter calculation. The shape of this function was reconsidered and something more along the lines of a logarithm was chosen, with a coefficient that included tau in the calculation.

After all of these changes were made, the model reverted to a type of behaviour I had not seen in a while. That is that the model was making great fixations up until learning, at which point, saccades just started missing their targets all the time. I was really at a loss for how to explain this but decided that the influence from the feature hypothesis layer must be high enough to really mess up the saccade programming later in the simulation. I adjusted the connection strength from 2 down to 1.5 and this fix the problem quite nicely. 

The plots for the resulting model are presented below:

[[images/Acc.png]]

[[images/FixDurations.png]]

[[images/SaccTimes.png]]

[[images/FixIrr.png]]

[[images/TrialDurations.png]]


Notice that the fixation durations and saccade timings are corrected and relevant features are even fixated longer in the last 48 trials. Why this resulted as consequence of the changes made is unknown. Further, I do not have a good answer for why irrelevant features are fixated for less time in the first 48 trials. I made this window even smaller and the effect persisted, even at 3 trials! This is utterly mystifying and needs an answer.

The data file containing the 10 simulations can be found here.

[[images/10-ET3-122220111.zip]]


--[[Jordanb | Jordanb]] 15:10, 5 December 2011 (PST)

In trying to line up model timesteps with experiment milliseconds it became necessary to look in to timing saccades. I noticed that we already we're doing this and in fact that was the basis for the fixation durations we were working with. The problem is that what I had thought were fixation durations were actually saccade durations. I'm not sure how I missed this; there's an old line of commented code in the model calculating fixation durations this way so I must have assumed they were timing fixations.

The good news is that this new data appears to indicated decreases in both relevant and irrelevant fixation timings. I'm still working out the kinks but in the incorrect saccade calculation, saccade timings should a moderate decrease in relevant and a moderate increase in irrelevant saccade durations. We still have yet to explain the overage in the irrelevant fixation durations in the last 48 and the difference between the two in the first 48 but this is positive news. 

[[images/10selfET3.png]]

Fixation durations for 10 self-timed ET3 on normal settings.


In order to sync the timesteps to milliseconds I cut tau in half to see what effect that had. Because I had not simultaneously increased the impatience parameter this resulted in many more fixations but roughly equivalent trial durations and not very good learning models. Fixation duration time also decreased accordingly. Increasing the impatience parameter had the effect of cutting the trial durations but the performance appeared to be even worse. At the moment I'm running 30 models with an increased tau and decreased impatience such that trial durations should increase, as should fixation durations. 

[[images/Tau5.png]]

Tau set to half what it is normally. 

Part of the reason I want durations to increase is that it appears that we are on the low end of timings. Human fixations are around 300 ms. Ours are much shorter as can be seen. A possible question might be whether there is a relationship between saccade times and fixation durations. Perhaps the expected duration of a fixation influences the speed of getting there.



--[[Jordanb | Jordanb]] 05:22, 9 November 2011 (PST)

Finished analyzing 10 simulations from WestGrid:

[[images/Trial-time10.png]]

[[images/Accuracy10.png]]

[[images/Optimization10.png]]

One question that comes up for me is why the trial times drop off before the optimization? That might be worth checking out in the human data.

--[[Jordanb | Jordanb]] 02:45, 9 November 2011 (PST)

I modified a number of components of the model before sending it off to WestGrid tonight. In order to remove the upper bound time limit of 700 timesteps, I realized that something needed to be done about the impatience function; the curve was all wrong. Rather than have a sigmoid shape it needed to be much more like an exponential. I accomplished this with a few tweaks to the input_impt function. Additionally some kind of self-sustaining peak detection was needed for the click neuron. It appeared to be clicking off false alarms and ultimately interfering with learning. I've made it so the model needs at least 7 threshold crossings in a row before it will click. This could be a cool parameter to play with in the future. 

[[images/New-impatience.png]]
 

--[[Jordanb | Jordanb]] 12:37, 7 November 2011 (PST)

Lots to report this week. It was agreed that I would
add some kind of impatience parameter, in conjunction with a motor neuron
that summates input from the category neurons and the impatience neurons
before making a 'click response' decision. I implemented this and created a
few graphs showing that it worked but was initially discouraged because it appeared
to be interfering with learning. That may have been just a one off though, so I need to test the whole thing on WestGrid. I also added a git repo here: ssh://server@cslab.psyc.sfu.ca:22/Users/server/Documents/git/dft.git

[[images/Et3Phase2.png]]

[[images/1009.png]]

[[images/DFTtrialDuration.png]]

[[images/Accuracy2dft.png]]

[[images/Probfixirrel.png]]

[[images/ImpatienceLevel.png]]

[[images/MotorNeuronMesh.png]]


--[[Jordanb | Jordanb]] 18:26, 25 October 2011 (PDT)

I discovered the problem with the optimization and probability of fixating irrrelevant measure: zeros were not being summed in the numerator. It's as if the model replaces irrelevant fixations with misfires, heh.

[[images/DFT-optimization.png]]

[[images/DftProbFixIrrel.png]]


--[[Jordanb | Jordanb]] 11:41, 24 October 2011 (PDT)

In order to produce the within trial fixation probability graphs used in Calen's thesis, one must use the file FixProbFormatUpdate.m. This file takes as input, a data structure containing saved simulations. It's  pretty simple to convert the existing data structure system to this system - I left a comment in the file itself about this. I'm considering changing how I've coded the matrix saves from the westgridized version of the model to save in the exact way that FixProbFormatUpdate wants to accept data structures but I'm also not a huge fan of that method so we'll see.

Additionally, I created fixAnalysisSem.m, this file like the fixAnalysis.m before that did not record the individual scores and was therefore unusable in terms of producing a standard error of the mean, takes one of the dft grandOutput files as input, and produces a bar graph of the relevant vs irrelevant fixation durations in the first (48, or quarter, or half or whatever) and the last equivalent amount of trials. 

Mark noticed a few differences between the fixprob graphs I created and the ones used in Calen's thesis. This is a consequence of the fact that our data was different, Calen did his analysis on 15 sims, whereas I did mine on a batch of 60 from Westgrid. Calen pointed out that I also needed to check that the WG60 were in fact learners, and to only use learners in the analysis. I coded a quick script that I put in the bottom commented out section of dftAnalysis.m that checked this. Indeed, all of the models were learners, using a 9 in a row correct criterion.


--[[Jordanb | Jordanb]] 01:02, 19 October 2011 (PDT)

Created a script called fixAnalysis.m that plots the fixation durations over time in the experiment. Looks great!

[[images/FixDurationsET3.jpg]]



I ran data analysis on the UCM, with 60 simulations each of ET3, SSHRC272, and SSHRC360. Here are the results. These need to be verified.

[[images/Ucm-et3-eb.jpg]]

[[images/Ucm-et3-optimization.jpg]]

[[images/Ucm-learning-curve-et3.jpg]]

[[images/UCMsshrc272acc.jpg]]

[[images/UcmSSHRC272eb.jpg]]

[[images/Sshrc272opt.jpg]]

[[images/UcmSSHRC360eb.jpg]]

[[images/UcmSSHRC360learning.jpg]]

[[images/UcmSSHRC360opt.jpg]]



== Literature Reviews ==

--[[Jordanb | Jordanb]] 15:06, 3 April 2012 (PDT)

'''A Generalization of Hebbian Learning in Perceptual and Conceptual Categorization. Harry Foundalis (2006).'''

* Purpose: Explain the connection between Hebbian Learning and general category learning.

* Method: Demonstration of Hebbian learned linguistic connections to subsymbolic concepts.

* Citation: Foundalis (2007) argues persuasively that basic Hebbian mechanisms (sigmoid activation/forgetting and time decay), similar to the type illustrated here, are in effect replicated at higher-levels of abstraction and may be all that are needed, provided the right environment, for rich semantics. It's Hebb all the way up, to turn Russell's aphorism on its head. 

The noise that comprises that difficult initial slope of the sigmoid in higher-level learning as comprised of those chunks that initially best-fit data-points (think k-means) but may decay like the break up of a glue part or role in Letter Spirit.

* Ideas: Noting that sigmoids are used because it should be hard for noise to cause an activation and also hard for heavily reinforced activations to be forgotten (slow tails).


--[[Jordanb | Jordanb]] 20:03, 13 January 2012 (PST)

''Towards a cognitive robotics methodology for reward-based decision-making: dynamical systems modelling of the Iowa Gambling Task'' (2010). Robert Lowe, & Tom Ziemke.

This paper is an in depth analysis of the kind of architecture that would be most neurobiologically plausible for the Iowa Gambling Task. For a number of reasons they suggest a type of dynamic field model that incorporates reinforcement learning as the most appropriate and believe that this task is a meaningful next step in the development of cognitive dynamic field models. It is not a model per se, but it gives an enormous and in-depth treatment of the problem and is a must read again if I want to continue doing RL-DFT integration.

The Iowa Gambling Task consist of four decks of cards, two of which have a large reward/penalty attached to drawing cards from them and two of them have low reward/penalty attached to them. The large cards are negative over time and the low cards are positive over time. Participants in this task, with no cognitive impairments, typically draw from the large cards initially but learn not to over time. Bechara and Damasio have claimed this as evidence for 'somatic marker theory' as apparently people with different types of impaired responses to body signaling interfere with performance.

Go/No-Go tests are ones where you proceed only when both the 'go' condition is met, and the 'no go' condition is met. Wikipedia gives an example of a tennis ball that fails the test if it DOES go through a small hole or doesn't go through a large hole. It takes some thinking about to see the logic of that.

The authors cite a number of reasons to see the IGT as translatable into a Go/No-Go reversal learning task. Reversal learning just means switching the stimulus-response matches. 


----



''Testing the Dynamic Field Theory: Working Memory for Locations Becomes More Spatially Precise Over Development''. Anne R. Schutte, John P. Spencer and Gregor Scho ̈ner


A and B Sandbox Experiment

A toy is buried at an "A" site and children at varying levels of age are asked to search for it. This is repeated 6 times for A trials and 3 times for B trials. With a longer delay between being burial and being asked to search for the items in the 'B' field, children at younger ages display larger levels of bias towards the 'A' location.

Architecture

Spatial working field, represents extant inputs. A memory field accrues a peak of activation based on the number of presentations to an input has to a particular location on the spatial working field. Recurrent connections from the long term memory field will cause drift over time for the reason stated:

"the left edge of the self-sustaining peak overlaps with the right edge of activation in the memory input (Figure 1c). This extra boost of input activation on the left edge of the self-sustaining peak recruits new neurons into the locally excitatory interaction and causes neurons on the right edge of the peak to drop out because of lateral inhibition. As this process continues during the memory delay, the peak systematically drifts to the left; the peak is attracted toward the site that receives the maximal input, in this case, the site associated with the A location."


Manipulation

The researchers manipulate both the distance between the A and B sites and also the sharpness of the activations on the spatial working memory field. The child's reach depends on these two factors as well as the length of the time delay between burial and search. Larger distances eliminate the effect. Sharper peaks eliminate the effect. Longer lag times increase bias towards A, assuming any bias is possible. 

Nature of the activation peak changes

Sharper, narrower peaks are more stable "because sites to the left and right of the peak are more effectively inhibited". The developmental idea here is obvious, 'interaction in SWM become more spatially precise over development". Broad, stupid peaks, are more prone to drift from interactions with other fields. 

How can we apply this

If we make an analogy between child development and category learning than we should see more precise peaks of activation somewhere. This should cause less drift in some field. How does this match up? Drift could represent uncertainty. Sharper peaks on the visual attention field over the course of learning could affect the saccade system in some way. This would mean having to parameterize the sigma of the guassian. This would also implicate visual discrimination processes as a component of the system, a nice little tie in with perception.



----



''A Dynamic Neural Field Model of Visual Working Memory and Change Detection'' - Jeffrey S. Johnson, John P. Spencer, Steven J. Luck and Gregor Schöner

This model has been lit reviewed before [[images/http://cslab.psyc.sfu.ca/wiki/index.php/Dynamic_Field_Theory#Johnson.2C_J._S..2C_Spencer.2C_J._P..2C_Luck.2C_S._J..2C_.26_Sch.C3.B6ner.2C_G._.282009.29._A_dynamic_neural_field_model_of_visual_working_memory_and_change_detection._Psychological_Science.]]

[[images/Vwm-change-detection-diagram.png |  500 px]]

The important thing to note is that things that are close in metric space, will have an additive effect that reduces the effect of inhibitory projections. This is useful to keep in mind. That's all I'll say here as I've lit reviewed this before.



----

--[[Jordanb | Jordanb]] 11:39, 18 June 2012 (PDT)

''An embodied account of serial order: how instabilities drive sequence generation'' Yulia Sandamirskayaa, Gregor Scho ̈ner

Research question: Carrying out tasks in a specific order is often crucial for the effective completion of the task. How can that be done in DF theoretic terms?

[[images/Model-arch.png  |  500px]]

Method: An action field, a condition of satisfaction field and a perception of CoS field work together such that the CoS field requires both an action and the perception of its completion to cross its threshold.

Three things stuck out to me about this article.

1. The method of state tracking. This is done using a system of ordinal nodes and memory nodes. This diagram explains it all, better than I could in words:

[[images/State-tracking.png   |  500px]]

2. The method of gauging the condition of satisfaction. 

A peak associated with a particular ordinal node is generated during the learning phase, that must be matched for a given state in order for destabilization to occur and the next action to begin. Pretty nifty:

[[images/Cos-matching.png  |  500 px]]

3. The learning method. During learning the colour is presented to the perception field and a corresponding action is undertaken. Synaptic weights connecting both the action and colour to the ordinal nodes and the condition of satisfaction field are strengthened. This associated a particular ordinal node with a particular condition of satisfaction and only when, during sequence production the combined force of the colour perception and action field peaks can act to destabilize the peaks condition of satisfaction peak which allows for the next action in the sequence to be carried out. 


Citation: Serial ordering effects have been demonstrated in DFT models.

Ideas: I'm not exactly sure how this could be applied to our system. The authors claim this is not a standard supervised learning task, but it really seems like it is. We would in effect have to teach a person the appropriate saccade sequence for a given category by…?



----


''Minija Tamosiunaite, Tamim Asfour, Florentin Wörgötter. Learning to reach by reinforcement learning using a receptive field based function approximation approach with continuous actions. (2009)
''

Dayans was involved in this paper and there are a number of good references in this paper. 

This model is controls a two joint arm with two degrees of freedom at each joint. It is considered a visual servoing task.  This has a tie in with place learning in rats. They structure the reward space as well. 

Ultimately the model controls movement direction and movement amplitude. It does this by reinforcing 4 dimensional angle vectors with component azimuths. These 4d vectors contain the elevation and azimuth shifts for each of the joints. These are simple increases and decreases on any given iteration.

The model compares a few different methods but they relatively similar in a number of ways. It might be worthwhile to remember that Q learning learns about exploratory strategies but always use the exploitation strategy, all through Q(s,a) updates.

10,000 input kernels, attached to 8 motor units (presumably 4x2 actions possibilities), form the state space. The kernels represent the method of function approximation. They are spheres in a 3d space and the they overlap. They represent a fuzzy location of the arm in space. The learning is best described here:

"For each angle, two actions ai,d are possible: increase or decrease. Let us say the current state is described by angles s = (α1 , φ1 , α2 , φ2 )current and some action a (increase or

decrease) is chosen that leads to a state s' = (α1 , φ1 , α2 , φ2 )next. In our learning framework, the change in the value θα1 (a) of that state-action pair follows the mean across all activated kernels of s′…"

I think reward is just calculated as differential euclidean distance (how much closer between this trial and last) between the tip of the arm and the goal. It uses the Jacobian matrix for distance reduction. There are punishments for getting to close to the boundaries.



----




''Gross, H.,  Stephan, V., &  Krabbes, M. A neural field approach to topological reinforcement learning in continuous action spaces. (1998)''

A function approximator is necessary for continuous action spaces because they can generalize rewards to other ares of the state-action space.

Different function approximators have different effectiveness for different problems (obvious).

The neural gas in this project clusters the high dimensional input (8 real-valued metric spaces).

Only a small number of neurons are needed per dimension, apparently because of the selection principle and topological coding.

Actions are selected as a function of the centre of gravity of a winning blob.

Additive superpositions are used to determine the winning action based on action value inputs and a Boltzmann blob. I believe this happens on the static motor map, and the actual neural dynamics that select the winner take place on the dynamic motor map. 'additive superposition' though? I mean, what?

This is considered a hard RL problem because reward is only obtained in the final state. This makes the toy model a good analogy for this. 

The task in this project is to get to the target state fast, because there is a perforation in the energy tank, but also to 'land softly' as determined by a very precise angle of approach to the target. As you can imagine, the action dimensions are speed and angle.

I believe that angle is inferred from the combination of of colours detected by the camera. The target is painted on its interior with different colours (I still don't understand the need to use opposing colours?).

The target is not explicitly coded, again, the target has to be 'discovered' by obtaining the right activations on the colour input fields. These activations are 'fit' to the colours of the target angle?

The schema on page 1994 is important. It describes the flow of the model. Understandably, there is an 8 dimensional input space. This is weightedly connected to the first state map. The neural gas does something to generalize the activation on this statemap, to the successive coordinate in that statemap. The activations from these two coordinates appear to feed into another statemap that is a low dimensional vector of neurons it looks like. This second state map is weightedly connected to the static motor map which has the aforementioned two dimensions. In theory this would simply choose an action, using the joint force of the current trial and the preceding trial. A 'guassian blob' is randomly placed on the static motor map. The combined activations on the static motor map drive a winning peak on the dynamic motor map. This is the subsequent action. This action delivers a new coordinate in the input space and the process is repeated until a reward is claimed.


----


''R.J.C. Bosman, W.A. van Leeuwen*, B. Wemmenhove. Combining Hebbian and reinforcement learning in a minibrain model. (2004)''

This paper is not really speaking to the kinds of problems that we want to address with eye movement data. The goal of the paper is to address a problem that occurs when the hidden layer of a neural network is constrained in size such that the new patterns overwrite old patterns. Evidently adding a Hebbian term to the reinforcement learner component of a neural net reduces the path interference caused by learning new relations on already written memories. This is kind of interesting to keep in mind if you ever need to write a constrained neural network for some reason but essentially useless in any real world application where computational resources are cheap.