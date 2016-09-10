[[RLattN]]

==Last week==

DONE  |  RLAttN re-fit #2413: Use a greater number of starting points | Jordan}}
* Results below. 

DONE  |  RLAttN local changes: Try things like trial-by-trial constant change on the parameters; holding some things constant, separating out reward, etc | Caitlyn McColeman}}
* Results logged


==This week==

{{todo |  Figure out why fitting is producing worse results than equivalent random seed runs.  | Jordan, Caitlyn McColeman}}
* looks to have something to do with fminsearch doing a number of test evaluations for direction on each iteration and new problems with deterministic compiler states.


==Two weeks from now==

{{todo | Start tackling some of the questions posed by reviewers from our JEP submission  | Caitlyn McColeman, Bill Chen}}

==Feel good completion==

DONE  |  Rerun "honest" fit strategy - use the output from actual RLAttNFit.m | Caitlyn McColeman}}
* Done. It turns out the old fitting was only looking good as a function of averaging over the different models.

DONE  |  Compare inversion versus log likelihood fit strategy | Caitlyn McColeman}}
* After discussing the differences between inversion and -log, Bill, Caitlyn and Jordan determined that -log was indeed just fine.

DONE  |  Run on WestGrid with just the first 60 datapoints (learning portion) and crazy iterations | Jordan}}
* Done. Makes no difference. The fits actually get worse because the end of the experiment doesn't make it 'seem' better.

DONE  |  Opted not to do this | Fit RLattN to blocks.  | Caitlyn McColeman, Jordan}}
* a hard pill to swallow but this will probably work in the end.
** Decided not to do this because we wouldn't really be able to make honest claims

DONE  | Analyze fits | Jordan, Caitlyn McColeman}}
--[[CaitlynM | CaitlynM]] 17:18, 13 November 2011 (PST)

DONE  |  Send to Wesgrid | Jordan, Caitlyn McColeman}}
* This was done. 50 fits on subjects 1 - 15 (I'm an idiot and forgot python was range inclusive and missed the 16th). Just waiting on the analysis.

DONE | Finish implementing MLE  | Caitlyn McColeman}}

DONE | Compare and verify the goodness of the mle fits.  | Jordan}}
* verified, with qualifications.

DONE | Get the code ready for WestGrid | Jordan}}
* Should be ready by Monday evening.


==Log==


--[[Jordanb | Jordanb]] 16:53, 13 January 2012 (PST)

RLattN has been officially postponed. We need to get the eye-tracking data off and the rlattn story was deemed to be adding too little at this point. Having said that, progress was made and this comment is intended to be read when we do come back to RLattN.

# Just prior to the decision to cancel, Caitlyn and I discovered that the randomstream was not working all that well - it was in fact creating many deterministic starts with the same initial parameters during fitting on WestGrid. I managed to fix this by putting a randstream reset into the actual loop that calls fminsearch. Don't ask me why this works but it does.
# It appears that at 0 maxfunevals and 0 iterations, fminsearch has roughly converged on what the random seeds look like (remember random seeds still need to be run from frandsearchrl.m) This should be obviously true but fminsearch is a very funny algorithm. Even at 0 and 0 it appears to run the model a couple of times.
# The problem then is why does fminsearch, using our mlefit values, not improve the quality of the fits and tend toward perfect performance regardless of the human performance? The answers to this remain unclear. While looking at block accuracy of the best fitting random seeds looks very good to me, this may not suffice for a paper. It might be, that to finish this project, a much closer look at the nelder-mead simplx algorithm is required.

The project remains accessible at:

