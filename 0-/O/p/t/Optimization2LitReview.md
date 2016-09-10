* Back to [[Optimization]]

= Research questions =
* Behavioural optimization is characterized in a variety of ways in the literature. Usually, there's a trade-off: cost/benefit, speed/accuracy, that sort of thing. Other things people may optimize to include rewards, the reduction of conflict or uncertainty, efficacy of exploitation vs exploration, speed of information access, and so forth. We're going to look at some of the ways these concepts are talked about in the literature.

= Summarized papers =

== Gaze / eye-movement path learning ==

'''Grosbras MH, Leonards U, Lobel E, Poline JB, LeBihan D, Berthoz A (2001) Human cortical networks for new and familiar sequences of saccades CEREBRAL CORTEX 11(10) 936-945.''' http://cercor.oxfordjournals.org/content/11/10/936.full KM
* '''Question:''' How do the neural networks underlying very well-learned (familiar, long-term memory) and newly learned (short-term memory) scan paths?
* '''Methods''': Two kinds of paths. One (familiar) trained over four days; then on day five, a testing session with fMRI. At testing session subjects also performed new scan paths.
* '''Results:''' Common activation in FEF, SEF, and parietal areas. Higher activation for new paths (likely because new requires higher attentional load - not automatized). Additional new path areas: pre-SEF, precuneus, striatum. Additional familiar path areas: right parieto-occipital sulcus, right medial temporo-occipital region. Decreased activity in dorsomedial FEF, SEF, IPS reflect decreases in effort to execute paths. Lots of discussion about particular areas and their functions and relationships with the current task. For our purposes, the most important thing: "the execution of oculomotor scanpaths depends on the familiarity of the executed sequence. Familiarity is reflected in the reduced activity in an oculomotor network common to all saccadic sequence performance, and in specific activation sites for the execution of either new or familiar sequences. The change from one oculomotor network to another depends on the degree of practice of the sequence, or, in other words, on the stage of procedural learning. We hypothesize that this change corresponds to a transition from an effortful to an automatic processing mode, liberating attentional and working memory resources for other behavioral needs"
* '''Citation:''' Different cortical networks are recruited when executing new vs. familiar saccade paths. The acquisition of information in the current study is performed in the same way repeatedly (20/24 times) once subjects are familiar with the category structure. The two common strategies in our 5to1 condition (21/213 and 12/123) begin with the same two fixations, because the same motor plan is being executed every trial; the third fixation occurs only if necessary. Through practice and repetition these scan paths (21 or 12) are becoming familiar and easier, less effortful to execute.

== Individual strategic differences ==

'''Vigneau, F., Caissie, F. & Bors, D.A. (2006). Eye-movement analysis demonstrates strategic influences on intelligence. Intelligence, 34, 261-272. ''' KM
* '''Question:''' What kind of intelligence does the Raven task measure? These authors go over a lot of Raven background, but their goal was essentially to analyze eye-movement patterns to learn more about individual differences in Raven performance.
* '''Methods:''' Two distinct categories of description aggregate performance (item differences) and differential (individual differences). Measures used: 
** Alternation between AOIs
** Time spent on AOIs
** Relative time to AOIs

* '''Results:'''
* '''Citation:'''
* '''Ideas:''' Suggest that many alternations indicate a different strategy than few alternations. Many alternations = response elimination; few alternations = constructive matching. Although this doesn't map perfectly onto 5to1/category features, many/few alternations between features could be a strategy to look for. Consider writing an extractor.

== Discussions on Dissociations ==

'''Smith EE, Patalano AL, Jonides J (1998) Alternative strategies of categorization. Cognition, 65 (2-3) 167-196.''' - JB

This was a relatively long article so I've extracted a number of quotes that I believe are important. The experiment that underlies a lot of the thinking in the article is one where subjects are induced to either use a rule or similarity to previous exemplars. Stimuli were created that would result in different matches depending on whether the subject had the rule or if they were using general similarity. The authors then look at corroborating evidence for separate systems from several other studies and neuroimaging data. Relevant quotes from the paper are provided below:

"Even when a rule is present that can be used for categorization, subjects will also invoke a similarity procedure if the test object contains information that is characteristic of one of the target categories."

"What is less likely is that working memory plays much of a role in the natural-category experiment s. With natural, semantic categories, one does not have to rehearse the rule (necessary feature), nor keep track of how many attributes have been checked thus far, but there may still be a need for keeping some information in an activated state. "

"For one thing, these studies deal more with the acquisition of novel categories than they do with categorization using already learned categories, and it is the latter topic that has been the main concern in this paper."

