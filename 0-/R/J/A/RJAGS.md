=rJAGS=

The purpose of this page is to help set-up R, JAGS, and rJAGS which were all brought up in the context of our Bayesian statistics reading group.

==Getting Started: Context and Considerations==

The program [http://www.r-project.org |  R] is an open source software that allows for some pretty flexible statistical analysis, and was interesting to us partially because John Kruschke talks through it in his book [http://www.indiana.edu/~kruschke/DoingBayesianDataAnalysis/ | ''Doing Bayesian Data Analysis: A Tutorial with R and BUGS].

R is a language with an integrated programming environment. One way to think of it is as a full statistical system, but the project-R team suggests that it's more effectively thought of as a place to implement statistical tests. This seems like a subtle and annoying distinction to make, but it makes some more sense when you consider how you'll set up the software on your computer in the following section.

An R wikibook is currently under construction:
http://en.wikibooks.org/wiki/R_Programming/Introduction

===Program Overviews===

As mentioned above, we'll need R, JAGS and rJAGS to get going here. There's a point that's worth making early: JAGS is what we're thinking of using as an alternative to BUGS. Why? BUGS looks, well, "buggy". For a few of us who are using Macs, it'd require the use of a Windows emulator and that's trouble from what I can tell. JAGS is a cross-platform alternative to BUGS, meaning that it'll work on both Mac and PC. The syntax for BUGS and JAGS are similar (or so I'm told) so we can still work closely with the Kruschke book, but if everyone is on the same page by using JAGS it may make things a bit nicer for troubleshooting problems as they arise.

[http://www-ice.iarc.fr/~martyn/software/jags/ |  JAGS] stands for "Just Another Gibbs Sampler". It's here where we get our Bayesian action. It allows us to analyse Markov Chain Monte Carlo models and it can define Bayesian hierarchical models. Its job is to do the work based on the information it gets from R by working within one of the Bayesian hierarchical models that we define ahead of time. Come back to reread this when you work through the example and it will all make way more sense.

==Setting up the Software==

Again, this is specifically for Mac users. I'm sure someone will tackle the PC set-up soon so we can update accordingly. Bill kindly talked me through this set-up but I probably managed to miss some steps so please update/edit as necessary.

===Before installing the analysis software===

Xcode and X11 are required to run R. They are available on the Mac OS install disk. Alternatively, Xcode 3 and X11 can be downloaded for free through the Apple website.

=== Install R===

This is pretty straightforward. Go to this site: http://cran.stat.sfu.ca/. I took the liberty to choose the SFU mirror for downloading. Choose the appropriate platform, and install R.

R-2.13.0.pkg is the one that I chose.

=== Install JAGS ===

You can get JAGS here: http://sourceforge.net/projects/mcmc-jags/files/. The file is right at the top, and called JAGSdist-2.2.0.dmg. Run the JASE 2.2.0u installer.

=== rJAGS ===

rJAGS will allow R to access JAGS and access those Bayesian models I mentioned earlier.  

Just before you go ahead and get rJAGS going, grab the coda package (Note: You can also do this from within R. If you wish to skip this step and learn how to add packages from within R, read on.) from: http://cran.r-project.org/web/packages/coda/index.html. The file called coda_0.14-4.tar.gz is the way to go. Open up that package before you continue on. 

rJAGS can be installed using R's user interface. When you open R, you'll see a "Packages & Data" header in the program toolbar. Select Package Installer from that. The window that pops up has a drop-down menu on the top left. From this menu, select CRAN binaries. (The Windows version has a slightly different interface, but it should be analogous for the most part.)

Note that if you haven't ever used this in R before, you'll need to select a mirror for grabbing packages. Click on "get list" and a box will pop up with mirror locations. Select the one most appropriate for you.

[[images/Cranmirror.png | width=300px]]

R will ask you "Do you want me to remember the mirror you selected for future sessions?" - You might as well say Yes.

After that, type rJAGS in the search bar on the top right, and click the "Get List" button. I had some luck with version 2.2.0-4. Highlight the version you want, and click the "Install Selected" button.   

[[images/Installrjags.png | width=300px]]

If everything has gone well, you'll see something kind of like this in your R Console:

 Content type 'application/x-gzip' length 328998 bytes (321 Kb)
 opened URL
 ==================================================
 downloaded 321 Kb
 
 The downloaded packages are in
 	/var/folders/WA/WAhiByrrFbGuXVxkFSVipk+++TI/-Tmp-//Rtmp4tCNNB/downloaded_packages

Back in the main R Console, type in library('rjags'). If you have coda installed, you'll see this:

'''My input''':
 > library('rjags')
'''Program output''':
 Loading required package: coda
 Loading required package: lattice
 module basemod loaded
 module bugs loaded

=== coda ===

If you don't yet have coda, you'll see something like this: 
 > library('rjags')
 Error: package 'coda' required by 'rjags' could not be found

Note that in your R-using career you may get messages like this, where some packages you have require other packages you don't have. Not a problem! Just go back to '''Packages & Data''' -> '''Package Installer''' and look for coda in the same way you searched for rjags. Search for coda, click on the coda package, and click on Install Selected. R Console will tell you something like this:

 trying URL 'http://cran.stat.sfu.ca/bin/macosx/leopard/contrib/2.13/coda_0.14-4.tgz'
 Content type 'application/x-gzip' length 199166 bytes (194 Kb)
 opened URL
 ==================================================
 downloaded 194 Kb
 
 The downloaded packages are in
 	/var/folders/WA/WAhiByrrFbGuXVxkFSVipk+++TI/-Tmp-//Rtmp4tCNNB/downloaded_packages

Now, you have coda! Run rjags again by typing library('rjags') or by pressing the up arrow key to access previous commands (like in Matlab):

 > library('rjags')
 Loading required package: coda
 Loading required package: lattice
 module basemod loaded
 module bugs loaded
 > 

You have JAGS! Way to go, you!

=== Prepare a File Editor ===

A simple program like gEdit, jEdit or even just a basic text editor are used to make the programs and the JAGS models. I've been toying around with gEdit, but I'm in no position to recommend one program over another.

This link has highlighting files for tons of editors: http://www.sciviews.org/_rgui/projects/Editors.html

== Play Around == 

While figuring this stuff out, I worked through this site: http://www.johnmyleswhite.com/notebook/2010/08/20/using-jags-in-r-with-the-rjags-package/.  I think that it's pretty helpful, and it has some simple examples to get started.


THIS IS OBVIOUSLY STILL A WORK IN PROGRESS. [[CaitlynM | CaitlynM]]

=Additional Resources=
* http://streaming.stat.iastate.edu/wiki/index.php/JAGS_Guide