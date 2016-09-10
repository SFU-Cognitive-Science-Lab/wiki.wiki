== Cogs Lab Website Information ==

Admin Page:

http://cslab.psyc.sfu.ca/wp-admin

For login and password please speak to Jordan.

----

 To Done

--[[User:Jordanb|Jordanb]] 13:39, 27 July 2010 (PDT)

Woot! The website is officially fixed and upgraded. The problem was a bug in class-wp-filesystem-ftpext.php on this line ---> $list = @ftp_rawlist($this->link, $file, false); the -a flag was being turned on which causes problems for Mac Server. So now we can manage themes and perform auto-upgrades again.