[https://github.com/jordanbCS/RLattN]

--[[Jordanb | Jordanb]] 16:27, 10 January 2012 (PST)

We looked at individual performance of the humans and the models in much more depth. Plotting everything out revealed that random seeds are usually just as fits when it comes to matching learning curves. Further, we were finally able to see RLattN have a poor learning curve again. Rashnl was also not doing nearly as well as we thought once we stopped averaging over the whole experiment. This leaves us wondering why the fitting drives the performance of the model up so high so fast.


Some interesting random seeds:

[[images/6014-39.png | width=500px]]

[[images/6029-66.png | width=500px]]

Previously our fits were by and large producing very fast learners and holding there. By reducing the max number of iterations down to 1 and doing likewise with the the max number of function evaluations of fminsearch we were able to get slightly more diverse learning curves. For comparison purposes here are two subjects, 6047 and 6068 with typical performance from low iteration fitting and random seeds.

Fitting                                                                                                                                Random Seed

[[images/6047-23.png | width=500px]] 		[[images/6047-118.png | width=500px]]

[[images/6068-1.png | width=500px]]		[[images/6068-166.png | width=500px]]

I posted these plots to show that the two methods do begin to converge but there are still some differences showing up.

--[[Jordanb | Jordanb]] 12:53, 28 November 2011 (PST)

I fit RLattN to the first 60 data points, to see if the fitting process could even do that, never mind 360. It can't. The fits actually get worse because clearly the improvement in subject performance drowns out the bad fitting towards the start of the experiment. I ran this with 1600 iterations on WestGrid. This was the result:

[[images/1600iteration.png]]

This zip files contains the 'honest' fit data as well as the rerun fit data which I got working again over the weekend.

[[60datapoint1600iteration-28112011.zip]]



--[[CaitlynM]] 20:16, 21 November 2011 (PST) 

'''Impromptu meeting of the minds''' featuring BC, JB and CM to extend on stuff that came up during the meeting

We've been talking through the issues coming up with the MLE changes, and with our fit strategies in general. Here's some action items that came up as a function of that.

1. We need to see if the "honest fit" out of the mean square error fitting strategy is any better before we rip on the maximum likelihood too much. The concern is that the actual best fits may still be over-learning in mean square error, but we didn't know that because we were taking the best parameters and running through the model all over again (even if the best parameters may sometimes yield shitty learning curves). Reflected as a todo above.

2. Play with parameters that have a known drastic impact on learning curves. It's necessary for us to drop the learning curve a little lower to match human category decisions (but is probably not sufficient)

3. Given that human mistakes happen early in the experiment, we might be better served to look at this specific part of human performance to try to fit a model. The goal is try to tap into anything systematic happening in the errors so that the category-by-category probability will be better fit to the actual category decision in a error trial (and also so that error trials would be in the right place)

4. Perhaps a next move somewhere down the line is to block the trials and try proportions of category decisions over 24 trials. There might be interesting tendencies that we can tap into there. Maybe the model might match some hypothesis testing strategies that humans sometimes use.


--[[Jordanb | Jordanb]] 23:19, 31 October 2011 (PDT)

Gigantic update tonight. The code took a lot of preparation in order to get it running on WestGrid. The latest changes have been pushed to gitHub and 800 fits are running at 100 iterations on WestGrid as we speak. Some of the bigger changes to note:

* mle was update so that there is a minimum probability of 0.0001 associated with subject response on a given trial for the model.
* Output will be saved in separate .mat files on WestGrid. These will need to be recombined.
* maxLikelihoodRL.m is contains everything that is needed to run locally as well as on WestGrid. The appropriate trigger must be set though.

Beyond these very sparse comments there is an enormous amount of commenting within the code that is necessary to properly appreciate the magnitude of the changes that have been made in the last 4 days. Caitlyn and I will be working on this over the course of the week.

-- [[CaitlynM | CaitlynM]] 13:18, 24 October 2011 (PDT)

The MLE stuff is running now, so we're going to have to do some reviewing before we make any bold statements about the output.

 | fit values via likelihood calculations | Jordan, Caitlyn McColeman}}
* The likelihood scripts are mostly done. Right now we're bug huntin' before we put the updated files on the SVN. It's not yet running properly.



-- [[CaitlynM | CaitlynM]] 11:19, 7 July 2011 (PDT)

NOT DONE but just getting it out of the way. It's been sitting there forever and I think we're confused about it now | Run the various conditions in 5:1 - the eye tracking, mouse tracking and mouse delay. | Jordan, Caitlyn McColeman}}
* We did this, and RLattN violated predictions. We will return to this when the problems with RlattN, that started in the summer, have been fixed.
* Also - for the sake of playing about, I'd like to try to hard code the access cost to see if we can fit human data that way.

*MB:I don't have any idea what "violated predictions" means.
* 'violated predictions' means that access cost was lower on average in cases where we had fit to fixations of the first feature in the 5:1 (?) condition. 


-- [[CaitlynM | CaitlynM]] 20:59, 7 October 2011 (PDT)

More adventures in fitting. We're going to run the model through each trial 100 times to determine the likelihood that the model selects the same category that a human participant does. In order to do so, we'll have to have a temporary Q matrix for each trial - one that will be reset on each trial. On the 100th trial, we'll let the model run through as usual to update the Q-matrix and continue on its merry way. The fit value will be the log of the sum (or the sum of the logs?) of the likelihoods. Fminsearchbnd and its buddy functions will be commented out while we implement these changes on the SVN version of RLAttN.


--[[Jordanb | Jordanb]] 18:25, 1 October 2011 (PDT)

Rashnl exactly reproduces the fit values it generates from a specific set of parameters. I tested this on three different sets of parameters from the importantOutput-rashnl-best-fits.mat file, subject 6005, by putting a break point in RashnlFit.m in order to peek at the fit value.

--[[Jordanb | Jordanb]] 19:23, 30 September 2011 (PDT)

I've go the actual fitted models being recorded. It took a few changes to rlattnfit and frandsearchrl. The error bias does indeed go up. In this case, the error bias of is 0.77 as opposed to .66 when the fitted parameters were used to generate new models. 

[[images/Actualfitmodels.jpg]]

[[09302011-actualFitModels.mat.zip]]



--[[CaitlynM | CaitlynM]] 22:54, 29 September 2011 (PDT)

We're going to fix up the fit function so that it's not feeding the mean square error into fminsearchbnd. Instead, we'll try out the maximum likelihood to see if it does better.

--[[CaitlynM | CaitlynM]] 22:25, 21 September 2011 (PDT)

To contrast with the graph below, here are some subjects that give us good fit values. I poked around various good subjects and they all show a similar profile. Rapid, early learning.

[[images/SomeSubs.jpg]]


--[[CaitlynM | CaitlynM]] 22:17, 21 September 2011 (PDT) 

