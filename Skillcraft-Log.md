


== Replay level unique game ids ==

 G: The following games are on game level but not replay level 
  games on game level but not replay
        228
         706
         713
         714
         715
        1936
        2062
        2063
        2064
        2066
        2076
        2087
        2088
        2089
        2298
        2299
        2300
        2302
        2693
        2695
        2696
        2697
        2931
        2932
        3334
        3335
        3336
        3337
        3338
        3339
        3340
        3341
        3342
        3343
        3344
        3345
        3346
        3347
        3348
        3349
        3350
        3351
        3352
        3353
        3354
        3355
        3356
        3357
        3358
        3360
        3361
        3362
        3364
        3365
        3366
        3367
        3368
        3370
        4195
        4196
        4197
        4213
        4254
        4711
        5858
        5859
        6016
        6042
        6049
        6050
        6051

== Replay level unique game ids ==

V:The following games are on game level but not replay level 
  games on game level but not replay
        1
        2
        3
        4
        5
        7        
        9
        13
        1007
        1426
        1995
        2215
        2216
        2217
        2218
        2219
        2220
        2222
        2639
        2640
        2642
        2643
        2961
        2962
        2963
        2964
        3311

== Replay level unique game ids ==

R:The following games are on game level but not replay level 
  games on game level but not replay
        
        82
        83
        84
        85
        86
        87
        88
        89
        90
        91
        108
        878
        2188
        2189
        2190
        2191
        2192
        2193
        2194
        2195
        2196
        2197
        2198
        2199
        2200
        2201
        2203
        2204
        2205
        2206
        2207
        2208
        2209
        2210
        2211
        2212
        2213
        2214
        2215
        2216
        2217
        2218
        2219
        2220
        2221
        2222
        2223
        2224
        2225
        2231
        2232
        2233
        2234
        2235
        2513
        3143
        3884
        3885
        3886
        3887
        3912
        4639
        4782
        4826
        4960

 
== GV10 (with gameid as MUL key) v GV9 verrification ==

Equal on 70,000 rows

== GV8 verrification ==

Game level
*Galgonold V8 versus bflGalgonold2014
**Differ on file name, map size and playable size, and after game 239

*Galgonold V8 versus vflGalgonoldV7
**Differ only on winners (V7 does not record winners)

