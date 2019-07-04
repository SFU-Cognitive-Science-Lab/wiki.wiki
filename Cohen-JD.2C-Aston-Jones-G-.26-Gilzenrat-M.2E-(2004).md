* [[Cognitive Neuroscience and Attention]]
* [[List of Brain Areas]]

http://www.csbmb.princeton.edu/ncc/publications/2004/CohenAstonJonesGilzenrat2004.pdf

* Authors note that there are lots of types of attention and people should be very specific about the type of attention they're studying. '''(Something that we've definitely noticed during our abstract buffet!)'''

=== Controlled vs. Automatic Processing ===
* Controlled processes require attention (assumed to be a capacity-limited attentional system), automatic processes happen without attention (for Stroop this would be colour naming and word reading, respectively) but it isn't so dichotomously simple. Cohen et al's Stroop model(s) allow for this in terms of connection strengths for various activated tasks.

=== Types of Attention (see p 76) ===
* Attention in the guided activation theory is considered "the modulatory influence that representations of one type have on selecting which (or to what degree) representations of other types are processed, that is, how representations of one type guide the flow of activity among other types."
* Desimone & Duncan (2005)'s biased competition theory: top-down (high level) or bottom up (stim-driven) biases representations that are competing for expression.
* Posner & Petersen's (1990) three attentional networks: 
** anterior attentional system ([[List_of_Brain_Areas#frontoparietal_network_-_general|frontal lobes]]) associated with control and selection for action
** posterior attentional system ([[List_of_Brain_Areas#parieto-occipital_network|parietal and occipital lobes]]) associated with orienting and perceptual attention
** arousal system ([[List_of_Brain_Areas#brainstem|brainstem]] neuromodulatory systems) associated with sustained attention and vigilance

=== Functional requirements for cognitive control ===
* Task-demand units carry out function of rules, intentions, or goal representations, specifying a relationship between "existing states" (can be internal or external) and "desired outcomes." Requires two things:
** Goals need to be maintained while behaviour is being carried out.
** Goals need to be adaptively updated when either the desired outcome has been achieved, or goals have changed. '''(Thinking about this stuff in terms of optimization -- during learning, subjects are maintaining accuracy goals. Once they've learned, the task switches to the no-feedback task and goals have changed.)
* These are obviously important, so what's the neural correlate?
** [[List_of_Brain_Areas#prefrontal_cortex|Prefrontal cortex]] can do all this stuff: active maintenance and adaptive updating.

=== A neural system for controlled attention needs these things: ===
* '''Active maintenance:''' goals, rules, task demands need to be represented over the course of the task. May happen in PFC: models of sustained activity using recurrent connectivity.
* '''Adaptive updating:''' goals, rules, task demands need to be updated if they change. Again, associated with PFC. Representations must avoid task-irrelevant inputs but respond to task-relevent changes and avoid perseverance. Updating may rely on a dopamine-mediated adaptive gating mechanism. Could be the [[List_of_Brain_Areas#ventral_tegmental_area_.28VTA.29|VTA]], a dopaminergic nucleus in the brainstem. Could be the [[List_of_Brain_Areas#basal_ganglia|basal ganglia]], which can support more hierarchical information than VTA. Either way, dopamine reinforces associations that provide better prediction of reward, and Cohen and colleagues have created models that use dopamine-based gating signals that can associate stimuli with the signal that predicts reward, and update a representation.
* '''Conflict monitoring and regulation of the degree of control:''' how does the system know when and how much top-down control is required? If we have competing representations in the PFC (if you recall, this idea is consistent with [[Optimization:_Neuroscience#Posner_Book_Chapter|Posner & DiGirolamo's]] competing schemas), then '''attention's function is to reduce conflict in processing'''. The ACC does this (conflict monitoring hypothesis). The ACC responds to processing conflicts in the pathways that are subject to attentional control by the PFC. It signals the need for stronger activation of representations in PFC to support processing in the task-relevant pathways. (p 80. I will also review another article from this book that talks specifically about conflict monitoring)
** The ACC ''recruits'' attentional control, but '''it is not responsible for the allocation of control.''' (hmmm..) The PFC does the controlling. This is inconsistent with [[Optimization:_Neuroscience#Posner_Book_Chapter|Posner & DiGirolamo's]] specific predictions about the anterior attentional system but is in line with the idea that top-down control involves a frontal network (ACC is a part of this). 
** How does ACC ''engage'' attentional control? Possibly the locus coeruleus. ACC is primary source of projections to the LC, which releases NE, and transient NE increases contrast in activity that enhance relevant PFC representations. This allows ACC to send a global conflict signal without "knowing" about PFC representations.

=== More on conflict monitoring and the LC ===
* When performance degrades and conflict increases, control should increase. However, if conflict increases and rewards decrease, control should decrease (basically once the efforts outweigh the benefits, there's no point in continuing that behaviour). In machine learning this is called the trade-off between exploitation and exploration. (Exploitation being optimizing control in the current behaviour, exploration being abandoning current behaviour for a new one.) 
* The ACC and the LC are the supposed areas for regulating this trade-off. There are some good animal models of LC responses to targets. In fact, the LC shows evidence of learning even before an animal's overt behaviour changes.
* The transient mode of LC may be a filter that selects for timing of task-relevant stimuli. This, along with its function of increasing the gain of cortical representations that select for content, allow the LC to facilitate responses to task-relevant stimuli.
* Tonic/sustained release likely promotes task-switching (that is, exploratory behaviour) once current behaviour is not longer achieving goals (or once goal is met).
* How does the LC know when to promote transient (exploitation) or sustained (exploration) activity? If long-term conflict is low, but there can be short-term lapses in performance (ie a single trial mistake in a learned task), control should be increased. So if the ACC monitors conflict such that it detects no long-term conflict but only occasional conflict, there should be a phasic response from the LC to increase contrast gain and improve performance (bring performance back to high level). Alternately, if the ACC detects high, persistent long-term conflict, and performance is consistently bad (like you can't learn a task or something) then there should be tonic response from the LC to abandon current behaviour and promote exploratory behaviour.