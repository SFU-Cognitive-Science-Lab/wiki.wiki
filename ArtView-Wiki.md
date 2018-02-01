## **Specifications**

* Sitting Distance: 60cm eye-to-screen
* Screen Resolution: 1650x1050px (Width by Height)
* Image Dimensions: Various; never stretched, presented on pure black background at actual size.
* Conditions/Randomization: Only one condition containing all images; RandPerm not a true randomizer (see 'Concerns').
* Response Device: Logitech Dual Action G-UF13a gamepad
* Eyetracker Model: Tobii X120

## **Running History**
Fall 2016 (ArtViewPilot)
* ~45 participants
* Session takes ~45min
* Note: duplicate subject names; subj22 was input as '821' during the run - gazedata and other file contents edited to be '822'.

Fall 2017 (ArtView)
* ~30 participants
* Session takes ~40min

***
## **Programs**

ArtViewPilot.m - Main experiment file, used when participants ran the experiment.

ArtViewHeatMap.m - A modified CSLabHeatMap.m, with new provisions to detect and adjust fixations that run over the side of the defined heatmap/screen dimensions (prevents errors; see 'truncate' in the script).  Uses 'gbell' to produce a radius of heat around each fixation, resulting in a bell-curve gradient.  Each fixation is scaled (see 'transform') according to its fixation duration.  See 'alphamap' (e.g. 'alph') in the script to see the definition of transparency.

salienceVsObserved, saliencyMapByImage, heatMapByImage - As the titles imply, the latter two scripts create either heat (using fixations) or salience maps for a given image in ArtView.  salienceVsObserved performs a subtraction of salience from the fixation map, allowing us to see the fixation areas of interest independent of salience.

Notes for salienceVsObserved, now modded to use first X fixations: "This is working on the powerhouse now. For reference: I had to install the gbvs in MATLAB on the machine. Now it's totally fine. We can run salienceVsObserved(imgNum, fixRange) on the Powerhouse machine where imgNum is the integer of what we want to graph and fixRange is the fixations we want to look at. Note that you need to be in the Artview directory. "

heatMapWrapper - calls salienceVSObserved and its sub-parts to draw the first or last 50 fixations.

fixLvlToTrialLvl (WIP) - Being developed so the image a participant was viewing can be known at any point.

ArtViewScreenshotter - A reduced version of ArtView (previously of ArtViewPilot) that skips calibration and the fixation cross phase: on record because it was used to produce the 1680 x 1050 images to feed into salienceVSObserved (so mapped images match what participants saw).

## **Poster References (Links):**
**Round 1:**
Feb 2017:
1. http://www.sciencedirect.com/science/article/pii/S0042698999001637
2. http://journals.plos.org/plosone/article?id=10.1371/journal.pone.0172132
3. http://journal.frontiersin.org/article/10.3389/fpsyg.2017.00418/full?utm_source=S-TWT&utm_medium=SNETutm_campaign=ECO_FPSYG_XXXXXXXX_auto-dlvrit
4. http://jov.arvojournals.org/article.aspx?articleid=2276780
5. http://journals.plos.org/plosone/article?id=10.1371/journal.pone.0023552
6. https://link.springer.com/article/10.3758%2Fs13414-014-0688-1
7. https://bop.unibe.ch/index.php/JEMR/article/view/2260
8. http://journals.plos.org/plosone/article?id=10.1371/journal.pone.0041792
9. http://psycnet.apa.org/?&fa=main.doiLanding&doi=10.1037/0033-295X.113.4.766

**Round 2:**
June 2017 (Object-based center bias, early-late differences, salience models and judgements)

10. https://arxiv.org/pdf/1503.08853.pdf
11. http://jov.arvojournals.org/article.aspx?articleid=2193975
12. http://jov.arvojournals.org/article.aspx?articleid=2276780
13. http://ieeexplore.ieee.org/abstract/document/7293685/?reload=true
14. http://www.sciencedirect.com/science/article/pii/S0010027711002150
15. http://jov.arvojournals.org/article.aspx?articleid=2191656
16. http://jov.arvojournals.org/article.aspx?articleid=2191873
17. http://www.sciencedirect.com/science/article/pii/S0042698913001910
18. http://jov.arvojournals.org/article.aspx?articleid=2121306
19. http://jov.arvojournals.org/article.aspx?articleid=2121275
(Most screen-based center bias and some social features refs still just bookmarked).

### **Changes**

*Since Running*

* In the Sequel Pro 'experiments' database, the TrialNumber column of TrialLvl was changed to 'TrialID' for compatibility with other scripts.  This is why the output instructions in ArtViewPilot.m don't match the uploaded tables.

**Concerns**