Replay Level
* BFLGalgtonoldV8ReplayLevel versus BFLGalgtonold2014ReplayLevel, first 10000 rows.
** some mapClick became MapRCClicks; others became mapAtk
** some abilities now have proper targets
** Action Column allows more characters and therefore older tables sometimes have large control groups cut off (e.g. unit 123E0, 123134, 31355, 133243 ....
*** no differences in gameid, timestamp, screenx, screeny, actionx, actiony,rowid

* BFLGalgtonoldV8ReplayLevel versus BFLGalgtonoldv7ReplayLevel, first 10000 rows
*** no differences

Chat Level
* V8 chatlevel versus bflGalgonold2014chatlevel
** messages over 100 chars cut off on 2014level
** game 548 'Antiga_Shipyard_(403)' did not have chat info on 2014 level. This means that later games differ on rowed
***no other differences

* V8 chatlevel versus bflGalgonoldv7chatlevel
***no differences

PlayerLevel
*V8 versus 2014playerlevel
**only v8 has replay league
**different after game 548 (This game had no player data for 2014 level because it had the players listed as 'MASTER' level players.)

*V8 versus V7
***no differences
== Mini-BFL Upload  ==

* April 22, 2014:

* All to be parsed with replayparsefolderBFL.py.

*Galgonold - Parsed replays directly. On skillcraft backup 2. By Joe dawg.

*Villee- Renamed 'eka voitto mihintyytyva(accent)inen' to eka voitto mihintyytyvainen' because script didn't recognize unicode. Villee is on Jordan's computer.

*Ronm's -games had a number of escape characters that would crash any parse, so we used Mac Automator to rename all files 1.sc2replay-5031.sc2replay. Ronm on Skillcraft backup 1. 


* May1, 2014:

* Ronm unparsed game numbers from textparseparsedreplays(not on sql):
* -200
* -1075
* -1076
* -1081
* -1082
* -1083
* -1084
* -1085
* -1134
* -1443
* -1464
* -1465
* -1756
* -3883
* These are all garbage games which didn't parse right originally

* Gagtonold had one game that didnt work:

*-Nexus wars US (patch 15)

== BFL Survey Documentation==


*go to http://cslab-sfu.ca/survey/admin
*sign in with “admin” as username; Betty knows the password (I don’t want to just leave it in this doc.)
*click ‘home’ (default admin.)
*click ‘plus’ on the right (add survey)
*Add title, language. Everything else you can edit later.
*Hit + to add a question group. This collect all the questions you create after on a single page. Add another question group, and the questions created in that group will appear on the following page.
*Name the question group something not offensive. This is publicly accessible -- everyone will see it so avoid shortcuts and jargon.
*For the informed consent, create an “array” style question. Remember to set (almost everything) mandatory. I did this one in the interface, but there are examples of array questions in the sourcecode directory on dropbox under SkillEthics.
*For the character ID and character name questions, create a comprehensive overview of how to collect this information in “help” at the bottom of the question page when you have a new question ready in limesurvey. When you create a new question, “help” is the bottom box. Instructions are available in surveyEdits.pages on the dropbox in SkillEthics/Longitudinal; extract the images by selecting a single image in Pages, opening inspector>metrics and dragging it to a folder. You’ll need to add this folder to the server, and then in the limesurvey help box, you’ll need to direct to that image’s URL. They’re available at /cslab-sfu.ca/images/skillcraftsurvimg.
*Arrays are coded by SQ001. Don’t think that they’re the ID. Hypothetically, it might cost you five hours figuring that out.


Uploader Documentation

*Download PLPUpload and PLUPload Beta
*PLUpload is the stable, early release. We use this for most of the development for the uploader, available at http://www.plupload.com/
*PLUpload Beta solved earlier issues arising from trying to use different versions in the alpha version of the survey. Download it here: http://www.plupload.com/download.php. We actually don’t need all of the elements of the Beta release, since the relevant files fold nicely into the older version; but I adapted the whole thing so that it was clear where the files were coming from and if there were any issues we could easily redirect.

Local testing
*Download XAMPP: http://sourceforge.net/projects/xampp/. This will let you play about with file configurations and directory settings without needing access to server, and without opening up the chance of vulnerabilities during the test stage. I put it in my applications folder, which was probably stupid. The resulting directory is under Applications/XAMPP/ are three directories that are particularly important: htdocs, etc, and xamppfiles. The htdocs directory is like the highest level of a website.
XAMPP contains a “control” which will let you turn on three different servers: Apache, MySQL and FTP. For our purposes, Apache is all we need. 
**When you turn Apache on, you can go to 127.0.0.1 in your internet browser, and direct to whatever .html files you’re working on. 
*Drag the PLUpload and PLUpload Beta (PLUpload 2) you downloaded into Applications/XAMPP/xamppfiles/htdocs folder using finder.
*Get a test .html file from the source code http://www.plupload.com/example_custom.php and save it as something like test2.html. (Don’t use TextEditor -- use something like gedit to play around with this.) This is where most of the action happens. 
*Where it says
<!-- Load plupload and all it's runtimes and finally the jQuery queue widget -->
<script type="text/javascript" src="/plupload/js/plupload.full.js"></script>
<script type="text/javascript" src="/plupload/js/jquery.plupload.queue/jquery.plupload.queue.js">
</script>
:	replace with

<!-- Load plupload and all it's runtimes and finally the jQuery queue widget -->
<script type="text/javascript" src="/pluploadBETA/js/plupload.full.js"></script>
<script type="text/javascript" src="/pluploadBETA/js/jquery.plupload.queue/jquery.plupload.queue.js"></script>
:Change some parameters in lines 17-21 so they look like this:
:		runtimes : 'gears,flash,silverlight,browserplus,html5,html4',
:		url : '/plupload/upload.php', // changed @4:37 feb 28
:		max_file_size : '3gb',
:		chunk_size : '5mb',
:		unique_names : true,
*Save test2.html and the changes in Applications/XAMPP/xamppfiles/htdocs/plupload
*Play about in the internet browser with settings and the like. (The ones are above are the ones to use.) Go into the examples, and use the upload.php file to get started.
 
Move it all to the server

*If you did local testing, you have to load test2.html back into gedit (or another editor that won’t do weird stuff) to update the directories if you choose to change any names. Watch especially for the lines identified in the local testing: make sure that the files from pluploadBETA are appropriately pathed; as with the upload.php file.
*Where you were the files in the local version (if you tried it) won’t work on the server. Also, it’s a little more vulnerable since anything below cslab-sfu.ca is web accessible. Change the following in test2.html (and then rename test2.html to index.html so people can’t see right into our directory structure):
$targetDir = '../../repUploads';
$finalDir = '../../repUploads'; // added this in attempt to match up to older forum conversations. will remove if  fails. CM
:This means the uploads are not accessible to somebody with spare time and evil in their hearts
*Open upload.php in an editor. Under settings, change targetDir to '/plupload/uploads', and create a variable called finalDir right under it  directing to the same location:
// Settings
//$targetDir = ini_get("upload_tmp_dir") . DIRECTORY_SEPARATOR . "plupload"; commented out so not everything is set as temp. CM.
$targetDir = '/plupload/uploads';

$finalDir = '/plupload/uploads'; // added this in attempt to match up to older forum conversations. will remove if  fails. CM

*We set the max_file_size in our .html file, but DreamHost has another set of rules. To skirt around their throttling, set-up a phprc file. I’m not going to write it out here because it’s well documented by DreamHost themselves (see also the ticket response we received Feb 28th in WebPanel):http://wiki.dreamhost.com/PHP.ini#phprc


*That’s about all that actually needs to be changed to get this going. It just takes a bit of work to figure out what does what. Things to watch out for: 

*Original plupload is less good at supporting multiple browsers. Check that plupload2 (or pluploadbeta) is being called like it’s set up to do above
*The interface might report success even if everything went haywire. Be very cautious before getting excited. Always check if this uploaded well using SSH since FTP is a bit laggy and might be misleading.
*The subtleties of the directory structure will be the death of me. Be careful.
*Since I’m a bit of a noob I tried to avoid changing too many things, so if there is anything weird, check to see if it matches the original example in the source code from step 1. It should unless *it involves upload sizes and directories; and look there first if there are problems.

==Todo==

[[SkillCraft Analysis]]


==SkillCraft Analysis Page==
[[SkillCraft Analysis]]
==Skillcraft Meeting Minutes==
[[Skillcraft_Minutes]]

==Literature Review Page==
[[SkillCraft_Articles]]
*FOR EVERYONE IF YOU FIND A PAPER YOU BELIEVE PERTAINS TO THIS PROJECT DROP IT HERE SO WE CAN GIVE IT A LOOK


Journal: 	Computers in Human Behavior
Vol/Issue: 27 (1), Date: 2011, Page: 552
Article:	Video game experience predicts virtual, but not real navigation performance
Author(s):	Richardson, AE 

Ravi Mehta, Joandrea Hoegg and Amitav Chakravarti (2011). Knowing Too Much: Expertise-Induced False Recall Effects in Product Comparison.  Journal of Consumer Research, 2011, vol. 38, issue 3, pages 535 - 554.    (really interesting, but probably not useful right now, unless someone has a brilliant idea).  

Guido Marco Cicchini1,2, Roberto Arrighi1,2, Luca Cecchetti2, Marco Giusti2 & David C. Burr1,2 (2011). Optimal encoding of interval timing in expert percussionists.
Uses Baysian analysis:  when novices reproduce temporal intervals (clicking to mimick the timing of a visual stimulus) 'regression towards the mean' is observed, while it is not in experts.  Its a bit problematic, in that it seems to emphasize the efficiency of internal timing systems.

Madl T, Baars BJ, Franklin S (2011). The Timing of the Cognitive Cycle. PLoS ONE 6(4): e14803. doi:10.1371/journal.pone.0014803.  Big picture (ie. speculative) stuff.  But there is an obvious reference to throw in here if we pursue the ICM type stuff.

Keeping an eye on the violinist: Motor experts show superior timing consistency in a visual perception task.Full Text Available  Wöllner, Clemens; Cañal-Bruland, Rouwen; Psychological Research/Psychologische Forschung, Vol 74(6), Nov, 2010. pp. 579-585. [Journal Article]
Subjects: Experience Level; Motor Performance; Musicians; Visual Perception; Adulthood (18 yrs & older); Male; Female

Visual prediction and perceptual expertise.Detail Only Available  Cheung, Olivia S.; Bar, Moshe; International Journal of Psychophysiology, Nov 27, 2011.
Database: PsycINFO.   Tough to say, but its certainly possible that SC experts are better at predicting a whole host of things.

Transfer and interference in perceptual expertise: When expertise helps and when it hurts.Detail Only Available  McGugin, Rankin W.; Tanaka, James; In: Generalization of knowledge: Multidisciplinary perspectives. Banich, Marie T. (Ed.); Caccamise, Donna (Ed.); New York, NY, US: Psychology Press, 2010. pp. 31-52. [Chapter].  Might be good to glance at.

Academic Journal
The development of human expertise in a complex environment.Detail Only Available  Harré, Michael; Bossomaier, Terry; Snyder, Allan; Minds and Machines, Vol 21(3), Aug, 2011. pp. 449-464. [Journal Article]
Subjects: Artificial Intelligence; Experience Level; Expert Systems; Human Development

Motor expertise modulates the unconscious processing of human body postures.Detail Only Available  Güldenpenning, Iris; Koester, Dirk; Kunde, Wilfried; Weigelt, Matthias; Schack, Thomas; Experimental Brain Research, Vol 213(4), Sep, 2011. pp. 383-391. [Journal Article]
Subjects: Motor Processes; Posture; Sports; Visual Perception; Adulthood (18 yrs & older); Young Adulthood (18-29 yrs); Male; Female.  experts at highjump sorted pictures into highjump form or not,  RT was DV?

Mind over muscle: The role of gaze control, spatial cognition, and the quiet eye in motor expertise.Detail Only Available  Vickers, Joan N.; Cognitive Processing, Vol 12(3), Aug, 2011. pp. 219-222. [Journal Article]
Subjects: Cognition; Mind; Motor Performance.  I believe this is the special issue Mark was after




*Add your name to the todo list under this category if you are interested in reading papers for us in regards to expert-novice attentional learning stuff or cool stuff to do with videogames and Starcraft.
[[SkillCraft_Media]]
*There is now a page for reviews/notes regarding none academic sources but still contain valid and useful information. 
[[Visual_Analytics_Lit]]
*This page is related to a potential collaboration with Brian Fisher.

==SC2 Links & Resources==
[[SC2_Links]]
[[SkillCraft Banner Page]]

==To Done==

-- [[User:CaitlynM|CaitlynM]] ([[User talk:CaitlynM|talk]]) 12:53, 4 February 2013 (PST)

Updated the WP on SkillCraft.ca so we can install the LimeSurvey plugin. 

--[[User:Lee|Lee]] 14:23, 7 November 2011 (PST) SkillCraft.ca blog post on Data analysis has been posted. 

--[[User:Lee|Lee]] 12:13, 3 November 2011 (PDT) SkillCraft.ca homepage has been updated with Data collection completed information and Newsletter sign up information.

--[[User:Lee|Lee]] 16:14, 8 August 2011 (PDT)Meeting minutes have been updated. 

--[[User:Lee|Lee]] 17:31, 5 August 2011 (PDT) Letters were sent out yesterday to key community sites, casters, and teams. Two teams have responded back and shall keep mailing list informed of any other contacts over the weekend. 

--[[User:Lee|Lee]] 17:31, 5 August 2011 (PDT) SkillCraft.ca is pretty much complete layout/design wise (thanks to all who helped out on this!). Going to make a couple of blog posts on the weekend to give a personal feel to the people involved in the project. Google Analytics is running and collecting traffic data. Will update the stats on sunday/monday.

--[[User:Lee|Lee]] 17:12, 28 July 2011 (PDT) Revisions of Survey images (directions for B.net link, and the SC2 settings)is done. Detailed list of minor edits forthcoming. 

--[[User:Lee|Lee]] 14:43, 26 July 2011 (PDT) Went over the site layout with Gordon, Joe, and Jozef. Changes that need to be made have been noted and are being worked on. Idea raised that we should run a few people on a usability test for the site once the layout has been finalized more. Either using in person interviews or teamviewer for remote opinions. 

--[[User:Lee|Lee]] 01:20, 26 July 2011 (PDT) Home page layout and draft posted.The site can be seen here: http://skillcraft.ca - I created some stock PageBox images for the steps of the survey (may want to add numbers to them), we can also apply the finalized logo into the hexagon in the top left corner. The PageBoxes are based off of the interface seen on Battle.net during the SC2 Beta days. 

--[[User:Lee|Lee]] 17:12, 24 July 2011 (PDT) Currently have been working on the Skillcraft.ca site layout, banners, logos, and content. Also made a screenmovements youtube clip using sc2gears to show a visual example of the type of data we will be analysing. http://www.youtube.com/watch?v=Z_rir97NbuQ

--[[User:Lee|Lee]] 16:43, 14 July 2011 (PDT) Added detailed review notes and figures to the lit review page from my Visual Analytics buffet. 

--[[User:Lee|Lee]] 15:41, 14 July 2011 (PDT) Posted the results from my abstract buffet and lit review on Visual Analytics. There is plenty of connections between this and our SC2 project. See [[Visual_Analytics_Lit]] for summary. 

--[[User:Lee|Lee]] 15:31, 8 July 2011 (PDT) I was contacted by Absentis, who is the Chief executive officer for the site, and he appears to be very interested in our project and is looking forwarding to further discussions on it. I will be chatting with him over the weekend and will see what opportunities they might be able to collaborate with us with. Also check out wellplayed.tv for a excellent new site for your eSports vods.

--[[User:Lee|Lee]] 15:28, 8 July 2011 (PDT) Meeting minutes have been updated with 07/06/11 skillcraft meeting minutes.

--[[User:Lee|Lee]] 12:14, 29 June 2011 (PDT) Meeting Minutes have been updated.

--[[User:Lee|Lee]] 12:23, 28 June 2011 (PDT) Lit Review on sleep deprivation and fatigue effects examined using mathematical and cognitive modelling posted. 

--[[User:Lee|Lee]] 17:32, 24 June 2011 (PDT) Added a review for a Keynote paper on Sustained Attention Performance during sleep deprivation (Doran et al., 2001). Currently processing through 2 recent computational model papers on the same subjects that used Doran et al. (2001) as their experimental data sets for comparison. The interesting thing about this is that the Doran et al. paper used only 13 male participants. 

--[[User:Lee|Lee]] 13:59, 23 June 2011 (PDT) Added 3 Richardson article reviews to Lit Review page.

--[[User:Lee|Lee]] 00:29, 15 June 2011 (PDT) Day[9] daily was pre-recorded. Got a justin.tv contact for one of his moderators and sent a PM to him about further contact with Sean. Waiting to hear back. Issac also found a linkedin.com account for Day[9] that seemed another possible route. He current is on his way to Sweden for Dreamhack and then is (according to rumour mill) taking a hiatus to travel. Could potentially allow us to sync his return with the release of our survey.  

--[[User:Lee|Lee]] 14:42, 14 June 2011 (PDT) Meeting minutes from monday have been added to [[CrushRykerLotion_Minutes]]

--[[User:Lee|Lee]] 14:22, 14 June 2011 (PDT) * Added a State of the Game thoughts onto CSL Blog. http://cslab.psyc.sfu.ca/blog/

--[[User:MarkBlair|MarkBlair]] 20:09, 13 June 2011 (PDT)
Contact TL for TLO marathon Replays|MarkBlair, Alexander Lee}}
* Letter submitted to Team Liquid 5 minutes ago. 

