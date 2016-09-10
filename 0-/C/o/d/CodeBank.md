With the help of the SVN system in place, we are able to keep a bank of reusable and optimized source code that has been implemented in the lab. Let's do our best and document this code as we create it so that other people can use it!

== Code List and Documentation ==
An SVN is great for keeping tested, well-written and reusable code in one central location and it is easily accessible for everyone. However, this doesn't do much good if developers on a team don't know what the code does. Let's try to keep an up-to-date list of code that is kept in the SVN repositories and document it's use.
# '''Library'''
## [[ColumnsFromFile]] - Greg's code, please document.
## [[EndOfThisTuple]] - Greg's code, please document.
## [[FixToAOI]] - Given a table of fixations, this collection of scripts allows the user to define areas of interest and then assigns every fixation an area of interest.
## [[SQLAids]]
### [[mysqlcheck]] - Acts exactly like mysql, except saves all searches on the local hard drive (which significantly saves on time).
### [[MaybeOpenMySQL]] - Opens a mysql connection only if necessary.  It is recommended to place this at the beginning of any script that uses mysql or mysqlcheck, especially scripts which call other scripts that call mysql (such as Project Gnarly).
### [[MaybeCloseMySQL]] - Closes a mysql connection only if necessary.  It is recommended to place this at the end of any script that uses mysql or mysqlcheck.
## [[SQLHelper]] - Greg's code, please document.
## [[SQLconnectors]] - Interface between MySQL and MATLAB.
## [[SQLImport]] - Imports raw data into the MySQL database and then runs a fixation identification algorithm on this data.
## [[SelectFromFile]] - Greg's code, please document.
## [[WriteColumnsToFile]] - Greg's code, please document.
## [[CommaItUp]] - Fil's code, please document.
## '''Visualization'''
### [[MatrixLine]] - Greg's code, please document.
### [[TraceEye]] - Greg's code, please document.
### [[HeatMap]] - Given a table of fixations and a background image, this script will plot the fixations as 'heat' over the image specified to produce, what is called in eye-tracking circles, a heatmap.
### [[HeatMap_SpecificPhaseAndTrialRange]] - Calls HeatMap with fixations from a specific trial phase and specific range of trails.  Saves the result as an .eps file.
# '''Projects'''
## [[EyeTrackAnalysis|EyeTrack]] - All analysis scripts kept in the EyeTrack project repository are documented on the Blair Research page.
## [[Feedback1]] - All the scripts used to produce Watson & Blair 2008.  Documented on the Blair Research Feedback Page
## '''logiceye1'''