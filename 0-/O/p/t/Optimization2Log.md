* Part two of the log here: [[5to1-LogPart2]] 




--[[KimMeier | KimMeier]] 14:18, 17 April 2010 (PDT) Post LP optimization on rare categories appears to be a good strategy-distinguisher. There are people who appear to optimize to rare quite a bit post, people who don't, and people who don't even learn rare. see list below. I am thinking these are the numbers that k-means would be good to do on, rather than just general optimization numbers. If I am expecting 3 strategies as outlined in my intro, Strategy1 would be not learning at all. Then either k-means on postLP numbers below to distinguish the 2 other strategies, or possibly even calculating the difference and k-means on that.
 sub	6preLP			6postLP
 1008	0.244876453552459	0.483937236621451
 1010	0.557097842500901	0.697889086320586
 1012	-0.694550119950835	0.265575958872073
 1014	NaN	NaN
 1016	NaN	NaN
 1020	NaN	NaN
 1022	NaN	NaN
 1026	-0.103382753833969	0.401831127643257
 1030	-0.186345762791250	-0.120877250786460
 1032	NaN	NaN
 1034	NaN	NaN
 1036	-0.103022952454812	0.772780558547761
 1038	NaN	NaN
 1040	0.268824003001142	0.613468319401087
 1042	-0.0724332167285997	0.0224011713482055
 1046	NaN	NaN
 1050	-0.0926529685457130	0.348521085507668
 1052	0.202763797572117	0.376087879126003
 1054	0.262643942868974	0.782129361518434
 1056	-0.707113904619060	0.438561713384523
 1058	-0.120451642466462	0.223736607784532
 1060	NaN	NaN
 1062	NaN	NaN
 1064	NaN	NaN
 1068	-0.213781779433932	0.466976331103102
 1072	NaN	NaN
 1074	NaN	NaN
 1076	0.0916797774987030	0.319354858089072
 1078	-0.301137499364989	0.213168085046582
 1080	-0.263687188954971	0.144549682387920
 1082	NaN	NaN
 1084	-0.583717691895487	-0.218400168723022
 1088	NaN	NaN
 1092	0.0338064040278885	0.387612954287881
 1094	0.0123395918136061	0.471070570168924
 1096	0.0206091372128237	-0.0532647965582188
 1100	0.383045595734951	-0.103215795941319
 1102	NaN	NaN
 1104	-0.551557125844027	-0.223815519122231
 1106	NaN	NaN
 1108	1	1
 1112	-0.271660653089377	0.455292520393504
 1114	-0.0686331875599982	0.242785460616791
 1116	NaN	NaN
 1118	-0.575742467935782	0.111150881897157
 1122	-0.633319358976534	0.145309503013934
 1124	NaN	NaN
 1126	-0.0864325239353312	0.482795343636134
 1128	0.216806303351712	0.0248077954356910
 1130	-0.256912631048304	0.375919927309026
 1132	NaN	NaN
 1134	-0.617536802820008	-0.144075411112858
 1136	-0.565283477581950	0.776491638347025
 1904	NaN	NaN
 1932	-0.433097053549060	-0.0615413635858257
 1988	-0.201291906537123	0.600001125520333


--[[KimMeier | KimMeier]] 09:15, 15 April 2010 (PDT) As per the Marcus method (see Asset log; left column is per LP and right column is per subject):
* LP-6: [[images/LP-6.png]] [[images/subLP-6.png]] 
* LP-4: [[images/LP-4.png]] [[images/subLP-4.png]] 
* LP-2: [[images/LP-2.png]] [[images/subLP-2.png]]
* LP: [[images/LP.png]]  [[images/subLP.png]]
* LP+2: [[images/LP2.png]]  [[images/subLP2.png]]

--[[KimMeier | KimMeier]] 11:12, 1 April 2010 (PDT) '''Reaction time'''
* Histogram of RTs confirms 4 people who didn't take the task seriously (1035, 1023, 1024, 1120) -- all had accuracies around chance for their conditions. None were learners so they would be taken out anyway, but rewrote results to discard these random responders.
* RT distribution is fairly normal centered around just less than 2000, ranged 1000-3000ish (roughly)
* Outliers with really long mean RT: '''1061''' had ~7200, '''1031''' had ~5500, '''1013''' had ~ 3800 (not that far from others)
** '''1061''' had 6 trials that were longer than 30 seconds, all in the same general frame: trials 206, 257, 270, 282, 307, 313. All of these were correct responses. Trial 313 was a minute and 10 seconds.
** '''1031''' had 1 trial longer than 30 seconds (29), incorrect response.
** '''1013''' had no trials longer than 30 seconds so I think they were just generally slower.
* Trials above 50 seconds: one in a non-learner, one in 1061 as mentioned above, and one in subject 1014 (trial 12 was 101 seconds long and incorrect). Will discard the long trials (trials longer than 30 seconds) unless someone thinks that is a bad idea.. but these people are clearly not doing the experiment during this part (could check gaze data - if they are not looking at the screen that confirms they were not paying attention)

--[[KimMeier | KimMeier]] 09:25, 31 March 2010 (PDT)
* Just confirmed by eye that my learner distinguishing trick (non learners are people who never get 12 correct of any LPGroup) really does pull out those people who never really get accuracy above .3-.4 ish over the entire experiment. I'm wondering if I should simply call these people random responders, Mark has suggested I look at their RTs to see if they are really low and that might help inform us if they are just random responders.
* UPDATE: going to cull random responders by looking at overall RT avgs and confirming acc.

--[[MarkBlair | MarkBlair]] 22:07, 28 March 2010 (PDT) Meeting: Calen, Kim & Mark. 
We discussed creating scripts to make predictions based on the underlying goals, for example improvement in percent correct or information gain. 
Calen is going to make the predictor scripts first, while Kim does the strategy analyses. One we have predictors, we can make a script to process predictions for individual subjects given the specific stimuli they saw.  Possibly this could be included in the publication. 

--[[KimMeier | KimMeier]] 08:47, 26 March 2010 (PDT) Jordan confirms that LPGroup works, thanks Jordan!
* More on [[5to1 Data Analysis]]:
* Accuracy graphs plotted over blocks
* Optimization graphs plotted over blocks
* Accuracy and optimization by number of exposures

--[[KimMeier | KimMeier]] 17:10, 24 March 2010 (PDT) New changes to ExpLvl
* LPa / LPb : now using LP of 12. This was in my honours proposal: a category LP of 12 correct in a row (to reflect the notion that our previous LP of 24 correct in a row embodies 12 correct As and 12 correct Bs). But this is not necessarily what I will use in the end. Editing [[images/5to1 Data Analysis]] to reflect new information with LP of 12 instead of 6.
* LPA1 / LPA2 / LPB1 / LPB2 : these are the individual learning points (6) for each category.

--[[KimMeier | KimMeier]] 14:26, 15 March 2010 (PDT) Explanation of how subjects ended up distributed the way they are: The highest subject # is 1136 which means we should have 68 subjects in each condition (34 per counterbalance)
* '''More As than Bs condition (5:1)''' 34 -2 (crashers) -2 (subject numbers not used) -4 (gaze collected <.7) = 26 total
* '''More Bs than As condition (1:5)''' 34 -0 (no crashers in this condition) -1 (subject numbers not used) -2 (gaze collected <.7) +3 (repeated subject numbers) = 34
* '''Equal condition''' 68 -4 (crashers) -2 (subject numbers not used) -6 (gaze collected <.7) = 56

--[[KimMeier | KimMeier]] 09:18, 15 March 2010 (PDT) New page: [[5to1 Data Analysis]]

--[[KimMeier | KimMeier]] 10:27, 12 March 2010 (PST) I am using CP of 24 in order to compare with previous Cognition experiment.

--[[KimMeier | KimMeier]] 13:14, 11 March 2010 (PST) The mapping for subjects 1002, 1011, 1025, 1037, 1062, 1077, 1078, 1123 checks out!

HOW TO CHECK FUNCTIONAL RELEVANCE. By: me

