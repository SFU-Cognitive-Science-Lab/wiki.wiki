Given a table of fixations and a background image, this script will plot the fixations as 'heat' over the image specified to produce, what is called in eye-tracking circles, a heatmap.

== Usage ==
 heatmap = HeatMap(fixationTable, image, fixationRadius)
* fixationTable: an n x 3 table of fixations. The first column contains X co-ordinates, the second column contains Y co-ordinates, and the third column contains fixation durations.
* image: a string containing the name of the image to plot the heatmap over, which must in the same working directory as the script.
* fixationRadius: value in pixels that specifies the radius of a fixation. This is usually experiment-specific and defines the radius of the visual acuity area of a human. Depends on the distance human is from the computer screen when running through the experiment, the visual acuity angle and the experiment resolution. With 'normal' values of an 800x600 experiment resolution, a 2 degree visual acuity angle and a distance of 24 inches from the screen this should be '''28'''.

== Algorithm ==
Each fixation is added to a 'map' as a Gaussian bell matrix, whose size is determined by the fixationRadius argument. There are a few checks to make sure that fixations that are close to the image boundaries don't try to add gaze values to indices outside the heatmap. The heatmap is then convoluted with an alpha map, which controls the transparency of the heat map that we will essentially be 'layering' over the image. Finally, the image and then the heatmap is plotted.

== Results ==
Soon, Marcus can you upload some here? Thanks.

== Future Improvements ==
No ideas yet.