A gateway page to things Matlab related in the lab.


### Pretty plots

Similar to R's ggplot library:

https://github.com/piermorel/gramm

Further inspiration:

http://www.matlabtips.com/beautiful-plots-in-matlab/


### Matlab on the command line

1. Use a session manager like Screen so that you can flip back and forth between the interpreter and an editor like Vim.  
2. Familiarize yourself with the debug commands: http://www.mathworks.com/help/matlab/ref/dbstop.html

### Database access from shared lab Macs

Setting up matlab to use our database code is a fairly involved process that should not be attempted by
novice users. Ask someone if you want to set up db access on your computer.

However, for the shared Macs in the lab using the databases is relatively straightforward.
The **setSQL** matlab command is used internally to manage db credentials:

    [user password database host] = setSQL('default')

same as 

    [user password database host] = setSQL

All credentials are saved as files of the form **_______SQLsettings.mat**. To find out where these get saved
use **getenv**:

    >> getenv('CREDPATH')
    ans =
    /Users/CSLUser/Documents/MATLAB

or to change to that directory:

    >> cd(getenv('CREDPATH'));

To save credentials to a credentials file use the **create** subcommand:

    >> [u p d h] = setSQL('new_creds','create','user','password','db','localhost:3306');

The **localhost:3306** is not strictly necessary when the db is on the main db server:

    >> [u p d h] = setSQL('new_creds','create','user','password','db');

Many scripts use **MaybeOpenMySQL** with no arguments. Sometimes these scripts won't work if 'default'
refers to the wrong credentials. It may be necessary to change the 'default' credentials
file to make these scripts work. Use the **copyfrom** subcommand to do this:

    >> [u p d h] = setSQL('default', 'copyfrom', 'new_creds');

The previous command makes defaultSQLsettings.mat. **copy** and **cp** also work.

Sometimes you may want to delete a credentials file. To do this with a confirmation dialog:

    >> setSQL('new_creds', 'delete')

or silently:

    >> setSQL('new_creds', 'wipe')

Note that if you saved 'new_creds' to 'default', 'default' will still contain the credentials you saved 
for 'new_creds'.

As CREDPATH is an environment variable you can set it explicitly from matlab with **setenv**:

    >> setenv('CREDPATH','/new/path/to/credentials');

or via the terminal:

    bash> export CREDPATH="/new/path/to/credentials"
 
If CREDPATH is changed then any settings files in the old CREDPATH directory will no longer work for db access. 
In general, define CREDPATH once and use distinct names for credentials files. The **copyfrom** subcommand can be used to copy files from an old credentials directory to a new one - although there are much easier ways to do this:

    >> [ u p d h ] = setSQL('copy_of_creds','copyfrom','/path/to/old/credsSQLsettings.mat');

 

