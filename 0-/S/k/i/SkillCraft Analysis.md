|''Back to CrushRykerLotion_Log''' [[CrushRykerLotion_Log]]

==Last Week==

Notes

Assignee	
Mark Blair 
TodayUpcomingLater
Projects	
SkillCraft 
Due Date	 |	Tags	 |	Attach a file
Followers	
Mark B 
Unfollow
Activity Feed
Mark Blair created task.Dec 12, 2011
Mark Blair added to SkillCraft.Dec 12, 2011
Mark Blair marked today.Dec 12, 2011
Mark Blair marked complete.Dec 17, 2011
Comment
==This Week==


Mark Blair created task.Dec 12, 2011
Mark Blair added to SkillCraft.Dec 12, 2011
Mark Blair marked today.Dec 12, 2011
Mark Blair marked complete.Dec 17, 2011

{{todo|upload pro games|Joe Thompson, Gordon Pang, Alexander Lee}}
*Pro's have cooked survey data (done)
**Verrifying cooked survey data
*Upload Replay data
**verrify replay data.

{{todo|Review - RegionChangesPerMinute script|Betty}}			     		     		
{{todo|Review - GridLocationMapping (reviewed)|Betty}}	  		
			     		
{{todo|
* look at "micro"/"macro"/movements per second windows
*think about spam detector
* review/improve ICMefficiency
* think about a worker trained script|Joe, Andrew}}


==Next Two Weeks==

===Scripts to be Reviewed===  

TestPAC

parsegrid -Joe?	

onscreenvsoffscreen (Reviewed, contingent on offscreen on screen, v2 needs review: Joe)

UniqueHotkeysAssigned (Reviewed, v2 needs review) 

OnscreenOffscreen

===Scripts to be Verified===
GameIDtoMapName (reviewed)

GridLocationMapping (reviewed)

===Conceptual Review===
--definitions
timestamp 
screen dimensions - prelim by Jozef
Dispersion Threshold - screen fixation scripts
Duration Threshold - screen fixation scripts
action zones - implement?

===Things we might do===
*Scraping
**resource information
**games played information
**game win information
*New script for time-to-first action of a fixation MARK LIKES!
Action zones?|

===Complete scripts===
txtparse	
	
gameinfoparse

=Log Begins Here=

*{{todo|* check out which bad versions to dump|Joe Thompson, Scott}}

*found out onscreen/offscreen numbers, compared wide/square screens 
-Lower number is 5.
-(no big diff between screen sizes)

--[[User:Betty leung|Betty leung]] 15:40, 21 November 2011 (PST)Betty

*checked whether pausing impacts timestamp: answer:NO
*wheched whether "waiting for player" screen impacts timestamp: NO (but you may get a long sequence of actions with same timestamp
*To Done: Unique hotkeys assigned and hotkey counter scripts are both updated to reflect Shift Adding hotkeys, they need to be verified and reviewed however.
--[[User:Jozef Pisko-Dubienski|Jozef Pisko-Dubienski]] 16:25, 7 November 2011 (PST)

*from now on, we will call from the replay level using rowid rather than gameid.  Call gameidtorowid to get the bounds of a particular game.  Many of our previous scripts will need to be corrected to call rowid rather than gameid.
*got Derrek data{{Joe Thompson}}
*got some graphs for a single games BTsecond and RCsel per second.  Will wait to see if we should pursue.
[[User:MarkBlair|MarkBlair]] 14:03, 31 October 2011 (PDT)--Big clean up of this page! MB and JT. 



==Misc Skillcraft Data==

[[File:MaxTimestampe,_GamelengthSeconds.jpg]]

*The above graph has MaxTimestamp on the x-axis and GamelengthSeconds on the y-axis. It includes all games. There is a weird point on the graph which doesn't correspond with the rest of the games. 

--[[User:SMH29|SMH29]] 22:51, 11 March 2012 (PDT) 


updated cleangamelevel.  latest sql call (and latest blacklist)
CREATE ALGORITHM=UNDEFINED DEFINER=`Gordon`@`localhost` SQL SECURITY DEFINER VIEW  `skillcraft_survey`.`skillcraftcleangamelevel` AS select `skillcraftgamelevel`.`gameid` AS `gameid`,`skillcraftgamelevel`.`gamelength` AS `gamelength`,`skillcraftgamelevel`.`mapname` AS `mapname`,`skillcraft_survey`.`bracketLeague` AS `bracketleague`,`skillcraftplayerlevel`.`race` AS `race`,`skillcraftplayerlevel`.`APM` AS `APM`,`skillcraft_survey`.`country` AS `country`,`skillcraft_survey`.`age` AS `age`,(`skillcraft_survey`.`hoursPerDay` * `skillcraft_survey`.`daysPerWeek`) AS `(hoursperday*daysperweek)`,`skillcraft_survey`.`totalSC2Playtime` AS `totalSC2Playtime`,`skillcraft_survey`.`skillLevelRTS` AS `skillLevelRTS`,`skillcraft_survey`.`numYearsRTS` AS `numYearsRTS`,`skillcraft_survey`.`ageStartedRTS` AS `ageStartedRTS`,`skillcraft_survey`.`playedProfessional` AS `playedprofessional`,`skillcraft_survey`.`bracketWorldRank` AS `bracketworldrank`,`skillcraftgamelevel`.`surveyplayer` AS `surveyplayer` from ((`skillcraftgamelevel` join `skillcraft_survey`) join `skillcraftplayerlevel`) where ((`skillcraftgamelevel`.`gameid` = `skillcraft_survey`.`id`) and (`skillcraftgamelevel`.`gameid` = `skillcraftplayerlevel`.`gameid`) and (`skillcraftplayerlevel`.`player` = `skillcraftgamelevel`.`surveyplayer`) and (`skillcraftgamelevel`.`gameid` <> 66) and (`skillcraftgamelevel`.`gameid` <> 78) and (`skillcraftgamelevel`.`gameid` <> 237) and (`skillcraftgamelevel`.`gameid` <> 376) and (`skillcraftgamelevel`.`gameid` <> 460) and (`skillcraftgamelevel`.`gameid` <> 463) and (`skillcraftgamelevel`.`gameid` <> 598) and (`skillcraftgamelevel`.`gameid` <> 920) and (`skillcraftgamelevel`.`gameid` <> 1155) and (`skillcraftgamelevel`.`gameid` <> 1200) and (`skillcraftgamelevel`.`gameid` <> 1509) and (`skillcraftgamelevel`.`gameid` <> 1766) and (`skillcraftgamelevel`.`gameid` <> 1806) and (`skillcraftgamelevel`.`gameid` <> 1828) and (`skillcraftgamelevel`.`gameid` <> 1899) and (`skillcraftgamelevel`.`gameid` <> 2112) and (`skillcraftgamelevel`.`gameid` <> 2205) and (`skillcraftgamelevel`.`gameid` <> 2256) and (`skillcraftgamelevel`.`gameid` <> 2330) and (`skillcraftgamelevel`.`gameid` <> 2413) and (`skillcraftgamelevel`.`gameid` <> 2803) and (`skillcraftgamelevel`.`gameid` <> 3167) and (`skillcraftgamelevel`.`gameid` <> 3431) and (`skillcraftgamelevel`.`gameid` <> 3505) and (`skillcraftgamelevel`.`gameid` <> 3509) and (`skillcraftgamelevel`.`gameid` <> 3574) and (`skillcraftgamelevel`.`gameid` <> 3577) and (`skillcraftgamelevel`.`gameid` <> 3709) and (`skillcraftgamelevel`.`gameid` <> 3865) and (`skillcraftgamelevel`.`gameid` <> 3947) and (`skillcraftgamelevel`.`gameid` <> 4331) and (`skillcraftgamelevel`.`gameid` <> 4644) and (`skillcraftgamelevel`.`gameid` <> 4729) and (`skillcraftgamelevel`.`gameid` <> 4802) and (`skillcraftgamelevel`.`gameid` <> 5281) and (`skillcraftgamelevel`.`gameid` <> 5288) and (`skillcraftgamelevel`.`gameid` <> 5370) and (`skillcraftgamelevel`.`gameid` <> 5611) and (`skillcraftgamelevel`.`gameid` <> 5715) and (`skillcraftgamelevel`.`gameid` <> 5832) and (`skillcraftgamelevel`.`gameid` <> 5839) and (`skillcraftgamelevel`.`gameid` <> 6163) and (`skillcraftgamelevel`.`gameid` <> 6238) and (`skillcraftgamelevel`.`gameid` <> 6552) and (`skillcraftgamelevel`.`gameid` <> 6604) and (`skillcraftgamelevel`.`gameid` <> 6807) and (`skillcraftgamelevel`.`gameid` <> 7054) and (`skillcraftgamelevel`.`gameid` <> 7136) and (`skillcraftgamelevel`.`gameid` <> 7472) and (`skillcraftgamelevel`.`gameid` <> 7517) and (`skillcraftgamelevel`.`gameid` <> 7629) and (`skillcraftgamelevel`.`gameid` <> 7776) and (`skillcraftgamelevel`.`gameid` <> 7915) and (`skillcraftgamelevel`.`gameid` <> 7951) and (`skillcraftgamelevel`.`gameid` <> 8014) and (`skillcraftgamelevel`.`gameid` <> 8107) and (`skillcraftgamelevel`.`gameid` <> 8203) and (`skillcraftgamelevel`.`gameid` <> 8344) and (`skillcraftgamelevel`.`gameid` <> 8425) and (`skillcraftgamelevel`.`gameid` <> 8443) and (`skillcraftgamelevel`.`gameid` <> 8444) and (`skillcraftgamelevel`.`gameid` <> 8457) and (`skillcraftgamelevel`.`gameid` <> 8469) and (`skillcraftgamelevel`.`gameid` <> 8592) and (`skillcraftgamelevel`.`gameid` <> 8614) and (`skillcraftgamelevel`.`gameid` <> 8662) and (`skillcraftgamelevel`.`gameid` <> 8697) and (`skillcraftgamelevel`.`gameid` <> 8769) and (`skillcraftgamelevel`.`gameid` <> 8863) and (`skillcraftgamelevel`.`gameid` <> 9030) and (`skillcraftgamelevel`.`gameid` <> 9074) and (`skillcraftgamelevel`.`gameid` <> 9103) and (`skillcraftgamelevel`.`gameid` <> 9176) and (`skillcraftgamelevel`.`gameid` <> 9214) and (`skillcraftgamelevel`.`gameid` <> 405) and (`skillcraftgamelevel`.`gameid` <> 463) and (`skillcraftgamelevel`.`gameid` <> 543) and (`skillcraftgamelevel`.`gameid` <> 1036) and (`skillcraftgamelevel`.`gameid` <> 1117) and (`skillcraftgamelevel`.`gameid` <> 1415) and (`skillcraftgamelevel`.`gameid` <> 1843) and (`skillcraftgamelevel`.`gameid` <> 2387) and (`skillcraftgamelevel`.`gameid` <> 2739) and (`skillcraftgamelevel`.`gameid` <> 3280) and (`skillcraftgamelevel`.`gameid` <> 3335) and (`skillcraftgamelevel`.`gameid` <> 3719) and (`skillcraftgamelevel`.`gameid` <> 3724) and (`skillcraftgamelevel`.`gameid` <> 3776) and (`skillcraftgamelevel`.`gameid` <> 3819) and (`skillcraftgamelevel`.`gameid` <> 4014) and (`skillcraftgamelevel`.`gameid` <> 4126) and (`skillcraftgamelevel`.`gameid` <> 4194) and (`skillcraftgamelevel`.`gameid` <> 4210) and (`skillcraftgamelevel`.`gameid` <> 4264) and (`skillcraftgamelevel`.`gameid` <> 4294) and (`skillcraftgamelevel`.`gameid` <> 4331) and (`skillcraftgamelevel`.`gameid` <> 4604) and (`skillcraftgamelevel`.`gameid` <> 4851) and (`skillcraftgamelevel`.`gameid` <> 4890) and (`skillcraftgamelevel`.`gameid` <> 5092) and (`skillcraftgamelevel`.`gameid` <> 5211) and (`skillcraftgamelevel`.`gameid` <> 5591) and (`skillcraftgamelevel`.`gameid` <> 5635) and (`skillcraftgamelevel`.`gameid` <> 5974) and (`skillcraftgamelevel`.`gameid` <> 6035) and (`skillcraftgamelevel`.`gameid` <> 6105) and (`skillcraftgamelevel`.`gameid` <> 6270) and (`skillcraftgamelevel`.`gameid` <> 6292) and (`skillcraftgamelevel`.`gameid` <> 6957) and (`skillcraftgamelevel`.`gameid` <> 7167) and (`skillcraftgamelevel`.`gameid` <> 7209) and (`skillcraftgamelevel`.`gameid` <> 7553) and (`skillcraftgamelevel`.`gameid` <> 7570) and (`skillcraftgamelevel`.`gameid` <> 7599) and (`skillcraftgamelevel`.`gameid` <> 7779) and (`skillcraftgamelevel`.`gameid` <> 7784) and (`skillcraftgamelevel`.`gameid` <> 8035) and (`skillcraftgamelevel`.`gameid` <> 8449) and (`skillcraftgamelevel`.`gameid` <> 8915) and (`skillcraftgamelevel`.`gameid` <> 9248) and (`skillcraftgamelevel`.`gameid` <> 124) and (`skillcraftgamelevel`.`gameid` <> 293) and (`skillcraftgamelevel`.`gameid` <> 376) and (`skillcraftgamelevel`.`gameid` <> 493) and (`skillcraftgamelevel`.`gameid` <> 516) and (`skillcraftgamelevel`.`gameid` <> 571) and (`skillcraftgamelevel`.`gameid` <> 660) and (`skillcraftgamelevel`.`gameid` <> 727) and (`skillcraftgamelevel`.`gameid` <> 775) and (`skillcraftgamelevel`.`gameid` <> 815) and (`skillcraftgamelevel`.`gameid` <> 821) and (`skillcraftgamelevel`.`gameid` <> 827) and (`skillcraftgamelevel`.`gameid` <> 894) and (`skillcraftgamelevel`.`gameid` <> 950) and (`skillcraftgamelevel`.`gameid` <> 999) and (`skillcraftgamelevel`.`gameid` <> 1057) and (`skillcraftgamelevel`.`gameid` <> 1087) and (`skillcraftgamelevel`.`gameid` <> 1134) and (`skillcraftgamelevel`.`gameid` <> 1151) and (`skillcraftgamelevel`.`gameid` <> 1254) and (`skillcraftgamelevel`.`gameid` <> 1266) and (`skillcraftgamelevel`.`gameid` <> 1415) and (`skillcraftgamelevel`.`gameid` <> 1449) and (`skillcraftgamelevel`.`gameid` <> 1471) and (`skillcraftgamelevel`.`gameid` <> 1474) and (`skillcraftgamelevel`.`gameid` <> 1593) and (`skillcraftgamelevel`.`gameid` <> 1645) and (`skillcraftgamelevel`.`gameid` <> 1647) and (`skillcraftgamelevel`.`gameid` <> 1739) and (`skillcraftgamelevel`.`gameid` <> 1808) and (`skillcraftgamelevel`.`gameid` <> 1838) and (`skillcraftgamelevel`.`gameid` <> 1843) and (`skillcraftgamelevel`.`gameid` <> 1898) and (`skillcraftgamelevel`.`gameid` <> 1922) and (`skillcraftgamelevel`.`gameid` <> 1933) and (`skillcraftgamelevel`.`gameid` <> 2002) and (`skillcraftgamelevel`.`gameid` <> 2033) and (`skillcraftgamelevel`.`gameid` <> 2060) and (`skillcraftgamelevel`.`gameid` <> 2093) and (`skillcraftgamelevel`.`gameid` <> 2122) and (`skillcraftgamelevel`.`gameid` <> 2134) and (`skillcraftgamelevel`.`gameid` <> 2135) and (`skillcraftgamelevel`.`gameid` <> 2136) and (`skillcraftgamelevel`.`gameid` <> 2139) and (`skillcraftgamelevel`.`gameid` <> 2337) and (`skillcraftgamelevel`.`gameid` <> 2381) and (`skillcraftgamelevel`.`gameid` <> 2452) and (`skillcraftgamelevel`.`gameid` <> 2508) and (`skillcraftgamelevel`.`gameid` <> 2513) and (`skillcraftgamelevel`.`gameid` <> 2514) and (`skillcraftgamelevel`.`gameid` <> 2569) and (`skillcraftgamelevel`.`gameid` <> 2728) and (`skillcraftgamelevel`.`gameid` <> 2753) and (`skillcraftgamelevel`.`gameid` <> 2808) and (`skillcraftgamelevel`.`gameid` <> 2854) and (`skillcraftgamelevel`.`gameid` <> 2877) and (`skillcraftgamelevel`.`gameid` <> 3016) and (`skillcraftgamelevel`.`gameid` <> 3030) and (`skillcraftgamelevel`.`gameid` <> 3032) and (`skillcraftgamelevel`.`gameid` <> 3038) and (`skillcraftgamelevel`.`gameid` <> 3067) and (`skillcraftgamelevel`.`gameid` <> 3109) and (`skillcraftgamelevel`.`gameid` <> 3113) and (`skillcraftgamelevel`.`gameid` <> 3148) and (`skillcraftgamelevel`.`gameid` <> 3189) and (`skillcraftgamelevel`.`gameid` <> 3200) and (`skillcraftgamelevel`.`gameid` <> 3205) and (`skillcraftgamelevel`.`gameid` <> 3266) and (`skillcraftgamelevel`.`gameid` <> 3284) and (`skillcraftgamelevel`.`gameid` <> 3335) and (`skillcraftgamelevel`.`gameid` <> 3447) and (`skillcraftgamelevel`.`gameid` <> 3493) and (`skillcraftgamelevel`.`gameid` <> 3556) and (`skillcraftgamelevel`.`gameid` <> 3562) and (`skillcraftgamelevel`.`gameid` <> 3576) and (`skillcraftgamelevel`.`gameid` <> 3615) and (`skillcraftgamelevel`.`gameid` <> 3627) and (`skillcraftgamelevel`.`gameid` <> 3645) and (`skillcraftgamelevel`.`gameid` <> 3656) and (`skillcraftgamelevel`.`gameid` <> 3686) and (`skillcraftgamelevel`.`gameid` <> 3687) and (`skillcraftgamelevel`.`gameid` <> 3693) and (`skillcraftgamelevel`.`gameid` <> 3704) and (`skillcraftgamelevel`.`gameid` <> 3709) and (`skillcraftgamelevel`.`gameid` <> 3746) and (`skillcraftgamelevel`.`gameid` <> 3776) and (`skillcraftgamelevel`.`gameid` <> 3847) and (`skillcraftgamelevel`.`gameid` <> 4046) and (`skillcraftgamelevel`.`gameid` <> 4052) and (`skillcraftgamelevel`.`gameid` <> 4192) and (`skillcraftgamelevel`.`gameid` <> 4194) and (`skillcraftgamelevel`.`gameid` <> 4199) and (`skillcraftgamelevel`.`gameid` <> 4242) and (`skillcraftgamelevel`.`gameid` <> 4253) and (`skillcraftgamelevel`.`gameid` <> 4257) and (`skillcraftgamelevel`.`gameid` <> 4264) and (`skillcraftgamelevel`.`gameid` <> 4297) and (`skillcraftgamelevel`.`gameid` <> 4375) and (`skillcraftgamelevel`.`gameid` <> 4395) and (`skillcraftgamelevel`.`gameid` <> 4420) and (`skillcraftgamelevel`.`gameid` <> 4463) and (`skillcraftgamelevel`.`gameid` <> 4481) and (`skillcraftgamelevel`.`gameid` <> 4518) and (`skillcraftgamelevel`.`gameid` <> 4554) and (`skillcraftgamelevel`.`gameid` <> 4584) and (`skillcraftgamelevel`.`gameid` <> 4620) and (`skillcraftgamelevel`.`gameid` <> 4656) and (`skillcraftgamelevel`.`gameid` <> 4663) and (`skillcraftgamelevel`.`gameid` <> 4664) and (`skillcraftgamelevel`.`gameid` <> 4749) and (`skillcraftgamelevel`.`gameid` <> 4903) and (`skillcraftgamelevel`.`gameid` <> 4957) and (`skillcraftgamelevel`.`gameid` <> 5127) and (`skillcraftgamelevel`.`gameid` <> 5185) and (`skillcraftgamelevel`.`gameid` <> 5237) and (`skillcraftgamelevel`.`gameid` <> 5278) and (`skillcraftgamelevel`.`gameid` <> 5363) and (`skillcraftgamelevel`.`gameid` <> 5370) and (`skillcraftgamelevel`.`gameid` <> 5389) and (`skillcraftgamelevel`.`gameid` <> 5411) and (`skillcraftgamelevel`.`gameid` <> 5492) and (`skillcraftgamelevel`.`gameid` <> 5544) and (`skillcraftgamelevel`.`gameid` <> 5636) and (`skillcraftgamelevel`.`gameid` <> 5728) and (`skillcraftgamelevel`.`gameid` <> 5759) and (`skillcraftgamelevel`.`gameid` <> 5763) and (`skillcraftgamelevel`.`gameid` <> 5813) and (`skillcraftgamelevel`.`gameid` <> 5994) and (`skillcraftgamelevel`.`gameid` <> 6015) and (`skillcraftgamelevel`.`gameid` <> 6141) and (`skillcraftgamelevel`.`gameid` <> 6168) and (`skillcraftgamelevel`.`gameid` <> 6203) and (`skillcraftgamelevel`.`gameid` <> 6259) and (`skillcraftgamelevel`.`gameid` <> 6292) and (`skillcraftgamelevel`.`gameid` <> 6540) and (`skillcraftgamelevel`.`gameid` <> 6544) and (`skillcraftgamelevel`.`gameid` <> 6556) and (`skillcraftgamelevel`.`gameid` <> 6582) and (`skillcraftgamelevel`.`gameid` <> 6597) and (`skillcraftgamelevel`.`gameid` <> 6602) and (`skillcraftgamelevel`.`gameid` <> 6604) and (`skillcraftgamelevel`.`gameid` <> 6652) and (`skillcraftgamelevel`.`gameid` <> 6690) and (`skillcraftgamelevel`.`gameid` <> 6701) and (`skillcraftgamelevel`.`gameid` <> 6702) and (`skillcraftgamelevel`.`gameid` <> 6729) and (`skillcraftgamelevel`.`gameid` <> 6939) and (`skillcraftgamelevel`.`gameid` <> 6984) and (`skillcraftgamelevel`.`gameid` <> 7030) and (`skillcraftgamelevel`.`gameid` <> 7039) and (`skillcraftgamelevel`.`gameid` <> 7088) and (`skillcraftgamelevel`.`gameid` <> 7092) and (`skillcraftgamelevel`.`gameid` <> 7111) and (`skillcraftgamelevel`.`gameid` <> 7143) and (`skillcraftgamelevel`.`gameid` <> 7167) and (`skillcraftgamelevel`.`gameid` <> 7175) and (`skillcraftgamelevel`.`gameid` <> 7270) and (`skillcraftgamelevel`.`gameid` <> 7418) and (`skillcraftgamelevel`.`gameid` <> 7425) and (`skillcraftgamelevel`.`gameid` <> 7521) and (`skillcraftgamelevel`.`gameid` <> 7538) and (`skillcraftgamelevel`.`gameid` <> 7556) and (`skillcraftgamelevel`.`gameid` <> 7588) and (`skillcraftgamelevel`.`gameid` <> 7596) and (`skillcraftgamelevel`.`gameid` <> 7643) and (`skillcraftgamelevel`.`gameid` <> 7664) and (`skillcraftgamelevel`.`gameid` <> 7680) and (`skillcraftgamelevel`.`gameid` <> 7724) and (`skillcraftgamelevel`.`gameid` <> 7892) and (`skillcraftgamelevel`.`gameid` <> 7938) and (`skillcraftgamelevel`.`gameid` <> 8058) and (`skillcraftgamelevel`.`gameid` <> 8132) and (`skillcraftgamelevel`.`gameid` <> 8169) and (`skillcraftgamelevel`.`gameid` <> 8181) and (`skillcraftgamelevel`.`gameid` <> 8216) and (`skillcraftgamelevel`.`gameid` <> 8345) and (`skillcraftgamelevel`.`gameid` <> 8449) and (`skillcraftgamelevel`.`gameid` <> 8457) and (`skillcraftgamelevel`.`gameid` <> 8507) and (`skillcraftgamelevel`.`gameid` <> 8586) and (`skillcraftgamelevel`.`gameid` <> 8614) and (`skillcraftgamelevel`.`gameid` <> 8631) and (`skillcraftgamelevel`.`gameid` <> 8688) and (`skillcraftgamelevel`.`gameid` <> 8761) and (`skillcraftgamelevel`.`gameid` <> 8811) and (`skillcraftgamelevel`.`gameid` <> 8859) and (`skillcraftgamelevel`.`gameid` <> 8915) and (`skillcraftgamelevel`.`gameid` <> 9030) and (`skillcraftgamelevel`.`gameid` <> 9035) and (`skillcraftgamelevel`.`gameid` <> 9188) and (`skillcraftgamelevel`.`gameid` <> 9211) and (`skillcraftgamelevel`.`gameid` <> 9248) and (`skillcraftgamelevel`.`gameid` <> 9254) and (`skillcraftgamelevel`.`gameid` <> 1353) and (`skillcraftgamelevel`.`gameid` <> 4014) and (`skillcraftgamelevel`.`gameid` <> 4282) and (`skillcraftgamelevel`.`gameid` <> 4420) and (`skillcraftgamelevel`.`gameid` <> 827) and (`skillcraftgamelevel`.`gameid` <> 8402) and (`skillcraftgamelevel`.`gameid` <> 1017) and (`skillcraftgamelevel`.`gameid` <> 1026) and (`skillcraftgamelevel`.`gameid` <> 1028) and (`skillcraftgamelevel`.`gameid` <> 1036) and (`skillcraftgamelevel`.`gameid` <> 1058) and (`skillcraftgamelevel`.`gameid` <> 1059) and (`skillcraftgamelevel`.`gameid` <> 1095) and (`skillcraftgamelevel`.`gameid` <> 1131) and (`skillcraftgamelevel`.`gameid` <> 1139) and (`skillcraftgamelevel`.`gameid` <> 1144) and (`skillcraftgamelevel`.`gameid` <> 1155) and (`skillcraftgamelevel`.`gameid` <> 1198) and (`skillcraftgamelevel`.`gameid` <> 1205) and (`skillcraftgamelevel`.`gameid` <> 1209) and (`skillcraftgamelevel`.`gameid` <> 1222) and (`skillcraftgamelevel`.`gameid` <> 1283) and (`skillcraftgamelevel`.`gameid` <> 1330) and (`skillcraftgamelevel`.`gameid` <> 1357) and (`skillcraftgamelevel`.`gameid` <> 1437) and (`skillcraftgamelevel`.`gameid` <> 1460) and (`skillcraftgamelevel`.`gameid` <> 1461) and (`skillcraftgamelevel`.`gameid` <> 1487) and (`skillcraftgamelevel`.`gameid` <> 1572) and (`skillcraftgamelevel`.`gameid` <> 1598) and (`skillcraftgamelevel`.`gameid` <> 1617) and (`skillcraftgamelevel`.`gameid` <> 166) and (`skillcraftgamelevel`.`gameid` <> 1660) and (`skillcraftgamelevel`.`gameid` <> 1682) and (`skillcraftgamelevel`.`gameid` <> 1720) and (`skillcraftgamelevel`.`gameid` <> 1744) and (`skillcraftgamelevel`.`gameid` <> 1764) and (`skillcraftgamelevel`.`gameid` <> 1776) and (`skillcraftgamelevel`.`gameid` <> 1777) and (`skillcraftgamelevel`.`gameid` <> 1788) and (`skillcraftgamelevel`.`gameid` <> 1805) and (`skillcraftgamelevel`.`gameid` <> 1842) and (`skillcraftgamelevel`.`gameid` <> 1851) and (`skillcraftgamelevel`.`gameid` <> 186) and (`skillcraftgamelevel`.`gameid` <> 1871) and (`skillcraftgamelevel`.`gameid` <> 1951) and (`skillcraftgamelevel`.`gameid` <> 1956) and (`skillcraftgamelevel`.`gameid` <> 1958) and (`skillcraftgamelevel`.`gameid` <> 1962) and (`skillcraftgamelevel`.`gameid` <> 1987) and (`skillcraftgamelevel`.`gameid` <> 2006) and (`skillcraftgamelevel`.`gameid` <> 2009) and (`skillcraftgamelevel`.`gameid` <> 2021) and (`skillcraftgamelevel`.`gameid` <> 2065) and (`skillcraftgamelevel`.`gameid` <> 2097) and (`skillcraftgamelevel`.`gameid` <> 2126) and (`skillcraftgamelevel`.`gameid` <> 2168) and (`skillcraftgamelevel`.`gameid` <> 2173) and (`skillcraftgamelevel`.`gameid` <> 2189) and (`skillcraftgamelevel`.`gameid` <> 2196) and (`skillcraftgamelevel`.`gameid` <> 2216) and (`skillcraftgamelevel`.`gameid` <> 2251) and (`skillcraftgamelevel`.`gameid` <> 2269) and (`skillcraftgamelevel`.`gameid` <> 2316) and (`skillcraftgamelevel`.`gameid` <> 237) and (`skillcraftgamelevel`.`gameid` <> 2420) and (`skillcraftgamelevel`.`gameid` <> 2429) and (`skillcraftgamelevel`.`gameid` <> 2432) and (`skillcraftgamelevel`.`gameid` <> 2434) and (`skillcraftgamelevel`.`gameid` <> 2492) and (`skillcraftgamelevel`.`gameid` <> 2517) and (`skillcraftgamelevel`.`gameid` <> 253) and (`skillcraftgamelevel`.`gameid` <> 2535) and (`skillcraftgamelevel`.`gameid` <> 2547) and (`skillcraftgamelevel`.`gameid` <> 2617) and (`skillcraftgamelevel`.`gameid` <> 2632) and (`skillcraftgamelevel`.`gameid` <> 2681) and (`skillcraftgamelevel`.`gameid` <> 2684) and (`skillcraftgamelevel`.`gameid` <> 2704) and (`skillcraftgamelevel`.`gameid` <> 2752) and (`skillcraftgamelevel`.`gameid` <> 2771) and (`skillcraftgamelevel`.`gameid` <> 2800) and (`skillcraftgamelevel`.`gameid` <> 283) and (`skillcraftgamelevel`.`gameid` <> 2836) and (`skillcraftgamelevel`.`gameid` <> 2847) and (`skillcraftgamelevel`.`gameid` <> 2860) and (`skillcraftgamelevel`.`gameid` <> 2869) and (`skillcraftgamelevel`.`gameid` <> 2880) and (`skillcraftgamelevel`.`gameid` <> 2890) and (`skillcraftgamelevel`.`gameid` <> 2891) and (`skillcraftgamelevel`.`gameid` <> 2950) and (`skillcraftgamelevel`.`gameid` <> 3021) and (`skillcraftgamelevel`.`gameid` <> 315) and (`skillcraftgamelevel`.`gameid` <> 3158) and (`skillcraftgamelevel`.`gameid` <> 3171) and (`skillcraftgamelevel`.`gameid` <> 3190) and (`skillcraftgamelevel`.`gameid` <> 3216) and (`skillcraftgamelevel`.`gameid` <> 3217) and (`skillcraftgamelevel`.`gameid` <> 3280) and (`skillcraftgamelevel`.`gameid` <> 3288) and (`skillcraftgamelevel`.`gameid` <> 3291) and (`skillcraftgamelevel`.`gameid` <> 3343) and (`skillcraftgamelevel`.`gameid` <> 3373) and (`skillcraftgamelevel`.`gameid` <> 3398) and (`skillcraftgamelevel`.`gameid` <> 3427) and (`skillcraftgamelevel`.`gameid` <> 3453) and (`skillcraftgamelevel`.`gameid` <> 3475) and (`skillcraftgamelevel`.`gameid` <> 3481) and (`skillcraftgamelevel`.`gameid` <> 3495) and (`skillcraftgamelevel`.`gameid` <> 3504) and (`skillcraftgamelevel`.`gameid` <> 3525) and (`skillcraftgamelevel`.`gameid` <> 3528) and (`skillcraftgamelevel`.`gameid` <> 3552) and (`skillcraftgamelevel`.`gameid` <> 3563) and (`skillcraftgamelevel`.`gameid` <> 3625) and (`skillcraftgamelevel`.`gameid` <> 3654) and (`skillcraftgamelevel`.`gameid` <> 3662) and (`skillcraftgamelevel`.`gameid` <> 3676) and (`skillcraftgamelevel`.`gameid` <> 3692) and (`skillcraftgamelevel`.`gameid` <> 3713) and (`skillcraftgamelevel`.`gameid` <> 3724) and (`skillcraftgamelevel`.`gameid` <> 3745) and (`skillcraftgamelevel`.`gameid` <> 3758) and (`skillcraftgamelevel`.`gameid` <> 3828) and (`skillcraftgamelevel`.`gameid` <> 3893) and (`skillcraftgamelevel`.`gameid` <> 3916) and (`skillcraftgamelevel`.`gameid` <> 3926) and (`skillcraftgamelevel`.`gameid` <> 3974) and (`skillcraftgamelevel`.`gameid` <> 3987) and (`skillcraftgamelevel`.`gameid` <> 4014) and (`skillcraftgamelevel`.`gameid` <> 4049) and (`skillcraftgamelevel`.`gameid` <> 405) and (`skillcraftgamelevel`.`gameid` <> 4062) and (`skillcraftgamelevel`.`gameid` <> 4211) and (`skillcraftgamelevel`.`gameid` <> 4218) and (`skillcraftgamelevel`.`gameid` <> 4233) and (`skillcraftgamelevel`.`gameid` <> 4241) and (`skillcraftgamelevel`.`gameid` <> 425) and (`skillcraftgamelevel`.`gameid` <> 4304) and (`skillcraftgamelevel`.`gameid` <> 4331) and (`skillcraftgamelevel`.`gameid` <> 4400) and (`skillcraftgamelevel`.`gameid` <> 4436) and (`skillcraftgamelevel`.`gameid` <> 4440) and (`skillcraftgamelevel`.`gameid` <> 4444) and (`skillcraftgamelevel`.`gameid` <> 4485) and (`skillcraftgamelevel`.`gameid` <> 4536) and (`skillcraftgamelevel`.`gameid` <> 4560) and (`skillcraftgamelevel`.`gameid` <> 4561) and (`skillcraftgamelevel`.`gameid` <> 4564) and (`skillcraftgamelevel`.`gameid` <> 4566) and (`skillcraftgamelevel`.`gameid` <> 4575) and (`skillcraftgamelevel`.`gameid` <> 4601) and (`skillcraftgamelevel`.`gameid` <> 4612) and (`skillcraftgamelevel`.`gameid` <> 463) and (`skillcraftgamelevel`.`gameid` <> 4637) and (`skillcraftgamelevel`.`gameid` <> 4689) and (`skillcraftgamelevel`.`gameid` <> 4707) and (`skillcraftgamelevel`.`gameid` <> 4771) and (`skillcraftgamelevel`.`gameid` <> 4831) and (`skillcraftgamelevel`.`gameid` <> 4845) and (`skillcraftgamelevel`.`gameid` <> 4890) and (`skillcraftgamelevel`.`gameid` <> 4952) and (`skillcraftgamelevel`.`gameid` <> 4966) and (`skillcraftgamelevel`.`gameid` <> 4986) and (`skillcraftgamelevel`.`gameid` <> 5023) and (`skillcraftgamelevel`.`gameid` <> 5055) and (`skillcraftgamelevel`.`gameid` <> 5102) and (`skillcraftgamelevel`.`gameid` <> 5116) and (`skillcraftgamelevel`.`gameid` <> 5120) and (`skillcraftgamelevel`.`gameid` <> 5184) and (`skillcraftgamelevel`.`gameid` <> 5201) and (`skillcraftgamelevel`.`gameid` <> 5210) and (`skillcraftgamelevel`.`gameid` <> 5211) and (`skillcraftgamelevel`.`gameid` <> 5218) and (`skillcraftgamelevel`.`gameid` <> 5221) and (`skillcraftgamelevel`.`gameid` <> 528) and (`skillcraftgamelevel`.`gameid` <> 5286) and (`skillcraftgamelevel`.`gameid` <> 5287) and (`skillcraftgamelevel`.`gameid` <> 5293) and (`skillcraftgamelevel`.`gameid` <> 5340) and (`skillcraftgamelevel`.`gameid` <> 5349) and (`skillcraftgamelevel`.`gameid` <> 5353) and (`skillcraftgamelevel`.`gameid` <> 5376) and (`skillcraftgamelevel`.`gameid` <> 5381) and (`skillcraftgamelevel`.`gameid` <> 5399) and (`skillcraftgamelevel`.`gameid` <> 5416) and (`skillcraftgamelevel`.`gameid` <> 543) and (`skillcraftgamelevel`.`gameid` <> 5432) and (`skillcraftgamelevel`.`gameid` <> 5445) and (`skillcraftgamelevel`.`gameid` <> 5452) and (`skillcraftgamelevel`.`gameid` <> 5468) and (`skillcraftgamelevel`.`gameid` <> 5585) and (`skillcraftgamelevel`.`gameid` <> 5590) and (`skillcraftgamelevel`.`gameid` <> 5607) and (`skillcraftgamelevel`.`gameid` <> 5621) and (`skillcraftgamelevel`.`gameid` <> 5635) and (`skillcraftgamelevel`.`gameid` <> 5642) and (`skillcraftgamelevel`.`gameid` <> 5660) and (`skillcraftgamelevel`.`gameid` <> 567) and (`skillcraftgamelevel`.`gameid` <> 5701) and (`skillcraftgamelevel`.`gameid` <> 5705) and (`skillcraftgamelevel`.`gameid` <> 5715) and (`skillcraftgamelevel`.`gameid` <> 5725) and (`skillcraftgamelevel`.`gameid` <> 5734) and (`skillcraftgamelevel`.`gameid` <> 5746) and (`skillcraftgamelevel`.`gameid` <> 5752) and (`skillcraftgamelevel`.`gameid` <> 5755) and (`skillcraftgamelevel`.`gameid` <> 5780) and (`skillcraftgamelevel`.`gameid` <> 5801) and (`skillcraftgamelevel`.`gameid` <> 5832) and (`skillcraftgamelevel`.`gameid` <> 5863) and (`skillcraftgamelevel`.`gameid` <> 5881) and (`skillcraftgamelevel`.`gameid` <> 5972) and (`skillcraftgamelevel`.`gameid` <> 5974) and (`skillcraftgamelevel`.`gameid` <> 5976) and (`skillcraftgamelevel`.`gameid` <> 5984) and (`skillcraftgamelevel`.`gameid` <> 599) and (`skillcraftgamelevel`.`gameid` <> 6001) and (`skillcraftgamelevel`.`gameid` <> 6013) and (`skillcraftgamelevel`.`gameid` <> 6054) and (`skillcraftgamelevel`.`gameid` <> 6064) and (`skillcraftgamelevel`.`gameid` <> 6105) and (`skillcraftgamelevel`.`gameid` <> 6127) and (`skillcraftgamelevel`.`gameid` <> 6128) and (`skillcraftgamelevel`.`gameid` <> 6151) and (`skillcraftgamelevel`.`gameid` <> 6175) and (`skillcraftgamelevel`.`gameid` <> 6178) and (`skillcraftgamelevel`.`gameid` <> 6179) and (`skillcraftgamelevel`.`gameid` <> 618) and (`skillcraftgamelevel`.`gameid` <> 6228) and (`skillcraftgamelevel`.`gameid` <> 6238) and (`skillcraftgamelevel`.`gameid` <> 624) and (`skillcraftgamelevel`.`gameid` <> 6243) and (`skillcraftgamelevel`.`gameid` <> 6260) and (`skillcraftgamelevel`.`gameid` <> 6270) and (`skillcraftgamelevel`.`gameid` <> 6307) and (`skillcraftgamelevel`.`gameid` <> 6361) and (`skillcraftgamelevel`.`gameid` <> 6379) and (`skillcraftgamelevel`.`gameid` <> 6391) and (`skillcraftgamelevel`.`gameid` <> 6400) and (`skillcraftgamelevel`.`gameid` <> 6401) and (`skillcraftgamelevel`.`gameid` <> 6408) and (`skillcraftgamelevel`.`gameid` <> 647) and (`skillcraftgamelevel`.`gameid` <> 6497) and (`skillcraftgamelevel`.`gameid` <> 6502) and (`skillcraftgamelevel`.`gameid` <> 6535) and (`skillcraftgamelevel`.`gameid` <> 6646) and (`skillcraftgamelevel`.`gameid` <> 6650) and (`skillcraftgamelevel`.`gameid` <> 6654) and (`skillcraftgamelevel`.`gameid` <> 6674) and (`skillcraftgamelevel`.`gameid` <> 6738) and (`skillcraftgamelevel`.`gameid` <> 6748) and (`skillcraftgamelevel`.`gameid` <> 6759) and (`skillcraftgamelevel`.`gameid` <> 6818) and (`skillcraftgamelevel`.`gameid` <> 6849) and (`skillcraftgamelevel`.`gameid` <> 6850) and (`skillcraftgamelevel`.`gameid` <> 6855) and (`skillcraftgamelevel`.`gameid` <> 686) and (`skillcraftgamelevel`.`gameid` <> 6883) and (`skillcraftgamelevel`.`gameid` <> 6892) and (`skillcraftgamelevel`.`gameid` <> 6933) and (`skillcraftgamelevel`.`gameid` <> 6941) and (`skillcraftgamelevel`.`gameid` <> 6949) and (`skillcraftgamelevel`.`gameid` <> 6972) and (`skillcraftgamelevel`.`gameid` <> 7010) and (`skillcraftgamelevel`.`gameid` <> 7035) and (`skillcraftgamelevel`.`gameid` <> 7050) and (`skillcraftgamelevel`.`gameid` <> 7075) and (`skillcraftgamelevel`.`gameid` <> 7078) and (`skillcraftgamelevel`.`gameid` <> 7100) and (`skillcraftgamelevel`.`gameid` <> 7109) and (`skillcraftgamelevel`.`gameid` <> 7138) and (`skillcraftgamelevel`.`gameid` <> 7146) and (`skillcraftgamelevel`.`gameid` <> 7178) and (`skillcraftgamelevel`.`gameid` <> 7202) and (`skillcraftgamelevel`.`gameid` <> 7280) and (`skillcraftgamelevel`.`gameid` <> 7330) and (`skillcraftgamelevel`.`gameid` <> 734) and (`skillcraftgamelevel`.`gameid` <> 7369) and (`skillcraftgamelevel`.`gameid` <> 7371) and (`skillcraftgamelevel`.`gameid` <> 7398) and (`skillcraftgamelevel`.`gameid` <> 7400) and (`skillcraftgamelevel`.`gameid` <> 741) and (`skillcraftgamelevel`.`gameid` <> 7423) and (`skillcraftgamelevel`.`gameid` <> 7452) and (`skillcraftgamelevel`.`gameid` <> 7487) and (`skillcraftgamelevel`.`gameid` <> 7509) and (`skillcraftgamelevel`.`gameid` <> 7514) and (`skillcraftgamelevel`.`gameid` <> 7542) and (`skillcraftgamelevel`.`gameid` <> 7553) and (`skillcraftgamelevel`.`gameid` <> 757) and (`skillcraftgamelevel`.`gameid` <> 7593) and (`skillcraftgamelevel`.`gameid` <> 7607) and (`skillcraftgamelevel`.`gameid` <> 7618) and (`skillcraftgamelevel`.`gameid` <> 7619) and (`skillcraftgamelevel`.`gameid` <> 7626) and (`skillcraftgamelevel`.`gameid` <> 763) and (`skillcraftgamelevel`.`gameid` <> 7670) and (`skillcraftgamelevel`.`gameid` <> 7671) and (`skillcraftgamelevel`.`gameid` <> 769) and (`skillcraftgamelevel`.`gameid` <> 7692) and (`skillcraftgamelevel`.`gameid` <> 7708) and (`skillcraftgamelevel`.`gameid` <> 7744) and (`skillcraftgamelevel`.`gameid` <> 7750) and (`skillcraftgamelevel`.`gameid` <> 7779) and (`skillcraftgamelevel`.`gameid` <> 7799) and (`skillcraftgamelevel`.`gameid` <> 7800) and (`skillcraftgamelevel`.`gameid` <> 7822) and (`skillcraftgamelevel`.`gameid` <> 7826) and (`skillcraftgamelevel`.`gameid` <> 7839) and (`skillcraftgamelevel`.`gameid` <> 7842) and (`skillcraftgamelevel`.`gameid` <> 7845) and (`skillcraftgamelevel`.`gameid` <> 785) and (`skillcraftgamelevel`.`gameid` <> 7866) and (`skillcraftgamelevel`.`gameid` <> 7871) and (`skillcraftgamelevel`.`gameid` <> 7876) and (`skillcraftgamelevel`.`gameid` <> 7940) and (`skillcraftgamelevel`.`gameid` <> 7954) and (`skillcraftgamelevel`.`gameid` <> 7965) and (`skillcraftgamelevel`.`gameid` <> 8014) and (`skillcraftgamelevel`.`gameid` <> 8057) and (`skillcraftgamelevel`.`gameid` <> 8081) and (`skillcraftgamelevel`.`gameid` <> 8115) and (`skillcraftgamelevel`.`gameid` <> 8127) and (`skillcraftgamelevel`.`gameid` <> 8142) and (`skillcraftgamelevel`.`gameid` <> 8148) and (`skillcraftgamelevel`.`gameid` <> 8150) and (`skillcraftgamelevel`.`gameid` <> 8153) and (`skillcraftgamelevel`.`gameid` <> 8154) and (`skillcraftgamelevel`.`gameid` <> 8158) and (`skillcraftgamelevel`.`gameid` <> 8162) and (`skillcraftgamelevel`.`gameid` <> 8170) and (`skillcraftgamelevel`.`gameid` <> 8179) and (`skillcraftgamelevel`.`gameid` <> 8189) and (`skillcraftgamelevel`.`gameid` <> 8220) and (`skillcraftgamelevel`.`gameid` <> 8231) and (`skillcraftgamelevel`.`gameid` <> 8234) and (`skillcraftgamelevel`.`gameid` <> 8243) and (`skillcraftgamelevel`.`gameid` <> 8269) and (`skillcraftgamelevel`.`gameid` <> 8286) and (`skillcraftgamelevel`.`gameid` <> 8297) and (`skillcraftgamelevel`.`gameid` <> 8301) and (`skillcraftgamelevel`.`gameid` <> 8397) and (`skillcraftgamelevel`.`gameid` <> 8398) and (`skillcraftgamelevel`.`gameid` <> 8402) and (`skillcraftgamelevel`.`gameid` <> 8409) and (`skillcraftgamelevel`.`gameid` <> 8450) and (`skillcraftgamelevel`.`gameid` <> 8469) and (`skillcraftgamelevel`.`gameid` <> 8503) and (`skillcraftgamelevel`.`gameid` <> 853) and (`skillcraftgamelevel`.`gameid` <> 8574) and (`skillcraftgamelevel`.`gameid` <> 8646) and (`skillcraftgamelevel`.`gameid` <> 8656) and (`skillcraftgamelevel`.`gameid` <> 8699) and (`skillcraftgamelevel`.`gameid` <> 8704) and (`skillcraftgamelevel`.`gameid` <> 8816) and (`skillcraftgamelevel`.`gameid` <> 8836) and (`skillcraftgamelevel`.`gameid` <> 8848) and (`skillcraftgamelevel`.`gameid` <> 8873) and (`skillcraftgamelevel`.`gameid` <> 8877) and (`skillcraftgamelevel`.`gameid` <> 8929) and (`skillcraftgamelevel`.`gameid` <> 8956) and (`skillcraftgamelevel`.`gameid` <> 8962) and (`skillcraftgamelevel`.`gameid` <> 8971) and (`skillcraftgamelevel`.`gameid` <> 8990) and (`skillcraftgamelevel`.`gameid` <> 9006) and (`skillcraftgamelevel`.`gameid` <> 9013) and (`skillcraftgamelevel`.`gameid` <> 9017) and (`skillcraftgamelevel`.`gameid` <> 9046) and (`skillcraftgamelevel`.`gameid` <> 9079) and (`skillcraftgamelevel`.`gameid` <> 9088) and (`skillcraftgamelevel`.`gameid` <> 9106) and (`skillcraftgamelevel`.`gameid` <> 913) and (`skillcraftgamelevel`.`gameid` <> 914) and (`skillcraftgamelevel`.`gameid` <> 922) and (`skillcraftgamelevel`.`gameid` <> 9220) and (`skillcraftgamelevel`.`gameid` <> 9231) and (`skillcraftgamelevel`.`gameid` <> 9239) and (`skillcraftgamelevel`.`gameid` <> 9268) and (`skillcraftgamelevel`.`gameid` <> 9272) and (`skillcraftgamelevel`.`gameid` <> 929) and (`skillcraftgamelevel`.`gameid` <> 937) and (`skillcraftgamelevel`.`gameid` <> 951) and (`skillcraftgamelevel`.`gameid` <> 971) and (`skillcraftgamelevel`.`gameid` <> 977) and (`skillcraftgamelevel`.`gameid` <> 996) and (`skillcraftgamelevel`.`gameid` <> 1045) and (`skillcraftgamelevel`.`gameid` <> 1065) and (`skillcraftgamelevel`.`gameid` <> 1087) and (`skillcraftgamelevel`.`gameid` <> 1254) and (`skillcraftgamelevel`.`gameid` <> 1305) and (`skillcraftgamelevel`.`gameid` <> 1322) and (`skillcraftgamelevel`.`gameid` <> 1394) and (`skillcraftgamelevel`.`gameid` <> 1415) and (`skillcraftgamelevel`.`gameid` <> 1437) and (`skillcraftgamelevel`.`gameid` <> 1449) and (`skillcraftgamelevel`.`gameid` <> 1474) and (`skillcraftgamelevel`.`gameid` <> 1646) and (`skillcraftgamelevel`.`gameid` <> 1660) and (`skillcraftgamelevel`.`gameid` <> 1842) and (`skillcraftgamelevel`.`gameid` <> 1843) and (`skillcraftgamelevel`.`gameid` <> 1933) and (`skillcraftgamelevel`.`gameid` <> 1961) and (`skillcraftgamelevel`.`gameid` <> 1978) and (`skillcraftgamelevel`.`gameid` <> 2093) and (`skillcraftgamelevel`.`gameid` <> 2116) and (`skillcraftgamelevel`.`gameid` <> 2122) and (`skillcraftgamelevel`.`gameid` <> 2134) and (`skillcraftgamelevel`.`gameid` <> 2135) and (`skillcraftgamelevel`.`gameid` <> 2136) and (`skillcraftgamelevel`.`gameid` <> 2139) and (`skillcraftgamelevel`.`gameid` <> 2242) and (`skillcraftgamelevel`.`gameid` <> 2251) and (`skillcraftgamelevel`.`gameid` <> 2259) and (`skillcraftgamelevel`.`gameid` <> 237) and (`skillcraftgamelevel`.`gameid` <> 2381) and (`skillcraftgamelevel`.`gameid` <> 2387) and (`skillcraftgamelevel`.`gameid` <> 2468) and (`skillcraftgamelevel`.`gameid` <> 2508) and (`skillcraftgamelevel`.`gameid` <> 2514) and (`skillcraftgamelevel`.`gameid` <> 2571) and (`skillcraftgamelevel`.`gameid` <> 2583) and (`skillcraftgamelevel`.`gameid` <> 2617) and (`skillcraftgamelevel`.`gameid` <> 2808) and (`skillcraftgamelevel`.`gameid` <> 2853) and (`skillcraftgamelevel`.`gameid` <> 2869) and (`skillcraftgamelevel`.`gameid` <> 2877) and (`skillcraftgamelevel`.`gameid` <> 293) and (`skillcraftgamelevel`.`gameid` <> 3008) and (`skillcraftgamelevel`.`gameid` <> 3016) and (`skillcraftgamelevel`.`gameid` <> 3017) and (`skillcraftgamelevel`.`gameid` <> 3067) and (`skillcraftgamelevel`.`gameid` <> 3189) and (`skillcraftgamelevel`.`gameid` <> 3200) and (`skillcraftgamelevel`.`gameid` <> 3205) and (`skillcraftgamelevel`.`gameid` <> 3447) and (`skillcraftgamelevel`.`gameid` <> 346) and (`skillcraftgamelevel`.`gameid` <> 3493) and (`skillcraftgamelevel`.`gameid` <> 3525) and (`skillcraftgamelevel`.`gameid` <> 3543) and (`skillcraftgamelevel`.`gameid` <> 3568) and (`skillcraftgamelevel`.`gameid` <> 3608) and (`skillcraftgamelevel`.`gameid` <> 3615) and (`skillcraftgamelevel`.`gameid` <> 3627) and (`skillcraftgamelevel`.`gameid` <> 364) and (`skillcraftgamelevel`.`gameid` <> 3645) and (`skillcraftgamelevel`.`gameid` <> 3656) and (`skillcraftgamelevel`.`gameid` <> 3686) and (`skillcraftgamelevel`.`gameid` <> 3687) and (`skillcraftgamelevel`.`gameid` <> 3693) and (`skillcraftgamelevel`.`gameid` <> 3704) and (`skillcraftgamelevel`.`gameid` <> 3719) and (`skillcraftgamelevel`.`gameid` <> 3724) and (`skillcraftgamelevel`.`gameid` <> 3746) and (`skillcraftgamelevel`.`gameid` <> 3754) and (`skillcraftgamelevel`.`gameid` <> 376) and (`skillcraftgamelevel`.`gameid` <> 3944) and (`skillcraftgamelevel`.`gameid` <> 3947) and (`skillcraftgamelevel`.`gameid` <> 4002) and (`skillcraftgamelevel`.`gameid` <> 4063) and (`skillcraftgamelevel`.`gameid` <> 4069) and (`skillcraftgamelevel`.`gameid` <> 4126) and (`skillcraftgamelevel`.`gameid` <> 4146) and (`skillcraftgamelevel`.`gameid` <> 4210) and (`skillcraftgamelevel`.`gameid` <> 4233) and (`skillcraftgamelevel`.`gameid` <> 425) and (`skillcraftgamelevel`.`gameid` <> 4264) and (`skillcraftgamelevel`.`gameid` <> 4375) and (`skillcraftgamelevel`.`gameid` <> 441) and (`skillcraftgamelevel`.`gameid` <> 4481) and (`skillcraftgamelevel`.`gameid` <> 4508) and (`skillcraftgamelevel`.`gameid` <> 4566) and (`skillcraftgamelevel`.`gameid` <> 4604) and (`skillcraftgamelevel`.`gameid` <> 4663) and (`skillcraftgamelevel`.`gameid` <> 4664) and (`skillcraftgamelevel`.`gameid` <> 4753) and (`skillcraftgamelevel`.`gameid` <> 4760) and (`skillcraftgamelevel`.`gameid` <> 4851) and (`skillcraftgamelevel`.`gameid` <> 4903) and (`skillcraftgamelevel`.`gameid` <> 5018) and (`skillcraftgamelevel`.`gameid` <> 5117) and (`skillcraftgamelevel`.`gameid` <> 5210) and (`skillcraftgamelevel`.`gameid` <> 5238) and (`skillcraftgamelevel`.`gameid` <> 5265) and (`skillcraftgamelevel`.`gameid` <> 5340) and (`skillcraftgamelevel`.`gameid` <> 5349) and (`skillcraftgamelevel`.`gameid` <> 5363) and (`skillcraftgamelevel`.`gameid` <> 5385) and (`skillcraftgamelevel`.`gameid` <> 5389) and (`skillcraftgamelevel`.`gameid` <> 5427) and (`skillcraftgamelevel`.`gameid` <> 5492) and (`skillcraftgamelevel`.`gameid` <> 5512) and (`skillcraftgamelevel`.`gameid` <> 5544) and (`skillcraftgamelevel`.`gameid` <> 5587) and (`skillcraftgamelevel`.`gameid` <> 5591) and (`skillcraftgamelevel`.`gameid` <> 5638) and (`skillcraftgamelevel`.`gameid` <> 5652) and (`skillcraftgamelevel`.`gameid` <> 5728) and (`skillcraftgamelevel`.`gameid` <> 5749) and (`skillcraftgamelevel`.`gameid` <> 5759) and (`skillcraftgamelevel`.`gameid` <> 5835) and (`skillcraftgamelevel`.`gameid` <> 5869) and (`skillcraftgamelevel`.`gameid` <> 5891) and (`skillcraftgamelevel`.`gameid` <> 5932) and (`skillcraftgamelevel`.`gameid` <> 5969) and (`skillcraftgamelevel`.`gameid` <> 6035) and (`skillcraftgamelevel`.`gameid` <> 6038) and (`skillcraftgamelevel`.`gameid` <> 6127) and (`skillcraftgamelevel`.`gameid` <> 6150) and (`skillcraftgamelevel`.`gameid` <> 6203) and (`skillcraftgamelevel`.`gameid` <> 6333) and (`skillcraftgamelevel`.`gameid` <> 6366) and (`skillcraftgamelevel`.`gameid` <> 6544) and (`skillcraftgamelevel`.`gameid` <> 6556) and (`skillcraftgamelevel`.`gameid` <> 660) and (`skillcraftgamelevel`.`gameid` <> 6604) and (`skillcraftgamelevel`.`gameid` <> 6652) and (`skillcraftgamelevel`.`gameid` <> 6682) and (`skillcraftgamelevel`.`gameid` <> 6690) and (`skillcraftgamelevel`.`gameid` <> 6701) and (`skillcraftgamelevel`.`gameid` <> 6702) and (`skillcraftgamelevel`.`gameid` <> 6759) and (`skillcraftgamelevel`.`gameid` <> 6772) and (`skillcraftgamelevel`.`gameid` <> 6813) and (`skillcraftgamelevel`.`gameid` <> 6815) and (`skillcraftgamelevel`.`gameid` <> 6955) and (`skillcraftgamelevel`.`gameid` <> 7083) and (`skillcraftgamelevel`.`gameid` <> 7092) and (`skillcraftgamelevel`.`gameid` <> 7111) and (`skillcraftgamelevel`.`gameid` <> 7136) and (`skillcraftgamelevel`.`gameid` <> 7144) and (`skillcraftgamelevel`.`gameid` <> 7152) and (`skillcraftgamelevel`.`gameid` <> 7162) and (`skillcraftgamelevel`.`gameid` <> 7209) and (`skillcraftgamelevel`.`gameid` <> 7251) and (`skillcraftgamelevel`.`gameid` <> 7270) and (`skillcraftgamelevel`.`gameid` <> 7301) and (`skillcraftgamelevel`.`gameid` <> 7388) and (`skillcraftgamelevel`.`gameid` <> 74) and (`skillcraftgamelevel`.`gameid` <> 7486) and (`skillcraftgamelevel`.`gameid` <> 7538) and (`skillcraftgamelevel`.`gameid` <> 7570) and (`skillcraftgamelevel`.`gameid` <> 7588) and (`skillcraftgamelevel`.`gameid` <> 7624) and (`skillcraftgamelevel`.`gameid` <> 7643) and (`skillcraftgamelevel`.`gameid` <> 7664) and (`skillcraftgamelevel`.`gameid` <> 7675) and (`skillcraftgamelevel`.`gameid` <> 7680) and (`skillcraftgamelevel`.`gameid` <> 7710) and (`skillcraftgamelevel`.`gameid` <> 7762) and (`skillcraftgamelevel`.`gameid` <> 7837) and (`skillcraftgamelevel`.`gameid` <> 7864) and (`skillcraftgamelevel`.`gameid` <> 7983) and (`skillcraftgamelevel`.`gameid` <> 8035) and (`skillcraftgamelevel`.`gameid` <> 8083) and (`skillcraftgamelevel`.`gameid` <> 8100) and (`skillcraftgamelevel`.`gameid` <> 8107) and (`skillcraftgamelevel`.`gameid` <> 8132) and (`skillcraftgamelevel`.`gameid` <> 8181) and (`skillcraftgamelevel`.`gameid` <> 8197) and (`skillcraftgamelevel`.`gameid` <> 821) and (`skillcraftgamelevel`.`gameid` <> 8231) and (`skillcraftgamelevel`.`gameid` <> 8243) and (`skillcraftgamelevel`.`gameid` <> 8265) and (`skillcraftgamelevel`.`gameid` <> 827) and (`skillcraftgamelevel`.`gameid` <> 8292) and (`skillcraftgamelevel`.`gameid` <> 8293) and (`skillcraftgamelevel`.`gameid` <> 8301) and (`skillcraftgamelevel`.`gameid` <> 8389) and (`skillcraftgamelevel`.`gameid` <> 8413) and (`skillcraftgamelevel`.`gameid` <> 8449) and (`skillcraftgamelevel`.`gameid` <> 8450) and (`skillcraftgamelevel`.`gameid` <> 8457) and (`skillcraftgamelevel`.`gameid` <> 8503) and (`skillcraftgamelevel`.`gameid` <> 8542) and (`skillcraftgamelevel`.`gameid` <> 8568) and (`skillcraftgamelevel`.`gameid` <> 8588) and (`skillcraftgamelevel`.`gameid` <> 8614) and (`skillcraftgamelevel`.`gameid` <> 8625) and (`skillcraftgamelevel`.`gameid` <> 8660) and (`skillcraftgamelevel`.`gameid` <> 8687) and (`skillcraftgamelevel`.`gameid` <> 8688) and (`skillcraftgamelevel`.`gameid` <> 8850) and (`skillcraftgamelevel`.`gameid` <> 8859) and (`skillcraftgamelevel`.`gameid` <> 8968) and (`skillcraftgamelevel`.`gameid` <> 9013) and (`skillcraftgamelevel`.`gameid` <> 9030) and (`skillcraftgamelevel`.`gameid` <> 9035) and (`skillcraftgamelevel`.`gameid` <> 9054) and (`skillcraftgamelevel`.`gameid` <> 9100) and (`skillcraftgamelevel`.`gameid` <> 9136) and (`skillcraftgamelevel`.`gameid` <> 9173) and (`skillcraftgamelevel`.`gameid` <> 9248) and (`skillcraftgamelevel`.`gameid` <> 9254) and (`skillcraftgamelevel`.`gameid` <> 990) and (`skillcraftgamelevel`.`gameid` <> 1117) and (`skillcraftgamelevel`.`gameid` <> 1283) and (`skillcraftgamelevel`.`gameid` <> 1415) and (`skillcraftgamelevel`.`gameid` <> 1843) and (`skillcraftgamelevel`.`gameid` <> 1958) and (`skillcraftgamelevel`.`gameid` <> 2006) and (`skillcraftgamelevel`.`gameid` <> 2173) and (`skillcraftgamelevel`.`gameid` <> 2269) and (`skillcraftgamelevel`.`gameid` <> 2387) and (`skillcraftgamelevel`.`gameid` <> 2739) and (`skillcraftgamelevel`.`gameid` <> 2847) and (`skillcraftgamelevel`.`gameid` <> 2890) and (`skillcraftgamelevel`.`gameid` <> 3343) and (`skillcraftgamelevel`.`gameid` <> 3373) and (`skillcraftgamelevel`.`gameid` <> 3556) and (`skillcraftgamelevel`.`gameid` <> 3692) and (`skillcraftgamelevel`.`gameid` <> 3719) and (`skillcraftgamelevel`.`gameid` <> 3724) and (`skillcraftgamelevel`.`gameid` <> 3776) and (`skillcraftgamelevel`.`gameid` <> 3819) and (`skillcraftgamelevel`.`gameid` <> 4062) and (`skillcraftgamelevel`.`gameid` <> 4126) and (`skillcraftgamelevel`.`gameid` <> 4210) and (`skillcraftgamelevel`.`gameid` <> 4264) and (`skillcraftgamelevel`.`gameid` <> 4294) and (`skillcraftgamelevel`.`gameid` <> 4331) and (`skillcraftgamelevel`.`gameid` <> 4400) and (`skillcraftgamelevel`.`gameid` <> 4566) and (`skillcraftgamelevel`.`gameid` <> 4604) and (`skillcraftgamelevel`.`gameid` <> 4689) and (`skillcraftgamelevel`.`gameid` <> 4851) and (`skillcraftgamelevel`.`gameid` <> 4966) and (`skillcraftgamelevel`.`gameid` <> 5092) and (`skillcraftgamelevel`.`gameid` <> 5349) and (`skillcraftgamelevel`.`gameid` <> 5591) and (`skillcraftgamelevel`.`gameid` <> 6013) and (`skillcraftgamelevel`.`gameid` <> 6035) and (`skillcraftgamelevel`.`gameid` <> 6178) and (`skillcraftgamelevel`.`gameid` <> 6270) and (`skillcraftgamelevel`.`gameid` <> 6701) and (`skillcraftgamelevel`.`gameid` <> 6941) and (`skillcraftgamelevel`.`gameid` <> 6957) and (`skillcraftgamelevel`.`gameid` <> 7078) and (`skillcraftgamelevel`.`gameid` <> 7209) and (`skillcraftgamelevel`.`gameid` <> 7570) and (`skillcraftgamelevel`.`gameid` <> 7599) and (`skillcraftgamelevel`.`gameid` <> 7607) and (`skillcraftgamelevel`.`gameid` <> 7626) and (`skillcraftgamelevel`.`gameid` <> 763) and (`skillcraftgamelevel`.`gameid` <> 7744) and (`skillcraftgamelevel`.`gameid` <> 7779) and (`skillcraftgamelevel`.`gameid` <> 7784) and (`skillcraftgamelevel`.`gameid` <> 8035) and (`skillcraftgamelevel`.`gameid` <> 8142) and (`skillcraftgamelevel`.`gameid` <> 8449) and (`skillcraftgamelevel`.`gameid` <> 8469) and (`skillcraftgamelevel`.`gameid` <> 8656) and (`skillcraftgamelevel`.`gameid` <> 9248) and (`skillcraftgamelevel`.`gameid` <> 977) and (`skillcraftgamelevel`.`gameid` <> 237) and (`skillcraftgamelevel`.`gameid` <> 1155) and (`skillcraftgamelevel`.`gameid` <> 2205) and (`skillcraftgamelevel`.`gameid` <> 7136) and (`skillcraftgamelevel`.`gameid` <> 8425) and (`skillcraftgamelevel`.`gameid` <> 8863) and (`skillcraftgamelevel`.`gameid` <> 3574) and (`skillcraftgamelevel`.`gameid` <> 1001) and (`skillcraftgamelevel`.`gameid` <> 1003) and (`skillcraftgamelevel`.`gameid` <> 1007) and (`skillcraftgamelevel`.`gameid` <> 1038) and (`skillcraftgamelevel`.`gameid` <> 1045) and (`skillcraftgamelevel`.`gameid` <> 1057) and (`skillcraftgamelevel`.`gameid` <> 1087) and (`skillcraftgamelevel`.`gameid` <> 1090) and (`skillcraftgamelevel`.`gameid` <> 1095) and (`skillcraftgamelevel`.`gameid` <> 1134) and (`skillcraftgamelevel`.`gameid` <> 1139) and (`skillcraftgamelevel`.`gameid` <> 1151) and (`skillcraftgamelevel`.`gameid` <> 1157) and (`skillcraftgamelevel`.`gameid` <> 1185) and (`skillcraftgamelevel`.`gameid` <> 1191) and (`skillcraftgamelevel`.`gameid` <> 1201) and (`skillcraftgamelevel`.`gameid` <> 1220) and (`skillcraftgamelevel`.`gameid` <> 1234) and (`skillcraftgamelevel`.`gameid` <> 124) and (`skillcraftgamelevel`.`gameid` <> 1257) and (`skillcraftgamelevel`.`gameid` <> 128) and (`skillcraftgamelevel`.`gameid` <> 1284) and (`skillcraftgamelevel`.`gameid` <> 1305) and (`skillcraftgamelevel`.`gameid` <> 135) and (`skillcraftgamelevel`.`gameid` <> 1374) and (`skillcraftgamelevel`.`gameid` <> 1396) and (`skillcraftgamelevel`.`gameid` <> 1415) and (`skillcraftgamelevel`.`gameid` <> 1435) and (`skillcraftgamelevel`.`gameid` <> 1437) and (`skillcraftgamelevel`.`gameid` <> 1450) and (`skillcraftgamelevel`.`gameid` <> 1456) and (`skillcraftgamelevel`.`gameid` <> 1461) and (`skillcraftgamelevel`.`gameid` <> 1466) and (`skillcraftgamelevel`.`gameid` <> 1471) and (`skillcraftgamelevel`.`gameid` <> 1528) and (`skillcraftgamelevel`.`gameid` <> 1540) and (`skillcraftgamelevel`.`gameid` <> 1548) and (`skillcraftgamelevel`.`gameid` <> 1560) and (`skillcraftgamelevel`.`gameid` <> 1572) and (`skillcraftgamelevel`.`gameid` <> 1593) and (`skillcraftgamelevel`.`gameid` <> 1614) and (`skillcraftgamelevel`.`gameid` <> 1631) and (`skillcraftgamelevel`.`gameid` <> 1635) and (`skillcraftgamelevel`.`gameid` <> 1643) and (`skillcraftgamelevel`.`gameid` <> 1647) and (`skillcraftgamelevel`.`gameid` <> 1668) and (`skillcraftgamelevel`.`gameid` <> 1682) and (`skillcraftgamelevel`.`gameid` <> 1729) and (`skillcraftgamelevel`.`gameid` <> 1739) and (`skillcraftgamelevel`.`gameid` <> 1740) and (`skillcraftgamelevel`.`gameid` <> 1741) and (`skillcraftgamelevel`.`gameid` <> 1764) and (`skillcraftgamelevel`.`gameid` <> 1777) and (`skillcraftgamelevel`.`gameid` <> 1800) and (`skillcraftgamelevel`.`gameid` <> 1808) and (`skillcraftgamelevel`.`gameid` <> 1815) and (`skillcraftgamelevel`.`gameid` <> 1831) and (`skillcraftgamelevel`.`gameid` <> 1833) and (`skillcraftgamelevel`.`gameid` <> 1835) and (`skillcraftgamelevel`.`gameid` <> 1838) and (`skillcraftgamelevel`.`gameid` <> 1842) and (`skillcraftgamelevel`.`gameid` <> 1843) and (`skillcraftgamelevel`.`gameid` <> 1871) and (`skillcraftgamelevel`.`gameid` <> 1880) and (`skillcraftgamelevel`.`gameid` <> 1884) and (`skillcraftgamelevel`.`gameid` <> 1898) and (`skillcraftgamelevel`.`gameid` <> 1931) and (`skillcraftgamelevel`.`gameid` <> 1941) and (`skillcraftgamelevel`.`gameid` <> 1950) and (`skillcraftgamelevel`.`gameid` <> 1965) and (`skillcraftgamelevel`.`gameid` <> 1978) and (`skillcraftgamelevel`.`gameid` <> 1990) and (`skillcraftgamelevel`.`gameid` <> 2002) and (`skillcraftgamelevel`.`gameid` <> 2010) and (`skillcraftgamelevel`.`gameid` <> 2011) and (`skillcraftgamelevel`.`gameid` <> 2015) and (`skillcraftgamelevel`.`gameid` <> 2016) and (`skillcraftgamelevel`.`gameid` <> 2026) and (`skillcraftgamelevel`.`gameid` <> 2027) and (`skillcraftgamelevel`.`gameid` <> 2032) and (`skillcraftgamelevel`.`gameid` <> 2033) and (`skillcraftgamelevel`.`gameid` <> 2038) and (`skillcraftgamelevel`.`gameid` <> 2053) and (`skillcraftgamelevel`.`gameid` <> 2057) and (`skillcraftgamelevel`.`gameid` <> 2060) and (`skillcraftgamelevel`.`gameid` <> 2111) and (`skillcraftgamelevel`.`gameid` <> 2126) and (`skillcraftgamelevel`.`gameid` <> 2148) and (`skillcraftgamelevel`.`gameid` <> 2155) and (`skillcraftgamelevel`.`gameid` <> 2173) and (`skillcraftgamelevel`.`gameid` <> 2179) and (`skillcraftgamelevel`.`gameid` <> 2189) and (`skillcraftgamelevel`.`gameid` <> 2196) and (`skillcraftgamelevel`.`gameid` <> 2206) and (`skillcraftgamelevel`.`gameid` <> 221) and (`skillcraftgamelevel`.`gameid` <> 2251) and (`skillcraftgamelevel`.`gameid` <> 2262) and (`skillcraftgamelevel`.`gameid` <> 2272) and (`skillcraftgamelevel`.`gameid` <> 2292) and (`skillcraftgamelevel`.`gameid` <> 2293) and (`skillcraftgamelevel`.`gameid` <> 2316) and (`skillcraftgamelevel`.`gameid` <> 2322) and (`skillcraftgamelevel`.`gameid` <> 2326) and (`skillcraftgamelevel`.`gameid` <> 2337) and (`skillcraftgamelevel`.`gameid` <> 2344) and (`skillcraftgamelevel`.`gameid` <> 2347) and (`skillcraftgamelevel`.`gameid` <> 2357) and (`skillcraftgamelevel`.`gameid` <> 2359) and (`skillcraftgamelevel`.`gameid` <> 2386) and (`skillcraftgamelevel`.`gameid` <> 2426) and (`skillcraftgamelevel`.`gameid` <> 2427) and (`skillcraftgamelevel`.`gameid` <> 2452) and (`skillcraftgamelevel`.`gameid` <> 2459) and (`skillcraftgamelevel`.`gameid` <> 2503) and (`skillcraftgamelevel`.`gameid` <> 2507) and (`skillcraftgamelevel`.`gameid` <> 2511) and (`skillcraftgamelevel`.`gameid` <> 2513) and (`skillcraftgamelevel`.`gameid` <> 2535) and (`skillcraftgamelevel`.`gameid` <> 254) and (`skillcraftgamelevel`.`gameid` <> 2556) and (`skillcraftgamelevel`.`gameid` <> 2569) and (`skillcraftgamelevel`.`gameid` <> 2585) and (`skillcraftgamelevel`.`gameid` <> 261) and (`skillcraftgamelevel`.`gameid` <> 2681) and (`skillcraftgamelevel`.`gameid` <> 2687) and (`skillcraftgamelevel`.`gameid` <> 2728) and (`skillcraftgamelevel`.`gameid` <> 2747) and (`skillcraftgamelevel`.`gameid` <> 2753) and (`skillcraftgamelevel`.`gameid` <> 2761) and (`skillcraftgamelevel`.`gameid` <> 2800) and (`skillcraftgamelevel`.`gameid` <> 2805) and (`skillcraftgamelevel`.`gameid` <> 2836) and (`skillcraftgamelevel`.`gameid` <> 2847) and (`skillcraftgamelevel`.`gameid` <> 2860) and (`skillcraftgamelevel`.`gameid` <> 2879) and (`skillcraftgamelevel`.`gameid` <> 293) and (`skillcraftgamelevel`.`gameid` <> 2996) and (`skillcraftgamelevel`.`gameid` <> 3001) and (`skillcraftgamelevel`.`gameid` <> 3030) and (`skillcraftgamelevel`.`gameid` <> 3032) and (`skillcraftgamelevel`.`gameid` <> 3038) and (`skillcraftgamelevel`.`gameid` <> 3060) and (`skillcraftgamelevel`.`gameid` <> 3085) and (`skillcraftgamelevel`.`gameid` <> 3100) and (`skillcraftgamelevel`.`gameid` <> 3109) and (`skillcraftgamelevel`.`gameid` <> 3112) and (`skillcraftgamelevel`.`gameid` <> 3113) and (`skillcraftgamelevel`.`gameid` <> 3119) and (`skillcraftgamelevel`.`gameid` <> 3148) and (`skillcraftgamelevel`.`gameid` <> 3150) and (`skillcraftgamelevel`.`gameid` <> 3160) and (`skillcraftgamelevel`.`gameid` <> 3174) and (`skillcraftgamelevel`.`gameid` <> 3176) and (`skillcraftgamelevel`.`gameid` <> 3209) and (`skillcraftgamelevel`.`gameid` <> 3217) and (`skillcraftgamelevel`.`gameid` <> 3229) and (`skillcraftgamelevel`.`gameid` <> 323) and (`skillcraftgamelevel`.`gameid` <> 3245) and (`skillcraftgamelevel`.`gameid` <> 3266) and (`skillcraftgamelevel`.`gameid` <> 3280) and (`skillcraftgamelevel`.`gameid` <> 3293) and (`skillcraftgamelevel`.`gameid` <> 3371) and (`skillcraftgamelevel`.`gameid` <> 3409) and (`skillcraftgamelevel`.`gameid` <> 3456) and (`skillcraftgamelevel`.`gameid` <> 3501) and (`skillcraftgamelevel`.`gameid` <> 3517) and (`skillcraftgamelevel`.`gameid` <> 3536) and (`skillcraftgamelevel`.`gameid` <> 3557) and (`skillcraftgamelevel`.`gameid` <> 3562) and (`skillcraftgamelevel`.`gameid` <> 3576) and (`skillcraftgamelevel`.`gameid` <> 3582) and (`skillcraftgamelevel`.`gameid` <> 3588) and (`skillcraftgamelevel`.`gameid` <> 3608) and (`skillcraftgamelevel`.`gameid` <> 3611) and (`skillcraftgamelevel`.`gameid` <> 3692) and (`skillcraftgamelevel`.`gameid` <> 3699) and (`skillcraftgamelevel`.`gameid` <> 3709) and (`skillcraftgamelevel`.`gameid` <> 3739) and (`skillcraftgamelevel`.`gameid` <> 376) and (`skillcraftgamelevel`.`gameid` <> 380) and (`skillcraftgamelevel`.`gameid` <> 3805) and (`skillcraftgamelevel`.`gameid` <> 3817) and (`skillcraftgamelevel`.`gameid` <> 3818) and (`skillcraftgamelevel`.`gameid` <> 3820) and (`skillcraftgamelevel`.`gameid` <> 3828) and (`skillcraftgamelevel`.`gameid` <> 3832) and (`skillcraftgamelevel`.`gameid` <> 3838) and (`skillcraftgamelevel`.`gameid` <> 3877) and (`skillcraftgamelevel`.`gameid` <> 3879) and (`skillcraftgamelevel`.`gameid` <> 3893) and (`skillcraftgamelevel`.`gameid` <> 3895) and (`skillcraftgamelevel`.`gameid` <> 3928) and (`skillcraftgamelevel`.`gameid` <> 3930) and (`skillcraftgamelevel`.`gameid` <> 3944) and (`skillcraftgamelevel`.`gameid` <> 3957) and (`skillcraftgamelevel`.`gameid` <> 3970) and (`skillcraftgamelevel`.`gameid` <> 3978) and (`skillcraftgamelevel`.`gameid` <> 3987) and (`skillcraftgamelevel`.`gameid` <> 4020) and (`skillcraftgamelevel`.`gameid` <> 4037) and (`skillcraftgamelevel`.`gameid` <> 4038) and (`skillcraftgamelevel`.`gameid` <> 4046) and (`skillcraftgamelevel`.`gameid` <> 405) and (`skillcraftgamelevel`.`gameid` <> 4052) and (`skillcraftgamelevel`.`gameid` <> 4085) and (`skillcraftgamelevel`.`gameid` <> 4088) and (`skillcraftgamelevel`.`gameid` <> 4112) and (`skillcraftgamelevel`.`gameid` <> 4126) and (`skillcraftgamelevel`.`gameid` <> 419) and (`skillcraftgamelevel`.`gameid` <> 4192) and (`skillcraftgamelevel`.`gameid` <> 4196) and (`skillcraftgamelevel`.`gameid` <> 4199) and (`skillcraftgamelevel`.`gameid` <> 4202) and (`skillcraftgamelevel`.`gameid` <> 4233) and (`skillcraftgamelevel`.`gameid` <> 4241) and (`skillcraftgamelevel`.`gameid` <> 4242) and (`skillcraftgamelevel`.`gameid` <> 4253) and (`skillcraftgamelevel`.`gameid` <> 4257) and (`skillcraftgamelevel`.`gameid` <> 4264) and (`skillcraftgamelevel`.`gameid` <> 4288) and (`skillcraftgamelevel`.`gameid` <> 4297) and (`skillcraftgamelevel`.`gameid` <> 4305) and (`skillcraftgamelevel`.`gameid` <> 4308) and (`skillcraftgamelevel`.`gameid` <> 4347) and (`skillcraftgamelevel`.`gameid` <> 4360) and (`skillcraftgamelevel`.`gameid` <> 4362) and (`skillcraftgamelevel`.`gameid` <> 4373) and (`skillcraftgamelevel`.`gameid` <> 4387) and (`skillcraftgamelevel`.`gameid` <> 4395) and (`skillcraftgamelevel`.`gameid` <> 4398) and (`skillcraftgamelevel`.`gameid` <> 4463) and (`skillcraftgamelevel`.`gameid` <> 4478) and (`skillcraftgamelevel`.`gameid` <> 4484) and (`skillcraftgamelevel`.`gameid` <> 4490) and (`skillcraftgamelevel`.`gameid` <> 4498) and (`skillcraftgamelevel`.`gameid` <> 4501) and (`skillcraftgamelevel`.`gameid` <> 4518) and (`skillcraftgamelevel`.`gameid` <> 4523) and (`skillcraftgamelevel`.`gameid` <> 4549) and (`skillcraftgamelevel`.`gameid` <> 4554) and (`skillcraftgamelevel`.`gameid` <> 4560) and (`skillcraftgamelevel`.`gameid` <> 4562) and (`skillcraftgamelevel`.`gameid` <> 4566) and (`skillcraftgamelevel`.`gameid` <> 4576) and (`skillcraftgamelevel`.`gameid` <> 4584) and (`skillcraftgamelevel`.`gameid` <> 4588) and (`skillcraftgamelevel`.`gameid` <> 460) and (`skillcraftgamelevel`.`gameid` <> 4618) and (`skillcraftgamelevel`.`gameid` <> 4620) and (`skillcraftgamelevel`.`gameid` <> 4624) and (`skillcraftgamelevel`.`gameid` <> 4625) and (`skillcraftgamelevel`.`gameid` <> 463) and (`skillcraftgamelevel`.`gameid` <> 4656) and (`skillcraftgamelevel`.`gameid` <> 4689) and (`skillcraftgamelevel`.`gameid` <> 4748) and (`skillcraftgamelevel`.`gameid` <> 4749) and (`skillcraftgamelevel`.`gameid` <> 4782) and (`skillcraftgamelevel`.`gameid` <> 4821) and (`skillcraftgamelevel`.`gameid` <> 483) and (`skillcraftgamelevel`.`gameid` <> 4851) and (`skillcraftgamelevel`.`gameid` <> 4852) and (`skillcraftgamelevel`.`gameid` <> 4903) and (`skillcraftgamelevel`.`gameid` <> 4916) and (`skillcraftgamelevel`.`gameid` <> 4939) and (`skillcraftgamelevel`.`gameid` <> 495) and (`skillcraftgamelevel`.`gameid` <> 4952) and (`skillcraftgamelevel`.`gameid` <> 4956) and (`skillcraftgamelevel`.`gameid` <> 4962) and (`skillcraftgamelevel`.`gameid` <> 4966) and (`skillcraftgamelevel`.`gameid` <> 4986) and (`skillcraftgamelevel`.`gameid` <> 5055) and (`skillcraftgamelevel`.`gameid` <> 5081) and (`skillcraftgamelevel`.`gameid` <> 5116) and (`skillcraftgamelevel`.`gameid` <> 5127) and (`skillcraftgamelevel`.`gameid` <> 5132) and (`skillcraftgamelevel`.`gameid` <> 516) and (`skillcraftgamelevel`.`gameid` <> 518) and (`skillcraftgamelevel`.`gameid` <> 5181) and (`skillcraftgamelevel`.`gameid` <> 5185) and (`skillcraftgamelevel`.`gameid` <> 5196) and (`skillcraftgamelevel`.`gameid` <> 5236) and (`skillcraftgamelevel`.`gameid` <> 5237) and (`skillcraftgamelevel`.`gameid` <> 5270) and (`skillcraftgamelevel`.`gameid` <> 5280) and (`skillcraftgamelevel`.`gameid` <> 5281) and (`skillcraftgamelevel`.`gameid` <> 5286) and (`skillcraftgamelevel`.`gameid` <> 5308) and (`skillcraftgamelevel`.`gameid` <> 5313) and (`skillcraftgamelevel`.`gameid` <> 5328) and (`skillcraftgamelevel`.`gameid` <> 533) and (`skillcraftgamelevel`.`gameid` <> 5347) and (`skillcraftgamelevel`.`gameid` <> 541) and (`skillcraftgamelevel`.`gameid` <> 5411) and (`skillcraftgamelevel`.`gameid` <> 5480) and (`skillcraftgamelevel`.`gameid` <> 5482) and (`skillcraftgamelevel`.`gameid` <> 5584) and (`skillcraftgamelevel`.`gameid` <> 5677) and (`skillcraftgamelevel`.`gameid` <> 5705) and (`skillcraftgamelevel`.`gameid` <> 571) and (`skillcraftgamelevel`.`gameid` <> 5712) and (`skillcraftgamelevel`.`gameid` <> 5734) and (`skillcraftgamelevel`.`gameid` <> 5763) and (`skillcraftgamelevel`.`gameid` <> 5779) and (`skillcraftgamelevel`.`gameid` <> 5813) and (`skillcraftgamelevel`.`gameid` <> 583) and (`skillcraftgamelevel`.`gameid` <> 5863) and (`skillcraftgamelevel`.`gameid` <> 5869) and (`skillcraftgamelevel`.`gameid` <> 5891) and (`skillcraftgamelevel`.`gameid` <> 5949) and (`skillcraftgamelevel`.`gameid` <> 5974) and (`skillcraftgamelevel`.`gameid` <> 5976) and (`skillcraftgamelevel`.`gameid` <> 5984) and (`skillcraftgamelevel`.`gameid` <> 5994) and (`skillcraftgamelevel`.`gameid` <> 6141) and (`skillcraftgamelevel`.`gameid` <> 6150) and (`skillcraftgamelevel`.`gameid` <> 6151) and (`skillcraftgamelevel`.`gameid` <> 6178) and (`skillcraftgamelevel`.`gameid` <> 618) and (`skillcraftgamelevel`.`gameid` <> 6230) and (`skillcraftgamelevel`.`gameid` <> 6259) and (`skillcraftgamelevel`.`gameid` <> 6284) and (`skillcraftgamelevel`.`gameid` <> 6292) and (`skillcraftgamelevel`.`gameid` <> 6300) and (`skillcraftgamelevel`.`gameid` <> 6307) and (`skillcraftgamelevel`.`gameid` <> 6333) and (`skillcraftgamelevel`.`gameid` <> 6362) and (`skillcraftgamelevel`.`gameid` <> 6366) and (`skillcraftgamelevel`.`gameid` <> 6391) and (`skillcraftgamelevel`.`gameid` <> 64) and (`skillcraftgamelevel`.`gameid` <> 6410) and (`skillcraftgamelevel`.`gameid` <> 644) and (`skillcraftgamelevel`.`gameid` <> 6447) and (`skillcraftgamelevel`.`gameid` <> 6486) and (`skillcraftgamelevel`.`gameid` <> 6487) and (`skillcraftgamelevel`.`gameid` <> 6493) and (`skillcraftgamelevel`.`gameid` <> 6534) and (`skillcraftgamelevel`.`gameid` <> 6540) and (`skillcraftgamelevel`.`gameid` <> 6541) and (`skillcraftgamelevel`.`gameid` <> 6544) and (`skillcraftgamelevel`.`gameid` <> 6556) and (`skillcraftgamelevel`.`gameid` <> 657) and (`skillcraftgamelevel`.`gameid` <> 6575) and (`skillcraftgamelevel`.`gameid` <> 6582) and (`skillcraftgamelevel`.`gameid` <> 6602) and (`skillcraftgamelevel`.`gameid` <> 6604) and (`skillcraftgamelevel`.`gameid` <> 6636) and (`skillcraftgamelevel`.`gameid` <> 6702) and (`skillcraftgamelevel`.`gameid` <> 6719) and (`skillcraftgamelevel`.`gameid` <> 6743) and (`skillcraftgamelevel`.`gameid` <> 6751) and (`skillcraftgamelevel`.`gameid` <> 6780) and (`skillcraftgamelevel`.`gameid` <> 6787) and (`skillcraftgamelevel`.`gameid` <> 6795) and (`skillcraftgamelevel`.`gameid` <> 6941) and (`skillcraftgamelevel`.`gameid` <> 6955) and (`skillcraftgamelevel`.`gameid` <> 6984) and (`skillcraftgamelevel`.`gameid` <> 7030) and (`skillcraftgamelevel`.`gameid` <> 7088) and (`skillcraftgamelevel`.`gameid` <> 7092) and (`skillcraftgamelevel`.`gameid` <> 7104) and (`skillcraftgamelevel`.`gameid` <> 7106) and (`skillcraftgamelevel`.`gameid` <> 7130) and (`skillcraftgamelevel`.`gameid` <> 7143) and (`skillcraftgamelevel`.`gameid` <> 7167) and (`skillcraftgamelevel`.`gameid` <> 7175) and (`skillcraftgamelevel`.`gameid` <> 7202) and (`skillcraftgamelevel`.`gameid` <> 721) and (`skillcraftgamelevel`.`gameid` <> 7214) and (`skillcraftgamelevel`.`gameid` <> 727) and (`skillcraftgamelevel`.`gameid` <> 7280) and (`skillcraftgamelevel`.`gameid` <> 734) and (`skillcraftgamelevel`.`gameid` <> 740) and (`skillcraftgamelevel`.`gameid` <> 7401) and (`skillcraftgamelevel`.`gameid` <> 7418) and (`skillcraftgamelevel`.`gameid` <> 7422) and (`skillcraftgamelevel`.`gameid` <> 7425) and (`skillcraftgamelevel`.`gameid` <> 7427) and (`skillcraftgamelevel`.`gameid` <> 7449) and (`skillcraftgamelevel`.`gameid` <> 7472) and (`skillcraftgamelevel`.`gameid` <> 7534) and (`skillcraftgamelevel`.`gameid` <> 7539) and (`skillcraftgamelevel`.`gameid` <> 7556) and (`skillcraftgamelevel`.`gameid` <> 7589) and (`skillcraftgamelevel`.`gameid` <> 7596) and (`skillcraftgamelevel`.`gameid` <> 7601) and (`skillcraftgamelevel`.`gameid` <> 7626) and (`skillcraftgamelevel`.`gameid` <> 763) and (`skillcraftgamelevel`.`gameid` <> 7670) and (`skillcraftgamelevel`.`gameid` <> 7671) and (`skillcraftgamelevel`.`gameid` <> 7708) and (`skillcraftgamelevel`.`gameid` <> 7710) and (`skillcraftgamelevel`.`gameid` <> 7724) and (`skillcraftgamelevel`.`gameid` <> 773) and (`skillcraftgamelevel`.`gameid` <> 7765) and (`skillcraftgamelevel`.`gameid` <> 7781) and (`skillcraftgamelevel`.`gameid` <> 7796) and (`skillcraftgamelevel`.`gameid` <> 7798) and (`skillcraftgamelevel`.`gameid` <> 78) and (`skillcraftgamelevel`.`gameid` <> 7822) and (`skillcraftgamelevel`.`gameid` <> 7839) and (`skillcraftgamelevel`.`gameid` <> 7872) and (`skillcraftgamelevel`.`gameid` <> 7880) and (`skillcraftgamelevel`.`gameid` <> 7892) and (`skillcraftgamelevel`.`gameid` <> 7915) and (`skillcraftgamelevel`.`gameid` <> 7951) and (`skillcraftgamelevel`.`gameid` <> 7965) and (`skillcraftgamelevel`.`gameid` <> 7983) and (`skillcraftgamelevel`.`gameid` <> 8034) and (`skillcraftgamelevel`.`gameid` <> 804) and (`skillcraftgamelevel`.`gameid` <> 805) and (`skillcraftgamelevel`.`gameid` <> 8058) and (`skillcraftgamelevel`.`gameid` <> 8123) and (`skillcraftgamelevel`.`gameid` <> 815) and (`skillcraftgamelevel`.`gameid` <> 8153) and (`skillcraftgamelevel`.`gameid` <> 8156) and (`skillcraftgamelevel`.`gameid` <> 8169) and (`skillcraftgamelevel`.`gameid` <> 82) and (`skillcraftgamelevel`.`gameid` <> 8209) and (`skillcraftgamelevel`.`gameid` <> 827) and (`skillcraftgamelevel`.`gameid` <> 828) and (`skillcraftgamelevel`.`gameid` <> 8301) and (`skillcraftgamelevel`.`gameid` <> 832) and (`skillcraftgamelevel`.`gameid` <> 8330) and (`skillcraftgamelevel`.`gameid` <> 8345) and (`skillcraftgamelevel`.`gameid` <> 8449) and (`skillcraftgamelevel`.`gameid` <> 8464) and (`skillcraftgamelevel`.`gameid` <> 8465) and (`skillcraftgamelevel`.`gameid` <> 8484) and (`skillcraftgamelevel`.`gameid` <> 850) and (`skillcraftgamelevel`.`gameid` <> 853) and (`skillcraftgamelevel`.`gameid` <> 8588) and (`skillcraftgamelevel`.`gameid` <> 862) and (`skillcraftgamelevel`.`gameid` <> 8626) and (`skillcraftgamelevel`.`gameid` <> 8650) and (`skillcraftgamelevel`.`gameid` <> 8679) and (`skillcraftgamelevel`.`gameid` <> 868) and (`skillcraftgamelevel`.`gameid` <> 8693) and (`skillcraftgamelevel`.`gameid` <> 8716) and (`skillcraftgamelevel`.`gameid` <> 8723) and (`skillcraftgamelevel`.`gameid` <> 8772) and (`skillcraftgamelevel`.`gameid` <> 8811) and (`skillcraftgamelevel`.`gameid` <> 8816) and (`skillcraftgamelevel`.`gameid` <> 8850) and (`skillcraftgamelevel`.`gameid` <> 8873) and (`skillcraftgamelevel`.`gameid` <> 8914) and (`skillcraftgamelevel`.`gameid` <> 8921) and (`skillcraftgamelevel`.`gameid` <> 8930) and (`skillcraftgamelevel`.`gameid` <> 894) and (`skillcraftgamelevel`.`gameid` <> 8956) and (`skillcraftgamelevel`.`gameid` <> 8968) and (`skillcraftgamelevel`.`gameid` <> 899) and (`skillcraftgamelevel`.`gameid` <> 9004) and (`skillcraftgamelevel`.`gameid` <> 9054) and (`skillcraftgamelevel`.`gameid` <> 9089) and (`skillcraftgamelevel`.`gameid` <> 9106) and (`skillcraftgamelevel`.`gameid` <> 9123) and (`skillcraftgamelevel`.`gameid` <> 914) and (`skillcraftgamelevel`.`gameid` <> 9149) and (`skillcraftgamelevel`.`gameid` <> 9211) and (`skillcraftgamelevel`.`gameid` <> 9239) and (`skillcraftgamelevel`.`gameid` <> 938) and (`skillcraftgamelevel`.`gameid` <> 950) and (`skillcraftgamelevel`.`gameid` <> 951) and (`skillcraftgamelevel`.`gameid` <> 952) and (`skillcraftgamelevel`.`gameid` <> 955) and (`skillcraftgamelevel`.`gameid` <> 964) and (`skillcraftgamelevel`.`gameid` <> 968) and (`skillcraftgamelevel`.`gameid` <> 990) and (`skillcraftgamelevel`.`gameid` <> 994) and (`skillcraftgamelevel`.`gameid` <> 999) and (`skillcraftgamelevel`.`gameid` <> 10013) and (`skillcraftgamelevel`.`gameid` <> 10012) and (`skillcraftgamelevel`.`gameid` <> 10009) and (`skillcraftgamelevel`.`gameid` <> 10008) and (`skillcraftgamelevel`.`gameid` <> 10007) and (`skillcraftgamelevel`.`gameid` <> 10006) and (`skillcraftgamelevel`.`gameid` <> 10004) and (`skillcraftgamelevel`.`gameid` <> 10003) and (`skillcraftgamelevel`.`gameid` <> 10002) and (`skillcraftgamelevel`.`gameid` <> 10000) and (`skillcraftgamelevel`.`gameid` <> 10018) and (`skillcraftgamelevel`.`gameid` <> 10020) and (`skillcraftgamelevel`.`gameid` <> 10024) and (`skillcraftgamelevel`.`gameid` <> 10026) and (`skillcraftgamelevel`.`gameid` <> 10027) and (`skillcraftgamelevel`.`gameid` <> 10028) and (`skillcraftgamelevel`.`gameid` <> 10029) and (`skillcraftgamelevel`.`gameid` <> 10030) and (`skillcraftgamelevel`.`gameid` <> 10031) and (`skillcraftgamelevel`.`gameid` <> 10032) and (`skillcraftgamelevel`.`gameid` <> 10033) and (`skillcraftgamelevel`.`gameid` <> 10034) and (`skillcraftgamelevel`.`gameid` <> 10036) and (`skillcraftgamelevel`.`gameid` <> 10037) and (`skillcraftgamelevel`.`gameid` <> 10038) and (`skillcraftgamelevel`.`gameid` <> 10039) and (`skillcraftgamelevel`.`gameid` <> 10042) and (`skillcraftgamelevel`.`gameid` <> 10045) and (`skillcraftgamelevel`.`gameid` <> 10046) and (`skillcraftgamelevel`.`gameid` <> 10047) and (`skillcraftgamelevel`.`gameid` <> 10050) and (`skillcraftgamelevel`.`gameid` <> 10053) and (`skillcraftgamelevel`.`gameid` <> 10056) and (`skillcraftgamelevel`.`gameid` <> 10057) and (`skillcraftgamelevel`.`gameid` <> 10058) and (`skillcraftgamelevel`.`gameid` <> 10059) and (`skillcraftgamelevel`.`gameid` <> 10060) and (`skillcraftgamelevel`.`gameid` <> 10061) and (`skillcraftgamelevel`.`gameid` <> 10064) and (`skillcraftgamelevel`.`gameid` <> 10065) and (`skillcraftgamelevel`.`gameid` <> 10066) and (`skillcraftgamelevel`.`gameid` <> 10068) and (`skillcraftgamelevel`.`gameid` <> 10071) and (`skillcraftgamelevel`.`gameid` <> 10019) and (`skillcraftgamelevel`.`gameid` <> 10063) and (`skillcraftgamelevel`.`gameid` <> 10069))


** characterName on survey-level describes the name of the account used to play the game!  IT IS NOT THE NAME OF THE PRO.  Below is a list of the pro players sought.

id,charactername, SoughtPlayer

10000,anyproPrime, anyproPrime.WE

10001,bbaboomprime, CheckPrime.WE

10002,RebornSAGA, choyafOu

10003,creatorprime, CreatorPrime.We

10004,nAni, dignitas.NaNiwa

10005,fnaticFenix, Fnatic_Fenix

10006,Bless, FOXLyn

10007,Ven, FOXSoccer

10008,nucleafOu, FXO_asd

10009,LeenockfOu, FXOLeenock

10010, Null, Null

10011,LiquidSheth, FXOSheth

10012,TheBestfOu, FXOTheBest

10013,GuMihofOu, GuMihofOu

10014,KimPD, HongUnPrime.WE

10015,IMLosirA, IMLosirA

10016,SAGAGamingB, IMMvp

10017,IMNesTea, IMNesTea

10018,IMYoDa, IMYoda

10019,IovShinyStar, IOvShinyStar

10020,EGHuk, Liquid'Huk

10021,LiquidJinro, Liquid'Jinro

10022,makaprime, MakaPrime.WE

10023,CPLMarineK, MarineKingPrime.We

10024,MaruPrime, MaruPrime.WE

10025,mouzThorZaIN, mouz.ThorZaIN

10026,동래구프로에쓰, MVP_DongRaeGu

10027,NULL, NULL

10028,엔에스피지니어스, MVP_Genius

10029,keenMvP, MVP_Keen

10030,CuteofOu,MVP_Noblesse

10031,oGsSniper, MVP_Sniper

10032,coLMVPTAiLS, MVP_TAiLS

10033,RAZERviOLet, MVP_viOLet

10034,NEXHack, NeNEXHack

10035,NEXTREME, NEXtreme

10036,"엔에스피불닭셔틀 ", NSHoSeo_Jjakji

10037,엔에스피테사다르, NSHoSeo_Tassadar

10038,oGsHyperdub, oGsHyperdub

10039,oGsInCa, oGsInCa

10040,Mug, oGsLuvsic

10041,oGsMC, oGsMC

10042,oGsNaDa, oGsNaDa

10043,oGsSuperNova, oGsSuperNova

10044,oGsTheWinD, oGsTheWind

10045,oGsTOP, oGsTOP

10046,oGsZenio, oGsZenio

10047,PoltPrime, PoltPrime.WE

10048,BcuzofuProS, Rain

10049,CPLSase, SaSe

10050,sCfOu, sCfOu

10051,Alicia, SlayerS_Alicia

10052,Kaiser, SlayerS_Boxer

10053,IMProtoss, SlayerS_Ganzi

10054,Immvp, SlayerS_MMA

10055,Zerg, Slayers_Ryung

10056,NEXtaeJa, SlayerS_Taeja

10057,창조의아침 ,SlayerS_YugiOh

10058,Bomber, ST_Bomber

10059,"스타테일큐리어스 ", ST_Curious

10060,티에스엘과일장수, ST_FruitDealer

10061,STJuly, ST_July

10062,TricksteR, ST_Trickster

10063,스타테일바이러스, ST_Virus

10064,aLivefOu, TSL_aLive

10065,"티에스엘클라이드 ", TSL_Clide

10066,티에스엘푸우, TSL_JYP

10067,TSLKiller, TSL_Killer

10068,NEXExcrement, ZeNEXByun

10069,슬레이어스코카, ZeNEXCoCa

10070,토너먼트칠십육, ZeNEXKyrix

10071,ZeNEXzerO, ZeNEXPuzzle

10072,LayZ, FXOsc

--- additions added by lee and scott

10073,anyproPrime, anyproPrime.WE

10074,choyafOu, choyafOu

10075,CreatorPrime, CreatorPrime.We

10076,nAni, dignitas.NaNiwa

10078,Ven, FOXSoccer

10079,NuclearfOu, FXO_asd

10080,LeenockfOu, FXOLeenock

10081,TheBestfOu, FXOTheBest

10082,GuMihofOu, GuMihofOu

10083,LiquidHuK, Liquid'Huk

10084,엠브이피테일즈, MVP_TAiLS

10085,viOLet, MVP_viOLet

10086,NEXHack, NeNEXHack

10087,Tassadar, NSHoSeo_Tassadar

10088,NaDa, oGsNaDa

10089,SlayerSGanzi, SlayerS_Ganzi

10090,NEXtaeJa, SlayerS_Taeja

10091,창조의아침,SlayerS_YugiOh

10092,STBomber, ST_Bomber

10093,TricksteR, ST_Trickster

10094,NEXPuzzle, ZeNEXPuzzle

10095,DreAm, MVP_Dream

10096,NEXtaeJa, SlayerS_Taeja

--last minute additions by Lee

Archive Folder 
id, charactername, SoughtPlayer, race

'''10000, anyproPrime, anyproPrime.WE,'''
10001, bbaboomprime, CheckPrime.WE, Zerg
'''10002, RebornSAGA, choyafOu'''
'''10003, creatorprime, CreatorPrime.We'''
'''10004, nAni, dignitas.NaNiwa'''
10005, fnaticFenix, Fnatic_Fenix, Terran
10006, Bless, FOXLyn, Terran'
'''10007, Ven, FOXSoccer'''
'''10008, nucleafOu, FXO_asd'''
'''10009, LeenockfOu, FXOLeenock'''
'''10010, Null, Null'''
10011, LiquidSheth, FXOSheth, Zerg
'''10012, TheBestfOu, FXOTheBest'''
'''10013, GuMihofOu, GuMihofOu,''' 
10014, KimPD, HongUnPrime.WE, Protoss
10015, IMLosirA, IMLosirA, Zerg
10016, SAGAGamingB, IMMvp, Terran
10017, IMNesTea, IMNesTea, Zerg
10018, IMYoDa, IMYoda, Terran
'''10019, IovShinyStar, IOvShinyStar'''
'''10020, EGHuk, Liquid'Huk, '''
10021, LiquidJinro, Liquid'Jinro, Terran
10022, makaprime, MakaPrime.WE, Terran
10023, CPLMarineK, MarineKingPrime.We, Terran
10024, MaruPrime, MaruPrime.WE, Terran
10025, mouzThorZaIN, mouz.ThorZaIN, Terran
10026, 동래구프로에쓰, MVP_DongRaeGu, Zerg
'''10027, NULL, NULL'''
10028, 엔에스피지니어스, MVP_Genius, Protoss
10029, keenMvP, MVP_Keen, Terran
10030, CuteofOu,MVP_Noblesse, Terran
'''10031, oGsSniper, MVP_Sniper'''
'''10032, coLMVPTAiLS, MVP_TAiLS'''
'''10033, RAZERviOLet, MVP_viOLet'''
'''10034, NEXHack, NeNEXHack,''' 
10035, NEXTREME, NEXtreme, Protoss
10036, "엔에스피불닭셔틀 ", NSHoSeo_Jjakji, Terran
'''10037, 엔에스피테사다르, NSHoSeo_Tassadar,''' 
10038, oGsHyperdub, oGsHyperdub, Terran
10039, oGsInCa, oGsInCa, Protoss
10040, Mug, oGsLuvsic, Zerg
10041, oGsMC, oGsMC, Protoss
'''10042, oGsNaDa, oGsNaDa'''
'''10043, oGsSuperNova, oGsSuperNova'''
10044, oGsTheWinD, oGsTheWind, Zerg
10045, oGsTOP, oGsTOP, Terran
10046, oGsZenio, oGsZenio, Zerg
10047, PoltPrime, PoltPrime.WE, Terran
10048, FnaticRain, Rain, Terran 
10049, CPLSase, SaSe, Protoss
10050, sCfOu, sCfOu, Terran
10051, Alicia, SlayerS_Alicia, Protoss
10052, Kaiser, SlayerS_Boxer, Terran
'''10053, IMProtoss, SlayerS_Ganzi'''
'''10054, Immvp, SlayerS_MMA'''
10055, Zerg, Slayers_Ryung, Terran
'''10056, NEXtaeJa, SlayerS_Taeja'''
'''10057, 창조의아침 ,SlayerS_YugiOh'''
'''10058, Bomber, ST_Bomber,''' 
10059, "스타테일큐리어스 ", ST_Curious, Zerg
10060, 티에스엘과일장수, ST_FruitDealer, Zerg
10061, STJuly, ST_July, Zerg
10062, TricksteR, ST_Trickster, Protoss
10063, 스타테일바이러스, ST_Virus, Terran
10064, aLivefOu, TSL_aLive, Terran
10065, "티에스엘클라이드 ", TSL_Clide, Terran
10066, 티에스엘푸우, TSL_JYP, Protoss
10067, TSLKiller, TSL_Killer, Protoss
10068, NEXExcrement, ZeNEXByun, Terran
10069, 슬레이어스코카, ZeNEXCoCa, Zerg
'''10070, 토너먼트칠십육, ZeNEXKyrix'''
'''10071, ZeNEXzerO, ZeNEXPuzzle'''
10072, LayZ, FXOsc, Terran
10073, anyproPrime, anyproPrime.WE, Protoss
10074, choyafOu, choyafOu, Protoss
10075, CreatorPrime, CreatorPrime.We, Protoss
10076, nAni, dignitas.NaNiwa, Protoss
10078, Ven, FOXSoccer, Zerg
10079, NuclearfOu, FXO_asd, Terran
10080, LeenockfOu, FXOLeenock, Zerg
10081, TheBestfOu, FXOTheBest, Terran
10082, GuMihofOu, GuMihofOu, Terran
10083, LiquidHuK, Liquid'Huk, Protoss
10084, 엠브이피테일즈, MVP_TAiLS, Protoss
10085, viOLet, MVP_viOLet, Zerg
10086, NEXHack, NeNEXHack, Terran
10087, Tassadar, NSHoSeo_Tassadar, Protoss
10088, NaDa, oGsNaDa, Terran
10089, SlayerSGanzi, SlayerS_Ganzi, Terran
10090, NEXtaeJa, SlayerS_Taeja, Terran
10091, 창조의아침, SlayerS_YugiOh, Zerg
10092, STBomber, ST_Bomber, Terran
10093, TricksteR, ST_Trickster, Protoss
10094, NEXPuzzle, ZeNEXPuzzle, Protoss
10095, DreAm, MVP_Dream, Zerg
'''10096, NEXtaeJa, SlayerS_Taeja'''