*Ethics are done! A big thank you to everyone who helped put it together, especially for Betty and Kim for reading over our advertisement and making sure everything looks good. For those of you who did not know our small SSHRC application was submitted and we look forward to hearing the results!--[[User:Jozef Pisko-Dubienski|Jozef Pisko-Dubienski]] 22:23, 9 June 2011 (PDT)
*Ethics Informed consent and Study details are finished, Advertisement and survey itself are undergoing revisions but will be shipped out today.
--[[User:Jozef Pisko-Dubienski|Jozef Pisko-Dubienski]] 10:45, 9 June 2011 (PDT)
*Researched Blizzards privacy policy in order to finish write up for Ethics. http://us.blizzard.com/en-us/company/about/privacy.html is the privacy policy for blizzard. James is writing up a little statement about the security of our ethics and we should be good to go for submitting as soon as Mark gets back from his vacation.--[[User:Jozef Pisko-Dubienski|Jozef Pisko-Dubienski]] 14:18, 6 June 2011 (PDT)

*Wrote community AD for major SC2 sites - still needs edits, but formatted to a TL post. --[[User:Lee|Lee]] 20:19, 5 June 2011 (PDT)

*Minor formatting changes made to the skillcraft about page. http://cslab.psyc.sfu.ca/skillcraft-information-access-strategies/ --[[User:Lee|Lee]] 18:40, 5 June 2011 (PDT)

