=Error Driven Attention=
[[ErrorDrivenAttention]]

==Todo==


{{todo | Waiting on comments from the rest of the lab - then submission | Jordan}}





==Logs==

todo |  Finish the description of the human data DUE: TUESDAY | MarkBlair}}


--[[Jordanb | Jordanb]] 16:41, 9 September 2010 (PDT)
Much has been happening in the past few days.

# Started sorting the CSLab space with all our files.
# Added the momentum rate and shiftIteration to the output data structure for better tracking - this proved to be unwieldily when try to sort the CSLab space.
# Had to throw out the Oris2 fits because I did this when Calen was away and hadn't realized that the SVN repos were out of sync on the cluster.
# Isolated the effects of annealing. Will upload my investigations momentarily.
# Added Asset and Oris2RB50 data to the humandata output
# Working on the fits with Calen - have run into some problems because of some changes I tried to make to handle Oris2. Should have this sorted soon.
# Starting work again on the simulation methods section of the paper. Sorting the mess I created with the fits is important for this though - kind of holding us up.



--[[Jordanb | Jordanb]] 11:35, 27 August 2010 (PDT)
Moving the summary pages into the log and using the top portion as the proper todo again:

{{todo |  [[Summary Page August 19, 2010]] | Calen Walshe, Jordan, MarkBlair}}

{{todo |  [[Summary Page August 3, 2010]] | Calen Walshe, Jordan, MarkBlair}}

{{todo | [[Summary Page August 6,2010]] | Calen Walshe, Jordan, MarkBlair}}





--[[Jordanb | Jordanb]] 10:34, 27 August 2010 (PDT)

[[images/Oris2rbrandsnomom.jpg  |  400px]] - Oris2 RB Random Seeds Rashnl parameters

[[images/Oris2rbfits.jpg  |  400px]] - Oris2 RB Fits to learners Rashnl parameters


--[[Jordanb | Jordanb]] 10:30, 27 August 2010 (PDT)

Had to make some changes to both the random seed files and the fit files to allow for a two category structure. Everything we had done was specifically designed for 4 categories in terms of column selection and assignment and whatnot. The changes I made are as follows:

rashnlErrorLearn.m - added an extra numeric flag for Oris2RB trials. Just dial '7' when calling rashnlErrorLearn
frandsearch.m - had to add a conditional for the sampling of correct category data. Two category sampling is different than 4 category sampling.
rasnhlmodel.m - made the nan checker at the end general instead of specific to particular columns.

getFitVal, RashnlErrorLearnFit, paforfitAllSubjects needed equivalent changes.





--[[Jordanb | Jordanb]] 14:30, 25 August 2010 (PDT)

For the past day I've been trying to sort out a strange inconsistency. It stemmed from the subjects diffs on Oris2 RB:

[[images/Oris2rb.jpg  |  400px]]

Evidently, Oris2RB subjects are significantly more error driven, why would this happen?

First thought: People on Oris2RB hit CP very very early in the experiment. Is it the case that early learners are more error-driven?

[[images/Asscper.jpg  |  400px]]

This graph replicates over all the experiments including Oris2RB. It is NOT the case that earlier learners are more error-driven.

OK so maybe Diffs on early errors are more significant than Diffs on late errors? This is kind of a weird question to ask because if it were true, then this should simply appear in all of our experiment data. However, Oris2RB seemed a little weird when I was looking at the diff data. Diffs seemed to trail off into nothing towards the end of the experiment. So I checked with Kim to make sure I wasn't making a mistake somewhere and she brought up the subject plots and sure enough, this experiment yielded some unique behaviour:


    First Half       Second Half

    0.7035    0.6379
    0.8497    0.8559
    0.7822    0.8142
    0.5059    0.6879
    0.6220    0.8799
    0.4304    0.4796
    0.8713       NaN
    0.7408         0
    0.2510    0.3671
    0.8409       NaN
    0.7255         0
    0.6688         0
         0         0
    0.6473         0
    0.4907         0
    0.4718         0
    0.6583    0.8441
    0.6072         0
    0.4566       NaN
    0.4762       NaN
    0.5371         0
    0.6616       NaN
    0.6253         0
    0.5772    0.8138
    0.8177    0.8617
         0         0
    0.6879    0.8108
    0.5259    0.6217
    0.3617    0.8091
    0.2790    0.7364

    Means
    0.5624    0.4088

    h =  0      p = 0.0990


