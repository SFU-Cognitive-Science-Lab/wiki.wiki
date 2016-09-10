=Information Access Reading List=

Brad Love's Grant Proposal - Discuss on Wed 13th. 

Nakamura (2006)
Holroyd et al. (2005)
O'Reilly et al (2002)
Morton and Munakata (2002)
Botvinick. Conflict monitoring and decision making: reconciling two perspectives on anterior cingulate function. Cognitive, affective & behavioral neuroscience (2007) vol. 7 (4) pp. 356-66
Nelson. Finding Useful Questions: On Bayesian Diagnosticity, Probability, Impact, and Information Gain. Psychological review (2005) vol. 112 (4) pp. 979-999
Wilimzig et al. The time course of saccadic decision making: dynamic field theory. Neural networks : the official journal of the International Neural Network Society (2006) vol. 19 (8) pp. 1059-74


Other ideas - speed accuracy tradeoffs
Accumulator models of decision making

==Bradley Love. A Dynamic Approach to Information Sampling and Learning. ==
Purpose: 

To build a computation model of category learning that is consistent with actual human data. The model selectively encodes stimulus dimensions as a function of the model learners goals, task demands and knowledge state. Encoding all stimulus dimensions has various negative implications for learning and humans don't do it. A model is designed that avoids encoding all stimulus dimensions. Contrasts 'myopic' approaches with a 'look ahead' approach. The look ahead approach is chosen here and has the advantage of stopping search when negative expected value is obtained.

Model Characteristics. 

Two components. 

1. Information Value Component

Assigns a particular value to a particular query. The query that returns the most positive value is selected as the next query. This component incorporates costs (time, memory etc…) The information value component is dependent on component 2 for the specification of value. Component 2 encodes the model's current knowledge about the category structure. 

2. Learning Component
The learning component is essential a probability distribution that links stimulus dimensions with category probabilities. This can be used by component 1 to calculate a expected utility of making a query on a dimension. The probability distribution is also updated once a query is made. (note. the paper does not discuss in detail how this updating is conducted. Nelson's 2005? paper did however.)

==Holroyd et al. A mechanism for Error Detection in Speeded Response Time Tasks==

The main topic of this this paper is to look at error detection in a speeded response task and to build a computation model of error detection in humans that is based on cogntiive models of error detection. The model they build is based on the principles of reinforcement learning and acts as a mechanism that can learn from feedback. Furthermore, the mechanism detects errors by identifying particular combinations of internally generated responses and externally presented stimuli. 

The authors demonstrate that the error monitor can rapidly detect errors produced by the task module and demonstrate how the task module is able to utilize the error signal for enhanced control. Their model accounts for the following data 1) the relationship between the ERN and proposed error signal 2) can predict the amount of response slowing that is thought to be evidence of an error-sensitive control process. 

In my opinion this model will be of limited use for our current goal of designing a model capturing dynamic attentional(eye movement) distributions. I did not see any data presented that would directly relate to dynamic attention. I see this model as being important in that it is able to describe slowed responses as well account for ERN and P300 latencies. That said, the error monitor does have some interesting properties and could possibly be adapted to our purposes. As the authors describe: "This model was derived from previous work in which we showed that an error detection mechanism, based on these same principles of reinforcement learning, could use external feedback to learn internal representations of appropriate behavior, such that the system could learn to detect errors in the absence of feedback (Holroyd & Coles, 2002)."

Along with providing the basis for an error detection mechanism (something that we will require) it could also be used as a mechanism for internally generating error which could act as an explanation for how our subjects continue to optimize after feedback ceases to be presented. 

In conclusion, depending on the architecture we choose for our model, the error monitor proposed here could be useful if the output from the error monitor could be designed to interface with the attentional units in the task module in the appropriate manner.

=Pauli - Attentional Control of Associative Learning=

What is the main topic of the article?

The study addresses the neural mechanisms that drive the acquisition of attentional salience for sensory stimuli which can then overcome the dominance of executive processes to allow our attention to be directed by significant events in our sensory environment. The authors explore the behaviour of a neurologically inspired computational model that accounts for blocking effects. This model extends EXIT by adding neurologically plausible features to the model. The authors discuss that the central cholinergic system can play an important additional modulatory role as part of a "circuit breaker" of the front-parietal attention system. Their model incorporates an idea of how acetylcholine might modulate the learning dynamics in these cortical areas, which is that it reduces background noise in neural activity related to sensory stimuli. Their claim is that cholinergic near-modulation plays the role of modulating the overall level of contrast between highly active and non-active representations. 

What did the authors do? 

