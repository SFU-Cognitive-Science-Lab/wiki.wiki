=Description=
This test involves verifying that the fixation algorithm perfectly determines when fixations should be separated based on changes in trial, phase or any other change that creates a break in the continuity of a fixation. 

=Dataset=
[[Media:FixationBoundaryTest1.csv|BoundaryTest1]]
[[Media:FixationBoundaryTest2.csv|BoundaryTest2]]
[[Media:FixationBoundaryTest3.csv|BoundaryTest3]]

=Prediction=
BoundaryTest1

There should not be any fixations at all. There is only one gaze point per phase/trial

BounadryTest2

There should be a gaze point on each phase and trial. This test is meant to see if the fixation script can distinguish gazes tell between phases.

BoundaryTest3

There should be a gaze point on each phase and trial. This test is meant to see if the fixation script can distinguish gazes tell between trials.


=Results=