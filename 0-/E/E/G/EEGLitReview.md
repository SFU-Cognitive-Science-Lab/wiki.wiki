* Back to [[CategorizationEEG]]

= Lit-review to focus on =
* any brain areas in color, form, motion
* non-spatial attentional shifting
* what traditional EEG methods used to investigate this
* EEG literature on rapid serial attentional shifts


* '''THE PERFECT STUDY for us to reference (or even pilot if our current pilot doesn't look good - our current pilot does not deal with shifts between features, just attention to a feature) would be one where subjects are cued to a response order and then presented with a stim - (ie: respond color motion shape, respond motion shape color, etc) and then upon presentation of the stim have to make responses based on the cued order (ie: green up circle, left square red). That would show shifts between features in a way that these studies are not quite getting at yet. I am still trying to find this perfect study! I am hoping the reason it is not out there is not because it doesn't work.'''


* '''Second idea: we have the problem of not knowing how long each participant on any given trial will spend on one feature before shifting attention to the next. This can create waveform averaging problems both within-subjects and probably even more so between-subjects. SO, we'd need a pilot (or experiment) that can control the timing of the shifts. SO. How about a stimulus presented at fixation for 3000ms. At onset/1000ms/2000ms (or other durations this is just example) an auditory cue prompts a response. There would be 6 different configurations (color/motion/shape; color/shape/motion; etc/etc/etc). So at stimulus onset an auditory cue would prompt a response for one feature ("color" - subject answers purple/orange); at 1000ms an auditory cue would prompt a response for the next feature ("shape" - subject answers square/circle) -- etc. Would this control the timing of feature shifts enough that we will be able to see differences? Though this wouldn't be a categorization experiment; it would be a shifting experiment. Might be more informative than the current pilot; the current pilot directs attention to one feature but does not require shifting during one stimulus presentation. The idea behind this suggestion is that we would be able to pick up on selection shifts between features ''on the same stimulus'' while also controlling the timing of these shifts so that we will not miss shifts made at subjects' leisure that will eventually get averaged out as noise.'''


Note: There are also some articles on [[ErrorRelatedNegativity]], though that page got messed up over the break. We might have to redo some things.

= Summarized Papers =

