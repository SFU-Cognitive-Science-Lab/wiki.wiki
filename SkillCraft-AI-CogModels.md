'''Back to SkillCraft_Articles''' [[SkillCraft_Articles]]

==Readings to Do:==
[[CrushRykerLotion_Articles]]
*Please make sure to remove any articles that you have reviewed from this list. Thanks.

==Media Done:==
[[CrushRykerLotion_Media]]

==Readings Done:==
===AI & Cognitive Modelling===

====Roberts, D. L., Isbell, C., Riedl, M., Bogost, I., & Furst, M. L. (n.d.). On the use of Computational Models of Influence for Interactive Virtual Experience Management. Psychology.====

'''Abstract.''' We highlight some of the characteristics of existing technical approaches to the management of interactive experiences and motivate computational models of influence, a technique we are developing to aid drama managers in the persuasion of players to make decisions that are consistent with an author’s goals. Many of the existing approaches to managing interactive experiences have focused on the physical manipulation of the environment, but we argue instead for the use of theories from social psychology and behavioral economics to affect the adoption of specific goals by the player.

'''Purpose:'''
*three main motivations for this work: 1) provide authors with tools to help them sell their goals to the player; 2) simplify the authoring process by providing a principled approach to concretely implementing abstract authorial goals; and 3) maintaining or increasing the player’s sense of self-agency.

'''Points of Interest:'''
*This paper deals with concepts being applied to RPG style games, but the concepts from social psychology and on influence appear to me to be related to the Spectatorship factors of SC2 casting community and eSports. It may be possible that because of the wide selection of tournements, channels, casters, and professionals available online to watch at any given time, the viewer in a sense may be defining and pursuing their own goals of what they want to watch, and why they are choosing to watch those streams. 

--[[Lee | Lee]] 14:59, 23 June 2011 (PDT)

====Roberts, D. L., Nelson, M. J., Isbell, C. L., Mateas, M., & Littman, M. L. (2006). Targeting Specific Distributions of Trajectories in MDPs Motivation : Drama Management. Computer.====

*TTD-MDPs, a novel class of Markov decision processes where the traditional goal of an agent is changed from finding an optimal trajectory through a state space to realizing a specified distribution of trajectories through the space.


====Roberts, D. L. (2006). Computational Influence for Training and Entertainment. Artificial Intelligence.==== 

'''Interactive Narrative'''
*Interactive: capable of acting on or influencing each other
*Narrative: presentation of events in a purposeful sequence.
*Autonomy for players to at and intent of the system for the player to experience a narrative prescribed by an author. 
*Intent related to the player's experience being dramatic or adhering to an aesthetic.
	  
