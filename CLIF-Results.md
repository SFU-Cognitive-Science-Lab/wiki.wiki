This is an extension of the [[CLIF Log]] and the [[CLIF Analysis]] pages. When adding a result please follow this format:

1. Heading 
* A concise title to find your work in the table of contents

2. Hypothesis
* Theoretical significance, relationship to a paper you read, etc.

3. Result
* Graph, awesome stats, etc.

4. Next Steps (if needed)
* How this finding will apply to another statistical test, a following experiment, etc.


==Accuracy==

===By Blocks of 24 Trials===

'''Hypothesis'''

Poor feedback will negatively impact response accuracy.

[[images/AccAllBlock.png]]

'''Result'''

There is a main effect of block on response accuracy (''F''=66.33, ''p''<0.001). There is a significant interaction between condition and block (''F''=5.519, ''p''<0.001).

[[CaitlynM | CaitlynM]] 17:36, 5 January 2011 (PST)

As would be expected, there is no difference in accuracy between the four conditions in the first block (''F''(3,142)=0.528, ''p''=0.664).

===By Blocks of 120 Trials===

'''Hypothesis'''

Poor feedback will negatively impact response accuracy.

'''Result'''

[[images/Acc3Blocks.png]]

There is a main effect of block on accuracy (''F''(1.387,196.887)=93.71 (Huynh-Feldt correction), ''p''<0.001,  <math>\eta_p ^2=0.398</math>). There is a main effect of condition (''F''(3,142)=15.331, ''p''<0.001, <math>\eta_p ^2=0.245</math>). There is a significant interaction between block and condition (''F''(4.16,196.887)=6.246 (Huynh-Feldt correction), ''p''<0.001, <math>\eta_p ^2=0.117</math>).

Tukey's post-hoc shows the following over the whole experiment:
* Difference between 100% and 87.5% condition: 0.0625, ''p''=0.628
* Difference between 100% and 75% condition: 0.1914, ''p''=0.002
* Difference between 100% and 62.5% condition: 0.337, ''p''<0.001
* Difference between 87.5% and 75% condition: 0.1289, ''p''=0.072
* Difference between 87.5% and 62.5% condition: 0.2745, ''p''<0.001
* Difference between 75% and 62.5% condition: 0.1456, ''p''=0.041


The significant interaction is because of the difference between levels one and two. Contrast analysis shows that the interaction of block and condition is significant only between level one and two (''F''(2,142)=7.106, ''p''<0.001), and not between level two and three (''F''(2,142)=1.151, ''p''=0.331).

[[CaitlynM | CaitlynM]] 13:04, 14 January 2011 (PST)

For the last block only, using Holm's t-tests we see a significant difference between the 87.5 and 75% conditions (''t''(2.5852), ''p''=0.01173).

[[CaitlynM | CaitlynM]] 10:35, 19 January 2011 (PST)

==Optimization==

===By Blocks of 24 Trials===

'''Hypothesis'''

Poor feedback will negatively impact optimization scores.

'''Result'''

[[images/Opt15Blocks.png]]

There is a main effect of block on optimization (''F''(14,794.376)=17.495 (H-F correction), ''p''<0.001, <math>\eta_p ^2=0.110</math>). There is a main effect of condition on optimization(''F''(3,142)=4.373, ''p''=0.006, <math>\eta_p ^2=0.085</math>). There is a significant interaction between condition and block on optimization (''F''(42,794.376)=1.695 (H-F correction), p = 0.04, <math>\eta_p ^2=0.035</math>). Note: Some missing values were filled in by series mean.


As would be expected, there is no difference in optimization between the four conditions in the first block (''F''(3,142)=0.598, ''p''=0.617).

[[CaitlynM | CaitlynM]] 18:38, 12 January 2011 (PST)



===By Blocks of 120 Trials===

'''Hypothesis'''

Poor feedback will negatively impact optimization scores.

'''Result'''

[[images/Opt3Blocks.png]]

There is a main effect of block on optimization (''F''(2,246.704)=44.835 (H-F correction), ''p''<0.001, <math>\eta_p ^2=0.241</math>). There is a main effect of condition on optimization(''F''(3,141)=4.870, ''p''=0.003, <math>\eta_p ^2=0.094</math>). There is no significant interaction between condition and block on optimization (''F''(3,246.704)=1.475 (H-F correction), p = 0.196).

[[images/OptLastBlock100.png]]

[[images/OptLastBlock87.png]]

[[images/OptLastBlock75.png]]

[[images/OptLastBlock62.png]]

[[CaitlynM | CaitlynM]] 12:05, 18 January 2011 (PST)

==Participant Estimate of Feedback Accuracy==

===Raw Feedback Quality Estimate Correlations===

'''Hypothesis'''