* All files from the Fall 2016 participants have the same presentation order except (714, 717, 725; Comp 7), (716; Comp 3), (729; Comp 9 - sign up sheet is incorrect, and the file is a 'complete' size too).  Remember to mention that ordering is a limitation and PLEASE solve before running a manipulation follow-up.

SOLUTION TO ABOVE: Randperm needs a seed to give a different output for 'Randperm(27)'; every time matlab starts it begins with the same defaults, perhaps takes its own settings as input.  The five different sequences were caused by Randperm(27) being run twice without matlab shutting off - i.e. two experiments in a day on the same comp, no matlab reset.  Get it to use a seed like a new rng value every time, or the system time:
http://www.mathworks.com/help/matlab/examples/controlling-random-number-generation.html?requestedDomain=au.mathworks.com

* When 'flagbadgazetrials' was run (input; experimentname, trialphase, tolerable bad%; 'artview', 2, .25) all output values were zero ("kept").  It seems unlikely that no participants got above 25% bad gaze, especially given the inspected appearance of the GazeLvl tables.  Robin and Caitlyn ran about 75-80% good gaze back in the testing phase, and only Robin did the full hour.

## **Future Experiment Ideas**

_Scott's Lit Review_

> Hey, here are some great articles for developing a theoretical framework to put the data (and future research in). David, the handbook of hallucinations has an article on top down and bottom up involvement during hallucination which I believe discusses the model I was mentioning. Since we should have pupil size data from the eyetrackers this study could be highly relevant going forward:

https://www.researchgate.net/publication/46295359_Pupillary_Responses_in_Art_Appreciation_Effects_of_Aesthetic_Emotions

> Highly relevant within context of the relationship of hallucination/brain injury/mental illness to art abstraction, as well as including models of cognitive art perception and creation:

* https://www.researchgate.net/profile/Roumen_Kirov/publication/231894077_Monoamines_in_RCVH_Implications_from_sleep_neurophysiologic_and_clinical_research/links/556575f408ae06101abe072b.pdf
* https://pdfs.semanticscholar.org/42c1/ffdd301f39684450f78e2d77a57437fc6e80.pdf
* https://pdfs.semanticscholar.org/4e41/ec8878d958feaea50724ca7b03391b4a6f6a.pdf
* http://www.economics.rpi.edu/public_html/ruiz/AdvancedDigitalImaging/ReadingsADI/Solso%20Visual%20Perspective.pdf
* https://www.researchgate.net/profile/Matthew_Pelowski/publication/247091159_A_model_of_art_perception_evaluation_and_emotion_in_transformative_aesthetic_experience/links/552e71ad0cf2acd38cb98c31.pdf
* http://maineartsassessment.pbworks.com/w/file/fetch/57940369/Cognition%20and%20emotions%20in%20the%20Creative%20Process.pdf
* https://www.researchgate.net/profile/Joshua_Mell/publication/10739736_Art_and_the_brain_The_influence_of_frontotemporal_dementia_on_an_accomplished_artist/links/0deec5351464c14990000000.pdf
* http://ppcms.univie.ac.at/fileadmin/usermounts/lederh7/2014/HL___NAD_bjop12084.pdf
* https://www.researchgate.net/profile/Helmut_Leder/publication/26514488_Mastering_style_-_Effects_of_explicit_style-related_information_art_knowledge_and_affective_state_on_appreciation_of_abstract_paintings/links/0fcfd50b8a1463ea7a000000.pdf
* https://www.researchgate.net/profile/Nicholas_Davis7/publication/221629406_Computing_harmony_with_PerLogicArt_perceptual_logic_inspired_collaborative_art/links/54a588360cf257a63608d375.pdf

> Whole books which contain many articles, some relevant, some less so:

http://dl.umsu.ac.ir/bitstream/Hannan/7216/1/9781461441205.pdf#page=125  (models of hallucination)
http://www.allcreativeliving.com/wp-content/uploads/2016/02/Handbook-of-Art-Therapy.pdf#page=428  (on Art therapy but contains relevant info on cognition and emotion)

_Art and Brain Disorder_
http://www.radiolab.org/story/unraveling-bolero_podmash/

## **Old Notes**:
*Determine appropriate radius-based measure to check for center bias to each image.

*Upload Running Form images from comp + display on this page (http://mikehadlow.blogspot.ca/2014/03/how-to-add-images-to-github-wiki.html; impossible without uploading to the 'whole git' =()

*Use 'by participant' mod to salienceVsObserved.  Use fixLvlToTrialLvl for more in-depth, image-by-image analyses(?).

*According to Screendim (Psychophysics toolbox), [0,0] is the top-left of the screen; screenDim(1,1,1680,1050).  Tobii manual also suggests 0,0 is top left.