Learning curves for the bad subjects, here. Trying to sort out what sorts of regularities might result in such brutal fit values. Kind of surprised by the differences, to be honest. The bolded lines are the subjects that Jordan got convergence on earlier. 

[[images/BadSubs.jpg]]


--[[CaitlynM | CaitlynM]] 13:19, 21 September 2011 (PDT)

Looks like temperature and gamma both influence the learning curve. The labels on the graph are 'g' or 't' for gamma or temperature, and the number following shows the value it was held to (e.g. g01 = gamma set to 0.1; t05 = temperature set to 0.5).

[[images/GammaVals.jpg | width=500px]]

[[images/TempVals.jpg | width=500px]]

For these simulations,
alpha = 0.1, reward = 10, access cost = 1, novel info = 1. In the graph with the t plots, gamma = 0.9; in the graph with the g plots, temperature = 0.1

* Note: the purple line on the top graph and the blue line on the bottom graph is the same curve.


--[[Jordanb | Jordanb]] 23:55, 20 September 2011 (PDT)

1. RLattN can be made to kind of fit two of the four poor fitting subjects. I don't know how to make it fit the other two.

2. The fitted parameters, even if they converge, do not produce close fit-values if re-used. There doesn't seem to be a consistent relationship. This is very bad. I did set the tolerances on the fit convergences pretty loose so that may have something to do with it but still...??

3. imagesc reveals a definitive trend. Every high error-bias subject that I've seen has the pattern in the posted images and likewise with the low error-bias subjects. I think this should push us towards doing the corresponding human analysis next, to see if error bias increases as a function of fixations to features made. This would satisfy the variability condition made by R&P, without having to do Asset.

High error-bias:
[[images/High-eb-Q.jpg]]

Low error-bias.
[[images/low-eb-Q.jpg]]

I'm not exactly sure how to interpret this. Does it mean more fixations are being made for higher EB subjects? This was what Caitlyn and I had found earlier with > 2.8 fixations predicted high error bias.

(some notes [[CaitlynM | CaitlynM]] 13:08, 21 September 2011 (PDT): colour is the VALUE of the state action pairing. Red is higher value, blue is lower value.)

4. The new file qmatEBs, in the analysis folder is meant for use, with a new component of the formattedoutput that I have specified. This records the Qmatrix differences on error trials vs correct trials using the q-matrix difference method suggested by Paul. The error-biases are very similar to our regular calculation, even when we only look at the good error biases:

mean(qmatEBs(output1(find(cell2mat(output1(:,4)) < 0.2),:))) = 0.6944
vs
mean(analyzeAttention(output1(find(cell2mat(output1(:,4)) < 0.2),:))) = 0.7126

They match each other...decently I suppose?:

[[images/Eb-comparison.jpg]]

5. The new standard I am adopting for uploading keeping track of fits is this. The .mat file that contains the fits is given a name corresponding to the date. It is uploaded to the wiki. The comments should record the following data about the files that produced the data, e.g.: [[images/Fit09202011.mat.zip]]

'''SVN revision: 1851'''

'''frandsearchRL'''
*alp = rand;
*reward = rand;
*ratio = rand;
*gamma = rand;
*parameter settings: optimset('MaxFunEvals',5000,'MaxIter',800,'FunValCheck','on', 'TolFun', 0.1, 'TolX', 0.01, 'TolCon', 0.001, 'Display','iter-detailed')

'''RLattN'''
*alp = params(1);
*reward = params(2)*201;
*accessCost = -(reward/(params(3)*101));
*novelInformationBonus = (reward/(params(3)*101));
*correctDecisionReward = reward;
*incorrectDecisionReward = -reward;
*gamma = params(4);
*temp = 0.5;

6. I spoke to Calen earlier. He is suggesting a meeting around 10:00 AM on Thursday. I will send out an email about this.





--[[CaitlynM | CaitlynM]] 11:40, 15 September 2011 (PDT)

After Mark, Jordan and I sat down yesterday we had a bit of a scare that the reinforcement ('reward') parameter wasn't doing as it should. I held the other parameters constant (alpha = 0.1, temperature = 0.1, gamma = 0.9 and access cost = -1) and allowed the value of the reward to be 1, 10 or 100. Running only the bad subjects (#4, 6, 9 and 13), here are the learning curves:

[[images/ReinforcementTest.png]]




--[[CaitlynM | CaitlynM]] 21:53, 30 August 2011 (PDT)

Here's the latest from my lambda check. What's funny is that now, RLAttN seems to be overperforming. It's 15 runs of each of the first four subjects because I just ran the model on a single machine. The max. iterations on fminsearchbnd is set to 250, and the max. function evaluations is set to 600.

[[images/RLWithHighIterLambda.png]]

(The extra line is just an artifact from the original version of the file. Please disregard that)

--[[CaitlynM | CaitlynM]] 14:24, 30 August 2011 (PDT)

Allowed the lambda parameter to vary. Even holding temperature constant, it looks quite a bit better. Running higher iteration fits now.

--[[CaitlynM | CaitlynM]] 15:02, 18 August 2011 (PDT)

Script for comparing the learning curves is drafted.


-- [[CaitlynM | CaitlynM]] 16:08, 16 August 2011 (PDT)

