[[EPrimeFunctions0001]] - Get the most recent update of Eprime functions here.

Log:

--[[User:BillChen|Bill]] 15:22, 19 May 2009 (PDT) Functions are documented for version0001. Considering change for Fixation: Allow user to define exact location of the fixation cross.


=Eyetracker Related Code=
Tobii code for the interaction between Tobii Eyetracker and EPrime.

Note that ByRef inputs are passed by reference, and ByVal inputs are passed by values. Since all the functions were written as subroutines since the beginning of the lab, I decided to stick to it. This means that there are no outputs for these "functions". Instead of outputting values, we pass in references for outputs and change the values attached to those references inside the function.

==UserWriteGazeDataFile==
Write or append GazeData stored inside the eyetracker into a file called [subject number]-[booth number].gazedata. We usually call this at the end of every trial.

''Required type declaration for the function''
* UserEyeGazeData: Included Eyetracker Code section. There are two properties, TrialID and TrialPhase, both as String.

'''Input'''
* C: Context. Just put c in it.
* theGazeData:
* theUserEyeGazeData:

=Stimulus Display=

==Fixation==
'''Input'''
* nPos must be an integer between 1 and 9

* Optional input 1 nDuration is the duration of the fixation
* Optional input 2 sTextColor is the color of the fixation
* Optional input 3 sTextBackColor is the color of the background for the fixation square

==TextLine==
'''Input'''
* sText: the text to be displayed
* nPos: the vertical position of the text: 0.0 is the top, 0.5 is the middle, 1.0 is the bottom, etc.

* Optional nFontSize: font size, default 13
* Optional sTextColor: text color, default yellow
* Optional sTextBackColor: background text color, default black

* Example: If you want to display "DLROW OLLEH" in Green and Font 13 in the Middle of the screen with black background, this is how TextLine should be called: TextLine "DLROW OLLEH", 0.5, , "green"

==PasteImage==
Paste an image onto the display.

'''Input'''
* sFilePath: The path and name of the image file
* nImageWidth: The width of the image
* nImageHeigh: The height of the image
* nImageLocationX: X coordinate of the top left corner of the target location
* nImageLocationY: Y coordinate of the top left corner of the target location
* (Optional) sKey: For pasting with transparency, choose a color not in the foreground image, or is in the background image at the paste location, and put the color in here

==SetRect==
Set a rectangle. It's usually just four lines of code anyway but here's a function

'''Input'''
* Region as Rect: A defined, but undeclared rectangle
* nTop as Integer: The top bound of the rectangle
* nLeft as Integer: The left bound of the rectangle
* nBottom as Integer: The bottom bound of the rectangle
* nRight as Integer: The right bound of the rectangle

==DrawButton==
'''Input'''
* ByRef Area as Rect: A rectangle for where the button should be
* sLabel as String: The label of the button

* Optional ByVal sPenColor
* Optional ByVal nFontSize
* Optional ByVal sBackColor
* Optional ByVal nThickness

Note: This is a separate function from DrawButtons so that we don't have to set the arrays (which can be a real pain in our metaphorical bottoms in Eprime) for the buttons and labels when we're drawing single buttons.

==DrawButtons==
'''Input'''
* ByRef Areas() as Rect: An array of rectangles for where the buttons should be
* ByRef Labels() as String: An array of strings for the button labels

* Optional ByVal sPenColor
* Optional ByVal nFontSize
* Optional ByVal sBackColor
* Optional ByVal nThickness

==ClearScreen==
Clears the screen

=Experiment Control=

==ClickWait==
Halt program until user clicks, thus solving the halting problem.

Based on the MW algorithm.
Don't ask me why there are two do loops.

==ClickWaitRect==
Wait until user click on one of the rectangles
and return which rectangle the user clicked on

'''Input'''
* ByRef Areas() as Rect: An ordered array of rectangles
* ByRef nResponse as Integer: If the user clicked in the area of the first rectangle, nResponse is set to 1, etc.

=Experiment Set-up=

==NormalizeLength==
'''Input'''
* nNumber: a number
* nLength: a length

'''Output'''
* sNumber: the number as a string of that length.

* Example: s = NormalizeLength(3, 4), output is "0003"


==RandomizeString==
'''Input'''
* sText: the string to be randomized
* (Optional) nStringLength: the length of each string block

* Example: to randomize s = "101010141414" into something like "141014141010", call RandomizeString s, 2

==SetUpTrialList==
Set up a trial list. Very hard to explain, but quite useful once you figure it out.