* 1) Go to the Experiment Level and write down the location relevances. For this example, I am going to 5to1ExpLvl and checking subjects 1062, 1077, 1078, and 1123. LocationNRelevance on the experiment level refers to the LOCATION ON THE SCREEN (at this point NOT location in the string that sets this up in eprime). Location1 = top (right), Location2 = mid (left) and Location3 = bottom. The relevances also vary from 1-3. 1= a/b distinction feature; 2= a1/a2 distinction feature; 3= b1/b2 distinction feature. So if the relevance of Location2 is 3, for example, that means the middle (left) feature distinguishes between b1 and b2 features. In other words, this is relevant for B trials (but of no relevance at all to A trials).

 Subject  Location1Relevance Location2Relevance Location3Relevance
 1062     2                  1                  3
 1077     3                  1                  2
 1078     3                  2                  1
 1123     2                  3                  1
 
 This means:
 
 Subject  Top Feature                Middle Feature             Bottom Feature
 1062     distinguishes A1 from A2   distinguishes A from B     distinguishes B1 from B2
 1077     distinguishes B1 from B2   distinguishes A from B     distinguishes A1 from A2
 1078     distinguishes B1 from B2   distinguishes A1 from A2   distinguishes A from B  
 1123     distinguishes A1 from A2   distinguishes B1 from B2   distinguishes A from B  

* 2) The fixation level tells us which location was fixated (under the Location column). However, at this point we don't know that when they are looking at Location 2 (to continue with my example) they are looking at the feature that distinguishes between B1/B2. That is why we have the column called Functional Relevance! Functional relevance is defined differently for different experiments, but in 5to1, we use the same numbers as above (1-3 to represent A/B, A1/A2, B1/B2 -- imagine the typical truth table we use -- F1 F2 F3 -- if that helps) as well as 4 to represent fixations to "Your answer: XX" and 5 to represent fixations to "Correct answer: XX". 0 means they looked at something totally not useful. So to recap: In the Locations column, we mean features located 1-top 2-mid 3-bottom 4-response 5-correctresponse 0-none of the above. In the FuncRelevance column, we mean features that mean 1-A/B 2-A1/A2 3-B1/B2 4-response 5-correctresponse 0-nothinguseful. So you need to go to the FixLevel to grab location K, check what is written under LocationKRelevance (we will call it J), and make sure that in the FixLevel, the FuncRelevance=J for Location=K.

 Example.
 
 Call used: SELECT Distinct Subject, Location, FuncRelevance FROM `5to1FixLvl` WHERE Subject=1062
 
 Subject  Location  FuncRelevance
 1062     5         5
 1062     0         0
 1062     1         2
 1062     2         1
 1062     3         3
 1062     4         4
 
 For 0, 4, and 5, Location=FuncRelevance ALWAYS. For Location=1, I check ExpLvl(Location1Relevance), which is 2. 
 FuncRelevance corresponding to Location=1 for this subject should be 2. It is. This is good! Rinse and repeat.
 Note that you should not have multiple functional relevances for a location!
 Nor should you have multiple locations for a functional relevance!

--[[KimMeier | KimMeier]] 08:54, 9 March 2010 (PST) Functional relevance script checking: Jordan: 1002, 1011, 1025, 1037 Andrew: 1045, 1058, 1052, 1101 Kim: 1062, 1077, 1078, 1123. This will check two of each mappings (123, 132, 213, blah blah etc)


--[[JordanB | JordanB]] 8 March 2010 Extended Taylor's lit review on Gratton et al [[Optimization2LitReview]].

--[[KimMeier | KimMeier]] 09:45, 8 March 2010 (PST) 56 subjects in the 1:1 condition, and 60 subjects in the skew condition (34 in 1:5, 26 in 5:1).

--[[KimMeier | KimMeier]] 09:19, 8 March 2010 (PST) Uploaded Exp Lvl with SQLImportExpLvl('5to1'). Then I had to edit the table field so that SubjectNum is changed to Subject. Back when I did eprime it did not like having a variable named Subject because e-prime reserves that label. I forgot to edit the text file to Subject. Also, Bill has edited the functional relevance script to include a 5to1 case. I did functionalrelevance = LocationToFunctionRelevance('5to1'), then you have to upload this to the fixation level: SQLAddColumn('5to1FixLvl', 'FuncRelevance', functionalrelevance)

--[[KimMeier | KimMeier]] 11:07, 5 March 2010 (PST) For TrialLvl I edited the script in /Users/Shared/SQLImport/SQLImportPackage called SQLImportTrialLvl so that the columns created match the columns in 5to1. There should probably be cases in there because the other one was for ORIS, but for now I commented out the ORIS call and added my own call. Need to find out more about functional relevance.

--[[KimMeier | KimMeier]] 14:07, 4 March 2010 (PST) Fix table was uploaded. In order to define AOIs I added a case to AOIdefns for 5to1. The features are 500,385 1000,260 858,755. AOIs are 140px from centre (in other words, an additional 100px buffer around the 80px-wide features). I also defined two polygons (rectangles) as AOIs. These will be of interest in TrialPhase=4 because they represent corrective feedback. The first polygon is [675 1000 1000 675], [475 475 525 525] and this represents "Your answer: XX" and the second is [675 1000 1000 675], [526 526 575 575] and this represents "Correct answer: XX". These boxes are on top of each other so they can be combined later if I want. The issue is that these lines of text were so close together (each box is only 50px height) so we may want to combine and treat it as "fixation to feedback" rather than "fixation to resp" and "fixation to cresp". In order to run FixtoAOI you have to pull some stuff from the sql table like this: [x y dur] = mysql('SELECT X, y, duration from 5to1FixLvl'); that will get you the fixation tables x y and durations. Then you can just feed it to the other one like this: FixToAOI([x y dur], '5to1'). That is what I did. Then you have to upload that to the FixLvl. I did this with: SQLAddColumn('5to1FixLvl', 'Location', AOIcol). Next I need to do the Trial Level, but I am confused because the levelize table script seems to take the data off the PMA in order to levelize it and my data isn't yet on the PMA. Why not just put it on the PMA as already levelized? Must ask Bill. Can't do it at the moment anyway since putting the locations up will probably take longer than before I leave.

