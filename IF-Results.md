This is an extension of the [[IF Log]] and the [[IFAnalysis]] pages. When adding a result please follow this format:

1. Heading 
* A concise title to find your work in the table of contents

2. Hypothesis
* Theoretical significance, relationship to a paper you read, etc.

3. Result
* Graph, awesome stats, etc.

4. Next Steps (if needed)
* How this finding will apply to another statistical test, a following experiment, etc.


=Results=

==Exposure Points==

===Exposure Points vs. Reaction Times for Each Category===
[[CaitlynM | CaitlynM]] 10:11, 9 August 2010 (PDT)

Hypothesis: 
* There is a relationship between how early or late participants learn a category and their reaction time to phases of the trial with the valuable information.

Result:
* Subjects who learn more quickly have slower reaction times to feedback and stimulus screens. (Although not significant)
* e.g. An example of category Exposure Points versus

a) Stimulus Reaction Times
[[images/LPQStimRTs.png]]


b) Feedback Reaction Times
[[images/LPQFBRTs.png]]

Next Steps:
* Separate data into the different conditions.


===Exposure Points vs. Reaction Times Collapsed Across Category for Each Condition===
[[CaitlynM | CaitlynM]] 11:38, 9 August 2010 (PDT)

Hypothesis:
* The different feedback conditions will affect how well participants can learn a category as well as their response times to information presented in the trial. Does poor feedback reduce the strength of the correlation between exposure points and reaction times?
* LPs and EPs show similar trends, but exposure points reflect more minute changes. 

Result:
*In each condition, there is a general trend that a lower learning point is related to higher feedback and stimulus reaction times. This comes out as significant overall, but in many cases does not really approach significance in individual conditions.

Feedback Reaction Times:

[[images/EPandFeedbackRTs1.png | width=600px]][[images/EPandFeedbackRTs8.png | width=600px]][[images/EPandFeedbackRTs6.png | width=600px]]

[[images/EPandFeedbackRTsall.png | width=600px]]

Stimulus Reaction Times:

[[images/EPandStimRTs1.png | width=600px]][[images/EPandStimRTs8.png | width=600px]][[images/EPandStimRTs6.png | width=600px]]

[[images/EPandStimRTsall.png | width=600px]]


Next Steps:
*Let's think about this variability within conditions: Are these insignificant correlations a result of relatively small samples, or are there a number of different strategies going on here?

==Learning Points==

===Learning Points vs. Reaction Times Collapsed Across Category for Each Condition===

Hypothesis:
* The different feedback conditions will affect how well participants can learn a category as well as their response times to information presented in the trial. Does poor feedback reduce the strength of the correlation between learning points and reaction times? 


Result:
*In each condition, there is a general trend that a lower learning point is related to higher feedback and stimulus reaction times. This comes out as significant overall, but in many cases does not really approach significance in individual conditions.

Feedback Reaction Times:

[[images/LPandFeedbackRTs1.png | width=600px]][[images/LPandFeedbackRTs8.png | width=600px]][[images/LPandFeedbackRTs6.png | width=600px]]

[[images/LPandFeedbackRTsall.png | width=600px]]

Stimulus Reaction Times:

[[images/LPandStimRTs1.png | width=600px]][[images/LPandStimRTs8.png | width=600px]][[images/LPandStimRTs6.png | width=600px]]

[[images/LPandStimRTsall.png | width=600px]]



==Estimate of Feedback Accuracy==

===Estimate of Feedback Accuracy and CP=== 
--[[AaronAncell | AaronAncell]] 10:29, 5 August 2010 (PDT)

Hypothesis:
*Trials to CP will  correlate with estimates of feedback accuracy.

Result:
*note that subject 6014 (100% condition) who inputted '0%' as an estimate was excluded as an outlier

[[images/IFTrials_to_CP_vs._Estimate_of_FB_Accuracy_for_100%25_.png | width=800px]] 100%: r= -0.7345 p= 0.00034 (19 subjects)

[[images/IFTrials_to_CP_vs._Estimate_of_FB_Accuracy_for_87.5%25.png | width=800px]] 87.5%: r= -0.3589 p= 0.1571 (17 subjects)

[[images/IFTrials_to_CP_vs._Estimate_of_FB_Accuracy_for_62.5%25_.png | width=800px]] 62.5%: r=  0.2224 p= 0.5652 (9 subjects)


===Estimate of Feedback Accuracy  and Learners vs. NonLearners===
--[[AaronAncell | AaronAncell]] 10:29, 5 August 2010 (PDT)

Hypothesis: 
*Given that trials to CP correlates with estimate of feedback accuracy, one might expect that there would also be a significant difference in feedback estimates between learners and nonlearners.

Result:

100% Condition (19 learners, 2 non learners):
*Mean Learner Estimate= 87.9%
*Mean NonLearner Estimate= %57.5
*Ttest2:
**h=1
**p=0.0063
**tstat=3.0729

