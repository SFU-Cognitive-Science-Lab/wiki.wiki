# Subject Running Procedures

These are very precise running procedures for using the RPS system to run subjects. If you need help using the RPS system, there are detailed instructions here: [[Using_RPS]] and further help here: [[FAQ & Troubleshooting]]

## 1. General Starting Instructions

* There should be a hard copy of the instructions -- print out these instructions at the running station desk.
* Load up Firefox. Your default tabs should be: this page, RPS Login, and the HomeostaticLearning running log. There are links to these pages in Firefox if they do not open. You will need to log in to view the pages.
* Expect as many subjects as allowed for with 3 eye trackers running at any given time. Each subject comes in staggered by 5 minutes. i.e. 8:00, 8:05, 8:10, 9:00, 9:05, 9:10 ---> 4:00, 4:05, 4:10

### 2. Are you the first person to run subjects today?

1. Turn on all 3 eye tracking computers (booths 3, 7 and 9). 
2. [Eye tracking only] Plug in the eye trackers.
3. Log on to the computers. user: collect pass: collabor812534? 
4. [Eye tracking only] Ensure that the monitor is parallel with the desk using the levels located at the reception desk.
5. [Eye tracking only] The red dot helps you centre the eye tracker, but always use the measuring tape to ensure that the distance from the eye tracker to the base of the monitor is consistent with what's in the the configuration file. This should *never* change within a single experiment.
6. [Eye tracking only] The eye trackers' angles should never change within an experiment (and ideally stay consistent if there are multiple experiments underway); check the angle on the right of the eye tracker and ensure that it matches the configuration file. 

### 3. Before participants arrive

1. Get your subject numbers handy from the paper/wiki log.
2. Put on a lab coat and assume your most professorial demeanour. Wear a science hat if you must.

### 4. Welcome the participant

1. THANK the participant first and foremost:

`We really appreciate your participation in this experiment. Thank you for taking the time to help out science!` 

Make them feel like they're doing something valuable rather than something simply for course credit!

2. Introduce yourself. Speak calmly but authoritatively. 
3. Confirm the participant's booking on RPS.  
4. Have the participant fill out an informed consent form.
5. While they are looking at the informed consent form, write down the participant's sex, the booth they will be running in, arrival time, and glasses/contacts/neither on the log sheet. Also award them their credit on the RPS site.

### 5. Seating and calibrating the participant [Eye tracking only]

1. Bring the subject to the appropriate booth and have them sit down. If it is busy, you may seat multiple subjects at the same time. 
2.  Ask them to place their chair in the middle of the room so they are squarely in front of the screen. Make sure they are seated comfortably -- they'll be in this position for a while.
3. [Eye tracking only] Measure the participant's eyes so that they are 60cm from the eye tracker. ALWAYS USE THE MEASURING TAPE! Ask the participant to move their seat up/down/forward/backward as necessary. If the subject has bangs, ask them to keep them out of their eyes. We have had previous participants report eye strain, so before you calibrate the participant, make sure that they are comfortable and that they know they are free to exit the experiment at any time: 

`If you find that your eyes are straining, or if you're experiencing any other discomfort, it's completely fine for you to stop the experiment at any time. You'll still receive your research credit, and you won't receive any penalties.`


4. [Eye tracking only] DO NOT use Clearview to calibrate Matlab experiments. Click the shortcut for the experiment (if an error pops up, close it and open the experiment again) and wait for it to load. Run the experiment immediately to start the calibration. A gaze check window will open so that you can ensure the participant is seated centrally. 
5. [Eye tracking only] Before you run the calibration, tell the subject what they’re about to see: 

`I'm about to calibrate the eye tracker so that it can tell what you are looking at. Once the calibration is finished, it is going to be very important for you to keep your head and body still in order to maintain the calibration. You will see a red dot with a blue centre moving around the screen. Please keep your head still, but follow the little blue dot around with your eyes.`


6. [Eye tracking only] Ask the participant to press the spacebar to close the gaze check window and start the calibration. A 3-point calibration will take place. Shift the window aside to see the calibration results (it opens up in a separate window). Matlab will then ask if you want to accept the calibration. If the calibration looks good, type 'y' and then Return. If the calibration is bad, type 'n', press Return, then specify that number of points to recalibrate and hit Return. Once you have typed 'y', Matlab will ask for the subject number.


### 6. Gaze quality coding [Eye tracking only]

1. Poor