"In single-cell studies with non-human primates, neurons in this area of parietal cortex have been found to ﬁre when the organism must selectively attend to certai n locations (Bushnell et al., 1981). And studies with human neurological patients show that damage to this region of parietal cortex is associated with impairment s in spatial, selective attention. As we have noted repeatedly, selective attent ion is part of rule application but not exemplar similarity, and hence the activation at issue ﬁts well with our proposals."

"As argued earlier, such working-memory operations should be more frequent in the Rule than the Memory condition...There are other views of the function of the prefrontal cortex. One is that it is involved whenever the person has to shift attention and processing from one subtask to another (Rubenstein et al., 1994; D’Esposito et al., 1995). Perhaps the need for Rule subjects to shift from one attribute to another is akin to a task shift. Another proposed function of the prefrontal cortex is that it is responsible for inhibition (e.g. Diamond, 1988; Shimamura, 1994). Inhibition may well have played a role in our Rule condition. Whenever a negative match was presented, its close neighbor from the wrong category may have been activated, and consequently subjects would have had to inhibit responding in accordance with this retrieved exemplar. "

"The known functionality of the activated regions supports the hypotheses that only rule application involves selective attention and working memory, while visual-perceptual and/or visual-memory processes may be common to both procedures of interest. "
 
"rule use is more affected by relative emphasis on speed (Smith and Kemler, 1984). The picture that emerges from all these studies is that, compared to exemplar similarity, rule application is a relatively slow and analytic process, presumably because it involves extensive use of selective attent ion and working memory. "



----

Neurological evidence:

*Kolodny (1994): Damage to medial temporal lobe lead to lowered performance in sorting paintings according to two artists who painted them, but not lowered performance in sorting dot patterns according to prototypes. (p.183)
Notes: Not only that this is only single dissociation, the relations of the two tasks to the Rule/Memory distinction in the paper is also sketchy.

*The citations are all kinda vague/weak/loosely connected so I'll skip a few here.

*Ullman et al. (1997) shows neuropsychological double dissociation in lexical processing.
Parkinson: "known to have problems in applying systematic procedures", made more errors on regular than irregular verbs.
Alzheimer: with memory problems, had more difficulty with irregular than regular verbs.
*Notes: Quite strong evidence for what it is, but this is a loose connection with the topic in question. - Bill


Task:
* A variant on Allen and Brooks (1991).

* Two conditions differ only in instruction: One group (Rule group) was told the rules for the categorization and the other group was not (Memory group).

* Memory/similiarity use was facilitated by the Transfer stimuli that follow the rule of one category on relevant features, but is highly similar to the other category overall.

* Features were made more distinctive with hope of increasing memory use (according to Regehr and Brooks, 1993)

*PET was used to measure sugar consumption at different parts of the brain.


Result:
* Memory group check: accuracy 24% on negative matches (features not related to rule dissimilar)

* Rule group check: accuracy 85% on positive matches (features similar overall) and accuracy 71% negative matches (features not related to rule dissimilar)

* PET: Rule group gets larger supplementary motor area activation on the left and prefrontal on the right.

Summary:
* Rule application involves selective attention and working memory, while visual-perceptual memory may be common to both procedures of interest.

== Cost-benefit allocation of attention ==

''' [[MatsukaCorter2008|Matsuka T & Corter JE. (2008). Observed attention allocation processes in category learning. Quarterly Journal of Experimental Psychology, 61(7), 1067-1097]] '''
* http://www.informaworld.com/smpp/ftinterface~content=a781443334~fulltext=713240928
* Authors say that models need to incorporate stimulus-specific attention rather than dimensional attention.
* Optimization occurs according to cost-benefit considerations rather than just relying on a simple rule.
* Authors implicate Posner & Peterson's idea of attentional hierarchy for their cost-benefit account; don't call it goal-driven or get as detailed as we do.
* KM

'''Grosskopf, B., Erev, I., Yechiam, E. 2004. Foregone with the Wind: Indirect Payoff Information and its Implications for Choice. Physica Verlag, An Imprint of Springer-Verlag GmbH. 285-302.'''AA
* '''Question:'''What is the effect of information about foregone payoffs on choice behaviour?
* '''Method:''' Participants are presented with two or more buttons they can press, and asked to press one button. They are then awarded a certain number of points based on which button they pressed, and they are either informed or not informed about the number of points they would have received had they pushed on of they other buttons. As an incentive, the points are converted to money given to the participant at the end of the study.
* '''Key Results:''' 
*information about forgone payoffs increases maximization when:
**there is a low variance environment with a large number of alternatives
**payoffs are positively correlated to alternatives
*information about foregone payoffs has decreases maximization when:
**people are drawn to highly variable but risky alternatives which usually grant low payoffs but occasionally grant high payoffs
* '''Citation:'''Information about foregone payoffs can have both positive and negative effects on choice behavior. People are initially very sensitive--in some cases irrationally so--to foregone payoff information, but their sensitivity dwindles over time. 