*Community contact letter now drafted and ready for edits. --[[User:Lee|Lee]] 14:47, 3 June 2011 (PDT)

* Page and notes made for [[Past Conferences Notes]] - Notes and blurbs about Conferences the Lab has participated in. --[[User:Lee|Lee]] 13:12, 3 June 2011 (PDT)

*Updates added to [[CrushRykerLotion_Media]]--[[User:Lee|Lee]] 16:10, 30 May 2011 (PDT)

*The Readings to DO: page [[CrushRykerLotion_Articles]] has been reorganized by subject category. Please make sure to remove any articles that you have reviewed from this list. Thanks.--[[User:Lee|Lee]] 15:00, 30 May 2011 (PDT)

*Small SSHRC application is done, just needs the final read over, Steve DiPaolo's signature and other signatures and we are pretty much good to submit!--[[User:Jozef Pisko-Dubienski|Jozef Pisko-Dubienski]] 14:17, 26 May 2011 (PDT)

*Created a Meida Review section [[CrushRykerLotion_Media]] within the literature review page for the placement of information that is relevant to our project but comes from a non-academic source. --[[User:Lee|Lee]] 17:02, 25 May 2011 (PDT)

*About Page made and posted on http://cslab.psyc.sfu.ca/. --[[User:Lee|Lee]] 12:37, 25 May 2011 (PDT)

