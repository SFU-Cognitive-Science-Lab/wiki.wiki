The Psychology Department has a server in the RCB building that we have access to. We use this space as storage and backup of experiments and data. We refer to this space as the labspace. 

== Accessing the Labspace ==
Students who would like to access the labspace need to e-mail [mailto:fmaj@sfu.ca Fil] and ask to get a PSYCNET account. A PSYCNET account will give you access to the psychology server (Newell) and the labspace.

Once you have an account, you can SFTP into the server from the Terminal on any of our Mac machines with this command:
 sftp username@newell.psyc.sfu.ca
You will be prompted for a password.

You can also access the Labspace from within the lab using the CyberDuck application. 

== Labspace Structure ==
Each research project that we work on has any files related to that project stored on the labspace, under a project folder. Any experiment files, data, analysis and/or analysis code should be kept on the labspace.

== Synchronization ==
Every night from 8:30-9:30PM, subject stations in RCB 7405 that are turned on run through a '''synchronization cycle''':
* The subject station is restarted.
* New data not present on the labspace is copied from the subject stations to the labspace/sync folder.
* Experiment files that are not present on the subject stations that are located in the labspace/sync folder are copied to the subject stations.
* Experiment files that are present on the subject stations but '''NOT''' present on the labspace is '''DELETED'''. Please be conscientious of this. As a failsafe, .txt, .edat and .gazedata files are NOT deleted.
* The subject station is shut down.

This synchronization cycle only happens to computers that are turned on. Therefore, backups are only executed on powered computers! As a result, you will never have to turn off the computers in RCB7405 - this is done automatically. In addition, if you are the first person in the subject stations room, please turn all the computers on!

== Database Synchronization == 
Once a night at 11:00pm, each MySQL database is fully backed up to the labspace/sync folder.  After 7 days the databases are backed up only once a week.  This provides 7 days worth of previous backups and weekly after that.  The system is designed to minimize storage space in the long term, and maximize data redundancy in the short term.