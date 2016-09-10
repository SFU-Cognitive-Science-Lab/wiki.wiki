* Back to [[ModelingLog]]

'''Overview'''

Here is documented the changes that I made to Kruschke's RASHNL model. The changes were made to allow the model to be run on our own experiment structures. 

RashnlET3 - File which contains details particular to the experiment that is being computed with the model.
RashnlModel - A function which trains a neural network model that learns to classify stimulus. Sample stimuli and teacher values are all set in RashnlET3
AnalyzeRashnl - Does analysis on the data produced by the network
PlotRashnl - Visualizes data produced by the model.


I. '''Changes'''

'''RashnlET3.m'''

This file was a modification of a Kruschke experiment file KJ99exp4_Rashnl.

''Modified the category structure contained in 'experStruc'''

    experStruct{exp4Idx}.i111  = [ 1.0 1.0 1.0 ]';
    experStruct{exp4Idx}.i110  = [ 1.0 1.0 2.0 ]';
    experStruct{exp4Idx}.i101  = [ 1.0 2.0 1.0 ]';
    experStruct{exp4Idx}.i100  = [ 1.0 2.0 2.0 ]';
    experStruct{exp4Idx}.i011  = [ 2.0 1.0 1.0 ]';
    experStruct{exp4Idx}.i010  = [ 2.0 1.0 2.0 ]';
    experStruct{exp4Idx}.i001  = [ 2.0 2.0 1.0 ]';
    experStruct{exp4Idx}.i000  = [ 2.0 2.0 2.0 ]';


''Modified teacher values''

    experStruct{exp4Idx}.o1 = [ 1 0 0 0 ]' ;
    experStruct{exp4Idx}.o2 = [ 0 1 0 0 ]' ;
    experStruct{exp4Idx}.o3 = [ 0 0 1 0 ]' ;
    experStruct{exp4Idx}.o4 = [ 0 0 0 1 ]' ;
	


''Presentation of instances of the category structure''

    experStruct{exp4Idx}.phase{1}.inPat
	
this stores the items that are presented to the model for classification

''Presentation of teacher patterns''

    experStruct{exp4Idx}.phase{1}.teachPat

this stores the teacher patterns for the input stimulus 


'''RashnlModel.m'''

Salience was eliminated from the model. Due to my limited exposure to the programming of the model, I did not take salience out of the model completely. Rather, I simply made each dimension equally salient. Here is the code: 

    salience = ones(nIn,1) ; % Makes salience a COLUMN vector.
        for cueIdx = 1 : nIn ,
            salience(cueIdx) = 1.0;
    end

To once again add salience, look at the experiment setup script. Salience can be set as a parameter in experStruc. For example: experStruct{exp4Idx}.salcode  = { '1.0';'sal(1)' }; 


''Kruschke does a model fit as a comparison with human data. I eliminated that component of the model.''


II. '''Getting data from the model'''

Once the appropriate experiment structure has been setup you can known see how the model performs on your data. To run the model execute the RashnlET3 script, or whatever file contains your experiment structure. 


III. '''Important Data Structures''' 

''SubjModelData

Description: A cell array. Each cell contains a distinct subject.

In the ET3 experiment model columns 3 - 5 tell us what stimulus was presented on that trial. ie. 1 1 1 or 1 1 2 or 1 2 1 etc... Columns 6 - 9 tell us what category the stimulus was supposed to belong to. A = 1 0 0 0, B = 0 1 0 0, C = 0 0 1 0, D = 0 0 0 1.
Columns 10-13 tell us about the models probability response. Notice that the columns sum to 1. Each value indicates what probability the model assigns for the category response. Column 14 shows the models response on that trial and column 15 shows whether they responded correctly or not.

''experStruct''

Description: A structure containing experiment specific information

Number of subjects

*experStruct{exp4Idx}.nSubj = 8

Input patterns

*experStruct{exp4Idx}.nameOfInputPattern = [pattern]'

Saliences (Unused, see original Kruschke code for details)

*experStruct{Index}.salcode  = cell(3,1) Creates a salience cell array.

*experStruct{Index}.salcode  = { '1.0';'sal(1)' } ; sets salience values

''SubjAttn''

Description: A cell array containing the attentional weights to each dimension for each subject on every trial.

''Criterion''

Description: A cell array contain the criterion points for each subject

''Optimization''

Description: A cell array that holds an optimization value for each subject on every trial. 


IV. '''Functions'''

''RashnlModel''

Preconditions: Model parameters and experStruct must be initialized. 
Postconditions: The model is trained that classifies stimulus according the teacher values supplied. Experiment results are contained in the matrix 'modelData'

  
Parameters
*The following parameters need to be specified. 
*spec, attCap, choiceD, attShiftRtB, outWtLrnRtB,annealR,lowSalience,highSalience 
*The parameters should be stored in a vector and passed to RashnlModel as the first formal parameter.


''AnalyzeRashnl''

Preconditions: model predictions are stored in SubjAttn and SubjModelData
Postconditions: subjects data is analyzed and visualizations are produced. 

This file produces criterion values for each subject as well as calling RashnlPlot to produce visualizations of data.


''RashnlPlot''

Preconditions: model predictions and criterion points are passed
Postconditions: a specified plot is produced. 

Produces plots of different model predictions depending on specified parameters