*Community attachment angle has been thought of. I'm working on the write up for the contact letters but need to wait for the overall project to be beta tested and all finished. A reddit.com account has been made for the lab. User: CSLabSFU Pass: standard with no numbers. Will distribute and ask people in the lab to contribute to building up the rep in order to validate our research proposal a little bit. --[[User:Lee|Lee]] 00:08, 25 May 2011 (PDT)

*Literature Reading list has been cleaned up and moved to separate page. --[[User:Lee|Lee]]

*Graphs have been moved to a seperate page. A links section has been added, and the meeting minutes have been updated.--[[User:Lee|Lee]] 10:43, 16 May 2011 (PDT)


*Here are some links to do with training in StarCraft 1 and to do with APM, they are not perfect as they are not specifically for StarCraft 2 but they are still worth a look.
**http://www.youtube.com/watch?v=YbpCLqryN-Q&feature=player_embedded (APM)
**http://www.next-gen.biz/features/StarCrafts-enduring-legacy-part-two (Training)
--[[User:Jozef Pisko-Dubienski|Jozef Pisko-Dubienski]] 15:31, 12 May 2011 (PDT)


*Small SSHRC Application Draft is DONE! Only need to hack out a few things in the bibliography and change some wording around and stuff.--[[User:Jozef Pisko-Dubienski|Jozef Pisko-Dubienski]] 13:31, 6 May 2011 (PDT)


