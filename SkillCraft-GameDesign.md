'''Back to SkillCraft_Articles''' [[SkillCraft_Articles]]

==Readings to Do:==
[[CrushRykerLotion_Articles]]
*Please make sure to remove any articles that you have reviewed from this list. Thanks.

==Media Done:==
[[CrushRykerLotion_Media]]

==Readings Done:==

===Game Design===
[[SkillCraft GameDesign]]
====Roberts, D. L., Furst, M. L., Dorn, B., & Isbell, C. L. (2009). Using influence and persuasion to shape player experiences. Proceedings of the 2009 ACM SIGGRAPH Symposium on Video Games - Sandbox ’09, 23. New York, New York, USA: ACM Press. doi: 10.1145/1581073.1581077.====

'''Purpose:'''
*pilot study on the use of influence to guide player behavior in an interactive storytelling environment. Discusses the need for authoring support in drama management systems and present computational models of influence as a method to meet that need.
*Our theory is based on designing computational models of influence to allow the system to reason about how best to shape the player’s experience and automatically create utterances that are both meaningful in the environment and will persuade the player to behave in a particular manner or make desirable decisions.
*Presented an argument for using models of influence as tools to shape players’ experiences in interactive settings. 
*Presented a choose-your-own-adventure-style architecture that we have implemented and used to study and quantify the effect of influence statements based on the principle of scarcity. 
*Found that there is a measurable difference in players’ behavior when influence statements are used and that the difference is statistically significant.
*Presented data that describes the effect of the influence statements on the players’ perceptions of their experience.

'''Method:'''
*analysis of the data that indicates the potential effectiveness of influence statements on affecting player decisions and comment on players’ perceptions of self-agency with or without those statements.
*implement an omniscient coordinator that tracks the player’s experience and adapts the environment to bring about a targeted progression of events.

'''Concepts:'''
*three design problems must be solved to fully implement a drama management system: 
1. The system must have a way of representing the state of the narrative and the author’s goals for the experience.
2. The system must have actions that provide it a way to affect the environment. More importantly, the system must be able to reason about how the actions it takes will affect both the player’s experience and achieving the author’s goal. 
3. The system must have a way to ensure consistency of the actions it takes given the current state of the environment.

*influence a player to adopt a long term goal rather than simply accomplish a short term task. Take, for example, the task of trying to convince a player to mow her lawn. This type of goal would be achieved through the physical manipulation of the environment using a type of “lock-and-key” approach— progress in the experience is halted (the lock) until the player performs the desired task (the key).

*six principles of influence:
**'''Reciprocation:''' give and take; when someone does something for us we feel obligated to return in kind.
**'''Consistency:''' we have a near-obsessive desire to appear consistent with what we have already done or said. 
**'''Social Proof:''' we look to others, especially those similar to us, to determine the appropriate action to take. 
**'''Liking:''' the more we like someone, the more willing we are to acquiesce to her requests. 
**'''Authority:''' we have a deep sense of duty to authority.
**'''Scarcity:''' something that, on its own merits, holds little appeal to us will be come decidedly more enticing if it will soon become unavailable to 

*Used properly, each of these principles by themselves, or in combination with another, can greatly increase the likelihood of someone complying with a request. It is worth noting that these principles can never guarantee compliance. We believe this is an important feature of our approach: while the careful application of these principles of influence can greatly increase the chances of a player choosing to act in a manner the author prescribes, she always has a choice. Thus, the affordance for self-agency is strictly preserved.

'''Results:'''
'''Goal Realization''' The major finding of this study is that inserting influence statements based on the principle of scarcity can have a statistically significant effect on the frequency that goals are realized. Of the 59 participants who completed the story and took part in the exit survey, 33 were randomly assigned to the control group and 27 were randomly assigned to the treatment group. In the control group, 17 out of the 33 (or 51.5%) participants bought fish during the story whereas in the treatment group, 21 out of the 26 (or 80.8%) of the participants bought fish. This difference is significant with p = 0.0286 (see “goal” in Table 1).
[[images/RobertsTable1.jpg]]

