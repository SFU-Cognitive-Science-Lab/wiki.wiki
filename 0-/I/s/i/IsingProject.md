This is Jordan's exploratory project in using a 2d ferromagnetic ising model to account for global and local perceptual forces in a category learning task. These models have been used successfully to model population tax evasion dynamics, group opinion formation, retinal neuron dynamics, financial market dynamics and a number of other cultural-level phenomena like racial-segregation and language change. The original inspiration for using these models to model psychological phenomena was taken from a program called Copycat which uses an ising model to generate probabilities for the selection of competing labels. 

'''Model Formalism:'''

<math>1/(1 + e^(-2\sum_{i=0}^nE_{total}/T))</math>


'''Problem Background - Probability and Perception'''

As the title indicates, the question to be addressed here is how a probabilistic phenomena manipulates, distorts or composes a perception. In the simplest case we may look at a stimulus that we believe to be a crow, and see it as blacker than the hawk it actually is. Or we may not. Perception theorists refer to this kind of distortion as assimilation towards a category mean. In the case where a perceptual dimension is seen as being more distant from the category mean because of incongruencies on other dimensions, that dimension is said to be contrasted. 

As they currently stand, most models of categorization do not account for assimilation and contrast effects, seeing this as separate problem entirely. In these models each dimension is perceived independently of the category decision suggested by the grouping of the dimensions. There are circumstances however where treating these dimensions as independent will yield incorrect categorizations because the dimensional interactions are so non-linear.

Consider for example the identification of a mess, storm, container.....

The method employed here to study these interactions is to first establish that people can have their perceptions distorted proportionately to perceived category membership as opposed to using something like a soft-max rule and then to manipulate the degree of distortion by manipulating the abstraction of the category. 

One method of indirectly measuring probabilistic perception is to do to probabilistic sampling. Over a spread of categorization trials it's possible to obtain the same results as a distorted perceiver but this grows increasingly challenging with every added perceptual dimension and level of abstraction. 

One question that arises in thinking about this kind of thing is whether or not the perceptual shifting is proportionate to the belief of category membership or an all or none kind of phenomenon. In the example of the crow and the hawk, would more uncertainty about the crows category membership lead one to see it as less black?

There is another case in which this is relevant, dimension inference (Sustain has this)

'''To Do Lit Reviews:'''



#3. Grabowski a, Kosinski R. Ising-based model of opinion formation in a complex network of interpersonal interactions. Physica A: Statistical Mechanics and its Applications. 2006;361(2):651-664. Available at: http://linkinghub.elsevier.com/retrieve/pii/S0378437105007296.

#5. Schneidman E, Bialek W. Ising models for networks of real neurons. Distribution. 2008;(3):3-6.



'''To Done Lit Reviews'''



== Generalized Ising Model for dynamic adaptation in autonomous systems. ==


- Semi-relevant.

- this literature area is known as thermodynamic formalism of complex systems

- gives a large list of areas where statistical mechanics have been applied and psychology is not one of them

- the main point here, that may have some utility is the formalism for the generalized issuing model (Potts model). This model uses 3 states (target present, no present, unexplored).

- It doesn't seem to match up with my idea of overlaying different ferromagnetic maps to represent bivalent relationships. Instead this appears to want to add more variables into a single ferromagnetic map. Weird and confusing. I do need to sort this out, possibly with an email to Melanie Mitchell or James Marshall.




== Evolutionary models of color categorization based on discrimination ==


- Semi-relevant

- Two competing ideas - physiology based color perception and relativist based color perception. Very different in nature from the contrast vs frame of reference debate.

- name signals and game theory have an extensive history int he literature

- the Munsell color shart is divided into chips the represent 'jnd's' (just noticeable differences).

- several types of learners are developed based on the idea of grouping jnd's together under a common category label

individual learners:

- memoryless learner - when comparing two jnd chips from the appropriate vector place between now and the previous classification (individual learner), if the they align, no change is made, if they are different, random colors are chosen for both.

- smoothing learner - same game but rather than a random color upon failure, it is the next color label on the line that is chosen.

- reinforcement learner - every color chip is given a probability vector that is as long as the number of color categories. That vector contains the probabilities that that chip is a member of that particular color. A successful comparison game will add 1 to the appropriate category component of the chip vector and subtract 1 from a randomly chosen other component.

 - rl2  - same as before but a failure enhances all other categories by 1/(m-1) m being the number of color categories.

- memoryless learners do not approach optimal 

- smoothing approaches optimal but categories can be lost

- rl's are pretty much optimal but do not completely converge for m > 2

population learners:

- in general the same results hold

- the rl's can improve by using a probabilistic teacher. So whichever chip wins a discrimination game (the learner is presented with two chips and if it categorizes one correctly with the Ksim of another that it classified incorrectly, than the winner becomes the losers teacher).

- an interesting way of incorporating a kind of 'perceptual memory' into these games using icon chips.

- I found this article from an interesting phrase. 