'''Bold''' = not in VerifyProReplay Folder. 
Race Counts out of 68:
Terran = 32
Protoss = 19
Zerg = 17


{{todo|Final checkup on screen dimensions|}}



CPSMicroMacro Done

* ave coordinates for both widescreen and fullscreen games, working with Joe and his script to ensure that our numbers make sense.  happy with screen dimension #s.  

got parameters for fixations

*Shift-clicks are timestamped immediately.
{{todo|updating map level|Joe Thompson}}
{{todo| break down CPSeveryone into micro/macro/screen/spam-Andrew|Joe Thompson}}
{{todo|verrify onscreenoffscreen|Joe Thompson}}
*added new dimensions
*radically modified script
% VIEWWIDTH = 42;
% LowerBound=-6.5;
% UpperBound=16;


*built a script to take a list of pro character names and file names and producing a sql call to insert relevant data into the survey level.   Two new scripts were needed.  RenameReplayFiles.m and InsertProGames.m

{{todo|Crawling: Download one replay from every professional player in Code A or S for last 3 seasons |Isaac Yeung, Alexander Lee}}

**unique Actions for 'a' commands,
    '250mm Strike Cannons (Thor)'    |Micro
    'Activate/Deactivate Auto-attack Structur'  |Micro
    'Activate/Deactivate Auto-repair (MULE)'   |Macro
    'Activate/Deactivate Auto-repair (SCV)'  |Macro
    'Archon Warp (High Templar or Dark Templa'|Macro
    'Arm Silo with Nuke (Ghost Academy)'| Macro
    'Assault Mode (Viking)'| Micro
    'Attack'| Micro
    'Attack (Bunker)'| Micro
    'Blink (Stalker)'| Micro
    'Burrow (Baneling)'|Micro
    'Burrow (Drone)'|Micro
    'Burrow (Hydralisk)'|Micro
    'Burrow (Infested Terran)'|Micro
    'Burrow (Infestor)'|Micro
    'Burrow (Queen)'|Micro
    'Burrow (Roach)'|Micro
    'Burrow (Ultralisk)'|Micro
    'Burrow (Zergling)'|Micro
    'Calldown Extra Supplies (Orbital Command'|Macro
    'Calldown MULE (Orbital Command)'|Macro
    'Cancel'|Micro
    'Cancel Brood Lord Morphing (Corruptor)'|Macro
    'Cancel Graviton Beam'|Micro
    'Cancel Greater Spire Upgrade (Spire)'|Macro
    'Cancel Hive Upgrade (Lair)'|Macro
    'Cancel Lair Upgrade (Hatchery)'|Macro
    'Cancel Orbital Command Upgrade (Command '|Macro
    'Cancel Overseer Morphing (Overlord)'|Macro
    'Cancel Planetary Fortress Upgrade (Comma'|Macro
    'Cancel Tac Nuclear Strike (Ghost)'|Micro
    'Cancel an Addon (Barracks)'|Macro
    'Cancel an Addon (Factory)'|Macro
    'Cancel an Addon (Starport)'|Macro
    'Chrono Boost (Nexus)'|Macro
    'Cloak (Banshee)'|Micro
    'Cloak (Ghost)'|Micro
    'Contaminate (Overseer)'|Micro
    'Corruption (Corruptor)'|Micro
    'Decloak (Banshee)'|Micro
    'Decloak (Ghost)'|Micro
    'EMP Round (Ghost)'|Micro
    'Explode (Baneling)'|Micro
    'Feedback (High Templar)'|Micro
    'Fighter Mode (Viking)'|Micro
    'Force Field (Sentry)'|Micro
    'Fungal Growth (Infestor)'|Micro
    'Gather Resources Protoss (Probe)'|Macro
    'Gather Resources Terran (SCV)'|Macro
    'Generate Creep (Overlord)'|Macro
    'Graviton Beam (Phoenix)'|Micro
    'Guardian Shield (Sentry)'|Micro
    'Halt (on building)'|Micro
    'Halt (on unit)'|Micro
    'Heal (Medivac)'|Micro
    'Hold fire' |Micro
    'Hold position' |Micro
    'Infested Terran (Infestor)'|Micro
    'Land (Barracks)'|Macro
    'Land (Command Center)'|Macro
    'Land (Factory)'|Macro
    'Land (Orbital Command)'|Macro
    'Land (Starport)'|Macro
    'Leave game'|N
    'Lift Off (Barracks)'|Macro
    'Lift Off (Command Center)'|Macro
    'Lift Off (Orbital Command)'|Macro
    'Lift Off (Starport)'|Macro
    'Load (Bunker)'|Micro
    'Load (Warp Prism)'|Micro
    'Load All(Command Center/Planetary Fortre'|MIcro/Macro
    'Lower Supply Depot (Supply Depot)'|Micro
    'Mass Recall (Mothership)'|Micro
    'Morph to Baneling (Zergling)'|Macro
    'Morph to Brood Lord (Corruptor)'|Macro
    'Morph to Overseer (Overlord)'|Macro
    'Move' |Micro
    'Mutate into Greater Spire (Spire)'|Macro
    'Mutate into a Gateway (Warp Gate)'|Macro
    'Neural Parasite (Infestor)'|Micro
    'Patrol'|Micro
    'Phasing Mode (Warp Prism)'|Micro
    'Psionic Storm (High Templar)'|Micro
    'Raiser Supply Depot (Supply Depot)'|Micro
    'Repair (MULE)'|Micro
    'Repair (SCV)'|Micro
    'Research Protoss Blink'|Macro
    'Research Protoss Charge'|Macro
    'Research Protoss Extended Thermal Lance'|Macro
    'Research Protoss Gravitic Booster'|Macro
    'Research Protoss Gravitic Drive'|Macro
    'Research Protoss Graviton Catapult'|Macro
    'Research Protoss Psionic Storm'|Macro
    'Research Protoss Warp Gate'|Macro
    'Research Terran 250mm Strike Cannons'|Macro
    'Research Terran Behemoth Reactor'|Macro
    'Research Terran Caduceus Reactor'|Macro
    'Research Terran Cloaking Field'|Macro
    'Research Terran Combat Shield'|Macro
    'Research Terran Concussive Shells'|Macro
    'Research Terran Corvid Reactor'|Macro
    'Research Terran Durable Materials'|Macro
    'Research Terran Infernal Pre-Igniter'|Macro
    'Research Terran Moebius Reactor'|Macro
    'Research Terran Nitro Packs'|Macro
    'Research Terran Personal Cloaking'|Macro
    'Research Terran Seeker Missile'|Macro
    'Research Terran Siege Tech'|Macro
    'Research Terran Stimpack'|Macro
    'Research Terran Weapon Refit'|Macro
    'Research Zerg Adrenal Glands'|Macro
    'Research Zerg Burrow'|Macro
    'Research Zerg Centrifugal Hooks'|Macro
    'Research Zerg Chitinous Plating'|Macro
    'Research Zerg Glial Reconstitution'|Macro
    'Research Zerg Grooved Snipes'|Macro
    'Research Zerg Metalic Boost'|Macro
    'Research Zerg Neural Parasite'|Macro
    'Research Zerg Pathogen Glands'|Macro
    'Research Zerg Pneumatized Carapace'|Macro
    'Research Zerg Tunneling Claws'|Macro
    'Research Zerg Ventral Sacks'|Macro
    'Return Cargo (Drone)'|Macro
    'Return Cargo (MULE)'|Macro
    'Return Cargo (Probe)'|Macro
    'Return Cargo (SCV)'|Macro
    'Root (Spine Crawler)'|Macro
    'Root (Spore Crawler)'|Macro
    'Salvage (Bunker)'|Macro
    'Scan Move'Micro
    'Scanner Sweep (Orbital Command)'|Micro
    'Seeker Missile (Raven)'|Micro
    'Set Alliance'|Macro
    'Set Rally Point (Command Center)'|Macro
    'Set Rally Point (Factory)'|Macro
    'Set Rally Point (Hatchery)'|Macro
    'Set Rally Point (Nexus)'|Macro
    'Set Worker Rally Point (Hatchery)'|Macro
    'Set rally point'|Macro
    'Siege Mode (Siege Tank)'|Micro
    'Sniper Round (Ghost)'|Micro
    'Spawn Changeling (Overseer)'|Micro
    'Spawn Creep Tumor (Queen)'|Macro
    'Spawn Larva (Queen)'|Macro
    'Stimpack (Bunker)'|Micro
    'Stimpack (Marauder)'|Micro
    'Stimpack (Mixed Units)'|Micro
    'Stop'|Micro
    'Stop (Bunker)'|Micro
    'Stop Generating Creep (Overlord)'|Macro
    'Tac Nuclear Strike (Ghost)'|Micro
    'Tank Mode (Siege Tank)'|Micro
    'Transfusion (Queen)'|Micro
    'Transport Mode (Warp Prism)'|Micro
    'Unburrow (Baneling)'|Micro
    'Unburrow (Drone)'|Micro
    'Unburrow (Hydralisk)'|Micro
    'Unburrow (Infestor)'|Micro
    'Unburrow (Queen)'|Micro
    'Unburrow (Roach)'|Micro
    'Unburrow (Ultralisk)'|Micro
    'Unburrow (Zergling)'|Micro
    'Unload All (Bunker)'|Micro
    'Unload All (Command Center/Planetary For'|Macro
    'Unload All (Nydus Worm)'|Micro
    'Unload All (Warp Prism)'|Micro
    'Unload All At (Medivac)'|Micro
    'Unload All At (Overlord)'|Micro
    'Unload All At (Warp Prism)'|Micro
    'Unload Unit (Bunker)'|Micro
    'Unload Unit (Command Center/Planetary Fo'|Macro
    'Unload Unit (Medivac)'|Micro
    'Unload Unit (Nydus Worm)'|Micro
    'Unload Unit (Overlord)'|Micro
    'Unload Unit (Warp Prism)'|Micro
    'Upgrade Protoss Air Armor 1'|Macro
    'Upgrade Protoss Air Armor 2'|Macro
    'Upgrade Protoss Air Armor 3'|Macro
    'Upgrade Protoss Air Weapons 1'|Macro
    'Upgrade Protoss Air Weapons 2'|Macro
    'Upgrade Protoss Air Weapons 3'|Macro
    'Upgrade Protoss Ground Armor 1'|Macro
    'Upgrade Protoss Ground Armor 2'|Macro
    'Upgrade Protoss Ground Armor 3'|Macro
    'Upgrade Protoss Ground Weapons 1'|Macro
    'Upgrade Protoss Ground Weapons 2'|Macro
    'Upgrade Protoss Ground Weapons 3'|Macro
    'Upgrade Protoss Shield 1'|Macro
    'Upgrade Protoss Shield 2'|Macro
    'Upgrade Protoss Shield 3'|Macro
    'Upgrade Terran Building Armor'|Macro
    'Upgrade Terran Hi-sec Auto Tracking'|Macro
    'Upgrade Terran Infantry Armor 1'|Macro
    'Upgrade Terran Infantry Armor 2'|Macro
    'Upgrade Terran Infantry Armor 3'|Macro
    'Upgrade Terran Infantry Weapons 1'|Macro
    'Upgrade Terran Infantry Weapons 2'|Macro
    'Upgrade Terran Infantry Weapons 3'|Macro
    'Upgrade Terran Neosteel Frame'|Macro
    'Upgrade Terran Ship Plating 1'|Macro
    'Upgrade Terran Ship Plating 2'|Macro
    'Upgrade Terran Ship Plating 3'|Macro
    'Upgrade Terran Ship Weapons 1'|Macro
    'Upgrade Terran Ship Weapons 2'|Macro
    'Upgrade Terran Ship Weapons 3'|Macro
    'Upgrade Terran Vehicle Plating 1'|Macro
    'Upgrade Terran Vehicle Plating 2'|Macro
    'Upgrade Terran Vehicle Plating 3'|Macro
    'Upgrade Terran Vehicle Weapons 1'|Macro
    'Upgrade Terran Vehicle Weapons 2'|Macro
    'Upgrade Terran Vehicle Weapons 3'|Macro
    'Upgrade Zerg Flyer Attacks 1'|Macro
    'Upgrade Zerg Flyer Attacks 2'|Macro
    'Upgrade Zerg Flyer Attacks 3'|Macro
    'Upgrade Zerg Flyer Carapace 1'|Macro
    'Upgrade Zerg Flyer Carapace 2'|Macro
    'Upgrade Zerg Flyer Carapace 3'|Macro
    'Upgrade Zerg Ground Carapace 1'|Macro
    'Upgrade Zerg Ground Carapace 2'|Macro
    'Upgrade Zerg Ground Carapace 3'|Macro
    'Upgrade Zerg Melee Attacks 1'|Macro
    'Upgrade Zerg Melee Attacks 2'|Macro
    'Upgrade Zerg Melee Attacks 3'|Macro
    'Upgrade Zerg Missile Attacks 1'|Macro
    'Upgrade Zerg Missile Attacks 2'|Macro
    'Upgrade Zerg Missile Attacks 3'|Macro
    'Upgrade to Orbital Command (Command Cent'|Macro
    'Upgrade to Planetary Fortress (Command C'|Macro
    'Upgrade to Warp Gate (Gateway)'|Macro
    'Uproot (Spine Crawler)'|Macro
    'Uproot (Spore Crawler)'|Macro
    'Use ability   5f01'|N
    'Use ability   6e00'|N
    'Use ability   7b42'|N
    'Use ability  12940'|N
    'Use ability  14442'|N
    'Use ability  15d09'|N
    'Use ability  17200'|N
    'Use ability  17801'|N
    'Use ability  17901'|N
    'Use ability  1fa0e'|N
    'Vortex (Mothership)'|Micro
    'Yamato Cannon (Battlecruiser)'|Micro
    'tab'|Micro