Robert's main focus has been on '''Declarative Optimization-based Drama Management (DODM)''' which holds 4 main components. 
*1. a list of plot events with precedence constraints; 
*2. A set of abstract drama manager; 
*3. A model of player response to drama manager actions; 
*and 4. An author-specified evaluation function. 

====Coy, J. M. C., & Mateas, M. (2008). An Integrated Agent for Playing Real-Time Strategy Games. Artificial Intelligence, 1313-1318.====

RTS games consist of an object and action complexity, combined with real-time multi-scale play, that provides challenes for game playing AI agents. 
	  
Domain objects: types of mobile units, unit production capabilities, building and unit modifications, and resources that must be gathered, managed, and spent strategically. 
	  
Actions: building and unit construction, upgrades, resource management, and employing unit capabilities during battle. 
	  
Successful RTS players must engage in multiple, simultaneous, real-time tasks. 
	  
RTS games enforce incomplete information in the form of the 'fog of war' that obscures the vision of the map for areas outside of the players units field of view. 
	  
Authors present a novel agent architecture that is decomposed into distinct competencies that mirror the competency distinctions made by expert human players. This is due to the fact that previous agents have focused either on high level strategy tactics or unit mico-management. 
*They applied it to Warcraft 3, but used the '''Wargus engine'''.

SORTS agent (Wintermute, Xu, and Laird, 2007):
*Uses algorithiums based on human perception to form unit groups and focus attention.
*Unit micro is controlled by finite state machines (FSMs), which is managed by global coordinators that employ simple learning to increase their efficiency.
*High level strategic reasoning is completed by the Soar component of the SORTS agent. 

Authors mined information about expert techniques and rules of thumb from the online community to determined the required competencies for their agent.
*Example. Getting behind on economy almost guarantees a loss at expert levels. – yet all rules of thumb have a situations where the rule is violated, "Probe stop" and boosting military size. 
*'''Economy management''' is a major subtask of expert play.
*'''Micro-management''' involves real-time decision-making and is another major subtask.
**Author's referring to kiting as dancing with ranged units and their cooldown.
*'''Tactical decision making''', including a knowledge of common tactics and counter-tactics, is another subtask.
**Terrain properly utilized for defense and attack positions. 
**The knights rush – sacrificing early defense for later offensive power. 
*'''Reconnaissance''' – scouting with an early worker – reveling the opponents strategies and bases physical layout. 
*'''Technology tree''' – a tree of dependencies between different unit and building types. 
 
Playing an RTS game requires the player to pay attention to many facets of the game simultaneously, reacting quickly and appropriately at multiple levels of abstraction including strategy, tactics and unit micro-management. Good RTS play requires a combination of deliberative, planful activity and real-time responsiveness to changing game conditions. ABL was precisely designed to combine reactive, parallel goal pursuit with long-term planfulness.

Authors used ABL (A Behaviour Language) reactive planning language which makes use of distinct problem solving techniques, communicate with each other through ABL’s working memory, and through ABL’s dynamic subgoaling mechanism.

Their agent consists of income, production, tactics, recon, and strategy managers. The author architecture allowed them to modify individual managers and study the effect of increased or decreased competence of a specific manager on the overall strength of the agent.

[[images/VA11.png]]

'''Strategy Manager:''' 
*Determines build order and contains an InitialStrategy module that utilizes the recon manager to determine the distance between the agent’s and opponent’s starting locations on the game map, using thresholds to determine if the distance is small, medium, or large.
*TierStrategy, is the highest priority recurring task in the strategy manager. It is also responsible for determining when to attack, given the number of military units controlled by the agent vs. the opponent. This decision is currently made via empirically determined static thresholds: a 3 unit advantage in favor of the agent for tier one, 5 for tier two, and 8 for tier three.

'''Income Manager:''' 
*is responsible for the details of controlling workers who gather resources, releasing workers for construction and repair tasks, and maintaining a gold to wood income ratio set by the strategy manager.

'''Production Manager:'''
*modules that service three priority queues: a unit production queue, a building production queue, and a queue for repeated cycles of unit training and building construction.

'''Tactics Manager:'''
*Controls unit tasks involved in multi-unit military conflicts. 
*Contains three modules:
**1. Assigns all military units to a unit group and control is shared with the SM.
**2. Keeping unit groups on task.
**3. Removes slain units from the military unit group. 

'''Recon Manager:'''
*Uses aggregate unit information (number of military and worker units per player) and uses perfect information. TM and SM request aggregate information from the RM. 
*RM collects unit info both its opponents and its own unit composition. 
*Future plans for the RM to use the imperfect information and manage units in reconnaissance tasks. 

'''Results:''' 
*The authors agent was tested against two benchmark scripted AI opponents: the soldier's rush, and the knight's rush on a medium and large map.
*Each map and opponent combination was played 15 times. 

[[images/VA12.png]]

*Authors agent won 53% of the games against the knight’s rush, while the highest reported win rate in the literature is 13% (Ponsen et al. 2005). Ponsen, in fact, hypothesizes that the knight’s rush is an optimal Wargus strategy, as an  explanation for why evolutionary learning plus dynamic scripting fairs poorly against the knight’s rush.
*While human players consider the knight's rush a weak strategy and is only employed against a player with insufficient reconnaissance. 
*If enemy opponent is performing the knight's rush, response is to perform a soldier's rush while their defence is limited in early game. 
*Losses suffered by the agent was due to a lack of sophistication of the tactics manager. This is due to the TM failing to utilize terrain in offensive or defence situations and concentrating their units. 
*This is due to parallel decisions being made by other modules and causes small delays in sending tactical commands to individual units and creating a trickling effect of their engagements and are easily defeated. 

====Onta, S. (2007). Case-Based Planning and Execution for Real-Time Strategy Games. Strategy, 164-178.====

Traditional AI techniques fail to play at a human level because of the vast search spaces that RTS games contain and cannot be dealt with by search based AI techniques. Authors extract behavioral knowledge from expert demonstrations in form of individual cases (an expert plays the game and their system observes) and stores them. 
*Odd because you would think that large amounts of replays might provide a better and vaster data set. 
*explained by the game engine being WARGUS (again).
*Takes about 35-40 minutes to train their architecture instead of weeks of programming specific strategies for each individual map at an equivalent level of play. 
*Authors system retrieves the most adequate behavior from the experts and adapts them to the current situation. 

Goal of the research was to create AI techniques that allows game developers to reduce effort needed in developing their AI components (and removing the features of increased AI difficulty by increasing resource collection rates. 
*This was achieved by allowing the system to specify the AI behavior through demonstration instead of case-by-case strategy programming. 
*'''Case Based Planning''' is centered around the idea of planning by remembering instead of planning from scratch. This allowed for learning from the AI mistakes for future responses. 

[[images/VA13.png]]

Behavior acquisition - expert plays the game and is traced. Expert then annotates the trace explaining his goals while performing specific actions. - Set of cases is formed from trace annotations. 

'''Execution Engine:''' consists of two main modules.
*Real-time plan expansion and execution (RTEE) module 
**Maintains and execution tree of the current active goals and subgoals and the b/v's executed to complete those goals. 
**With open goals the RTEE queries the BG module to generate a b/v to solve the goal. 
*Behavior generation (BG) module
**When queried, BG retrieves b/v from case base and sends to RTEE
**After RTEE executes a b/v it sends back to BG for adaptation. 
**Key feature difference from other AI techniques of a delayed adaptation 
**Adaptation process - two adaptation rules in system:
***Unit adaptation - compares to cases and finds most apporiate unit complete the required action (peon to build, soldier to scout, etc.)
***Coordinate adaptation - this applies to basic action that reference particular coordinates on the map (where to move or build).

Programming Languages: STRIPS planning language & ABL b/v language.
Behavior
*Declarative
**Goal
**Preconditions
**Alive conditions
*Procedural
**Sequence
**Parallel
**Action
***Basic actions - move, attack, build, etc. 
***Sensors - number of units, physical layout of opponents base, etc. 
**Subgoal

[[images/VA14.png]]

[[images/VA15.png]]

*Each behavior in the plan has an associated state. The state of a behavior can be: pending, executing, succeeded or failed. A behavior is pending when it still has not started execution, and its status is set to failed or succeeded after its execution ends, depending on whether it has satisfied its goal or not.

main contributions of this framework are:
1) a case based integrated real-time execution and planning framework; 
2) the introduction of a behavior representation language that includes declarative knowledge as well as procedural knowledge to allow both reasoning and execution; 
3) the idea of automatic extraction of behaviors from expert traces as a way to automatically extract domain knowledge from an expert; 
4) the idea of heterogeneous case bases where cases that contain solutions for several different problems (characterized as goals in our framework) coexist and 
5) the introduction of delayed adaptation to deal with dynamic environments (where adaptation has to be delayed as much as possible to adapt the behaviors with the most up to date information).