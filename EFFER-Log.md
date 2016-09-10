[[EFFER]] initialize!!!
= ToDos Worth ToDoing =
{{todo | Things on ASSET first | }}
1) Clearly-defined tasks:
* Within-trial fixation probabilities. Bill will send Kim the answers on Dec 13.
* Look into SVM and prediction-making. Michael
* LPs: Optimization, ProbFixIrrel, duration on irrelevant. Feeeeeedback... Kim
2) Tasks that need action plans:
* Probability of fixating irrelevant information.
* Duration of fixations pre/post or in blocks
* Individual plots of acc, proportion, etc
* Canonical patterns of fixation order
* Learning points
* First fixation
* Within-trial probability plots for individuals
* Predicting accuracy -- order, optimization, probability, and other -- eg REL minus IRR differences
* feature informativeness?
3) Tasks that are not even bullet points:

Some questions we have: Who? What? Where? When? Why? Can we predict LEARNING (do they learn? optimize? ignore irrelevant stuff? speed/rate CP LP Acc?) from eye movements? Including fb phase.. learning points. How far is LPa1 from LPa2? how quick to get from.. lp1 to cp for example? Or to make the a/b distinction? do within-errors help people get the a/b distinction? Is there an alpha bias? What about the optimal sequence 1->2or3. What's the fixation order? Post cp, are first fixations to F1? How long do they start to do this? When do their patterns stop changing even if they are not optimal? common patterns to a or b. Etc.
{{todo |  Turn stream of consciousness to-do list into a real to-do list | Kim, Michael Fry}}

= ToDos that are ToDone =
--[[KimMeier | KimMeier]] 08:55, 3 December 2010 (PST) todo item: "* % of congruent errors that come after SAME cat group, % of congruent errors that come after DIFFERENT cat group. Kim". The idea is that congruent errors happen when someone has to switch (like a mini-task-switch) between category groups. The way we investigate whether this is true is by looking at the proportion of a subject's congruent error responses that are preceded by the same category. In plainer english what I mean is people might be going "CatA, CatA, CatA, CatB OOps I said cat A!" Here are post-cp trials only:

[[images/ASSET-congruent-same-postCP.png | width=300px]][[images/1to1-congruent-same-postCP.png | width=300px]][[images/5to1-congruent-same-postCP.png | width=300px]]

It does appear to be skewed in this direction slightly, although most clearly for 5to1 subjects. This makes sense since I'm guessing these are all rare categories.


--[[KimMeier | KimMeier]] 09:53, 1 December 2010 (PST)I recently make a script to output individual fixation duration graphs (that is, pre-cp and post-cp durations to F1, other rel, and irrel -- looking at the pictures makes the pattern more obvious than looking at numbers). Although some people follow the pattern we would expect them to, not everyone does. They're kind of all over the place in that not many people actually look like the meaned data pattern (although there are some). We would expect a lot of variation of course, but this is leading me to think that we might not be able to make any predictions based on mean differences since the pattern isn't really showing up in individual subjects themselves. (Does that logic make sense?)

One thing I did notice consistently happening for most people is a drop in the mean duration of a fixation to the irrelevant feature. Regardless of whether the relevant features' durations are more or less than the irrelevant feature durations, and whether they increase or decrease post-cp, most people did decrease their duration on irrelevant features. So that might be contributing to the meaned pattern -- F1 and Other Rel are all over the place so their means come out as flat lines, but Irrel drops meaningfully for everyone, so we see that obvious decrease.

* ASSET: Fixation duration means

[[images/ASSET-FixationDuration-AllTrials-PrePost.png | width=400px]][[images/ASSET-FixationDuration-CorrectTrials-PrePost.png | width=400px]][[images/ASSET-FixationDuration-WithinTrials-PrePost.png | width=400px]][[images/ASSET-FixationDuration-CongruentTrials-PrePost.png | width=400px]]

* 1to1: Fixation duration means

