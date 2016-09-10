how to Command-linely Gnarl (as opposed to Visually Gnarl)

==Copy the command line==
* Open Gnarls.m and copy the line the command line


[data binned] = Gnarls(experiment, SubjectSelector, subjectSelectorArgs, TrialSelector, trialSelectorArgs, DataExtractor, dataExtractorArgs, SubjectExcluder, subjectExcluderArgs, Binner, binnerArgs)

Read it like this:
[data binned] =
Gnarls(experiment,

SubjectSelector, subjectSelectorArgs,

TrialSelector, trialSelectorArgs,

DataExtractor, dataExtractorArgs,

SubjectExcluder, subjectExcluderArgs,

Binner, binnerArgs)

* "experiment" asks for the experiment name

* The rest of the inputs occur in pairs: the first instance in every pair asks for a function, the second instance in every pair asks for the arguments for that function.

==Fill in the inputs==

1. Replace the word 'experiment' in the command line with the name of the experiment to be analyzed.

2. For the rest of the inputs

* Open the folder containing all Gnarly m-Files.

* Go to the SubjectSelector folder.

* Find the function you want. For example, if you want to analyze all subjects, "SelectAllSubject.m" will do perfectly.

* Suppose you want to use SelectAllSubject.m, replace the word "SubjectSelector" in the command line with "@SelectAllSubject". The "@" symbol means that you are giving a function as the input.

* Now open SelectAllSubject.m. Take a look at the required input. Since there are no extra required inputs for that function, we replace the word "subjectSelectorArgs" in the command line with an empty cell "{}". Some other functions require extra inputs (For what inputs are "extra", look at the comments in the m-File.). In that case, put those inputs in the cell. For example, "SelectRange.m" requires "min" and "max" as an input, therefore if we are using "SelectRange.m" as our "TrialSelector", "trialSelectArgs" needs to be changed to "{1, 12}" if we want to look at trial one to twelve.

* Do the same for all the rest of the functions and inputs, following these steps
** Open the folder containing those functions
** Find the desired function
** Replace the corresponding function variable in the command line with the name of the desired function. Remember to put "@" at the beginning of the name
** Open the m-File to see whether, or what extra inputs are required
** Replace the corresponding input variable in the command line with a cell containing the required extra inputs. If there are no required extra inputs, simply replace that variable with an empty cell "{}"

==Make the call==
* When you have completed filling in all the inputs, press enter.