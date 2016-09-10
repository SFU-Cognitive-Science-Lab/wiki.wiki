* 128 subjects in total completed the experiment (6 failed to complete, 134 participated)
* 12 of these subjects were excluded for excessive eye-tracker failure (6 in each condition)
* left with 116 subjects: 56 equal, 60 unequal
* note that 4 are random responders (low RT (<770 for whole experiment) and chance accuracy over last block: 1023, 1024, 1035, 1120 - one from each condition) - I wouldn't call them true non-learners
* left with 112 subjects: 54 equal, 58 unequal
* '''NOTE''' - the data has since been re-uploaded with the new fixations script. Also I have new data for subject 1133.
* NOTE: disregarding below and regarding criterion as of july 2011 (80 or above on last quarter, or 80 common 70 rare), 44 and 45 learners 
* NOTE: Caitlyn discovered that I set up the columns such that CP=1 is learner, CP=0 is true non-learner, CPP=NULL is a random responder. Officially noted for posterity. KM


=== Criterion Point (24 in a row) ===

* Equal condition: 43/56 people have a CP (M = 133.76), 13/56 do not
** pre-CP opt: 0.20, post-CP opt: 0.62
* Unequal condition: 52/56 people have a CP (M = 117), 4/56 do not
** pre-CP opt: 0.44, post-CP opt: 0.77

=== Category Learning Points (12) ===

'''Using a category group LP of 12 (12 correct As or 12 correct Bs in a row):'''
* There are 12 subjects who have LPa=0 AND LPb=0 (4 of these are the RRs):
** 8 in equal condition (1023, 1035, 1073, 1077, 1079, 1093, 1113, 1127).
** 4 in unequal condition (1002, 1024, 1028, 1120).
** These non-learners are excluded from below analyses. Use @SelectSubjects, {'learner'} to exclude them.
* Equal condition: reached CLP(12) at a mean of '''104.83''' (LPa: 95.23, LPb: 113.63, nd)
** 4 people who did have an LPb had no LPa, but not the other way around. (everyone who had LPa also had LPb)
* Unequal condition: reached CLP(12) at a mean of '''93.58''' (CLPcommon: 44.30, CLPrare: 156.30, t(43)=8.79, p<001)
** 12 people had common CLP(12) but no rare.

* Instead of using CP(24) to determine learners and non-learners, I use this one. Subjects need at least one CLP to be counted as learner.

=== LP (6) ===

'''Individual learning points defined by 6'''
* Equal condition means by order: LP1 (48.50) LP2 (72.17) LP3 (127.13) LP4 (127.22)
** Means: LPA1 (95.74) LPA2 (75.67) LPB1 (104.98) LPB2 (95.81)
** Everyone has all LPs, except three people who never get LP4.
* Unequal condition means by order: LP1 (26.77) LP2 (41.30) LP3 (114.65) LP4 (148.25)
** 5:1: LPA1 (26.68) LPA2 (22.56) LPB1 (136.29) LPB2 (128.52)
** 1:5: LPA1 (124.75) LPA2 (134.75) LPB1 (42.58) LPB2 (40.94)
** Everyone has common LPs (LP1 and LP2), 10 people don't have LP3, 12 people don't have LP4.

'''Pre- and Post-LP Optimization'''

=== Pretty pictures ===
* Eliminating the non-learners based on no category group LP(12) (the twelve subjects noted above). There are:
* 48 learners in the equal condition
* 56 learners in the unequal condition

[[images/5to1-BlockAcc.png | width=750px]]

[[images/5to1-BlockProbFixateIrrelevant-24trialsperbin.png | width=750px]]

[[images/5to1-BlockOpt.png | width=750px]]

[[images/5to1-BlockAbsoluteFix.png | width=750px]]

=== Fixation Durations ===
[[images/5to1-FixationDuration-4blocks.png | width=750px]]
* The above is 4 blocks. No difference between conditions.
  eq REL means = 310.6598  285.5244  279.0108  273.6225
  eq IRR means = 296.4171  249.2130  222.3961  211.0996
             p =   0.0620    0.0009    0.0000    0.0000

 uneq REL means = 290.1750  275.8182  271.7258  267.6286
 uneq IRR means = 294.3393  247.7078  231.3796  230.2850
              p =   0.5720    0.0043    0.0003    0.0002

[[images/5to1-FixationDuration-8blocks.png | width=750px]]
* The above is 8 blocks for fun.

Because no differences for equal and unequal subjects, I collapse them next. Below are data for learners and non-learners. Keep in mind only 12 non-learners and 4 of them are known to be random responders.
* All trials, TrialPhase = 2:
[[images/5to1-FixationDuration-Phase2-AllTrials-4blocks.png | width=750px]]
* Correct trials only, TrialPhase = 2:
[[images/5to1-FixationDuration-Phase2-CorrectTrials-4blocks.png | width=750px]]
* Incorrect trials only, TrialPhase = 2:
[[images/5to1-FixationDuration-Phase2-IncorrectTrials-4blocks.png | width=750px]]
* All trials, TrialPhase = 4:
[[images/5to1-FixationDuration-Phase4-AllTrials-4blocks.png | width=750px]]
* Correct trials only, TrialPhase = 4:
[[images/5to1-FixationDuration-Phase4-CorrectTrials-4blocks.png | width=750px]]
* Incorrect trials only, TrialPhase = 4:
[[images/5to1-FixationDuration-Phase4-IncorrectTrials-4blocks.png | width=750px]]

=== Reaction Time ===

* This is the '''mean reaction time by block, both conditions''':
[[images/5to1-BlockRT.png | width=750px]]

=== Accuracy, Optimization, RT according to Exposure ===

* This is '''accuracy according to number of exposures for each condition''':
[[images/5to1-ExposureAcc-EqualCondition.png | width=750px]]
[[images/5to1-ExposureAcc-UnequalCondition.png | width=750px]]
* This is A1/A2 collapsed, B1/B2 collapsed, C1/C2 collapsed, R1/R2 collapsed:
[[images/5to1-ExposureAcc-Collapsed-Both.png | width=750px]]
*It seems people learn the common categories faster by exposure.
*  '''optimization according to number of exposures for all conditions''':

*  '''RT according to number of exposures for all conditions''':