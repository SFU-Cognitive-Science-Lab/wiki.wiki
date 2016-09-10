Mark found a blog post about SC2Protocol. It looks like Blizzard released a Python library to help parse replays. An early look suggests that there are a couple of advantages of SC2Protocol over SC2Gears:

1. Tracker events
* includes unit (building, trained unit alike) deaths, completion times

2. Hosted on Git, so we can update along with the rest of the community come patch time

3. Is said to work with all commercial releases of the game, so it seems like we can use this for WoL and HoTS, although we need to look more into that.

4. Also spits out player info, so we can use the output of the parsed file to compare to our survey results in order to complete the game level information

5. Python seems to be a language of choice for a lot of the Cogs Lab, so we can have a few people working on different problems on our own branch of the Git repository
* https://github.com/Blizzard/s2protocol

6. Documentation seems pretty solid. Here are a few examples I've found so far:
* http://dev.esl.eu/blog/
* https://github.com/Blizzard/s2protocol/blob/master/README.md [edit: documentation is actually really brutal, but at least there is some starting point]

==Links==
http://dev.esl.eu/blog/2013/05/17/playing-around-with-the-s2protocol/
-contains notes about the output of S2Protocol.
-He seemed to have successfully ran S2Protocol, so maybe it may save us some time to ask this guy how he did it.



==SC2Protocol Documentation==

You need Python 2.6 or 2.7 to run SC2Protocol.

==Initial Good(?) Run==

===Getting Python Going===
1. Download and install Python 2.7.5 http://www.python.org/getit/

2. Get setuptools going. https://pypi.python.org/pypi/setuptools 
* This is required for setup.py to work. It kind of sucks, but just follow the step-by-step guide here, and you'll be fine.

3. Git 'fetch' the scripts from https://github.com/Blizzard/s2protocol via github; or download the .zip copy from the same place and extract it to some directory you want to use to store the parsed files.

4. Save an .SC2Replay file to the same directory. This is what you'll parse. For example, I used test.SC2Replay

5. Open two things: 1) Python IDLE, and 2) terminal

6. In Python IDLE, open SC2Protocol.py to see what your input options are:
Options are: --gameevents, --essageevents, --trackerevents, --attributeevents, --header, --details, --initdata, --stats

7. Use the cd (change directory) command to change your directory to where you're keeping the SC2Protocol scripts.

8. In terminal, run SC2Protocol with whatever input you'd like to use. Put the replay file in the same folder as the SC2Protocol scripts.
For instance, * python s2protocol.py 'test.SC2Replay' --gameevents

9. Check the directory for a file called protocol[bunchanumbers].pyc; and open in a texteditor.

Current Problems We're working on: 
We cannot parse --stats
With some older replays (before Patch 2.0.8) there's no tracker events
game speed, multiplayer makes no diff to the parsing


10. 

11. 

X. There will be a script in the future that will put the output into a table


* For Thursday, June 6th: use sc2protocol.py to check possible input: run different game types and record what works.