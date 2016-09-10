[[RLattN Log]]

'''Reinforcement Learning'''

[http://en.wikipedia.org/wiki/Reinforcement_learning Reinforcement Learning Background]

[http://en.wikipedia.org/wiki/Temporal_difference_learning Temporal Difference Learning Background]


Dissociable Roles of Ventral and Dorsal Striatum in Instrumental Conditioning - John O'Doherty,  et al.
 
Expectancies in decision making, reinforcement learning, and ventral striatum  - Matthijs A. A. van der Meer* and A. David Redish* 

Shifting Attention Using a Temporal Difference Prediction Error and High-Dimensional Input - William H. Alexander 

Categorization and Reinforcement Learning - State Identification in Reinforcement Learning and Network Reinforcement Learning 

Genetic triple dissociation reveals multiple roles for dopamine in reinforcement learning - Michael J. Frank

Using Reinforcement Learning to Understand the Emergence of “Intelligent” Eye-Movement Behavior During Reading  - Erik D. Reichle and Patryk A. Laurent 

'''James to read:''' 

Gilzenrat MS, Nieuwenhuis S & Cohen JD (2010).  Pupil Diameter Tracks Changes in Control State  Predicted by the Adaptive Gain Theory of Locus Coeruleus Function.  Cognitive, Affective and Behavioral Neuroscience, 10(2), 252-269.

D’Ardenne K, McClure SM, Nystrom LE & Cohen JD (2008).  BOLD responses in the dopaminergic ventral tegmental area during a classical conditioning task.   Science, 319(5867), 1264-7

Wong-Lin KF, Eckhoff P, Holmes P & Cohen JD (2010). Optimal performance in a countermanding saccade task.  Brain Research, 1318, 178-187.

Lenartowicz A, Escobedo-Quiroz R & Cohen JD (2010). Updating of context in working memory:  An event related potential study.   Cognitive, Affective and Behavioral Neuroscience, 10(2), 298-315.



==Sutton & Barto's Reinforcement Learning: An Introduction==
http://webdocs.cs.ualberta.ca/~sutton/book/ebook/the-book.html


==Algorithms==

'''Q-Learning w/Sarsa''' - Windy Grid Recipe


1. Define an alpha, a step size for your action

2. Define a grid, in my case 7 x 10

3. Set a wind value for each column - in our case 10 wind values.

4. Select a start and end state.

5. Select the max number of episodes - we'll use 30

6. Define a Q-matrix with the number of states as the rows and the number  of actions as the columns. In our case 70 x 4

7. Go to your start state and choose an action based on your policy i.e. epsilon greedy. Let's say 4,1 is the start state.

8. Rather than go to that state, get blown according to the wind. Maybe you chose up and the wind blew you two to the right.

9. Collect the reward associated with that state. 

10. Run that reward with the other relevant information through your Q formula. Store that value in the row, column location associated with that state and action.

11. Check if your in your terminal state. If you are, end the episode, but keep all the reward values stored. Move on to the next episode if you have any left.


upon return...

12. iterate through Q matrix finding the highest values. Note which column they from as this will indicate the action taken at that state.