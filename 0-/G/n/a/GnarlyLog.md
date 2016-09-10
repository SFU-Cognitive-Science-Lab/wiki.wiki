* Back to [[EyeTrack]]

--[[User:KimMeier|KimMeier]] 08:22, 26 November 2010 (PST) Yesterday I did what is described below. I sent out an email about it, here it is for the log.

We have a new trial selector called SelectTrials. This trial selector will function much like the subject selector SelectSubjects, and will replace a number of currently-used selectors:

- SelectAllTrials
- SelectCP
- SelectErrorType
- SelectLast
- SelectOP
- SelectRange
- SelectRangeAccuracySpecific
- SelectRangeCatSpecific

It will not replace the remaining more specialized extractors right now, but may in the future. Sometime in January I'll move the above trial selectors into the "old" folder.

But Kim, how does it work? Well, I'm glad you asked. You can specify any number of inputs, really. Simply calling "@SelectTrials, {}" in your gnarly code will get you all trials. There are also a number of varargins available, and they are neither order-sensitive nor case-sensitive. They essentially build up to make your sql call string. Here are your options:

- Category (any number of categories)
- Accuracy
- ErrorType
- Range (you can specify a ton of stuff: min and max, pre and post cp, an experiment stage, last #, etc)
- ValidGaze (only trials where no more than 25% of gaze points were lost)
- UserSpecified (anything at all you want to add to the call!)

See code comments for specific usage. Here's an example: do you want only A1/A2 trials that a subject got wrong within the last 50 trials, and only the clean valid gaze trials? Use: @SelectTrials, {'Category', {'A1', 'A2'}, 'Accuracy', 0, 'Range', {'last', 50}, 'ValidGaze', 2}

If you have something new/weird/odd in your TrialLvl column that you added all by yourself and you want to get only the trials you flagged in this column, you can use SelectTrials to get at them. Pretend you marked off your favorite trials with a 0 or 1 in a TrialLvl column, and you want the trials flagged with a 1. Then you could use: @SelectTrials, {'UserSpecified', 'MyFavoriteTrials = 1'}. You can even get the pre-cp trials that were flagged by using @SelectTrials, {'UserSpecified', 'MyFavoriteTrials = 1', 'Range', {'CP', 'pre'}}.


--[[User:KimMeier|KimMeier]] 07:35, 24 November 2010 (PST) After taking a closer look at the plan below, it's actually not as simple as editing the excluder (since it keeps or chucks an entire subject, and we want to clean trial lists up). Here's a solution from Marcus, which I will implement:

* What if we adopt a hard policy of only allowing varargins which are specified in the form {'name', argument}, like you do when you use a plot command or whatever. Then each trial selector could include a call to a shared list of varargin definitions (e.g. accuracy, rt cutoffs, this gaze point thing, whatever), and if there were any that were really specific you could include those definitions in the specific trial selector.  It would be better programming policy, at any rate, although it would be a non-trivial amount of work. [Editor's note: it's not as much work as it seems like it would be]


--[[User:KimMeier|KimMeier]] 13:44, 23 November 2010 (PST) HELLO GNARLY LOG!! It's so nice to see you!!!!

Here's the issue: we'd like to be able to exclude trials on which more than 25% of gaze points are dropped sometimes, but not always. One solution would be to edit ALL trial selectors to include a varargin option that would deal with this (we have ~15+ selectors, though not all are used often, some already have varargin options, some don't, and of the ones that do sometimes they are strings, sometimes not, etc..) 

I would prefer a component that can be activated in order to exclude specific trials: specifically, trials flagged under the "ExcludeP2" column on SVN (or P4 if that's what the user wants). Gordon has suggested moving/altering the subject excluder component since we don't often use it. (That's the one that is usually ExcludeNone, but occasionally ExcludeSubjects.) Caitlyn and I have determined that it would be easy enough to exclude specific subject numbers from analysis by adding an option in the SelectSubjects script to deal with this. The other options in the ExcludeSubjects script allow for exclusion based on an accuracy criterion, or a minimum gaze collected criterion (which we deal with already during upload). The whole idea of the ExcludeSubjects script, I think, is to make it possible to exclude subjects from analyses after data extraction, but I don't think it is necessarily necessary -- if a user wants to exclude a subject based on accuracy they can probably work this into their script after doing the call (or based on a call right before gnarly, and using the subject numbers to exclude during SelectSubjects - a bit complicated I guess but I don't think it happens often in the first place). 


[[User:Marcus|Marcus]] 17:08, 9 September 2009 (PDT)
Meeting with Marcus, Bill, Gordon.

Proposed changes to Gnarly:

1. Replace binner with formatter.  Formatter allows for varargout, and binners will now be small and super-generic.  

2. Create those generic binners that can be called by the formatter (or any script) - not part of the shell script at all.  Maybe also set a convention as to whether data extractor output should have trials going vertically or horizontally.

3. Add the capability to use any sql server (including offline - i.e. local computer).  The server currently in use should be stored in a text file that mysqlcheck accesses, and eventually there should be a way of storing commonly-used servers and getting at them from the gnarly GUI.

4. Eliminate the need for mysqlcheckclr.  Somehow check the date modified of the online table so that locally stored calls are not out of date.

5. (Low priority.)  Maybe allow for long calls to be stored (right now they aren't because of filename limits).  Text file with codes for long filenames?





'''June 11, 2009, Bill'''
Revising Gnarly:
1. Turn it into tri-level structure
2. Change Gnarly range format (Maybe)
3. Fix column names on SQL
4. Comment, improve, verify

Current work on progress: OptimizationExtractor (Marcus, Bill)

[[GnarlyDocumentation]]

'''June 24, 2008, Gordon Pang'''
* Fixed up some old optimization script for readability and usability. This added a new script called OptimizationByIgnoringExtractor, which  outputs the proportion of irrevelent fixations ignored for a specific trial range.

'''June 06, 2008, Marcus Watson'''
Added the scripts MaybeOpenMySQL and MaybeCloseMySQl, which open and close mysql only if necessary.  Changed all the scripts in Gnarly which use mysql to use them.

'''June 05, 2008, Gordon Pang'''
* Edited and cleaned up Gnarly. Gnarly can now take in arguements for the subject selector and the binner modes. Made several lines in the code into a new script, namely args2str.m. Code is generally cleaner and easier to read. 
* The following Scripts were added:
** cell2str.m
** args2str.m
** binto.m
*Added spiffy new graphic to log. Shows how the program flows. Check it out!
'''May 30, 2008, Marcus Watson'''
*Been thinking about some other modifications to gnarly.  One would be a binner that bins to a specific number of bins.  If the number is lower than the lowest number of trials among all subjects, it just works like a regular binner.  If it the number is higher, then it will have to interpolate data, and maybe add a warning.  We should look up how to do this.
*Made some bug fixes to OptimizationExtractor (thanks Gordon!).  Still at least one seems to remain - the optimization for ET2 is WAY too low, but the optimization for ET3 looks good.  Great, in fact.
*Other random problems: 
**using gnarly with SelectAllLPs for ET3 and looking at post-LP trials results in the data being binned into around 50 bins, but by definition it cannot be lower than 96 and should be significantly higher - for ET2 it is.
**there is one subject (can't remember if it is ET3 or ET2 and can't check it right now because I can't figure out how to run gnarly after subjectExcluder was added) who is reported as having more than 100 post-criterion trials.  This is impossible - unless he has extra data, which leads me to suspect he is the subject we removed from the SQL database (see the ET3 log).  Since those databases were recently wiped and reinstalled twice, this is eminently possible...

'''May 30, 2008, Gordon Pang'''
*Edited Gnarly to include a way to specify exclusions. Following scripts added: ExcludeNone.m, ExcludeNan.m, ExcludeLength.m. See documentation for more details.
'''
May 28, 2008, Marcus Watson'''
*Hurt by Gordon's anger.  Added OptimizationExtractor & SelectAllLPs.

'''May 27, 2008, Gordon Pang'''
* Angry that Marcus havn't put anything into the log yet.

'''May 22, 2008, Gordon Pang'''
* Created nobin script, which returns data unmodified
* Created totalFixationDurationExtractor script, which gets the total duration to fixations

'''May 14, 2008, Gordon Pang'''
* Created binit script for the binning function

'''May 13, 2008, Gordon Pang'''
* Created Data Accumulator function to accumulate data from each subject
* Created AOIExtractor function for the DataExtractor function
* Created Gnarls script, the main script which calls the other functions

'''May 12, 2008, Gordon Pang'''
* Created MultipleDataExtractor for the DataExtractor function
* Had meeting on the code structure