== Exploration vs exploitation (information access and decision-making) ==

'''Achbany Y, Fouss F, Yen L, et al. (2006). Optimal tuning of continual online exploration in reinforcement learning. Artificial Neural Networks, 4131. 790-800.'''
* The article states the exploration/exploitation trade off as an optimization problem: find exploration strategy that minimizes expected cost while maintaining fixed degrees of exploration. The researchers present a model integrating continual exploration and exploitation in a common framework that relies on iterative procedures such as the value-iteration algorithm.
** No exploration = model computes minimum cost policy.
** Full exploration = model reduces to "blind" exploration, without considering the costs.
* "continual online exploration aims to continually explore the environment, after the preliminary exploration stage, in order to adjust the policy to changes in the environment. "


'''Fu WT & Gray WD (2006) Suboptimal tradeoffs in information seeking. Cognitive Psychology 52(3) 195-242''' JB
* This paper looks at the trade-offs between information-seeking and execution costs.
* To investigate this interplay, Fu and Gray implemented a Bayesian satisficing model (BSM - "The concept of satisficing refers to the process that searches for and evaluates different options until an option is found that suffices to satisfy the goal." is built and implemented as a component of ACT-R.
* There was a high correlation between the BSM and the collected human data. The results we as follows:
:With diminishing information seeking returns, a local bayesian predictor allowed for optimal performance. What this means is that a global Bayesian predictor added nothing to the assessment of whether to continue looking for information or give-up and execute.
:When the cost or the the information structure was manipulated subjects were quicker to respond to changes in cost than they were to changes in the usefulness of information provided by seeking.
:Subjects (and the model) appeared to favour a local Bayesian predictor, even in the event that it yields sub-optimal performance. i.e. giving up prematurely. 
*How does this apply to our work?
:In a sense this could apply to the tension between II and RB. A subject may find a rule that generally works as opposed to going with a potentially locally sub-optimal shit towards an II mindset that has global performance benefits. 
:Anything else?

'''Dana H. Ballard, Mary M. Hayhoe, Polly K. Pook, and Rajesh  P.N. Rao (1997) Deictic codes for embodiment of cognition. Behavioural and Brain Science 723-767''' JB
*Deictic movements are pointing and showing movements. In this context, overt eye-movements are studied as deictic.
*The authors argue that deictic movements are a good way to study the emobodiment level of the brain because they take place at the smallest time-scale that allows for the capture of sense --> behaviour throughput.
Studying patterns of deictic movements can be useful when trying to look at questions such as the conservation of time or memory in block tasks.
*The results of the block task that the authors used, indicated that participants were more likely to conserve memory than time. They got this result by looking at patterns of eye-movement deictic when the subjects had to recreate a pattern of blocks based on a template and a resource bin. Even though it may have been faster at time to memorize the block template and simply go back and forth from the resource bin to the workspace, subjects continued to make movements back to the template, in effect offloading memory.
*This result supposedly supports their idea that attentional shifts are representative of binding an attentional pointer to object based program triggers - "Changing gaze is analogous to changing the memory reference in a silicon computer."  To conserve memory resources, subjects will try to minimize the amount of pointers they use, as opposed to the amount of objects they hold in memory.
*These results are generally in contraposition to Wayne et al.
*These results are probably most applicable to Hover. They should predict specific patterns of eye-movement at 1/3 of a second time-scale - specifically that there would be lots of mouse-overs if there was only a 1/3 of a second delay to access the information (possibly). It might be interesting to observe the relationship between time conservation and memory conservation by varying the time cost of the information access.


'''Halford et al. "Separating Cognitive Capacity from Knowledge: A New Hypothesis" Trends Cogn Sci. 2007 June ; 11(6): 236–242. doi:10.1016/j.tics.2007.04.001.''' JB

*The primary argument of this article is that "reasoning and working memory share related capacity limits".

*The researchers argue for a 3-5 chunk capacity of working memory and 4 bound variables in reasoning. They call the assessment of what constitutes a bound reasoning variable the MARC - Method for analysis of relational complexity.

*There are 3 determining criteria in MARC - establishing the least complicated relation for representing a cognitive process, the most difficult component of a task determines the degree of complexity (this sounds similar to actual complexity theory and polynomial degree), and finally, variables can only be chunked of there is no processing that must take place between them.

*There are many outstanding questions that arise from this work, and the authors mainly intend this to open up discussion about the interrelationships between reasoning and chunks in WM as opposed to making conclusive statements about the nature of WM.

*For us, the most important line comes at the end, when the authors say: "Improving experimental design. Complexity effects are not always recognised. For example, the difference between categorisation by rules and by information integration could be accounted for by complexity differences [60]. Should the effect of complexity be considered in experimental design to avoid confounding with other variables?"


'''Cohen JD, McClure SM & Yu AJ (2007).  Should I stay or should I go?  How the human brain manages the trade-off between exploitation and exploration.   Philosophical Transactions of the Royal Society Series B, 362, 933-942.''' LL
* the gist of which is basically that although models have been created to analyse the trade-off between exploration and exploitation, the models only work in a stationary situation. Whereas this is not usually the case in the real world, where a changing environment plays a big factor in decision making. The review then points out a few studies that have tried to find the mechanisms that animals/humans use to process information in a changing environment.
*Grittins Index (optimal solution to trade-off between exploitation and exploration) applies to restricted circumstances
*new studies: update estimates of rewards associated with specific action and abandon actions with diminishing values to search for more rewarding ones (Sugrue 2004, Daw 2006)
*new studies: neuromodulatory systems play critical role in regulating exploitation/exploration within certain domains of behaviour


'''Daw, N. D., O’Doherty, J. P., Seymour, B., Dayan, P. & Dolan, R. J. 2006 Cortical substrates for exploratory decisions in humans. Nature 441, 876–879.''' BH
* The authors found that no brain area had significantly higher activity during exploitative compared to during exploratory decisions.
* However during exploratory decisions, there was higher activation in the right anterior frontopolar cortex and in the anterior intraparietal sulci (bilaterally), bordering the postcentral gyrus.
* The authors suggest that the finding that there are brain regions only activation during exploration supports theories in which exploration is accomplished by overriding an exploitative tendency, but troubling for accounts that more tightly entangle exploration and exploitation.


'''Simen P, Cohen JD, Holmes P. (2006). Rapid decision threshold modulation by reward rate in a neural network. Neural Networks. 8(19) 1013-1026.'''
*"Optimal performance in two-alternative, free response decision making tasks can be achieved by the drift-diffusion model of decision making which can be implemented in a neural network - as long as the threshold parameter of that model can be adapted to diﬀerent task conditions."
*They propose a neural network model that adapts thresholds in order to maximize reward rate (previous models do not allow for threshold adaptation and were not implemented using neurally plausible mechanisms)
*Experiment: participants respond any time during the trial to say which direction the dot on the screen is moving
*Earlier proposed models: threshold was modeled simply as assigned parameters rather than neural mechanisms in their own right -- this paper's model is built upon the previous models by adding a mechanism for implementing response threshold.

* 2 alternative forced choice tasks undergo prograssive accumulation of evidence for each alternative
*when one evidence outweighs the other and the evidence has reached the threshold level, a decision is made
*low threshold = fast but "noisy" (possibly mistakes?)
*high threshold = slower but more accurate decision


'''Kaller, C. P., Rahm, B., Bolkenius, K., and Unterrainer. J. M. (2009). Eye movements and visuospatial problem solving: Identifying separable phases of complex cognition. Psychophysiology. 46(4) 818-830.''' AB
* '''Question:''' What do eye movements reveal about the order and duration of the cognitive processes involved in visuospatial planning and problem solving? Can analysis of a single trial reveal a distinction between mental transformations and internal modelling of a problem?
* '''Method:''' 32 subjects had their eye movements tracked (head movements restrained) with a binocular electrooculogram while performing the Tower Of London test. Start states and goal states were position at the extreme left and right sides of an LCD monitor to prevent use of covert attention. Participants were instructed to solve the problem in as few moves as possible. The minimum number of required moves was manipulated.
* '''Results:''' Subjects had a preference for initially fixating to the left figure, regardless of whether it represented the start or goal state. Eye movements followed a very consistent pattern between subjects. The total number of participant's fixations was connected with the state-type of the initial fixation. Participant's final fixation was on the start state, the duration of which increased in accordance with the manipulated number of optimal moves.
* '''Citation: ''' Eye-tracking can reveal the utilization of distinct cognitive processes by a subject in a single-trial.

== Optimal strategies (eg minimize working memory and/or time goals) ==

'''Gray WD & Boehm-Davis DA. (2000). Milliseconds matter: An introduction to microstrategies and to their use in describing and predicting interactive behavior. JEP: Applied, 6(4), 322-335.''' KM
* '''Question:''' Microstrategies are combinations of operations deployed in different interactive contexts (mouse clicks, button presses). To be clearer: they exist on the scale of milliseconds; there are many microstrategies available for every context; they are selected rapidly with no external signs of decision-making; and when the task context is clear and consistent, the chosen microstrategy should be "the optimal strategy for that task context." Optimal in terms of time, they argue, and their question is: "Do milliseconds matter? Specifically, do users prefer strategies that require less execution time?"
* '''Method:''' The button study: On a screen, there was a hidden 3x3 grid of buttons. One button is "home" and the rest are potential targets. Subjects were to click on buttons in a home-target-home-target-home-target-home pattern. Only one button is on the screen at any given time. The idea is that subjects always know where home is but target is only known when it appears.
* '''Results:''' Going from home-target is 154ms longer than going from target-home; authors interpret this (which is what they describe as the time it takes to perceive and verify the target location) as an indication that people are sensitive to time costs as small as 150ms. Basically: because subjects COULD adopt the "perceive and verify target THEN move and click" strategy every time they have to click on "home" but don't, they have optimized the microstrategy used in that context.
* '''Citation:''' Behaviour is sensitive to time costs (at least 150ms). 
* Note that there is more in this paper (embodied cognition, GOMS, EPIC, EPIC-Soar, ACT-R -R/PM), but I'm leaving it. This is the most relevant stuff for us. 

'''Stevenson, LM & Carlson, RA. (2003). Information acquisition strategies and the cognitive structure of arithmetic. Memory & Cognition, 31(8), 1249-1259.''' KM
* '''Question:''' The experimenters call this the "procedural frame hypothesis" -- when required to do a procedural task, people are better at it if they receive each instruction in the order that it's used. For math, the optimal viewing order is operator first (establishes goal) and then operands (assimilate these into goal). How do people behave if they are given the choice between seeing operator or operands first? If there are different delays between request and presentation of the operator and operand, do people engage in strategies that allow them to see the items in the optimal viewing order?
* '''Method:''' Four conditions with different delays between request and presentation for operator/operands (short/short short/long long/short long/long). Accuracy FB for each trial; RT for correct trials. Experiment 1: RT displayed is time of first request to time of response. Experiment 2: RT displayed is time of last info presented to time of response. Experiment 3: Multi-step problems.
* '''Key Results:''' Most participants time their requests so that they see the operand before the operators. Apparently they are organizing their requests to match the order in which the information is used. Doing this allows them to alleviate working memory demands as well as increase response time.
* '''Citation:''' Participants are able to adapt their information acquisition strategies in order to minimize working memory costs and reaction time.


'''Gratton, G., Coles, M. G. H. & Donchin, E. 1992 OPTIMIZING THE USE OF INFORMATION - STRATEGIC CONTROL OF ACTIVATION OF RESPONSES. J. Exp. Psychol. Gen. 4,480–506.'''
*'''Question:''' Human information processing models posit multiple levels of processing (or stimulus representation) - can these levels be employed strategically to yield increased optimisation in specific tasks?
*'''Method:''' 4 different experiments explored different contexts in which it was hypothesised that strategic use of one level over another would yield improved task performance. The stimuli were 5 letters arrays with either compatible or incompatible noise (HHSHH, HHHHH, SSHSS, SSSSS). Experiment 1 measured the effect of noice sequence, Experiment 2 measured the effect of global noise probability (very similar to 5to1), Experiment 3a and 3b measured the effect of conditional noise probability (subjects were informed of the probability that noise would compatible or incompatible).
*'''Results:''' All 4 experiments showed a significant improvement in responses for compatible noise processing, with either no appreciable effect on processing of incompatible noise, or at a cost of higher error rates in incompatible trials. This suggests that people are strategically favouring one level of processing over another, in order to reduce reaction times (which they were told was the most impoortant thing).
*'''Citation:''' Study shows that people can optimise information processing strategically if an expectancy for a certain type of stimulus can be established.

'''Morgan, P.L., Patrick, J., Waldron, S.M., King, S.L., Patrick, T. (2009). Improving memory after interruption: Exploiting soft constraints and manipulating information access cost. JEP: Applied, 15(4), 291-306.''' KM
* '''Question:''' If manipulating access cost can change the strategy one takes for doing a task, can manipulating access cost help/hinder resumption after interruption? I read this paper not for the interruption things, but for IAC stuff. IAC = time, mental effort, and physical effort. Previous studies, using a soft constraints framework/argument, show that increasing IAC leads to the adoption of a more intensive memory strategy. These authors are testing different levels of IAC and what happens when people are interrupted (I'm reporting mostly on IAC findings, not interruption) in a copying task (block worlds).
* '''Method:''' They did 3 experiments with a mouse-driven block-worlds task. In each they had three levels of IAC: low (everything visible), medium (no delay, but goal-state of BW is masked, revealed by mouseover), and high (1-second mouseover delay for exp1, 2.5-second for exps2&3). They gave subjects unexpected tests that would prompt their recall of the BW they just copied.
* '''Results:''' Performance on recall tests showed Low < Medium < High performance, indicating a memory-driven strategy rather than a display-driven strategy for completing the task in High/Medium IAC conditions. Participants in High copied more blocks per reveal than Medium. High cost subjects took longer to complete (even when not considering delay time and extra mouse movement time). Errors made: High > Low, Medium didn't differ from either. When interrupted, Medium always uncovered goal state before resuming, High did this less.
* '''Citation:''' Increasing access cost manipulates the strategy participants take when approaching a copying task. Local, not global, optimization: higher costs mean participants will rely on encoding information, while lower costs mean participants will rely on the display.

'''Morgan, P.L., Patrick, J., & Patrick, T. (2010). Increasing information access cost to protect against interruption effects during problem solving. 2010 CogSci Proceedings.''' KM
* '''Question:''' How does the above play out in a problem solving task? They used the tower of hanoi task and gave people goal states. Kind of like copying in BW but takes planning. 
* '''Method:''' ToH task with goal state visible, masked, or masked+delay(2.5s). Interrupted with secondary task.
* '''Results:''' After interruption High could resume without checking goal-state, but Medium tended to check. High made more moves per reveal than Medium. High completed ToH task in fewer moves than Low. High took more time to begin the task than Low or Medium (a typical ToH measure of planning). 
* '''Citation:''' Extends the above to problem solving/planning.


'''Nelson JD, McKenzie CRM, Cottrell GW, Sejnowski TJ (in press). Experience matters: information acquisition optimizes probability gain. Psychological Science.''' KM
* '''Question:''' Theories about information usefulness define usefulness as the extent to which...:
* Probability gain = error minimization = "it increases the probability of correctly guessing the category of a randomly selected item"
** Impact = "the sum absolute change from prior posterior beliefs over all hypotheses" - the same as PG if prior probabilities of categories are equal
* Information gain = "it reduces uncertainty about the probabilities of the individual categories"
** KL distance = "it changes beliefs about possible hypotheses" - not really separate idea as its measures are identical to IG
'''Experiment 1''': Four conditions with different category probabilities that led to specific model predictions, designed to see what model predictions participant data agrees with. Subjects did a learning phase first to get experience with the probabilities; then a testing phase where they were only allowed to view one of two features. This information acquisition phase showed majority of participants chose features consistent with probability gain prediction. Then they did a written summary-statistics survey (to contrast with the experience-probabilities) and found participants tended to select features for higher information gain. No relationship at all between subjects' experience-probability behaviour and summary statistics behaviour, suggesting summary statistics results are not indicative of beahviour.
* '''Experiment 2''': Larger set of subjects took the summary stats survey, similar results - preference for IG feature.
* '''Experiment 3''': Investigated PG preferences under various circumstances. Two features (F and G) have equal (.25) PG, one hasincreased IG + possibility of certainty, subjects pick F 1/2 the time. Only situation found where ss pick G over F is when G has possibility of certainty, increased IG AND increased impact.
* Important notes: This doesn't seem that difficult to wrap my head around if I work through it slowly, so if Calen hasn't implemented a PG/IG calculator yet I might be able to (with help). KM

== Gaze strategies ==
Did a quick search for strategy and eyetracking, here's a summary of a few:


'''Araujo C, Kowler E, & Pavel M. (2001). Eye movements during visual search: The costs of choosing the optimal path. Vision Research, 41, 3613-3625.''' KM
* '''Question:''' Authors are investigating the cost of saccade planning on saccade "decisions". When time is constrained, predicted subjects would plan saccades in a visual search task based on cue probability rather than location, because distance is a seemingly trivial distance when making saccades.
* '''Method:''' Two clusters of Ls at varying distances from fixation. Clusters containing target T were cued with luminance difference between clusters (p = .8). Clusters displayed for 500ms followed by 500ms mask.
* '''Results:''' Only 1/6 used probability cue consistently. 2/6 never used cue, only spatial location (saccade to closer cluster). Remaining 3 tended to search closer cluster (but some influence of cue). When ss did use probability, saccade latency is longer (indicates decoding of cue). 4/6 ss attempted to search both areas often, even though this strategy leads to very poor performance. '''Searching both areas appears to be pre-planned at the outset of the trial''' for a number of reasons, including the fact that second area was often searched even if target was detected in first area. '''Think about this for common/rare category switches - saccade planning to feature areas.'''
* '''Conclusion:''' The cue affected "attention weights", but not saccade planning. Useful for thinking about analysing rare/common condition.


'''Gandini D, Lemaire P, Dufau S. (2008). Older and younger adults' strategies in approximate quantification. Acta Psycholgica, 129, 175-189.''' KM
* I read this but decided not to summarize. They investigate eye-movement strategies in number estimates, but it is more useful to people studying approximate quantification than it is for people studying eye-movement strategies.


'''Vigneau F, Caissie AF, & Bors DA. (2006). Eye-movement analysis demonstrates strategic influences on intelligence. Intelligence, 34, 261-272.''' KM
* '''Question:''' Authors are investigating models of Raven performance (as an indicator of general intelligence) by comparing predictions of performance to eye-movement data. What might predict Raven performance? 1) Basic information processing view - information intake + processing has central speed limits, thus capacity will predict performance. 2) Response fluency/generation speed - depends on how many and how fast ss can generate and sample hypotheses (basically hypothesis testing). 3) Differences in WMC (and the capacity to induce abstract relations) such that an increase in rules and rule instances = more difficut = harder for low spans. BUT, difficulty is not necessarily a function of rules + instances, may have to do with strategy.
* Bethell-Fox et al did a non-Raven but similar task in 1984, posited 2 strategies: constructive matching (generating a response and comparing this to possible solutions) and response elimination (comparing features of problem set to features of possible solution set). Better performers tend to use CM. These authors are eyetracking Raven's Advanced Progressive Matrices in order to see if similar differences in performance can be predicted by EM strategies.
* '''Method:''' Did the short version (SAPM). Each screen has 3x3 matrix with bottom right item missing, and 8 possible choices below. 14 total items.
* '''Results:''' Aggregate-level: Longer trial time for difficult items (difficulty measured by % of ss correct), but proportion of matrix-duration:response-duration time was constant across levels. Total # of alterations increased with difficulty but rate (total alterations / trial time) did not. Spent more time viewing matrix before alternating to responses on more difficult items. 
Individual-level: Increased SAPM score was associated with: increased proportion of trial time spent on matrix, decreased proportion of trial time spent on possible responses, decreased number and rate of alterations, increased time viewing matrix before alternating to responses. Also, lower SAPM scores were associated with a tendency to view matrix squares sharing the row and column of the blank square, higher scores associated with a tendency to distribute attention across matrix evenly. Matrix distribution and proportion of trial time spent on matrix area are independent contributors to SAPM score.
* '''Conclusion:''' Although there is a relationship between # of rules + instances with difficulty at the aggregate level, individual-level results describe difficulty/performance at the individual level much better - better performers spend higher proportion of trial time on matrix and take longer to look at responses, indicating they are generating responses; better performers distribute attention evenly rather than to adjacent cells. 
* '''Citation:''' Harder to connect to category learning, but I like thinking about the alternation idea. I'm interested in looking at individual-level things like this. Look up Bethell-Fox, Lohman, Snow 1984 adaptive reasoning.