[[images/1to1-FixationDuration-AllTrials-PrePost.png | width=400px]][[images/1to1-FixationDuration-CorrectTrials-PrePost.png | width=400px]][[images/1to1-FixationDuration-WithinTrials-PrePost.png | width=400px]][[images/1to1-FixationDuration-CongruentTrials-PrePost.png | width=400px]]

* 5to1: Fixation duration means

[[images/5to1-FixationDuration-AllTrials-PrePost.png | width=400px]][[images/5to1-FixationDuration-CorrectTrials-PrePost.png | width=400px]][[images/5to1-FixationDuration-WithinTrials-PrePost.png | width=400px]][[images/5to1-FixationDuration-CongruentTrials-PrePost.png | width=400px]]

------------


--[[KimMeier | KimMeier]] 13:13, 26 November 2010 (PST)

[[images/PrePostProbFixIrrel-ASSET.png | width=500px]][[images/PrePostProbFixIrrel-1to1-Condition.png | width=500px]][[images/PrePostProbFixIrrel-5to1-Condition.png | width=500px]]

[[images/Post4binsProbFixIrrel-ASSET.png | width=500px]][[images/Post4binsProbFixIrrel-1to1-Condition.png | width=500px]][[images/Post4binsProbFixIrrel-5to1-Condition.png | width=500px]]


[[images/ASSET-fixDur4blocks.png | width=500px]][[images/1to1-fixDur4blocks.png | width=500px]][[images/5to1-fixDur4blocks.png | width=500px]]


--[[Michael | Michael]] 11:08, 16 November 2010 (PST)todo | Verify Kim's Scripts | Michael Fry}}
* I'll put them in an EFFER folder. These will be what you should look at:
* efferErrorBar.m
* FixationDurationExtractor.m (in EFFER - not a gnarly extractor)
*EFF it.
* This one is in library/Data Cleanup Tools: flagBadGazeTrials.m

