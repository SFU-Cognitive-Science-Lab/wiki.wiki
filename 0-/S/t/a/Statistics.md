==R-Template to produce a power profile==
<pre>
# Instruction:
# Run this before you run any test, if possible.
# If the power profile is too crappy, i.e. the
# probability to detect the difference in the true
# mean is too low, consider alternative analyses
# or continue to collect more data.
#
# The template produces a profile for t-tests, change
# the power calculation function as needed.

# alpha value
alpha<-.05

# sample size
n<-c(5,10,20,30,50,80)

# mean_diff/sd (loosely, "effect size")
d<-c(.1, .3, .5, .7, 1)

profile<-matrix(rep(NA, length(n)*length(d)),length(n),length(d))

for (i in 1:length(n)){
	for (k in 1:length(d))
		
		# power calculation of the test you want to do
		{profile[i,k]<-power.t.test(n[i], d[k], 1, alpha)$power}
}

dim(profile)<-c(length(n), length(d))

rownames(profile)<-n
colnames(profile)<-d

</pre>