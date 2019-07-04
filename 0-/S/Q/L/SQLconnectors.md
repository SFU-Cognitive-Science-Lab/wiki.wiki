To be able to communicate with the SQL server and run queries on the data, a programmer needs to have the right SQL connector interface installed properly on his or her machine.

Connectors can be found here: https://github.com/Francois-Bergeron/matlab-mysql

== Description ==
The SQL connector itself is all original source code [http://www.mmf.utoronto.ca/resrchres/mysql/ created by Robert Almgren]. It is an interface between MATLAB and a MySQL database. It is written in C++ and hence ''must be compiled on different computer architectures''. It is very simple to install and use.


== PreCompiled ==

The files in these folders contain compiled interfaces to SQL for MATLAB. They are COMPUTER-SPECIFIC (i.e. compiled individually for different types of computers) so make sure you are using the correct one!

[[File:Mac-64Bit.zip]]

[[File:MacPro.zip]]

[[File:PowerMacG5.zip]]

[[File:Windows_7_64-Bit.zip]]

[[File:Windows_Vista_64-Bit.zip]]

Note: you still must install MySQL if you are using these (go to http://dev.mysql.com/downloads/mysql/)

== Installation ==
=== Download the Interface ===
The SQL connectors sit at this SVN link: svn://cslab.psyc.sfu.ca/Users/server/documents/SVN/library/SQLconnectors

There are two subdirectories: PowerMacG5 and IntelMac. '''Checkout the sub-directory here that matches the architecture of your computer'''. Generally, only Fil uses the server computer directly and it is the only PowerPC computer in the lab so if you're using any computer other than the server, checkout the IntelMac directory.

There should be three files in each subdirectory:
# mysql.m - This is the 'help' file that just documents how to use the interface. Has information regarding connecting to databases, establishing connections and running queries.
# mysql.mexmac OR mysql.mexmaci - The compiled binary for the interface. This is the file MATLAB actually uses to communicate with the MySQL database.
# mysql.cpp - The original source code. You don't need this file unless you need to compile it on a different type of computer.


FOR '''WINDOWS 64-BIT''' users:
The should be a Windows 64bit folder.
# libmysql.dll goes into /windows/system32
# mysql.mexw64 goes into matlab_home_dir/toolbox/local
# test with mysql('status');

Download these files onto your workstation and put them somewhere on your computer. See the next section for more details on this.

===Debug===

Very often, when you test with mysql('status'), the following error will occur

 ??? Invalid MEX-file '...':
 dlopen(..., 1): Library not loaded:
 /[target_directory]/[target_filename].dylib
   Referenced from: ...
   Reason: image not found

If you have installed MySQL, chances are the dylib file is actually on your computer. If you have not, go to http://dev.mysql.com/downloads/mysql/ and download it. The error is likely caused by the mex file not pointing to the right directory or right file name, because it was not compiled on your computer.

In this case, do the hokey-pokey:

Go to the terminal, find the dylib file and create a link using the following command:

 sudo ln -s /[source_directory]/[source_filename].dylib /[target_directory]/[target_filename].dylib

* [source_directory] is usually /usr/local/mysql-[version]/lib/, you can find the version by going to "cd /usr/local/" and type "ls". Go into the source directory and type "ls" to see which dylib files you have, and identify the [source_filename]/

* /[target_directory]/[target_filename].dylib is simply what Matlab shows you in the error message following "Library not loaded:"

* Note that [source_filename].dylib and [target_filename].dylib maybe different. For example, you might have to link a new "libmysqlclient.18.dylib" to "libmysqlclient.16.dylib". In any case, just find the file with the name closest to what Matlab asks for (note: "libmysqlclient.18.dylib" won't work as "libmysqlclient_r.18.dylib"; you need to find "libmysqlclient_r.16.dylib" or "libmysqlclient_r.18.dylib" instead).

* In case you're getting confused by the bash code: "ls" means list, "ln" means link, "sudo" means superuser-do (run as administrator).

With any luck, mysql('status') will work and you won't have to go to the next section. Have some from me!

* '''IF it still doesn't work''', talk to Jordan. He has a magic solution.

=== Compiling MYSQL from source ===

1. Download the appropriate version of mysql from the mysql.com i.e. [http://dev.mysql.com/downloads/mysql/5.1.html#downloads MYSQL]

2. Once installed, you need to find where it installed to. For instance, on a PowerPC running Leopard, it installed to /usr/local/mysql/

3. Download the mysql.m and mysql.cpp files mentioned above.

4. Located the "include" and "library" folders in your mysql installation. For instance, on the PowerPC setup they are found in :
<br>
/usr/local/mysql/include/<br>
/usr/local/mysql/ lib/<br>

5. In Matlab, navigate to the directory where you downloaded your mysql.cpp and .m files too.

6. Type the following command into Matlab "mex -I/usr/local/mysql/include -L/usr/local/mysql/lib -lmysqlclient mysql.cpp" - this will build you a mex file.

* FOR MAC LEOPARD: You will have to use the following line in terminal first: 
** sudo ln -s /usr/local/mysql/lib/libmysqlclient.18.dylib /usr/lib/libmysqlclient.18.dylib


7. Add this folder to your Matlab path i.e. addpath(genpath('/Users/jaybomb/Desktop/mysql')) 

8. You're done.

=== Add the Files to MATLAB's Path ===
Next you need to make sure MATLAB can use the interface. For this you can either [http://www.mathworks.com/access/helpdesk/help/techdoc/index.html?/access/helpdesk/help/techdoc/ref/path.html add it to a path already on MATLAB's search path] (recommended) or add the path to the interface to MATLAB's search path.

== Usage ==
You can check out the mysql.m file for exact instructions but a brief overview will be provided here.

=== Connecting To the MySQL Server ===
 mysql('open','cslab.psyc.sfu.ca','data','analysis')
MATLAB should say a bunch of garbage about threads and stuff. If you did it right, entering the command
 mysql('status')
should return ''Not connected''.

=== Selecting the Database You Want To Work With ===
 mysql('use','Experiments')
You don't ever need to go snooping into databases other than the Experiments database. Your SQL account (i.e. data/analysis) only gives you permission to this database so don't even try it!

=== Running Queries ===
Once you have completed the above two steps, you can run any SQL queries you want. Do so with the command 
 mysql(query)
where query is a string. 

You have to provide as many output arguments as there are columns that you are retrieving. For example, if you  want to get a list of all distinct subject and trial pairs, you would run the query ''SELECT DISTINCT Subject, TrialID FROM Eyetrack2'', so with the SQL connector and within MATLAB you would type
 [subjectColumn trialColumn] = mysql('SELECT DISTINCT Subject, TrialID FROM Eyetrack2')
Because of this, it is usually a good thing to know how many different columns there are in each table. Here is a link to a PHP summary page of the MySQL server activity and data:

[http://cslab.psyc.sfu.ca/~server/pma MySQL PHP Admin Page]

More examples in the next section.

=== Closing the Connection When You Are Done ===
'''This is VERY IMPORTANT'''. When you are done, run the command 
 mysql('closeall')
Failing to do so will keep open connections between the MySQL server and your computer, using up resources unnecessarily. PLEASE remember to do this.

== Example Queries ==



=SQL Connection in R=

--[[User:CaitlynM|CaitlynM]] ([[User talk:CaitlynM|talk]]) 09:01, 24 July 2013 (PDT)


1. Install RMySQL with dependencies
(http://cran.r-project.org/web/packages/RMySQL/)
2. Open R, make sure RMySQL is one of your loaded packages (via package manager)
3. To make a call
a) Open a connection to the database. The primary user will look like this, given current username and password settings: 

con <- dbConnect(MySQL(),
 user="data", password="dumpingtrajectorypotstorm",
 dbname="experiments", host="cslab.psyc.sfu.ca")

You're then matched to the tabled with a connection handle called "con". Congratulations. 

b) Prepare your SQL syntax. We'll use a simple call for subject numbers in this example. Use your SQL syntax embedded in the call to RMySQL like so:

dataPrep <- dbSendQuery(con, "select subject from clifexplvl;")

... I think this just preps the call to SQL. The next step actually fetches the good stuff from the database.

c) Gather data

data<-fetch(dataPrep, n=146)

This step seems to be kinda bad. You'll have to know how many rows of data are going to be returned in order to use the fetch functionality. For CLIFExpLvl, I just opened the table via SQLPro and asked it to tell me how many rows were going to be returned. 

d) Your data are now stored as a data.frame type. 

e) Release the handle to the SQL table:

dbClearResult(dataPrep)

f) And finally, close the connection to SQL so that things don't get all clogged up

dbDisconnect(con)