--[[Michael | Michael]] 11:14, 4 November 2010 (PDT)todo | Verify Kim's Scripts | Michael Fry}}
* generate3Ddata.m
* ProbabilityOfFixes.m
* DurationProportionOfFixes.m
* NumberOfFixes.m
* CompareOptimization.m
* CompareRT.m

 ASSET: fixate or not patterns 
 pattern  --------- correct ---------   --------- within ---------      ------- congruent ---------   --incongruent ---- 
          %pre  (#pre)  %post (#post)   %pre  (#pre)  %post (#post)     %pre  (#pre)  %post (#post)      %pre  (#pre)  %post (#post)   total#pre  total#post
 
 000      46.96  85     85.91   128     26.52  48     8.05  	12 	14.36 	26 	4.03 	6 	12.15 	22 	2.01 	3 	181 	149
 001      29.82	17	86.21	25	52.63	30	3.45	1	8.77	5	6.90	2	8.77	5	3.45	1	57	29
 010      64.38	47	98.45	127	15.068	11	1.55	2	6.85	5	0	0	13.70	10	0	0	73	129
 011      48.48	144	96.67	348	19.53	58	2.78	10	20.88	62	0	0	11.11	33	0.56	2	297	360
 100      54.65	47	95.80	228	37.21	32	4.20	10	5.81	5	0	0	2.33	2	0	0	86	238
 101      39.12	437	91.52	356	53.89	602	7.46	29	4.30	48	0.77	3	2.69	30	0.26	1	1117	389
 110      82.83	1177	99.29	3939	11.96	170	0.60	24	2.46	35	0.05	2	2.74	39	0.05	2	1421	 3967
 111      56.14	4869	98.74	8319	26.82	2326	1.01	85	9.59	832	0.24	20	7.45	646	0.01	1	8673	8425


--[[KimMeier | KimMeier]] 07:59, 2 November 2010 (PDT) I've uploaded to the TrialLvls of ASSET and 5to1 a column called ExcludeP2 (P2 as in phase 2). This column contains a 1 if the trial should be excluded for having more than 25% of its gaze points dropped during phase 2. For ASSET, this has flagged 8% of all trials and for 5to1, a whopping 29%. I'm going to proceed with the 3d scatterplot stuff, but I am also going to run the exclude flagging script on other experiments in the meantime so we can get a sense of what % we should typically expect. Edit: Now ASSET has one called ExcludeP4. tags 7.65% of trials.

--[[KimMeier | KimMeier]] 09:19, 1 November 2010 (PDT) We had a meeting on Friday that I did not log notes from. Generally, I find it interesting that when people make congruent errors they pay attention to F1. What's up with that? We are now going to look at this from the other way around. I will generate data to make a three-dimensional scatterplot. Each dimension on the scatterplot will be each feature: F1, Other Rel, and Irrel. Each scatterplot will be: number of fixations, proportion of time on feature, fixation probability. Fixation duration? We will 1) visualize it and 2) send to Mark, maybe he can feed them to a model. The other thing to look into is  previous trials' influence on error trials.

[[Marcus | Marcus]] 15:49, 26 October 2010 (PDT)
Like this summary guys.  One point - I'm not sure that mean fix duration as a proportion of trial time is a good measure - surely just duration by itself is better? Trial time is presumably unrelated to error type, but it is a source of variance, so why include it in our measure?
Ah -looks like you intend to do this.  Never mind.

--[[KimMeier | KimMeier]] 14:20, 26 October 2010 (PDT) Here are some predictions about post-criterion performance (not officially statistically tested):
* '''Prediction: After learning, people will pay less attention to the irrelevant feature on correct trials.''' ''confirmed!''
* '''Prediction: Within-error trials are shorter than correct trials.''' ''denied!''
* '''Prediction: People will pay the same amount of attention to F1 on WITHIN-error trials and correct trials.''' YES number of fixations and proportion of time on feature. Only slightly less likely to fixate F1 on within-errors.
* '''Prediction: People will pay less attention to the other relevant feature on WITHIN-error trials compared to correct trials.''' YES number of fixations in ASSET; proportion of time in ASSET and 5to1; probability of fixating the feature in ASSET and 5to1. NO number of fixations in 1to1 or 5to1; proportion of time in 1to1; probability of fixating the feature in 1to1.
* '''Prediction: People will pay the same amount of attention to the irrelevant feature on WITHIN-error trials compared to correct trials.''' YES number of fixations, proportion of time, and probability of fixating the feature.
* '''Prediction: Optimization will be high on WITHIN-error trials, low on CONGRUENT-errors.''' ''confirmed!''
* '''Prediction: People will pay less attention to F1 on CONGRUENT trials as compared to correct or within-error trials.''' YES probability of fixating feature. I THINK SO proportion of time. NO number of fixations (it's the same).
* '''Prediction: People will pay less attention to other relevant feature on CONGRUENT trials as compared to correct or within-error trials.''' YES number of fixations, proportion of time on feature, probability of fixating feature.
* '''Prediction: People will pay more attention to irrelevant feature on CONGRUENT trials as compared to correct or within-error trials.''' YES number of fixations, proportion of time on feature, probability of fixating feature.

--[[KimMeier | KimMeier]] 08:03, 26 October 2010 (PDT) You can see lots of pretty barweb graphs at [[ASSET Errors]]. Effer summary document [[images/EFFERfindings.pdf]] Summary of the EFFER summary document: I thought maybe within-errors occurred because people only look at F1, and click too quickly to consider the other relevant feature. This isn't the case (similar RTs), and I actually find that a bit surprising. Still, there is evidence that people pay less attention to the other relevant feature when they make within-errors, and no more attention to the irrelevant feature. Conversely, when people make congruent errors, there is increased attention to the irrelevant feature and decreased attention to other relevant feature. There are differences between conditions that may turn out to be interesting. At any rate, Michael and Kim to discuss someday (Thursday?) (and Friday? with Marcus).

= ASSET and 5:1 links = 

[[ASSET]]

[[ASSET_Log]]

[[Optimization]]

[[5to1-LogPart2]]

= Something else so we have a list to click on =