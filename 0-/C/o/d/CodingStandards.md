A coding standard, or enforcing various conventions related to programming, is a way to keep code consistent even when written by different people. In the Cognitive Science Lab, we have to write various programs and scripts that help us with our research program. Sometimes we have to go back to verify that the programs we wrote are right, or to see specifically how something is done. In many cases, the original author of the code is either gone, dead or doesn't remember why or what the heck he or she wrote. A successful coding standard can eliminate these problems in the future.

== General Coding Guidelines ==
There are a few key conventions that everyone in the lab should follow at all times. These standards are also general enough to be applied to all programming languages and paradigms - they are just good style conventions and make code easier to read and understand.

=== Naming Is Important ===
Taken from possiblity.com:

''"A name is the result of a long deep thought process about the ecology it lives in. Only a programmer who understands the system as a whole can create a name that "fits" with the system. If the name is appropriate everything fits together naturally, relationships are clear, meaning is derivable, and reasoning from common human expectations works as expected."''

So what does this mean for the average coder? A few things:
* Use [http://en.wikipedia.org/wiki/Camel_case Camel Case], where the first letter of words within your names are capitalized, like ThisVariableName. If you use underscores or some other form of naming, stop it. In the lab we'll be using Camel Case, so get used to it.
* Put a bit of effort into how you name anything in your code. Eliminate variables named "fred" or "poop" - they don't give any indication as to what they're being used for. Some examples (add more of if you can think of some):
** Counter variables - looping or counting variables are frequently misnamed (a popular choice include lowercase letters like 'i', 'x' or 'j'). Instead, add some manner of meaning to your counter - what are you counting or looping over? For example, if I'm looping over fixations, I would name the counter 'FixationsCounter'.
** Temporary or transfer variables - placeholder variables usually get random names. Just prefix the original or target variable name with 'Temp' to add a bit more meaning to your code.

=== Code Reviews ===
Sometimes, for whatever reason, it is necessary to take a long hard look at old code you've created and make sure it's doing things properly. No programmer likes to do this, we all like to think that our code is immaculate and doesn't need to be double-checked. What most industry programmers are deathly afraid of are code review meetings, where programmers sit down together and comb over source code to find mistakes, think of better algorithms and generally review the design and implementation of algorithms. However, according to some industry research, these meetings are not the most effective method of reviewing source code. If code does need to be reviewed, here are some things you can do that work just as well (if not better) than full code review meetings:
* Asynchronous reviews are as effective as synchronous reviews. This means that having four programmers sit over a sheet of code is unnecessary - instead, you can have each coder review the source code individually. However, when evaluating or deciding on a design rather than an implementation, a meeting-based review or brainstorm seems to be more effective. Bottom line: if you're reviewing/designing '''before''' you start implementing, meet all at once. If you're reviewing '''after''' you've implemented, you can meet individually.
* Using two inspectors is as effective as using four or more. Try to get computing scientists, though :).
* Scenario or perspective-based review sessions are more effective than ad-hoc or checklist-based review sessions. This is related to '''Test-Driven Development''', where test cases are created before a program is implemented or improved, and you have immediate or rapid feedback on the features you develop as you already have the test cases ready to go. This tends to improve source code quality the first time it is created because you know what tests the source code must pass before you start coding.

=== Comments ===
Please comment your code. Do not comment '''after''' you're done coding, comment as you go. Trust me, it's much easier. If you're coding away and your conscience speaks up and tells you, 'You know, these couple of lines here might not make too much sense to other people if they look at it, something should be done,' then you probably need some comments. Some guidelines:
* Again, '''comment as you go'''. Treat comments as source code, not as sugar you sprinkle on your code before it's ready for the world.
* Never explain '''what''' you're doing in the comments, rather explain '''why''' you're doing it. If you're following the other coding conventions, then from the names that you use in your code, the style and the implementation, it should be obvious what the code is doing. Rather, justify why you're doing it. This helps communicate the big picture to other coders if they need to read your code.
* Please include proper function headers. These are comment blocks that are located immediately following a function declaration. It should include a clear description of what the function does, a description of each of the parameters (prefixed by an @ sign), including the type and what it is used for in the function, and a few examples for good measure. For example:
 function [mAOI] = FixationToAOI(mX,mY)
 % Author: [Name]
 % Created: [Date]
 % Cognitive Science Lab, Simon Fraser University
 % Originally Created for: [Experiment Name]
 % Description:
 %     [A brief description of what the script does]
 %     [Example:]
 %     Changes fixation into Areas of Interests
 % Input:
 %     [A list of all the parameter names and a short description. This description includes a type]
 %     [Example:]
 %     mX - a numeric vector housing the x coordinate of the fixation.
 %     mY - a numeric vector housing the y coordinate of the fixation.
 % Output:
 %     [A brief description of what the expected results are]
 %     [Example:]
 %     A table of AoI fixations, starting with t = 0
 % Additional Scripts:
 %     [Optional Scripts needed by this script]
 %
 % Reviewed: [States whether or not the code has been reviewed/Name of the person who reviewed the code]
 % Verified: [States whether or not the code has been verified/Name of the person who verified the code]

=== Code Verification ===
After completing a complex script, it is good to have the code TESTED by you and VERIFIED by someone else. The point of verification is that the programmer does not always catch the same mistakes as someone from an outside perspective would. In our lab, we require that we have all our code verified before we use it in our analysis. Follow these steps prior to giving your scripts to someone else for verification:

* Make sure your function header is COMPLETE and UNDERSTANDABLE. If you feel its too archaic, provide good examples. Make sure you know exactly what sort of output you want.
* TEST it a couple of times yourself. Just because you have code verification doesn't mean that you do not need to test your code. You alone knows what your code does best. Run your function through some values (including edge cases, such as NaNs), and make sure you have the desired output.

== MATLAB-specific Coding Standards ==
In addition to the general coding standards above, the following apply to MATLAB scripts.

=== MATLAB-specific Variable Naming ===
MATLAB is a weakly-typed language (meaning you do not have to declare the type of a variable, that automatically gets determined at run-time). This eliminates the need to incorporate the type of the variable in your variable name. However, MATLAB discerns between matrix, vector or scalar variables types and cell variables types. Therefore, when coding in MATLAB prefix your regular matrix/vector/scalar numeric types with a lowercase m (i.e. mFixationTable) and prefix your cell types with a lowercase c (i.e. cResponseTable).

== E-Prime-specific Coding Standards ==
Different from MATLAB, E-Prime is a pseudo-strongly typed language and thus more naming conventions need to be introduced.

=== E-Prime-specific Variable Naming ===
Both scope and type are part of variable declarations in E-Prime (based on Visual Basic and VBScript). Thus, both scope and type should be incorporated into E-Prime variable names. This can be a pain later one when/if you need to change a variable type (as you need to find/replace all instances of the old variable name with the new one), but this should also encourage programmers to design their code with more forethought before implementing.
* Scope: Global variables '''need''' to be prefixed with a lowercase g. Function variables need to be prefixed with a lowercase f.
* Type: i for integer, d for double, s for string, o for an instance of any class (short for object).
Some examples: giSubjectNumber, fsOutputText, dTrialTime.