--[[JordanB | JordanB]] 3 March 2010  Posted Smith Lit review under Discussion on Dissociations in the Lit Review [Optimization2LitReview#Discussions_on_Dissociations]].

--[[KimMeier | KimMeier]] 14:10, 2 March 2010 (PST) Deleted the .7 subjects outlined below on the gaze table. Removed the primary key (click on the table, scroll down, you'll see it at the bottom). I ran SQLAddRowID('5to1GazeLevel') (script is in /Users/Shared/SvnPublic/library/SQLAids). Then added '5to1' as a in the SQLconfig file (same case as ORISes). Now running SQLImportFixLvl('5to1').

--[[KimMeier | KimMeier]] 08:18, 2 March 2010 (PST) Given that we are still getting more absolute samples than we used to get, Mark is fine with using a lower cutoff -- it's up to me, I will think about it, I think it is reasonable to use .7
* Subjects who fail to reach the .7 cutoff: 1004, 1006, 1007, 1017, 1027, 1048, 1049, 1057, 1063, 1066, 1070, 1110. These subjects have been removed from Exp Lvl, and the Trial/Gaze folders. The trial and gaze files have been moved to a separate, clearly-marked folder.

--[[KimMeier | KimMeier]] 15:07, 1 March 2010 (PST) 2) determine bad gaze people. Gaze level has been imported, a) phasevalid = mysql('SELECT count(cursorX) FROM 5to1gazelvl WHERE cursorX != -1 and (TrialPhase=2 or TrialPhase=4) GROUP BY subject'); phasetotal = mysql('SELECT count(cursorX) FROM 5to1gazelvl WHERE TrialPhase=2 or TrialPhase=4 GROUP BY subject'); b) phasevalid./phasetotal. For cutoff of .7 I get 12 people. For cutoff of .75 I get 23 people. This is still tossing fewer subjects (%-wise) than Rehder & Hoffman (2005b) for excessive eye gaze failures, so it seems reasonable to me. I'll toss the 23 people.
* Note that trial phases 1=fixcross 2=first inspection 3=colour feedback 4=second inspection which is why I only wanted the valid numbers for trial phases 2 and 4.
* Here is the answer (press edit to read nicely):
1002	0.926121838673891
1003	0.906269856617952
1004	0.638666064598385
1005	0.818556891889211
1006	0.571688265520473
1007	0.594993879417744
1008	0.888479383053273
1009	0.909602586972281
1010	0.943960928849209
1011	0.887120844799033
1012	0.867210498920584
1013	0.937708866035671
1014	0.804498156493241
1015	0.879923179493303
1016	0.773101226341012
1017	0.379999046211074
1019	0.837864881224445
1020	0.870874129274297
1021	0.881838641857536
1022	0.746281562356828
1023	0.866011450637562
1024	0.833291653181912
1025	0.918986427045369
1026	0.900949765764678
1027	0.548155182397221
1028	0.776891762017880
1029	0.867742447489551
1030	0.751471493711437
1031	0.885511246843249
1032	0.919378012185141
1034	0.813301494181060
1035	0.919933987442142
1036	0.932367835676085
1037	0.888172286814382
1038	0.752240985567587
1039	0.766619255353287
1040	0.791990212341488
1041	0.925395765629525
1042	0.823633641470819
1043	0.883823068074872
1045	0.894023296416244
1046	0.745172335657998
1047	0.825221265651602
1048	0.675177763413058
1049	0.669873332016814
1050	0.792523783433780
1051	0.781929142216982
1052	0.700299901767534
1053	0.874829896706800
1054	0.912286276890949
1055	0.924037842611859
1056	0.869021236226779
1057	0.699435679946953
1058	0.795415279824692
1059	0.923622922194254
1060	0.908823701237056
1061	0.907226395162946
1062	0.857860379630510
1063	0.529348251557193
1064	0.817997363783119
1065	0.766542668894423
1066	0.633830414913071
1067	0.874991244904534
1068	0.940721296507647
1069	0.867864188101348
1070	0.335111093617775
1072	0.924852917363847
1073	0.856254246610800
1074	0.800282512330649
1075	0.848284550701708
1076	0.828881382873038
1077	0.771514898506636
1078	0.866657183788342
1079	0.917905672007444
1080	0.816456319443305
1081	0.914231351830643
1082	0.883830108750096
1083	0.830040727260613
1084	0.869277685602786
1085	0.790177727358669
1088	0.884444623504291
1089	0.710913271307882
1091	0.751367556308279
1092	0.764703955271147
1093	0.930852515967612
1094	0.830741712037855
1095	0.861828336415847
1096	0.865735281932963
1097	0.937161151129206
1099	0.857420975025343
1100	0.718372683640746
1101	0.876245866472543
1102	0.716556822636075
1104	0.919482632812651
1105	0.864480955634170
1106	0.926542189044614
1107	0.762264985622650
1108	0.901255736832872
1109	0.740789200219170
1110	0.684996864459924
1111	0.832383625572784
1112	0.877721090683197
1113	0.788993254743743
1114	0.906647152091719
1115	0.715234857849197
1116	0.749010457897588
1117	0.721039505129822
1118	0.854479731733926
1120	0.786596615063768
1121	0.817916096488466
1122	0.880170638881957
1123	0.877630999559665
1124	0.885693531431459
1125	0.882277267203403
1126	0.890822163035410
1127	0.826943540472132
1128	0.716380859263398
1129	0.915969474683937
1130	0.834422354144255
1131	0.902046754289154
1132	0.891901118663700
1133	0.873513958292263
1134	0.891908460427206
1135	0.906871118202419
1136	0.770404692297792
1904	0.890502176540872
1932	0.867866799487690
1988	0.881055206892884
* Subjects who fail to reach .75 criterion: 1004        1006        1007        1017        1022        1027        1046        1048        1049        1052        1057        1063        1066        1070        1089        1100        1102        1109        1110        1115        1116        1117        1128

--[[KimMeier | KimMeier]] 14:00, 1 March 2010 (PST) 1) Import gaze level. You must have data in /Users/Shared/5to1/GazeLvl (not sorted by booth). Go to /Users/Shared/SQLImport and run SQLImportGazeLvl.m with the call: SQLImportGazeLvl('5to1'). We do this one and not the row id one because we are likely removing the subjects with bad gaze collection and will reassign row id later.

--[[KimMeier | KimMeier]] 10:35, 1 March 2010 (PST) List of subject not in exp list and explanation (also no gaze or trial, list goes from 1001 to 1136):
* Crashed: 1001, 1071, 1090, 1098, 1103, 1119.
* Number not used to run subject: 1018, 1033, 1044, 1086, 1087.
* List of duplicates that have been renamed (gaze, trial, and exp lvl): 1004-5 to 1904, 1032-3 to 1932, 1088-5 to 1988. List of wrong numbers that have been renamed: 1031-1 to 1131, 1032-7 to 1132, 1033-3 to 1133, 1034-5 to 1134. Copies of the original files are in a folder called "old files that have been renamed". Currently everything lives in "5to1Test" under the shared folder but this can easily be relocated once I have everything organized.

--[[KimMeier | KimMeier]] 13:02, 11 February 2010 (PST) Typohes script: notes on how to run it (always be in the directory the file is in)
 >> fid = fopen('5to1-1-1.gazedata')
 
 fid =
 
      3 
 
 >> typoes(fid, '5to1-99999.gazedata', 'Subject', 99999)
 
 ans =
 
      0



--[[KimMeier | KimMeier]] 13:15, 11 February 2010 (PST) Moved data up to 1121 to server so I can look at a few things. Bill gave me the typo script, the only part I didn't get was file id so I'll ask this afternoon. Typos that need to be fixed: 1004-5, 1032-3, 1008-5. Don't change them arbitrarily - need to pick numbers that reflect the same condition and button assignment as the originals. Crashers and people to delete up to 1121 (verified through trial lvl files) are: 1, 1071-3, 1087-3, 1090-5, 1103-5, 1119-5, 1098-9. These people will be but have not yet been completely deleted (gaze lvl, trial lvl, and experiment lvl) and will not be uploaded at all.

=== Subject Running ===

* Subject#-Booth, M/F, (glasses/contacts/neither), Time, Previous Experiments, Initials.
* Ask subject if they have participated in a study in our lab in a past semester, and note down the experiment. DO THIS AFTER THEY RUN DO NOT REMIND THEM OF THE STUDY BEFORE THEY RUN! merci :)

'''Fri Feb 12'''
* 1136-5, F, neither, 50min, no previous experiments, AC.
* 1135-3, F, glasses, 45min, no previous experiments, AC.

'''Thurs Feb 11'''
Warning: Last four participants logged under incorrect run number! Please run next participant as 1135.
* 1034-5, F, neither, 48mins, no previous experiments, AC. [note renamed to 1134]
* 1033-3, F, contacts, 45mins, no previous experiments, AC. [note: renamed to 1133]

'''Wed Feb 10'''
* 1032-7, F, neither,  41mins, No Previous Experiments, AA.
* 1031-3, F, contacts, 45mins, No Previous Experiments, AA. [note: renamed to 1131]
* 1130-9, F, contacts, 38 mins. No other experiments. MJW
* 1129-7, M, contacts, 31 mins. Restarted in booth 7 after crash. No other exps. MJW. [note for Kim: delete 1129-5)
* 1128-3, M, neither, 32 mins. Windows did its update popup thing and minimized eprime so had to restart, no other exps. MJW

'''Tue Feb 9'''
* 1127-3, F, neither, 28 mins, no exps. JB
* 1126-5, F, contacts, 43min, no exps. EW
* 1125-3, F, neither, 48min, no exps. EW

'''Fri Feb 5'''
* 1124-3, F, contacts, 46min, no previous experiments, AC.
* 1123-7, M, ? 27 ? KM (might have typed booth 5 -- will double check)

--[[KimMeier | KimMeier]] 07:37, 5 February 2010 (PST) Calen helped me sort out what the crashing problem is -- it's a piece of code from the calibration screen check. It probably has to do with switching from 50 to 120 hz, since in the comments it says 50 times per second and not 120 (unless someone fixed it but didn't change the comment). I will consult with Bill. All subjects' data up to 1121 have been moved to server computer in anticipation of uploading it next week. Bill will help me with the typo scripts, uploading, etc. so I can write some general documentation for the wiki.

'''Thurs Feb 4'''
* 1122-5, F, contacts, 30min, no previous experiments, AC.
* 1121-3, F, contacts, 72min, no previous experiments, AC.
* 1120-7, F, neither, 31mins, No Previous Experiments, AA.
**'''NOTE:''' ''1120 was run without calibrating due to ClearView license expiry.''
* 1119-5, F, neither, '''crashed at 30mins''', No Previous Experiments, AA.
**'''NOTE:''' ''1119 was run without calibrating due to ClearView license expiry.'' Subsequently crashed at 30mins into experiment. No error message, experiment simply froze. [note: did not complete, not being used KM]
* 1118-3, F, neither, 44mins, No Previous Experiments, AA.
**'''NOTE:''' Was able to calibrate 1118.