**Made some adjustments to the list. In the case of cancel, it's up in the air if you would wish to declare cancel construction of addons, morphing, etc as micro or macro as they are typically done for more strategic reasons more so than "Macro" reasons. Personally, I'd say cancelling is more of a micro type of action as it isn't done necessarily to construct further but for strategic minimization of losses. IE: Cancel broodlord move away, cancel add-on if under attack, etc.
--[[User: Isaac Yeung|Isaacy]] 14:39, 28 November 2011 (PST)

**Updated list with micro and macro, please check through it Bill or someeon with better knowledge of the meta game. Also anything with a question mark is either something I dont know what to categorize it as or am really unsure as to what the category is.
--[[User:Jozef Pisko-Dubienski|Jozef Pisko-Dubienski]] 10:54, 25 November 2011 (PST)
action=mysqlcheck(['SELECT action FROM skillcraft_survey.skillcraftcleanreplaylevel where actiontype=' sprintf('''%s''', 'a')]);
unique(action)
*Amount of games per each version which is not version 1.3.6.19269:

 count( gameid ):     version:
  1	            1.0.0.16117
  1	            1.0.1.16195
  4	            1.0.3.16291
  4	            1.1.2.16755
  8	            1.1.3.16939
  15	            1.2.0.17326
  1	            1.2.1.17682
  19	            1.2.2.17811
  5	            1.3.0.18092
  12	            1.3.1.18221
  38	            1.3.2.18317
  29	            1.3.3.18574
  176	            1.3.4.18701
  1	            1.3.5.19122
  151	            1.3.5.19132
  2	            1.4.0.19458
  3	            1.4.0.19595
