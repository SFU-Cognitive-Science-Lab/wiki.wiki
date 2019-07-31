`note: put newest on top`

# July 31

## feedback
- kat talked about her conference :) specific notes in kat's notebook

## exnovo
- added laser to game
- data collection: records what you did, what sequence should have been (as opposed to flattened sequence)
- practice mode added (all 12 enemies at once)
- working on third layer
- how to show stripes in menu?
- training on sequences of different depths? (i.e. go for depth instead of breadth)
- run this as a multi-week thing?
- successful interface: faster than menu & more learnable/memorable than hotkeys
- menu vs strict hotkey vs full interface
- conceptual organization of key function 

## fall
- will run fb probably
- hopefully will run exnovo as well (end of semester) {what is the control condition? hotkeys? toolbar? same menu but clicking instead? toolbar but clicking? drop-down menu? dropdown menu lining colour of alien up with key sequence (emma's idea)?}

## vr
- most of the data in sql (need to fix a couple of things/check over)
- then will want to run stats (jordan?)
- accuracy, fix duration, count, rt, relevant/irrelevant


# July 17

## exnovo
- mark put new colours in -- test when you have a chance!
- colours are now organized more gradient-like (organized near similar ones) to better reflect what the point of the UI was
- colours are now less distinct...but still worked for mark

## organization
- see new home page format! (task assignment etc.)
- and put new stuff on the top
- will start mapping out how the VR paper will go 

# July 10

## lab organization
- talked about structure of data in SQL tables
- see presentations on the vault or linked in wiki
- robin working on organizing the wiki better

- vault, git etc. ... how we organize data in the lab

## misc
- want to change door code before next semester

# July 3

### vr data
- need to get vr/3d data into sql table (but requires new sqlimport?)
- add a new condition to existing SQLImport (ExpLvl, TrialLvl, FixLvl)
- will ask cal to look at (otherwise kat will try to do)
- kat will send him format of final table to match

- people who want to be involved in the vr paper: sean, ishan, emma, thomas, robin
- need to write analysis code, review/verify, format data, and then write, do stats, produce plots, etc. 

- (analyze w some clustering/AI techniques if anyone wants to learn/work on)

### misc
- will pick a day to go over matlab, explain data formatting slash where stuff is located (next meeting)
- in the meantime, look over matlab resources (sent out by kat today)

### feedback
- build model from asset (big data set), then see if it extends to others
- extension across conditions? (especially: across fixed/self-paced)
- what influences speed of learning?
- {what measures best illustrate what people are doing during feedback...and how do we predict from this}

- mini pre-experiment tests to determine whether they will learn?? based on predictors we establish from experimental data

### UI
- new shootout mode: enemy appears in centre, participant reacts (enemies one at a time)
- we measure RT/UI use
- shootout mode saves participant data
- what data do we want to collect??

- final version will somehow combine game modes (learn in regular, test in shootout??)









# June 12
- how will exnovo work w more productivity-focused programs (i.e. not games)
- API available (for microsoft for sure, will check for apple)...can use to map interface commands to real program commands
- spatial considerations? i.e. moving wrist to make selections vs tapping finger
- what's the _most intuitive_ thing that will scale to people doing real work/real productivity <-- this is our goal
- how will people learn these things...how do you make it easier for people to learn...training mode? customizability? 

# June 5

{abstract buffet}

# May 29th 
ABSTRACT BUFFET MOVED TO NEXT WEEK

## ui notes
	- Make the bottom left corner indicator larger
	- Show tutorial instructions at center screen in beginning of level.
	- Ye olde yerkes dodson : how fast should the aliens move
		○ Would be a useful IV for measuring impact of speed (time constraints
	- Make sure that aliens match coloured button. We aren't measuring ability to learn categories; we are measuring ease of learning a novel interface.
	- Mini game to get learning data across levels.

### interface stress test?
	* Normal Rounds: standard game
		* Time between consecutive key presses
		* # misses
		* # wrong bullets selected for target
		* # accurate shots
		* # correct bullet selected
		* # aliens escaped
	* Speed rounds: aliens moving faster, or double the number of aliens
		* Time between consecutive key presses
		* # misses
		* # wrong bullets selected for target
		* # accurate shots
		* # correct bullet selected
		* # aliens escaped
	* Accuracy rounds: 10 bullets to 10 aliens
		* Time between consecutive key presses
		* # misses
		* # wrong bullets selected for target
		* # accurate shots
		* # correct bullet selected
		* # aliens escaped
	* Mini-game single shot reaction time tests
		* Time between consecutive key presses
		* Correct bullet?
		* Optimal path chosen (no backstepping)

# May 22
## UI
- thomas updated: sounds + colours + animation (looks great!)
- pinky finger should be back 1 vs. start over from top ??
- can toggle on/off animation, colour, sounds
- sean worked on game...UI integrated w first 3 levels
- 1: first 3, 2: new 3, 3: all 6
- feedback on game so far: feels like can't shoot when close, maybe introduce 2 new ones at a time instead of 3?, adjust speed? (easy v medium v hard), produce bullets faster. maybe 2 levels for each new set of 3? level length contingent on success (eg. 10 in a row to get out)? maybe didn't focus on interface itself, enemies walk back and forth? 

- everyone should play game once it is "ready" ! (2 weeks) be ready to give feedback
- voting on name: 

# May 15

## startrak
- resubmitted? recently??

## ui
- thomas added coloured boxes, movement of (something?)
- more levels added to game (sean) --> # enemies, speed etc changes w level
- main menu added
- learning association bw buttons & effects vs. being told associations (do you put the bullets or the enemies on the ui button?)
- learning/explore mode (no time pressure, testing out interface)
- look stuff up about UI class (cmpt 363)...what are the "standards" of UI design
- tyrus ???
- abstract buffet next week! look for things that could go in the intro...established things about principles, factors of UI design...anecdotal, historical perspectives on UI design
- microsoft HCI database
- will vote on name next meeting (SLOTH, MESA, NOVEX, HOTKEY...other?)

### vr
- tyrus split up data
- it is on collector user (Mary)
- some data dropped (??)
- kat will get e/t version to fix level table this week
- first analyses: learning curves, optimization, fix duration (note lag... (?)), fb analyses eg. p2 reaction time, p4 reaction time...etc.

# May 8

## summer goals

### feedback
- legit paper
- will look at old experiment data (I think??) with new analyses

### vr
- analyzing the data we have from spring 
- (need to check applicability of workflow/analysis things)
- data is on Mary (collector user)
- optimization should improve w increased difficulty/cost
- criterion point, learning curves, attention to relevant vs irrelevant

### ui
- interface first version, game first version done
- (on computer to start, then will progress to vr)
- want to look into what people have written about user interfaces
- Interaction Design: Beyond human computer interaction (sharp, rogers, & preece 2015) (cmpt 363 textbook)

## for next week:
- looking into interface things, category learning + interface ? (everyone)
- adding levels to game (Sean)
- visual stuff for ui (Thomas)
- going to run ui experiment this summer (use current ethics) (Kat will do RPS app)