[[images/Gaze1.png | 300 px]]

2. Mediocre

[[images/Gaze2.png | 300 px]]

3. Good

[[images/Gaze3.png | 300 px]]

4. Excellent

[[images/Gaze4.png | 300 px]]


### 7. After calibration

1. [Eye tracking only] As soon as the calibration is finished, talk to the participant about the importance of sitting still: 

`The eye-tracker was calibrated to the position your head is in right now. This means you cannot move your chair closer to the screen or side-to-side. Please keep your back aligned with the back of the chair. You are completely free to move your eyes around and look at whatever you want, but please keep your body in this position. This will help us to collect good, clean data.`

2. Talk to the participant about the importance of being a good participant: 

`Ok, I am about to start the experiment. This is a study of human learning and attention. Because it is a real study and the results will be published in a scientific journal, it is very important for the integrity of the data that you try your best.`

* REMEMBER: We run with lights on high!


***

## Instructions for running [SIVEN48](SIVEN48-(Homeostatic-Learning)-Participant-Running-Log)

### Notes: 
* Not an eye tracking experiment. 
* Ask the participant on a scale of 1-10 how hard they found it to tell all the colours apart in general.

***

1. Open up the experiment shortcut from the desktop called "SIVEN48". This will open Matlab. Press the "run" arrow to start the experiment.
2. Tell the participant what to expect: 

`This experiment should take up to half an hour. You will be playing a visual change detection game where you will try to detect changes in the numbers of colours that appear on the screen. There are lots of instructions before the experiment begins explaining what will be expected of you. These instructions are thorough and will tell you everything that you need to know. Pay close attention to them so you can complete the task to the best of your ability. If you start the experiment and don't understand what is happening, please let me know -- knock on the door, and keep knocking so that I know for sure which booth you're in. Thank you.`



## Instructions for running [VILOM47](VILOM47-(Covert-Learning)-Participant-Running-Log)

1. Open up the experiment shortcut from the desktop called "VILOM47". This will open Matlab. Press the "run" arrow to start the experiment.
2. Tell the participant what to expect: 

`This experiment should take up to half an hour. You will be playing a category learning game where you will try to detect changes in the numbers of colours that appear on the screen. There are lots of instructions before the experiment begins explaining what will be expected of you. These instructions are thorough and will tell you everything that you need to know. Pay close attention to them so you can complete the task to the best of your ability. If you start the experiment and don't understand what is happening, please let me know -- knock on the door, and keep knocking so that I know for sure which booth you're in, but try to move as little as possible so that we can maintain the eye tracker calibration. Thank you.`

3. When the subject finishes the experiment, please ask them how well they could distinguish the various colours and record it on the wiki as you give them the debrief form. 

***


## 8. General while-the-participant-is-in-the-booth instructions

1. Ensure the participant's running room door is shut tight.
2. If you haven't done so already, mark down on the recording sheet the subject number AND the booth number, whether the subject is wearing glasses or contact lenses, and any concerns. 
3. Get some administrative stuff out of the way while the subject runs (award the credit, update the running log etc).
4. Take the subject’s consent form to the back room and add it to the giant pile of consent forms.
5. Give the participant his or her credit on the RPS system. While doing this, fill out a Research Participant Verification Form – you can get all of the participant’s information from the RPS site. Where it says Project name this is the confusing name that RPS gives our project (e.g. SIVUG48). Check off 1 credits since the current experiment is 30 minutes long.  Where it says Signature this is YOUR signature, not the subject’s – this is in case RPS dies so the subject has confirmation that yes, they did come run in your experiment. This goes to the participant when they completely finish the experiment.
6. Pull out a debriefing form (from the wall behind you) and put it with the RPS receipt to give to the subject when they’re done.  We are required by RPS to debrief all participants, so they all need to get one. We also want more people to think attention and category learning is interesting, so they should know more about this stuff. 

## 9. General closing instructions

1. If you have not done so already, ask the participant if they are wearing contacts.
2. Hand them the debrief sheet and the RPS receipt.
3. Ask them if they have any questions about the experiment or our research. We want people to think science is awesome!
4. Update the wiki with information such as how long it took them -- don't forget your initials!


## 10. Are you the last person to run subjects today?

1. Unplug the eyetrackers and turn off the lights in each box.
2. Please clean up the running room station before you leave. Make sure the clipboards have consent forms on them, and that papers are not randomly strewn. 
3. Log out of RPS and github: [[https://github.com/logout]]