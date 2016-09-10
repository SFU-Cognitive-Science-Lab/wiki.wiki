==Introduction==

'''Sliding window analysis''' is a method for analyzing large sequences of data, while filtering out random noise, to get a broader view of the general trends in the data and to determine which sections deviate significantly from the grand mean. It involves calculating a series of means, using a "sliding window" to move through the data. It’s most commonly used in gene sequencing, but has also found its way into ERP research. 

==Explanation / Example==

Data Set Before Window Analysis 
[[images/Chart1.jpg]]

Essentially, for sliding window analysis, you need a series of numbers of some kind – in our case, you could take a participant from Eyetrack or Hover and look at the percentage of time on each trial spent looking at irrelevant features. So, you might have a sequence of N = 12 numbers like this:

60	80	60	75	55	60	10	60	65	40	50	35

Now if you plot this as a line graph the line is going to be all over the place, and it will be hard to tell what the general trend is. If you want to filter out some of the random noise and look for deviations (say, an evoked potential if this were EEG data) or some trend that you’ve at least roughly specified a priori, sliding window analysis might just be the way to go.

Data Set After Sliding Window Analysis
[[images/Chart2.jpg]]

Sliding window analysis is essentially a calculation of a running mean. First, you choose a window size, L. For our example here let’s set L to 4. That means you’ll calculate a mean for each set of 4 consecutive numbers in the data. For instance, (60+80+60+75)/4 =  68.75. Then you shift the window one number to the right, so the next average is (80+60+75+55)/4 = 67.5. And so on. This gives us:

68.75	67.5	62.5	50	46.25	48.75	43.75	53.75	47.5

This new data set is N-L+1 = 9 numbers long. This makes a plot of the results much less jagged, and more intuitively shows the general trends in the data. However, there are obvious caveats – having too large a value for L is likely to result in Type II errors (missing a significant trend or deviation), as including too many numbers in a running mean may obscure important short-term trends in the data. On the flip side, a small window size is more likely to be influenced by outliers, potentially leading to Type I errors (detecting a significant trend or deviation that does not exist).

==Determining window size==

So what value of L do we use? Much of the time the choice of L is fairly arbitrary, or is based on previous research in the field. In the absence of some theory-based value for L, the psychology literature is pretty sparse on what exactly to do, but we may be able to adapt an approach that seems popular in gene sequencing and molecular biology. Tajima (1991) suggests budgeting for family-wise Type I error (that is, constraining the probability of a Type I error occurring in a set of comparisons to a set value, at the cost of decreased statistical power for each individual test), running a sliding window analysis with every possible value for L, and going with the value of L that produces the largest number of significant deviations from the grand mean.

That’s a bit of a mouthful, so here it is in more plain terms. Generally, statistical significance tests in psychology are done at the .05 level; that is, on any given test, there is at most a 5% chance that, given that there is no actual effect in the population, the test will produce a false positive result (e.g. random assignment didn’t go very well, and by pure chance the people in one group were different from the people in another). However, if we do a lot of tests at the .05 level – say, 20 – then the probability of making a Type I error skyrockets. Budgeting for family-wise error reduces the significance level for each test, making it harder to detect weaker effects (especially when sample sizes are small), but keeping the probability of a Type I error within acceptable limits.

As the size of L increases, there will be less data points, which means less comparisons. So the significance level for each individual test goes up, which means that, all other things being equal, we’re more likely to be able to detect if a given point deviates from the mean. However, as noted before, all other things are not equal – a large L means that significant deviations might be “smoothed over,” which leads to Type II errors of its own. It’s a tradeoff, and Tajima’s method attempts to find a happy medium – the size of L that produces the greatest number of significant deviations from the mean.

This method sheds some light on possible approaches to determining an ideal size for L, though it may not be directly suited to our purposes. Tajima was interested in looking at individual deviations in the data – points that don’t fit. If, as the reviewer suggested, we’re going to be using sliding window analysis on fixations to the stimulus on correct trials to get a picture of the overall progress of learning (i.e. people should spend less time looking at the stimulus on correct trials as time goes by), we’ll be more interested in whether there’s a general downward slope in the data than whether there are any points that deviate from the grand mean. In that case, we might be able to use a different method – instead of choosing the size of L that results in the greatest number of significant deviations from the mean, we could choose the size of L that results in the best fit of an ordinary least-squares regression line to the data.

Hypothetically, essentially the same tradeoffs seem to be in play; if L is too large, there will be basically no slope to the data. If L is too small, the data will look more like a heart monitor than a straight line and the model will fit very poorly. Coding up a program to do this would probably take quite a while to write and test. However, this does not seem to be an approach that has been used previously as far as I can tell, and there may be some unforeseen statistical problems with it that have prevented others from using it. Also, we would have to specify what the relationship between the trial someone's on and whatever the variable we're measuring is – should it be linear? Quadratic? Logistic?

We might be able to dodge that whole bullet by just playing around with a sliding window analysis program and semi-arbitrarily picking a value for L. Writing a simple sliding window analysis program would be almost trivial; coding would only be difficult if we were to adapt Tajima's method for regression. It all depends on how rigorous we want to be in our analysis, and what benefits we’ll reap from using sliding window analysis now and in the future.

==Conclusion==

As suggested by the review of the Feedback paper, sliding window analysis may be a valuable tool for analyzing fixation data. A simple sliding window analysis program would be very simple to implement, but the issue of choosing a value for the window size parameter may present some challenges.

==References==

Berényia, A., Benedeka, G., & Nagy, A. (2007). Double sliding-window technique: A new method to calculate the neuronal response onset latency. ''Brain Research, 1178,'' 141-148.

Schulz, D. & Huston, P. (2002). The sliding window correlation procedure for detecting hidden correlations: existence of behavioral subgroups illustrated with aged rats. ''Journal of Neuroscience Methods, 121''(2), 129-137.

Tajima, F. (1991). Determination of Window Size for Analyzing DNA Sequences. ''Journal of Molecular Evolution, 33,'' 470-473.