So this approaches significance, is this result consistent? Looking at Asset:

   First Half  Second Half

    0.5396    0.5032
    0.4975       NaN
    0.3971    0.5889
    0.4909       NaN
    0.3975       NaN
    0.4610       NaN
    0.4525       NaN
    0.3522       NaN
    0.5887    0.5093
    0.5012    0.5914
    0.4022    0.6156
    0.5210    0.3955
    0.4754    0.5429
    0.5366       NaN
    0.5321    0.5621
    0.5022       NaN
    0.4604       NaN
    0.4896    0.4398
    0.4871    0.5139
    0.4837    0.6913
    0.4411    0.6199
    0.5365       NaN
    0.4920    0.4253
    0.4257       NaN
    0.4116       NaN
    0.5312    0.4989
    0.5591    0.6435
    0.4789       NaN
    0.5012       NaN
    0.5123    0.5453
    0.3912    0.3391
    0.5307    0.6860
    0.4678    0.4574
    0.5450    0.3741
    0.4872       NaN
    0.4890    0.5417
    0.4686    0.6321
    0.5040    0.4699
    0.4457    0.3952
    0.4652    0.4478
    0.5615    0.6695
    0.4899       NaN
    0.4802       NaN
    0.5519    0.4672
    0.4967    0.5259
    0.4177       NaN
    0.4833       NaN
    0.5244       NaN
    0.4664    0.4361
    0.4773    0.4589
    0.4951       NaN
    0.5156    0.5721
    0.5128       NaN
    0.5412    0.4904
    0.4313    0.5303
    0.4783    0.7067
    0.5097    0.4675
    0.4725    0.4894
    0.4665       NaN
    0.5014    0.3837
    0.4842    0.6276
    0.4589       NaN
    0.4563       NaN
    0.4353       NaN
    0.5005    0.5087
    0.4399       NaN
    0.5328       NaN
    0.5117    0.2121
    0.5318       NaN
    0.3751       NaN
    0.4612    0.4308
    0.4885    0.4955
    0.5158    0.5679
    0.5105       NaN
    0.4325       NaN
    0.4936       NaN
    0.4552       NaN
    0.5258    0.6778
    0.4692       NaN
    0.5038    0.5565
    0.4719    0.6189
    0.5272    0.4687
    0.5171    0.5029
    0.4112       NaN
    0.4683    0.4457
    0.4525    0.2657
    0.4640       NaN
    0.5481    0.3312
    0.4341    0.4929
    0.4746    0.0635
    0.4951    0.3153
    0.5016    0.4804
    0.5338    0.7285
    0.5372    0.5604
    0.5425    0.6225
    0.4712    0.2653
    0.4880    0.6803
    0.4961    0.4993
    0.4977    0.5773
    0.4676       NaN
    0.5079       NaN
    0.5230    0.4625
    0.4310       NaN
    0.5609    0.4774
    0.5294    0.4587
    0.5823    0.6404
    0.4884    0.5069
    0.5160    0.4483
    0.5315       NaN
    0.4901    0.6250
    0.4712    0.6259
    0.5863       NaN
    0.5062    0.5922
    0.4940    0.5163
    0.5066    0.4061
    0.4799    0.6845
    0.5501    0.4382
    0.4191    0.6070
    0.5603       NaN
    0.4612    0.4161
    0.4915    0.3724
    0.3654       NaN
    0.3958    0.5989
    0.5881    0.5826
    0.4350       NaN
    0.5015       NaN
    0.4864       NaN
    0.4912    0.4760
    0.5771    0.3742
    0.4932    0.5008
    0.4528    0.3148
    0.4911    0.6343
    0.5149    0.6462
    0.5227       NaN
    0.5574       NaN
    0.4602       NaN
    0.5377       NaN
    0.4968    0.5435
    0.4531    0.5276
    0.4723    0.5286
    0.4536    0.6780
    0.4427    0.4567
    0.4811    0.6369
    0.4257    0.4214
    0.5803       NaN
    0.5253    0.4541
    0.4603       NaN
    0.4989    0.6262
    0.4980    0.5132
    0.5522    0.1746
    0.4947    0.4391
    0.4091    0.1074
    0.5053    0.4368
    0.4614    0.5648
    0.5848       NaN
    0.3718    0.2696
  
    Means
    0.4887    0.5001

    h =  0      p = 0.6038

No, it is not consistent. So what does this mean? Optimization in Oris2RB was unique. People simply looked at the relevant dimension once the categories had been learned and didn't look anywhere else. Occasionally they would look elsewhere but given that there were so many more correct trials than error trials in the second half of the experiment, if there was a diff it would usually be on a correct trial simply as a matter of probability. This would result in a 0 for the error driven proportion (0/(x>0) = 0) or even a nan where there was literally no diffs in the second half of the experiment (0/0).