--[[User:SMH29|SMH29]] 14:32, 3 November 2011 (PDT) 

*todo| On screen off screen -screen resolution x axis -full screen monitor x, this is now done for FULL SCREEN MONITORS, merely required review and testing, the addition of wide screen monitors will have to wait until we establish that the logic of all of this makes sense.
--[[User:Jozef Pisko-Dubienski|Jozef Pisko-Dubienski]] 16:48, 4 November 2011 (PDT)


*Games which are not from version 1.3.6.19269 per League:

 count( gameid ):    bracketLeague:
  97	            NULL
  12	            bronze
  103	            diamond
  52	            gold
  2	            grandmaster
  88	            master
  89	            platinum
  27	            silver

--[[User:SMH29|SMH29]] 4:52, 6 November 2011 (PDT) 

* Out of the handful of games I sampled I found 1 game for which it seemed likely that it was the same player. Gameid=2116, name was changed from iScake to oTLoveCake. 

--[[User:SMH29|SMH29]] 15:40, 7 November 2011 (PDT) 

*get Build/Train Per Second ,  RC/sel Per second, HK Per Second, and abilities Per Second

*games with a SP NOT= 1 or 2, chk
*gameids with other than 2 players chk
*should line up with
[playercount gameid]=mysql('SELECT count(player),gameid FROM `SkillcraftplayerLevel` group by gameid')
gameid(find(playercount~=2))