Participants' estimates of the quality of their feedback will be influenced by their ability to perform well in the experiment. Estimate of feedback quality is expected to correlate with accuracy, feedback reaction time, and optimization.

'''Results'''

Below are the results of the correlations of estimate of feedback quality to accuracy, feedback reaction time and optimization. The value of 'r' on the graph is the correlation coefficient, and the 'p' is the significance of the correlation.

[[images/FBAccVsAcc.png]]

[[images/FBAccVsFBRT.png]]

[[images/FBAccVsOpt.png]]

[[CaitlynM | CaitlynM]] 16:20, 12 January 2011 (PST)

===Error of Feedback Quality Estimate===

'''Hypothesis'''

In poorer learning environments, people will have a harder time accurately estimating the quality of the feedback. Participants' error is also expected to correlate with accuracy, reaction time and optimization.

'''Results'''

[[images/FBEstErrorVsAcc.png]]

* or r=-0.3268 and p= 0.00006 for absolute differences between estimates and actual FB quality
--[[AaronAncell | AaronAncell]] 14:44, 14 January 2011 (PST)

[[images/FBEstErrorVsFBRT.png]]

[[images/FBEstErrorVsOpt.png]]

[[CaitlynM | CaitlynM]] 16:20, 12 January 2011 (PST)


[[images/FBEstErrorVsConditions.png]]

