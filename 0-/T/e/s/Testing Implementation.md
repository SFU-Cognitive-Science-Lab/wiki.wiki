'''Analysis Scripts'''
*First	
**Create a set of dummy data to be put into SQL. This includes a dummy experiment, fixation, gaze, and trial tables. This data must be generated in such a way that we could easily calculate any sort of analysis without the use of a script.
**The SQL import script needs to be tested for accuracy. This can be done by uploading dummy data using the import script and see if it is uploaded correctly. Things to be tested are boundary conditions and the handling of odd numbers such as NaNs. What is uploaded is then checked for correctness
*Second
**Important scripts will have test methods written out for them. This test method will return the expected result (which would be specified by the user) and the actual results.
**A master test file needs to be written. It will call all the test cases in each of the scripts. If the actual results and the expected results do not match, then a note of it will be made in the output, saying exactly which script and which test had a problem.
*Third	
**Test the current scripts thoroughly, using the new testing procedure, then create a branch off SVN. This will be our sandbox branch.
'''Experiment Scripts'''
*Create a set of guidelines for testing experiment scripts. Example guidelines could include:
**Number of trials generated in the data must be the same as number of trials ran
**Data must correspond to the right trial
**Any selection the subject makes must reflect correctly in the data
**Experiment must be able to run without crashing 5 beta tests in a row.
**Ect…


'''List of Important Scripts'''
*projects/gnarly/Gnarls.m
*projects/gnarly/DataAccumulator.m
*library/SQLaids/mysqlcheck.m
*library/sqlaids/MaybeOpenMySQL.m
*library/sqlaids/MaybeCloseMySQL.m