'''Wed Feb 3'''
* 1117-9, F, neither, 40mins, Did ASSET, AA.
* 1116-7, F, neither, 44mins, No Previous Experiments, AA.
* 1115-5, F, neither, 35mins, No Previous Experiments, AA.
* 1114-3, F, neither, 34mins, No Previous Experiments, AA.
*1113-7 F, contacts, 37 min. No exp. MJW
*1112-5 F, glasses, 35 min. No exp. MJW
*1111-3 F, neither, 40 min. No exp. MJW

'''Tue Feb 2'''

*1107 - 3, F, neither, 2:07 - 2:37 - 30. no exp. mins JB
*1108 - 7, F, neither, 2:08 - 2:55 - 47 no exp. mins JB
*1109 - 9, F, contacts, 2:27 - 3:17 - 50 no exp. mins JB
*1110 - 5, F, contacts. 2:34 - 3:05 - 31 no exp. mins JB
* 1106-5, M, neither, 27min, no exps. EW
* 1105-9, F, neither, 34min, last semester. EW
* 1104-3, F, neither, 39min, no exps. EW
* 1103-5, F, neither, 12:28, not supposed to be in this experiment so stopped her early. EW [note: did not complete, not being used KM]
* 1102-7, F, neither, 27min, no exps. EW
* 1101-3, M, neither, 30min, no exps. EW
* 1100-5, F, neither, 42min, no exps. EW
* 1099-3, F, neither, 40min, no exps. EW

'''Mon Feb 1'''
* 1098-9, F, contacts, 25min, no exps. PROGRAM CRASHED: Overflow, Line 2880, Error 6, TC. [note: did not complete, not being used KM]
* 1097-7, F, contacts, 31min, no exps, TC.
* 1096-5, M, neither, 36min, no exps, TC.
* 1095-3, M, glasses, 36min, no exps, TC.
* 1094-3, F, neither, 35min, no exps, TC.

'''Fri Jan 29'''
* 1093-9, M, contacts, 1hr 4min, no previous experiments, AC.
* 1092-3, F, neither, 38mins, no previous experiments, AC.
* 1091-7, M, glasses, 30mins, no previous experiments, AC.
* 1090-5, F, neither, 32mins, no previous experiments, PROGRAM CRASHED: participant hit spacebar(unable to log crash info; crash reporter closed program), AC. [note: did not complete, not being used KM]

'''Thur Jan 28'''
* 1089-7, F, contacts, 47mins, no previous experiments, AC.
* 1088-9, F, neither, 32mins, no previous experiments, AC. [note: 1088-9 was kept; duplicate 1088-5 was renamed KM]
* 1088-5, F, neither, 35mins, no previous experiments,  AC. [note: subject renamed to 1988 KM]
* 1087-3, M, glasses, 18mins, no previous experiments,  PROGRAM CRASHED: Overflow, Line 2880, Error 6, AC. [note: did not complete, not being used KM]
** Crash was on trial #79

* note: 1086 and 1087 were not run

* 1085-7, M, glasses, 47mins, no previous experiments, AA.
* 1084-5, F, contacts, 37mins, no previous experiments, AA.
* 1083-3, F, contacts, 48mins, no previous experiments, AA. 

'''Wed Jan 27'''
* 1082-5, F, glasses, 35 mins. Hit the windows key and had to restart about 10 minutes in. No other exps. MJW
* 1081-3, F, glasses, 39 mins. No other exps. MJW
* 1080-9, F, neither,  32mins, did ASSET, AA.
* 1079-7, F, contacts, 55mins, no previous experiments, AA.
* 1078-5, M, glasses,  43mins, no previous experiments, AA.
* 1077-3, F, neither,  56mins, no previous experiments, AA.
**'''Note:'''Spoke very little English; she did not seem to understand the experiment at all.

*1076-9, M, neither, 31 min. No exps. MJW
*1075-7, M, neither, 38 min. No exps. MJW
*1074-5, F, contacts, 30 min. No exps. MJW
*1073-3, F, glasses, 35 min. No exps. MJW

'''Tues Jan 26'''
* 1072-5, F, neither, 35 minutes,2:24 - 2:59, No exps, JB. FROZE BEFORE LAST BLOCK. [note: according to trial level, subject completed all 480 blocks and was recorded in the exp lvl. I am keeping this subject for now. KM]
* 1071-3, M, neither, 49 minutes,2:24 - 3:13, No exps, JB. [note: did not complete, not being used KM] 
* 1070-3, F, glasses, 19 min, 1:48, 2:07. No exps. JB
* 1069-7, F, neither, 42 min, 1:23, 2:05. No exps. JB
* 1068-5, F, neither, 56min, no exps. EW
* 1067-9, F, contacts, 36min, no exps. EW
* 1066-3, F, contacts, 57min, summer semester (oris3). EW
* 1065-9, F, contacts, 29min, the semester before, ASSET. EW
* 1064-7, F, glasses, 49min, no exps. EW
* 1063-5, M, glasses, 1hr19min, no exps. EW
* 1062-3, F, neither, 44min, no exps. EW

'''Mon Jan 25'''
* 1061-9, M, glasses, 1hr48min, no exps, TC.
* 1060-7, M, neither, 2hr3min. no exps, TC.
* 1059-9, F, neither, 35min, no exps. TC
* 1058-7, F, contacts, 41min, no exps. TC
* 1057-5, F, glasses, 1hr5min, no exps. TC
* 1056-3, F, contacts, 57min, no exps. TC
* 1055-7, F, neither, 55min, no exps. TC
* 1054-5, M, contacts, 39min, no exps. TC
* 1053-3, F, glasses, 36min, no exps. Subject could not be calibrated, "failed to collect enough gaze data". Just like me! TC 
* 1052-5, F, contacts, 36min, no exps. KM
* 1051-7, F, contacts, 55min, no exps. Subject repeatedly got out of chair to come ask for help even though I instructed them to remain seated and just knock on the door. KM


'''Fri Jan 22'''
* 1050-5, M, glasses,  30min , no previous experiments, AC
* 1049-3, F, contacts, 37min , no previous experiments, AC
* 1048-5, M, glasses,  35 min, no experiments. KM

'''Thur Jan 21'''
* 1047-5, F, contacts, 35min, 8020Alpha, AC
* 1046-3, F, neither, 40min, birdwatching, AC
* 1045-7, F, contacts, 1hr, no previous experiments, AC
* note: 1044 was not run
* 1043-7, F, neither,  37mins, no previous experiments, AA.
* 1042-9, F, contacts, 35mins, no previous experiments, AA.
* 1041-5, F, contacts, 51mins, no previous experiments, AA.
* 1040-3, F, neither,  42mins, no previous experiments, AA.

