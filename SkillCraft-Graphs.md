*changed the graph style from a group style to a stacked style. The total numbers are now correctly shown according to the submitted survey players' games.
 Script file name = matchup.m
[[images/Matchup_Stacked_Graph.png]]

'''Back to CrushRykerLotion_Log''' [[CrushRykerLotion_Log]]

[[images/FixationAndPACgraphs.png]]

*based on PostIDdropCounts and GameIDDropper.  the latter throws out games meeting certain criteria.  Bronze now has 167 [[Joe]]
[[images/Gameidsleftover.jpg]]

*compares CPS to BTS (builds/trains p second) and SRCS (selects and rclicks) per second, all gameid=52.  I suppose its probably no surprise, but builds only seem to be a big part of CPS in late game (see the 20 minute mark for e.g.).
*from SRCScont
[[images/SRCS52.jpg]]
*from CPSCont
[[images/CPS.jpg]]
*from BTScont
[[images/BTS.jpg]]



*the match ups script seems to be working now.  survey player corresponds to the first letter.The distribution of opponent race seems very similar across survey playerrace.
[[images/Matchups.jpg]]



I'm not sure if this is how you'd do Fourier.
This is the plot of abs(fft(CPS)). I used three different moving window sizes.
Blue is size 1, red is size 10, green is size 60.
This is game 6177.
We probably need to average across games (and synch them up somehow first?) for this.
--[[BillChen]] 17:30, 22 October 2011 (PDT)
[[images/Game6177fft.png]]


*Moving Window for total hotkeys (~Betty)
[[images/HotkeyContGM.png]]
[[images/HotkeyCont.png]]


*self estimates of hours per week (hoursperday*daysperweek):  1-7= bronze, silver, gold, platinum, diamond, master, grandmaster respectively.
[[images/Selfestimates2.jpg]]

*matchup, replay level removed... looks broken  [[jjthomps]]
*only for test level (group sizes unequal)...[[jjthomps]]
[[images/ICMefficiency200.jpg]]




*should be self explanatory --[[jjthomps]]
[[images/RaceByLeague.jpg]]