So this raises an interesting question, will people continue to optimize higher dimensional categories until they reach an absolute kind of focus like Oris2RB or is there something unique about higher dimensional relevant structures that will keep people shifting around? I don't think we need to answer this question for this paper but it's interesting nonetheless. 



Created a few fitting analysis functions and put them in a file called fitTools.m in JordanDev. Here's one of the output plots:

[[images/Sshrc-fitting-include-worst.jpg  |  400px]]


Draft [http://dl.dropbox.com/u/7809960/DraftAug18.doc update] [[CalenWalshe | CalenWalshe]] 00:32, 18 August 2010 (PDT)

New [http://dl.dropbox.com/u/7809960/DraftAug17.doc draft] [[CalenWalshe | CalenWalshe]] 23:19, 17 August 2010 (PDT)

Click [http://dl.dropbox.com/u/7809960/errorPaperCrossCompat.doc here] for start of a draft manuscript [[CalenWalshe | CalenWalshe]] 23:13, 17 August 2010 (PDT)



--[[Jordanb | Jordanb]] 20:25, 15 August 2010 (PDT)

* finished running the SSHRC random seeds with fast attention shifting on.
* Started doing the same for Asset
* Started doing fits with fast attentional shifting on, on Calen's computer.



--[[Jordanb | Jordanb]] 12:42, 12 August 2010 (PDT)
*Caitlyn and Bill had a look at the pupil data on incorrect/correct trials and believe they found nothing. No differences between the two. She will log about the methods shortly.
*Fast attention shifting on produced basically the exact same random seed plot as with it off. Matlab got closed though so I wasn't able to save that matrix or the plot. Will rerun this tonight but nonetheless we know it's the same. We should probably do it for fitting and momentum as well.
*my errDesnity script turned up the result that LESS errors on the first 10 trials of Assett produced an earlier CP. Predictable in one sense but it also kind of flies in the face of error-driven accounts to some extent.
*working on the paper now. 

[[images/ErrDensityPlot.jpg  |  400px]]

r = 0.1701      p = 0.0337

--[[Jordanb | Jordanb]] 16:31, 11 August 2010 (PDT)

*Having Caitlyn look into pupil-diameter on correct/incorrect trials. This could give us another point of discussion with respect to over measures of changes in control state driven by error.

*Running the model with fast attention shifting ON. We had removed this for all out runs and fits on the basis that it made ET3 flip out - I think this might have been something we should have double checked.

*Built a file to calculate the error density of better and worse learners. Not done analysis yet.


--[[Jordanb | Jordanb]] 13:57, 11 August 2010 (PDT)

'''Matsuka, Toshihiko and  James E. Corter,  Arthur B. Markman. "Some Attention Learning “Biases” in Adaptive Network Models of Categorization". CogSci Proceedings 2010.'''

The authors do two simulations of Alcove, Rashnl and Sustain in an attempt to determine how these models treat treat relevant (diagnostic) and irrelevant (exemplar) dimensions.

Alcove and Rashnl were good at de-emphasizing attention to dimensions that merely covaried with the diagnostic dimension (the constant) but as one might predict, gave undue attention to simple exemplar dimensions. Sustain was worse at de-emphasizing the constant but better at de-emphasizing the exemplars.

These results in themselves are not particularly relevant for us but the methods do seem to be. For simulation 1 the authors ran 10,000 simulations with parameter values that were randomly chosen "within  reasonable limits for each parameter". The learning cut off they used was 80% success by the final block. 

They finish by giving a decent argument in favour of doing these kinds of simulations. Something we may want to keep in mind when we argue for the utility of our kinds of analysis. They also speak a bit about their intuitions about optimization without using that word and without citing us. 



--[[Jordanb | Jordanb]] 16:17, 6 August 2010 (PDT)

Removed the gaze droppers from the SSRC subject fit plot to see what effect this would have on the error-driven nature of the attention. To do this I added a column to the SSHRC_IFExpLevel that identified the gaze droppers. I then made a script called dropStripper.m that generates a new data structure without those subjects. Not sure that this was necessary as we're not fitting attention... tough to say.

[[images/Sshrc-fits-droppers-removed.jpg  |  400 px]]

It basically looks identical to the 


--[[Jordanb | Jordanb]] 11:51, 6 August 2010 (PDT)

So it looks like momentum makes more of a difference than we thought. I tried upping the momentum to 2 but this made most model runs fail. The highest I was able to make it was 1.05, here are the plots:


[[images/SSHRC-mom105-100rands.jpg  |  400 px]] - SSHRC_IF Random Seeds, Momentum 1.05

[[images/Subject8sshrc105.jpg  |  400 px]] - A typical subject from the 1.05 momentum SSHRC set.


I double checked that there was no dramatic change to the analysis scripts that generated these numbers by again running the calcs with a momentum of 0.9 - this indeed returned the model to a primarily error-driven state.

Additionally, I finished running the Oris3 random seeds with binaryized feature values (theoretically the same as SSHRC-IF). This took much longer than I hope it would be I accidentally included the II subjects in this. The II subjects caused a concerning shift towards a balance of error-driven and correct-driven attentional change. I reran the model with just RB subjects and this is what we got:


[[images/Oris3binaryJustRB100rands.jpg  |  width=400px]] - Oris3 RB, no momentum, random seeds.


--[[Jordanb | Jordanb]] 16:09, 4 August 2010 (PDT)

Created a file called diffTrendsModels.m that plots the model diffs over the time course of the experiment.  Here is the output for SSHRC and Oris3 with momentum (The legend only says SSHRC, this is because I put hold on and the legend didn't update).

[[images/ModelDiffTrends.jpg  |  400 px]]

ET3, SSHRC and soon Oris3 plots of the proportion of error driven change for 100 random parameter settings over all the subjects. This differs from the plots done before as those were 1000 randomized parameters on ONE subject. Fortunately the results didn't change. These are the plots of SSHRC and ET3. 

[[images/100SSHRCallRandmom9.jpg | width=400px]] - SSHRC Momentum set to 0.9

[[images/100SSHRCallRandnomom.jpg | width=400px]] - SSHRC no momentum.

[[images/Et3nomom100rands.jpg | width=400px]] - ET3 no momentum.


Momentum was on for the model fits so Calen and I are rerunning SSHRC and Oris with momentum turned off. 

Currently the Oris3, 100 random seed, all subject, model runs are being done on my iMac. The reception iMac, after giving us much grief attempting to logout (security >> general >> deselect log off after X), is now doing 100 Oris3 fits per subject but without momentum.

Added a MissedCounter to frandsearch such that we can see how many random parameters had to be discarded for every set of learning model parameters. I appended this number as the fourth column of the output generated by frandsearch.


--[[Jordanb | Jordanb]] 14:36, 31 July 2010 (PDT)

Finished plotting Oris3 II/RB, Oris2 II/RB, Hover delay/no delay, and 5 to 1 5:1/1:1. After taking the means of the blocks instead of concatenating all the trials from each subject and block together, the error bars grew substantially, virtually wiping out any strong effects. In addition to this, the 5to1 graphs actually appear to go down over time and questions have come up about whether the late attention shifting may be a function of ignoring particular features on a given trial in the ET3 class of experiments. 

It's not all bad news though, the results are relatively consistent and may differ substantially when the models are plotted. The last experiment to go up will be SpanC. Bill and I had to upload the TrialLvl and ExpLvl files yesterday and when I sat down to plot it out, I realized CP had not been calculated, holding me up for now.

The graphs so far look like this:

[[images/ET3Class.jpg  |  500 px]] - EyeTrack3 Class

[[images/OrisClass.jpg  |  500 px]] - Oris Class



[[CalenWalshe | CalenWalshe]] 19:16, 29 July 2010 (PDT)
IF plots look more error driven than other experiments we have looked at so far. Here is the histogram for all people in the 100% condition. 

100 fits per subject (100% condition), random seed values.

[[images/IFAll100Subs.jpg]]

--[[Jordanb | Jordanb]] 13:26, 29 July 2010 (PDT)
Running Oris fits on the Jozef's computer, and the subjectRoom reception computer. 

I tried to get it going on Jeff's old iMac but this running into a number of problems. Initially, the problem seemed to be stemming from a faulty .mex file in Matlab but once I had installed XCode and compiled a new mex file for that Matlab, it simply started crashing. Calen thinks this is because it's running Mac OS 10.5 as opposed but with 10.6's compiled files in the SVN. When I tried to upgrade to 10.6, I got an error telling me that that HD was being used for Time Machine and couldn't be upgraded. Apparently this is a problem with the partition tables, so I added a new partition, resized the old one and attempted to repair the permissions of the old one, all from the live DVD. So far no luck and I don't particularly want to reformat because there are several accounts on that machine and I don't know if any of them contain anything important.

--[[Jordanb | Jordanb]] 13:36, 29 July 2010 (PDT)

[[images/DiffOverExp.jpg]] 


[[CalenWalshe | CalenWalshe]] 10:10, 28 July 2010 (PDT)

Got some IF fits, at this point only one seed value per subject. The rest should appear today sometime. These subjects are only considered for the 100% condition. 

[[images/ifsubjects1fit.jpg]]

--[[Jordanb | Jordanb]] 13:44, 27 July 2010 (PDT)

Trying to compile a list of questions to be answered as well as statements of fact.

# Momentum, as a measure of error-echo or memory, reduced the degree of error-driven attentional change in Asset
# We may want to control fits by only looking at those that have similar attentional movement as well as accuracy fit.
#Attentional change summation is a major differentiating factor between human subjects and the model's. <-- This is kind of nit-picky and not necessarily related to error-driven change but it may be a handy measure for some things like the above point.
# Depending on the data we get from fitting Oris we may have one of two stories to tell. If it matches the SSHRC fit data then the data really does suggest that the model is much more error-driven than human subjects. If it contradicts the SSHRC fits and leans more towards a balance like the previous fits than we'll have to say that the model produces different predictions for different kinds of category structures.



--CaitlynM

As per Jordan's request I took at a look at some of the pupil data. Of particular interest was incorrect vs. correct trials. Selected 'wrong' and 'right' trials via Gnarly:
* wrongTrials = Gnarls('Asset', @SelectSubjects, {}, @SelectRangeAccuracySpecific, {1, 100, 0}, @ExtractSpecified, {'PupilDiameterLeftMean', 'FixLvl', }, @ExcludeNone, {}, @Binner, {1, })
* rightTrials = Gnarls('Asset', @SelectSubjects, {}, @SelectRangeAccuracySpecific, {1, 100, 1}, @ExtractSpecified, {'PupilDiameterLeftMean', 'FixLvl', }, @ExcludeNone, {}, @Binner, {1, })

Compared the values with a one sample t-test. 

[h p ci stats] = ttest(wrongTrials(:,2),rightTrials(:,2)).

The result comes out significant using this t-test (but not with a two sample t-test)

t = 1.4060, p = 0


[[CalenWalshe | CalenWalshe]] 13:07, 26 July 2010 (PDT)

The plot below represents the proportion of diffs on error trials for ET3. In previous plots uploaded there was a small error in the way this was being calculated. Nevertheless, it shows lots of attentional shift occurring on correct trials. The next move is to move onto other category structures that Rashnl is more fit for, like If/SSHRC. 

[[images/100fits.jpg]]

--[[Jordanb | Jordanb]] 16:18, 23 July 2010 (PDT)


Had meant to provide a more detailed log of everything before now but here's how things look at the moment. 

The file modelSubjectCompares.m takes either an output matrix from the best fit modeling or an output matrix compiled from actual subject information. An example call to this file looks like this:

modelSubjectCompares(2, subjectMatrix, 'EyeTrack3', [1005, 1008,1009])  

first argument = 1 if plotting model fits, 2 if plotting human subjects.

second argument, the input matrix.

third argument, the name of the experiment

fourth argument, the subjects that you would like to see visualized.

Some output from modelSubjectCompares.m - the left images are model subjects and the right images are the equivalent real subject. 

[[images/1005-Model.jpg | width=300px]]  [[images/1005-subject.jpg | width=300px]] 

[[images/1008-Model.jpg | width=300px]]  [[images/1008-subject.jpg | width=300px]] 

[[images/1009-Model.jpg | width=300px]]  [[images/1009-subject.jpg | width=300px]] 


I had to make an extra file called plotModelOutputSubjectMat.m to plot the data from the model fits as there were some extra columns added to the normal output matrix that made it so that Diffs were not being calculated on the attentional weights, rather the columns beside them. This caused some confusion with the plots that were posted Friday afternoon and looked at this morning. Edit: Calen has since corrected his output matrices so this new file is not needed.

I modified RashnlModel.m such that it has a parameter inside the file that should be set to 0 if momentum is not wanted and 1 if it is desired.

[[images/Asset-Change-no-mom.jpg | width=300px]] - % of change driven by error with no momentum

[[images/Asset-Change-mom.jpg | width=300px]] - % of change driven by error momentum set to 0.90


Here is a histogram of the differences that makes in terms of sums of attentional changes and variation of those changes. 


[[images/Asset-1001-Model-Momentum-0.9.jpg | width=300px]] - momentum set to 0.90

[[images/Asset-1001-Model-NoMomentum.jpg | width=300px]] - no momentum

To get the stats about the differences between having momentum on and not having it on, we can run the output through sumunStdCalc.m 

This is how you might call it: [sumSub, stdSub, avgSum, avgStd, avgSumStd] = sumundStdCalc(output,1, 'Asset')

first argument = the provided output matrix

second argument = 1 if a set of rashnl runs, 2 if a set of human subjects.

third argument - obviously the name of the experiment. 


The output of this function will produce statistics on the mean sum of attentional changes for all the subjects, the amount of variation of the sum of attentional changes, and the mean amount of variation in attentional allocation within subjects as well as the data the produced those statistics. 

So what does momentum look like when plotted as a subject?

Well here is a momentum subject that was about 91% error driven:

[[images/1001-Momentum-Single.jpg | width=300px]] 

And here is that same subject, with the exact same parameters but with momentum turned off:

[[images/1001-noMomentum-Single.jpg | width=300px]]


This was done by running a calls like:
 
# Turning momentum on in RashnlModel.m
# Running a thousand subjects: output = RashnlErrorLearn(9, 1, 3, 1001, 0,0,0)
# Using AnalyzeAttention to find more or less error driven subjects: [errDriven,corrDriven] = AnalyzeAttention(output)
# Plotting specific subjects using a call like this: plotModelOutput(998,output)
# Taking the parameters the yield good or bad outcomes and feeding them back in to RashnlErrorLearn like this: RashnlErrorLearn(9, 1, 3, 1001, 0,0,0,desiresParamtersHere)

Here is a subject that is much more correct driven with momentum:

Well here is a momentum subject that was about 97% correct driven:

[[images/1001-Momentum-Single-CorrDriven.jpg | width=300px]]

And here is that same subject, with the exact same parameters but with momentum turned off, which changed it to 37% correct Driven:

[[images/1001-noMomentum-Single-CorrDriven.jpg | width=300px]]


So, from all of this, the biggest result I was able to obtain was this: comparing the sum of attentional changes and standard deviation of attentional changes of real subjects with model subjects. 

Running: 

# [assetSubOutput, histMat, histMat1,histMat2] = subjectStats('Asset')
# [assSubSum, assstDev, assavgSum,assavgIntraStd, assavgSumStd] = sumundStdCalc(assetSubOutput,2,'Asset')

Produced this output:

[[images/AssetSubjectStats.jpg | width=300px]] - All real Asset subjects

And running:

#output = RashnlErrorLearn(9, 1000, 3, 1001,0,0,0)
#[assModSum, assModstDev, assModavgSum,assModavgIntraStd, assModavgSumStd] = sumundStdCalc(output,1,'Rashnl on Asset')

[[images/RashnlAssetStats.jpg | width=300px]] - 1000 parameter variations of Asset


And then the 46 best fits for ET3 (Erroneously labeled Asset on the plot):

[[images/bestfitsSumAsset.jpg  |  300 px]] 


(You can produce this plot by modifying modelSubjectCompares.m as instructed in the file.)

What needs to be done now is to obtain the parameter ranges that best fit our subjects from Calen's fit search, and then to re-run these plots with those parameter constraints. How does the sum and deviation of attentional shifting compare once the best fits are used? Right now the differences between subjects and the model output is enormous. Very very significant. 



--[[Jordanb | Jordanb]] 14:53, 22 July 2010 (PDT)

No significant differences between Hover delay conditions or Oris3 RB/II conditions.

[h,p] = ttest2(delay0(:,3), delay1(:,3)) 

h = 0
 
p =  0.7794


[h, p] = ttest2(II(:,3),RB(:,3))

h =  0

p = 0.2677


--[[Jordanb | Jordanb]] 15:29, 21 July 2010 (PDT)

BOOYEAH

Simpson's paradox:

http://en.wikipedia.org/wiki/Simpson's_paradox

A clear example:

1/5 < 2/8 

6/8 < 4/5

=

7/13 > 6/13

So, how does this play out in our case? I've made a file that demonstrates this as there's too much to put here in the log.

[[images/Confirming-means.pdf]]


--[[Jordanb | Jordanb]] 15:04, 21 July 2010 (PDT)
We believe we know why the means were skewed - math is just like that. 

Watch what happens with this data set:

correct = [.2 .2 .1 .1 .1 .1 .1 .1 .1 .1]
error = [.5 .5 .25 .25 .25]

Let's take the first two samples from both sets as the dividing line between pre and post:

preCorr = [.2 .2]
preErr = [.5 .5]

So the proportion of error is .5/.7  = 0.714 right?

and for the post:

postCorr = [.1 .1 .1 .1 .1 .1 .1 .1]
postErr = [.25 .25 .25]

and then post it's .25/.35 = 0.714 right?

ok what about the whole set then?

1.25/2.45 = 0.51

Uhh....ok sure math, I guess...

So seriously though, how do we present this to other people? Right now I'm still just displaying these means in the below histograms:

[[images/Asset.png | width=500px]]
Asset


[[images/Hover-All.png | width=500px]]
All subjects in Hover


[[images/Hover0.png | width=500px]]
Hover subjects in the 0 delay condition.


[[images/hover1.png | width=500px]]
Hover subjects in the delay condition.


[[images/Oris3.png | width=500px]]
Oris3


[[images/RB.png | width=500px]]
Oris3 RB


[[images/II.png | width=500px]]
Oris3 II


[[images/SSHRC_IF.png | width=500px]]
SSHRC IF


but we should probably think of a way to explain this better when we go to publish. Nonetheless, subjectStats.m and changeCalcs.m are on the SVN and awaiting one final validation. Everything looks very normal which is a worry - too much normality. 






[[CalenWalshe | CalenWalshe]] 11:20, 21 July 2010 (PDT)

This is the first histogram produced for subject fits. Looks kinda like our subject data... hmmm.....

[[images/model_fits.jpg]]


--[[Jordanb | Jordanb]] 23:42, 20 July 2010 (PDT)
I had the comparison stats ready for the pre and post CP subjects from any of our experiments but this hit a snag. For some, as yet unknown reason, the means for the pre and post CP data are not necessarily falling on either side of the mean of the entire data set. I spent a considerable amount of time trying to figure out why this is and came up empty handed. Bill is currently looking at the problem to see what he can see. Last I heard he was thinking that the skewed means could make sense in certain circumstances where there aren't many error trials post-CP. 

Apart from this issue, the script (subjectStats.m in the visualization dir) is setup to be able to plot histograms of all these pre/post means, plot individual subject performance, select conditions based on phase (important for Hover I believe), and ttest pre and post CP subject data for significant differences. 


[[CalenWalshe | CalenWalshe]] 17:05, 20 July 2010 (PDT)
The subject data fitting is working. The plan is to look at randomizing the seed values, using 50 per subject. We are going to look at getting a best fit parameters for each of the subjects for ET3 and Asset. 

[[CalenWalshe | CalenWalshe]] 19:44, 19 July 2010 (PDT)
In the last post the range of parameters we were using was poorly selected. In these plot, the parameter range is much larger and gets at the point more clearly. 

[[images/et3.jpg]]

[[images/if.jpg]]

[[CalenWalshe | CalenWalshe]] 23:48, 18 July 2010 (PDT)

There are several ways in which the model can make a category selection. The way that we had initially chosen was to have the model select the category that had the highest associated output probability. This may not be realistic, and for future explorations of model behavior we have chosen to use a biased selection method. This method involves using the output probabilities as weights for selecting a category leaving the possibility open that a category may be chosen even if it does not have the highest output weight. This method makes sense as it is unlikely that when the model outputs probabilities like .33 .33 .34 .32 consistently, that the category associated with .34 should always be chosen. 

Below is a plot of model attention shifts on error trials (same plot we have been looking at for a while now) with the new category selection method. 

[[images/Biassampling.jpg]]

We can look at this on Monday, but one thing to notice is that the number of model runs that have more shifting occurring on correct trials seems to be reduced. 

--[[JordanB | JordanB]] 23:35, 18 July 2010 (PDT)

Haven't had a chance to log this yet, but here goes:

# the SVN is clean from my end. Some of the mods Calen has still need to be integrated but the new structure is there and ready for use.
#subjectsStats.m yields everything we need to get subject error and correct driven data. It's fully commented and probably verified by Bill at this point.
#frandsearch.m now does random sampling to determine the degree of accuracy. This is not resulted in much of  a change.
#RashnlErrorLearn.m is now the integrated control file for 6 different projects and conditions. You can Oris or ET3 or SSHRC or ASSET structures just by calling it with different switches.


--[[MarkBlair | MarkBlair]] 08:37, 17 July 2010 (PDT)
* Over the last few days we have continually struggled to make RASHNL behave. I believe that it still freaks out on ORIS for some reason.  We have shifted to just thinking about IF(SSHRC) and ET3. It seems to behave better for those structures. It is able to produce lots of change on error trials, but the mode is in the neighborhood of .9 and the tail is small.  We got this plot by taking only the parameter settings which get a CP (9 in a row).  

* Finally got a look at the human data on Friday.  The mean/mode was about 50%. It seems promising. 



Several movements on this front.  --[[JordanB | JordanB]] 00:05, 14 July 2010 (PDT)

#A new organizational structure has been setup that divides up the experiment specific files into different folders on the SVN and has a CommonFiles folder for shared packages (ideally as much of the modeling as possible). This has not yet been uploaded, as Calen and I need to consult on the merge.
#Asset subjects can now be generated or pulled from MySQL - Rashnl models these in an error driven fashion just like ET3 subjects, unsurprising given that they are the exact same category structure.
#Oris3 subjects are still giving us a hard time. We ran a number of parameter searches to try and figure out why the heck more learning is occurring on correct trials as opposed to error trials. At the time of leaving the office I had almost gotten the model to equally apportion attentional changes by normalizing the the continuous values from .01 - 1.0 as opposed to .01 - 0.90 Kind of a trivial change but it seems to have done something :/
#Ideas for tackling the Oris problem include:
## Upping the the attentional shift rate two orders of magnitude to something closer to the 46 that the model came with. At some point this got lowered substantially and was only noticed when we were about to leave for the day today.
## Tracking the math on large attentional changes on correct trials. We can follow the model as it does a sweep and see what the heck is going on.
## As a last resort, we can create a subject that is binary valued WITH and irrelevant dimension. Though we are skeptical, there is the possibility that the irrelevant dimension on ORIS3 is causing the model to freak out.
## Accepting that Rashnl might not be as completely error driven as advertised. Sketchy territory here, but just as interesting in some ways.




Calen figured out the NaN problem today. Some values (not sure which at the moment) were growing exponentially and for some reason not being capped by a sigmoid function. We felt it would be dishonest to the spirit of the model to add this functionality in, and decided to use the NaN issue as a guide for our parameter range. I'll ask Calen to add a bit to the log about useful parameter ranges.

I created a version of the control file RashnlOrisErrorDriven.m which now creates experiments following a Oris3 RB structure. Oddly, Rashnl has not yielded the pattern of learning we expected from this. In fact, having run Calen's analysis scripts on Rashnl's Oris behaviour, there appears to be MORE learning on NON-error trials than on error trials. This is so bizarre that double checking is required.  --[[JordanB | JordanB]] 21:04, 12 July 2010 (PDT)


[[CalenWalshe | CalenWalshe]] 16:02, 14 July 2010 (PDT)
We looked at trying to figure out why the model does so much attentional shifting on correct trials. Our current thinking on the issue is that the model includes an odd way of figure out the deltaOutWt (the difference between activation and teacher values). What we have is:
deltaOutWt = (outTeach-outAct)

So far as we can tell outTeach and outAct are not constrained to be proportional to eachother. Furthermore, outAct grows as the experiment progresses. Due to the fact that the model learns structures early, there is likely going to be a greater error in later trials when incorrect category nodes are activated. More to come...



Output Cell Structure

[[CalenWalshe | CalenWalshe]] 13:23, 12 July 2010 (PDT)
Did some initial analysis with  ET3 structure. Also, some of the parameter settings were leading to model failure. The model failure was Infinite values resulting from the exponent function operating on prohibitively large output values. 

The way we deal with these broken models is to dump any model whose parameter settings lead to NaNs in the output.

Below are graphs of ET3 Output. 

These graphs represent the change in attention that occurs on error trials and correct trials. The measure was taken by looking at the mean difference in attentional shift that occurred after trails in which the subject made a incorrect category response compared to trials in which the category response was correct. These results exclude models that return NaNs, but include models that result in non-learner behavior.

[[images/Correct.jpg]]
[[images/error.jpg]]


--[[Jordanb | Jordanb]] 18:51, 6 July 2010 (PDT) {{subjectNumber, trialNumber, f1Act, f2Act, f3Act, correctResponse, modelResponse, responseActivation1, responseActivation2, responseActivation3, responseActivation4, correctOrNot, attentionalWeightsf1, attentionalWeightsf2, attentionalWeightsf3} {spec, attCap, choiceD, attShiftRtB,outWtLrnRtB, annealR, lowSalience, highSalience}}

spec onwards are the randomized parameters.





--[[Jordanb | Jordanb]] 09:06, 8 July 2010 (PDT) After sitting down with the RashNL code, Calen and I quickly determined that the category input structure we need has already been setup. Evidently Calen had manually entered 200, counterbalanced conditions to feed into RashNL last year. 

So...

Bill requested the following from us:

Some kind of output data that contains the attentional weights, the stimulus structure, the error signal, and the trial number for every trial. We determined that the best way to provide this to Bill is in a cell structure that wraps up all this data in a single subject.

In order to modify the parameters in a random kind of way to get lots of different kinds of attentional patterns, Calen and I determined that we should provide the subject data to a separate function that takes the RashNL function handle and one subject worth of trials, randomizes the parameters and sends it to RashNLmodel.m which will return all the stuff Bill needs. 

This function is kept separate from the RashNLet3errorlearn.m simply for clarity. RashNLet3errorlearn.m can already be set to loop through this process an arbitrary amount of times. Do we want to loop through the same parameter settings a few times as well? It should output more or less the same results but their is some degree of randomization that could mean something - though this feels unlikely.