'''Vogt S & Magnussen S. (2007). Expertise in pictoral perception: eye-movement patterns and visual memory in artists and laymen. Perception, 36, 91-100.''' KM
* '''Question:''' Differences in artists vs nons - how they percieve images. Authors are doing a more rigorous investigation on eyemovements in artists vs laymen than has been published before.
* '''Method:''' Used 4 sets of images: "mundane" snapshots, "good" photos from magazines, "edited" images of features surrounded by uniform background, "abstract" images with no discernable features. No famous images. Had a passive viewing session and a memory test session.
* '''Results:''' Artists made fewer and longer fixations than nons during first passive viewing. During second memorization viewing, nons made fewer fixations than they did in first viewing, consistent with literature. Artists made more. Artists also spent more time on objects when scanning for memorization task. Memory: artists remembered fewer abstracts, but otherwise the same amount of images. Artists recalled more details.
* '''Citation:''' Probably none, but this was interesting anyway.

* Will be looking for more strategy keywords to see what I get. Interested in revisited the ToH one Adam summarized.

== Reinforcement learning ==

'''Krigolson, O.E., Pierce, L.J., Holroyd, C.B. & Tanaka, J.W. (2009). Learning to become an expert: Reinforcement learning and the acquisition of perceptual expertise. Journal of Cognitive Neuroscience, 21(9), 1833-1840.''' KM

