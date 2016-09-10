* Back to [[CategorizationEEG]]

===Log manager: Kim===

[[Marcus | Marcus]] 11:40, 22 October 2009 (PDT)

So we have decided that EEGLab on our PC/linux box is teh suxxor, and have decided to go back to NetStation in Yue's lab to try some analysis there.

Just to remind ourselves:
We have an experiment with 1 subject's data which consisted of a left/right task followed by a colour/shape/motion task.
The left/right is meant as a baseline to subtract from the colour/shape/motion.  
The idea is to see if we can meaningfully identify what people are attending to at any given time.
Woohoo..
One possibility is looking at, e.g., C - (M+S)/2, or M-(C+S)/2
We will see...




[[Marcus | Marcus]] 13:41, 19 August 2009 (PDT)

Just looked at the binicad data from the 1-80 filter that Kim did.  It's also crap.  Saved as "Grant No 54 1-80 Filtered Binicad".  Not going to bother uploading the pix.
I think this means we decide not to use EEGLAB.  I think I should go ask John if we can have whatever it is that he uses, see if it works, see if we can get proper filtering & ICA done with it.


[[KimMeier | KimMeier]] 12:44, 13 August 2009 (PDT) There was a filter error when I did the 80 hz so marcus might be right about filtering in the proper order? Very strange. Anyhow, next going to do a BINICA on the .1 hz - 80 hz filtered BEFORE notch was applied.

 Pop_eegfilt:finding continuous data boundaries
 Processing continuous data (0:5189)
 eegfilt() - performing 15-point lowpass filtering.
 eegfilt() - lowpass transition band width is 1e+01 Hz.
 ...................20...................40...................60...................80...................100...................120........
 Processing continuous data (5189:740498)
 eegfilt() - performing 15-point lowpass filtering.
 eegfilt() - lowpass transition band width is 1e+01 Hz.
 
 Filter error: continuous data portion too narrow (DC removed if highpass only)
 Saving dataset...
 Creating a new ALLEEG dataset 2
 Done.

[[KimMeier | KimMeier]] 10:38, 11 August 2009 (PDT) The binica shows garbled again. I think it's because the .1 Hz filter is too low. I am going to do an 80Hz low pass filter to begin with because currently all our 80 Hz filters are on top of hi-pass filters. Then I'll talk to Marcus and find out if we should just go with 1 Hz, if we should try .5 Hz, etc and so forth..

[[images/Point1_to_80_and_notched.jpg]]

