* Back to [[EEGLitReview]].
'''Chawla D, Rees G & Friston KJ. (1999). The physiological basis of attentional modulation in extrastriate visual areas. ''Nature Neuroscience, 2(7), 671–676.'''
* http://www.nature.com.proxy.lib.sfu.ca/neuro/journal/v2/n7/full/nn0799_671.html


== Intro ==
* Motion processing: V5 (posterior inferior temporal gyrus and sulcus)
* Color processing: V4 (fusiform gyrus)

Extrastriate responses can be modulated according to task demands:
* Non-human primate studies: attention to a feature enhances '''baseline activity''' before stimulus presentation and '''evoked activity''' by stimulus presentation
* Humans: enhanced V5 activity when attended to motion vs. passively viewing moving stimuli; similar findings for color/V4

* Enhanced '''baseline activity''' reflects "attentional set" or expectation (ie, waiting for motion if it is the most informative feature)
* '''Evoked activity''' reflects changes in sensory processing
* The baseline/evoked activity relationship is not clear, so these authors designed an fMRI experiment that would allowed them to study it.

These authors are basing their investigation on computational studies:
* These studies show that if the baseline firing activity increases, you will find increased activation evoked by a presented stim
* This is getting hard to reword. Straight from the paper: "Attentional modulation of evoked responses may be mediated by increasing background activity in the appropriate functionally specialized populations, and predicts tonic activation in the appropriate functionally specailized cortical area when attending to a specific attribute of the sensory field [ie, color or motion]." Essentially, an increase of baseline activity in (color/motion) cortical areas should be predicted by changes in stim-evoked activity. This will happen even without the presence of stimuli (ie, "preparing" to attend to a motion/color feature will cause these increases).
* The computational model they are basing this on predicts that areas showing attentional modulations of baseline activity will also show enhanced stim-evoked responses (again, baseline is tonic/sustained; stim-evoked is phasic/transient).
* Ref for their computational studies is: Chawla, D., Lumer, E. D. & Friston, K. J. Relating macroscopic measures of brain activity to fast dynamic neuronal interactions. Neural Comput. (in press).

== Method ==
The goal of this study is to separate baseline and stim-evoked activity and see how it interacts:
* Used event-related fMRI to look at transient V5/V4 responses to motion/color stims under different attentional conditions.
* Subjects looked at radially-moving random dot display where dots intermittently changed color. Using color or motion cues, subjects were to discriminate between sporadic target events. This way the authors could see the transient stim-evoked activity. They also measured baseline activity modulation between stim presentations.
* "Replicated findings independently in both hemispheres of three subjects."

== Results ==
Found what they expected:
* Attend-to-motion: baseline responses were found in V5; attend-to-color: V4.
* Aside from baseline effects, attention to motion stimuli during attend-to-motion conditions found greater responses in V5; same with color/V4.
* Even when dots were not moving, attend-to-motion conditions showed enhanced V5 activity (same with color / monochromatic dots / V4).

== Discussion ==
* Attention increases baseline activity in V4/V5, which increases sensitivy to motion/color feature.
* Their theory: "an attentional ‘biasing signal’ may mediate its effects in a relatively simple way: increased baseline activity decreases effective post-synaptic membrane time constants (by increasing membrane conductance) and selectively amplifies stimulus-related synchronous interactions (tendency to phase lock)."
* Suggest that the mediation happens at the level of cell interaction, not level of individual cells.
* Top-down signal "biases" attention to one or another feature (motion/color).
* "Given our simulation results, it is possible that attention modulates responses solely by increasing the background activity within a population. In other words, a simple tonic background effect translated by non-linear neuronal interactions into modulation of evoked transients sufficiently explains attentional modulation. "
* "Areas specifically implicated in mediating visual attention include the frontal cortex, occipital cortex, parietal cortex, medial thalamus and the superior colliculus11. These afferents could increase the gain of the neurons through the emergent dynamics at a population level, rendering them more sensitive to the attended stimulus."