'''Ethics Approval Stuff'''
* The Survey and Informed Consent aspects of the study are complete, just need to meet with mark and finalize everything and send it in on Monday.
* The study details documentation is complete, all we need to do is go over it as a team and then convert it into a PDF and send it in.
--[[User:Jozef Pisko-Dubienski|Jozef Pisko-Dubienski]] 09:34, 5 May 2011 (PDT)

--[[User:MarkBlair|MarkBlair]] 09:58, 8 April 2011 (PDT)
Letter sent to Blizzard via Rob Pardo, via Rick Grush. 
Letter can be found here: [[Media:Letter_to_Blizzard.pdf]]

Draft SkillCraft Website can be seen at http://eyecraft.wordpress.com/about/ 
*Ideas and suggestions welcomed. 

'''Replay Viewing Minutes posted''' 


*'''Ideas for Analysis/Hypothesis'''
** I am very interested in the "just-in-time paradigm suggested in the natural eye movement paper, I think that looking for the expert effect of quicker fixations will be an interesting thing to see. At a replay level, I am curious to see if there will be any movement information that allows us to see experts having patterns of information access. We could perhaps see this kind of thing in scouting patterns, when do different players scout? Do experts scout more then novices? What kinds of things are experts looking for?
** I think in general APM and action related information is going to be very interesting for us to see. Are players doing actions that they cannot see? How can we tell this?
** Mark had an interesting point when it comes to the movement data that we have, there is a lot of it. How can we break it down into something that is easier to use? Mark suggested that we do something akin to finding fixation points, that is instead of having to analyse every movement we could group movements together for when players are scrolling from one place to another, their attention is not on every place in between but rather on where they start and where they end up.
** In expert gameplay it will be interesting to see how experts do certain things, how do they move the camera to gain more information? Do experts scroll or use the minimap or use some other method? 
** These are just a few of the ideas that I could come up with on the spot, I am sure that there are plenty more ideas along these same lines, this is just a start and I will try to keep adding to the list as I think of new things.
[[User:Jozef Pisko-Dubienski|Jozef Pisko-Dubienski]] 21:27, 15 March 2011 (PDT)

