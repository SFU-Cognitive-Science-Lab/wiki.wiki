Alpha Beta Testing for the win!

= Goal =

The goal of Alpha-Beta testing is to ensure that our experiments are in tip-top shape before we release them on the unsuspecting public. By tip-top shape we mean the experiment...

*won't crash when we have participants who do strange things
*records data in a way that we can readily analyze
*has simple, unambiguous instructions
*can be completed in the allocated time frame
*is testing what we want it to test
*is, to the best of our knowledge, going to do all of the above efficiently, effectively, ensuring the fewest dropped subjects and most usable data any cognitive scientist could dream of - which we will use to discover new things, and more importantly, show other people are wrong.

= Alpha Testing =

Alpha testing is the first stage of testing, which is targeted towards the experimental design - ''does this experiment test what we want it to test?'' 


'''Anything that might bias the results should be considered and resolved:'''
*Left side bias
*Feature bias
*Alpha-numeric bias


'''Any confounds should be addressed and dealt with:'''
*Ambiguities in instructions
*Any issues with the user interface
*Any distractions encountered throughout experiment
*Ease of using the mouse/controls for consistent gaze


'''The experiment output should be correct'''
*Ensure data is formatted properly
*Ensure all pieces of information that needed to be recorded per trial are recorded
*Ensure that all trials output the same type, and correct data
*'''This will be the programmers responsibility, so double check data after testers run!!!!'''


'''The interface with participant is clean and clear'''
*Text should be in high contrast with background
*Instructions should be simple, easy to follow
*The interaction between software and user should be as consistent as possible (if you're using the mouse, always use the mouse)
*The examples used are good and give participants a clear idea of what to expect


== Coding Suggestions ==

*Ensure any code has a 'trial counter' display before each trial (for testing numbers - subjects <100), so data can be recorded during alpha/beta effectively
*Ensure the interface is consistent (same action causes same response), has text contrasted with background (easy to read), has simple instructions
*Double check people's data after they've finished testing the experiment for you!!! 

= Beta Testing = 

Once Alpha testing is complete, and we are confident in our experiment, it is time to make sure the experiment is as idiot-proof as possible. We want to ensure that the experiment will not crash at any point, knowing that some participants are inevitably going to mess around and do some strange, awkward, and unpredictable things. So, for beta testing, try to crash the system!

'''Some advice:'''
* Think of boundary conditions
* Possible infinite loops
* Data type inconsistencies 
* Assumptions that might be broken in data collection.

'''Things you can try:'''
* Take a long time completing a trial or multiple trials.
* Push some random keyboard buttons (try page up, down, esc, spacebar, the Eject button).
* Try pushing some random mouse buttons like the middle mouse button, mess with the scroll button, push the side buttons.
* Clicking the mouse button in random locations.
* Clicking/pushing keys during transitions between screens.
* Try giving incorrect answers constantly.
* Giving very quick responses for many trials in a row.

= Alpha/Beta Test Numbers =

[[Alpha/beta test numbers]]

= Alpha and Beta pdf Checklists =

Alpha List: [http://cslab.psyc.sfu.ca/wiki/images/archive/7/72/20090727183000!Alpha_Testing.pdf here].

[[Media:8020_alpha.pdf]] - 8020 Alpha testing checklist


Beta List: [http://cslab.psyc.sfu.ca/wiki/images/b/b0/Beta_Testing_Checklist.pdf here].