There is a main effect of condition on the estimate of feedback error (''F''(3,142)=3.707, ''p''=0.013). This difference shows significant only between the 62.5% and 100% conditions (Mean difference = -13.8211, Tukey's ''p'' = 0.027) and the 75% and 100% conditions (Mean difference = -12.9992, ''p''=0.039).

[[CaitlynM | CaitlynM]]

==Feedback Reaction Time==

===Average===

'''Hypothesis'''

Various feedback qualities will influence how much time people spend looking at feedback. 

'''Result'''

[[images/AvgFBRTbyCondition.png]]

There is a significant difference between feedback reaction times between the four conditions (''F''(3,142)=3.649, ''p''=0.014   <math>\eta_p ^2=0.071</math>).

[[CaitlynM | CaitlynM]] 19:23, 12 January 2011 (PST)

===Difference Between Stimulus and Feedback Reaction Times===

====Average====

'''Hypothesis'''

Feedback manipulations should result in different feedback reaction times relative to stimulus presentation.

'''Result'''

[[images/AvgRTDifferencebyCondition.png]]

There is not a significant difference between in stimulus-feedback reaction times in the four conditions (''F''(3,142)=0.666, ''p''=0.574).

====Over Blocks of 24====

'''Hypothesis'''

An interaction between block and the difference in the feedback reaction time would suggest that participants in poorer feedback conditions spend more/less time on feedback relative to 100% feedback - that feedback is dissociable from stimulus presentation in a probabilistic environment.

'''Result'''

[[images/AvgRTDifferencebyBlock.png]]

There is not a signficant difference between condition (see above) or a significant interaction between block and reaction time difference (''F''(40,320.84)=1.231 (H-F Correction), ''p''=0.286).

==Feedback Reaction Time After Bad Feedback==

[[images/FBRT.png]]

==Probability of Fixating Irrelevant Features==

===Overall===

'''Hypothesis'''

It is an indication of poor or incomplete attentional learning when participants make fixations to irrelevant features. If feedback quality effects attentional learning, it would be expected that fixations to irrelevant features should be more frequent in poor feedback conditions.

There is a main effect of condition on the probability of fixating irrelevant features.

[[images/IrrelFixCLIF.png]]

'''Result'''


We see a main effect of condition on the probability of fixating irrelevant features (''F''(3, 142)=7.134, ''p''<0.001). Post-hoc analysis shows that the differences are as follows:
* 100% and 87.5% condition: Mean difference = 0.1337, ''p''=0.071
* 100% and 75% condition: Mean difference = 0.1557, ''p''=0.029
* 100% and 62.5% condition: Mean difference = 0.2581, ''p''<0.001.
* 87.5% and 75% condition: Mean difference = 0.022, ''p''=0.978
* 87.5% and 62.5% condition: Mean difference = 0.1243, ''p''=0.119
* 75% and 62.% condition: Mean difference = 0.1024, ''p''=0.276

'''Next Steps'''

Break down the probability of fixating irrelevant feature into blocks. Look for a block/condition interaction to see if the rate of attentional learning is different between conditions.

[[CaitlynM | CaitlynM]] 15:04, 5 January 2011 (PST)

===By Blocks of 24 Trials===


'''Hypothesis'''

If the attentional learning curves of the participants in different conditions are different, it would be expected that there is an interaction between fixating an irrelevant feature and the feedback condition.

[[images/IrrelFixBlockCLIF.png]]

'''Result'''

There was a main effect of Block (''F''(6.085,864.021)=66.824, ''p''<0.001(H-F correction)). There is an interaction between Block and Condition (''F''=1.832, ''p''=0.018 (Huynh-Feldt correction); contrast shows that this difference is only between block 1 and block 2 (F(1,142)=37.819)).

'''Next Steps'''

Look at fixation durations for fixations to irrelevant features.

[[CaitlynM | CaitlynM]] 15:54, 5 January 2011 (PST)

===By Blocks of 72 Trials===

[[images/IrrelFixesIn5.png]]


===By Blocks of 120 Trials===


[[images/ProbfixIrrelIn3.png]]


There's a main effect of block on the probability of fixating irrelevant features (''F''(1.545,219.426)=107.71, ''p''<0.001(H-F Correction)). Within subjects contrasts show that the difference is between block one and block two (F(1,142)=137.543, ''p''<0.001) and between block two and block three (F(1,142)=15.167, ''p''<0.001). There is no interaction between block and condition (F(4.636, 219.426)=1.401, ''p''=0.229).

===Last Block of 120 Trials===

Paired t-tests show that there is a marginal difference between the 62.5% and 75% condition in the probability of fixating on an irrelevant feature: t=1.740, p=0.091. There is also a marginal difference between 87.5% and 100% condition: t=1.951, p = 0.059.

Using Holm's t-test (which weighs over sample size to correct for heterogeneity of variance), we see that the difference between the 62.5 and 75% conditions is significant (''t''(67)=2.167, ''p''=0.034) and that the difference between the 87.5% and 100% conditions is marginal (''t''(67)=1.654, ''p''=0.0514). 

[[CaitlynM | CaitlynM]] 12:46, 18 January 2011 (PST)

The difference between the 75% and 100% conditions is also marginal (''t''(71)=1.8077, ''p''=0.075.)

[[CaitlynM | CaitlynM]] 10:35, 19 January 2011 (PST)


Here are the hists for the probability of fixating irrelevant features during the last block of 120 trials.

[[images/PFixIrrel62.png]]

[[images/PFixIrrel75.png]]

[[images/PFixIrrel87.png]]

[[images/PFixIrrel100.png]]

[[CaitlynM | CaitlynM]] 12:16, 18 January 2011 (PST)

==Probability of Fixating Irrelevant Features After Bad Feedback==
Using Kim's @FixateIrrelevantOnNextTrial...

[[images/IrrelFeatureAfterBadFB.png]]
[[CaitlynM | CaitlynM]] 20:15, 22 February 2011 (PST)

==Fixation Duration==

=== Time ===

Averaged over the experiment, there is a main effect of feature on fixation duration (feature relevance: 1, 2 and 3) (''F''(2,1761)=8.923, ''p''<0.001). Unexpectedly, this difference significantly between feature one and two (''F''(-73.368, ''p''<0.001)). The difference between one and three is significant (Mean difference = -50.397, Tukey's ''p''<0.001) and the difference between two and three is marginal (Mean difference = -22.971, Tukey's ''p''=0.079).

[[CaitlynM | CaitlynM]] 19:25, 13 January 2011 (PST)

=== Proportion of Fixations to Feature ===

===== By Blocks of 24 Trials =====
'''Hypothesis'''


[[images/Feat3Duration.png]]

'''Result'''

There is no main effect of block on duration proportion (''F''(6.643,2829.895)=1.536, ''p''=0.154 - H-F correction). There is not a significant interaction between block (1-15) and condition (feedback: 100%, 87.5, 75%, and 62.5%)(''F''(19.929,2829.895)=0.755, ''p''=0.77 - Huynh-Feldt correction).

There is no main effect of condition on duration proportion (''F''(3,426)=0.646,''p''=0.586).

There is a significant interaction between block and feature (''F''(13.286,2829.895) = 11.675, ''p''<0.001, <math>\eta_p ^2=0.052</math>.

Missing values were replaced via series mean.

[[images/Feat2Duration.png]]

[[images/Feat1Duration.png]]

===== By Blocks of 120 Trials =====

[[images/PropIn120Feat1.png]]

[[images/PropIn120Feat2.png]]

[[images/PropIn120Feat3.png]]

There is no main effect of block (''F''(1.648,701.861)=1.317, ''p''=0.269). There is a significant interaction between block and feature (''F''(3.295,701.861)=18.74, ''p''<0.001, <math>\eta_p ^2=0.081</math>).  There is no significant interaction between block and condition (''F''(4.803,701.861)=1.382, ''p''=0.230). There is a significant three way interaction between block, feature, and condition (''F''(9.885,701.861)=2.200, ''p''=0.017, <math>\eta_p ^2=0.03</math>. There is no main effect of condition (''F''(3,426)=0.732, ''p''=0.534). There's a significant interaction between feature and condition (F(6,426)=3.21, ''p''=0.004).

[[CaitlynM | CaitlynM]] 14:36, 14 January 2011 (PST)