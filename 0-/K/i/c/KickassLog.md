* Back to [[Kickass]]

[[KickassLitReview]]


--[[User:MarkBlair|MarkBlair]] 09:18, 11 October 2008 (PDT)

'''Stuff to do:'''
*Get Parallel computing working, ideally with all Macs on the network. 
*Find out if there is a way to use the 4 PCs stitting idle in the back of 7405 to help. We could run those 24/7 if needed.
*Clean up and comment existing code, implementing all recent changes thoroughly. 
**remove requirement for a transfer stimulus. 
**implement -1 coding to ignore stimuli completely. 
*Work out coding for derivative stopping method. 
*Write pseudo code for progressive filtering. 
*Continue collecting papers and start drafting manuscript.
**Look up the special issue on model selection in JMS 2005. 
*Plan out what will be necessary to "validate" the procedures ranking. Probably actually run some studies and use the best current methods for selecting the model. 

--[[User:MarkBlair|MarkBlair]] 07:26, 11 October 2008 (PDT)
* I had a new idea when sitting at home after the talk yesterday.   We could use a progressive filtering technique wherein   we use a series of criteria to reject unsuitable experiments, starting with relatively simple and computationally easy methods and moving toward more complicated methods as the  sample space decreases. 

*For example:
**filter one:  reject experiments with small differences in the average predictions of M1  and M2. Maybe do a genetic algorithm with a population size of 100 and keep the final generation.
**filter two:  reject the worst 90% using the pairwise combinations criterion. 
**filter three:  use some complicated  but very clever manifold distance calculation  to rank the final 10 experiments.

--[[User:MarkBlair|MarkBlair]] 07:26, 11 October 2008 (PDT)
*Gave an overview of the project to the Theory and Methods group in psychology yesterday. I thought it went pretty well.  I didn't get much in the way of specific suggestions, but everybody thought it was a clever idea and an interesting problem.  Mike (Maraun)  said he was interested in talking about the problem will more, perhaps next week.  Overall,  I am convinced that the idea has legs and think it would be smart to work hard at getting a sensible implementation pretty soon.

--[[User:Asif|Asif]] 11:35, 22 August 2008 (PDT)
* Uploaded [[Media: NewPdif.pdf| new pdif calculation and structure rank]]
* Discussed with Gordon the new pdif
* Need to speak with Mark about it

--[[User:GordonPang|GordonPang]] 13:00, 19 August 2008 (PDT)
* We have realized that our Pdif was not measuring what we need to accurately gauge the difference between two models, so we came out with a new measure of Pdif. This measure calculates all the prediction of each model, and for each prediction of one model, find the shortest cityblock distance of the samples in model 2. If the sample in a structure falls below a specified threshold, then we would automatically reject the structure, we will call this the sample overlap. The pdif will be the mean of the smallest distance for each sample.

* Things to do
** Make the overlap rejection optional
** Create a new sampling method that samples through the space evenly.
** Run the GA on the Macs using distributed processing


--[[User:GordonPang|GordonPang]] 15:32, 12 August 2008 (PDT)
* GA created using the GA toolbox in matlab. To run it yourself, run the optimization toolbox and have the solver selected to be GA. There is a screenshot in the main folder of the parameter values I've used.

--[[User:GordonPang|GordonPang]] 12:54, 30 July 2008 (PDT)
* New models are up and running. Now verifying correctness of models.

--[[User:GordonPang|GordonPang]] 13:52, 28 July 2008 (PDT)
* Mark suggested that instead of the average pdif, we find the minimum pdif, as suggested by the engineers at the conference. I feel this is a bad idea because I believe all the models have points in which they overlap, but I'll run a quick test to make sure.