* '''Question:''' Given the predictions of COVIS for expert categorization, and the predictions of Holroyd & Coles (2002)'s dopamine-mediated error related negativity model, how does the medial-frontal reinforcement learning system contribute to expert category learning? They're interested in changes in two components: the ERN and the N250. As perceptual expertise increases, the story goes, the amplitude of the feedback-ERN decreases and the response-ERN increases. The N250 is a subordinate-level expertise component that improves with recognition. 
* '''Method:''' Presented two categories of learnable blobs (expect increased in rERN and N250, decrease in fERN) as well as in-between morph blobs (expect unchanging components -- feedback adjusted so they would get 50% correct). Subjects did not know about the separate morph family of blobs.
* '''Results:''' 
** Based on mean accuracy, subjects were divided into high learners (>70%) and low learners. High learners have faster RTs on correct trials than incorrect, but no distinction for low learners.
** N250s and rERNs increased in amplitude (cubic and linear increases, respectively) from start to end for the high learners but not low learners. fERN - linear decrease in amplitude for high but not low learners. No changes in components for the morph stims regardless of expertise.
* '''Citation:''' The idea is that reinforcement signals develop and shape perceptual representations. At first, external evaluation (feedbackERN). Then, internal evaluation (responseERN). These presumably work together to hone perceptual expertise, reflected in the increasing N250 response.

