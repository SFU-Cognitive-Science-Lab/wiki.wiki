= Things to know =

== Indexing ==

To iterate through an unspecified number of bins (x) over data of a certain length (y):
 
 % Given:
 nBins = x;
 numberOfTrials = y;
 trialsPerBin = numberOfTrials/nBins;
 trialRange = 1:numberOfTrials;
 
 % You can do:
 for b = 1:nBins
     trialsInThisBin = trialRange(trialsPerBin*(b-1)+1:trialsPerBin*b);
 end

== Working with matrices ==

To turn a matrix into a vector, adding (:) will give you a vector (goes by column):
 a =
 
     1     2     3
     4     5     6
     7     8     9
 
 >> a(:)
 
 ans =
 
     1
     4
     7
     2
     5
     8
     3
     6
     9

== Working with strings ==
There are functions for trimming white space in strings from the beginning and end, but not middle. use this:
 >> string = '5 4 3 2 1 !'
 string =
 5 4 3 2 1 !
 >> string(string == ' ') = []
 string =
 54321!

== Plotting ==

When creating a basic figure on a Mac, if you use Matlab to generate a plot, it goes:
    figure1 = figure('XVisual','0x24 (TrueColor, depth 24, RGB mask 0xff0000 0xff00 0x00ff)');
But this only works on Macs (unix). Rather than Matlab's generated default, do:
    figure1 = figure();
    axes('Parent',figure1);

When you want axis to be equal-sized units (eg, if you want the plot to represent XxY pixels in a computer screen), use axis equal. However, you have to do that BEFORE you set your x and y limits. Example:
    axis equal;
    xlim([0 ResX]);
    ylim([0 ResY]);
If you use axis equal AFTER setting the xlim and ylim values it will not pay attention to your instructions about xlim and ylim.


Saving a figure:
 saveas(gcf, ['Figure Title -' num2str(something) '.png']);
 close gcf;