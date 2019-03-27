## Collecting and analyzing data in organized levels 

In data collection and analysis, we can see the experiment in three levels: the Experiment Level, the Trial Level, and the Fixation Level. During data collection (but usually not analysis), a Gaze Level is also involved. The new SQLImport and new Gnarly requires that the experiment data on SQL has the following tables.

### ExpLvl table
Conceptually, an experiment level table contains things that are constant throughout an experiment for any subject.

In simple words, an experiment level table is a spreadsheet for the condition that every subject was in.

You can also put other data in this table, provided that they are not related to any specific trial (e.g. whether subjects are wearing glasses or contacts, subjects' total eyetrack error).

   1. Subject     |   Condition	|	Working Memory Score |	Total Eyetrack Errors
   2. 1000		Control		        50			45
   3. 1001		Experimental	        62			70
   4. 1002		Control		        73			90
   5. 1003		Experimental	        54			12
   6. ...

### TrialLvl table
Conceptually, a trial level table contains things that are constant throughout any single trial for an experiment, but change from trial to trial.

In simple words, it is a spreadsheet that contains every subjects' performance in every single trial.

**Example**
1. Subject	Trial	Stimulus	Response	CorrectResponse	Accuracy
1.  1000		1	34		A		B		0
1.  1000		2	12		C		C		1
1.  1000		3	58		D		A		0
1.  1000		4	34		B		A		0
1.  1000		5	3		A		A		1
1.  1000		6	47		C		C		1
1.  ...
1.  1001		1	34		C		D		0
1.  1001		2	39		D		A		0
1.  1001		3	69		B		B		1
1.  ...
1.  1002		1	52		C		C		1
1.  ...

--[[User:CaitlynM|CaitlynM]] ([[User talk:CaitlynM|talk]]) 10:23, 3 April 2013 (PDT)
* Each trial is broken down into phases, reflected in the subsequent tables. 
* Phase 1 is the fixation cross
* Phase 2 is the presentation of the stimulus. 
* Phase 3 In older experiments, there was a phase 3, the start of which is immediately following the participants' key press to say "I'm ready to make a category choice" and the end of which is when the participant actually makes a category response. In newer experiments, the response buttons are on the screen the entire time that the stimulus is up, and so there is no phase three. 
* Phase 4 is the feedback phase, in most experiments this means that the correct answer, the participants' response and the stimulus is on the screen. 


### FixLvl table
A table that contains information about subjects' fixations throughout the experiment.

A FixLvl table is a product from running the fixation identification script (currently part of the SQLImportFix) on the GazeLvl. A GazeLvl table is simply the collection of all .gazedata files produced by the Tobii-Eprime interface.

To produce the FixLvl Table, upload the .gazedata file into SQL using SQLImportGaze, then, run SQLImportFix.

Subject numbers and trial numbers must be present, because they are the indices through which we get access to the specific fixations we need.

**Example**
1.  Subject	Trial		X	Y	Duration	AOI	funcRel
1.  1000		1		100	300	200		2	1
1.  1000		1		200	600	400		1	3
1.  1000		1		300	400	100		0	0
1.  1000		1		...
1.  ...
1.  1000		2		...
1.  1000		2		...
1.  ...
1.  1001		1		...
1.  1001		1		...
1.  1001		1		...
1.  1001		1		...


AOI (the physical location on screen the subject looked that with a fixation) and funcRel (functional relevance, what that physical location is in terms of the category structure, for example, 1 can represent the most diagnostic location while 3 represents the least diagnostic location, etc.) is usually added to the data during data analysis. For data collection, we only need to record the fixation location and duration.

= Tips on using Eprime for data collection in organized levels =
Coming Soon