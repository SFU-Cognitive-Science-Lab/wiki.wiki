= Description =
Gnarly is a collection of modules that streamlines the analysis of Eyetracking data. It can perform analyses on time series of data, and is particularly useful for averaging across multiple subjects when each subjects' time series may be of a different lengths. The motivation behind Gnarly was to create a set of scripts that can be used to analyze any eyetracking experiments without having to write new scripts for each analysis. Also, since everyone is using the same set of scripts, there will be no confusion about where data comes from.

= How to Run =

Gnarly is called in MATLAB. It is called the following way:

[data binned] = '''Gnarls(experiment, SubjectSelector, subjectSelectorArgs, TrialSelector, trialSelectorArgs, DataExtractor, dataExtractorArgs, SubjectExcluder, subjectExcluderArgs, Binner, binnerArgs)'''

[[VisualGnarlyTutorial|A sample visual gnarly call]]

[[GnarlyCallProcedure|A step to step guide on how to Command-linely Gnarl]]

* '''experiment''' is a String that indicates which experiment to analyze. For example, if you wish to analyze eyetrack3, this parameter would be 'Eyetrack3'.

* '''SubjectSelector''' is a function that returns a list of subjects you want Gnarly to analyze.  This is a Gnarly module, which means there are several different SubjectSelectors to choose from and new ones can be coded as required.

* '''subjectSelectorArgs''' is a cell array that contains additional arguments required by the SubjectSelector.

* '''TrialSelector''' is a function that is called once per subject and returns a list of trial ranges of interest. This is one of the Gnarly modules. The formatting of the ouput matrix of trial ranges is described below.

* '''trialSelectorArgs''' is a cell array that contains additional arguments required by the TrialSelector

* '''DataExtractor''' is a function that, given the list of subjects from SubjectSelector and their trials from TrialSelector, extracts the relevant data.  This is another Gnarly module; each DataExtractor extracts a different type of data (for example pupil width, optimization to relevant dimensions, etc.).

* '''dataExtractorArgs''' is a cell array that contains additional arguments required by the DataExtractor

* '''SubjectExcluder''' is a function that tells the program which data to exclude. It returns a boolean.

* '''subjectExcluderArgs''' is a cell array that contains additional arguments required by the SubjectExcluder.

* '''Binner''' is a function that receives all the data and combines them into one data set.  This is the final Gnarly module.

An example call would be '''[data binned] = Gnarls('Eyetrack2', @SelectLearnerSubjects, {}, @SelectCP, {1}, @PhaseFixationstoAoIExtractor, {4, [1 2 3]}, @ExcludeNone, {}, @BintoLowest, {})'''. What this does is select all learner subjects from eyetrack 2, and extract all the fixations to areas of interest during correct and incorrect trials precriterion.

= How it Works =
The Gnarly function takes in multiple functions and function arguments, and outputs the data that results. The procedure goes like this:
First, gnarly gets all the subjects required using the SubjectSelector function. The array of subjects is then passed to an internal script DataAccumulator which, for each subject in the subject array, calls the trial selector, and then the data extractor based on those trials. This is run through SubjectExcluder, which excludes all data from subjects who do not meet a specified criterion, such as too many validity errors in the gaze data. This data is collected in a 2xN cell, where the first column contains the subject number and the second column is the actual data collected for each subject. It is then passed into the binner, which returns a matrix of data.

The program combines several modules to analyze data. 

= Flowchart of Program =
[[images/GnarlyFlowchart.jpg]]

== SubjectSelector Module ==
The SubjectSelector module selects all the subjects that need to be analyzed and returns an array of all those subjects. For example, SelectAllLearners returns all the learners in an Eyetrack experiment, and if those learners happen to be 1010 and 1035, then the module would return [1010 1035]. This module may take optional parameters.

Set Input 
*SQLfile: the name of the experiment

Set Output
*A vector of subject numbers.

Current SubjectSelector Modules:
*'''SelectLearnerSubjects(experiment)'''
**Selects all the learner subjects within an experiment
*'''SelectNonLearnerSubjects(experiment)'''
**Selects all the non learners within an experiment
*'''SelectAllSubjects(experiment)'''
**Selects all the subjects who didn't crash.

== TrialSelector Module ==
The TrialSelector module selects all the trials specified by some criterion and returns an Nx2 matrix that represents those trials. Each row of the matrix represents a range of trials. For example, [2 6; 8 8; 10 23] represents the trials 2-6, 8, and 10-23. This module may take optional parameters.

