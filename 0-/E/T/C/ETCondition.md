* Back to [[EyeTrackAnalysis]]

This script, given the value of the 'CorrectRegion' column in the .gazedata files for EyeTrack data (i.e. the column that describes the condition the subject was in), tells you what dimensional relevance each stimulus feature was assigned for that subject.

== Required Components ==
None.

== Usage ==
 [DimTL DimTR DimBot] = ETCondition(CorrectRegion)
* CorrectRegion: the value from either the .gazedata files or the master data tables within SQL from the 'CorrectRegion' column.

Outputs a 1x3 vector containing values from 1 to 3, describing what the dimensional relevance of the top-left, top-right and bottom stimulus features were for the subject with the specified CorrectRegion value.

== Algorithm ==
The logic here is very simple: it extracts the values of each digit in the CorrectRegion number and uses this number to assign dimensional relevance. Very easy, it's just a pain copying-pasting this into each analysis script.

== Future Improvements ==
No ideas yet.