'''Wed Jan 20'''
* 1039-9, F contacts, 50mins, no previous experiments, AA.
* 1038-7, F contacts, 36mins, no previous experiments, AA.
* 1037-5, M neither,  53mins, no previous experiments, AA.
* 1036-3, F neither,  37mins, no previous experiments, AA.
* 1035-9, F, contacts, 29 min, bad calibration, no other experiments, MJW
* 1034-7, F, neither, 42 min, was in an experiment here before but it crashed in the first 10 minutes, MJW
* 1033-5, M, neither, 27 min, no other experiments, MJW [note: 1033-5 was kept; duplicate 1033-3 was renamed KM] [NEW NOTE! 1033-5 doesn't exist, but 1033-3 was still changed to 1133.]
* 1032-3, F, contacts, 34 min, bad calibration, did Birdwatching, MJW  [note: subject renamed to 1932 KM]
* note: 1033 was not run

'''Tues Jan 19
* 1031-9, M, glasses, 87, no exps. MJW
* 1030-3, M, contacts, 22, no exps. EW
* 1029-7, F, contacts, 45, no exps. EW
* 1028-5, F, contacts, 44, no exps. EW
* 1027-7, F, none, 49, no exps. EW
* 1026-5, F, none, 37, no exps. EW
* 1025-9, F, none, 44, no exps. EW
* 1024-3, F, glasses, 35, no exps. EW
* 1023-5, F, glasses, 28, no exps. EW
* 1022-9, F, none, 36, no exps. EW
* 1021-7, M, glasses, 50, no exps. EW
* 1020-3, F, none, 45, no exps. EW
* 1019-3, F, glasses, 60, has done an experiment here. EW
* note: no 1018 was run. [note: did not complete, not being used KM]

'''Mon Jan 18'''
* 1017-9, M, none, 55, no exps. Trouble calibrating. TC
* 1016-5, F, none, 45, no exps. TC
* 1015-3, M, none, 65, no exps. TC
* 1014-9, M, none, 35, no exps. TC
* 1013-7, F, none, 82, no exps. TC
* 1012-5, F, contacts, no exps. TC
* 1011-3, F, none, 36, no exps. TC
* 1010-9, F, none, 46, no exps. TC
* 1009-7, F, none, 56, no exps. TC
* 1008-5, F, none, 41, no exps. KM/TC
* 1007-3, F, none, 75, no exps. KM/TC
* 1006-7, F, contacts, 29, ASSET. KM
* 1005-3, M, none, 32 min, no prior exps. KM
* 1004-5, F, none, 32 min, no prior exps. KM [note: subject renamed to 1904 KM]

'''Fri Jan 15'''
* 1004-9, F, glasses, 37min, AC [note: 1004-9 was kept; duplicate 1004-5 was renamed KM]
* 1003-7, M, neither, 36min, AC
* 1002-5, F, neither, 35min, AC 
* 1001-3, F, neither, 1hr, AC [note: did not complete, not being used KM]

=== Alpha testing begins ===
--[[KimMeier | KimMeier]] 16:43, 11 January 2010 (PST)
* Aaron's run today at 60Hz is generally on par with Adam's run at 120Hz for overall total gaze drops (Aaron @ 60 = 21.6%, Adam @ 120 = 25.6%, compared to Mark with glasses @ 120 = 44.6%). So it isn't a Hz issue really, and we should expect the eyetrackers to drop the same at 120 as we see at 60. I will follow up with Bill/Calen to get the trialphase #s to calculate and output correctly (currently it always says 4 for who knows what reason) so we can get a better sense of how many *important* gaze points are being dropped. I'm now tracking during feedback re-presentation, not just during first presentation.
--[[KimMeier | KimMeier]] 07:35, 11 January 2010 (PST)
* UPDATE: Picked what I think will be the best and worst to check for dropped gaze to see how having a gaze correction at the beginning of blocks of 24 only.
** Subject 18 (glasses): average dropped gaze during first half of blocks: 0.4846 second half: 0.5205
** Subject 23 (no glasses/contacts): average dropped gaze during first half of blocks: 0.3525 second half: 0.3394
--[[KimMeier | KimMeier]] 14:34, 8 January 2010 (PST)Updates, and current suggestions for changes: 
* All counterbalancing is working out the way I expected it to -- I will double-check with explvls that the information is being recorded correctly.
* Responses. Some people find the controls confusing; others do not. Usually video game players, it seems, have trouble remembering the response pattern when letters are horizontal (A1/A2 under the index fingers, B1/B2 under middle fingers) rather than vertical (A1/A2 under left fingers, B1/B2 under right fingers). Others (me, Andrew, Mark) quickly learn to associate categories with motor/button responses rather than category letters and the responses. I'm getting suggestions to not counterbalance (that is, have everyone do letters vertical). I think this is going to be less of a problem with our subjects than it is with the guys in our lab. (Just sayin') -- currently, the assignment switches every 4 subjects (letters vertical/letters horizontal).
* The gaze correction screen occurs very often on trials when we use 120Hz. It is distracting and hinders learning. As a result, I have forced a gaze correction screen to occur on every break (once every 24 trials). Mark, Adam, and Michael all ran under this condition. I will check the gaze data to see if it is collecting movements at an acceptable rate near the end of blocks.
* People are taking 35-45 minutes to complete. Subjects will probably take longer but hopefully, still <1hr
* Mike has suggested I use a real stimulus during the training example. However, I always found that confusing in our other experiments. I want people learning from trial 1, and I want people to know that the stimulus they see won't have anything to do with training. I'm leaving the stimulus with fake organisms in the instructions.
* Instructions: Mark pointed out that I tell people to look at the three areas to figure out the categories -- I will change this to be ambiguous in case people are very conscious of the eyetracker and try to fixate all features because they think that's what they're supposed to do.
* Features: The light/dark distinction is easy to see in peripheral vision. I am going to make this distinction less salient.
* Mark pointed out that my ending screen should conclude the story I begin with and I think that's a great idea. I will edit that.
* Mark doesn't like the cyan that the FB is written in -- I'll see if another prettier colour pops out just as well. The problem is finding a salient colour that isn't green/red. Dark blue blends in too much. Will check black/white. Yellow?
* Michael left this comment: "Press A2 on practice fail! x2 Press B1.. x2 swapped on entire experiment" and I don't know what he means!!
* At the end, we are getting a datafile error (e-dat related) some stealthy googling suggests I should check all my variable names and make sure they don't conflict with internal e-prime variable names like trials, etc. -- Solved! Don't have an attribute called "Subject" -- that's already an experiment attribute.

* Other piloters: Adam (23) Mike (15) Andrew (14)

--[[Michael | Michael]] 14:04, 8 January 2010 (PST) Subject: 12, Booth:5, Total Time: 35 mins.

--[[MarkBlair | MarkBlair]] 12:42, 8 January 2010 (PST)10:45 8-Jan Subject 18, booth 5 40mins. 

--[[jordanb | jordanb]] 06:43, 7 January 2010 (PST) subject 19.1 booth 5, 35 mins. [Jordan did not pilot in 5to1]

--[[KimMeier | KimMeier]] 06:04, 6 January 2010 (PST) Piloted yesterday, subject 13 booth 5, ET at 60 Hz (please use 120 Hz), 40 mins. Most glaring problem is accuracy calculation which we spent forever trying to make work :( There was a crash at the end when saving the ExpLvl but it should be fixed now.


* Alpha testing is almost ready. Here is the checklist: [[images/8020_alpha.pdf]]
* Before I start alpha testing I need to: -confirm it works with someone smart -add block breaks in -add eyetracker packages in. I will do this with Michael on the 4th or 5th. Alpha testing will be ready on the 5th or 6th.

=== Additional Analyses ===


        Subject    Percent       Percent     Percent
                   WrongB        A-Congr     A-Incongr
         9001      0.66667            0      0.33333
         9002            1            0            0
         9004      0.71429            0      0.28571
         9006            1            0            0
         9007            1            0            0
         9008      0.52941      0.41176     0.058824
         9009          0.8      0.13333     0.066667
         9011      0.92857     0.071429            0
         9013      0.57143      0.42857            0
         9014          0.4          0.4          0.2
         9015         0.75        0.125        0.125
         9016            1            0            0
         9017         0.75        0.125        0.125
         9018      0.69565      0.26087     0.043478
         9019          0.2          0.6          0.2
 
         Average:  0.73373       0.1704     0.095868


--[[Michael | Michael]] 15:10, 1 October 2009 (PDT) k means. 2 clusters on reaction times, group 1 = 7, 14, 15, 16, 19. group 2 = 1, 2, 4, 6, 8, 9, 11, 13, 17, 18.

group1:
[[images/8020K-meansGroup1.png]]

group2:
[[images/8020K-meansGroup2.png]]


* Working on some kmeans clustering of the data. 
--[[MarkBlair | MarkBlair]] 12:52, 15 September 2009 (PDT)


* Those numbers can't be right. Find some short trials and some long trials and check them by hand.
--[[MarkBlair | MarkBlair]] 10:04, 15 September 2009 (PDT)   


Reaction Times

'''call: output = TrialTime8020()'''

         Subject    Overall-A     PreCP-A     PostCP-A     Overall-B    PreCP-B      PostCP-B
         9001       2.5932         3.36       2.2945       2.6333       3.1073       2.4587
         9002       2.0492        3.219       1.9468       2.6105       2.9311       2.5303
         9003       2.3387          NaN          NaN       2.7257          NaN          NaN
         9004       2.5908        3.053       2.4983        3.131       2.7946         3.23
         9005       1.5557          NaN          NaN       1.4489          NaN          NaN
         9006       2.5412       3.3388       2.2998       2.5721       2.4682       2.5981
         9007       3.7114       4.0156       3.5437       4.4674       5.7321       3.6945
         9008       2.1025       2.3828       1.7288       3.1336       3.0361       3.3286
         9009       1.8361       1.6554       2.0217       1.7878       1.7367       1.8297
         9010      0.68575          NaN          NaN      0.62071          NaN          NaN
         9011       1.7797       1.5863       1.9527       2.3387       2.4215       2.2766
         9012       1.7853          NaN          NaN       1.4726          NaN          NaN
         9013       2.9077       3.8446       2.3581        2.176       3.7866       1.3323
         9014       4.3945       9.2287       2.9506       9.2949       12.157       8.2403
         9015       2.9074       4.0379       2.1019       4.5288       6.7961       2.6865
         9016       3.5224       4.1188       3.0789       5.9939       5.1641       6.5932
         9017       1.5484       1.7327       1.3736       1.9362       2.2352       1.6372
         9018       2.0921       2.5463       1.4846       4.0446       3.2649       5.0706
         9019       3.1735       5.7241       2.3785       4.2669        6.938        3.564

         Means:     2.4271       3.5896       2.2675       3.2202        4.3047       3.4047

This is the calculation comparing total trial time for Category A and Category B: output = TrialTime8020()
This function works by comparing the min(TETTime) and max(TETTime) per subject per trial (for trialphase=2)


         Subject    CatA         CatB
         9001       2.5932       2.6333
         9002       2.0492       2.6105
         9003       2.3387       2.7257
         9004       2.5908        3.131
         9005       1.5557       1.4489
         9006       2.5412       2.5721
         9007       3.7114       4.4674
         9008       2.1025       3.1336
         9009       1.8361       1.7878
         9010      0.68575      0.62071
         9011       1.7797       2.3387
         9012       1.7853       1.4726
         9013       2.9077        2.176
         9014       4.3945       9.2949
         9015       2.9074       4.5288
         9016       3.5224       5.9939
         9017       1.5484       1.9362
         9018       2.0921       4.0446
         9019       3.1735       4.2669
          
 means:             2.4271       3.2202
 Learners:          2.65         3.661
 NonLearners:       1.5914       1.567



Subject Clustering
--[[KimMeier | KimMeier]] 07:15, 11 September 2009 (PDT) I was trying to figure out how to cluster subjects effectively, and while looking at optimization scores figured that if you're doing SOME optimizing to B after learning, you're probably using a different strategy than people who are not optimizing to B at all. So we are starting to look at their probability graphs. (See below -- optimization stats over the entire experiment splot into categories for pre and post CP) We haven't looked at much else yet. I would also be interested in looking at subjects based on their postCPAOpt column numbers, because there are different strategies there too: some people optimize quite a bit to A (.7 and above) while others are still at .1 or even around 0 or negative. The first two graphs split the learners in half, while the third graph only takes the people from the second graph who were around 0. As expected there's a big difference between B category optimization. If you look at cat A optimization graphs, they reveal that opt-to-b people may truly be using a different strategy.

[[images/8020BOptimizers.jpg]]
[[images/8020BNonOptimizers.jpg]]
[[images/8020BZeros.jpg]]

=== Discussion and next steps ===
--[[KimMeier | KimMeier]] 12:48, 1 September 2009 (PDT) Meeting with Mark, Calen, and Kim.
* CP issues: we don't need an on-the-fly CP because we're having feedback throughout. We can analyze different clusters of trials: for example, the first 50 (or 100, or whatever) trials, the trials around 80% cat learning points (before/after), the trials around 20% cat learning points (before/after), and last 50 (or 100, or whatever) trials. This requires a '''learning point script.'''
* We are going to run two conditions: 50/50 and 80/20. Both with 500 trials total (maybe 504, since blocks are 24), feedback throughout.
* We want to consider what the literature says about behavioural optimization (speed/acc/uncertainty/info access/all that good stuff) and apply to our investigation.
* We also want to look at model predictions: do they look like human behaviour? We can compare two different models' outputs, or we can compare one model's outputs with different parameters (eg information vs speed).
* We are currently going to look at the following with the data collected so far: RT for each category, clustering subjects into groups and comparing behaviour, checking mistakes to B stims (did they answer B or A? did they look at B's 1vs2 feature at all? maybe check RTs for incorrect B vs correct B?)


* Kim made white stimuli for this and will code it in e-prime with Bill's functions and assistance. Stimuli are currently on shared CSLab drive under Images / 80-20.



=== Analysis: Round 1 ===

Analysis by Michael and Kim, August 13:

=== Probability Fixation Graphs ===

These are 4 graphs of the probabilities of fixation on a specific feature at a specific time during the experiment:
*File: SVN\individuals\michael\8020analysis\ProbFixByCat
*Call: [finalFirst, finalLast] = ProbFixByCat(2, 72, 200, '8020')

[[images/ 8020ProbFix.png]]


=== Accuracy ===

This is comparing the accuracy of category A and category B, pre and post CP. Script used: CategoryErrors8020

    subject    preCP A     postCP A       preCP B     postCP B
    9001       0.80645            1           0.5            1   
    9002       0.57143        0.975           0.6          0.5   
    9004        0.6875        0.975       0.33333      0.82353   
    9006       0.70833            1           0.5            1   
    9007       0.86047            1       0.42857            1   
    9008       0.83333            1       0.41935            1   
    9009       0.81579      0.95946       0.36364      0.92308   
    9011       0.91176            1       0.33333      0.85185   
    9013          0.75      0.97333       0.36364            1   
    9014       0.78261      0.98701         0.375         0.95   
    9015       0.89474      0.98765       0.46154         0.95   
    9016       0.87931            1       0.42857      0.95833   
    9017       0.87671      0.98718          0.55            1   
    9018       0.86408            1       0.46875      0.63636   
    9019       0.70833      0.97403          0.25      0.95455

   Averages:   0.79545      0.98789      0.41764      0.89255

   Pre cp acc overall: 0.7197     Post cp acc overall: 0.97017

Subjects went from a preCP acc of 72% to a postCP acc of 97%. There were only 3 subjects that made no post CP errors at all. Before reaching criterion point, subjects were MUCH better at category A (80%) than category B (42%) -- I suspect we'll find some learning points for category B1 or B2 that are after the criterion point. After reaching criterion point subjects were still better at category A (99%) than category B (89%). 

=== Optimization ===

This is '''optimization over the entire experiment split pre and post CP'''. Script used: OptimizationStats8020

         SUBJECT        CP      postCP ACC    preCP OPT    postCP OPT
         9001           38            1       -0.36799     -0.0060234
         9002           12      0.89583        0.30197        0.73347
         9004           22      0.94845       -0.10802      -0.045979
         9006           29            1       -0.12915        0.40251
         9007           55            1      -0.015258       -0.16122
         9008          139            1        0.23158        0.17971
         9009           95      0.94792         0.1122        0.14647
         9011           84      0.95833     -0.0039639        0.21842
         9013           56      0.97917        0.34728         0.6044
         9014           31      0.97917        0.25249        0.13597
         9015           71      0.97917       0.032954        0.22871
         9016           72      0.98958        0.25239        0.55665
         9017           93      0.98958        0.47304        0.59849
         9018          129      0.91667        0.30619        0.55694
         9019           30      0.96875        0.27635        0.58458

         averages:  63.733      0.97017         0.1308        0.31554

Subjects took an average of 64 trials to hit criterion. Before learning, optimization was an average of 0.13 and after learning, 0.31. This seems rather low to me. '''Ask Michael what the ET3 numbers are.'''

----

This is '''optimization stats over the entire experiment split into categories for pre and post CP'''. Script used: CategoryOptimization8020

    subject    preCPAOpt    postCPAOpt    preCPBOpt     postCPBOpt 
    9001        -0.59019      -0.363        0.68747              1
    9002         0.58617     0.98579       -0.19538       -0.51235
    9004        -0.29897    -0.16747        0.53952        0.50886
    9006        -0.14063     0.35583      -0.076363        0.57521
    9007       -0.061034    -0.19854        0.16369      -0.046913
    9008         0.33858     0.26924       -0.15364       -0.30371
    9009         0.16413     0.12816       -0.10705        0.21014
    9011        0.046542     0.20243       -0.23293        0.27835
    9013         0.37153     0.74085         0.2449       0.050585
    9014          0.3811     0.17015       -0.17005    -0.00076248
    9015       -0.025698     0.18287        0.29012        0.45793
    9016          0.3331     0.72951       -0.10768       -0.19241
    9017         0.72583     0.79102       -0.49072      -0.051305
    9018         0.48729     0.82898       -0.43332       -0.45965
    9019         0.32668     0.71736       0.034793       0.053466

 averages         0.17629      0.35821  -0.00044238       0.1045

Before learning, subjects are slightly but not very optimized (0.13). They are more optimized to category A trials (0.18) and are not optimized to category B trials (essentially 0). After learning, subjects optimize a little (way less than I expected -- 0.31). They are still more optimized to category A trials (0.36) than to B trials (0.10). Optimization to both categories jumps from pre to post.

----

This is the '''post CP optimization in the last four blocks''' for 8020 (also categories) and ET3. Gnarly call: Gnarls('8020', @SelectSubjects, {'Learner'}, @SelectCP, {2}, @OptimizationExtractor, {2}, @ExcludeNone, {}, @BinTo, {4}); (the cat specific calls are @SelectCP, {2, 'A1', 'A2'} and @SelectCP, {2, 'B1', 'B2'})

      8020 All Cat     8020 Cat A       8020 Cat B       ET3 (not a sql call)
 
      0.25807          0.25044          0.10097          0.306636346
      0.26097          0.31697          0.05642          0.374462809
      0.34647          0.39635          0.11465          0.408617372
      0.39341          0.44262          0.15871          0.472614058

Overall in 8020, subjects have optimized a bit when they get to the CP block (0.258) which is about the same as block 2 (.260). There's a big jump between 2 and 3 (0.35) and a bit of an increase by the last block, block 4 (0.39). This doesn't quite follow ET3's optimization: in ET3 there was a more gradual increase over these four blocks, and optimization is a bit higher. We would expect optimization to be a bit higher in ET3 compared to the OVERALL category optimization in 8020 if subjects are optimizing to the 80 categories (A) and not the 20 categories (B). So let's look closer....

Category A optimization goes (.25) to (.32) to (.40) to (.44) --> here we see the biggest jump is between blocks 2 and 3 again, but there's also a big jump between 1 and 2. But the amount of increase is greater than ET3 (if we think in absolute values). 
Category B optimization goes (.10) to (.06) to (.11) to (.16) --> here, blocks 1 and 3 are essentially the same, and there's a dip in block 2. ODD? That's what makes the overall pattern of increase different than ET3. 

=== Fixation duration ===

This is comparing total average fixation duration for all subjects (learners and non). Script used: ET3and8020CompareTotalDuration

         9001      0.31268
         9002        1.508
         9003       1.0801
         9004       2.2455
         9005       1.1549
         9006       2.0086
         9007       2.7117
         9008       1.6055
         9009       1.1406
         9010      0.37531
         9011       1.2786
         9012       1.0893
         9013      0.89306
         9014       2.3138
         9015       2.1355
         9016       2.7552
         9017        1.067
         9018       1.4909
         9019        1.809

         Average for 8020: 1.52501071224518
         Average for ET3: 2.59487728382908

=== Probability of Fixation Duration ===

The scripts for these are for old data. Gordon is looking for them so that we can look at them for guidance on how to make scripts that will take information from the new gnarly sql setup majigything.


--[[KimMeier | KimMeier]] 13:48, 10 August 2009 (PDT) Updates: Michael fixed the post-criterion optimization error below. However, functional relevance was removed when Calen fixed Trial Phase, and we can't seem to get it working properly. We get a range of numbers from 0-7 excluding 1 and 2 (see the column in fix level to see what we mean). Michael was able to fix the CP script problem by reverting back to his old version. The old (previously current) cp script with cases for category and accuracy has been renamed to SelectCPforFeedback (or something similar). 

--[[Michael | Michael]] 11:03, 7 August 2009 (PDT) Trying to look at Post-Criterion-Optimization

 [opt binned] = Gnarls('8020', @SelectSubjects, {}, @SelectCP, {2}, @OptimizationExtractor,{2}, @ExcludeNone, {}, @NoBin, {})
 
 Looking at Subject 9001
 ??? Undefined variable relevant.

'''ERROR!'''
 Error in ==> OptimizationExtractor at 146
     if length(relevant.(correctResponse{trialCount}))==numFeatures
 
 Error in ==> DataAccumulator at 66
     extracted = eval([dExtract '(''' experimentName ''', '
     num2str(subjectArray(i)) ', ' mat2str(trialArray) dExtractArgs ')'] );
 
 Error in ==> Gnarls at 77
 data = DataAccumulator(experiment, subjectArray, TrialSelector,
 trialSelectorArgs, DataExtractor, dataExtractorArgs, SubjectExcluder,
 subjectExcluderArgs);
'''END OF ERROR'''

--[[KimMeier | KimMeier]] 15:58, 30 July 2009 (PDT) Sorry for the messy log. I'm running into problems. In Optimization we noted how many people made post CP errors (most people made 0, some made 1, and three people made 2 or 3 errors). It's not the case in 8020. We did this call:
 [acc binned] = Gnarls('8020', @SelectSubjects, {'Learner'}, @SelectCP, {2}, @AccExtractor, {}, @ExcludeNone, {}, @NoBin, {});
That gave us a cell with subject numbers and a list of the accuracy (0 or 1) for each of the 96 post CP trials. From this, I could find out how many errors each person made post CP. Next I wanted to find out specifically if these errors were made in category A trials or category B trials. The select CP script doesn't quite let me do this. Michael looked at the script and said he didn't remember the cases (Category vs Accuracy) and thinks Marcus (or someone?) must have edited the script to do accuracy as well. At any rate! I wanted all category As and did this call:
 [accCatA binned] = Gnarls('8020', @SelectSubjects, {'Learner'}, @SelectCP, {2, 'A1', 'A2'}, @AccExtractor, {}, @ExcludeNone, {}, @NoBin, {});
That call doesn't actually work at all because it needs the Cat case:
 [accCatA binned] = Gnarls('8020', @SelectSubjects, {'Learner'}, @SelectCP, {2, 'Cat', 'A1', 'A2'}, @AccExtractor, {}, @ExcludeNone, {}, @NoBin, {});
That call doesn't actually work as intended -- you only get Category A1 listed. It doesn't get the category A2 stuff. Originally Michael recalls it was set up so you could just type A1, A2 or something like that and didn't need the Cat part. Something has changed about the cases or something. Anyway, here are the calls for all 4 categories that we used
 [accCatA1 binned] = Gnarls('8020', @SelectSubjects, {'Learner'}, @SelectCP, {2, 'Cat', 'A1'}, @AccExtractor, {}, @ExcludeNone, {}, @NoBin, {});
 [accCatA2 binned] = Gnarls('8020', @SelectSubjects, {'Learner'}, @SelectCP, {2, 'Cat', 'A2'}, @AccExtractor, {}, @ExcludeNone, {}, @NoBin, {});
 [accCatB1 binned] = Gnarls('8020', @SelectSubjects, {'Learner'}, @SelectCP, {2, 'Cat', 'B1'}, @AccExtractor, {}, @ExcludeNone, {}, @NoBin, {});
 [accCatB2 binned] = Gnarls('8020', @SelectSubjects, {'Learner'}, @SelectCP, {2, 'Cat', 'B2'}, @AccExtractor, {}, @ExcludeNone, {}, @NoBin, {});
I'm going to use subject 9002 as an example. 
* According to [acc], there were 96 post CP trials, 10 errors were made. So far so good.
* According to accCatA1, there were 42 postCP A1s. 0 errors made.
* According to accCatA2, there were 40 postCP A2s. 2 errors made.
* So far, we can see there are 82 postCP As. This means there were 85.4% category As presented. (There should be ~77 to get 80%.)
* According to accCatB1, there were 24 postCP B1s. 4 errors made.
* According to accCatB2, there were 13 postCP B2s. 4 errors made.
* We can see there are 27 postCP Bs. This means there were 38.5% category Bs presented. (There should be ~19 to get 20%.)
* Conclusion: Select CP isn't working properly. According to the select category breakdown, there were indeed 10 errors (0+2+4+4). However, there were NOT indeed 119 (42+40+24+13) post CP trials -- there should be 96. In fact, this subject's CP was 12, so there were only 109 trials overall!
* I don't know what to do next, I am contacting Marcus for more information/help.

--[[KimMeier | KimMeier]] 14:12, 30 July 2009 (PDT) 19 subjects. All were 80: A 20: B. Comparing to optimization paper. The numbers I'm grabbing are from the paper, not from redoing analyses or anything like that.

* How many learners? '''15/19 (79%)'''. ''ET3: 22/38 '''(58%)'''.''
* How many non-learners? '''4/19 (21%)'''. ''ET3: 16/38 '''(42%)'''.'' -- 8020 nons are 3, 5, 10, and 12.
* We probably want to look at LPs even for non learners to see if there are differences between 80s and 20s.

* Unfortunately, subject 9004 had 125 post-CP trials (?!) so we're going to have to exclude. Maybe Calen can look at that. Using the GUI and using commandlinely, couldn't exclude a specific subject (says too many arguments!). Maybe Gordon can look at that. So the rest of this is looking at 14 learners.

* For everything we want to look at A+B, A, B.

* How many errors were made post CP?
** ''ET3: '''64%''' made no errors, '''27%''' made only one error, and the remaining three made at most 3 errors.''
** 8020: '''28.5%''' (4/14) made no errors, '''14%''' (2/14) made only one error. Here's all:
 01 - 0
 02 - 10
 06 - 0
 07 - 0
 08 - 0
 09 - 5
 11 - 4
 13 - 2
 14 - 2
 15 - 2
 16 - 1
 17 - 1
 18 - 8
 19 - 3

Average pre and post criterion optimization (overall, 80s, 20s)? Can't do optimization until we solve TrialPhase issue.
- Optimization binned to 4 (last 96 trials) (overall, 80s, 20s?)
- Learning Points
- Optimization pre and post LP
-----
--[[KimMeier | KimMeier]] 08:52, 30 July 2009 (PDT) Optimization script was verified, Michael helped with some 80/20 PMA stuff, Marcus got functional relevance all done, and showed me the find CP script (findCPs). CPs have been added to the PMA (SQLAddColumn). Next: optimization scores need to go up.

--[[KimMeier | KimMeier]] 06:53, 18 June 2009 (PDT) Bill fixed up the import script so that it could import this stuff. It's now on my SQL as 8020GazeLvl. Some stuff has to happen next, I'll ask him what exactly. The optimization script needs to be fixed/verified by Bill/Marcus before we can do any analyses too.

=== Data collection: Round 1 ===

--[[MarkBlair | MarkBlair]] 14:54, 10 June 2009 (PDT)
* Kim mentioned that this experiment is not counterbalancing which categories, A's vs B's, is getting the 80. Apparently A is 80 and B is 20. 
We decided in lab meeting to run it as is because the A 80 would be most likely to get an effect. The idea is that A is learned first, so they are likely to notice and respond to high base rates of A before they respond to high base rates of B. 


'''June 12th'''
* 9019-5, 33 mins. Glasses. Lots of "flickering" during calibration. MJW
* 9018-5, 35mins, Contacts, AB. Took 3 tries to get a good calibration.
* 9017-5, 32mins, Glasses, AB.
* 9016-5, 35mins, Contacts, AB. Took 3 tries to get a good calibration.
* 9015-5, 34mins, Neither, MF.

'''June 11th'''
* 9014-5, 35mins, Neither, CW.
* 9013-5, 40mins, Glasses, CW.
* 9012-5, 32min, Neither, SM.


'''June 10th'''
* 9011-5, 20min, Contacts, MF.
* 9010-5, 23min, Neither, MF.
* 9009-5, 32min, Neither, AF.
* 9008-5, 37min, Neither, AF.
* 9007-5, 38 mins, Neither, BH.
* 9006-5, 22mins, Neither, BH.
* 9005-5, 28mins, Neither, BH. Tried and tried, but couldn't get a very good calibration. 


'''June 9th'''
*9004-5, 26mins, Glasses, MF. Said she felt like there were more than 4 categories ^o)


'''June 8th'''
*9003-5, 45mins, Contacts, AB. She "fell asleep" because the questions were so "similar".
*9002-5, 26mins, Glasses, AA. Good calibration.
*9001-5, 30mins, Glasses, AA. Subject wore thick glasses and had squinty eyes. I had a hard time getting a decent calibration. Subject reported ET losing eyes almost every trial.

=== Alpha-beta ===

June 5/09
* 23-5: Adam piloting. KM

--[[CalenWalshe | CalenWalshe]] 14:12, 1 April 2009 (PDT)
*Fixed what was causing the thing Kim mentioned about calibration screen.

--[[KimMeier | KimMeier]] 13:24, 1 April 2009 (PDT)
* Number 17, booth 5. Calibration screen popped up a LOT -- I wore contacts today and my calibration was pretty good! In one case I literally had to get out of my chair and sit back down for the ET to find my eyes. Weeeird! Other than that, I may be overanalyzing, but I feel like I got slightly more A2 than A1 in the first phase of the experiment. On the other hand, I solved it fairly quickly, and also I was probably looking too hard to find a discrepancy..
* On the instruction screen that lists the "names" of the bacteria -- the fake names Asomething 1, Asomething 2, Bsomething 1, Bsomething 2 -- second screen or so -- the text is cut off on the left and right of the screen.
* Also, the "welcome to the experiment" screen has laarge text!
 
--[[GordonPang | GordonPang]] 14:03, 24 March 2009 (PDT)
* Subject number 21 here. I do not believe I saw much B1 in the no-feedback stage of the experiment. You might want to look at that.

--[[akn4 | Aaron Ng]] 13:45, 24 March 2009 (PST)
* Calen fixed the randomization of the categories and now they should match closely to the 80/20 categories as expected.

--[[akn4 | Aaron Ng]] 15:56, 17 March 2009 (PST)
* Calen/Bill fixed the experiment so that the calibration screen wouldn't pop up after every trial. Jordan did alpha testing and said it took him probably 20 minutes in the booth. However, he still said the calibration screen came up once every 3 trials or so. 

--[[akn4 | Aaron Ng]] 21:28, 9 March 2009 (PST)
* Calen helped me find the project and then I tested it in booth 9. Initially, it wasn't picking up the eyetracker but then we calibrated and worked afterward. Did not finish the entire experiment but noticed that after every trial the eyetracker needed to recalibrate with my eyes. Mentioned to Calen the problem and he said he would look into it.

--[[KimMeier | KimMeier]] 20:38, 3 March 2009 (PST)
* Calen fixed it up so that it was 80/20, but I believe he didn't make it flexible (because of limitations of the original code) -- it's hard-coded 80/20. I think it is blocked as well. Aaron is going to work with Calen to get this onto the new eyetrackers, fixing resolution if necessary and the change from 50hz to 60hz (if that's even a problem) and getting alpha/beta rolling.

--[[KimMeier | KimMeier]] 15:41, 27 October 2008 (PDT)
* So, I am looking at the ET3 code to see how we can modify it. It seems like at the beginning, it generates all the possible stimuli first and then orders them for presentation (I think). There's no block list like I'm used to seeing. Mike gave me a hand in looking at the code and will help me think of some pseudocode stuff for how we can do it. But, the way it is set up now, it seems there needs to be a real overhaul of how everything is set up. There is no easy way to tell it to change 80/20 (as far as we could tell).
* I would be able to make ET3 if I could make trial lists like this:

 Category  F1  F2  F3
 A1        1   1   1
 A1        1   1   1
 A1        1   1   1
 A1        1   1   1
 A1        1   1   0
 A1        1   1   0
 A1        1   1   0
 A1        1   1   0
 A2        1   0   1
 A2        1   0   1
 A2        1   0   1
 A2        1   0   1
 A2        1   0   0
 A2        1   0   0
 A2        1   0   0
 A2        1   0   0
 B1        0   1   1
 B1        0   0   1
 B2        0   1   0
 B2        0   0   0

* And then set each block to randomize the trial list. Each F1, F2, F3 would tell the program what dimension (0 or 1) to paste at each location on top of a randomly chosen background (I think we have a bunch don't we?).
* The main problem here is that I could figure out how to do this with slides and it would require mostly re-doing ET3 to look a lot like the EEG experiment. (In fact, I might be able to more easily do this by editing the EEG file than by editing the ET3 file.) However, I know how "anti" everyone is re: using eprime's stuff instead of coding. And I really can't promise you that I have the time to learn all this coding stuff; I would feel much more comfortable using the slides from EEG. That said, even doing it this way I wouldn't know how to make it so that we can use the same experiment file for running an 80/20 vs. a 65/35 or what have you.