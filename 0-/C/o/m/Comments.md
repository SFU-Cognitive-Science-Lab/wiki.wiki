* Back to [[EyeTrack]]

Important: 


Here is some information on how to interpret the CorrectRegion data in the sql server: 

The image looks like this


    0 0
     0  - Each 0 corresponds to a region. 


For eyetrack 2 the first number in the string refers to which region is the most diagnostic. 1 refers to the top right, 2 refers to the top left and 3 refers to the bottom. The second number refers to the second most diagnostic and the third number is the third most diagnostic. 

Example: 


A string reading: '321' would mean that the region on the bottom is what will be diagnostic of category A. Category B is determined by looking at the bottom image and top left image. Of course all three regions need to be used to determine category C and D.



Regarding image collection, this refers to what image is shown in each region not what region is relevant for categorization.