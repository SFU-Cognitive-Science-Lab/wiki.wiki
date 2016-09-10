HoverFixLvl and HoverTrialLvl are uploaded with scripts in Michael Fry's individual folder on SVN. Neither were reviewed or verified. The review is done now and I'm modifying it for re-upload.
--[[BillChen | Bill]] 16:51, 11 January 2012 (PST)

Same analysis for ORIS is done for ASSET. I'll try to reupload/modify some Hover tables because fixation start times and reaction times are missing.

- Possibly due to the high accuracy on ASSET and Hover, the residuals for accuracy models are not normal.

- Subject 1278 has high leverage on accuracy and is excluded from the analysis.
- Also 1019 is removed because he's just taking the piss (very little fixations).

--[[BillChen | Bill]] 16:27, 10 January 2012 (PST)


Select binning of the data:

For ASSET and Hover, CP/Max(TrialID) distributes more or less normally around the mean of .44 and .37 respectively.

Bin 1 is all the preCP trials and Bin 2 and 3 are the first half and second half of postCP trials.

We bin ORIS by three bins so that it's comparable.

----


*ASSET

 $ANOVA
      Effect DFn DFd        F            p p<.05        ges
 2     stage   2 310 66.75600 7.775499e-25     * 0.05140560
 3       rel   1 155 90.40174 3.576784e-17     * 0.05200331
 4 stage:rel   2 310 43.97021 1.546193e-17     * 0.02653982
 
 $`Mauchly's Test for Sphericity`
      Effect         W            p p<.05
 2     stage 0.8834207 7.159862e-05     *
 4 stage:rel 0.9714256 1.072838e-01      
 
 $`Sphericity Corrections`
      Effect       GGe        p[GG] p[GG]<.05       HFe        p[HF] p[HF]<.05
 2     stage 0.8955925 1.612502e-22         * 0.9053815 9.777133e-23         *
 4 stage:rel 0.9722194 4.040402e-17         * 0.9843891 2.652577e-17         *
 
*ORIS (8 subjects removed due to NaNs)

 $ANOVA
      Effect DFn DFd         F            p p<.05        ges
 2     stage   2  88 30.916219 6.769870e-11     * 0.10038673
 3       rel   1  44 14.941826 3.613570e-04     * 0.06277019
 4 stage:rel   2  88  6.700947 1.955287e-03     * 0.01893955
 
 $`Mauchly's Test for Sphericity`
      Effect         W         p p<.05
 2     stage 0.9477990 0.3157908      
 4 stage:rel 0.9956534 0.9105971      
 
 $`Sphericity Corrections`
      Effect       GGe        p[GG] p[GG]<.05       HFe        p[HF] p[HF]<.05
 2     stage 0.9503888 1.817418e-10         * 0.9921203 7.919100e-11         *
 4 stage:rel 0.9956723 1.987358e-03         * 1.0427673 1.955287e-03         *
 
*Hover No Delay (1 subject removed due to NaNs)

 $ANOVA
      Effect DFn DFd        F            p p<.05        ges
 2     stage   2  86 15.20896 2.210960e-06     * 0.05583255
 3       rel   1  43 31.85420 1.202054e-06     * 0.11181734
 4 stage:rel   2  86 48.33353 8.551507e-15     * 0.06613140
 
 $`Mauchly's Test for Sphericity`
      Effect         W            p p<.05
 2     stage 0.4264369 1.686363e-08     *
 4 stage:rel 0.9825019 6.902427e-01      
 
 $`Sphericity Corrections`
      Effect       GGe        p[GG] p[GG]<.05       HFe        p[HF] p[HF]<.05
 2     stage 0.6355004 8.481977e-05         * 0.6461219 7.622093e-05         *
 4 stage:rel 0.9828029 1.399936e-14         * 1.0294614 8.551507e-15         *
 


[[images/ASSETFixDurs.png]]

[[images/ORIS3FixDurs.png]]

[[images/HOVERFixDursNoDelay.png]]

[[images/HOVERFixDursDelay.png]]


On hold until Thursday due to impending doooooom.
--[[BillChen | Bill]] 13:02, 17 October 2011 (PDT)