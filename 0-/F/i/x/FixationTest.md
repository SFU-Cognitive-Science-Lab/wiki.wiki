=Description=
This test aims to determine the core function of the fixation algorithm. In this dataset we are not interested in the behavior at boundaries. Several datasets should be constructed with varying numbers of gazepoints within and without the radius of fixation. Duration should also be tested in this dataset. 

=Dataset=

[[Media:FixationTest.csv|FixationTest]]

=Prediction=

1.

1000-1408 
408ms
Should be one long fixation at 500x200
2. 

1600-1912
312ms
Should stop at 1912ms because the gaze moves out of the fixation radius. if things are working properly then there will be one long fixation ending at 1912ms and that's it. 

If things aren't then we should see some additional gaze included after that. 

3. 

2200-2776
576ms
Look and see at what point one fixation cuts off and another begins. This should be broken into several fixations. Verify that this is the case and make sure that it was done in accordance with the dispersion threshold. 

4. 

3000-3108
156ms
If working properly the fixation should start at 3036ms and end at 3156 ms for a total of a 120ms fixation. If not, the fixation should begin at 3000 and be a 156 ms fixation. 

=Results=