== Other not relevant / not available ==

'''Watkinson, S. C., Boddy, L., Burton, K., Darrah, P. R., Eastwood, D., Fricker, M. D. & Tlalka, M. 2005 New approaches to investigating the function of mycelial networks. Mycologist 19, 11–17.''' AF
* Not certain that this paper has any applications, [Angelina is] confused as to it's relevance. The abstract of the abstract: Fungi are really important to nitrogen distribution in an ecosystem. The scientists have 'developed an imaging method for recording the magnitude and direction of amino acid flow through the whole mycelial network as it captures, assimilates and channels its carbon and nitrogen resources.' The highly adapted and selected foraging networks of fungi may illuminate fundamental principles applicable to other supply networks.
* Note that as of 2007, journal title changed to Fungal Biology Reviews Mycologist.

'''Carstensen, L. L., Isaacowitz, D. & Charles, S. T. (1999). Taking time seriously: a theory of socioemotional selectivity. American Psychologist, 54, 165–181.''' AB
* We didn't feel this warranted in-depth review, here is abstract: ''"Socioemotional selectivity theory claims that the perception of time plays a fundamental role in the selection and pursuit of social goals. According to the theory, social motives fall into 1 of 2 general categories-those related to the acquisition of knowledge and those related to the regulation of emotion. When time is perceived as open-ended, knowledge-related goals are prioritized. In contrast when time is perceived as limited, emotional goals assume primacy. The inextricable association between time left in life and chronological age ensures age-related differences in social goals. Nonetheless, the authors show that the perception of time is malleable, and social goals change in both younger and older people when time constraints are imposed The authors argue that time perception is integral to human motivation and suggest potential implications for multiple subdisciplines and research interests in social, developmental, cultural, cognitive, and clinical psychology."''