Set Input
*experiment: the name of the experiment
*subject: the subject number

Set Output
*a n*2 matrix that specifies a range of trials to look at. Each row will indicate a range of trials. For example, the trialSelection [1 5; 9 11; 13 13] indicates the trials 1-5, 9-11, 13.



Current Trial Selector Modules:
*'''SelectRange(experiment, subject, min, max)'''
**Selects all trials within a specified range min to max
*'''SelectCP(experiment, subject, prepost)'''
**Selects all the trials before or after CP
**PrePost is a number indicating whether the user wants to investigate pre (1) or post (2) learning criterion trials
*'''SelectLP(experiment, subject, category, prepost)'''
**Selects all the trials for a specified category before learning point for that category is reached
**category is the category of a specific LP
**PrePost is a number indicating whether the user wants to investigate pre (1) or post (2) learning point  trials
*'''SelectAllLPs(experiment, subject, prepost)'''
**Selects all pre - or - post LP trials from all categories for the specified subject.
**PrePost is a number indicating whether the user wants to investigate pre (1) or post (2) learning criterion trials

== DataExtractor Module ==
The DataExtractor takes data from the TrialSelector and a subject number, and makes the necessary SQL calls to retrieve the data required, and then returns it. This module may take in optional parameters.

Set Input:
* experimentName: The name of the experiment in a form of a String
* subject: an integer that indicates the subject number
* trialSelection: a n*2 matrix that specifies a range of trials to look at. Each row will indicate a range of trials. For example, the trialSelection [1 5; 9 11; 13 13] indicates the trials 1-5, 9-11, 13.

Set Output:
* a vector or matrix of integers.


Current DataExtractor Modules
*'''TotalDurationExtractor(experimentName, subject, trialSelection, phase)'''
**Gets all the total accumulated duration of the trials selected
**Phase is the phase of the experiment to extract data from
*'''AOIExtractor(experimentName, subject, trialSelection, phase)'''
**Returns an Nx2 matrix, where the first colomn represents duration of fixation to a trial if it's correct, and the second column represents incorrect.
**Phase is the phase of the experiment to extract data from
*'''OptimizationExtractor(experimentName, subject, trialSelection, phase, AOIs)'''
**This function outputs a vector indicating a participant's degree of optimization on the specified phase of every trial in trialSelection.

== Subject Excluder Module ==
The subject excluder module tells the program which data should be excluded from the final result. It takes in the data from a particular subject, and if it doesn't meet the specified criterion, then it will return 1 to tell Gnarly to exclude that data from the final result. This script may have optional parameters.

Set Input:
*data: a vector of numbers

Set Output:
*an integer value of 1 if the data needs to be excluded and an integer value of 0 if its data is fine.

Current Subject Excluder Modules
*'''ExcludeNone(data)'''
**Indicates to the program that none of the data should be excluded
*'''ExcludeNans(data)'''
**Indicates to the program that any data with all Nans should be excluded
*'''ExcludeLength(data, checklength, lessOrMore)'''
**Exclude 
** excludes all data that is checklength or lower if lessOrMore = 1.
** excludes all data that is checklength or higher if lessOrMore = 2.

== Binner Module ==
The binner module takes the data of all subjects from DataExtractor and combines them. It outputs a matrix or an array that can then be graphed. The input of the binner module is an n*2 cell, where the first column contains the subject numbers. The first column is unused except for debugging purposes. The second column contains a vector of data in each of its rows. The binner works on those data. This script may have optional parameters.

Set Input
* input: n*2 matrix. First column is subject number and used for debugging purposes. Second is vectors of data. An example input would be: 
{100 [4, 2, 4, 5]; 101 [2, 3, 4 ,5, 2]; 102 [3, 5]}

Set Output
* a matrix or vector of data that can be easily graphed using MATLAB's graphing functions.


Current Binner Modules
*'''BintoLowest(input)'''
**The function will return a vector. The vector will be length of the least number of trials that any subject had. Each trial vector passed in will be interpolated to contain no more than this least number of trials. 
*'''NoBin(input)'''
**Takes in data and returns the same data. Used as the binning module when nothing is to be done to the data
*'''BinTo(input, binNumber)'''
**Bins all the data to a specifed size. If some of the data is less than the binNumber, then the data is extrapolated.