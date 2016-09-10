The paper is a fairly incomprehensible but thorough coverage of the history of attention theories over the past 50 years.  The two classes of theory it discusses are Similarity Choice and Signal-Detection, which have been the two dominant theories during that time.  Hopefully this summary will be a useful reference for those of us working on the modelling aspects of the eyetracking experiments.


'''Similarity-Choice Theory - Shepard-Luce Rule and RT'''


Similarity choice theory begins with the Shepard-Luce choice rule:

<insert equation here>

This states that the probability of saying that object //x// is a member of category //i// is equal to the amount of evidence that one has for //x// being //i//, divided by the amount of evidence that one has for //x// being any category at all.


* <n> = the similarity between object //x// and a subject's representation of the response category.
* < B > = the subject's bias for choosing //i// in this situation.


The similarity is measured as follows:

<equation>

I don't understand the sensitivity parameter, and the exponential function is not specified.  The distance is measured like this:
* H = number of dimensions in multidimensional space.
* r = 1 or 2.  If it is 1, then distance is measured in city-block fashion, if it is 2, then distance is measured in Euclidean fashion.  This is important later on, as it allows the theory to distinguish between separable and integral dimensions.


To compute the reaction time necessary to make a categorization, Bundesen (1990) used 1 / the denominator of the Shepard-Luce choice rule:


<equation>


Unfortunately, this does not correctly model situations where there are conflicting answers, such as Stroop tasks.  Logan (1996) and Nosofsky and Palmeri (1997) get around this by adding a counter to each possible category, and every time a race is "won" by that category, it goes up by one.  Logan uses an absolute threshold - as soon as a counter reaches K, that categorization is selected.  Nosofsky and Palmeri use a relative threshold - the race only terminates when one counter reaches K ''more/'' than any other counter.


''' Signal-Detection Theory '''