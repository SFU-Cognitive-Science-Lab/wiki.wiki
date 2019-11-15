===Back Up Database on Mary===

The mysql database on mary should be backed up to the external disk (look on the shelf above mary for it).

Plug in the power and then plug in the usb connector to mary then run the following command from the command prompt:

~~~
sudo rsync -av /usr/local/mysql/ /Volumes/BigSilverCupboard/cslab.psyc.sfu.ca/mysql/
~~~

To test the command add the -n option to the rsync command. The back up should not take long.

===Matlab search paths===
http://www.mathworks.com/access/helpdesk/help/techdoc/index.html?/access/helpdesk/help/techdoc/matlab_env/f10-26235.html&http://www.google.com/search?client=safari&rls=en&q=change+path+order+matlab&ie=UTF-8&oe=UTF-8

===Software===

https://www.microsoft.com/en-ca/web/i-want-office/default.aspx

===Printer===

==HP 4350==
IP: 142.58.126.12

[http://cslab.psyc.sfu.ca/wiki/images/f/ff/HP_4350.pdf User Guide]

[http://h20000.www2.hp.com/bizsupport/TechSupport/DriverDownload.jsp?pnameOID=412171&locale=en_US&taskId=135&prodSeriesId=412160&prodTypeId=18972 Drivers & Support]

=HP 2550 Colour=
USB connection to server

[http://cslab.psyc.sfu.ca/wiki/images/a/a2/2550UserGuide.pdf User Guide]

[http://h10010.www1.hp.com/wwpc/us/en/sm/WF10a/18972-18972-3328060-15077-3328070-388394.html Drivers & Support]

=Printer Setup=

On Mac: 

Download and install the appropriate drivers. For use from the LAN (Ethernet connection in the lab) go into the print preferences and search for the printer name in the list of available printers. 
For use from the WAN (internet or wireless connection) open the print preferences and choose the 'ipp' tab. The ip address for the printer is 142.58.126.12. For driver, select the HP 4350 driver. 

On PC: 

Not yet completed.

==Eyetracker==

ClearView SN: GC7I-3626D831-6DFW-9EA5BB47

[[Media: ClearView_2.7.1.zip| Install files in case ClearView files get corrupted]]


==Security Cameras==

The cameras can be accessed by connecting to the wireless LAN address (142.58.127.147) on a variety of ports. The cameras are connected to the network on ports 2222-2225. The cameras can be managed by connecting to them via http. For example: http://142.58.127.147:2225/. The login and password must be entered. Please refer to password file for login information. 


Summary: 

IP: 142.58.127.147

Ports: 2222-2225

Password: Refer to password file


==Improving Eye-tracker performance==

Make people sit still
New input device
Good instructions
Eyetracker sits just below display area
Foot rest for short people
Scripts to test eyetrackers

==SVN==

The password database is stored in /Users/server/Documents/SVN/conf/passwd
/Users/server/Documents/SVN/conf/passwd

===Old Door Codes===
23415