Made three scripts over the last couple days. I'll post some results when I'm sure that the data I've been working with is the correct output .mat file.
* paramPulling.m just makes hists of the freely varying parameters based on the model best fits
* individualParameters.m will give histograms for the parameter values on X number of fits to each human participant. It spits out a subplot figure to compare individual parameter values for the same parameter (e.g. to see if alpha varies much between subjects)
* paramCorrs.m just gives scatter plots for each of the parameter pairings (alpha/access cost; information bonus/incorrect reward)

--[[CaitlynM | CaitlynM]] 16:20, 7 July 2011 (PDT)

Jordan and I worked on the RLattN code to get it up to the point where we can run random seeds on 5to1 with all the output set up in a way that we'll need later.

There were a number of minor changes throughout the RLattN code folders. To collect human data we coded the first fixation made to a feature by each human participant in each trial into presentedStims. FrandsearchRL is mostly the same before, but the output is a little larger now. The last column contains the first fixations by the model, and then by the humans.

DONE | Run RLAttN fits for ASSET, 5:1, SATO in addition to SSHRC_IF | Caitlyn McColeman}} + re-running SSHRC_IF fits with max. 6000 function evaluations and 5000 iterations. 

-[[CaitlynM | CaitlynM]] 14:29, 19 May 2011 (PDT)
Here are error bias from fits for ASSET with one fit per the first 100 subjects (so, n=100). Fitting was constrained to 1000 function evaluations and 600 iterations.

[[images/AssetFirst100Fits.jpg]]


--[[CaitlynM | CaitlynM]] 02:54, 19 May 2011 (PDT)
Here are error bias from fits for 5-to-1 with one fit per subject (n=56). Fitting was constrained to 1000 function evaluations and 600 iterations. .

[[images/Fiveto1fitsfig.png]]

Minor updates to some code to allow for variable trial length in cases like ASSET were also made. ASSET's presently running after catching a bug on our first attempt the other night.


--[[Jordanb | Jordanb]] 22:55, 17 May 2011 (PDT)
--[[BillChen | Bill]] 23:45, 17 May 2011 (PDT) (Edits and comments)

The story, as informed by the analysis Bill and I have been doing over the last couple days. 

(Basically this is our idea of how we should present the motivation and reasoning behind the modeling project. The reason we felt we needed to come up with an adjusted, and in my opinion more precise, description of our project goal was: 1.If we add a fixation simulation component to RASHNL, it produces error biases similar to human subjects. 2.However, these "fixation" are in no way involved in the learning process itself, and are merely arbitrarily tacked on to the model. The extension lacks theoretical relevance. 3.While the result suggests it is possible that some theoretically relevant extension of RASHNL could produce the same error bias, it was not our goal to extend RASHNL to begin with. -Bill)


The Basic Part:
* We wanted to look into a way of modelling eye fixations during category learning.
* We didn't want to give up on the possibilities of old models accounting for this data despite not being explicitly designed to handle it. Specifically, we wanted to see if there was any way that rashnl could correspond to direct behaviour.
* We tried to see if attention weights in the model matched up with the fixation patterns. According to the error bias measure, there was a mismatch. (Our results pre-simulation)

The More Advanced Part:

This investigation quickly showed that it was difficult, if not impossible, to use underlying probabilities to generate fixation patterns that could say anything meaningful about changes in representations. Even large regularities in these underlying probabilities, such as an artificially inflated error-bias, were completely obscured by the variability introduced by trying to capture human fixations. Unlike human subjects, whose fixation data does represent a continuous, online account of attentional allocation to target features, the only insight that rashnl and alcove can provide with respect to changes in attentional representation is via the attention weights. To the extent that this is true, it is appropriate to compare the attentional proportions of rashnl and humans.