ans =

         463
        1117
        1415
        1843
        2387
        2739
        3719
        3724
        3776
        3819
        4126
        4210
        4264
        4294
        4331
        4604
        4851
        5092
        5591
        6035
        6957
        7209
        7553
        7570
        7599
        7784
        8035
        9248
*NON autoMM game for non GMasters: chk
* ~1v1
* bracketleague=null
* other bad games that are too short (<=5000 timestamp) 1155, 8425, 2205:  
*  Gs against computer:confirm
* distinct ids
 1036
        1117
        3280
        3335
        3776
        4014
         405
        4194
        4890
        5211
         543
        5635
        5974
        6105
        6270
        6292
        7167
        7779
        8449
        8915


*games < 100 rows: ([a b]=mysql(['SELECT min(rowid), max(rowid) FROM `skillcraft_survey`.`SkillcraftReplayLevel` group by gameid']);) chk
   77
         503
        1006
        3339
        3966
        4167





*鈦風之巔 gameid 3514 has a crazy map name that appears to be typhon peaks


[[User:MarkBlair|MarkBlair]] 14:03, 31 October 2011 (PDT)--
''moved from above''
<pre>
SELECT AVG( APM ) , bracketleague
FROM `SkillcraftPlayerLevel` , `skillcraft_survey`
WHERE gameid = ID
GROUP BY bracketleague
ORDER BY APM
LIMIT 0 , 30