They were able to construct a model that replicated the behaviours EXIT but 1) contained a simplified set of mechanisms 2) contained mechanisms that can be interpreted in neurological terms. 

What did they find? 

They found that the mechanisms specified were sufficient to account for the blocking results. The internal layers were also consistent with explanations for blocking that include decreased salience for blocked stimulus. 
Usefulness? 

The model is fully error-driven so we should not expect it to be able to account for our findings of increased optimization without error. The model does incorporate "optimal attention", however I'm not really sure if this technique would result in "dynamic" per say. I need to think more about this. 
Why do the authors claim this is important?

=Kiyohiko Nakamura  - Neural Representation of Information Measure in the Primate Premotor Cortex=

What is the main topic of the article?

To look at whether the brain uses an information theoretic measure to determine how much information a stimulus contains. In particular they wanted to see if they could find neural correlates for a information-theoretic style of information processing. They had an interest in whether the brain uses: information gain, probability gain and absolute change in belief. 

What did they find? 

They found that neural populations in the dorsal premotor cortex showed activity that correlated most with information-theoretic measure (entropy). Activity was found to less strongly correlate with the other 2 measures. 

Citability. 

The dorsal premotor cortex may provide the coding that is used by primates to code for the determination of the information content in a stimulus.

= Spencer, Dineva, Schoner - Moving toward a new grand theory while valuing the importance of the initial conditions= 


==What is the relationship of CN and DST to the underlying neural architecture?==

	The authors agree that CN is definitely committed to a neuronal framework. But it is unclear whether DST is so committed. 

	The authors claim that many instances of DST are more routed in the collective actions of neuronal populations and don't represent the actual neuronal architecture. 

==What makes DFT special? ==

Preshaping of movement preparation. This could be in the form of a memory trace. Preshaping is a concept that has come from neurophysiological evidence. 

==What is it that links DFT to other DST approaches? ==


	They talk about attractor states (in which patterns of neural activation live)

	It moves in and out of resting state, self-sustaining state, and a self-stabilized state

	"understanding the bifurcations that arise when one state is de-stabilized and another state is 	created; and we have demonstrated how these attractor sates give rise to observable behavioural 	and neural properties. 

	"stability is a fundamental requirement for any autonomous, real-time behavioural system… 	understanding the attractor states of a enural network becomes a fundamental requirement for 	any theory of behaviour"

==What are some problems with CN? ==

	They are far too simplified. Neural networks in brain are highly recurrent. Real neurones have 	10000 synapses, CNs have far far fewer. 

==What does DS have to say about learning? ==

	CN have made large scale advances in learning areas such as language. 

	"DS approaches to learning have much to offer that is complementary to insights revealed by the 	CN…DST offers a path toward process models of learning that explain how learning is constrained 	by an organism's own activity and ability to determine its own stimulation. By this view, 	learning is not solely about the statistics of input; learning is also about the statistics of 	experience., o internal states, of the systems' own autonomous decisions, all occurring within 	the context of the systems' intrinsic dynamics."

	"learning is about changing the dynamics of the system" 

	"A second dynamical systems approach to learning has emerged within the framework of Dynamic 	Field Theory. This approach to learning emerged from a fundamental observation. Organisms 	determine their own stimulation by exploring their surrounds, looking at different things, 	moving through the world, and so on. These activities strongly constrain the external 		stimulation they receive. But the organisms' own internal activity -- the second-to-second 	decisions they make a bout what to attend to, what is task relevant, what must be remembered -- 	also places strong constraints on what is learned. 


	Both networks utilize Hebbian learning, to a similar result. Hebbian learning can strengthen 	the connection between memory traces and make a cluster of neurones more likely to form a 	stabilized activation peak. 


	Hebbian learning can lead to the extraction of statistical patterns from input, memory traces 	in the DFT can reflect the statistics of past decisions. 

==What are some instances of DS in action?==

	Finger twiddling: synchronocy; antisynchronony. attractor states at 0-180

	Infant - A not B tasks. What was learnt? infants own spontaneous decisions -- and not just the 	statistics of input--structure what is learned as well as infants ability to make subsequent 	decisions. 
	

==What are the important differences? ==

	The hebbian learning is on field dynamics rather than nodes (also, the priming fields)  	learning in DFT reflects past decisions not past inputs. 

	DST and CN approaches different. In DS they actively generate behaviour and, thus, control 	their own sensory stimulation. The dynamic systems approach is centrally concerned with such 	autonomy and the associated real-time and closed-loop coupling of an organism to its 		environment. 


	Full commitment to embodiment. The model should be allowed to roam and involve itself in the 	environment.