(Above is Jordan's description. I didn't completely figure it out so I'll give it a shot as well. -Bill)
* If we simulate the fixations from RASHNL, the error bias measure roughly matches human subjects. Furthermore, error bias isn't really that sensitive to changes in the attentional weight when the per-trial fixation count is low. This actually restricts how we can phrase the implications we can draw, and brings up some potential restrictions to our study.
* The most important implication (imo) for what we find is: ''if it is the case'' that human fixations are probabilistically generated according to some underlying attention weights that are fixed during the full duration of each individual trial (let's call it the Weights-To-Fixations hypothesis, or WTF), the error bias measure may not be sensitive enough for the small number of per-trial fixations.
** On one hand, we don't really think that WTF is true (WTF is incompatible with ET3; how well does the reinforcement model do with ET3?), so we don't really care.
** On the other hand, the human error bias then, in no way (maybe a little, but it seems to me a hard sell) counts as evidence against the possibility that WTF may be true. This cuts into the significance by quite a bit.
* One thing we ''can'' say, is that there is no direct correspondence between the hypothesized attention weights in RASHNL and human fixations. Of course, people will say "duh they're not the same thing", but it still serves as a good motivation to actually find a model with something that actually does correspond to human fixations.
* But in light of the simulation results, when asked, "why don't you just expand RASHNL using WTF", it's a bit harder to say "because it's not likely to give us anything good", and we ''might'' have to settle for "because we don't really like it (for reasons other than the error bias results)". We ''might'' have to fall back on the "ET3-incompatibility" of WTF.

Reinforcement learning appears to honour the dynamic interplay between attentional allocation and fixation data by ascribing genuine meaning, in the form of action reinforcement, to particular fixations.

Scripts we used in this investigation:

*weightToFixes.m
*subdiffs.m 


--[[BillChen | Bill]] 19:23, 16 May 2011 (PDT)

After Mark's suggestion, we use the ALCOVE attentional weights (AW) to create a simulation of fixations for each trial (the number of fixations on each trial is equal to the mean number of fixations for participants on that trial) to see what happens. At the moment, all fixations in the simulations have the same length. That actually centres the distribution of error bias around .5.

Note: I'm using the awkward "AW" abbreviation to remind readers (you) that the tests underneath assume some kind of underlying attentional weight mechanism that produces probabilistic samples of fixations.

We conjecture that this is due to the overall small per-trial change in AW. In contrast, we believe that the small error bias in humans are created by the fact that the attention shifts in human (which are significantly larger than the weight change in AW) do not line-up with the error trials.

We run the error bias measure on some simulated data, and here are some of the things we tested:

* The measure is reasonably sensitive (error bias=.58) under a simulation where:
** There are 1 to 5 fixations per trial.
** There are no AW changes on correct trials.
** The AW changes on error trials are errdiff=.8.

* Tenuously (Jordan just said "I might have done something wrong with that previous calculation") the measure gives the same mean (error bias=.54), but somewhat different distribution under a simulation where:
** There are 1 to 5 fixations per trial.
** There are no AW changes on correct trials.
** The AW changes on error trials are the average diff found in participants.

* At this point, Jordan might have some good news, but he's still working on the simulations.

Some testing on diff (the essential component of error bias) found that:

* When there are 1 to 5 fixations per trial, 180 trial, the distribution of diffs centres around 1 even if AW stays around [.45 .45 .1] and does not change. Bill's speculation: This should mean that "empirically", for a fixation pattern that is roughly optimal, the minimum error bias (or correct bias) in this case is around .33. Conversely, the maximum error bias (or correct bias) is around .66. This range is interesting. We need more testing on this.

(numbers in the next section are from memory. waiting to be confirmed)
* Diffs centre around .6 (±.1) when AW is random (no fixation sampling, which is the theoretical equivalent of sampling infinite amount of fixations per trial). This is a bit counter to our initial intuition that, because the range of diff is [0 2], the distribution should centre around 1. The distribution shifts rightwards and skew leftwards as the number of fixations per trial gets smaller. When there is only one fixation each trial, the range goes from 0 to around 1.6, but the peak is still around .6, which the mean become 1.1.

--[[Jordanb | Jordanb]] 18:37, 9 May 2011 (PDT)

Added a file called replays.m which allows us to record all the updates to the Q matrix and play them back later on. Prior to this we had to watch the runs in real time and take notes on the behaviour and the post hoc match this up to the error-bias. Preliminary analysis seems to vindicate our suspicions that it is feature dimension lock in that correlates to high-error bias. Why is this though?


--[[CaitlynM | CaitlynM]] 16:37, 9 May 2011 (PDT)

To get a sense of how constraining the value of reinforcement (both positive and negative) I tried a subset of maximum and minimal values. What I notice in these plots (N=160 each), is that positive reinforcement shows a bimodal distribution even if it is held at zero. When negative reinforcement is held to zero, it yields a relatively normal distribution of error bias around 0.5. That being said, performance suffers. The accuracy of the simulations averages 67.3% when negative reinforcement is held to zero. When negative reinforcement can vary as far as -30, accuracy increases to 78%.

[[images/PosReinforcement.png]]

[[images/NegReinforcement.png]]


--[[CaitlynM | CaitlynM]] 14:09, 9 May 2011 (PDT)
* Just a quick thought about the plots below. Isn't it more biologically plausible for dopaminergic systems to be active during reward (rather than punishment)? It might actually make sense that we are getting the human-like error bias when punishment (negative reinforcement; bottom left plot) is held to zero. The Schultz review suggests that the dopamine system mediates the agent's response to expected/unexpected rewards. By the same token, we see a reduced influence of reward over the duration of an experiment - a correct answer and its corresponding reward is less surprising in later learning than it is at the beginning of an experiment. Perhaps it's worth reading up on the relative contributions of reward and punishment to the activity of dopaminergic neurons if any of you think that there's something here?

--[[CaitlynM | CaitlynM]] 19:19, 6 May 2011 (PDT)


We've made some progress on this bimodal distribution. As per Mark's suggestion, I pulled parameter values for simulations resulting in an error bias of around 0.78. In practice, it was 0.77<error bias<0.79. This gave us 48 simulation's parameter sets. I ran random seeds on a subset of these, and we were getting a pretty similar distribution of error biases. Oddly enough, the bimodal distribution still came out across very similar values, and rarely would hit on or around 0.78 even when using parameters that were selected because they resulted in an error bias around this value.

I luckily tried seeds on one parameter set that provided a normal distribution of error bias scores. In this case, negative reinforcement value was set to 0. 

Jordan and I talked about this, and he suggested trying random seeds holding negative reinforcement to 0. I ran seeds based on the stimulus presentation order for all learners in the 100% condition of SSHRC_IF and found a pretty normal distribution of error biases. I ran again, allowing negative reinforcement and the other parameters to vary and setting positive reinforcement to 0. This too gave us a closer-to-normal distribution of error biases.

[[images/NoReinforcement.png]]

My thought on this is that somehow positive and negative reinforcement are teaming up to confuse the model. If they're both large-ish values, our model is more likely to get locked in. I think that saying "there was no positive/negative reinforcement" is a pretty tough sell, so we'll do another run with tighter constraints. The fits may also be pretty informative as we decide how to constrain our parameters.


--[[JordanB | JordanB]] 19:03, 3 May 2011 (PDT)

Have now finished the graphs for the fits and the random seeds:

[[images/6700-rands-sshrc-NIB-on.jpg]]

[[images/SSHRC_IF-fits-NIBon-1600.jpg]]

As we can see there is a difference in the two graphs. We tried in vein to figure out what combination of parameters would create the bimodal distribution but in the end it was performance. These two graphs show the error bias difference between good subjects and less good subjects:


[[images/More46.jpg]]

[[images/Less46.jpg]]

* Still need an explanation for why more errors would reduce the error bias.
* Do we want to get a comparitive analysis for the human subjects?


--[[CaitlynM | CaitlynM]] 10:43, 2 May 2011 (PDT)
* I've run some "pseudo-fits". By this, I mean that there are far too few iterations, but maybe we can still consider the output in framing some problems/findings/ideas. Here are the values that I ran with, changed in FRandSearch.m (in the fitting section; not committed to the SVN): MaxFunEvals = 600, MaxIter = 100; numSubs = 1:3; which is all run through the model for i=1:40 (rather than 1:100 which was set before). 
* Eight of these pseudo-fits were run over the weekend:
** SSHRC_IF: novel information bonus in, and out; fit values calculated using mean squared error, and difference calculation
** eyetrack3: novel information bonus in, and out; fit values calculated using mean squared error, and difference calculation
** mean squared error calculated by: fitval = (subject-model).^2/length(model); where subject is human accuracy and model is model accuracy
** difference calculation was calculated by: fitval = sum(subject~=model)/length(model)
* Data/observations to follow...

--[[CaitlynM | CaitlynM]] 14:45, 30 April 2011 (PDT)
* Jordan and Calen fixed up the fit value calculations
* I've been running the model, comparing two of the fit value calculations that have been considered
** The model isn't exactly the Roadrunner. It's taking quite some time, and the only model fit I've been able to work through and debug is the one based on the mean square error calculation. However, mini-runs (~5 subject simulations) with the mismatch calculations look similar. Fits are rarely - if ever - exceeding 0.04.  It's still running, and it will likely continue to do so for the weekend.
* The best fitting parameter values are showing some consistent patterns
** Positive reinforcement has been at least twice the absolute value of negative reinforcement. If negative reinforcement is -10, then positive reinforcement has been >20.
** Novel information access bonus is typically <3. We'll probably need to run fits without this parameter too. (The FRandSearch plots below do NOT include the novel info bonus)
** The absolute value of access is small - usually around -1.25 to 0.
** The value of temperature tends to be >0.5. It's bounded between zero and one.


--[[CaitlynM | CaitlynM]] 15:26, 28 April 2011 (PDT)
* PresentedStims is sorted
* What to do with a continuous category is not sorted. We'll probably have to meet about this, to at least make a game plan for RLAttN fitting. In the longer term, we may have to consider the limitations of reinforcement learning as problems to fix, or constraints on the kinds of data that the model will account for. 
** This site shows some of the problems we can expect to run into: http://reinforcementlearning.ai-depot.com/Intro.html
** I've skimmed over a couple of articles that look at continuous actions (e.g. acceleration of a vehicle, a pendulum swinging) but I haven't found papers using RL to talk about continuous state spaces. This will need some attention.


--[[JordanB | JordanB]] 21:45, 27 April 2011 (PDT)

*Ran into a small difficulty from home - I did not have the presentedstims to work with. Nonetheless:

[[images/First-fit-sshrc.jpg]]

Some clarification on the fittng:

1. We only need learners from the 100% condition = 16 not 22. So 1600 fits in total.

2. The iterations need to be cranked 6000 and 5000.

3. How is it possible that the FitVals came out over 1?

4. 
output = frandsearchRL('sshrc_if')
[a b] = analyzeAttention(output)

hist(a,100)
xlim([0,1])
mean(a) = 0.6320
title(['Reinforcement Learner on ' sExperiment])
xlabel('Proportion of change after error')
ylabel('Number of subjects')  




5. We need the PresentedStims file which hasn't been saved from the workspace.



--[[CaitlynM | CaitlynM]] 08:14, 26 April 2011 (PDT)
* Here is the output for FRandSearch for our modeled experiments without the novel information bonus

[[images/SSHRC_IFRandFits.png‎]]
[[images/CLIFRandFits.png‎]]
[[images/Et3RandFits.png‎]]



--[[JordanB | JordanB]] 12:39, 5 April 2011 (PDT)
* Fitting has been implemented - running now. A few quickies came out at almost exactly .6 error bias.
* The random seeds are generating the same bimodal distribution as before - indicative of a successful porting
* Novel information was taken out of the model. The effect was to dramatically worsen the performance on most parameter sets but lowers the error bias to .56. 

[[images/Et3noNovel.jpg]]




DONE (for CLIF) |  Work on random seed parameters: Do we need novel information bonus? | Caitlyn McColeman}} [[CaitlynM | CaitlynM]] 12:35, 5 April 2011 (PDT)
* Lost some time by not using analyzeAttention.m so haven't run the other studies.
* Jordan talked me through fitting, analyzeAttention, etc.