*Review: '''Eye Movements in Natural Behaviour''' Its DONE, and yeah I was 17 minutes late but hey I DID IT! The review is up and has several nice connections (in my humble opinion) to the work that we are doing.
[[User:Jozef Pisko-Dubienski|Jozef Pisko-Dubienski]] 00:18, 4 February 2011 (PST)
*CrushRykerLotion Readings [[CrushRykerLotion_Readings]]

* APA Presidential Task Force on Evidence-Based Practice. (2006). Evidenced-based practice in psychology. American Psychologist, 61, 271–285 --[[User:Lee|Lee]] 13:27, 2 February 2011 (PST)

*I figured I should write something here just so we could see some change in the To Done column, I have read the natural eye movement paper and I believe it has several interesting implications for our study, especially in regards to eyetracking in natural environments (making tea) and eyetracking between experts and novices (cricket batsmen) I WILL have the write up for Friday, Feb. 4, assuming that I do not get some crazy thing dropped on me before then. Lee has also found some interesting papers to read and will be adding them to the ToDo list very soon so check back and put your name on the list if you want to read some papers as I said above.
[[User:Jozef Pisko-Dubienski|Jozef Pisko-Dubienski]]
*Saba 
According to the article ,Expert performance, by K. Anders Ericsson and Neil Chamess, people need at least 10 years of practice to become experts in a field. 
American Psychologist, Vol/Issue: 49 (8), Date: Aug 1, 1994, Pages: 725-747
Article:Expert Performance
Author(s):Charness, Neil; Ericsson, K. Anders 


* here is an example of what the event data looks like after being parsed: [[starcraft2replay]]. As you can see, the php parser does not include information such as unit selection (or more importantly camera movement), while SC2gears does. --[[User:GordonPang|GordonPang]] 01:12, 11 November 2010 (PST)


* Our server's php lacks the bzdecompress function which is needed for event data. Will look into it. Rather program functionality for matlab

* Jozef is probably already aware of this one.  I tried SC2gears (http://sites.google.com/site/sc2gears/).  It works pretty well, and it has some multi game analysis features.  I am unsure if it supports screen position.  May be useful. [[User:Joseph Thompson|Joseph Thompson]]

* Established a few important links for starcraft 2 replays:
http://us.battle.net/sc2/en/forum/topic/832175200#1
http://code.google.com/p/phpsc2replay/
http://www.sc2replayed.com/pages/starcraft-2-news/72-sc2replayed-fully-supports-1-1-1-1-2
These links give us some examples of current SC2 replay parsers which allows us to mine some data out of Starcraft 2.
[[User:Jozef Pisko-Dubienski|Jozef Pisko-Dubienski]]
* From looking at website information it can be established what strategies each player is using by using the replay parser so there are some potentially interesting things there that we might want to look at. It also has a fairly robust statistics section which implies that unit information can be mined out of the replays.

todo| Check out the berkeley starcraft 2 program and email the professor in charge to see what kind of data mining he may have done.
* Berkeley program is based upon broodwar, it may still be interesting to contact this professor in order to establish if he has heard about any other starcraft related research.
[[User:Jozef Pisko-Dubienski|Jozef Pisko-Dubienski]]

* Checked out the other programs. Came across a university of Florida program in decision making in Starcraft 2. The only problem remains that the grad student in charge of the program seems to have an impossible to find email address but I will continue to attempt to contact him.
[[User:Jozef Pisko-Dubienski|Jozef Pisko-Dubienski]]

*An interesting forum, may have more info for you for the parser Gordan, don't know if you have found this yet. Also Blizzard themselves has a very robust system for mining info out of their game, it may not be possible to get anything from them but it could be a potential way to go if there is no luck with parsers. I am not sure how forthcoming they would be with any info they have but as sean would always say, never give up, never surrender! http://sc2.nibbits.com/forums/12/view/343/nibbits-tools-sc2replay-parsernibbits-tools-sc2replay-parser
[[User:Jozef Pisko-Dubienski|Jozef Pisko-Dubienski]]