This script closes a mysql connection only if the script it was located in opened one (using MaybeOpenMySQL) previously.  

Recommended usage:


connectionStatus = MaybeOpenMySQL
***code goes here***
MaybeCloseMySQL(connectionStatus)

In situations where scripts call other scripts, and any number of these scripts may make mysql calls, if the call is made to MaybeOpenMySQL at the beginning of each script, and the call is made to MaybeCloseMySQL at the end of each script, this will save a significant amount of time.  It is also recommended to use mysqlcheck instead of mysql.