--[[CaitlynM | CaitlynM]] 14:08, 29 March 2011 (PDT)
Sat down for our meeting today, minus James (who sent along some neat papers)
* Talked about new functions, updates to older functions. Calen generalized the model itself.
* Progress in random seeds and in fits: going to consolidate into one script for usability 
* Some new to-dos: playing about with random seed and fitting 


BACK BURNER | look over EZ reader  | MarkBlair}}
:::: | EZ reader also  | Calen Walshe}}

DONE |  generalization of the RLattN model to handle, variable numbers of features, categories.  | Caitlyn McColeman, Jordan, Calen Walshe}}

PROGRESS |  parameter selection via random seed and fminsearch  | Caitlyn McColeman, Jordan, Calen Walshe}} (to-dos broken down further; basic bits set up)


--[[MarkBlair | MarkBlair]] 04:19, 26 March 2011 (PDT)
I wrote the first part of the Search script FindBestRLattnFits. This script passes @RLattnFitValue to @fminsearch. 
@RLattnFitValue in turn calls @RLattn. Initial parameter values and (eventually) the experiment to be fit is supplied to FindBestRLattnFits, and passes to RLttnFitValue

I'm having SVN problems on my home computer, so I'll get up my bit soon. 

-- [[CaitlynM | CaitlynM]] 14:09, 25 March 2011 (PDT)
Some points from today's meeting:
* General changes to RLAttN structure, reflected in todos and model documentation
* Think about ways to simulate back propagation. Can we turn reinforcement values down/off for correct/incorrect trials to see similar results expected from a back propagation simulation?
* RLAttN needs to take category structures for all experiments (incl. two category experiments)


