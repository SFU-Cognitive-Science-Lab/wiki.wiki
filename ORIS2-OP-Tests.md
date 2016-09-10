* Back to [[ORIS3-logPart2]]

--[[KimMeier | KimMeier]] 15:34, 29 May 2010 (PDT) We've decided to go with a criterion of .3 - see main log

--[[KimMeier | KimMeier]] 10:12, 29 May 2010 (PDT) Removed the older, not-being-used images to clean up this page - links are still there. Here is information for 6-in-a-row, above a certain criterion (.25, .3, .35, and .4) along with means, stats. ORIS 2 and ORIS 3.


 ORIS 2
 Criterion:               .25       .30       .35       .40
 MeanOP (all 71 subjects) 44.27     45.63     45.8      47.17
 # of OP=0 (all subs)     4         4         5         5 
 
 
 MeanOP (RB learners)     36.03     36.23     37.71     38.41
 # of OP=0: none
 MeanOP (II learners)     50.47     53.61     54.43     56.13
 # of OP=0: 1 (always)
 RB vs II                 p=.16     p=.09     p=.1      p=.09
 
 
 Mean OP-CP (RB)          16.42     16.61     18.1      18.81
 Mean OP-CP (II)          -18.37    -15.26    -14.43    -12.73
 RB vs II                 p=.003    p=.007    p=.008    p=.010
 
 relationship with  
 optfitinflection   
                 RB   r  .9107      .9133     .9220     .9209
                      p  <.001      <.001     <.001     <.001
     
                 II   r  .5958      .7028     .7157     .705
                      p  =.0027     <.001     <.001     <.001

[[images/O2rb25.png]] [[images/O2ii25.png]]
[[images/O2rb30.png]] [[images/O2ii30.png]]
[[images/O2rb35.png]] [[images/O2ii35.png]]
[[images/O2rb40.png]] [[images/O2ii40.png]]

 ORIS 3
 Criterion:               .25       .30       .35       .40
 Mean (all 54 subjects)   68.07     76.41     75.80     83.71
 # of OP=0 (all subs)     4         4         5         5 
 
 MeanOP (RB learners)     51.21     61.13     64.5      78.5
 # of OP=0: 2 (always)
 MeanOP (II learners)     75.26     82.61     88.7      93.22
 # of OP=0: none
 RB vs II:                p=.18     p=.3      p=.3      p=.5
 
 
 Mean OP-CP (RB)          -69.92    -60       -56.63    -42.63
 Mean OP-CP (II)          -9.96     -2.61     3.48      8
 RB vs II:                p=.03     p=.064    p=.056    p=.13

 relationship
 with optfitinflection
                RB   r  .3771      .4993     .5075     .5481
                     p  <.0693     <.013     =.01      =.0056
    
                II   r  .8566      .9069     .8870     .9075
                     p  <.001      <.001     <.001     <.001



[[images/o3rb25.png]] [[images/o3ii25.png]]
[[images/o3rb30.png]] [[images/o3ii30.png]]
[[images/o3rb35.png]] [[images/o3ii35.png]]
[[images/o3rb40.png]] [[images/o3ii40.png]]


--[[KimMeier | KimMeier]] 12:54, 28 May 2010 (PDT) Here are some more things
* Reached criterion value twice over bins of 2
* [[images/HistOP25twicebin2.png]] [[images/HistOP25twicebin2minusCP.png]]
<<<<<<< HEAD
* [[images/HistOP30twicebin2.png]] [[images/HistOP30twicebin2minusCP.png]]
* [[images/HistOP35twicebin2.png]] [[images/HistOP35twicebin2minusCP.png]]
* [[images/HistOP40twicebin2.png]] [[images/HistOP40twicebin2minusCP.png]]
=======
* [[images/HistOP30twicebin2.png]] [[images/HistOP30twicebin2minusCP.png]]
* [[images/HistOP35twicebin2.png]] [[images/HistOP35twicebin2minusCP.png]]
* [[images/HistOP40twicebin2.png]] [[images/HistOP40twicebin2minusCP.png]]
>>>>>>> origin/master

* Reached criterion value four times in a row (not binned)
* [[images/HistOP15fourinarow.png]] [[images/HistOP15fourinarowminusCP.png]]
* [[images/HistOP20fourinarow.png]] [[images/HistOP20fourinarowminusCP.png]]
* [[images/HistOP25fourinarow.png]] [[images/HistOP25fourinarowminusCP.png]]
* [[images/HistOP30fourinarow.png]] [[images/HistOP30fourinarowminusCP.png]]
* [[images/HistOP35fourinarow.png]] [[images/HistOP35fourinarowminusCP.png]]
* [[images/HistOP40fourinarow.png]] [[images/HistOP40fourinarowminusCP.png]]

--[[KimMeier | KimMeier]] 10:12, 28 May 2010 (PDT) I thought of a new idea that would allow me to look at bins of 2 trials hopefully allowing me to gloss over the noise. The issue is that  a random (or "accidental") trial of +1 optimization, surrounded by ~0 (or otherwise low) optimization trials, comes out as ~.25 for a block of 4 trials and ~.5 for a block of 2 trials. As such, 2 trials is quite noisy and often indicates an earlier OP than a subject really should have. But 4 trials is a pretty large block of trials especially given our low CPs (ie, in a bins-of-four-trials situation, you can have OPs of 1, 5, 9, 13, etc. and we want to be able to get more precise than that if possible). So, next I am going to try bins of 2 trials, but the participant needs to reach that criterion x in a row in order for it to count.


--[[KimMeier | KimMeier]] 09:10, 28 May 2010 (PDT) I am looking at potential OP criteria using ORIS2. As low as .15 is too sensitive to noise. Binning to blocks of 2 trials is too sensitive to noise. I'm not confident about the algorithm to check bins of 3 trials, so I'm sticking with bins of 4 trials. Currently uploading these OP numbers to the ExpLvl: CPO25bin4, CPO30bin4, COP35bin4, CPO40bin4. These refer to the criterion used (.25 optimization score for example; tested over bins of 4 trials) and were generated using testORIS2OPs. Below are the histograms for ALL OPs (including non-learners) as well as histograms of OP-CP divided by condition (for learners = CP>1 only). Note that 40bin4 is what we are currently using.

<<<<<<< HEAD
* [[images/HistOP25bin4.png]] [[images/HistOP25bin4minusCP.png]]
* [[images/HistOP30bin4.png]] [[images/HistOP30bin4minusCP.png]]
* [[images/HistOP35bin4.png]] [[images/HistOP35bin4minusCP.png]]
* [[images/HistOP40bin4.png]] [[images/HistOP40bin4minusCP.png]]
=======
[[images/HistOP25bin4.png]] [[images/HistOP25bin4minusCP.png]]

[[images/HistOP30bin4.png]] [[images/HistOP30bin4minusCP.png]]

[[images/HistOP35bin4.png]] [[images/HistOP35bin4minusCP.png]]

[[images/HistOP40bin4.png]] [[images/HistOP40bin4minusCP.png]]
>>>>>>> origin/master