87.5% Condition (17 learners, 5 nonlearners)
*Mean Learner Estimate= 81.6%
*Mean NonLearner Estimate=60.0%
*Ttest2:
**h=1
**p=0.0074
**tstat=2.9782

62.5% Condition (9 learners, 14 nonlearners)
*Mean Learner Estimate= 65.6%
*Mean NonLearner Estimate= 50.7%
*Ttest2:
**h=1
**p=0.0182
**tstat=2.5605


===Estimate of Feedback Accuracy for NonLearners===
--[[AaronAncell | AaronAncell]] 10:43, 18 August 2010 (PDT)

Hypothesis: 
*Noticed that the mean estimates for nonlearners were quite similar, and wondered whether there was a significant difference between nonlearner estimates across conditions. 

Results:
*ttests
**100% nonlearners vs. 87.5% nonlearners
***h= 0
***p= 0.883
***tstat= -0.155
**100% nonlearners vs. 62.5% nonlearners
***h= 0
***p= 0.500
***tstat= 0.692
**87.5% nonlearners vs. 62.5% nonlearners
***h= 0
***p= 0.261
***tstat= 1.163
*corr between nonlearners estimates and condition
**r= 0.045
**p= 0.847


===Estimate of Feedback Accuracy and Overall Subject Accuracy===
--[[CaitlynM | CaitlynM]] 15:47, 3 August 2010 (PDT)

Hypothesis:
* It is expected that there is a correlation between each subjects' accuracy and their estimate of the quality of the colleague feedback. Do people who perform well (high accuracy) believe that their feedback is better?

Results: 
The graphs compare estimate of feedback accuracy (red line) to the accuracy of all participants in each condition over the course of the experiment. 

[[images/100LearnerNonLearnerPartEstACC.GIF]] r = 0.61, p = 0.003 But with 6014 (Estimate - 0%) excluded: r = 0.8822, p < 0.0001

[[images/875LearnerNonLearnerPartEstACC.GIF]] r = 0.61, p = 0.002

[[images/625LearnerNonLearnerPartEstACC.GIF]] r = 0.37, p = 0.081

Next Steps:
* Do these correlations relate more strongly to when participants reach criterion point?
* Is there a relationship between participants' estimates of feedback accuracy and the phenomenon of probability matching?


===Accuracy of Feedback Accuracy Estimate and Overall Subject Accuracy===
--[[AaronAncell | AaronAncell]] 11:06, 6 August 2010 (PDT)

Hypothesis:
* Given that overall accuracy correlates with estimate of feedback accuracy, one might expect to that those with greater overall accuracies are more accurate at predicting feedback accuracy.

Results:
* Estimate of feedback accuracy measured by the absolute difference between actual feedback accuracy and the subjects estimate.
[[images/IFOverall_Accuracy_vs_Accuracy_of_Estimate.png | width=800px]] r= -0.5439 p= 0.0000236


===Accuracy of Feedback Estimate and Number of LPs Hit===
--[[AaronAncell | AaronAncell]] 11:28, 12 August 2010 (PDT)

Hypothesis:
*The accuracy of subjects estimates will correlate with the number of LPs they hit.

Results:

[[images/IFLPs_Hit_vs_Accuracy_of_Feedback_Estimate.png | width=800px]] rho= -0.5180 p= 0.000090


===Accuracy of Feedback Estimate and Learners versus NonLearners===
--[[AaronAncell | AaronAncell]] 11:04, 16 August 2010 (PDT)

Hypothesis:
*Given that there was a significant difference in estimates of feedback accuracy within condition, it is expected that there will be a significant difference across all subjects between the accuracy of learner estimates versus those of nonlearners.

Results:
*Stats are of the absolute difference between the subjects estimate and the actual feedback accuracy.
**Learner mean= 10.73
**NonLearner mean= 21.31
**ttest2 results:
***p= 0.0015
***tstat= -3.310
*Worked out a bound between learners and nonlearners:
**Bound: 11 or 12
**Accounts for: 74.2% 

[[images/IFAccuracy_of_Feedback_Estimates_for_Learners_vs_NonLearnersBound.png | width=800px]]


===Estimates of Feedback Accuracy and Congruence of Responses with Feedback===
--[[AaronAncell | AaronAncell]] 13:58, 20 August 2010 (PDT)

Hypothesis:
*Estimates of feedback accuracy and accuracy of estimates will correlate with the extent to which the subject's responses were congruent with the feedback.

Results:
*Corr of congruency with feedback estimates
**All Subjects:
***r= 0.782
***p= 0.0000000000000093
**100% Condition:
***r= 0.8202
***p= 0.0000053
**87.5% Condition:
***r= .6270
***p= 0.0018
**62.5% Condition:
***r= 0.3465
***r= 0.1053

*Corr of congruency with feedback estimates for learners:
**All learners:
***r= 0.7353
***p= 0.0000000088
**100% Condition Learners:
***r= 0.7697
***p= 0.00017
**87.5% Condition Learners:
***r= 0.6163
***p= 0.0084
**62.5% Condition
***r= -0.0311
***p= 0.9366