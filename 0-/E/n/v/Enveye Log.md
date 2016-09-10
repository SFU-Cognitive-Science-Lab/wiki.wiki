== Enveye Log ==


==To Do==



{{todo| Compare conditions |Jordan}}

{{todo| Post experiment to-dos |Jordan}}

* Justify or remove the orientation feature for Enveye2.0
* summate the gaze durations for each feature to determine salience

==To Done==

* Subject running is temporarily over. SQL uploads commenced with 98 subjects over 4 conditions, plus the base rate condition from FLUF
* All of the SQL tables are now up.
* Modified the sqltriallvlimport script to handle general experiments, rather than needing specific code for each one.
* The TotalEyeCorrection is showing pretty high levels of gaze checks. This could be a consequence of the black background.

{{todo| Calculate learning points |Jordan}}
* It looks like there were only 97 subjects actually but 98 in gaxe and trial level. One more crasher I guess. Need to remove this entry from SQL. Also it looks like the folder ordering may have differed slightly from the xplvl order. Will this matter?

{{todo| Remove overall accuracy columns |Jordan}}

==Notes==
all of my exp files are labelled as booth 9, changing these as I go

why are even numbered text files able to be opened with text wrangler?

Changing 9 to 2049

Had duplicate 6026's in booth 3 and 7  so I changed booth 3 6026 to 6234

Had duplicate 2023's in booth 7 and 9 so I changed booth 7 2023 to ...?

6036 didn't finished, gaze and triallvl removed.

same with 6053

removed 0, 1, 2 13, 4000, 5000, 5001

Reuploaded all of the exp, gaze and trial level stuff to the sql db because subject 6234 and 4008 got muddled a bit. 6234 still had 6026 inside the trial and gaze level file. 4008 was missing from explevel.


==== Subject-Running ====

I've compiled all of the hardcopy subject logs into a scanned pdf:

http://cslab.psyc.sfu.ca/wiki/images/7/72/Enveye-log.pdf





* '''Ask the subject if they ran in an experiment before.''' They can't have done FLUF (Fall 2010 or this semester), CLIF (Fall 2010 or this semester), or SATO (Fall 2010).

'''Mon Apr 11'''
* 2045-9 F C IY
* 2046-9 F C IY
* 2047-9 M N IY

'''Fri Apr 8'''
* 2044-9 F N 33 JT
* 2043-7 F C 55 JT calibration problems
* 2042-7 F C 48 JT
* 2041-9 M N 61 JT Door opened briefly during experiment.


'''Thurs Apr 7'''

* 2040-9 N C 46 GP
* 2039-7 M N 45 GP
* 2037-6 F N 35 LC Has been to our earlier experiment
* 2038-9 F G 32 LC Language problem didn't finish
* 2032-7 F G 49 LC Use unused number

'''Wed Apr 6'''
* 2036-9 M N 37 AJFL
* 2035-7 M C 52 AJFL
* 2034-9 M N 35 AJFL
* 2033-7 M N 36 AJFL
* 2032-9 F N 43 AJFL
* 2031-7 M N 16 AJFL

'''Tues Apr 5'''
* 2030-9 F G 43 JPD
* 2029-7 F N 41 JPD
* 2028-7 F N 31 BL

'''Monday April 4'''
* 2027-7 F N IY
* 2026-7 M N 34 JM
* 2025-7 M N 50 JM
* 2024-9 F N 35 JM
* 2023-7 F N 25 JM -- reported being dizzy

'''Friday April 1'''

*2022-7 F G 43 BL
*2021-7 F C 31 JT
*2020-9 F C 30 JT
*2019-7 F C 32 JPD 
*2018-9 F N 30 JPD eye makeup but good calibration
*2017-7 F N 18 JPD mascara/eye makeup got calibration however and worries about losing calibration

'''Thursday Mar 31'''
* 2016-9 F G KM
* 2015-7 F N KM
* 2014-7 F N 39 JT
* 2013-9 M C 33 JT
* 2012-9 F C 49 JT
* 2011-7 F C 39 JT


'''Wednesday Mar 30'''
* 2010-9 M G AJL
* 2008-7 F N AJL
* 2009-7 F C [DNF REPLACEMENT] AJL
* 2000-9 F N [DNF REPLACEMENT] AJL

'''Tuesday Mar 29'''
* 2009-7 M N [DID NOT FINISH]
* 4008-9 F C BL long hair but calibration fine
* 2007-7 F C BL long lashes

'''Monday Mar 28'''
* 2006-9 M N 30 AA
* 2005-7 M N 45 AA
* 2004-7 M G 35 IY
* 2003-7 F C 44 IY

'''Thurs Mar 24'''
* 2002-7 F N 32 JT

'''Tues Mar 22'''
* 2000-7 N BL [DID NOT FINISH] Trouble calibrating.  Long lashes. Subject called me in after an hour had elapsed, she asked me how much time was remaining and then noted that her feedback screen was telling her that she had negative blocks remaining. This was an issue with the eprime code, as there are 15 blocks in the experiment yet only 10 blocks for it to count down, so it went into negative blocks. The other issue was that the block accuracy screen was only showing up for 1000ms and there was no spacebar to continue, it just flashed right through it. 
* 2001-9 C BL Didn't calibrate at all.
 




==To Done==

{{todo|Stress test the code|Jordan}}

{{todo|Finish stimuli|Jordan}}

- These may need changing.

{{todo|Come up with story |Jordan}}

{{todo|Verify the separate conditions |Jordan}}

{{todo|Finish coding the e-prime script |Jordan}}

- Needs to be debugged with a Tobii connection - don't have this at home.