'''Kacelnik A & Krebs J.R. (1985). Rate of reinforcement matters in optimal foraging theory. Behavioural and Brain Sciences 2(8), 340-340.'''
* I thought this would be interesting but was not able to find the article. LL

'''Gray WD, Sims CR, Fu W-T, & Schollelles MJ. (2006). The soft constraints hypothesis: A rational analysis approach to resource allocation for interactive behavior. Psychological Review, 113(3), 461-482.''' KM
* I decided this doesn't warrant much summary, but I was able to find some references to follow up on. The ''soft constraints hypothesis'' is contrasted with the ''minimum memory hypothesis''. The soft constraints hypothesis is essentially that human behaviour (at the 1/3 to 3 sec level) works to minimize time; but this is a "soft" constraint because it can be overridden. It "predicts optimal performance only in tasks where maximizing the expected gains and minimizing the expected costs of interactive routines (ie, over 1/3 to 3 sec) is congruent with an optimal strategy at the global task level." The minimum memory hypothesis is essentially that the cognitive system will work to reduce memory use even at the expense of taking more time.  (The "rational analysis" side of this is simply the process of considering the environment of the phenomena you're studying.)

'''Pratt, S. C. & Sumpter, D. J. T. 2006 A tunable algorithm for collective decision-making. Proc. Natl Acad. Sci. USA 103, 15'''
*Article discusses the use of tunable algorithms for modeling complex biological systems, specifically (emergent) group behaviours. I'm not sure how it would be relevant to us. From the abstract: "Here we show that emigrating colonies of the ant Temnothorax curvispinosus tune the parameters of a single decision algorithm to respond adaptively to two distinct problems: rapid abandonment of their old nest in a crisis and deliberative selection of the best available new home when their old nest is still intact."
--[[User:AaronAncell|AaronAncell]] 12:40, 20 January 2010 (PST)

= Papers to be Summarized =


* BALLARD DH, HAYHOE MM, PELZ JB (1995) MEMORY REPRESENTATIONS IN NATURAL TASKS. JOURNAL OF COGNITIVE NEUROSCIENCE 7(1) 66-80 '''Kim'''

* Gray & Fu 2004 Soft constraints in interactive behaviour: the case of ignoring perfect knowledge in-the-world for imperfect knowledge in-the-head. Cognitive Science, 28(3) 359-382.

* Waldron SM, Patrick J, Morgan PL, King S 2007 Influencing cognitive strategy by manipulating information access COMPUTER JOURNAL 50(6) 694-702 '''Mike'''

* CORTER JE & (?) EXPLAINING BASIC CATEGORIES - FEATURE PREDICTABILITY AND INFORMATION. PSYCHOLOGICAL BULLETIN 111 : 291 1992