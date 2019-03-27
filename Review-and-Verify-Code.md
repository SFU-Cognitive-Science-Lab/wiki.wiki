
# Review and verification of scripts is an essential part of data analysis. 
 
# Review


During this step, someone other than the person who wrote the script must review the script for completeness and accuracy. 



Scripts which pass review must:

* Have thorough descriptions, and lab-standard headers as per **_newscript.m_**

* Be thoroughly commented, such that someone unfamiliar with the script will understand the purpose and the logic of the code in the script.

* Use only reviewed and verified functions.

* Do precisely what they are intended to do. 

* Be relatively efficient.


### Best Practices

Make comments easy to read by putting a space after the %, and don't forget to attach your initials to the end of the comment for accountability reasons:

> % These variables are not recalled. -RCAB

* Remove comments that accumulated during coding but are no longer useful 

* Check the matlab suggestions - the orange lines on the right side of the editor. Often they are useful. 

* Use clear variable names. I once reviewed a script with the following comment: 
> % id means index, not game id.  
**The coder should have just called their variable "index" instead**

* Always remember to check that any helper functions that are not native matlab functions have been reviewed and verified.

* As the reviewer, it is the coders job to design their script so as to be clear to you. Do not assume that the coders "knows" what they are doing - it is only when you say that the script is clearly written and that it is ready for verification that the code can be moved on

If the script is not adequate and all of the ways above, the reviewer should work with scriptwriter to bring it in line with standard lab coding practices.


# Verification
 

During this step, someone other than the people who wrote and reviewed the script must verify that the numbers produced by the script are accurate. Often this is by comparing output with output produced through some other method (for example by a script which calls the sql tables directly).

### Tips