* back to [[Optimization]].

''' Schultz, W. (2007). Behavioral dopamine signals. Trends in Neurosciences, 30(5), 203-210. ''' http://dx.doi.org/10.1016/j.tins.2007.03.007

== Reward ==
* The function of '''reward''' is determined by a reward's influence on behaviour.
* Neural decision-making systems must use some sort of reward signal.
* '''Midbrain dopamine-mediated signals''' indicate the "pure" reward value of an object.
* These pure reward values are independent of anything else (ie, sensory components or behavioural functions).
* Rewards can act as positive feedback.
* '''Kim's note: this is important to remember, I think. Even if there is no extrinsic feedback, dopamine reward signals can act as feedback that in turn encourages someone to do something again. Could it encourage someone to optimize? I would say yes. Milliseconds seem small, but they're significant amounts of time for your brain. If I'm optimizing my attentional allocation, it could be because I'm trying to get the dopaminergic reward signal faster. I'm minimizing my costs in terms of using mental resources for motor planning (planning for saccades), time spent making these motor plans and executing them, etc. But again, there's no feedback. So what's the reward, exactly? The reward isn't being told that you are right, since there is no feedback at all. It could be that the reward might simply be completing a trial. The subject's goal used to be to figure out the category. In this case, positive feedback is rewarding, and negative feedback is aversive. But once they figure out the category, that's not their goal anymore. The goal is to complete a trial by categorizing the stimulus. Completing this goal could be the reward? And so the faster we complete the goal, the sooner our reward system says yay you did it right. (Not that you categorized right, but that you executed the completion of the trial correctly. Or.. something.) So we might be optimizing to this sort of ''internal feedback'' - kind of. I'm going to think about this some more.'''

== Reward-prediction error ==
* The measure of '''reward-prediction error''' reflects the difference between predicted reward and obtained reward. That is, the difference between what the dopamine system has assigned, or predicted, the pure reward value of something, and the value of the reward that actually happened.
* Reward-prediction error is similar to the Rescorla-Wagner learning rule. This is a classical conditioning model where people learn from the discrepancy between what is expected to happen and what actually happens. (Got that part from Wikipedia: "The prediction of the unconditioned stimulus for a trial can be represented as the sum of all the associative strengths for the conditioned stimuli present during the trial." More at http://en.wikipedia.org/wiki/Rescorla-Wagner_model if you need a refresher.) Note that the Rescorla-Wagner model can account for blocking. 

=== How reward-prediction error is coded ===
* The ''response'' to a reward does not occur unconditionally. It codes '''reward-prediction error''' through phasic activity (phasic activity just means bursts of neural firing, as opposed to tonic activity which is sustained firing).
** unpredicted rewards = activation of dopamine neurons = positive prediction error
** predicted rewards = no activation = no prediction error
** omitted reward = depression of activity = negative prediction error

=== Blocking paradigm ===
* The dopaminergic reward-prediction error signal also accounts for blocking. '''(Note: Blocking is discussed in [[Bott, Hoffman & Murphy (2007)|Luvdeep's summary of Bott, Hoffman & Murphy's blocking in categorization paper]].)''' 
** If a stimulus is paired with an already known reward-predicting stimulus, it is "blocked."
** '''Omitted rewards''' after a '''blocked stimulus''' do not produce a negative prediction error. (Essentially, you expect a reward, but the blocked stimulus hasn't become conditioned, so there are no signals that indicate you've missed out on a reward. Omission of a reward after the presentation of the '''conditioned reward stimulus''', on the other hand, would produce a negative prediction error.)
** '''Presented rewards''' after a '''blocked stimulus''' produce a positive prediction error. (Since the stimulus was paired with something else, it wasn't conditioned to be reward-predicting, so there is a signal that indicates you've been rewarded unexpectedly. A reward after the '''conditioned reward stimulus''' would produce no prediction error, since the reward is expected.)

=== Inhibition paradigm ===
* The dopaminergic reward-prediction error signal can be affected by a reward-inhibiting stimulus. When a stimulus is presented along with a known reward-predicting stimulus, and no reward follows, it becomes conditioned as a reward-inhibiting stimulus.
** '''Omitted rewards''' after the presentation of a '''reward-inhibiting stimulus''' along with a conditioned reward stimulus generate no prediction errors. (The conditioned reward stimulus alone would generate a negative prediction error.)
** '''Presented rewards''' after a '''reward-inhibiting stimulus''' along with a conditioned reward stimulus generates a positive reward error. (The conditioned reward stimulus alone would generate no prediction error.)

=== Reward-prediction error equation ===
* (dopamine response) = (reward occurred) - (reward predicted)
* Dopaminergic responses may be the neural basis of Rescorla-Wagner's crucial learning term (λ - V): (maximum conditioning unconditioned stimulus can produce) - (associative strength) (..I think)

=== "Self-organizing behaviour" using dopamine signals ===
* A positive or negative error signal indicates to the brain that there is a mismatch between prediction and behavioural reaction.
* These dopaminergic error signals may be what causes the brain to reorganize, reassess, etc (modify synapses) - reiterating until predictions match outcomes and no reward prediction error generation.

=== Prediction-error sensitivity ===
* Responses are '''graded''': this means that small errors in prediction produce small (positive or negative) prediction errors, while large errors in prediction produce large (positive or negative) prediction errors, in terms of amount of phasic dopamine activity.
** This includes the probability of the reward, as well as the magnitude of the reward. 
* Responses are '''time-sensitive''': rewards shifted in time induce phasic activity at the new time; omitted expected rewards induce a depression of activity at the time of expected reward.
** If the timing of a reward changes systematically and predictably over many trials, dopamine activity is sensitive to this as well.

=== Learning and dopamine ===
* There's only one short bit about this: "...dompaminergic neurons also emit the reward-prediction error during learning. The positive and negative signals reflect the occurrence of rewards relative to the current degrees of prediction and dissipate slowly in successive learning trials." Reference for this is Hollerman & Schultz (1998), maybe want to look at this.

== Reward-predicting stimuli ==
* Can be visual, auditory, somatosensory.
* Functions of reward-predicting stimuli: "predict the outcomes of actions, provide essential advance information for decision-making in choice behaviour, generate overt approach behaviour and serve as positive, conditioned reinforcers for earlier stimuli and actions in higher-order associative learning."
* '''Kim's note: So, how can we relate this to our study? Do we have any reward-predicting stimuli? Can clicking to see the feedback (to find out if my category selection was correct) act as a reward-predictor? It certainly anticipates that I might get a reward. When I begin categorizing, I assume I am going to be wrong most of the time, since I don't yet know what I'm doing. This means no prediction error for incorrect trials, and a positive prediction error for correct trials (since, at the beginning, there's only a .25 chance I'll guess right). As I learn how dimensions relate to categories, and get more and more positive feedback about my choices, I become increasingly confident that I'm answering correctly. This would mean that prediction error would decrease, since I expect to be right and am right most of the time. When I expect to be right, and am right, then there is no reward-prediction error. When I've learned the categories and expect to be right, and am wrong, there would be a large negative prediction error.'''
** '''BUT -- what happens once feedback is taken away? We've still learned that the stimulus (or clicking to make a response?) is a reward-predicting stimulus. What happens when there is no feedback at all? At first, would we be getting a negative prediction error, since we expect to be told we're right but get no feedback at all? This negative prediction error would encourage me to alter my behaviour - as under "self-organizing behaviour" above - and the way I alter my behaviour might be by optimizing - by trying to be MORE right. HMM?'''