This is the total time as reported in the survey, plotted against league. It's noisy and it's hard to infer causation from it (people in higher league might simply *think* they've played more). But this is just FYI. WE LOVE PICTURES.

[[MarkBlair]] 20:01, 11 October 2011 (PDT)--
* Bill, does this include sc:BW numbers too, or just SC2? 

[[images/Reportedtimebyleague.jpg]]

--[[BillChen]]
*I'd set the bins yourself.  
*n = histc(x,edges) % in this case maybe edges = [0:200000:4000000] 
*I'd let matlab choose y because we already know the league n's are not equivalent. 
*I'm not sure what the timestamp->game time conversion is, roughly
*looks like the means are pretty damn similar, though. 
**  x10^5:   there are ~ 88 timestamps in 1 second.

[[images/Maxtimestamp by league.png]]

--[[jjthomps]]


 Continuous CPS graph from CPSCont.m from Each League

[[images/CPSBronze.png]]
[[images/CPSSilver.png]]
[[images/CPSGold.png]]
[[images/CPSPlatinum.png]]
[[images/CPSDiamond.png]]
[[images/CPSMaster.png]]
[[images/CPSBGrandmaster.png]]



--[[Betty Leung | Betty Leung]]



'''DemoTest Graphs'''

--[[Lee | Lee]] 16:09, 13 July 2011 (PDT)



''' Thursday Meeting Graphs'''
* Okay Guys here are the graphs for the game, I am not 100% sure which games are for which levels as I do not have access to that information, however I have classified it as closely as I can, Just make sure you match the player name with the graph. Also please note these are graphs for only 1 of the 2 players so I would suggest that you watch that player only, If we need anything changed I should be able to do it tomorrow if I can make it in. Also I apologize for the unscaled graphs Mark, I am uploading these from at home and I do not know how to plot max with the script I have.
''' PRACTICE GAMES '''

''' GAME 1 '''
**[[images/Bingham1stfive.jpg]] XY Movement for the first five minutes of Binghams game, I think this is the practice level player.
**[[images/Bingham2ndfive.jpg]] XY Movement for the second five minutes of Binghams game, (Practice?)

''' GAME 2 '''
**[[images/Welshstarman1stfive.jpg]] XY Movement for WelshStarMans only five minutes (Practice?)

''' BRONZE GAMES '''

''' GAME 1 '''
**[[images/rickyfatz1stfive.jpg]] XY Movement for Rickyfatz first five minutes (Bronze?)
**[[images/rickyfatz2ndfive.jpg]] XY Movement for Rickyfatz second five minutes (Bronze?)
**[[images/rickyfatz3rdfive.jpg]] XY Movement for Rickyfatz third five minutes (Bronze?)
**[[images/rickyfatz4thfive.jpg]] XY Movement for Rickyfatz fourth five minutes (Bronze?)

''' GAME 2 '''
**[[images/Htaeddoolb1stfive.jpg]] XY Movement for Htaeddoolbs first five minutes
**[[images/Htaeddoolb2ndfive.jpg]] XY Movement for Htaeddoolbs second five minutes

''' SILVER GAMES '''

''' GAME 1 '''
**[[images/icyskull1stfive.jpg]] XY Movement for icyskulls only five minutes

''' GAME 2 '''
**[[images/cup1stfive.jpg]] XY Movement for Cup's first five minutes
**[[images/cup2ndfive.jpg]] XY Movement for Cup's second five minutes

''' GOLD GAMES '''

''' GAME 1 '''

**[[images/arch1stfive.jpg]] XY Movement for Arches first five minutes
**[[images/arch2ndfive.jpg]] XY Movement for Arches second five minutes
**[[images/arch3rdfive.jpg]] XY Movement for Arches third five minutes
**[[images/arch4thfive.jpg]] XY Movement for Arches fourth five minutes
**[[images/arch5thfive.jpg]] XY Movement for Arches fifth five minutes

''' GAME 2 '''

**[[images/xboes1stfive.jpg]] XY Movement for Xboes first five minutes
**[[images/xboes2ndfive.jpg]] XY Movement for Xboes second five minutes
**[[images/xboes3rdfive.jpg]] XY Movement for Xboes third five minutes

''' PLATINUM GAMES '''

''' GAME 1 '''
**[[images/Asdepasquale1stfive.jpg]] XY Movement for ASDespasquales only five minutes.

''' GAME 2 '''

**[[images/zenit1stfive.jpg]] XY movement for Zenits first five minutes
**[[images/zenit2ndfive.jpg]] XY Movement for Zenits second five minutes

''' DIAMOND GAMES '''

''' GAME 1 '''

**[[images/ejlis1stfive.jpg]] XY Movement for Ejlis only five minutes

''' GAME 2 '''

**[[images/kaldarians1stfive.jpg]] XY Movement for Kaldarians only five minutes

'''MASTER LEAGUE AND BEYOND!!!! '''

''' GAME 1 '''

**[[images/hyukstyle1stfive.jpg]] XY Movement for Hyukstyles first five minutes
**[[images/hyukstyle2ndfive.jpg]] XY Movement for Hyukstyles second five minutes
**[[images/hyukstyle3rdfive.jpg]] XY Movement for Hyukstyles third five minutes
**[[images/hyukstyle4thfive.jpg]] XY Movement for Hyukstyles fourth five minutes

''' GAME 2 '''

**[[images/chvol1stfive.jpg]] XY Movement for Chvols first five minutes
**[[images/chvol2ndfive.jpg]] XY Movement for Chvols second five minutes
**[[images/chvol3rdfive.jpg]] XY Movement for Chvols third five minutes

''' THE PROFESSIONALS!!!! '''

''' HUK!!!! '''

**[[images/huk1stfive.jpg]] XY Movement for Huks first five minutes
**[[images/huk2ndfive.jpg]] XY Movement for Huks second five minutes
**[[images/huk3rdfive.jpg]] XY Movement for Huks third five minutes
**[[images/huk4thfive.jpg]] XY Movement for Huks fourth five minutes


''' MVP!!! '''

**[[images/mvp1stfive.jpg]] XY Movement for mvps first five minutes
**[[images/mvp2ndfive.jpg]] XY Movement for mvps second five minutes
**[[images/mvp3rdfive.jpg]] XY Movement for mvps third five minutes

If someone knows of an easier way to upload files to the wiki then please let met know as this TOOK FOREVER!!!
--[[Jozef Pisko-Dubienski | Jozef Pisko-Dubienski]] 00:06, 31 March 2011 (PDT)

*'''More fun analysis and a SCRIPT!!!!
*So I have graphs of one of isaacs games in five minute block intervals. I will upload the graphs on Monday when I get the chance, but the long and short of this all is that there is a script on the SVN that you can parse and plot ANY game that is uploaded to the MiningTestTable in 5 minute variables. Just update your SVN and you can call the function by using Starcraft2blockplot('THE NAME OF THE PLAYER THAT YOU WANT TO PARSE HERE IN A STRING') it is all commented to you can see what it actually does and how it works. 
[[images/FEYLIN_First_five_minutes.jpg]] XY Movement for the first five minutes of Isaacs game
[[images/FEYLIN_Second_Five_Minutes.jpg‎]] XY Movement for the second five minutes of Isaacs game
[[images/FEYLIN_Third_Five_Minutes.jpg‎]] XY Movement for the Final five minutes of Isaacs game
--[[Jozef Pisko-Dubienski | Jozef Pisko-Dubienski]] 01:13, 30 March 2011 (PDT)

[[Jozef Pisko-Dubienski | Jozef Pisko-Dubienski]] 22:55, 27 March 2011 (PDT)
*'''Beginners Analysis'''
*SO these are just some basic graphs of XY movement in starcraft 2 games between players. I am not actually sure if these kinds of analysis will ever be any use for us but it is still interesting to see, plus I was pretty proud that I managed to get it to work so I put these graphs up to show off!
*[[images/Crushdogs_movement.jpg‎]] XY Movement for Crushdog.
*[[images/DasHousewifes_movement.jpg]] XY Movement for DasHousewife.
*[[images/Flygers_Movement.jpg‎]] XY Movement for Flyger