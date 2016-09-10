* Back to [[RB-vs-II]]
=== Papers of Interest ===

==== Lewandowsky manuscript (2009) - Working Memory & Categorization ====
[[User:MikeWood|MikeWood]] 11:32, 3 November 2009 (PST)
*Part of the ongoing debate over single vs. multiple category learning systems
*Involves modeling the 6 problems from Shepard, Hovland & Jenkins and correlating performance with several measures of working memory span.
*Composite working memory measure used - includes ospan, memory updating, sentence span, and spatial STM. Used SEM to find a single latent variable contributing to all measures of working memory, and called it WMC.
*Heavy use of SEM means I can't vouch for all the stats - much of it is unfamiliar and somewhat arcane, but what I can understand seems fairly reasonable. The upshot is that there's a single latent variable that underlies performance across all six problem types, and it is significantly correlated with WMC. The fact that WMC underlies performance in all different category structure types (RB, II, and unstructured) speaks against the Mashby-type multiple-systems view of category learning. RB, II, whatever, it all depends on WMC in some way.
*My only real statistical objection is that there's little indication of goodness of fit, or in the case of the WMC/Learning factor regression, proportion of variance accounted for. The relationships are highly significant in a purely statistical sense, but it's not clear how much variance is shared - I suspect it is lower than L would have us believe. Part of this might stem from my own misunderstanding of the relevant stats in SEM, but the information is not forthcoming even in simpler analyses.
*'''Lewandowsky cites us. Twice.'''
**''It follows that WMC may be associated with people's ability to allocate dimensional attention during category learning. To date, only one small-scale study has examined this potential link: Blair et al. (2009) correlated performance on a single complex-span task with an index of attentional allocation derived from eye-movement data. Blair et al. found a moderate but significant negative correlation between the two measures early (but not late) in learning, suggesting that low-span individuals can allocate attention more effectively than high-spans prior to learning of the category. However, because Blair  dichotomized early and late learning trials on the basis of a performance criterion, an alternative interpretation of this result is that WMC mediates the lag between attention allocation (as measured by eye movements) and classification learning (as measured by explicit responding). Thus, if people with low WMC take longer to learn upon allocating their attention than high-WMC individuals, this would generate the spurious appearance that complex-span is negatively correlated with attention allocation prior to having learned the category.''
***In other words, the earlier optimization for low-WM people is actually an artifact of later learning. Lewandowsky is suggesting that both groups optimize around the same time, and the difference is that the high-WM people learn basically right after doing so while the low-WM people take a while to learn after optimizing.
**He also takes us to task for using a relatively small sample and only one WM task with seemingly mediocre reliability (Cronbach's alpha for ospan = .78). But really, that's not bad reliability, and a sample of 66 really ought to be sufficient to detect any respectable effect size.

==== A rough reading of Decaro, Carlson, Thomas, and Beilock (2009) response to Tharp and Pickering ====

(The analyses on WM used ''only'' subjects with WM score on extreme ends)

Given a more stringent learning criterion (16 consecutive correct trials), it takes MORE trials for the low WM to hit criterion than the high WM. Therefore the conclusion that people with lower WM is better at procedural learning is called into question.

Using a modeling approach I haven't read into yet, they found that most people in low WM persisted in using one dimensional rule while people with high WM started to test more complex rules, as the trials progressed. In the end, more people with high WM had optimal bound (according to the modeling) than low WM. The authors concluded that II hit the 6 consecutive criterion because the one dimensional rule was "good enough" for that to happen by chance earlier than the complex rule people. (i think the chance is .75^6 = .18 for any 6 trials)

Basically it's a whole problem on the current interpretations of Mashby's paradigm (mostly the same things that we've been thinking about).

I will try to write on the modeling method they're using soon-ish.


==== A note on DeCaro, Thomas, and Beilock (2008): Further data demonstrate complexities in the assessment of information–integration category learning ====

[[Media:Responsetodecaro.pdf]]
* This is a brief article, in press, Cognition, by Tharp and Pickering.
* They take issue with the II task Beilock used. They've used it in the past themselves, and have found problems with it.
* DeCaro et al hypothesized, and reported, that high WM delays the shift from explicit to implicit system because high WM people persist in using rules.
HOWEVER:
* Tharp and Pickering: in II, CP doesn't reflect actual II learning. You can have alternative ways of verbalizing II task rules while still getting reasonable accuracy, and you'll probably hit criterion even if you haven't II-learned. They calculated two kinds of verbal rules that II could have used: a unidimensional rule could achieve 75% on II tasks, and 3 (depending on dimensions) rule-plus-exceptions that could be perfectly predictive. Either way, you'll hit a CP without actually learning procedurally (still using explicit/verbal/rb system).
* They did a similar experiment to DeCaro and used 16 as a CP (also did analysis on 8 as a CP, which is what DeCaro used). Using 16 vs 8 as CP on a RB task didn't really change number of "learners" but SIGNIFICANTLY changed II: 68 hit 8 as a CP, 45 hit 10 as a CP, and only four hit 16 as a CP. Interpretation: II "learners" are not implicit procedural learners. Using a UD rule means you'll hit CP by chance.
* In theory, faster CP in an II task should mean "superior" II learning, so number of trials-to-criterion (earlier CP II learners) SHOULD correlate negatively with '''OVERALL''' accuracy. It does not. People who hit CP sooner in this II, at least, are not better II learners.
* They modeled II responses (not using interrater judgments like we did, but with actual computing) up to start of CP (so, subjects should've learned) and found: 10% were guessers/randoms, 44% were using a UD rule; 13% were using incorrect multidimensional rules, and 32% were using correct MD rules (this can include rule plus excep as well as true II learning).
* The majority of their II learners were able to tell experimenters the perfectly predictable verbalized rules that they used.

THEIR ACTUAL INTERPRETATION OF DECARO ET AL:
* Rather than disengagement of verbal system, the faster learning in II with '''low''' WM reflects persistence of a unidimensional rule that allows people to hit CP at "random". (Note that DeCaro did not report overall accuracy, ONLY log-transformed trials to CP.)

====COVIS and RB/II dissociations====
* '''These papers answer the question: why is it valid to make a distinction between RB and II?'''
* [[Summary: Human Category Learning]] - This is the Mashby review about different kinds of category learning, including prototype distortion and weather-prediction tasks, but the wiki mostly has information about RB and II, their differences, and a couple of things we should keep in mind when doing the eyetracking.
* [[Summary: COVIS]] - This is the original 1998 paper proposing COVIS, which is a nice neuropsychologically-based theory (COmpetition between Verbal and Implicit Systems) that describes the types of dissociations that should be seen in categorization studies of RB/II and why they're there - multiple systems for category learning.
* Summary: [[Mashby2004]] - This has a bit of additional information about COVIS, and the ''a priori'' assumptions COVIS makes about the types of dissociations seen in RB vs II tasks.
* Summary: [[Stanton and Nosofsky (2007): Summary and Discussion]] - This is the Stanton and Nosofsky reply to the above 2004 paper.
* Maddox, Ashby, Ing, & Pickering. (2004). '''Disrupting feedback processing interferes with rule-based but not information-integration category learning.''' Memory & Cognition 32(4) 582-591.
* Maddox & Ing (2005) '''Delayed Feedback Disrupts the Procedural-Learning System but Not the Hypothesis-Testing System in Perceptual Category Learning''' 
* Maddox, Ing, Lauritzen (2006) '''Stimulus modality interacts with category structure in perceptual category learning'''
* Nomura EM (Nomura, E. M.), Maddox WT (Maddox, W. T.), Filoteo JV (Filoteo, J. V.), Ing AD (Ing, A. D.), Gitelman DR (Gitelman, D. R.), Parrish TB (Parrish, T. B.), Mesulam MM (Mesulam, M. -M.), Reber PJ (Reber, P. J.) 2007 Neural correlates of rule-based and information-integration visual category learning. Cerebral Cortex
====Working Memory====
* Unsworth N, Heitz RR, Schrock JC, Engle RW (2005) An automated version of the operation span task BEHAVIOR RESEARCH METHODS 37(3) 498-505
** This is the paper detailing the automated OSPAN task we used.
** Gives you four variables: absolute span (sum of all correctly recalled set sizes), total correct (total number of letters recalled in the correct position), math errors - time (number of math errors in which the participant exceeded the time he or she was allowed to solve the math), and math errors - accuracy (number of math errors in which the participant simply solved the math operations incorrectly)

====Fixations====
* '''Land MF (2009) Vision, eye movements, and natural behavior. VISUAL NEUROSCIENCE 26(1), 51-62.''' Mostly a review, talks about the tea and peanut butter studies in detail, some other embodied stuff. Not too much about relevant/irrelevant, except: in Hayhoe et al 2003: with an equal number of task-relevant and -irrelevant objects present, participants spend about equal time on relevant and irrelevant objects. After receiving task instructions, 16% of fixations are to irrelevant objects, 84 to relevant.
* '''van der Schoot M, Vasbinder AL, Horsley TM, et al. (2008) The role of two reading strategies in text comprehension: An eye fixation study in primary school children. JOURNAL OF RESEARCH IN READING 31(2), 203-223.''' Study on relevant vs irrelevant text elements. Distinguishing between these allows for better reading comprehension. Cited Kaakinen et al 2002 2003, Reynolds 2000 as examples of studies where we find longer fixation times to important than unimportant information - I will look and find out what the approximate ms difference is. In this study, the first fixations to target words were significantly different by 5 ms (relevant words 235 ms, irrelevant 230 ms) as were the sum of the fixations to target words (includes re-fixations, relevant 393 ms, irrelevant 377 ms). A participant's difference between rel-irrel (for total sum fixation duration, but not first fixation) can predict reading comprehension.
* '''Kaakinen JK, Hyona J, Keenan JM (2003) How prior knowledge, WMC, and relevance  of information affect  eye fixations  in expository text JEP:LMC 29(3) 447-457.''' Used Deneman & Carpenter 1980 reading span test. Had people read about diseases (rare, common) and were given a perspective to take (ie focus on one disease) that directs what is relevant. Found that relevant sentences attracted longer fixation times than irrelevant. This is more prominent when reading rare vs familiar information. Three-way interaction: familiarity, relevance, and WMC group (low, mid, high). For low and mid spans, fixation times to relevant were longer than irrelevant (familiar: 1990 vs 1812 ms low; 1981 vs 1870 ms mid; unfamiliar: 2290 vs 1942 ms low; 2304 vs 2085 ms mid). For high spans, no significant difference: familiar 1817 rel 1913 irrel, unfamiliar 2258 rel 1891 irrel.
* '''Underwood G, Foulsham T (2006) Visual saliency and semantic incongruency influence eye movements when inspecting pictures QUARTERLY JOURNAL OF EXPERIMENTAL PSYCHOLOGY 59(11) 1931-1949.''' Itti & Koch (2000): It may be that low-level visual characteristics combine to build a saliency map that can predict eye movements to a static scene, especially first fixations. This maps pretty well to human data when people are told to simply look at a scene for a later memory test. In a second task, subjects were preforming a visual search task for a target object. Saliency is overridden and subjects make shorter fixations (because objects are essentially irrelevant to the search task now). Not quite the same as what I'm looking for, but interesting still.

=== Maddox/Ashby/Kruschke/Nosofsky etc replies ===
* LL

==== Nosofsky and Kruschke (2002), Single-system models and interference in category learning: Commentary on Waldron and Ashby (2001) ====
* W&A found greater interference in learning simple 1D categorization role than complex 3D while performing concurrent task
* COVIS-category learning takes place through explicit rule learning and a form of implicit procedural learning.
* ALCOVE-single system model that is sufficient to account for a large number of the phenomena of interest
* Subjects learnt categories under single-task or dual-task conditions. (dual=perform numerical stroop task while learning categories)


* Ashby found: concurrent stroop task impaired leaning of simple category structure involving the single-D rule but didn’t impair leaning complex category structure using 3Drule.
* Results are predicted by COVIS model and inconsistent w/ ALCOVE predictions
“if...there is only a single system that operates on all rules, then the degree of concurrent task interference for the more complex rules should always be >= interference for less complex rules”
** results showed opposite; said “our results are incompatible w/ all existing single system models of category learning.
* ALCOVE: store individual exemplars. Classifications by how similar item is to the stored exemplar
* similarity among exemplar influenced by attention-learning process where component dimensions of the exemplars are differentially weighted


* Nosofsky says: ALCOVE naturally predicts result by assuming that its selective attention learning process is disrupted by concurrent task.
** given a disputed attention-learning process, ALCOVE is highly constrained to predict pattern of interference effects as reported by ashby
** Ashby doesn’t distinguish between single and multiple systems

==== Single vs. multiple systems of category learning: Reply to Nosofsky and Kruschke(2002) ====
* Nosofsky &K overstated ability of ALCOVE to account for W&A results
* show: only versions of ALCOVE that actually fit W&A accuracy & data make incorrect predictions about other previously unreported features of the exp’t
**  made the prediction that after reaching criterion accuracy of simple category structures, participants have no idea that 1D was relevant in dual-task cond.
** evidence that disconfirms this


* ALCOVE fits W&A data only under extreme assumption: no attentional learning at all in dual task conditions
* tested by A&W; contrast to ALCOVE predictions, all participants showed perfect attentional learning and significant attentional learning.

* COVIS (dual-system) assumes explicit and implicit category learning systems
** COVIS gives greater weight to explicit system
** Does explicit system contribute to category learning under dual task conditions?
** Does explicit system learn correct unidimensional rule in presence of dual task?

===Active Learning===
'''Active Learning Papers:'''--[[User:AaronAncell|AaronAncell]] 14:44, 29 June 2010 (PDT)

(all papers are on the cslab space under CSLab/Articles/Active Learning)

====Castro, R., Kalish, C., Nowak, R., Qian, R., Rogers, T., Zhu, X. (2008) "Human Active Learning." Advances in Neural Information Processing Systems (NIPS) 22.====

Cited: 7 times

''Experiment:''
*Two-category learning task with stims varying along a single dimension.
*On each trial, participants were presented with a stim and its label. Every three trials participant were asked to guess the decision bound between the two categories.
*Participants were in one of three conditions:
**Random: The passive learning condition in where which labeled stim was presented was random for each trial.
**Active learning: Participants chose which stim they wanted to see the label for.
**Machine-yoked: A hybrid condition in which the labeled stims presented were chosen by a machine learning algorithm.

''Results:''
*Those in active condition made fewer errors estimating the bound between categories.
*Those in machine-yoked condition did as well as those in active condition at low noise levels, and outperformed those in the active condition at high noise levels.

''Conclusions:''
*People are able to use active-learning to learn categories faster (though performance can diminish under high noise conditions.
*Suggests that passive learning is not a good model of humans' ability to learn, and that more attention should be paid to active learning (which has largely been ignored).


====Kruschke, J. (2008) Bayesian approaches to associative learning: From passive to active learning." Learning & Behavior, 36, p. 210-226.====

Cited: 17 times

*Reviews and compares Bayesian learning models to traditional models. Then explores Bayesian models that incorporate active-learning goals.
*Different combination of Bayesian models and active-learning goals generate different predictions.
*Some of these combinations conflict with existing human data (a Kalman Bayesian filter combined with an active-learning goal of maximizing information gain conflicts with the findings of Vandorpe et al. (see below). Other combinations (a noisy logic gate combined with the same active-learning goal) accord with this data.


====Vandorpe, S. and de Houwer, J. (2006) "People want to see information that will help them make valid inferences in human causal learning." Memory & Cognition, 34, p. 1133-1139.====

Cited: 1 time (by Kruschke, above)

*Subjects did a causal reasoning task in which one causal relationship could be inferred from the training set and one could not. 
*After training, subjects were asked which missing piece of information they would like to see.
*One piece allowed them to make the inference they could not previously make, while the other allowed them to make the inference they could already make.
*All participants chose to see the piece of information that would allow for the previously impossible inference.
*In a follow up experiment using two different conditions, people again tended to choose the piece of information that would allow them to remove the uncertainty.
*These results support higher-level reasoning (active) models of causal learning over more traditional passive learning.

=== Referee feedback ===

==== Attentional blink ====
* I could find two papers that make reference to the AB and 'categories' that aren't digit vs. letter categories: The duration of the attentional blink in natural scenes depends on stimulus category (Einhauser, Koch, & Makeig, 2007); Attentional and perceptual factors affecting the attentional blink for faces and objects (Landau & Bentin, 2008) and although interesting (they cover what you would expect from their titles) don't see any clear and obvious reason for these supporting our argument. KM
==== Associative learning ====
'''Wills (2009) Prediction Errors and Attention in the Presence and Absence of Feedback. Current Directions in Psychological Science, 18(2) 95-100.''' KM
* This is a nice succinct paper reviewing some things on associative learning and feedback Wills has done recently. Talks about cue competition (we learn more from prediction errors than non-errors) and describes classic cue competition study: A causes event and B doesn't, A+X and B+Y both cause event, does Y cause event? Does X? People think Y is more likely to be a cause of event than X. This is backed up by EEG: Y causes a "selection negativity" such that the ERP to Y is slightly less positive than the ERP to X, indicating that more attention is being paid here. (In other words, think about the ERN stuff we talked about in Cognition long ago by John: fERNs are elicited by surprising outcomes.)
* Now, how does learning occur in the absence of feedback? A really clever study shows how this might go: People are trained to categorize (A/B) a set of patterns (that look like those modern fancy bar codes for your iphones). People who have been pre-exposed to these patterns learn differently than people who are simply trained: when aspects of the pattern that '''predict category membership are rarer than those that do not''', they learn faster than those not pre-exposed. When the aspects of the pattern that predict category membership are '''more common''' than those that do not, it actually '''hinders''' their learning.  (I find this very convincing -- looking at stimulus sets, they look identical to me!) As they say: "..people make predictions about the co-occurrence of features and those features hardest to predict by co-occurrence are the ones that become psychologically most salient."
* Wills points to a paper (Wills et al 2007) that tracked eye-movements and suggest people spend more time looking at objects that are involved in a lot of errors rather than those that are not (makes sense and gives me ideas for ASSET).
* I do believe this paper (or some of the original studies) would lend useful support to ORIS (although I'm finding more connections to asset/errordrivenlearning). Considering how to work this into intro or conclusion - what's important here for making a model? Also he argues this is a relatively low-level thing, not top-down (especially with ERP evidence), this might support the fixation duration differences.

'''Wills, A.J., Lavric, A, Croft, G. and Hodgson, T.L (2007). Predictive learning, prediction errors and attention: Evidence from event-related potentials and eye-tracking. Journal of Cognitive Neuroscience. 19, 843-854. ''' KM
* Associative learning is much like category learning, I see why they suggested this. Authors review literature and discuss the Pearce-Hall error-driven-account that predicts increase in attention to a stimulus associated with prediction errors, and the "Mackintosh-Kruschke" account that predicts features that well-predict outcomes are most attended, and features that do not predict outcomes well are less attended. Authors are interested in attentional differences during associative learning.
* Exp 1: An ERP study of cue-competition. Phase 1, learn A+ and B-. Phase 2, learn AX+, BY-. Phase 3, see A+, B-, AX+, BY+, and X, Y with "data missing" (X and Y alone are unknowns). EEG was recorded during Phase 3 (essentially after learning). Behavioural results were as expected for the cue-competition paradigm. They found increased anterior N1 and selection negativity to Y-alone as compared to X-alone stimuli. The idea is that when subjects see AX, A is known to cause + so X receives less attention and is not associated with errors; for BY, B is known to not cause + so Y receives increased attention. This is an early attentional differentiation that begins first in the inferior temporal cortex and moves to the posterior parietal cortex (indicative of selective attention mechanism).
* Exp 2: An eyetracking study of the same, but instead looked at phase 2 (during learning). Behavioural results were as expected. Looking at trials with two features (AX and BY) they found that mean dwell time and percent of viewing time was higher for Y (435ms; 46%) than for X (337;37%) features. They also found a relationship between mean dwell time difference to X and Y in phase 2, and the mean proportion of "fever" (vs no fever) responses difference to X-alone and Y-alone stims in phase 3.
* General: interesting paper that will lend support best in our intro, I think. Again helping me think more about ASSET than ORIS!
'''Beesley & Le Pelley (2010) The influence of blocking on overt attention and associability in human learning. JEP Animal Behaviour Processes'''KM
* More discussion of Rescorla-Wagner, Mackenzie, Pearce-Hall learning. Extends the above paper by looking at novel associations with blocked cue. (Note: they usually, I think always, say "cue" in this paper. Wills, above, often says "feature". I think that's interesting.) Essentially found that less time is spent on blocked cues, and novel cue learning for blocked features is hindered. There is a relationship between attention and learning in that more proportional time spent on control cues during an earlier stage predicts preference for control cue outcomes (rather than novel outcomes). 
* General: Less related to ORIS than Wills, because this focuses on forging new cue relationships after blocking. Still interesting read - lays out RW/M/PH attentional predictions clearly in case anyone's interested.