---

AVG( APM ) 	bracketleague
60.2698 	bronze
74.8293 	silver
91.5886 	gold
109.5360 	platinum
132.8699 	diamond
161.0385 	master
209.5875 	grandmaster
112.1960 	NULL

</pre>

<pre>

SELECT bracketleague, count( * )
FROM `SkillcraftGameLevel` , `skillcraft_survey`
WHERE gameid = id
GROUP BY bracketleague
LIMIT 0 , 30 

---

bracketleague 	count( * )
NULL 	193
bronze 	188
silver 	408
gold 	670
platinum 	992
diamond 	1027
master 	842
grandmaster 	40

</pre>


<pre>
SELECT AVG( foo ) , bl
FROM (

SELECT MAX( timestamp ) AS foo, bracketLeague AS bl
FROM `SkillcraftReplayLevel` , `skillcraft_survey`
WHERE gameid = id
GROUP BY gameid
) AS t1
GROUP BY bl
LIMIT 0 , 30 

---

AVG( Time ) 	Bracket
81627.6684 	NULL
79989.0000 	bronze
82396.1765 	silver
84687.7612 	gold
83969.7823 	platinum
81474.0467 	diamond
84001.7387 	master
92075.9000 	grandmaster
</pre>

For the SC community
<pre>
SELECT bracketleague, count( * )
FROM `SkillcraftChatLevel` , `skillcraft_survey`
WHERE message = 'gg'
AND gameid = id
GROUP BY bracketleague
LIMIT 0 , 30 

