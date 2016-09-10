* Back to [[EEGMiscPages]]

=== What do our EEG stims look like, and how do they work? ===

* Here's our black background with fixcross, named isi-background.bmp (png for wiki) - it will live in Images directory. In case anyone cares, the background is 1280x1024 and the fixcross takes up 60x60 pixels and the lines are 4px thick.

[[images/Isi-background.png]]


* Here's our stimuli background with fixcross, named stim-background.bmp, also to live in Images directory. We have to line up the stimuli on those black crosses. The green is H75 S86 B40 and the stimulus spans about 980x820 px. (In case something dire happens to me and it needs to be reproduced.)

[[images/Stim-background.png]]
* For our ease, we've named the locations on this stimuli L1 (top left), L2 (top right), L3 (bottom left), and L4 (bottom right).


* Here's our dead feature - the area with no information. It's saved as Images\D\D1.bmp. It should always be at the top - ie, L1 or L2. Whichever it gets assigned to will also be logical feature 0 (ie, task-irrelevant and to be ignored). Logical feature 1 (the dimension people should be looking at first - the one that determines category A or B) will always be diagonally from D. So if the dead feature is at L1, logical feature 0 (regardless of feature type [color/etc]) will be at L4. The other two (F2 and F3, which determine category 1 or 2) can either be ipsilateral to F1 or contralateral to F1, which will allow us to examine CatA contra & CatB ipsi as well as CatA ipsi & CatB contra.

[[images/D1.png]]


* Here are the two color features, saved under Images\C\ as C0.bmp or C1.bmp.

[[images/C0.png]][[images/C1.png]]


* Here are the two orientation features, saved under Images\R\ as R0.bmp or R1.bmp.

[[images/R0.png]][[images/R1.png]]


* Here are the two shape features, saved under Images\S\ as S0.bmp or S1.bmp.

[[images/S0.png]][[images/S1.png]]





'''Test stimuli included:'''
* Blue and purple, same saturation and brightness as background: [http://cslab.psyc.sfu.ca/wiki/index.php/Image:Example1.png][http://cslab.psyc.sfu.ca/wiki/index.php/Image:Example2.png]

* Blue and purple, S30/B30: [http://cslab.psyc.sfu.ca/wiki/index.php/Image:Example1-2.png Example1-2.png] [http://cslab.psyc.sfu.ca/wiki/index.php/Image:Example2-2.png Example2-2.png]

* Blue and purple, S60/B20: [http://cslab.psyc.sfu.ca/wiki/index.php/Image:Example1-3.png Example1-3.png] [http://cslab.psyc.sfu.ca/wiki/index.php/Image:Example2-3.png  Example2-3.png]

* Yellow brightness up: [http://cslab.psyc.sfu.ca/wiki/index.php/Image:Example1-3-yellowbrighter.png Example 1] [http://cslab.psyc.sfu.ca/wiki/index.php/Image:Example2-3-yellowbrighter.png Example 2]

* Light red: [http://cslab.psyc.sfu.ca/wiki/index.php/Image:Example1-3-lightred.png Example 1] [http://cslab.psyc.sfu.ca/wiki/index.php/Image:Example2-3-lightred.png Example 2]