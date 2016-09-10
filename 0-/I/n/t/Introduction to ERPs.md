* Back to [[EEGMiscPages]]

Notes from the textbook

== Statistical Analyses ==
* Once you have all your amplitude and latency measures, etc. you're ready for statistical analysis!
* The '''majority of ERP experiments''' are looking for a main effect or interaction in a crossed factorial design, and so '''use  ANOVA''', which is the only method he describes in the text.
* Suggestions for improving statistical power: make sure we have enough subjects doing control/baseline/experimental effect so that we have stong signal, low noise (there's a reccommendation somewhere else in the text for how many trials/subjects/etc is best for the best signal to noise ratio - I'll look that up after this and add it); make sure you can replicate your results.

=== Using ANOVA in ERPs ===
* Run an '''ANOVA for each component''' you want to look at.
* '''Only analyze sites where the component is present'''. No point in analyzing across the whole scalp, that can add noise.
* '''Don't use a normalization procedure'''. "It just cannot be done."
* Remember that in addition to noting the ANOVA results, it's really important to describe the waveforms in your  results sections (usually before noting the statistics). ie, negative/positive deflection at X ms with a latency of etc etc..

==== An example ====
* Take a component that you want to analyze. For his example in the text, he's chosen P3. (This would be a positive  deflection at around 300 ms.) For his ANOVA, he has defined P3 amplitude as the mean amplitude between 300 and  800 ms at each of nine electrode sites. His four factors are probability (frequent/rare), brightness (bright/dim),  anterior-posterior electrode position (frontal/central/parietal), and left-right position (left/midline/right hemisphere).  He '''advises against using electrode as one factor with nine levels''' - that can be less informative, and opens up more chances of type I & II errors. Better to devide electrodes into separate factors that represent different spatial dimensions.
** In his analysis of the P3 example, he found a main effect of stimulus probability, F(1,9) = 98.48, p <.001, and a  significant interaction between probability and brightness, F(1,9) = 11.66, p < .01.

=== Violation of ANOVA assumptions and how to deal with them ===
* ANOVAs assume data's normally distributed and variances of different conditions are the same. Violations only become a real problem when they are extreme (greater than a factor of 2).
* Third assumption, when there are at least three levels of a factor: '''homogeneity of covariance'''. (Basically what this means is that if a subject has high values in one condition, he'll have high values in another condition of the same experiment.)
* ERP experiments '''violate this assumption more often''' than other types of experiments because when you're looking at any one electrode site, data from nearby sites tend to be more correlated than data at distant sites. Think about it and it makes sense: if there's noise at one particular electrode, it will affect it's neighbors the most, and the farthest-away electrodes the least.
* To address this problem, Luck suggests using the '''Greenhouse-Geisser epsilon adjustment'''. Counteracts inflation of type I errors. "For each F-value in an ANOVA that has more than 1 degree of freedom in the numerator, this procedure adjusts the degrees of freedom downward -- and hence the p-value upward -- in a manner than reflects the degree of nonsphericity for each F-value."
* Note that sometimes using the Greenhouse-Geisser epsilon adjustment will make something that used to have a significant p-value now not significant.
* '''Most savvy journals will require you to show that you have used an adjustment like the Greenhouse-Geisser, or justify that you don't need to.''' Do it, because otherwise your p-values are distorted. BAD science!

=== Additional analysis ===
* More analysis after ANOVAs should be done once you've identified a significant effect. (ie, if you have three conditions, and there's a significant difference among them, you have to figure out which one has the significant difference, or if you have a significant interaction, you might need to do more analysis to figure out the nature of it. stuff like that.)
* Luck recommends running '''ANOVAs on subsets of data''' to figure things out further.
** To continue his example of the P3 from above: there was an interaction between stimulus probability and brightness, with a larger effect of probability for bright stims than for dim stims. ANOVA for the bright stims found a main effect of probability, and ANOVA for the dim stims found a main effect of probability. Now can you conclude that probability had a significant effect on both bright and dim stims, though the original ANOVA suggested more of an effect on bright stims.
* '''Don't use the pooled error term for analyzing subsets''', because ERP experiments violate ANOVA assumptions, so it isn't safe.