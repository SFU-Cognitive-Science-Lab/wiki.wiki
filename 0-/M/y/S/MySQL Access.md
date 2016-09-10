Our data is stored in a [http://www.mysql.com/ | width= MySQL database] on the server. To access the data outside of Matlab, you need to have:

* either [http://www.sequelpro.com/ | width= Sequel Pro] (Mac, free) or [https://www.mysql.com/products/workbench/ | width= MySQL Workbench] (Mac, Linux, Windows, free);
* the correct [http://en.wikipedia.org/wiki/Secure_Shell | width= SSH] user credentials to log into the server remotely;  
* the correct MySQL user credentials for the task at hand. 

== Connecting via SSH ==

We used to connect to the server and run queries on our data via a web-based application, but are phasing this out in favour of connecting via SSH*. There is only one specific SSH user account you will ever use to connect to the server remotely: '''server_unprivileged'''. You can ask Mark for this user's password, which can be used in conjunction with "'''server_unprivileged'''" to complete the SSH connection process detailed below. 

(* There are two main reasons for this: tunnelling to the server via SSH is more secure than sending queries back and forth via a straight HTTP connection; and the old web-based application we used is a pain to maintain.) 

== MySQL Database Users ==

There are different MySQL users available to you depending on the level of access you need. Typically, these users have a specific level of access to our two experiment-specific databases: Experiments and skillcraft_survey. 

* '''cslguest:''' can SELECT data from Experiments and skillcraft_survey only;
* '''data''': all but DROP on Experiments and skillcraft_survey only;
* '''dereksgroup''': to be deleted in favour of '''cslguest''';
* '''pma''': to be deleted in favour of '''cslguest''';
* '''superprivileged''': all privileges on Experiments and skillcraft_survey only; '''do not use unless absolutely necessary.'''

There are other additional MySQL users that should never be used for managing experiment data (and for the most part don't even have access): wiki, wordpress, root. 

If you do not have passwords for the user you need, talk to Mark (and make sure to let him know the use-case). Passwords are changed on a schedule, and lab members will be notified of this event. 

== Connecting Via Sequel Pro ==

When you open up Sequel Pro, you will see a screen similar to the following. 

[[images/Sequelpro1.png]]

Rather than make a Standard connection, choose the SSH connection type from the list of tabs near the middle of the screen, and fill in the following: 

* Name: whatever you'd like
* MySQL Host: 127.0.0.1
* Username: the '''MySQL account''' username
* Password: the '''MySQL account''' password
* Database: leave blank
* Port: 3306

* SSH Host: cslab.psyc.sfu.ca
* SSH User: the '''SSH account''' username, probably '''server_unprivileged'''
* SSH password: the '''SSH account''' password
* SSH port: leave blank

Once you have filled in the information, you can click "Add to Favorites", and your information will be saved in Sequel Pro in the bar to the left. You can then click "Connect", and you will be connected to the database. Once you are connected to the database, you can use the "Choose Database" dropdown menu in the upper left corner to choose the database you want to access (usually either skillcraft_survey or Experiments), and either look at tables manually or use the Query tool to run your SQL queries. 

== Connecting Via MySQL Workbench ==

Info to come