== New analysis technique? ==
* Marcus is contacting Brian Murphy from University of Trento - he presented a very interesting technique for analyzing EEG activity that doesn't require averaging. I'm going to look into this so I (and others who didn't see the talk) can get a sense of what it is all about. [[New BCI Analysis Technique]].

== N2PC Information ==

I'm currently beginning a review of N2PC info. All n2pc-related stuff is going on this page: [[EEG: N2PC]].

== Feature-based selection between objects ==

'''Wang J, Clementz BA & Keil A. (2007). The neural correlates of feature-based selective attention when viewing spatially and temporally overlapping images. Neuropsychologia, 45, 1393-1399.'''
* http://dx.doi.org/10.1016/j.neuropsychologia.2006.10.019
* Looked at selective attention, not attention shifts. Using EEG, these authors studied "selective attention to specific features for resolving visual objects that overlap in space and time." Used superimposed images presented foveally (see [[Ideas for ERP analysis]] for more information about their stims/analysis). Determined that attending to specific parts (features) of an attended stimulus (overlapping an unattended stimulus) will enhance brain activity (using a measure called ssVEP; assumes that frequency of neural activity = frequency of flicker rate of flickering stimuli) to "specific target events" that are not spatial or temporal.


'''Muller MM & Keil A. (2004). Neuronal synchronization and selective color processing in the human brain. Journal of Cognitive Neuroscience, 16(3), 502-522.'''
* http://proxy.lib.sfu.ca/login?url=http://search.ebscohost.com/login.aspx?direct=true&db=afh&AN=12615432&site=ehost-live
* This EEG study looks at ERPs as well as GBRs (induced gamma band responses - good measure synchronization of firing rates).
* Previous research has shown that selective attention amplifies the signal of the attended feature, reducing signal-to-noise and facilitating attention. Synchronized firing rates (according to the temporal binding hypothesis) distinguish objects from one another, so that selective attention to color can be localized to one object (rather than increasing amplification for the same color in two+ objects). ERPs can measure amplification; GBR can measure synchronization. GBR responses are induced (that is, not time-locked to stim onset).
* Selective negativity (SN): posterior negativity around 150-200ms after stim onset; latency of 200+ms; reflects selective attribute processing of a visual stim.
* Subjects presented with green or red checkerboards under attend-red or attend-green conditions and respond to the high luminance checkerboard of their attended color. For more info see [[Ideas for ERP analysis]].
* Authors found that selective attention to one color produced SN from 160-220ms after stim onset. GBR: "early" 40-50Hz peaks at 160-220ms, "late" 50-70Hz peaks at 290-380ms. Opposite for unattended stims: decreases of activity in those time windows. Bigger suppression of alpha (10-12Hz) activity for attended stimuli (around 300-550 ms; authors posit this corresponds to response/RTs).
* This study essentially investigated/confirmed that GBR is a good measure for investigating stim feature processing. '''We could do GBR; but this is color, and I don't know if anyone's looked at motion/shape. Might not be so useful for us. If we're already doing beamforming I doubt GBR is necessary.'''  

== Non-spatial feature-based selection ==

'''[[Chawla D, Rees G & Friston KJ. (1999)]]. The physiological basis of attentional modulation in extrastriate visual areas. ''Nature Neuroscience, 2(7), 671–676.'''
* http://www.nature.com.proxy.lib.sfu.ca/neuro/journal/v2/n7/full/nn0799_671.html
* Cited 181 times (interesting, according to Web of Science, Jessica & John were the ones to most recently cite it!). Important paper! Click on link to read more, I did a more detailed sum of this paper - won't fit nicely on this page.


'''Saenz M, Buracas GT & Boynton GM. (2002). Global effects of feature-based attention in human visual cortex. Nature Neuroscience, 5(7), 631-632.'''
* http://www.nature.com/neuro/journal/v5/n7/full/nn876.html
* This was an fMRI investigation of feature-based attention. Two separate studies were done: one on motion, and another on color. In the motion task, subjects saw two displays of dots on either side of fixation: the attended display contained dots that moved in two directions (up or down; subjects were cued to which direction of movement to attend to in the attended display), and the unattended display contained dots that moved in one direction. Each trial contained two 200ms displays of these dots moving; subjects were to respond indicating which of the first or second display of attended dots were moving faster. All visual areas (V1, V2, V3, V3A, MT+) contralateral to the unattended dot display responded stronger when the unattended dot display moved in the same direction as the attended dot display. Similar findings for color (was a luminance detection task instead of speed detection). Authors suggest that '''feature-based attention operates globally, independent of spatial attention, since features being detected in attended stimuli appear to activate visual cortex even when these features are in unattended stimuli.''' Essentially, attention to one stimulus feature enhances the processing of that feature, and also enhances the processing of the feature in unattended/ignored stimuli as well.

'''Saenz M, Buracas GT & Boynton GM. (2003). Global feature-based attention for motion and color. Vision Research, 43, 629-637.'''
* http://dx.doi.org/10.1016/S0042-6989(02)00595-3
* This study was similar to the one above; same authors. Same sorts of tasks (motion and color) except this time subjects were instructed to divide attention across both stimuli. Performance was measured - not an fMRI study like above. This study confirmed their suggestion that feature-based attention is global: enhanced processing of a feature in one stimuli also enhances the same features in a concurrent display of unattended stimuli. This is spatially-independent. Distributed attention is facilitated when two stimuli share the same feature (ie direction of motion, color). Theirs and other studies that predict feature-specific attentional modulation support a ''biased competition model'' - "multiple stimuli activate competing populations of neurons and attention biases the competition in favor of neurons that encode the features of the attended stimulus."
* '''This study and the above NN study suggest that we should be able to see the types of effects we want to see (ie MT activity) regardless of where our stimuli are placed on the screen. The only issue would be factoring out n2pc and other components related to processing stimuli presented peripherally rather than centrally.'''


'''Sohn W, Chong SC, Papathomas TV & Vidnyanszky Z. (2005). Cross-feature spread of global attentional modulation in human area MT+. NeuroReport, 16(12), 1389-1393.'''
* Very similar investigation as Saenz et. al. Did a behavioural (using motion aftereffect/MAE as measure) and an fMRI study. Behavioural: left and right displays of moving dots, red and green; subjects attend to one display's color and report luminance changes. The pattern of movement in the unattended display of dots was manipulated to see if the attended color would create an MAE in the unattended display - it did. fMRI analysis confirmed activity in area MT+ to unattended display. Authors conclude "attentional modulation outside the focus of attention is not restricted to the selected feature, but also affects the processing of task-irrelevant features that are associated with the attended one." This study extends the above investigation of global feature attention and posits that global attention to one feature can modulate attention to another feature that is not relevant to the task at hand but is associated with the relevant feature.

== Spatial vs. non-spatial (feature) selection ==

'''Slagter HA, Kok A, Mol N & Kenemans JL. (2005). Spatio-temporal dynamics of top-down control: directing attention to location and/or color as revealed by ERPs and source modeling. Cognitive Brain Research, 22(3), 333-348.'''
* '''Note: an important distinction between this study (and many [if not all] of the studies in the lit review) + our pilot, vs. our actual categorization experiment, is that here, subjects are cued to attentional condition. According to many of these studies (ie, Chawla) knowing what to attend to will increase baseline activity/firing rate. IN OUR STUDY (not pilot), subjects will be selecting which feature to attend to on their own. What are the implications of this? Some attentional effects from our pilot study may not show up in our actual study; we may see a different pattern of activity; etc. But I think learners in our experiment will offer a lot of insight into attentional switching without exogenous cues.'''
* Studying the differences between attend-to-color, attend-to-location, attend-to-conjunction, and attend-to-neither conditions.
* According to this article's lit review, ERPs to selective attention to non-spatial features happen ~150ms after stim onset. In spatial vs. non-spatial attentional cuing, after cue but before stim, there are frontal/parietal networks activated in both, but dorsal/frontal/parietal more active in spatial vs. ventral occipito-temopral more active in non-spatial.
* When subjects know what dimension (location, color, motion, whatever) to attend to, top-down biasing signals are sent to specific sensory areas to prepare them for selective processing. '''This will be happening in our pilot study, where subjects have an auditory cue that can bias/prepare them for a dimension to pay selective attention to. In the real experiment, subjects will be making rapid shifts depending on category structures that they will have to learn / infer on their own based on feedback (unless we give them pre-exp clues/guidance/instructions). The sort of top-down control in these sorts of rapid endogenously-cued shifts may be different than what we see in this pilot (and what is described in this exp).'''
* Other experiments have found the following attending-to-location components after cue onset: early directing attention negativity (EDAN) 200-400ms at posterior parieto-occipital; anterior directing attention negativity (ADAN) 300-500ms at frontal; late directing attention positivity (LDAP) ~500ms at lateral ventral occipito-temporal.
* See [[Ideas for ERP analysis]] for stim/analysis info.
* When a stim appears in the expected (cued) location, greater P1 effect (112-140ms) in its contralateral hemisphere. When the expected color appears, larger positivities at F3/4 sites (128-228ms) and Oz (152-188ms).
* Overall, similar top-down mechanisms for location and for color after cue onset (these are cued conditions vs neutal). Positivity over parieto-occipital regions (bilateral) largest at 340ms, generated from ventral-lateral occipital cortex. Negativity between 400-640 (avg 540ms) over fronto-central, generated more anteriorally and medially. Only by ~750ms are there color vs spatial distinctions: both generated from dorsal anterior and ventral posterior cortex, near motor areas, but dipoles had different orientations. '''Conjunction cues (our subjects are in effect kind of doing conjunction searches)''' had less positivity than above at 340ms; greater central positivity at 540ms and beyond.
* '''Basically: top-down mechanisms for selective feature attention (in this case, location/color) are not feature-specific; differentiation happens at around 750ms after cue onset, a significant latency. Suggests that in our study it might be difficult to disentangle feature (motion vs color vs shape) attention; if all cues are going to elicit the same general pattern of activity and differences only appear over 700ms later. However, this study does not deal with shifts of attention, so it might not be bad news.'''


'''Scerif G, Worden ME, Davidson M, Seiger L & Casey BJ. (2006). Context modulates early stimulus processing when resolving stimulus-response conflict. Journal of Cognitive Neuroscience, 18(5), 781-792.'''
* http://proxy.lib.sfu.ca/login?url=http://search.ebscohost.com/login.aspx?direct=true&db=afh&AN=21004444&site=ehost-live
* An EEG study about how '''context affects non-spatial early stim processing (using a flanker task) - we're looking at categories, which could be considered context in effect, and early/rapid stimulus processing based on category/context.'''
* This study uses a modified '''flanker task'''. Flanker 101: the target stimulus is flanked by distractor stimuli. When the distractor/flanking stims are congruent with the target stim, this is called a compatible trial; subjects are slower responding to target stims when they are flanked by incompatible stimuli. This is due to what is called '''stimulus-response conflict'''. Manipulating the "context" of flanker tasks - ie, latency, spatial configuration, frequency of incompatible trials - can reduce its effects. A subject is faster to respond to an incompatible trial if it was preceded by an incompatible trial rather than a compatible trial - this is called conflict adaptation.
* "Tasks that require the flexible control of conflict" - '''I would say categorizing a stimulus fits into this sort of task''' - increased activity in dorsolateral prefrontal cortex (.. but come on, every study studying everything seems to have DLPFC activity..), anterior cingulate cortex, and superior parietal cortex. But these happen "later" at the response selection stage - these authors want to study early effects, and '''see if conflict can be controlled early through sensory gating of relevant/irrelevant stimuli (we're hoping there will be early effects on relevant/irrelevant features)'''.
* Previous studies have suggested and supported the idea that as subjects get used to incompatible flanker trials, they are actually learning to direct their spatial attention specifically to the target stim, allowing them to more easily ignore the flankers. '''Other studies reviewed here have shown this sort of phenomenon as well - attentional direction to feature (location, color, etc) increases sensitivity to the feature, and facilitates processing. We should see this happen in the pilot study for sure.'''
* Previous findings: P1/N1 responses are enhanced for cued '''locations'''; cued '''features''' show later slightly later differences (called selection negativity; SN).
* This study: how are early visual evoked potentials modulated by preceding trials (context)? Are evoked potentials affected by visual features of flanker stims (context)? Will no-target trials (ie, flankers only) reveal information about attentional allocation based on preceding trials (context)? [[Ideas for ERP analysis]] contains info about the stims/analysis they did.
* Found that P1 amplitude is higher in incompatible trials preceded by incompatible trials. '''Not sure, but this might suggest that in our pilot study we'd find higher P1 amps when attentional condition is repeated (ie two attend-colors in a row). However, we probably won't be looking at that much. It may come up in our real experiment if we're looking at optimization or effects of feedback or something.''' To look at attentional allocation, examined target vs. no-target trials. This showed attentional effects of context as early as 100ms. '''Encouraging; our study wants to find early visual effects of context (category) as well; this supports that we should be able to find them.''' Authors say these P1 modulations depend on attentional selection on target and feature characteristics of flankers. Feature characteristics of flankers include spatial frequency, orientation, configuration, and separation. Authors suggest attention can be directed to any of these. '''Suggests deployment of stimulus-specific selective attention; good!''' Also, fastest RTs to incompatible trials preceded by incompatible trials - posited this is not because of spatial attention mechanism but because of feature-based mechanism. Authors factor out repetition priming as an explanation as well.

== Non-spatial shifting between objects ==

''' Valdes-Sosa M, Bobes MA, Rodriguez V & Pinilla T. (1998). Switching attention without shifting the spotlight: Object-based attentional modulation of brain potentials. ''Journal of Cognitive Neuroscience, 10''(1), 137–151. '''
* http://www.mitpressjournals.org/toc/jocn/10/1
* See [[Ideas for ERP analysis]] for detailed info on the stims used and analysis done. These authors determined that attention to one of two superimposed objects suppresses P1 and N1 responses to changes in the unattended object.

== Non-spatial shifting between features ==

''' [[Nobre AC, Rao A & Chelazzi L (2006)]]. Selective attention to specific features within objects: Behavioural and electrophysiological evidence. Journal of Cognitive Neuroscience, 18(4), 539-561. '''
* Authors are using EEG to look at feature selection independent of spatial attention. Check it out. They have bidimensional stimuli (color and motion) - on each block, subjects are to attend to one of the dimensions and respond accordingly. See [[Ideas for ERP analysis]] for much briefer info about their stims/analysis. KM


'''Liu T, Slotnick SD, Serences JT & Yantis S. (2003). Cortical mechanisms of feature-based attentional control. Cerebral Cortex, 13, 1334–1343.'''
* http://cercor.oxfordjournals.org/cgi/reprint/13/12/1334
* This was an fMRI study looking at the mechanisms of feature-based attentional control. Previous research has shown that attention to perceptual features of a visual stimulus modulates activity in extrastriate visual areas. '''Attending to motion enhances activity in area MT+. Attending to color enhances activity in V4/V8.''' 
* Authors designed their study to remove the possibility of spatial shifts in order to investigate only shifts between motion and color. Subjects saw random dots (all one color - green, red, blue, yellow, cyan, magenta were used); most moved in the same direction (NE, E, SE, SW, W, NW). Once per second, color and direction of movement changed. Subjects were trained before the experiment to monitor two colors or directions. These corresponded to cues: "hold" attention (continue attending to the feature you are attending to) or "switch" attention (switch to the other feature). Each subject was trained on two different colors/directions. Subjects were to respond by pressing a button (one in left hand, one in right) to indicate whether the instruction was "hold" or "switch." 
* Authors considered "extrastriate visual areas as the recipient of attentional control signals, showing the effects of attention and fronto-parietal areas as the source of such signals, exerting control over attention." Because both features were always present, the brain activity observed corresponded to switching and sustaining attention, without the interference of any perceptual changes. When motion was attended, significantly more activity over bilateral MT+; for color, right fusiform gyrus (which is slightly anterior to V4/V8). Authors suggest the unilateral significant activation may be due to the statistical thresholds they used - a relaxed criterion shows significant activity in left fusiform as well.
* The authors are using the following logic: areas with sustained (tonic) neural activity maintain attention by providing a continuous biasing signal; areas with transient (phasic) activity send neural pulses to alter attentive state. According to their results, sustained activity for motion is found in bilateral precentral gyrus and superior/inferior parietal lobule, while sustained activity biasing to color is found in medial superior frontal gyrus. Transient activity presumably indicating attentional shifts (regardless of switching from motion-color or color-motion) was found in left precentral gyrus, precuneus, and left intraparietal sulcus. The two types of activity (sustained/transient) work together in feature-based attention shifting, though authors have no account for the nature of their interaction (and suggest that ERP might give more insight into this than fMRI).

= Papers to Read =

*''' - needs to be culled'''

'''Gramann K, Toellner T, Krummenacher J, Eimer M & Muller HJ. (2007). Brain electrical correlates of dimensional weighting: An ERP study. Psychophysiology, 44, 277-292.'''
* This is an ERP study of visual search. '''Visual search is not really what we're looking at, but I checked out this article because they are studying changes in dimensional weights using ERPs.''' That is, participants are doing visual search tasks that require the detection (present/absent) of one target that differs from an array of distractors on one feature. The feature (ie color) requiring detection on a trial may be the same as the preceding trial (ie, color again) or may be different (ie, orientation). Behavioural studies find that RTs to changing target features are slower than when two trials repeat target features ("cross-dimension search costs"). These authors are taking similar studies into EEG domain. They want to find out if changing dimension(feature)-weights when a subsequent trial has a different target feature happens before or after target detection. '''This may offer useful information for our study, since there are few studies of shifting between features. Shifting your dimension-weights to changing target features is ''sort of'' like shifting attention to different features of a stimulus. Their paradigm essentially controlled what feature must be attended, without cuing.'''

''' Corbetta M, Miezin FM, Dobmeyer S, Shulman GL & Petersen SE. (1991). Selective and divided attention during visual discriminations of shape, color, and speed: Functional anatomy by positron emission tomography. ''Journal of Neuroscience, 11''(8), 2383-2402. '''
* PET
* http://www.jneurosci.org/cgi/reprint/11/8/2383

'''Stoppel CM, Boehler CN, Sabelhaus C, et al. Neural mechanisms of spatial- and feature-based attention: A quantitative analysis. BRAIN RESEARCH   Volume: 1181   Pages: 51-60   Published: NOV 21 2007'''
* fMRI
*http://dx.doi.org/10.1016/j.brainres.2007.07.019

Attention and memory-related responses of neurons in the lateral intraparietal area during spatial and shape-delayed match-to-sample tasks
* single-cell
* http://jn.physiology.org/cgi/reprint/95/2/1078

''' Li S, Ostwald D, Giese M & Kourtzi Z. Flexible coding for categorical decisions in the human brain. ''Journal of Neuroscience, 27''(45), 12321-12330. '''
* fMRI
* http://www.jneurosci.org/cgi/reprint/27/45/12321

''' Mirabella G, Bertini G, Samengo I, Kilavik BE, Frilli D, Della Libera C & Chelazzi L. (2007). Neurons in area V4 of the macaque translate attended visual features into behaviorally relevant categories. ''Neuron, 54''(2), 303-318.'''
* single-unit
* http://dx.doi.org/10.1016/j.neuron.2007.04.007

''' Muller MM & Keil A. (2004). Neuronal synchronization and selective color processing in the human brain. ''Journal of Cognitive Neuroscience, 16''(3), 503–522. '''
* EEG
* http://proxy.lib.sfu.ca/login?url=http://search.ebscohost.com/login.aspx?direct=true&db=afh&AN=12615432&site=ehost-live

'''Anllo Vento, L., & Hillyard, S. A. (1996). Selective attention to the color and direction of moving stimuli: Electrophysiological correlates of hierarchical feature selection. Perception & Psychophysics, 58, 191-206.''' 
* EEG
* Not available online.

'''McMains SA, Fehd HM, Emmanouil TA, et al. Mechanisms of feature- and space-based attention: Response modulation and baseline increases. JOURNAL OF NEUROPHYSIOLOGY   Volume: 98   Issue: 4   Pages: 2110-2121   Published: OCT 2007'''
* fMRI
* http://jn.physiology.org/cgi/reprint/98/4/2110

'''Schoenfeld MA, Hopf JM, Martinez A, et al. Spatio-temporal analysis of feature-based attention. CEREBRAL CORTEX   Volume: 17   Issue: 10   Pages: 2468-2477   Published: OCT 2007'''
* EEG, MEG, fMRI
* http://cercor.oxfordjournals.org/cgi/content/abstract/17/10/2468

'''Serences JT, Boynton GM Feature-based attentional modulations in the absence of direct visual stimulation NEURON Vol/Issue: 55 (2), Date: 2007, Pages: 301-312 '''
* fMRI
* http://dx.doi.org/10.1016/j.neuron.2007.06.015

'''Pre-target activity in visual cortex predicts behavioral performance on spatial and feature attention tasks'''
* http://dx.doi.org/10.1016/j.brainres.2005.09.068

'''top-down attention selection is fine-grained'''
* http://www.journalofvision.org/6/11/4/
* eyetracking - came up in a search - might not be great for eeg but interested to see what this is about

'''Heslenfeld DJ, Kenemans JL, Kok A, Molenaar PCM BIOLOGICAL PSYCHOLOGY Vol/Issue: 45 (1-3), Date: 1997, Pages: 183-215'''
* http://dx.doi.org/10.1016/S0301-0511(96)05228-3


Attention modulates gamma-band oscillations differently in the human lateral occipital cortex and fusiform gyrus 

Sensory suppression during shifts of attention between surfaces in transparent motion 

Biasing the brain's attentional set: II. Effects of selective intersensory attentional deployments on subsequent sensory processing

The temporal flexibility of attentional selection in the visual cortex

Title: Event-related brain potentials in the study of visual selective attention Author(s): Hillyard SA, Anllo-Vento L

SELECTIVE ATTENTION TO COLOR AND LOCATION - AN ANALYSIS WITH EVENT-RELATED BRAIN POTENTIALS Author(s): HILLYARD SA, MUNTE TF (not online check lib)

anto-v luck hillyard spatio-temporal dynamics of attention to color