-- [[CaitlynM | CaitlynM]] 12:16, 16 March 2011 (PDT)
Calen, Jordan, Mark and I had our weekly meeting, and talked about the following:
* We're at the frand/fminsearch stage of the project. (Reflected in to dos)
* Through the next couple steps, we'll follow what was done for the ErrorDriven paper.
* Just to keep in the back of our minds - we're going to try to keep the number of parameters consistent between ALCOVE, RASHNL and RLAttN for the purposes of the Error Driven paper
* After getting our parameters and fits together, our next step is to see what we can use RLAttN for aside from error bias measures. For example: probability of fixating features in any given trial
* Reading models tend to talk about measures of interest to us (e.g. fixation duration, saccade programming, etc.). We'll consider this literature as we work through a framework for our findings.


--[[Jordanb | Jordanb]] 12:31, 15 March 2011 (PDT)

* Verified reinforcementValue.m - made it so that non-learners weren't being assigned 72 trials of 0 at the end.
* Overwrote RLattN.m with rlattnAction.m to clean things up.
* Generated the feedback removed error bias chart for ET3 (eb = 56%)

[[images/Et3-fb-removed.jpg]]


-- [[CaitlynM | CaitlynM]] 19:14, 11 March 2011 (PST)
RLAttN now runs through ET3 just like our human subjects did: with no feedback in the last 72 trials. A couple points, though: 
* It sucks. Accuracy is quite a bit lower with reinforcement of decisions = 0 in the last 72 trials
* Because we're modeling the human runs, non-learners received feedback for a full 200 trials. Learners receive feedback for trials 1-criterionPoint+24. For this reason it's a variable number of trials independent of whether or not the model reached criterion
* It doesn't look too error biased. 
* To do this, I created another function called reinforcementValue. This gives us a reinforcement for correct decision, incorrect decision and access cost on every trial. Also, this will allow use to look at CLIF and IF in the probabilistic feedback conditions because we can pull the feedback response right from the SQL tables.
* Another pair of eyes on these functions would be really great
* All of this happening in the file called RLAttNAction.m (which should probably just overwrite RLAttN.m if the changes are looking okay)


-- [[CaitlynM | CaitlynM]] 14:57, 11 March 2011 (PST)
Eyetrack3 will have to be reuploaded with the following changes:
* Remove crashers
* Ghost subjects (in one level but not another) fixed up 
Able to work around this with a subject exclusion line. Looks okay. [[CaitlynM | CaitlynM]] 19:14, 11 March 2011 (PST)


--[[CaitlynM | CaitlynM]] 20:59, 8 March 2011 (PST)

- Just ran through IF so we have a third example (N=22). Here's the hist:

[[images/IfErrorBias.png]]

--[[Jordanb | Jordanb]] 17:38, 8 March 2011 (PST)

 - SVN problems are all solved
 - Clif and ET3 have now both been modeled. Clif is has a 0.6356 average bias and Et3 0.6003. All error analysis scripts have left the error-bias scripts from Rashnl and Alcove completely in tact.
 - We remain unsure of how to plausibly model the lack of feedback from ET3, a la Caitlyn's 3 points made below.