--[[User:MikeWood|MikeWood]] 10:47, 16 July 2008 (PDT)
* Added [[Category structures with transfer]]. Will continue to add as more category structures are found (there don't seem to be many!)

--[[User:GordonPang|GordonPang]] 15:03, 15 July 2008 (PDT)
* Looked through some Engineering literature and found out that work like this have already been done in that field, dashing all chance of us becoming famous from the project in one swift blow.
* Now looking through said literature for their methods and practical work done thus far.

--[[User:GordonPang|GordonPang]] 13:47, 11 July 2008 (PDT)
* Created the FindN script, but it seems like there is a bug that is caused by some problem with the models themselves (for some structures, they throw out NaNs). Since I will be recreating the models to work with the new structures anyways, I've decided to not debug until that is done.

--[[User:GordonPang|GordonPang]] 13:41, 9 July 2008 (PDT)
* Might have figured out a structure for categorization. Need to talk to Mark about it
* More commenting of code.
* Looking into parfor and similar related functions for optimizing the Kickass program.

--[[User:MarkBlair|MarkBlair]] 08:45, 8 July 2008 (PDT)
* Copy and Pasted Gordon's cell variable output of all experiments - the table discussed below - into excel so that I could sort and look through it. Committed to SVN. 

--[[User:GordonPang|Gordon Pang]] 09:27, 5 July 2008 (PDT)
* The new measurements have increased the run time of the program by three times. Some of the old graphs took around 1 hour to produce. 
* Modified GeneratePdifExtremes script so that it shows the values of pdif(m1, m2), pdif(m1, m1), pdif(m2, m2)
* Current Agenda:
** Recommenting some scripts
** Analyze inner variation of both exemplar and prototype models.
** Create a folder structure to Kickass.
** Figure out ways to reduce run time, such as removing all logically equivalent structures.

--[[User:MarkBlair|MarkBlair]] 09:27, 5 July 2008 (PDT)
* Gordon Produced top and bottom 50 experiments for a 3d 2c w/trans experiments. I'm increasingly convinced that we should use both inner variability terms. I wonder what the effect of increasing the weight of the difference term would be. I'd like to see the same graphs except with the m1m2, m1m1, and m2m2 terms separated. 

--[[User:MarkBlair|MarkBlair]] 10:43, 3 July 2008 (PDT)
*Fil said the derivative should go to zero. He also had no idea how big the range should be when calculating the derivative. He never bought the book for his class. I guess we'll have to look it up. 


--[[User:GordonPang|Gordon Pang]] 2 Jul 2008
* Had Kickass Meeting. Results:
* To calculate our N for model comparison we would find an interval where the max average slope is less than 0.01 (at the moment we would be using 10). The end of this interval would be our N. The tradeoff would be that this would not give us an exact error number. This strategy is not costly at all. 
* We have come up with two ways to calculate our 'true pdif'.
        1. pdif(M1, M2) – max{pdif(M1, M1), pdif(M2, M2)} 
        2. pdif(M1, M2) – (pdif(M1, M1) + pdif(M2, M2))
* We decided that it would make more sense to use the second analysis for our 'true pdif'. This assumes that the inner variation of each model stacks on top of each other.
* One thing we do not know is the standard stopping criterion for a convergence test. Need to ask Fil for that.
* The following is a list of things we should do:
** For Specific Dimensions:
*** Compute Pdif
**** Find optimal N trials per experiment
**** Good pdif statistic
**** Stoping Criterion
*** Search through all experiments for the best pdif
**** Appropriate output statistics
** General Dimension
*** Genetic algorithmns
**** What is the best structural representation?

* Code related:
** Values to store while running our scripts:
*** Search
**** Experiment structure
**** Pdif(M1, M2)
**** Pdif(M1, M1)
**** Pdif(M2, M2)
**** Stat1, stat2
**** Row # /total (percentile of the experiment in the space)
**** Best N
*** Compute Pdif
**** W1, W2
**** Pdif
*** Compute N
**** Stopping crit.
**** Deriv. Interval.
**** Average Deriv.


--[[User:GordonPang|Gordon Pang]] 30 Jun 2008
* Scraped the current analysis on finding the best N due to some problems. Will need to meet with Asif to talk about next step in this direction
* Created a couple of minor scripts to help out in future coding.
* Optimized a couple of scripts and improved general structure and commenting.
* Found the top 10 pdifs, and will check how each of these structures compare with its internal validity.
* Small statistics:
** Using the profiler, 	TrasferTask.m at 100 generation per experiment took 651.354 s

--[[User:Asif|Asif Zaman]] 29 Jun 2008
* Met with prof to discuss current problems
** Stopping criterion can be derivative --> 0
** Research Monte-Carlo stopping criterion methods
** Email statistics prof for some advice/help on Inner Var
** Results are both relevant and interesting
** Compute all three stats & ask Mark which is most logical

--[[User:Asif|Asif Zaman]] 8 Jun 2008
* Compute graphs for 2D & 3D case
* Distribution of Mean Std Error for each Transfer (save top 5)
* Use recursive method for computations
* Sample mean at N trials, True mean at 4*N trials
* All graphs use the sample mean/error
* Distribution using box plot or (dot plot + mean diamond)

--[[User:GordonPang|Gordon Pang]] 6 Jun 2008
* Met with Asif. Need the following graphs:
** Distribution of Mean for each Transfer (save top 5) (done except the save top 5)
** Distribution of Error for each Transfer (save top 5) (done except the save top 5)
** Valid Experiments Table for number of dimensions/categories


--[[User:GordonPang|Gordon Pang]] 4 Jun 2008
* Created new graphs
** Mean versus # of Transfers    (bar)
** StdDev versus # of Transfers  (bar)
* Turned in graph to Asif to be analyzed.


--[[User:GordonPang|Gordon Pang]] 3 Jun 2008
* Examined the mean, variance, and standard error of our pdiffs. So far, the pdiff of two different models are reliably higher than the pdiff of two of the same model. We are hoping that stays consistent across all experiments. 
* Convergence and mean follows 1/sqrt(n). We get good estimates at 400 samples (Given the experiment we used first) of different model weight values
* Questions
** Will it be 400 samples for different experiments? Different possible experiment spaces that is different in number of dimensions, features and categories?
** What is the best pdif given what we know about the means, and variability of the weights

--[[User:GordonPang|Gordon Pang]] 22 May 2008 
*Convergence test done.

--[[User:GordonPang|Gordon Pang]] 21 May 2008 
* After a long hiatus, work as resumed on kickass
* Started work on the convergence test.

--[[User:MarkBlair|Mark Blair]] 10:16, 15 March 2008 (PDT)
====Current Objectives:====
* Getting better at remembering to log our work.
* Verifying the accuracy of the coding of the models.
* Creating a genetic code for the different possible experiments, such that they can be easily bred.
* Determining statistics for output
* Quantifying convergence rate of pDif function
*[[Media: battleplan.pdf| Current Battleplan]]

[[Media: Model_Description.pdf| Mathematical Description of Models]]

[[Media: Pseudocode.pdf| Pseudocode of Algorithm]]


'''April 7th '''- ''Asif Zaman''
*Wrote outline of required analysis

'''March 26th''' - ''Asif Zaman''
*Completed small cases by hand (matches the code!)
*Wrote pseudocode of algorithm

'''March 7th''' - ''Gordon Pang''

Official opening of the Kickass Log!
Things we have so far:
*Exemplar Model
*Prototype Model
*Basic PDIF calculator
*Pseudocode of Algorithm outlined