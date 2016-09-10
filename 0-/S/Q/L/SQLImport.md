The SQL Eye-Tracking Import and Analysis Tool is a collection of small programs, classes and a database that are all inter-connected to ease the work of anyone programming analysis scripts in MATLAB.

== Motivation ==

The result of having many different people code analysis programs, each one using a different dataset as a basis for the analysis was nothing short of chaos. What became obvious was the need for two main changes to be incorporated into the analysis method:
# A central storage for the experiment data that multiple programmers can refer to, and can be confident that the data everyone is using is consistent.
# A simpler method of extracting 'basic' data and not having to code many different helper functions within MATLAB to do so.
Both of these changes are addressed by a database, specifically an SQL database.

== Description ==
The entire tool is composed of a [http://www.mysql.com MySQL] database, bundled ''mysqlimport'' command-line tool and a fixation identification algorithm. It exists as a couple of scripts - SQLImport.m and SQLconfig.m.
The tool works by first importing the raw, tab-delimited data stored inside data files into the database as a single table. Optionally, data from this table is queried and run through a modified dispersion and duration threshold fixation identification algorithm. This list of identified fixations is then stored as an SQL table as well.

== Usage ==
There are two main steps to running this tool.

=== Setting Configuration Parameters ===
First you need to set some variables within the SQLconfig.m script. There are four variables you need to set:
# durationThreshold: a number that specifies the minimum duration for fixations. Most literature uses values between 100 and 150 ms, but we've been using 75 ms for a while now.
# dispersionThreshold: a number that specifies the radius of a fixation in pixels. This is dependent on a number of things: distance between subject's eyes and the screen, the visual acuity angle (our measurements use 2 degrees) and the experiment resolution. (For details see below)
# additionalColumns: a cell array containing the name of the columns that you want included in the fixation table. These at the very least should contain Subject and Trial/TrialID columns.
# fixationBoundaries: a cell array containing the name of the columns that define hard fixation boundaries. To understand this part of the configuration, you need to know that during fixation identification consecutive gaze points are clustered into fixations. Value changes in the columns specified in this variable between two consecutive rows signify, essentially, a screen difference in the trial for the subject and forces the fixation identification algorithm to stop further gaze point clustering upon value changes in the specified columns. Regular values in this variable include the Subject, Trial and within-trial Phase columns.

[[DispersionCalculation]]

=== Running the Tool ===
Once you have configured the variables properly, simply run the tool from the MATLAB command line like this:
 SQLImport('file-extension',fixOrNot,pre-headerLines)
* 'file-extension': a string specifying the extension of the data files. Example values include 'txt' or 'gazedata'.
* fixOrNot: a value of 0 or 1 specifying whether the fixation identification algorithm should be run on the data being imported. Should always be 1 if dealing with eye-tracker data, otherwise you can skip identifying fixations by specifying a 0 here.
* pre-headerLines: the number of lines in each of the data files that precede the column header line.
The script will ask you for the absolute path to the .gazedata files. Enter that in and press enter. The script should do the rest.

'''PLEASE NOTE:''' The account that you are logged in as ''must'' have permissions to the directory that you are keeping the .gazedata files in (i.e. the directory that you enter into SQLImport when it asks you for the path to the data files). The script renames the .gazedata files and creates new files in this directory so write permissions need to be set properly.


--[[User:CaitlynM|CaitlynM]] 15:06, 7 June 2012 (PDT)
* This page is out of date, but I should note that Betty, Bill and I ran across a problem where the '''fixation boundaries''' were never being hit. To my knowledge, all experiments contain fixations that are just stupid long (e.g. a minute, an hour, etc). This is because of that fixation boundary problem. The sqlimportfixlvl.m function should break a fixation off between different trial phases, trial numbers or at very least at different subjects. This was never happening unless the actual eye tracking data allowed the fixation to break. This might be a very small problem for any analysis based on fixation data.

The problem has been corrected for any experiments uploaded after June 2012.

Also, Bill noted that the fixation upload script needlessly excluded the first line of data. Presumably, the first line exclusion was there because there were headers in our data once upon a time, but since my day here we've just been skipping the first line of the experiment. This problem has also been corrected. The script no longer skips any data.