[[images/ClifRL.jpg]]

[[images/Et3rl.jpg]]




-- [[CaitlynM | CaitlynM]] 15:43, 7 March 2011 (PST)
* A few considerations for ET3 stuff...
** There are unequal numbers in the experiment (N=46) and trial (N=49) levels . Whaaaa..? The suggestion from Kim and Bill is to reupload each level. 
** We'll be dealing with an unequal number of trials for most of the simulations. Is that going to be problematic? How are we going to think about cases where the human subject learned late (e.g. CP=177) and received ~250 trials, but RLAttN didn't learn at all even though it was given "extra trials". What about human subjects who were non-learners, where the experiment terminated at 200 (?) trials? Is it awkward if the model performs better here than in run with very few trials (due to an early CP)? ... Just thoughts.


--[[CaitlynM | CaitlynM]] 15:19, 7 March 2011 (PST)

DONE | Make the action selection update work on iMacs - there's some MATLAB version or PC vs. Mac disagreement happening | Caitlyn McColeman}}


--[[JordanB | JordanB]] 21:15, 1 March 2011 (PST)

Output is now being generated that can be analyzed with the old attentional learning scripts. The process definitely needs to be verified. The first output graph I got was this:

[[images/FirstTDErr.jpg]]

-- [[Jmacgreg | Jmacgreg]] 12:09, 01 March 2011 (PST)

Note that the model discussed in the Holroyd article [http://cslab.psyc.sfu.ca/wiki/index.php/RLattN#Holroyd_CB.2C_Coles_MG._.282002.29._The_neural_basis_of_human_error_processing:_reinforcement_learning.2C_dopamine.2C_and_the_error-related_negativity._Psychol_Rev._109.284.29.2C_pp._679-709. here] is subsequently referred to as the RL-ERN Theory in later literature by Holroyd himself, at least up until 2009.


-- [[CaitlynM | CaitlynM]] 23:20, 27 February 2011 (PST)

RLAttN can run CLIF, IF and eyetrack3. Please note that all of these changes below are saved to rlattncm. I didn't want to remove anything from where we had left RLAttN last week.


--[[CaitlynM | CaitlynM]]

It's now looping through subjects, and performing the task using the same stimuli order that a prespecified set of participants was presented with (and the stimuli's corresponding category membership). There's an action log output at the end of each subject's simulated run with fixation order and category response. This action log is all nested within a cell, which will hopefully work with the sort of info we need for our next steps. The formatting of the data is still wrong, but I think it can be tweaked to properly feed into whatever function is going to be used for an error bias measure, or fminsearch, etc.


--[[CaitlynM | CaitlynM]] 21:07, 24 February 2011 (PST)

Set up a couple of functions so we can get the actual stimulus values into RLAttN as they were presented to participants in a specified experiment. The functions are presentedStims.m,  and another function responseConversion.m (within presentedStims). 


-- [[CaitlynM | CaitlynM]] 00:16, 24 February 2011 (PST)

Minor change: Updated the action selection to use the built-in rand sample function. If it's no good we can change it back pretty quickly, but this fixes an error that popped up with the "softermax" probability. That error was that the cumulative sum strategy we had before would sometimes give an empty value for action, which of course is no good.

The randsample function uses a histogram to select values. At one point, it creates an "edge" value from the range of data fed into it. The edge value wouldn't always work because it wasn't always the special sort of function that MATLAB wanted to see. It needs monotonically decreasing values for edge, and if I'm right in thinking about this I can sort edge into order so that the vector contains monotonically decreasing values without influencing action selection. I'm going to follow up on this.


----[[MarkBlair | MarkBlair]] 14:26, 22 February 2011 (PST)
Calen, Jordan and I fixed the model, it seems. There was a bug in the application of the novelFixationBonus.Also Calen suggested a better value for apha.  We had it at .1, but .75-.8 works much, much better. Ironically, the novelFixationBonus doesn't seem necessary (at least for accuracy) once the alpha is set properly. Progress! 


DONE | Make model spit out fixation orders for each trial | Jordan, Caitlyn McColeman}
* fixationOrderOutput done, but not sure of how to best format it (cells for now) [[CaitlynM | CaitlynM]] 17:47, 22 February 2011 (PST)
* Currently updating it to make it a general action log... It'll record trial number, actions, and trial accuracy in a cell array.
[[CaitlynM | CaitlynM]] 12:38, 24 February 2011 (PST)


DONE | Create UI | Jordan, Calen Walshe}}


Met with group (including James). Model seems to be working pretty we

--[[JordanB | JordanB]] 15:23, 26 January 2011 (PST)

Spent some time organizing the wiki. Changed the name of GradReadingGroup to RLattN and interlinked the pages.

--[[MarkBlair | MarkBlair]] 15:29, 19 November 2010 (PST) 

Worked on the code for the model.  I added the basic structure for running through an experiment and I added the states and other data structures. 

--[[MarkBlair | MarkBlair]] 15:29, 19 November 2010 (PST) 

We met yesterday for an hour to start coding the model. It will be an actor critic model of attentional learning in categorization.  The model will predict fixation orders and category responses.