--[[User:MikeWood|MikeWood]] 09:44, 5 August 2009 (PDT)

[[Modeling Review Summary]]

--[[User:CalenWalshe|CalenWalshe]] 10:56, 16 July 2008 (PDT)

[[Modeling Lit Review]]

[[RashnlDocumentation]]

--[[User:MarkBlair|MarkBlair]] 07:35, 4 July 2008 (PDT)
* I gave Calen all my old matlab files for modeling with RASHNL (from the Blair & Homa (2005) paper). He has been trying to sort out the necessary Experiment Structure that the model - which is a function - takes as input. He has also been working on  getting the attentional allocation on every trial recorded, so that we can compare it with human subjects.

* Today was a good day. The model is accurately classifying stimulus. I looked briefly at attention weights and they seem to develop in a comprehensible manner. 
 Next steps: 
     1. Make functions for easy visualization of data
     2. Incorporate a criterion value 
     3. lots more to come


Tuesday July 8, 2008

A new model was created, RashnlET3 was constructed that will process ET3 data. The change in category structure did not have an impact on the model's performance. It still makes perfect classification rapidly. 

Other changes: 

1. Modified choice probabilities to a deterministic selection of categories. 
*Choose a random # and select the probability weighted category that it falls 	closest to


Next steps: 

Look at optimization. 

*Use Marcus' method of determining optimization and see how the model optimizes. 

Look at the parameter space

*Interested to know if there are any parameter values that will produce results similar to those that are observed from our subjects.

--[[User:CalenWalshe|CalenWalshe]] 11:42, 8 July 2008 (PDT)

Added Criterion data structure

--[[User:CalenWalshe|CalenWalshe]] 12:24, 8 July 2008 (PDT)

Investigating strange results.

The attentional allocations for ET3 are producing odd results in my opinion. One of the dimensions that determines A1 and A2 categories is being pushed below any other dimension, even the B1 B2 dimension. This doesn't make any sense because it is just as diagnostic. Could have something to do with presentation order, I'm investigating.

--[[User:CalenWalshe|CalenWalshe]] 14:06, 9 July 2008 (PDT)

* Sorted out the strange results. Attentional distributions are regular. Dimension 1 stays high, and 2 and 3 are lower and equal which is to be expected. Parameter settings have quite a large influence on this. Some settings will cause the network to settle into strange attentional patterns while still learning the category structure. An exploration of the parameter space will have to be made at some point.

*Check out attention plot
[[images/Attention.jpg]]

--[[User:CalenWalshe|CalenWalshe]] 16:03, 9 July 2008 (PDT)

*Built an optimization analysis tool. Predictable stuff, optimize mostly at the beginning. Also, the optimization fluctuates throughout the experiment. This would make sense given that the model is a stimulus specific attention model. 

*Here's the plot of optimization: 
[[images/Optimization.jpg]]


--[[User:CalenWalshe|CalenWalshe]] 13:50, 10 July 2008 (PDT)

Check here for project documentation: [[RashnlDocumentation]]

--[[User:CalenWalshe|CalenWalshe]] 11:46, 15 July 2008 (PDT)

Doing a lit review. Looking for ideas regarding how and what we might want to model given the results we have been observing. 

*Check [[Modeling Lit Review]] for details