The success rate in a discrimination game is maximized where:

<math>S=\sum_{j=1}^n\sum_{||l-j||>Ksim}(1-δfj,fl)</math>

The Kronecker symbol holds fj,fl to be 1 if they're equal and 0 otherwise. So What this formula says is every chip to add 1 every time the learner sees classifies two different color chips as different.

The paper describes this as the Hamiltonian of a one-dimensional Ising Model - CRAZY!

Questions:

1. Can I replicate a result from this paper using a unidimensional ising model?

2. Could it be the case the color labels are chosen because those colors distort in reliable ways, given the contexts they are used too?





=== Zaklan G, Westerhoff F, Stauffer D. Analysing tax evasion dynamics via the Ising model. Journal of Economic Interaction and Coordination. 2009;4(1):1-14. Available at: http://www.springerlink.com/index/10.1007/s11403-008-0043-5===

- they define temperature as a measure of how random people will behave as opposed to stepping in line with their neighbours. 

- the authors like the ising model because it puts so much pressure on someone to conform

- the -1 and 1 states are cheaters and honesters accordingly

- they used a 1000 x 1000 grid

- 4d local neighbourhood, the authors do not use a global magnetic field which they casually refer to us something like the mass media. 

- as a test, set the univalent model to be global only, see if you can recreate the following probabilities:

T = 2

I = - 4 --> .982014

I = - 2 --> .880797

I = 0 --> .5

I = 2 --> .982014

I = 4 --> .982014


- recreate the graphs on pg. 5


1. Create a 1000 x 1000 matrix of points 

2. Create a loop that gets the probability of state changes for each item in the matrix.

3. Run the probability determination for each node.

4. Audit 5% of the nodes. If you get a cheater, switch that node to honest and hold it there for 10 iterations.

5. Plot the percentage of cheaters over say 300 iterations.




=== Gilchrist AL, Radonjic A. Visual computation of surface lightness : Local contrast vs . frames of reference. :1-10. ===


- black and white can, despite naturally reflecting very different levels of light, can have that reflectance level manipulated.

- several kinds of images can demonstrate very easily that luminance is not enough to explain perceived light levels

- two different theories that try to explain this, contrast vs. frame of reference

- Wallach (1948) proposed that neighbourhood luminance ratio determines the perceived lightness. - they use lateral inhibition as the modeling mechanism.

- frame of reference theorists have proposed a wider context is needed. The lightest part of the context will serve as the white anchor. From this, luminance ratios are then perceptually calculated. 

- the authors experiment by making these two theories come into conflict and seeing which prevails. On pg. 4 it is very easy to see that the local contrast effects are subordinated to the context. 

- the authors make the claim that the rules of frame of reference luminance  calculations are "well worked out". I find this incredibly difficult to believe.

- this paper leaves me with several questions:

1q. How does my conception of the Ising model account for these kinds of frame of reference effects?

1a. My initial thoughts on this are to create two difference vectors. One contains the bottom-up actual luminance values for each point in the field. The second maps higher-order colour influences if there are any. The vectors are the same size but one would expect the higher-order vector to contain larger local groups of homogeniety due to chunking i.e. [1,1,1,1,1,-1,-1,-1,-1,1,1,1] where the shadow falls.

The ising calculations are done for both independently and then those summations are added together once again to get the final influence. 

The determination of what counts as a higher order influence is difficult. All I can think of right now is shadows. Further, it's difficult to know exactly what places lacking a higher order influence should be assigned. Would I need to do this at all levels, like for instance, would a square on the checkerboard be placed in a vector in between the luminance values and the shadow effects?

2a. How can this effect be moved from the realm of colour into the realm of other kinds of patterns? This result seems like a slap in the face of A contrast theory, does the result extend to all contrast theories?

2q. Not sure about this. Need to consider the contrast results from the Goldstone and Stewart papers.





=== Goldstone RL. Effects of Categorization on Color Perception. Psychological Science. 1995;6(5):298-304. Available at: http://pss.sagepub.com/lookup/doi/10.1111/j.1467-9280.1995.tb00514.x ===


- this experiment seeks look at something similar to the surface lightness paper but in a different way and in a different context. Specifically, how are colours contrasted or assimilated in different circumstances. 

- Coren and Enns (1993) working on the Ebbinghaus illusion discovered that the effect was stronger for members of the same conceptual category

- Goldstone created two conceptual categories, letters and numbers. He arranged exemplars from these categories along a color scale such that the colour of the specific exemplars moved from red to violet, with one completely overlapping coloured exemplar. Subjects had to recreate the colour using a colour scale.

- the results here are nuanced and important to understand. red --> violet: TEL689. [-2.24,0.16,0.56,1.84,3.20,2.00] (these estimations more or less hold once controlled by single category estimations, E was actually underestimated, but weirdly 6  was insignificantly UNDERestimated, oi.) This is not easily interpreted. Clearly the open category tails are being contrasted against the category mean. However, the closed category tails show no discernable pattern. The letter tails are being contrasted away from the letter mean but the number tails are being assimilated toward the number category mean. Wtf? This poses a problem for what I believe I want to say but really it must pose a problem for anyone thinking about this. 