'''Input'''
* lBlock: The list to be set
* nStart: The line number of the first line of the block to be set
* nEnd: The line number of the last line of the block to be set
* sAttrib: The name of the attribute column to be set
* sConditions: A string collection of all the conditions to be set
* (Optional) nStringLength: The length of the condition string segment for each trial

* Example: If I want to set trial 26 - 28 in "experiment" list to three randomized "stimulus" condition, "ce", "cb", "ae"

 * First, set up the condition string: s = "cecbae" (In reality you'll probably need a
 for loop concatenation to construct this string, because there will be more than three
 trials)
 * Second, randomize the condition string: Randomize s, 2
 * Third, set up trial list: SetUpTrialList experiment, 26, 28, "Stimulus", s, 2

The corresponding column of the list will be good to go.

=File I/O=

==SaveListToFile==
Save a list into a tab delimited text file.

'''Input'''
* lBlock: The list to be written into the file
* sFilePath: Path and name of the text file
* nStart: The first line of the block to be recorded
* nEnd: The last line of the block to be recorded
* sAttributes(): An Array containing the names of the columns to be recorded


'''Example Tutorial'''

*note this is unfinished. - --[[User:Jordanb|Jordanb]] 13:04, 16 September 2011 (PDT)


1. Create an experiment

2. Within this experiment, create an experimental procedure and call your experiment name - in my case 'Enveye'

3. Select 'Window' >> 'Script. Copy and paste Bill's script into the user tab.

4. Drag an InLine icon from the left hand side into the experiment procedure and call this 'Initialize'. You will use this to setup the category structure. The first few lines will get the subject number from the dialogue box when people first sit in the booth. You can use this subject to divide up the conditions. In this file you will see lines like: 
SetUpTrialList Trials, 1, 24, "Feature1Value", "000011111111111111111111" 
Don't worry about this for now, it will make sense momentarily. Grab the text from a previous experiment.

5. You can now drag inline slides for your instructions. You can use statements like this:
Textline "Breaking news!", 0.25
which have the obvious meaning of displaying that text, 1/4 of the way down the page. Additionally these commands have obvious interpretations:
PasteImage "C:/5to1/Images/stick01.png", 80, 80, 880, 720
Sleep 6000

6. Every InLine slide needs to be separated by a 'PressAnyToContinue'slide. Double click this icon and click on the property pages icon in the top left. Select 'Duration/Input'. For 'Duration' select 'infinite. For 'Timing Mode' select 'event'. Add a joystick or whatever as your input device. 'Allowable should be set to 'Any'. 'End Action' should be 'Terminate'. You can also manipulate this slide just like a powerpoint slide essentially. Play around in there - it's very strightforward.

7. If you want to script within any of the InLine files consider the following examples:

a) ensuring that the subject has pressed a button that you want them to select.

i) add a slide to the procedure.
ii) call it Practice2. Data Logging - response only. Reponse Options: Allowable - 5678. Everything else the same as #7. Moving over to Logging, turn on RESP. 
iii) Now that we've made it so that subjects can only leave the slide if they hit one of the top buttons of the gamepad and collected the response they do make, we can move to an InLine that uses that information. Consider this conditional:

if Practice2.RESP = CatA2Button Then

	ClearScreen("green")

else

	ClearScreen("red")
End If

dim PracticeFeedbackResponse as string

if Practice2.RESP = CatA1Button Then

	PracticeFeedbackResponse = "A1"

else if Practice2.RESP = CatA2Button Then

	PracticeFeedbackResponse = "A2"

else if Practice2.RESP = CatB1Button Then
	PracticeFeedbackResponse = "B1"

else

	PracticeFeedbackResponse = "B2"

End If

What we can see here is how to access the stored response and also how to declare a variable and store content to it.


9. Now it's time to enable the eye-tracker. Select 'PackageCall' on the left and drag it into your experiment procedure. Open this up and select 'TET' as the package, 'open' as the routine and 'c' as the parameters. Name this TETOpen.

10. Now open a gazefile. Same process as #9 but call 'OpenGazaeDataFile' and name it TETOpenGazeFile. The routing will be 'OpenGazeDataFile'

11. Now time to make sure the eye tracker is tracking. Same process as 9 and 10 but routine = TrackStatus

12. Here comes the first list. This will only have one level and it will be your experiment level. You will need to call this something like EnveyeExpLvl. In it will be all your experiment level variables - things like subject number, condition number, the category and button locations (this should be counter balanced so you'll need to store the mapping here in the experiment level). 

13. This is kind of confusing but you need to now drag a procedure under this list called 'nada'. That's it.

14. Now this is where the Blocks list begis...