---

NULL 	158
bronze 	153
silver 	313
gold 	541
platinum 	785
diamond 	796
master 	574
grandmaster 	38
</pre>

==Skillcraft Variables==

PAC:

For each game, each player, there are N number of PACs.

Each PAC has:

1. start time

2. length

3. location

4. a sequence of actions within it

Action Zone:

Each game, there are N occasions where two players' clicks are within a certain distance s. That will trigger an Action Zone that lasts for t seconds.

Within that duration, we record the actions:

1. number of actions

2. location



==SkillCraft Graphs==
[[SkillCraft_Graphs]]

==Caveats==

I made this section because We've been finding so many oddities in SC2Gears recently. [[User:jjthomps|Joe Thompson]]


-game 3574 is on game level but not replay level.

-Deselection does not seem to do anything like what you would expect it to do.   Deselecting 6 units does NOT seem to amount to unselecting 6 units.  More research is required if we are going to use deselection.  For now, I suggest ignoring it in all analyses. [[User:jjthomps|Joe Thompson]]

-SC2Gears sometimes seems to have a bug where actions stop being recorded.  If there is inactivity for sufficient time (eg. just mining drones), then actions occurring at the end of the game (after inactivity) will not be recorded.  We should do some tests to make sure that this kind of problem influences our data (game length from GameLevel works) [[User:jjthomps|Joe Thompson]]

-Gameid 4420 has a suspiciously short max(Timestamp)/GameLength ratio.  It might be caused by a player walking away at the score screen... It might also be something nefarious.  We should check the replay.[[User:jjthomps|Joe Thompson]]
So, the replay was checked.  He played the game at "Normal" speed instead of "Faster", so the realtime is way shorter than the timestamp, causing the small ratio.  The script is made to ignore his data.  -Betty

-Tabbing through a group (eg. I have an overlord and a drone selected), returns a timestamp and playerid from SC2Gears, but all other data is null.   We may have to set it to -1.[[User:jjthomps|Joe Thompson]]

-selection' does not imply warp gate...  we have no idea what it implies. [[User:jjthomps|Joe Thompson]]

-right click without coordinates, its rare, and we don't know how to recreate it.  gamed [[User:jjthomps|Joe Thompson]]

-shift clicking undetectable [[User:jjthomps|Joe Thompson]]


-I finished PlayableSizeCheck.m.  It checks whether the playable size numbers are accurate or not.  Some playable sizes for some maps are off by around 10 points.  
~Betty Leung


=funny stuff about PACs=