- Goldstone interprets the result in such a way that does not preclude anything I may want to say about category sequencing. 

- The second experiment emphasizes the idea that adhoc shape categories will assimilate colours towards that mean of those categories.

- Goldstone cites some previous assimilation research - colour patches on say banana shapes will be moved toward truer yellow and those same colours on strawberry shapes. Also cites new research in category contrast effects. 

- argues that conceptual categorization MUST come before assimilation or contrast effects. This does seem to make sense, but could also be interesting food for thought.

Questions:

1q. What good does assimilation or contrasting do for perception?

1a. I could answer this superficially but I think it would be better to look at the work done by Krueger and Rothbart (1990) to see what they have to say

Discussion:

To me, this paper forms the basis of how I should approach my ising model research. More categories need to be added and the effect of different kinds of sequence manipulations need to be tested. What happens for instance if a pattern is inlayed with respect to the width of the colour component. <}]); 1 - 5, TEL;5 -8, [{(;8 - 13, 896; 13 - 15....





=== Sequence Effects in Categorization of Simple Perceptual Stimuli ===


- the major finding here is that people are more accurate in judging borderline absolute line lengths when preceded by a distant member of the opposing category versus a distant member of the same category. 

- two categories, 1 - 5 and 6 - 10. A 5 preceded by a 1, will often get put into the 6 - 10 category. 

- there seems to be some kind of "large" concept slippage between the intracategory distance and the category label.

- there's a lot in this paper that is not directly relevant to what I want to look at. For instance, much of the paper deals with modeling this effect and how the GCM cannot account for it very easily.

Questions:

1q. Why is this relevant to what I want to look at?

1a. This is not all that clear to me at the moment. It is interesting to think that a large intracategory shift will contrast a member away from the group but isn't this just restricted to sequential trials? I suppose you could have intracategory exemplar distance be an exhaustible resource. For equidistant items it would be zero sum but for outliers the resource would be exhausted and the exemplars catgeory membership would be contrasted by that degree? Surely someone has already thought of that though, probably just in exemplar prototype work...



=== Love BC, Rouder JN, Wisniewski EJ. A structural account of global and local processing. Cognitive psychology. 1999;38(2):291-316. Available at: http://www.ncbi.nlm.nih.gov/pubmed/10090805. ===


Not particularly relevant for what I'm trying to do. 

- looks at local to global processing effects in modified Navon displays. 

- traditionally, as with Navon, the global level has been observed to have precedence.

- smaller letters in Navon displays are considered to have higher spatial frequencies, and less conspicuity. low spatial frequencies are associated with processing precedence.

- using shape matrices that mediate the processing ease of the global level, the authors were able to show that local elements can be roughly grouped without being labeled. As an example the straight edges in squares facilitate a certain kind of grouping based on subsymbolic texture.

- the authors advocate a parallel global and local 'equivalence' class categorization system.

- by manipulating the congruence between local elements and global matches the authors were able to show that subjects were using information from both levels in making their decisions. 

- there is actually some useful information towards the end with respect to critiquing the structural analogy paradigm. Structure mapping models must assume a local to global sequence of processing simply by the nature of how they make their analogies. Certainly this work supports fluid analogy modeling.




=== A non-deterministic approach to analogy, involving the ising model of ferromagnetism ===


- I already understand this paper inside and out, and have created a model that instantiates it.

- bivalence is a term that describes something which can be described by one of two descriptors. CHECK THIS FOR POTENTIALLY INTERESTING ADDITIONS

- a bloch domain is a segregated region of relational agreement

- temperature is lowered slightly whenever bloch domains are lengthened and increased slightly whenever they get shortened. 

- if I ever decide to create a DF using Ising principles is might be noted that direction and link-type are fields in this model






===Local or Global? Attentional Selection of Spatial Frequencies Binds Shapes to Hierarchal Levels ===


Not particularly relevant to my stuff

- the authors used Navon displays presented to LVF or RVF to determine if there was an anatomical processing advantage for global and local features. There was. The right hemisphere is better at dealing with global features and the left is better for local. This surprises me as I would have though the hemispheres would have been vice versa.

- the experiment used global and local conjunction/feature errors as the medium of inference. 

- additionally the authors found that priming a particular spatial frequency affected the processing of levels. high --> local kind of thing.

- the authors assume that spatial frequency is the driving force behind local/global processing. Reevaluating this work in light of the structural account given in the Love paper might be grounds for an interesting paper but not really one that I would like to explore. The take home message here is really that the right hemisphere is attuned for global processing the left for local. This may come in handy when discussing an anatomical basis to my work or to see how presentations to different hemifields will influence the Ising calculation. 








=== Potential Experimental Processes===

"Isomorphisms of a feather distort together" - I just like this phrase, can I use it for anything?