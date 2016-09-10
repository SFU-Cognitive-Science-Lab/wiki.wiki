The models we've reviewed can be placed into two broad categories - models of learned attention and models of nonlearned attention. These can be further divided according to model architecture - while some models attempt to be nominally neurologically based, others simply attempt to replicate behaviour without proposing specific physical correlates of model components.

==Learned attention==

===Neurologically inspired models===

Alexander (2007) examined the temporal-difference model of associative learning, whose error-term has been shown to be an excellent predictor of dopamine activity in the primate midbrain. TD has no capacity for selective attention, and tends to maladaptively attend to irrelevant cues; however, implementing a stripped-down version of EXIT's attentional learning module in an actor-critic configuration enabled the TD model to successfully navigate a simulated environment. Thus, while the TD model can approximate reinforcement learning well, a separate module is necessary for shifting attention away from irrelevant cues.

===Behaviourally inspired models===

The Kruschke lineage of models looms large in this area - EXIT, RASHNL, and so on are all exemplar models that implement attentional learning in some way or another. Denton and Kruschke (2006) examined EXIT's ability to deal with associative blocking effects, and found that attentional learning is necessary for an accurate approximation of human behavioural data.

Exemplar models received further support from Rehder and Hoffman (2005), as the generalized context model provided a much better fit for eyetracking results from a 5-4 category structure task than did a prototype model of roughly equivalent complexity. The model fits were compared not on the basis of response proportions, but through comparing feature fixation times with the dimensional weights predicted by each model. Even in the absence of a neurophysiological component this allows a look under the hood of categorization, so to speak, and provides excellent convergent validity for previous behavioural results demonstrating the superiority of exemplar models for the 5-4 structure.

==Nonlearned attention==

===Neurologically inspired models===

Much of the work in this area touches on issues of initial salience. Zhang et al. (2008) developed SUN, a Bayesian salience model that accords salience to objects that have a low initial probability of appearing and fit it to human data from free viewing of photographs of scenes. SUN's architecture is based on the structure of the superior colliculi, which gives it an air of neurological plausibility. In fact, it performed extremely well, despite knowing nothing about the category-diagnosticity of any scene components.

In contrast, van Diepen and d'Ydewalle (2003) did very little actual modeling. Instead, through a behavioural experiment on scene perception they were able to demonstrate that information about potential extrafoveal saccade targets is gathered very early on (within the first 100ms of a fixation). Contrary to theories of serial attention, this finding vindicates the idea that much scene processing happens in parallel.

===Behaviourally inspired models===

It is a mystery !!