'''Points of Interest:'''
The concept of influencing players to adopt a long term goal rather than simply accomplish a short term task has many implications towards training regimes and professional practice. 

--[[User:Lee|Lee]] 14:49, 23 June 2011 (PDT)

====Juul, J., & Norton, M. (2009). Easy to Use and Incredibly Difficult : On the Mythical Border between Interface and Gameplay. Interface, 107-112.====

'''Interface:''' is considered to be the software and hardware tools that the player uses to understand and affect game state. The interface can include controller buttons, mouse clicks, menus, status bars, and field of view.
*Successful interfaces depend highly on the player's expectations. - toribash (joints) vs. SF (body)

'''Gameplay:''' core activity of the game which is accessed through the interface.
*Games are not committed to be about anything or to achieve anything, but can be designed for optimum experience, wherever that experience may be found.
*Games are an activity not simply about accomplishing something, but about the beauty of the activity itself.

It is important to create games with the right amount of challenge, while emphasizing that using the interface ("input/output systems") should be effortless.

Interaction instruments at the disposal of a user, and the domain objects that the user can use the interaction instruments to operate upon.

Standard from game design literature is that quality video games are easy to learn, but difficult to master.[the interface should be easy to learn, but the gameplay should be difficult to master.]
*Example: Street Fighter games, the interface is easy but to master it one must memorize and master the convoluted button combinations for special moves and optimizing the timing of attacks. 
*Memorization is part of the gameplay challenge - similar to chess and knowing the pieces restrictions and strategies. (gamespot April fool's article where they reviewed chess to the modern standards of video game reviews, it failed due to memorization)
*Example of simplifying the interface that reduces the challenge - computer chess game that when selecting a piece overlays all the possible movements that piece can exhibit. 

What is a game?
*Examples:
**Pick-up-sticks & Jenga - little strategy, but the challenge is directly a result of the interface. 
**WarioWare: Smooth Moves - the gameplay challenge is understanding the interaction instruments, not the domain objects.
		
Video game history develops by shifting focus, by redefining what the game is. Music games have also redefined what a video game can be as they are almost completely without strategic choices.

'''Blizzard uses the term skill differentiation''' to describe how requiring a range of skills allows players to grow: a real-time strategy game can have "twitch" skills, multitasking, strategic thinking, understanding of economy, knowledge of a map, and so on, as differentiators. From this perspective, a difficult-to-use interface simply adds an extra skill differentiator by which players can improve themselves.

Bernard Suits argues that to play a game is to bring about a state of affairs using the less efficient means possible and stresses inefficiency as a core trait of games.
*This claim is the exact opposite of the usual approach to productivity software, in which much work is put into making the available tools efficient and easy to use. This discrepancy comes in part from Suits' notion of prelusory goals: Suits argues that all games are based on goals that exist prior to the creation of a game - moving a ball into the hole in golf is such a prelusory goal.
*While this notion has been criticized[24], it does frame games as having naturally easy goals that by design are made difficult to attain. Conversely, the basic assumption in usability may be that computer systems are naturally difficult, and must then be made easy by design.

====Game design workshop: a playcentric approach to creating innovative games By Tracy Fullerton, Christopher Swain, Steven Hoffman. Pg 300.====

'''Rob Pardo:''' WarCraft 3 designer and balance manager - wanted to make the game less about 'fodder' units and macro-management and more about the Hero Units and small armies - reasoning that lead to the concept of Upkeep. 

Beta-testing during development - need to include content that - 'no matter how great we think the uunit play, once progamer-types, who're going to play much more than we'll ever play and at a much higher skill level, get a hold of it that we're going to have to change things.'

Prado uses War 3 replays statistics and data mining to determine if strategies are actually causing imbalance or whether it just needed time for people to create the proper counter-strategy for it. 

A game designer is NOT the idea generator - their job is to be a conduit for other's ideas and packaging it within the overall framework of the game.