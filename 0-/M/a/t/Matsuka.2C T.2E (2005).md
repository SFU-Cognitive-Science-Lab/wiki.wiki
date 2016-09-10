===Background:===

Most models of category learning are driven by minimizing error and don’t take into account contextual factors.  Humans on the other hand are adaptive thinkers that are influenced by intra-, inter- and/or extra-personal contextual factors.

During learning, people try to optimize utility of knowledge instead of trying to just minimize classification error.  For example, depending on the context, people may just want to have simple, accurate enough category concepts because its not worth the effort and mental resources to learn everything about the category so they can always categorize completely correctly.  In other cases, though, they may want to put in the effort of being able to always distinguish the exemplars completely and thus categorize perfectly.

===The Model:===

The new model is embedded on the architecture of ALCOVE.  ALCOVE is based on the exemplar theory and scales each dimension independently (interpreted as selective attention).  ALCOVE, however, is also driven by an error-minimizing algorithm.

“The present model tries to optimize context dependent category knowledge utility” so the learning trajectories are defined by contextual factors at a given moment and not by error-minimization.

===The Math:===
-has a weighted sum of classification error and contextual factors (the contextual factor functions are added to the ALCOVE framework). - different contextual factors could include motivation, concept abstraction, domain expertise, conservation, and knowledge commonality
2 different learning algorithms:
1) Gradient descent optimization method with noise perturbations:
-they added random noise in coefficient updates because when people learn, people don’t update category concepts in the correct direction every time they update – there is updating in the improper direction, especially in the early stages of learning
2) Stochastic optimization methods:

ASK FIL

Link: http://www.springerlink.com/content/dbv6tje7rnb9mpu6/