-players who appear to have -1 survey player.    gameids: 2877, 3746, 3754, 425   (probably because their game names do not match bent names (but some are damn close matches)

-surveyplayer=0.  gameid 3627.  Looks like a good game with bad survey data.



==SkillCraft Analysis Page==


{{todone|talk to Mark about testing map familiarityl|Gordon Pang}}


<pre>Script (Finished, Reviewed, Verified)
ScreenFixation, F
PerceptionActionCycle, F
TestPerceptionActionCycle, F
CPS.m, F, 
HistCPSLeague.m F
GameIDtoMapName, R,  		
GridLocationMapping, F		
MapJump, F 		
PAC, F 		
RegionChangesPerMinute, F 		
TestStampToLength, R		
TimeStampToRealTime, R      
txtparse, R				
parsegrid, F 			
gameinfoparse, R	
HotkeyCounter R
onscreenvsoffscreen R
UniqueHotkeysAssigned R
</pre>


==sql stuff for coders==
'''SQL information'''

*The SQL Can be found here http://cslab.psyc.sfu.ca/~server/PMA/index.php?db=Experiments&token=3357f695eaa65371b26f50cd11d6d78f ask Gordon or myself for the password and username.
* The SQL Table for the mining project which comes from SC2Gears contains information in '''Nine''' Columns. They consist of the following information. 
**GameID: This is the ID number of the game, when the experiment is collecting data then ID numbers will be assigned to each game.
**TimeStamp: This gives us the information about what time an action occurs at. These times are in ms game time 
**Player: This gives us the player name, when data is uploaded during our experiment player names will not be given, instead each player will have a unique ID which is tied to the survey values.
**ActionType: This column gives the information about the different kinds of actions which a player takes during the game. These actions include m(movement) sel(select object) rc(right click) tr(train) a(ability/action such as scans) hk(hotkey) b(build) and others, please add other commands here if you know them so that we all know what kind of data the SQL table contains in this column.  (MOVEMENTS FROM button are classified as abilities/scrolling screen (m) overestimates # of actions)
**ScreenX: This is the X coordinate for the CAMERA POSITION.
**ScreenY: This is the Y coordinate, see above.
**Action: This is the description of what the ActionType column is acting upon. For instance an action type of b (build) would have an Action value of Tech Lab(Factory) if the player had built his tech lab on a factory. This value is important for knowing what an action type applies to. It can be a null value, particularly in the case of a movement order where the parser does not save information as to what is clicked on, only where something is clicked.
**Target: This is the target of the action value, it is usually a null value as SC2Gears can only find targets of coordinates for things such as right clicks, building structures and assigning or using hotkeys.
**ActionX: These are the coordinates where the Action occurs. Usually can only be found in the case above where the target is a coordinate.
**ActionY: See above.
**RowID: This is basically just the row ID number, it allows us to know roughly how many actions have been taken in a game by a player, something which could be used to calculate APM (although I think there is probably a better method)
*These are just the values for SC2 gears which are outputted to the SQL table with our Text upload from SC2 gears. More information may be included from the survey, something which I will update here when I know what that is. This is the data which we will be looking at for data analysis and is important.

'''SQL Levels'''


SCGameLvl
*'File name'	'Version'	'Date'	'Game length'	'Game speed'	'Game type'	'Format'	'Gateway'	'MapName'	'Map file'	'Map size'	'Map playable size'	'Winners'	'GameID'
SCPlayerLvl
*'GameID'	'Player'	'Race'	'Team'	'APM'	'Type'	'Color' '60'	
SCReplayLvl
* GameID,	TimeStamp,	Player,	ActionType,	ScreenX,	ScreenY,	Action,	Target,	ActionX,	ActionY,	RowID,
SCMapsLvl
* Map,	SizeX,	SizeY,	RowID, 
SCSurveyLvl
* returns Bnet stuff
--[[User:Jozef Pisko-Dubienski|Jozef Pisko-Dubienski]] 11:37, 14 June 2011 (PDT)


==old stuff==



<pre>mapname 		COUNT( mapname )
1v1Test2 		1
Abyssal Caverns 	18
Abyssische Höhlen 	2
Altar der Tal'darim 	2
Antiga Shipyard 	20
Backwater Gulch 	7
Cavernas Abisales 	1
Cumbres huracanadas 	1
Der Zerstörte Tempel 	1
ESL Shakuras Plateau 	1
Grottes abyssales 	2
Gruft der Nerazim 	1
GSL Taldarim Altar 	1
GSTL  GSL Xel'Naga C 	1
High Orbit 		1
MLG Metalopolis v1.3 	1
MLG Shattered Temple 	2
MLG Tal'darim Altar 	1
Nerazim Crypt 		16
Novice Desert Oasis 	1
Scrap Station 		2
Searing Crater 		12
Shakuras Plateau 	24
Slag Pits 		1
Tal'darim Altar LE 	19
Templo destruido 	1
The Shattered Temple 	21
Typhon Peaks 		12
Xel'Naga Caverns 	23</pre>

-Out of 196 replays, only 156 of them are from valid maps (majority of invalid maps are tournament versions of the map). That is a 20% loss in replays. Expect this to be the case when we add in ALL the replays.
--[[User:GordonPang|GordonPang]] 16:39, 30 August 2011 (PDT)

--[[User:MarkBlair|MarkBlair]] 21:29, 30 August 2011 (PDT)
I think if it is a tourney version, then we should allow it.  I'm worried excluding those will kill mostly high level games. 
Also, it looks like many of the maps are just named differently because of the server, and may be essentially the same as the NA version, e.g. Altar der Tal'darim 




-There is 65.17 TimeStamps per gameTime seconds- What does this mean?
-SC2Gears defines the relationship between gametime and realtime to be 1.385GameTime=1Realtime
-We have calculated gametime/realtime conversion:
GT:RT = 1.4307:1 = 1:0.698958
-Betty

*Here's my timestamp calculations. GT:RT = 1.40845:1 = 1:0.71
--[[User:Isaacy|Isaac Yeung]]

*Here's something to note when calculating the APM. APM constitutes as every single action with the exception of camera movements essentially. This means that selecting units, real actions, spell casts, etc are all single actions that are calculated. IE: Select a hatchery, select larva, build drone is a 3 action process. All actions with the exception of deselection, camera movements, will constitute as a single action.
--[[User:Isaacy|Isaac Yeung]]





'''Analysis Ideas:'''

*APM + hours played sc1/sc2 
*APM + sc2ranks (comparisons with 1.)
*Interleaving and Multitasking differences between leagues.
*Screen jumping and Map Awareness.
**UPDATE: Basic Function Ready
*Individual Map analysis - comparisons between races and map awareness.
*Categorization of building sequences + building at a distance
*Sc2ranks = expertise [apm + experience/hours + settings + strategy]
*How to measure: time spent looking at base, at units, Map Awareness, onscreen vs offscreen actions.

Structure written up for segmentation of AOIs (map specific) 
*applying to understand scouting (map awareness) and Information Access
*SC2 map editors as a possible tool to utilize
*defining points of interest. 
*replay/analysis for FOW
** Use Bills cool new AOI stuff to create awesome Heat Maps of where experts-novices-others are accessing information.

Need a clever way to determine what players can see of their enemies buildings and units. 

Measures for:
*Map Awareness
*Multitasking 
*Which comes first?
*Local action per minute over 30secs?

Redefining the terms: ex. Micro and Macro, Scouting, etc. But choosing the appropriate jargon for the descriptions.
--[[User:Lee|Lee]] 20:47, 22 June 2011 (PDT)
** CPS: Commands Per Second
'''Ideas from discussion with Mark:'''
**One thing to look for might be the interleaving of different kinds of commands.  Training  some units, Attacking with some, then moving others, and going back to train more units.  This might contrast with novices who would build, then attack, then after all the attacking is done, make buildings. You might see this independent of screen movement (though correlated probably(. Heavy interleaving might indicate that people are multi-tasking better. 
**Flipping between different locations using hotkeys; significant changes in screen location, moving from one distinct area to a completely separate distinct area. We need to talk to Gordon about what the screen dimensions are (ie. What can the player actually see on their screen? How far does it go?) and then make a sensible difference where the screen changes.
**Constant Production stuff; how do professionals keep up production versus novices. How do the split their attention between tasks?
**How many hotkeys for units versus how many hotkeys for production structures?
*Total number of hotkey movements etcetera.
*Basic APM stuff.
*count:  time spent over a previously placed (unit-production) structure (ie. how long they look at their base).
*count:  # of actions within screen space (kind of like actions via minimap vs main screen).
*measure for screen coordination?
{{todo|Define what all of the actions in SC2Gears text parse really mean, what is m? What is sel? What is RC? Create a list of all of these actions.|Jozef Pisko-Dubienski}}

==ToDone==
*Dispersion threshold checking...  dispersion seems to do very little, but duration makes a big difference in number of fixations

*wrote a script "clickdistance" which compared avg distance of clicks from centre screen in Wscreen versus Fscreen.  the numbers were very very similar.  I take this to mean that we shouldn't worry too much about the extra space on a widescreen, if there is any.  NOTE: any jumps with a distance greater than 2 standard deviations were removed.

mean(Widescreendistances)
    7.3542

std(Widescreendistances)

    4.3281

mean(Fullscreen)
    7.1336

 std(Fullscreen)
    4.0637

*Function which ouputs how many unique (ie. How many different) Hotkeys is done. Just needs to be looked over but should be good to go.
--[[User:Jozef Pisko-Dubienski|Jozef Pisko-Dubienski]] 16:33, 4 August 2011 (PDT)
'''MEETING MINUTES FOR JULY 20th'''
*APM
-Isaac had an apm number which suggested that one second game time was 0.9 seconds (roughly) of real time; this was vastly different from all the other numbers we had found.
-Using the SC2Gears conversion tool we found that Isaac's number actually corresponded to the fast gametime and NOT the faster gametime which is what all 1v1 matches are played at.
-Also using the SC2Gears conversion tool we found that the SC2Gears number matches very closely with Betty's number.
-We have decided that Isaac will do some further testing to hammer down what the exact time difference is, as his method is precise to within 10 milliseconds, and then we are likely going to use the number which Betty came up with, which is very close to what SC2Gears and others are saying the number is. See the skillcraft analysis log in order to see what this number is.

*WEBSITE
-James purchased the skillcraft.ca website (after much wrestling and hating our server ), which is where our beta is now currently residing.
-We had a discussion over whether or not we  should use the skillcraft.ca website for out actual survey, or whether we should use it for the skillcraft blog, or some combination of the two. We were wondering what you two though about this, the benefits of an SFU account are the sfu domain name and the benefits of the skillcraft domain are in regards to the ease of development of the website and such, refer to James for more questions about this.
-We have decided that the beta will be a closed beta, which will be password protected on skillcraft.ca to ensure that only people we send the beta to can access it.
-The password will be: terranisop
-I disagree with the password 
-The website will not have robots.txt installed because we do want to do some search engine optimization and ensure that if skillcraft.ca is used for the project, or even just for the blog, that it is high up in a google search.

*MISCELLANEOUS STUFF
-The new season starts on July 26th (thank you Lee for finding that out)
-Betty is working on creating a new banner for the website.
-We are compiling lists of people for invitation to the beta.
-James would like 30-50 people to participate in a beta, with an emphasis on closer to 50.
-Betty is going to create a skillcraft facebook page in order to improve our image and help with promotion of our research project.
--[[User:Jozef Pisko-Dubienski|Jozef Pisko-Dubienski]] 15:48, 20 July 2011 (PDT)



*Meeting with Kate about Matlab learning and SC2 AOI script. We need to know a few things before we continue.
1. What are the bounds of the screen? This could potentially change how the grid system works.
2. What do we want as the output of Kates function? A count of bases acessed, openspaces and paths?
*Also had a meeting discussing the fact that SC2 season 3(?) is starting next week, how long do we want to wait until we start going live, what is the BEST measured of expertise from what we have?
--[[User:Jozef Pisko-Dubienski|Jozef Pisko-Dubienski]] 13:59, 19 July 2011 (PDT)
*UPDATES: We now have a function which compares whether or not a movement action is a screen jump or a scrolling action. It does this by magic, but the magic must be refined. Bill and I are going to work to create a function which is slightly more precise then what we have now, of interesting note though is that in just rudimentary levels the screen movements in total between experts and novices seems to be pretty similar (with novices being slightly fewer then experts) but the difference between screen jumping is pretty big, with novices jumping roughly 20 times a game and experts jumping close to 200 times a game.
--[[User:Jozef Pisko-Dubienski|Jozef Pisko-Dubienski]] 14:21, 15 July 2011 (PDT)
*Okay I have a little movement counter script, don't really know what it is useful thing for, but it outputs the total amount of movement actions that occur. Bill and I are working on trying to find a reasonable way to look at screen jumps vs. scrolling. The thing is we have found that there is a difference in how many pixels(?) that the screen moves depending on what the scroll rate in the game is. We have found that the maximum distance between two points is around 7-10pixels and we will refine that in the future.
--[[User:Jozef Pisko-Dubienski|Jozef Pisko-Dubienski]] 11:28, 15 July 2011 (PDT)
*UPDATE: Okay so I have refined my hotkey script a little bit, now it ouputs more interesting information. the code is now 
>> [hotkeyassign, hotkeyselect, totalhotkeyactions] = HotkeyCounter ('GameID' , 'Player')
What this does is outputs how many actions are the players assigning hotkeys, how many actions are the players selecting with hotkeys and how many total hotkey actions are occuring.
--[[User:Jozef Pisko-Dubienski|Jozef Pisko-Dubienski]] 12:10, 14 July 2011 (PDT)
*Finished writing a function which outputs how many times a player uses hotkeys. This includes hotkey assignments, hotkey selections, and anything where the actiontype on the sql table is hk (hotkey). The function will be uploaded to the SVN as HotkeyCounter, and you would just call it as a normal function to output the number of hotkeys by using
[hotkey] = HotkeyCounter ('GameID' , 'Player' ), (I am not sure what the wiki is going to do to that formatting). I can fine tune this later if need be.
--[[User:Jozef Pisko-Dubienski|Jozef Pisko-Dubienski]] 11:01, 14 July 2011 (PDT)
*DOUBLE UPDATE: onscreenvsoffscreen now produces a graph of beautiful quality which shows a players onscreen and offscreen actions, ready to be implemented with large numbers of subjects in order to compare group differences in how actions are occuring.
--[[User:Jozef Pisko-Dubienski|Jozef Pisko-Dubienski]] 12:02, 11 July 2011 (PDT)
*UPDATE: OnScreenvsOffscreen function is GOLD (ie. It's DONE!) Right now I have it so that it will output the amount of times an action occurs onscreen versus offscreen with a relatively reliable X axis and an arbitrary Y axis. All that needs to be done is for the Y axis to be 100% figured out and for the function to be tested live.
--[[User:Jozef Pisko-Dubienski|Jozef Pisko-Dubienski]] 15:38, 4 July 2011 (PDT)
*Onscreen actions vs. Minimap actions script is up and ready to test, I just need to talk to Gordon about how the SQL is structured and change some things about how the script determines how many actions to look through and count. There is an issue between the screenx and the actionx as one is stored on the sql as a double and the other is stored as a varchar. Once that is fixed everything should be working fine and I will upload it to the SVN :)
--[[User:Jozef Pisko-Dubienski|Jozef Pisko-Dubienski]] 10:45, 4 July 2011 (PDT)
*QUED commands (shift-click) not distinguished from a series of commands
*MOVEMENTS from button are classified as abilities
*Betty and Joe checked that TimeStamp of games start at 0.
*Gordon and I have hacked together a script which will ouput a list which counts how many times in a game individuals do an action onscreen versus offscreen, we just need to change some things in the way which the txtparser uploads data to the SQL table in order to complete it and find out what the bounds of the map are and the actions that we want to look at on screen vs. offscreen. We should be able to take this script and also use it to figure out whether or not people are building units onscreen versus offscreen and I will put it up on the SVN after Gordon has finished changing how the SQL works and we have finalized it.
--[[User:Jozef Pisko-Dubienski|Jozef Pisko-Dubienski]] 14:16, 23 June 2011 (PDT)
*For those who are interested the conversion between starcraft 2 time and Game time is roughly 1.4 second in game : 1 Second real-time. So a 10 minute starcraft 2 game is really only roughly 7.14Minutes long. This is a ROUGH conversion, please see SC2Gears for a better number.
--[[User:Jozef Pisko-Dubienski|Jozef Pisko-Dubienski]] 15:44, 21 June 2011 (PDT)
*I have analysed a replay with the following movement pattern: 1) Hotkey command center 1, move camera to a different location and hotkey 1 back to command center 2) hotkey command center(1) and scv(2) and flip between the two back and forth. 3) Lifting a CC, moving it somewhere else and then hotkeying to it 4)Attacking something, moving away and then spacebarring to the area when under attack.
**The findings are as such. When I first did the hotkey test, I did not see anything which suggested to me that there was a way to see whether or not a hotkey had been used to double hotkey back to the command center. When I had two hotkeys, one for the SCV and one for the command center then I saw a pattern of hotkey select where the hotkey select action occured and the camera moved. When I move the building the hotkey movement back to it reflected this movement, and the lift and land command gives the new coordinates to the parser so you know where something went. When I pressed the spacebar, nothing. I could not tell that it had changed other then a quick jump of location, now we could POTENTIALLY infer the space bar movement IF every other jerky movement is accounted for, only problem is I think that just clicking on the minimap does the same thing? However there could be a way to see this, I will investigate further!
--[[User:Jozef Pisko-Dubienski|Jozef Pisko-Dubienski]] 13:07, 15 June 2011 (PDT)
*We have decided that the first analysis we would like to look at falls along the lines of how players divide their attention. How do expert players keep up production when doing other things? Can we see this? I am going to talk to Bill about helping me design a script that should be able to find this information, it would basically be based upon current screen location and the location of build actions. At a basic level we could just look at how experts keep up production until the end of the game whereas novices do not, decreases in APM and such.
--[[User:Jozef Pisko-Dubienski|Jozef Pisko-Dubienski]] 11:24, 15 June 2011 (PDT)
*Okay so it looks like we should be able to tell whether or not people are looking at their base in order to build units and such. When you are at a different location and use a hotkey to build units it will not (at least according to the parser version) move the screen back to that location. We can infer then that when someones screen location is different then the location that they are building units at then they are using the hotkey techniques. I would be interested in looking at how novices and experts differ in using units and moving around the map doing something while splitting their attention to build more forces at home.
--[[User:Jozef Pisko-Dubienski|Jozef Pisko-Dubienski]] 10:09, 15 June 2011 (PDT)
*So I have spent the morning looking over different Terran units and their abilities. So far I have found that all of these abilities do show up in SC2 Gears. Some of them mention target location (such as Nuke) and others say what target they are against (eg. Snipe) But so far it looks like all abilities I have tested, including things like autorepair, show up in the basic parser. I have yet to export to text so there may be extra information involved which I do not currently have but I will update when I am done with that.
--[[User:Jozef Pisko-Dubienski|Jozef Pisko-Dubienski]] 10:01, 15 June 2011 (PDT)