* [Back Up Database on Mary](#back-up-database-on-mary)
* [Matlab search paths](#matlab-search-paths)
* [Software](#software)
* [Printer](#printer)
    * [HP 4350](#hp-4350)
        * [HP 2550 Colour](#hp-2550-colour)
        * [Printer Setup](#printer-setup)
    * [Eyetracker](#eyetracker)
* [Security Cameras](#security-cameras)
* [Improving Eye-tracker performance](#improving-eye-tracker-performance)
* [SVN](#svn)
* [Old Door Codes](#old-door-codes)
* [Some Wiki Tricks](#some-wiki-tricks)
    * [Make a Table of Contents](#make-a-table-of-contents)
    * [Transform Headings](#transform-headings)
    * [Transform Links](#transform-links)

# Back Up Database on Mary

The mysql database on mary should be backed up to the external disk (look on the shelf above mary for an upright silver drive like a thick book it will show as "BigSilverCupboard" when plugged in).

To do a back up, first shut down mysql on mary. As CSLUser, click on the apple > System Settings > Mysql. Then click on the shut down button. You will be prompted for the CSLUser password. 

To start the external disk, plug in the power and then plug in the usb connector to mary then run the following command from the command prompt:

~~~
sudo rsync -av /usr/local/mysql/ /Volumes/BigSilverCupboard/cslab.psyc.sfu.ca/mysql/
~~~

The command can be tested by adding the -n option to the rsync command. The back up should not take long. 

Once done, its very important to explicitly eject BigSilverCupboard (right click on the icon and select Eject). Make sure no other application is using it. In particular, if its failing to eject, check and close finder windows that are pointing at it.

After ejecting the drive make sure to unplug it from the computer and wall socket. If mary were to get damaged during a power outage, any equipment attached to mary would also likely be damaged.

Once the backup is complete *do not forget to restart mysql*.

# Matlab search paths

http://www.mathworks.com/access/helpdesk/help/techdoc/index.html?/access/helpdesk/help/techdoc/matlab_env/f10-26235.html&http://www.google.com/search?client#safari&rlsen&q=change+path+order+matlab&ie=UTF-8&oe=UTF-8

# Software

https://www.microsoft.com/en-ca/web/i-want-office/default.aspx

# Printer

## HP 4350
IP: 142.58.126.12

[User Guide](http://cslab.psyc.sfu.ca/wiki/images/f/ff/HP_4350.pdf "User Guide")

[Drivers & Support](http://h20000.www2.hp.com/bizsupport/TechSupport/DriverDownload.jsp?pnameOID#412171&localeen_US&taskId=135&prodSeriesId=412160&prodTypeId=18972 "Drivers & Support")

### HP 2550 Colour
USB connection to server

[User Guide](http://cslab.psyc.sfu.ca/wiki/images/a/a2/2550UserGuide.pdf "User Guide")

[Drivers & Support](http://h10010.www1.hp.com/wwpc/us/en/sm/WF10a/18972-18972-3328060-15077-3328070-388394.html "Drivers & Support")

### Printer Setup

On Mac: 

Download and install the appropriate drivers. For use from the LAN (Ethernet connection in the lab) go into the print preferences and search for the printer name in the list of available printers. 
For use from the WAN (internet or wireless connection) open the print preferences and choose the 'ipp' tab. The ip address for the printer is 142.58.126.12. For driver, select the HP 4350 driver. 

On PC: 

Not yet completed.

## Eyetracker

ClearView SN: GC7I-3626D831-6DFW-9EA5BB47

[[Media: ClearView_2.7.1.zip| Install files in case ClearView files get corrupted]]


# Security Cameras

The cameras can be accessed by connecting to the wireless LAN address (142.58.127.147) on a variety of ports. The cameras are connected to the network on ports 2222-2225. The cameras can be managed by connecting to them via http. For example: http://142.58.127.147:2225/. The login and password must be entered. Please refer to password file for login information. 


Summary: 

IP: 142.58.127.147

Ports: 2222-2225

Password: Refer to password file


# Improving Eye-tracker performance

Make people sit still (duct tape? - cal)
New input device
Good instructions
Eyetracker sits just below display area
Foot rest for short people
Scripts to test eyetrackers

# SVN

The password database is stored in /Users/server/Documents/SVN/conf/passwd
/Users/server/Documents/SVN/conf/passwd

# Old Door Codes

 12345
 12543
 12534
 23415

# Some Wiki Tricks

Some ways to quickly update wiki pages. The general pattern is to copy the contents of the wiki edit window into a text file and then run some transforming program on the text. The output is either copied from the screen or output file. 

Note that with the perl -pe syntax its possible to chain s/.../.../ transformations into one command.

To transform more than one file the -i option followed by an extension will do an in place edit of the file similar to sed -i.

Other tools for doing these types of transformations are combinations of grep, sed and awk. With perl its always possible to copy the command line into a file to have a stand alone program. The #! line at the top of the file would contain any options to the perl command (minus the -e):

~~~
perl -pe
 
becomes, in a script,

#!/usr/bin/perl -p
...
~~~

## Make a Table of Contents

There's no table of contents widget (yet) for github wiki but its possible to make one from markdown text with perl.

Copy the markdown to a file ~/Desktop/LabMaintenance.md. Then run the following command:

~~~
perl -ne 'if (/^(#+) (\w.*)/) { ($h, $t) = ($1,$2); $in=length($h)-1; ($a=lc($t))=~s/\s/-/g; $a=~s/[^\w\-]//g; push @toc, ("\t" x $in)."* [$t](#$a)" } END { foreach (@toc) { print "$_\n" } }'  ~/Desktop/LabMaintenance.md 
~~~

## Transform Headings

Headings in the form of ===Heading=== can be change to markdown format headings:

~~~
perl -pe 's/^(=+)\s*(.*?)=+/("#" x (4-length($1)))." $2"/e' LabMaintenance.md > LabMaintenance.md.new
~~~

Paste the .new file text into the markdown edit box and save to update the wiki page.

## Transform Links

Links in the form of [ link "link text" ] can be changed to markdown format:

~~~
perl -pe 's/\[(.*?) (.*)\]/[$2]($1 "$2")/g' LabMaintenance.md > LabMaintenance.md.new
~~~

Once again, the output would normally be copied complete into the wiki edit box. 