[[KimMeier | KimMeier]] 09:11, 11 August 2009 (PDT) Update. We have filtered at .1 hz (the beginning small block of data didn't work but the main large block did), at 80 hz, notch from 57-63 hz, and did a binica. It's all done and I'll put up pictures soon.

Here is what it said for the notch filter:

 WARNING: BANDPASS FILTERS SOMETIMES DO NOT WORK (MATLAB BUG)
 WARNING: PLOT SPECTRUM AFTER FILTERING TO ASSESS FILTER EFFICIENCY
 WARNING: IF FILTER FAILS, LOWPASS DATA THEN HIGHPASS DATA
 Pop_eegfilt:finding continuous data boundaries
 Processing continuous data (0:5189)
 eegfilt() - performing 15-point notch filtering.
             If a message, 'Matrix is close to singular or badly scaled,' appears,
             then Matlab has failed to design a good filter. As a workaround, 
             for band-pass filtering, first highpass the data, then lowpass it.
 eegfilt() - low transition band width is 2e+01 Hz; high trans. band width, 9 Hz.
 Warning: Odd order symmetric FIR filters must have a gain of zero
 at the Nyquist frequency. The order is being increased by one. 
 
 Alternatively, you can pass a trailing 'h' argument,
 as in firls(N,F,A,W,'h'), to design a type 4 linear phase filter. 
 > In firls at 108
   In eegfilt at 220
   In pop_eegfilt at 273
 ...................20...................40...................60...................80...................100...................120........
 Processing continuous data (5189:740498)
 eegfilt() - performing 15-point notch filtering.
             If a message, 'Matrix is close to singular or badly scaled,' appears,
             then Matlab has failed to design a good filter. As a workaround, 
             for band-pass filtering, first highpass the data, then lowpass it.
 eegfilt() - low transition band width is 2e+01 Hz; high trans. band width, 9 Hz.
 Warning: Odd order symmetric FIR filters must have a gain of zero
 at the Nyquist frequency. The order is being increased by one.
 
 Alternatively, you can pass a trailing 'h' argument,
 as in firls(N,F,A,W,'h'), to design a type 4 linear phase filter. 
 > In firls at 108
   In eegfilt at 220
   In pop_eegfilt at 273
 ...................20...................40...................60...................80...................100...................120........
 Saving dataset...
 Done.

I believe the warning at the top is something that pops up whenever you type in two numbers (because that's how you do a band pass) but because I click "notch filter instead of band pass the data" I think it's not a big deal. Not too sure what's up with the odd order symmetric FIR filter messages though or the trailing h argument things. I'll leave that to Marcus to confirm that it's not an issue..!

[[Marcus | Marcus]] 07:29, 6 August 2009 (PDT)

The .1hz filter seems to have worked.  I'm 90% sure that what I then did was save the filtered data over the previous file (no harm there - we have a zillion backups of this data, just confusing).  I was a little confused by the save dialog and thought that if I checked "overwrite the contents of this file in memory" it meant the RAM - i.e. it wouldn't try to keep both files open at the same time, but apparently not (and apparently selecting that option overrides the "save a new file" option, which I also had checked).  So the file named "Grant July 17th 54 Removed" (or something pretty close to that) is actually filtered at .1 hz.  (If there is any confusion, check the modification date, it's like 10:45 a.m. on Aug 5).

I then set it to start filtering at 80hz.  I used the "Basic FIR filter" for this, and assume it's correct to do so.

Keeping my fingers crossed!

----
--[[KimMeier | KimMeier]] 09:04, 30 July 2009 (PDT) We had a talk with Dr. Green about ICA components, showed her a couple, and learned some things about how to pick components to reject. We are going to do a smaller high pass filter and a low pass filter of about 80. We'll probably notch filter around 60 Hz because there is a lot of equipment/electrical noise. 

A high pass of 0.05 didn't work. 0.1 Hz gave us this:

 Pop_eegfilt:finding continuous data boundaries
 Processing continuous data (0:5189)
 Filter error: continuous data portion too narrow (DC removed if highpass only)
 Processing continuous data (5189:740498)
 eegfilt() - performing 7500-point highpass filtering.
 eegfilt() - highpass transition band width is 0.01 Hz.
 ......>>

To be honest I don't know what it means that the first, smaller portion is too narrow. I'm going to let it run until I find out more. Then the 80. Then a binica so we can look at the components. 

--[[KimMeier | KimMeier]] 10:11, 28 July 2009 (PDT) Filtering at 1 hz = good news for ICA.
* 1-20: [[images/1hzfiltered1-20.jpg]]


--[[KimMeier | KimMeier]] 14:45, 16 July 2009 (PDT) We decided to go straight to computing stuff on a linux machine since it seems better supported than PCs and Macs for eeglab. Linux binica is done and it looks similar to the other one. I am currently filtering (didn't do that yet on linux) and it is ACTUALLY WORKING this time on this machine, yay! It is taking quite a while because the computer is a bit slow, but I will set it to run another binica to see how the results differ.
* Here are some other things we can try to see how our system(s) are working:
* Runica on a linux machine
* Compare our binica on the GC set to a Netstation ICA analysis in Yue's lab.
* Run binica on a smaller set of electrodes (though I wouldn't know which to select reasonably)
* Export data from a different Netstation person, and import it into EEGLAB and see how that turns out
--[[KimMeier | KimMeier]] 11:39, 14 July 2009 (PDT) I am currently testing eeglab on my PC. I`ve run into problems with binica -- I don`t know what I should be doing to get it on my computer. The instructions are here http://sccn.ucsd.edu/eeglab/binica/index.html and I have emailed Marcus / Calen for guidance! I hope to run binica starting Thursday night and over the weekend because I won`t need my computer during that time and can let it chug away at the data.
----
--[[KimMeier | KimMeier]] 12:09, 13 July 2009 (PDT) Calen is currently testing eeglab on his fancy system but is running into troubles. I will ask him to log his problems and any fixes he has tried (successful or no). I realized that using Matlab version R2009a works kind of. The problem is that I cannot save changes to the path (in order to add eeglab toolbox -- currently using eeglab2008June06_beta). But it will "save" it for as long as I have Matlab open. So I will just have to add the path every time I open it, which isn't so bad really.

I did lower edge of the frequency band pass = 1 and saved a new file in a new folder (July 09 - version 2009 or something similarly named). Here is what it said:

 Pop_eegfilt:finding continuous data boundaries
 Processing continuous data (0:5189)
 eegfilt() - performing 750-point highpass filtering.
 eegfilt() - highpass transition band width is 0.2 Hz.
 
 Filter error: continuous data portion too narrow (DC removed if highpass only)
 Processing continuous data (5189:740498)
 eegfilt() - performing 750-point highpass filtering.
 eegfilt() - highpass transition band width is 0.2 Hz.
 
 Filter error: continuous data portion too narrow (DC removed if highpass only)
 Saving dataset...
 Creating a new ALLEEG dataset 2
 Done.
 >> 

I did a higher edge of frequency band pass = 100 and saved over the low pass, here is what it said:

 Pop_eegfilt:finding continuous data boundaries
 Processing continuous data (0:5189)
 eegfilt() - performing 15-point lowpass filtering.
 eegfilt() - lowpass transition band width is 1e+01 Hz. 
 
 Filter error: continuous data portion too narrow (DC removed if highpass only)
 Processing continuous data (5189:740498)
 eegfilt() - performing 15-point lowpass filtering.
 eegfilt() - lowpass transition band width is 1e+01 Hz.
 
 Filter error: continuous data portion too narrow (DC removed if highpass only)
 Done.
 >> 

As you can see, it's a similar error as before. 

I tried to plot the frequency spectra and got this message: "EEGLAB error in function spectcomp() at line 1249: Previously accessible file "/Applications/MATLAB_R2009a.app/toolbox/signal/signal/pwelch.m" is now inaccessible."

This is strange for two reasons:
* Why? Is it something to do with the fact that I'm having trouble with paths in r2009a?
* Second, I used to be able to plot the frequency spectra using R2008a. Now I can't and I get errors (see below for error message when plotting with R2008a). But I used to be able to do it, which means I used to be able to use toolbox/signal/... -- that's the signal processing toolbox, which didn't exist when I tried to filter the data. How did the signal toolbox in r2008a disappear sometime between who knows when, and June 17 (see comment by Marcus on June 17)? But then, we used plotting frequency spectra to delete channel 54, and I'm pretty sure we DID that on June 17. I am very confused!

At any rate, I am currently running binica on this computer, using R2009a, using the eeglab2008June06_beta toolbox, on the file that lives under Desktop / Grant / July 09 / Filtered (even though it probably isn't actually filtered). 

 Warning: If the binary ICA function does not work, check that you have added the
 binary file location (in the EEGLAB directory) to your Unix /bin directory (.cshrc file)
 Data rank (127) is less than the number of channels (128).
 binica: using source file '/Applications/MATLAB_R2008a/toolbox/eeglab2008June06_beta/functions/sigprocfunc/binica.sc'
 binica(): using binary ica file '?//Applications/MATLAB_R2008a/toolbox/binica_osx/ica_osx'
 scriptfile = binica9134.sc
 binica(): processing 3 (flag, arg) pairs.
    setting lrate, 0.001
    setting pca, 127
    setting extended, 1
 
 Running ica from script file binica9134.sc
    Finding 127 components.
 
 ICA Version 1.4  (Feb. 14, 2002)
 
 Input data size [128,740498] = 128 channels, 740498 frames.
 After PCA dimension reduction,
   finding 127 ICA components using extended ICA.
 PDF will be calculated initially every 1 blocks using 6000 data points.
 Initial learning rate will be 0.001, block size 496.
 Learning rate will be multiplied by 0.98 whenever angledelta >= 60 deg.
 Training will end when wchange < 1e-07 or after 512 steps.
 Online bias adjustment will be used.
 
 Loading data from /Users/mwatson/Documents/MATLAB/binica9134.fdt
 94783744
 Removing mean of each channel ...
 Reducing the data to 127 principal dimensions...
 Computing the sphering matrix...
 Sphering the data ...
 Beginning ICA training ... first training step may be slow ...
 Lowering learning rate to 0.0009 and starting again.
 Lowering learning rate to 0.00081 and starting again.
 Lowering learning rate to 0.000729 and starting again.
 Lowering learning rate to 0.0006561 and starting again.
 Lowering learning rate to 0.00059049 and starting again.
 Lowering learning rate to 0.000531441 and starting again.
 Lowering learning rate to 0.000478297 and starting again.
 Lowering learning rate to 0.000430467 and starting again.
 Lowering learning rate to 0.00038742 and starting again.
 Lowering learning rate to 0.000348678 and starting again.
 Lowering learning rate to 0.000313811 and starting again.
 Lowering learning rate to 0.00028243 and starting again.
 Lowering learning rate to 0.000254187 and starting again.
 Lowering learning rate to 0.000228768 and starting again.
 step 1 - lrate 0.000229, wchange 132.950855, 6 subgauss

.. and I'm letting it run! It doesn't seem TOO slow. This isn't a crucial run of binica so if someone needs this computer we can stop it, because it will probably get the same results as the other one. But the other one worries me because it took so long to do, plus we had toolbox problems (although we may have path problems here, so I don't know!)



----
--[[KimMeier | KimMeier]] 10:04, 2 July 2009 (PDT) This is what the new results look like (1-20 plotted): 

[[images/NewBINICA1-20.jpg]]

Compared to the bad location file results (1-20): 

[[images/BinicaPlotted001-20jpg.jpg]]

--[[KimMeier | KimMeier]] 13:26, 30 June 2009 (PDT) Bad news. It looks just as garbled. I'm too depressed to put up a picture. I am now burning the data for Calen. I am going to ask him to filter the data in two steps, and then do '''runica'''. Rather than trying to recreate the non-filtered binica'd data I'd rather just get him to see if he can do it the most proper way in the first place. 

--[[KimMeier | KimMeier]] 10:55, 30 June 2009 (PDT) Finally done! Here are the end results of our binica:

 step 375 - lrate 0.000000, wchange 0.000000, angledelta 95.0 deg, 4 subgauss
 step 376 - lrate 0.000000, wchange 0.000000, angledelta 98.0 deg, 4 subgauss
 step 377 - lrate 0.000000, wchange 0.000000, angledelta 93.7 deg, 4 subgauss
 step 378 - lrate 0.000000, wchange 0.000000, angledelta 101.1 deg, 4 subgauss
 Composing the eigenvector, weights, and sphere matrices
  into a single rectangular weights matrix; sphere=eye(128)
 Sorting components in descending order of mean projected variance ...
 1 2 3 4 5 6 7 8 9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29 30 31 32 33 34 35 36 37 38 39 40 41 42 43 44 45 46 47 48 49 50 51 52 53 54 55 56 57 58 59 60 61 62 63 64 65 66 67 68 69 70 71 72 73 74 75 76 77 78 79 80 81 82 83 84 85 86 87 88 89 90 91 92 93 94 95 96 97 98 99 100 101 102 103 104 105 106 107 108 109 110 111 112 113 114 115 116 117 118 119 120 121 122 123 124 125 126 127 
 Permuting the activation wave forms ...
 Storing weights in /Users/mwatson/Documents/MATLAB/binica1270.wts
 Storing sphering matrix in /Users/mwatson/Documents/MATLAB/binica1270.sph 
 
 binary ica files left in pwd:
 -rw-r--r--  1 mwatson  mwatson  65536 Jun 30 10:25 /Users/mwatson/Documents/MATLAB/binica1270.sph
 -rw-r--r--  1 mwatson  mwatson  65024 Jun 30 10:25 /Users/mwatson/Documents/MATLAB/binica1270.wts
 -rw-r--r--  1 mwatson  mwatson    368 Jun 22 10:11 binica1270.sc
 
  Name        Size                    Bytes  Class     Attributes
 
  data      128x740498            379134976  single              
  sph       128x128                  131072  double              
  wts       127x128                  130048  double              
 
 Scaling components to RMS microvolt
 eeg_checkset: recomputing the ICA activation matrix ...
 Done.

--[[KimMeier | KimMeier]] 14:27, 29 June 2009 (PDT)
In case anyone is curious, I'm not being lazy about this project. Binica is still on step 316. Yes, it has been a week.

--[[KimMeier | KimMeier]] 10:07, 22 June 2009 (PDT)
In the meantime, I've set it to run binica on unfiltered data.

--[[KimMeier | KimMeier]] 10:06, 22 June 2009 (PDT)
I tried to plot channel spectra to see if the filtering worked. I entered the values here (actually they're just the default values, the only thing different is the epoch time range): http://sccn.ucsd.edu/eeglab/maintut/channel_spectra.html#3._Plotting_channel_spectra_and_maps

We didn't have any problems plotting channel spectra before, but this time I get this error: "EEGLAB error in function spectcomp() at line 1249: Undefined function or method 'p welch' for input arguments of type 'single'." weeeeird.

I have problems plotting the original set too, so I think this may be a problem that happened because either a) I have not entered the right values or b) something with adding the signal toolbox.

--[[KimMeier | KimMeier]] 09:41, 22 June 2009 (PDT)
Did a bandpass 1-100 and it's saved as "GC filtered no 54" under June 17th Analysis. Got the message saying that sometimes matlab isn't perfect and bandpassing doesn't always work and that we should also try lo then hi filtering in two steps. So I also did that, and it's saved as "GC no 54 lo and hi filtered" -- This is the message I got for the two steps:
 Pop_eegfilt:finding continuous data boundaries
 Processing continuous data (0:5189)
 eegfilt() - performing 750-point highpass filtering.
 eegfilt() - highpass transition band width is 0.2 Hz.
 
 Filter error: continuous data portion too narrow (DC removed if highpass only)
 Processing continuous data (5189:740498)
 eegfilt() - performing 750-point highpass filtering.
 eegfilt() - highpass transition band width is 0.2 Hz.
 
 Filter error: continuous data portion too narrow (DC removed if highpass only)
 Saving dataset...
 Creating a new ALLEEG dataset 2
 Done.
 Pop_eegfilt:finding continuous data boundaries
 Processing continuous data (0:5189)
 eegfilt() - performing 15-point lowpass filtering.
 eegfilt() - lowpass transition band width is 1e+01 Hz. 
 
 Filter error: continuous data portion too narrow (DC removed if highpass only)
 Processing continuous data (5189:740498)
 eegfilt() - performing 15-point lowpass filtering.
 eegfilt() - lowpass transition band width is 1e+01 Hz.
 
 Filter error: continuous data portion too narrow (DC removed if highpass only)
 Saving dataset...
 Creating a new ALLEEG dataset 3
 Done.  

The stuff before I'm not quite sure what the error means (googled but there's no comprehensive answer -- I am not quite sure what DC means). Also, I can't remember if we got this error last time. 

[[Marcus | Marcus]] 10:42, 17 June 2009 (PDT)
We have now run into a new problem - the new version of matlab we have doesn't seem to have the signal processing toolbox, and we need this in order to filter.  This is the last step prior to re-running BINICA, which takes a while, so we are going to pause.  This evening we'll set the computer to run binica without pre-filtering, unless Calen magically shows up and installs the signal processing toolbox.  Woot!

[[Marcus | Marcus]] 10:15, 17 June 2009 (PDT)
So prior to deleting channel 54, we tried using Automatic Channel Rejection, and it found something like 70 channels to reject, not including 54, which was this crazy wavy line running all through all the other channels.  However it does not appear as such when you do normal "Channel Data - Scroll".  anyways, we deleted 54.  The end.

[[Marcus | Marcus]] 10:06, 17 June 2009 (PDT)
Kim and I have looked at the new location file from EGI's website that their tech support directed me to, and it works!  We have used it on Grant's raw data file, and everything looks kosher.  We then plotted channel spectra, and it turns out that channel 54, which we rejected before after filtering, has a power way higher than any of the other channels, so we are going to reject it prior to filtering this time.  Note: in order to get the location file to work, we needed to delete the first three channels, which were FZND and some other ND stuff - they didn't have a standard channel number at all.  
Now we are going to delete channel 54, run the 1-100 filters, and try binica again.


--[[MarkBlair | MarkBlair]] 10:44, 11 June 2009 (PDT)
* Marcus and Kim are going to start the analysis again using the new locations file.  

[[Marcus | Marcus]] 12:27, 19 May 2009 (PDT)
Hmmm....

[oh yeah, I just realized that Kim's picture below says exactly what I've just written.  Oh well]

The location files from EGI's ftp site seem to be kind of shit, due to their adding an additional 3 electrodes at the beginning of the list.  This means that the electrode with the LABEL "E1" is actually electrode 4, and the first 3 are given locations that don't exist on our sensor caps.  

So screw that.  I then went back to the EGI129.elp file that Kim found, and it has correct locations for channels 1-20.  According to the photocopied EGI sheet, 21 starts off a new run of electrodes from just above the left eye, but according to the .elp file, 21 continues the run of electrodes that starts with 14, and 22 is just above the left eye.  So from 21-48, everything is 1 too high (i.e. 48 should be 47, if we trust the photocopy).  However the .elp file does not seem to include the location of channel 48 (as specified by the photocopy) at all, and so it has 49 at the same location as our 49.  From 49-61 things seem to be fine, and 62 may be OK as well, except it misses out the COM electrode, which it may or may not be supposed to skip.  63-67 are good, but then 68 is wrong again.  Argh...

This sort of pattern of continuing some "runs" of electrodes one further than they continue on the photocopy occurs several times. 

Next step: look at the physical EGI cap and see what it thinks its numbers are.  Then I think we can manually move things around within eeglab and make everything match up whatever it should match up.

Of course this won't solve the error message we get when we click the "ok" button, but at least it's getting somewhere...


[[Marcus | Marcus]] 12:01, 19 May 2009 (PDT)
OK, found some interesting stuff at EGI's ftp site:

ftp://ftp.egi.com/pub/support/3rdPartySoftwareSupport/

Their text file about importing to BESA (EEGlab support BESA coordinates) specifies which file to use.  There are three possible situations, I think we're in one of the first two, since we have 129 channels:


128 CHANNEL
 Vertex referenced with the reference absent from the data. Use: 
   GSN128andRef.ela
   GSN129.sfp
 Average referenced with the average reference in the vertex channel. Use: 
   GSN129.ela
   GSN129.sfp
 Average referenced without the vertex channel. Use: 
   GSN128.ela
   GSN128.sfp

However using either GSN129.sfp or GSN128.sfp gives the wrong number of electrodes and has the same placement problems described below.  This sounds like a reason to talk to EGI...


[[Marcus | Marcus]] 11:41, 19 May 2009 (PDT)
I agree with Kim that our lack of useful Binica components is because we don't have accurately labelled channels.  I have been playing with the two location files that Kim downloaded, trying to import them prior to cutting out the bad channel and running Binica.  However there are problems with importing them.

Our data file has 129 channels (128 + Cz reference). (Although perhaps we should also note that on the channel map provided by EGI, there is an electrode with no number labelled "COM", which would make it 130 channels total - however the eeglab file thinks it only has 129 channels).  One of the location files Kim has includes 128 channels (the .xyz format), the other has 129 (the .elp). After importing either of them, once you click "ok" you get an error message:

eeg_checkset warning: number of channels different in data and channel file/struct: channel file/struct removed

Sure enough, nothing gets kept, and in the main eeglab window it still says "channel locations - NO".  This makes a little bit of sense for the .xyz file, since it includes one less channel than is in the data, but I can't see why it's a problem for the .elp file.

Furthermore, there is something weird with the location files.  Before clicking "ok" in the channel location dialog, you can do a 3-d plot of the locations, and about half of them (using either .xyz or .elp) seem to be 1 off - so 21 becomes 22, etc.  About half of them seem to be correct.

So, uh...  this means we have two problems, which may or may not be connected.  I will look into this further...



--[[KimMeier | KimMeier]] 15:28, 11 May 2009 (PDT)
* [[images/Channel Locations errors.jpg]]
* Here are some of the errors that are in the location file (plotted = the channel locations; red is inconsistent with the EGI 128 Channel Map). I might need Marcus to help me go through this systematically. I'm going to go back through some of the older steps -- specifically adding the map before deleting the channel, if that really is the problem. May be using the wrong channel map.

--[[KimMeier | KimMeier]] 13:15, 8 May 2009 (PDT)
* I AM AMAZING SMART because I figured out what I did wrong. (So I wasn't amazing smart in the first place, I guess.) Our electrode locations are wrong. I am guessing this is because the location map was loaded in AFTER we deleted the bad channel (54). In my defense, I didn't realize at the time that EEGLAB didn't use magic to figure out where the electrodes go. I am going to investigate this and see if it is easily fixable. If nothing else, I will just go back to the older file before we deleted ch54 and redo some thingses.

--[[KimMeier | KimMeier]] 15:48, 7 May 2009 (PDT)
* Ok. Given the example data below: Binica is working as it should -- check out the obvious eye component in both. Our data has no obvious eye components in binica. If we were able to run runica on all of our electrodes, it will probably look similar to the binica output below. Our data in runica appears to get messier as we add electrodes to the analysis (see below). The only thing that sort of looks like a component is with 15 electrodes. Presumably we should have ALL electrodes though. Basically: I believe binica is running as it should and setting up EEGLAB to do runica on Calen's machine(s) will not help us much.


--[[KimMeier | KimMeier]] 15:01, 7 May 2009 (PDT)
* I'm testing binica on the example tutorial set to see if we get something similar to what the tutorial suggests we should get (ie, an obvious eye component).
* Here's the example data with our binica, and our runica:
[[images/Example data - binica.jpg]][[images/Example data - runica.jpg]]
* Note that: Run twice on the same data, ICA decompositions under runica/binica  will differ slightly. That is, the ordering, scalp topography and activity time courses of best-matching components may appear slightly different. This is because ICA decomposition starts with a random weight matrix (and randomly shuffles the data order in each training step), so the convergence is slightly different every time. Is this a problem? At the least, features of the decomposition that do not remain stable across decompositions of the same data should not be interpreted except as irresolvable ICA uncertainty. (From http://sccn.ucsd.edu/eeglab/maintut/ICA_decomposition.html)

--[[KimMeier | KimMeier]] 16:10, 30 April 2009 (PDT)
* [[images/BinicaPlotted001-20jpg.jpg]]
* [[images/BinicaPlotted021-40jpg.jpg]]
* [[images/BinicaPlotted041-60jpg.jpg]]
* [[images/BinicaPlotted061-80jpg.jpg]]
* [[images/BinicaPlotted081-100jpg.jpg]]
* [[images/BinicaPlotted101-127jpg.jpg]]

--[[KimMeier | KimMeier]] 14:13, 30 April 2009 (PDT)
* Here is the 2D plot of the binica. For some reason, I can't zoom in on matlab. I saved and zipped the .fig file but it's 12mb, so here is a jpg I exported from matlab -- but still, I can't get closer to see what each head ''really'' looks like. 
* '''Note:''' MATLAB can export as an 88mb .ai file, which presumably has much more detail. However, neither my laptop nor Calen's station can handle using this file in Illustrator, so below is the best we have for now.
* [[images/BinicaPlotted-Apr30jpg.jpg]]

--[[KimMeier | KimMeier]] 13:07, 30 April 2009 (PDT)
*here are the end results of our modified binica.

 step 375 - lrate 0.000000, wchange 0.000000, angledelta 88.8 deg, 4 subgauss
 step 376 - lrate 0.000000, wchange 0.000000, angledelta 96.0 deg, 4 subgauss
 step 377 - lrate 0.000000, wchange 0.000000, angledelta 105.3 deg, 4 subgauss
 step 378 - lrate 0.000000, wchange 0.000000, angledelta 90.6 deg, 4 subgauss
 Composing the eigenvector, weights, and sphere matrices
   into a single rectangular weights matrix; sphere=eye(128)
 Sorting components in descending order of mean projected variance ...
 1 2 3 4 5 6 7 8 9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29 30 31 32 33 34 35 36 37 38 39 40 41 42 43 44 45 46 47 48 49 50 51 52 53 54 55 56 57 58 59 60 61 62 63 64 65 66 67 68 69 70 71 72 73 74 75 76 77 78 79 80 81 82 83 84 85 86 87 88 89 90 91 92 93 94 95 96 97 98 99 100 101 102 103 104 105 106 107 108 109 110 111 112 113 114 115 116 117 118 119 120 121 122 123 124 125 126 127 
 Permuting the activation wave forms ...
 Storing weights in /Users/mwatson/Documents/MATLAB/binica8147.wts
 Storing sphering matrix in /Users/mwatson/Documents/MATLAB/binica8147.sph
 
 binary ica files left in pwd:
 -rw-r--r--  1 mwatson  mwatson  65536 Apr 30 08:45 /Users/mwatson/Documents/MATLAB/binica8147.sph
 -rw-r--r--  1 mwatson  mwatson  65024 Apr 30 08:45 /Users/mwatson/Documents/MATLAB/binica8147.wts
 -rw-r--r--  1 mwatson  mwatson    368 Apr 29 12:40 binica8147.sc
 
  Name        Size                    Bytes  Class     Attributes
 
  data      128x740498            379134976  single              
  sph       128x128                  131072  double              
  wts       127x128                  130048  double              
 
 Scaling components to RMS microvolt
 eeg_checkset: recomputing the ICA activation matrix ...
 Done.

--[[KimMeier | KimMeier]] 17:14, 29 April 2009 (PDT)
* Marcus had the bright idea of googling if someone else ever had a problem running binica on a Mac. He found this and made the appropriate changes: "Out of the box, I get a bunch of NaN's when running binica. After changing fform to 'ieee-be' (instead of 'native') in floatwrite.m, however, it seems to be working. ... and in floatread.m, too, of course."
* So binica works now, and we're on step 83, so I'm going home.

--[[KimMeier | KimMeier]] 18:21, 20 March 2009 (PDT)
* 6    7    8    9   11   15   16   17   22   24   25   29   33   34   35   36   39   41   42   43   45   49   52   56   57   60   61   64   65   67   68   69   71   72   73   74   77   80   81   82   83   87   88   89   91   92   93   95   99  102  103  105  107  110  112  114  115  119  121  123  124  125  126  127  128
* Not enough memory -- it can't handle this many.

--[[KimMeier | KimMeier]] 14:44, 20 March 2009 (PDT)
* Here's runica on electrodes: listed below plus E33, E24, 124, 122, 57 52 92 109 (43 total)
* [[images/07_-_43_electrodes.png]]


--[[KimMeier | KimMeier]] 13:00, 18 March 2009 (PDT)
* Doing runica on: 6   11   15   16   17   36   41   45   49   54   61   67   68   69   71   72   73   74   80   81   82   87   88   93  102  103  107  112  124  125  126  127  128
* [[images/06_-_33_electrodes.png]]
* Note that because we removed electrode 54, this list refers to the following electrode placements: E 128 127 126 125 (EOG) Cz (ref) 17 15 16 11 6 55 62 72 75 81 (midline) 70 83 69 74 82 89 68 73 88 94 (back) 49 45 41 36 104 103 108 113 (from left temporal across cz to right temporal.. if that makes sense)
* Don't ask me why I'm doing so many runicas.. just because I want to compare them to see what the differences are and what it gives us. And find out the upper limit to what this machine can handle


--[[KimMeier | KimMeier]] 20:05, 17 March 2009 (PDT)
* Doing runica on: 6   11   15   16   17   54   61   67   68   69   71   72   73   74   80   81   82   87   88   93  124  125  126  127  128 just to see what it looks like
[[images/05_-_25_electrodes.png]]


--[[KimMeier | KimMeier]] 13:43, 17 March 2009 (PDT)
* Doing runica on: 125 126 127 128 and midline electrodes 6 11 15 16 17 55 62 72 75 81 and Cz just to see what it looks like

[[images/04 - 15 electrodes.png]]

--[[KimMeier | KimMeier]] 13:27, 17 March 2009 (PDT)
* Binica doesn't work. Runica does but not on all electrodes. 
* PNG of failed binica: http://cslab.psyc.sfu.ca/wiki/index.php/Image:01_2d_plot_of_failed_binica.png
* The problem with the binica is that we get nans, so something is wrong with the way we run the file. The problem with runica is that this station has not enough memory to do all electrodes. The problem with Calen's station which has more memory technically is that it can't even load the set file into eeglab because I get an out of memory message. So either 1. fix binica 2. do runica on a better computer on all electrodes (Calen's - fix station? or a PC? or a unix?) 2.5 do binica on a different system (mac is a separate download - so on a PC or on a unix setup) 3. do runica on fewer than 128 electrodes
* I'm looking into 3 right now, I'm going to keep testing to see how many this station can handle under runica. I'm going to go through ICA lit to see if we can use less than all of our electrodes safely for the artifact rejection stage, and if so, which ones are ok to do. Here is a screenshot of runica on 10 electrodes: the ref (Cz), EOG (125 126 127 128) and some around the back (72 73 75 81 88) [[images/03_electrodes_72_73_75_81_88_125_126_127_128_Cz.png]]

--[[KimMeier | KimMeier]] 16:15, 2 March 2009 (PST)
* Lots has happened. Brian gave us feedback on our file and we ran a new version with GC. We are implementing Brian's suggestions.
* Imported continuous set into EEGLAB
* Added channel labels and locations: do this by going through edit -> dataset info and load the EGI file (EGI 129 file in here ftp://sccn.ucsd.edu/pub/locfiles/besa_egi)
* We filtered bandpass 1-100
* We removed Channel 54 (dead)
* A few other channels (mostly around Cz) didn't look great; but we kept them
* Now we are doing ICA using binica overnight. Kim will look at data tomorrow morning
* binica is not part of EEGLAB you have to download it here: http://sccn.ucsd.edu/eeglab/binica/
* Other ideas (either with NetStation or EEGLAB): look at first half vs second half, collapsing L and R, could look at difference waves ie C-(M+S/2) or could look at difference area. Look for maximally different electrodes or clusters

--[[KimMeier | KimMeier]] 10:19, 22 August 2008 (PDT)
* Marcus and I ran me in the final BCI version of single-stimulus RSSA and Marcus sent the data to Brian Murphy. Waiting to hear back.

--[[KimMeier | KimMeier]] 11:49, 28 July 2008 (PDT)
* Bill ran in covert RSSA but I didn't end up running Calen yet. Looked at difference waves for Covert RSSA. Couldn't get it to work with GAVG waveforms - I followed the instructions but for some reason it only shows Bill's difference waves when I do it.
* Difference waveforms: The idea is that we take an attention-to-feature average to a left or right presentation, and subtract the  attention-to-location average for left or right presentation, and it should take out activity associated with localizing the stim and responding to the stim, and we're left with just the activity associated with attention to the feature.
* I looked at them individually. I thought Grant's activity was problematic, because his MotionLeft minus No Attention Left, ColourL - NoAttnL, ShapeL - NoAttnL were all more negative (if I recall correctly - forgot to make a note which direction) than his attention-right conditions along the midline. That made me think there must be errors because presumably they should be identical at the midline - Marcus suggests hemispheric biases, so I'm less worried now. 

--[[KimMeier | KimMeier]] 15:16, 21 July 2008 (PDT)
* Location RSSA's instructions are done; feedback about the correct category is now given. Last week I ran in Location RSSA and results were disappointing. Possibly because we need more blocks: had 20, but took about half an hour to run. Could run more, at least for people with prior knowledge of category structures. People who need to learn the structure will likely take much longer. Essentially, we didn't find obvious differences between attend-ipsilateral and attend-contralateral. Did I know the categories too well? Will run someone in it and use 30 blocks instead; will gavg with my data and hopefully something will come out? Running Bill tomorrow morning (probably single-stim covert rssa) and Calen tomorrow afternoon (probably location rssa).

--[[KimMeier | KimMeier]] 15:58, 16 July 2008 (PDT)
* The experiment has been netstationized. We realized we should present the correct response with feedback. So, once we code that in, we will be able to pilot. 
* We had to change the strings D (dead), C (colour), R (orientation), S (shape) to 4 (dead), 1 (colour), 2 (orientation), 3 (shape) so that NetStation can take this information so we'll be able to tell what feature-image set up each subject received. This makes it a little less obvious (file names are now 10 and 11 instead of C0 and C1, for example) but the structure is all the same.
* Tomorrow possibly running one of us.
* Still to do on the experiment after adding more feedback information: proof the instructions (so far - add a more step-by-step practice trial, remove detailed button press information, fix typos), and randomize between-subjects.

--[[KimMeier | KimMeier]] 17:16, 15 July 2008 (PDT)
* Today I finished coding the instructions! The experiment is ready (ish - more ish than before!). To be done for the pilot: Netstationize. To be done for the real experiment: proof the instructions, add randomization between subjects. I think that's it.
* Pilot Bill on Wednesday

--[[KimMeier | KimMeier]] 15:14, 14 July 2008 (PDT)
* Marcus and I looked at the current RSSA single-stim-display gavg'd results (Grant, Gordon, Jordan) and had Jess look at them with us. At electrodes 107&113 (near right ear / temporal), motion-left seems to have an early negativity around 50-60ms after stimulus onset. At the same time, color-left has a positivity. Looked at electrode 82, there's a negativity for shape-left around the same time as well. However, at 74 (contra to 82), shape-right doesn't seem to mimic this. In motion-right and colour-right, there seems to be a frontal/left positivity that isn't mirrored in motion-left and colour-left. What we have are not huge amplitude differences, so could be noise. Jess says it's a C1-range effect, which is the earliest visual response - signals are just getting to V1 at 50ms. Here, there shouldn't be feature differences unless they are the result of cue preparation, which could happen. Bottom line: more subjects.
* Tried to run Calen today but I couldn't get his impedences low enough even after half an hour of trying. We're going to try again tomorrow, hopefully Marcus will be around to help me set him up because I'm stuck and not sure what to do if we can't get impedences low enough.
* CODING: finished coding the trial part of location-RSSA. Feedback presentation works properly and logic structure/feature images work properly. Now need to things at the block level: create # of blocks, randomize trials, determine what ISI we should use, add netstation code. Then the location-RSSA pilot should be ready. We will also need to make the logic and feature structures randomize between subjects for the real experiment. I'll need to bug Marcus for more help with the rest of this.

--[[KimMeier | KimMeier]] 09:35, 10 July 2008 (PDT)
* Check out [[images/EEG Stimuli]] - I've uploaded our image files here and described how they work.

--[[KimMeier | KimMeier]] 22:05, 9 July 2008 (PDT)
* Today Marcus, Mark, and I met and discussed the project. Marcus and I also began coding the start of the location-based pilot. Here are some details:
* First, we ran Gordon yesterday and saw similar results compared to Grant's, including an interesting ear(ish)-located negativity for motion. Tomorrow Jordan II is being run in EEG at 2:30. After he runs we'll gavg with Grant & Gordon and see what happens. I'll try to remember to take some screenshots or something so we can have some pictures to show instead of trying to describe what lines and topomaps look like.
* Some information that I'll probably want to know later: in our pilot, there's 800ms between the offset of the auditory cue and the onset of the stimulus.
* [[images/EEG Stimuli]]. This page was created. Once I finish the final stims (tonight) I'll post and and write up the details on that page.
* [[images/Ideas for ERP analysis]] has been updated with more info about how we might analyze the data, but it's a little outdated now. I will update it -- or rather have a more comprehensive page that is not about "ideas" but about what we're actually doing.
* We're coding up the location-based experiment. There are four possible locations for features to be; there are 3 feature types and 1 "dead" feature (empty). The dead feature will always be either top right or top left. F1 (whether it's colour, orientation, or shape -- depends on subject) will always be diagonal from the dead feature, either bottom left or bottom right. In e prime we use R for orientation because O looks like 0 because that's the best way for a programming language to work -- keeps people guessing, keeps us on our toes.



''' Tuesday, July 8 '''

KM
* Today we are running Gordon in the EEG pilot. We are doing this because it looks like Grant's EEG went well and can be analyzed in NetStation (though exporting it and matching it to event codes still doesn't seem like it works properly, so we'll have to use NetStation for our ERP analysis. Hopefully this will not pose problems when we're trying to export for beamforming later on).
** '''Important NetStation Facts:''' When you segment, you want to have 100ms pre-stimulus (or whatever you are time-locking to; could be response or feedback presentation) baseline. So if your offset is 52ms, add 52ms to the pre- portion of the code you choose, and subtract 52ms from the post- portion of the code you choose to time-lock to. When you do baseline correction, do 100ms before code you're time-locking to, and 0ms after.
* It looks like Grant is sort of getting a P1, definitely negativities in the 2-3 time range. Which is good. We are going to run me/Marcus again, as well as Gordon, so that we have more people to gavg for cleaner data. Might do more people from the lab. 
* EEG Stims. Jess suggested that the orangey yellow / orangey red distinction might be perceived as a luminance thing, and advised picking colors that were further apart. My main concern is salience - colors that deviate significantly from each other and the background become quite obvious compared to the other discriminations that need to be done. EEG stims are now done (pending "approval" by Marcus/Mark) - the color dimensions have the same saturation and brightness as each other and the green background.
[[images/Example1.png]][[images/Example2.png]]


''' Tuesday, June 24 '''

* Log hasn't been updated in a while, oops. Jessica looked at my run in the EGI, but it didn't look like anything. Subsequently Jessica ran Marcus in her lab, and results were "something" (but looked a little funny, possibly because of expectation due to non-randomization / Marcus has an odd brain). I ran Grant in the EGI and tried analyzing it with NetStation - looks bad. They do sort of look like ERPs, but they don't look right. Data was exported and brought to Jessica. She still needs the event codes in order to analyze properly so we will get that to her shortly.
* Also. We had a meeting and decided to use three separate features in a microbe-ish stimulus rather than three features contained in a single stimulus (something of a particular shape, a particular color, a particular movement). We are going to use the N2pc as an index of directing attention. I am currently beginning to look at N2pc literature. We can do two analyses: first, we can look at the time course of N2pc over 1-2 and 1-3 dimensions (this would be collapsed across feature conditions in order to look at spatial direction of attention); second, we can look at neural generators of N2pcs to particular feature-structures (this would only be collapsed across particular configurations of the stimulus structure, such that feature 1 would be the same feature for all subjects in this analysis, etc) in order to see if N2pc neural generators correspond with areas of cortex. I have made a first draft of the stimuli.
* Also again: our pilot is becoming less relevant since we want to see if N2pc will work, we may have to make a new pilot. However it is still useful right now to figure out if the EGI and Jessica's lab are getting the same results (ie - if the EGI doesn't record nicely [no shielded room] or if Netstation doesn't analyze data in the way we'd like, or something like that).
* KM

''' Tuesday, May 13 '''

KM: Marcus is now certified to run people in EEG! I took the test; I now need to be observed while running a subject. Early next week, on Mark or Marcus? I ran in our pilot study yesterday. Comments (probably not a big deal for piloting but some of this we might want to keep in mind for experimental design):
* Color is the easiest discrimination, because the purple is EXTREMELY salient compared to the dull yellowishbrown. 
* Motion was the hardest discrimination - felt like I needed more time to respond. Also felt like vertical movement was fine, but during horizontal movement I think I tended to click the button in the direction the shape was moving.
* I would like to change the way the fixation / feedback works in the final design, if possible. 
** The green feedback square is quite jarring, even when you're used to it. Use less bright feedback? Use smaller feedback squares?
** Also feedback squares occlude the fixation point. My eyes spend that half-second with nothing to anchor on; this might be a problem for subjects, eyes might drift. Leave the fixation on top of the square? have the fixation cross itself change into the feedback color? (I prefer this idea)
* Sound was only coming out of right speaker, should be presented binaurally (I checked with Yue's lab members today and they said they found that as well; we need to check, and if it's only coming out of one speaker we need to put that speaker in the middle)
* On blocks 8 & 23: on one trial in each of these blocks, no feature was named.

''' Monday, Apr 20 ''' Marcus received the package from Yue's lab that we need to review before taking her certification test and running subjects. I've photocopied the documents (one on preparing/using/cleaning the nets, one on Netstationizing ePrime code, and a book chapter on statistic extraction). They are on the shelf beside the magazine boxes near the conference table. There's also a DVD, we'll make a copy and put it there. Marcus will probably take the test next week. I'll see if I can take it at the same time. Also, Marcus got ethics approval for us, yay! KM

''' Friday, Mar 7 ''' I've put up the paper I read about EEG & non-spatial attention to dimensions. I'm going to start looking at the paper's citations; then I'll put them up as references up on the wiki. Christine, if you want to read any of the references that go up, just stick your initials under it so I know you've claimed it. KM

''' Tuesday, Mar 4 ''' We're a little concerned that since Yue's lab is still troubleshooting and working out the details of their new system, we won't be able to pilot our study as soon as we'd like. Mark is going to check with Sen in Education to see if we can use his equipment for our preliminary piloting, though at this point we still intend to use Yue's equipment for the full study. KM

''' Friday, Feb 29 ''' Today Marcus, Christine, and Kim discussed EEG project -- outline is now up on [[images/EEGManuscriptDraft]]. Also made a note on [[images/EEGLitReview]] what we're focusing on. Important: figure out how to get eprime working properly with Net Systems (? - I think that's what Yue's acquisition program is called) -- event codes, bins, what, that kind of thing. KM

''' Monday, Feb 18 ''' Over the Christmas break we lost all (most) of our wiki pages on error-related negativity. CRY. We'll have to put stuff up again. KM

''' Friday, Feb 15 ''' Log started! EEG & Categorization section of wiki is currently getting cleaned up; we're still doing lit review right now. Equipment to run pilot must be procured. Checking first with Yue. Might do the pilot in an unshielded room. KM