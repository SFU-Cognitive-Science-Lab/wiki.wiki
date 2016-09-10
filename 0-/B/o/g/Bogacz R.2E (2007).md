* back to [[Optimization]]
''' Bogacz R. (2007). Optimal decision-making theories: linking neurobiology with behaviour. Trends in Cognitive Science, 11(3), 118-125. '''
http://dx.doi.org.proxy.lib.sfu.ca/10.1016/j.tics.2006.12.006

=== Intro ===
* Decision-making includes selecting choice alternatives: involves the brain statistically calculating out environmental noise.
* '''Statistical tests''':
** optimize '''decision-making behaviour'''
** define decision rules that are the best solutions to the task at hand
** optimize the speed and accuracy of decisions
** optimize the rate of obtaining rewards for correct choices


*** '''Question: so are our subjects' brains are doing statistical calculations that encourage them to optimize their behaviour in the absence of feedback? They would no longer be optimizing the rate of obtaining rewards for correct choices, since no more feedback, so I would say our subjects' brains are running statistical tests that optimize the speed and accuracy of their categorization decisions, by defining decision rules (that is, look only at the relevant stims) that will optimize the speed and accuracy of their categorization decisions.'''

* "the architecture of the basal ganglia can be mapped onto the equation that describes an optimal test"

=== Neurobiology of decision-making ===
* Experiments: single-unit recordings of monkeys viewing random moving dots. A fraction of these dots are all moving in the same direction. Monkey is to make an eye movement in this direction.
* Doing this requires three processes:
** 1. Sensory neurons for critical aspects of the task represent preferred alternatives through firing rates. (This task: medial temporal motion-sensitive neurons)
** 2. This sensory evidence is integrated over time in order to reduce noise. (This task: lateral intraparietal area and FEF neurons controlling eye movements)
** 3. Check to see if a certain criterion has been reached; if so, action is taken, if not, process 2 continues. (There is argument in the field over how criterion satisfaction is made.)


*** '''To me, it seems here that this can be done with our feedback phase but does not yet explain why subjects might optimize without feedback.'''

=== General info about models ===
* In general, two models of decision: '''race model''' (the first choice's evidence that exceeds a criteron is the choice made) and '''diffusion model''' (when the difference between the the two choices exceeds a criterion, the winning choice is made).
* This author clearly favors the diffusion model over the race model.
* In a two-choice decision, most models can be parameterized to impement an optimal test called '''SPRT''': the sequential probability ratio test. This optimizes the '''speed of decisions for a required accuracy'''. Essentially there is a trade-off: higher accuracy requires slower speed; higher speed allows lower accuracy.

=== Models of decision processes in the cerebral cortex ===
* Shadlen & Newsome, Usher & McClelland, and Wang have all positied models that describe cortical processes of decision-making.
* They describe firing rate of cortical neurons, and the corresponding behaviour /decision.
* In these models, there are '''neural integrators''' for each alternative choice; when activity in a choice's neural integrator exceeds a threshold, that decision is made.
* These models also include inhibitory connections that allow computation of the difference between the two choices.
* These models all predict the same behavioural data as the diffusion model if they are parameterized correctly.
* The debate over which model is correct lies in how integration happens at the neuronal level. They can all predict the same behavioural data and are computationally equivalent to the diffusion model of optimizing performance.

=== Models of decision processes in the basal ganglia ===
* It is hypothesized that the basal ganglia perform the process of criterion satisfaction.
* The basal ganglia "implement the multihypothesis SPRT (MSPRT) statistical test, which is a generalization of SPRT, to the choice between multiple alternatives"
* The basal ganglia act as a "central switch" between cortical and sub-cortical processes. When different behavioural choice alternatives are being evaluated, the basal gangila resolves the competition between these choices.
* Before a decision is made, the basal ganglia inhibit structures in the cortex and brainstem so that no action is taken.
* When the input to the basal ganglia indicates one action should be taken, the basal ganglia "releases" the appropriate system to perform the action.
* Simulation studies have confirmed that the anatomical structure of the basal ganglia is sufficient to carry out the above. The subthalamic neuclei of the basal ganglia may modulate decision making. When mapping the MSPRT equation onto the architecture of the basal ganglia, the theory predicts that the firing rate of the subthalamic nuclei will be equal to an exponent of their inputs.


* Some confusing equations are discussed here, explaining how this works.


* The basal ganglia are also implicated in reinforcement learning - learning from reward/punishment. (Probably learning from feedback as well. Being told you are right is a reward!)
** The representation of '''reward-prediction error''' ([[Schultz, W. (2007).|see the summary of the Schultz article on how dopamine represents reward-prediction errors]]) is sent from dopaminergic neurons that project to areas of the basal ganglia.
* '''Reinforcement learning''' models describe basal ganglia during '''task acquisition''', '''decision-making''' models describes basal ganglia during '''task proficiency'''.

*** '''Question: Task acquisition = feedback stage, task proficiency = no-feedback stage?'''
* Generally: cortical models are good to describe processes 1 and 2 above, and the basal ganglia model is good to describe process 3.

== Optimal threshold ==
* In the diffusion model, a higher decision threshold requires higher accuracy and slower speed.
* Subjects' brains calculate the threshold -- the trade-off between speed and accuracy -- that maximizes their "reward rate". 
* '''Optimal threshold''' is '''task-specific'''. '''(In our study: I think the optimal threshold decided on for the feedback stage is probably different than the optimal threshold for the no-feedback stage, since these could be defined as different tasks. Feedback stage's task is get the correct category, no-feedback stage's task is "get through this experiment so I can go home" or something that would motivate subjects to minimize time (and effort?) costs.)'''

== Relating to our study ==
This is completely theoretical and I might not know what I'm talking about: in our study, the feedback phase is a task-acquisition phase, using reinforcement learning models, and the no-feedback phase is a task-proficient phase, using decision-making models. Without feedback, we've entered a stage where the subject is not learning -- they are making decisions. The basal ganglia help make these decisions. The subject has three alternatives to choose between: saccade to dimension 1, saccade to dimension 2, or saccade to dimension 3. The architecture of the basal ganglia is such that it inhibits movement to any of the dimensions until evidence for which dimension to look at accumulates and a threshold is surpassed. The basal ganglia then releases the motor neurons necessary to move to whichever dimension is the best decision. Which dimension is the best decision? That would be process 2 described at the beginning of this summary - temporal evidence is accumulating, subjects have probably changed what side of the accuracy/speed trade-off they are on: during feedback they're working towards best accuracy because they want to be right and rewarded, but during no feedback they aren't being encouraged to be accurate per se so they are working towards fastest speed. 

== Possible refs to follow up on: ==
* M.L. Platt and P.W. Glimcher, Neural correlates of decision variables in parietal cortex, Nature 400 (1999), pp. 233–238.
* R. Bogacz and K. Gurney, The basal ganglia and cortex implement optimal decision making between alternative actions, Neural Comput. 19 (2007), pp. 442–477. 
* . Brown et al., Simple networks that optimize decisions, Int. J. Bifurcat. Chaos 15 (2005), pp. 803–826.