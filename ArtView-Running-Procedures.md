# ArtView Running Procedures

These are very precise running procedures for using the RPS system to run subjects. If you need help using the RPS system, there are detailed instructions here: [[Using_RPS]] and further help here: [[FAQ & Troubleshooting]]

## 1. General Starting Instructions

* There should be a hard copy of the instructions -- print out these instructions at the running station desk.
* Load up Firefox. Your default tabs should be: this page, the RPS Login, and ArtView running logs. There are links to these pages in Firefox if they do not open. You will need to log in to view the pages.
* Expect as many subjects as allowed for with 3 eye trackers running at any given time. Each subject comes in staggered by 5 minutes. i.e. 8:00, 8:05, 8:10, 9:00, 9:05, 9:10 ---> 4:00, 4:05, 4:10

### 2. Are you the first person to run subjects today?

1. Turn on all 3 eye tracking computers (booths 3, 7 and 9). 
2. Plug in the eye trackers.
3. Log on to the computers. user: collect pass: collabor812534? 
4. Ensure that the monitor is parallel with the desk using the levels located at the reception desk.
5. The red dot helps you centre the eye tracker, but always use the measuring tape to ensure that the distance from the eye tracker to the base of the monitor is consistent with what's in the the configuration file. This should *never* change within a single experiment.
6. The eye trackers' angles should never change within an experiment (and ideally stay consistent if there are multiple experiments underway); check the angle on the right of the eye tracker and ensure that it matches the configuration file.  For most R.A.'s this means NEVER ADJUST THE EYE TRACKERS.
7. Be sure that every booth's lights are on and pushed up to max.

### 3. Before participants arrive

1. Get your subject numbers handy from the paper/wiki log.
2. Put on a lab coat and assume your most professorial demeanour.
3. (Second Round) If you are between groups of subjects, quickly affirm that the eyetrackers and monitors are still in their correct positions.

### 4. Welcome the participant

* THANK the participant first and foremost:

