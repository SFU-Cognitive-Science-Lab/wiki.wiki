* Back to [[RB-vs-II-MiscPages]]

--[[User:KimMeier|KimMeier]] 08:15, 22 January 2010 (PST)
* Small update to below. I couldn't believe that features were 5 cm -- they are actually 3.5cm (both ORIS2 and ORIS3). Organelle diameter is 24.5cm. features are 13cm apart from centres, 10 cm edge to edge. Use these numbers for ORIS paper.
* At a viewing distance of 70cm:
* Features are 2.864192º of VA (3.5 cm)
* Features are 10.6102192º of VA apart centre-to-centre (13cm); 8.1712336º apart edge-to-edge (10cm)
* Micro-organism is 19.8524910º of VA (24.5cm)
* A fovea of 1.7º takes up 2.072 cm
* 100px on the screen = 1.9096825º of VA

--[[User:KimMeier|KimMeier]] 13:13, 6 December 2009 (PST)

* 60 cm:
* Micro-organism stim: 23.5 degrees of VA, computer screen: 39.85 degrees of VA
* Organelle diameter is approx 4.8 degrees of VA
* Organelle centres are 12.7 degrees apart; 10 degrees edge-to-edge
* Given fovea size of 1.7 degrees of VA, this area is 1.776 cm on a computer screen at 60cm viewing distance

* 70 cm: 
* Micro-organism stim: 20.2 degrees of VA, computer screen: 34.5 degrees of VA
* Organelle diameter is approx 4.1 degrees of VA
* Organelle centres are 10.6 degrees apart; 8.6 degrees edge-to-edge
* Given fovea size of 1.7 degrees of VA, this area is 2.072 cm on a computer screen at 70cm viewing distance
 

--[[User:Jordanb|Jordanb]] 10:44, 23 January 2009 (PST)
* Information about our displayed stimuli with new ET machines:
** Stimulus is still 25cm in diameter, displayed on a 43.5x27cm screen
** Organelles are 5cm in diameter, and 13cm apart, centre-to-centre; 10.5cm apart, edge-to-edge
** Approximate distance of eyes to screen 73cm, eyes to ET 62cm
** Subtend angle formula = 2arctan(H/2D) [http://www.igs.net/~bgbauer/trentweb/366W04/images/visualangle.html]
** Theta = 2arctan(13/2*73) = 10.18 degrees

----
--[[User:KimMeier|KimMeier]] 10:40, 23 January 2009 (PST)
* Just an update: ORIS2.01 uses rotation stims that are 1.5 deg different (used to be 1). Also, I think the parameters have changed from below. Courtesy of Bill:
* For II tasks
* A: mu1 = 36, mu2 = 54, sigsq1 = 140, sigsq2 = 140, cov = 22.954
* B: mu1 = 54, mu2 = 36, sigsq1 = 140, sigsq2 = 140, cov = 22.954
* Irrelevant: mu = 45, sigsq = 121

* For RB tasks
* A: mu1 = 35, mu2 = 45, sigsq1 = 12, sigsq2, = 120, cov = 0
* B: mu1 = 60, mu2 = 45, sigsq1 = 120, sigsq2 = 12, cov = 0
* irrelevant: mu = 45, sigsq = 121
----
--[[User:BillChen|Bill]] 21:56, 4 September 2008 (PDT)

'''Exemplar generation'''

Similar to Ashby, Maddox, and Bohil (2002) pp. 669 (will be uploaded shortly). Bivariate normal distribution was used to randomly generate stimuli(with Matlab mvnrnd function). Script has been uploaded to SVN.

function [samples1 samples2] = RBCat(mu1, mu2, mu3, mu4, sig1sq, sig2sq)
% mu1 mu2 are the x, y averages of category A
% mu3 mu4 are the x, y averages of category B
% sig1sq is the x spread - use 20 or below to minimize overlap
% sig2sq is the y spread

* RBCat(35, 45, 60, 45, 17, 70) was used to generate 4 sets of 100 samples. Named rb-1.xls to rb-4.xls. On my laptop, the eyetracker computer, and Kingston.

function [samples1 samples2] = IICat(mu1, mu2, mu3, mu4, sig1sq, sig2sq, ro)
% mu1 mu2 are the x, y averages of category A
% mu3 mu4 are the x, y averages of category B
% sigsq determine the diagnal stretch of the category
% cov determines the narrowness, 1 being very narrow, 0.5 being very wide

* IICat(35, 60, 60, 35, 60, 60, 0.625) was used to generate 4 sets of 100 samples. Named ii-1.xls to ii-4.xls. On my laptop, the eyetracker computer, and Kingston.

* As to date, rotation feature file is 150x150, slightly larger than the other two (130x130) to allow rotation. Background is 1000x1000.
Dimension centers2:
Dim1 = 200, 375
Dim2 = 700, 250
Dim3 = 558, 745

--------------------

Undated - Bill

'''Feature generation'''

Features from RB vs II are adopted from Eyetrack II/III stimulus and modified.

Photoshop with Extendscript(Javascript) has been used to generate 90 exemplars of each dimension.

The three features, as up to date, are:
* Orientation of a cell
* Size of a disk, which is inside another disk of constant size
* Arc aptitude of "hotdog"

Rejected ideas:
* Brightness manipulation - luminance change is easily detectable using covert attention (luminance change detection has been shown to be ''more efficient'' when the stimulus is outside of visual focus)
* Length manipulation - too comparable with size manipulation, which already exists - bias towards rule-generation

Files are in the filespace

/BlairLab/StimulusCreation/continuousfeatureV1/ ''This version is now obsolete - Sept 4., 2008''