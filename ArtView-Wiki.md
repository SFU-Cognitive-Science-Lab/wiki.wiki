#**ArtView Progess Record**

***
**Running History**
Fall 2016
* ~45 participants
* Session takes ~45min
(transcribe running form, or upload scans at later date)

**Changes**

* In the Sequel Pro 'experiments' database, the TrialNumber column of TrialLvl was changed to 'TrialID' for compatibility with other scripts.  This is why the output instructions in ArtViewPilot.m doesn't match the uploaded tables.

* Currently, 'fixLvlToTrialLvl' is being developed so the image a participant was viewing can be known at any point.

**Concerns**

* Investigate stimulus presentation glitch; all files from the Fall 2016 participants have the same presentation order except 714, 716, 717, 725, 729.  See if there's a pattern somehow for those particular participants (who was running?  which computer?  method of startup?).  They all start with image 22; check the randomising inside ArtViewPilot.m.  Remember to mention that ordering is a limitation and PLEASE solve before running a manipulation follow-up.

* When 'flagbadgazetrials' was run (input; experimentname, trialphase, tolerable bad%; 'artview', 2, .25) all output values were zero ("kept").  It seems unlikely that no participants got above 25% bad gaze, especially given the inspected appearance of the GazeLvl tables.  Robin and Caitlyn ran about 75-80% good gaze back in the testing phase, and only Robin did the full hour.