`We really appreciate your participation in this experiment. Thank you for helping our research program!` (Make them feel like they're doing something valuable, rather than something simply for course credit!)

* Introduce yourself. Speak calmly but authoritatively.  `"I'm John Doe of the Cognitive Science Lab."`
* Confirm the participant's booking on RPS. 
* Have the participant fill out an informed consent form.
* While they are looking at the informed consent form, write down the participant's sex, the booth they will be running in, arrival time, and glasses/contacts/neither on the log sheet. Award the participant credit on the RPS site.
* BEFORE RUNNING, EXPLAIN THE FOLLOWING: `"If you have to use the washroom, get a drink, etc, please do so before we start.  You'll be sitting still for a while, and we want you to get into a 'mode' as though you're going to an art gallery."`  ((Please be sure to say "as though you're going" as opposed to "pretend you're going"))

### 5. Seating and calibrating the participant

1. Bring the subject to the appropriate booth and have them sit down. If it is busy, you may seat multiple subjects at the same time. 
2.  Ask them to place their chair in the middle of the room so they are squarely in front of the screen. Make sure they are seated comfortably -- they'll be in this position for a while.
3. Measure the participant's eyes so that they are 60cm from the screen.  **Measure at level**.  ALWAYS USE THE MEASURING TAPE! Ask the participant to move their seat up/down/forward/backward as necessary. If the subject has bangs, ask them to keep them out of their eyes. We have had previous participants report eye strain; before you calibrate the participant, make sure that they are comfortable and that they know they are free to exit the experiment at any time: 

`If you find that your eyes are straining, or if you're experiencing any other discomfort, it's completely fine for you to stop the experiment at any time. You'll still receive your research credit, and you won't receive any penalties.`


4. DO NOT use Clearview to calibrate Matlab experiments. 
1. Right-click and 'Run' the experiment shortcut on the desktop called "ArtViewPilot.m".  This will open Matlab and take you to the beginning of the calibration section (if an error pops up, close it and open the experiment again). Running the experiment will open a "gaze check" image of a mirror.  Try to centre the participants' eyes on the mirror. Adjust the participants' seating position if necessary.

 
5. Before you run the calibration, hand the subject the gamepad and explain the calibration procedure: 

`I'm about to calibrate the eye tracker so that it can tell where you are looking. Once the calibration is finished, it is going to be very important for you to keep your head and body still in order to maintain the calibration. You will see a red dot with a blue centre moving around the screen. Please keep your head still, but follow the little red dot around with your eyes.`


6. Ask the participant to press the "2" button on the gamepad to close the "gaze check" window and start the calibration. A 5-point calibration will take place. A window will open with the calibration results: determine their quality.  The Matlab window will ask if you want to accept the calibration.  If the calibration looks good, type 'y' and then Return. If the calibration is bad, type 'n', press Return, then specify that number of points to recalibrate and hit Return.  In case of multiple complete failures to calibrate with a participant wearing glasses, ask whether the glasses are for long-distance viewing or reading (or both).  If the participant can comfortably read without their glasses (ask them if it will cause discomfort), it is acceptable AS A LAST RESORT to remove their glasses for the experiment (make a note on the sign-in sheet about the calibration difficulties and your solution).  **This should not happen more than about once per thirty participants**  Once you have typed 'y', Matlab will ask for the subject number.


### 5a. Gaze Quality coding (Calibration examples)

1. Poor

[[images/Gaze1.png | 300 px]]

2. Mediocre

[[images/Gaze2.png | 300 px]]

3. Good

[[images/Gaze3.png | 300 px]]

4. Excellent

[[images/Gaze4.png | 300 px]]


### 6. After calibration

1. As soon as the calibration is finished, talk to the participant about the importance of sitting still: 

`The eye-tracker was calibrated to the position your head is in right now: this means you cannot move your chair closer to the screen or side-to-side. Please keep your back aligned with the back of the chair. You are completely free to move your eyes around the screen, but please keep your body and head in this position. This will help us to collect good, clean data. If the calibration breaks, we will likely lose all data after that point.`

Enter the subject number.

2. Talk to the participant about the importance of being a good participant: 

`Ok, I am about to start the experiment. This is a study of human gaze and attention. Because it is a real study and the results will be published in a scientific journal, it is very important for the integrity of the data that you try your best.`

* REMEMBER: We run with lights on high!

3. Tell the participant what to expect: 

`This experiment will take just over 30 minutes. Please read the simple instructions, and be sure to maintain your sitting position for the duration of the experiment.  You'll be looking at famous artistic images.  If you knock rhythmically on the door behind you, without looking away from the screen, I'll be able to find which booth you're in and come to answer any questions you may have; but try to move as little as possible so that we can maintain the eye tracker calibration. Thank you.  You may begin.`


## 7. General while-the-participant-is-in-the-booth instructions

1. Ensure the participant's running room door is shut tight.
2. If you haven't done so already, mark down on the recording sheet the subject number AND the booth number, whether the subject is wearing glasses or contact lenses, and any concerns. 
3. Finish any leftover administrative stuff while the subject runs (award the credit, update the running log etc).
4. Take the subject’s consent form to the back room and put it in a pile with the other ArtView consent forms.
5. Give the participant his or her credit on the RPS system. While doing this, fill out a Research Participant Verification Form – you can get all of the participant’s information from the RPS site. Where it says Project name this is the confusing name that RPS gives our project (e.g. PELIL34). Check off 2 credits since the current experiment is 60 minutes long.  Where it says Signature this is YOUR signature, not the subject’s – this is in case RPS dies so the subject has confirmation that yes, they did come run in your experiment. This goes to the participant when they completely finish the experiment.
6. Pull out a debriefing form (from the wall behind you) and put it with the RPS receipt to give to the subject when they’re done.  We are required by RPS to debrief all participants, so they all need to get one. We also want more people to think attention and category learning is interesting, so they should know more about this stuff. 

## 8. General closing instructions

1. If you have not done so already, ask the participant whether they are wearing contacts.
2. Tell the participant to read the debrief sheet, and give them their RPS receipt.
3. Ask them if they have any questions about the experiment or our research.
4. Update the wiki with information such as 'time of exit' -- don't forget your initials!

## 9. Are you the last person to run subjects today?

1. **Unplug the eyetrackers(!)** and turn off the lights in each room.
2. Please clean up the running room station before you leave. Make sure the clipboards have consent forms on them, and that papers are not randomly strewn. 
3. Log out of RPS and github: [[https://github.com/logout]]