Precondition for use of cluster: 

* An updated version of matlab must be installed on all nodes in the cluster. 
* A job server has to be installed on one node in the cluster. 


Use of the cluster: 

*Start the mdce service on all computers: "matlabroot/toolbox/distcomp/bin/mdce start"

*Start the job server
** Do this by starting "/Applications/MATLAB_R2010a.app/toolbox/distcomp/bin/admincenter"

** Make sure all nodes in the network are connected. 

** This has to be done on all copies of matlab

pctconfig('hostname','Macintosh-5.local')

Make sure the path is the network server, and that the network server has an updated copy of the svn.


==To be continued==