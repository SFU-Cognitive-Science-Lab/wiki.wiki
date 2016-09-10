
= Review and verification of scripts is an essential part of data analysis. =
 
== Review ==


During this step, someone other than the person who wrote the script must review the script for completeness and accuracy. 



Scripts which pass review must:

*Have thorough descriptions, and lab-standard headers.

*Be thoroughly commented, such that someone unfamiliar with the script will understand the purpose and the logic of the code in the script.

*Use only reviewed and verified functions.

*Do precisely what they are intended to do. 

*Be relatively efficient.


===Examples===

* Make comments easy to read by putting a space after the initial %:
%in case games are too short. -> % in case...

* Remove comments that accumulated during coding but are no longer useful: 

* Check the matlab suggestions - the orange lines on the right side of the editor. Often they are useful. 

* Use unambiguous variable names. I once reviewed a script with the following comment 
% id means index, not game id.  
- JUST CHANGE THE VARIABLE TO "idx", problem solved, and no comment necessary. 

If the script is not adequate and all of the ways above, the reviewer should work with scriptwriter to bring it in line with standard lab coding practices.

* Always remember to check that any helper functions that are not native matlab functions have been reviewed and verified.

== Verification ==
 

During this step, someone other than the people who wrote and reviewed the script must verify that the numbers produced by the script are accurate. Often this is by comparing output with output produced through some other method (for example by a script which calls the sql tables directly).

==Tips==