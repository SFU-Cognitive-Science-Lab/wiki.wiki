==WestGrid: How To==



===License Issues===
# Snowpatch has all the toolboxes and a valid matlab license. Generally try to use this to speak with orcinus.
# If you do have a valid local matlab parallel distributed processing license, you can connect directly to orcinus to run jobs with 64 workers.
# Otherwise, though complicated this is the best solution, you'll need to move your code to snowpatch, compile it, and run it on orcinus. You can take advantage of all >3000 processors this way.


===Instructions===
These are instructions for local setup. Instructions for snowpatch --> orcinus are below.

1. Go to terminal and type this:

ssh-keygen -t dsa

When it says something like:

Enter file in which to save the key (/Users/username/.ssh/id_dsa):

type 'id_dsa'.

Do not enter a password.

This will save an id_dsa and an id_dsa.pub to your current directory. Open id_dsa.pub (vim id_dsa.pub at the command prompt) and copy the text in there. Then issue this command:

mv id_* /Users/username/.ssh/

2. Assuming you have made an account with westgrid, click [https://ccdb.computecanada.org/ here] if you haven't, you're not going to want a password prompt to ssh to orcinus.

ssh youruser@orcinus.westgrid.ca

once you're dropped into bash on Orcinus, type: cd ./ssh and append the key you copied earlier to the authorized_keys file.

You're now able to connect to orcinus without a password.

'''For parallel jobs - max 64 workers at the moment'''

3. Download the matlab-toolboxunix folder from WestGrid and put it here:
/Applications/MATLAB_R2010a.app/toolbox/local/matlab-toolboxunix
Make sure you add this folder to your path when you open Matlab:
addpath('/Applications/MATLAB_R2010a.app/toolbox/local/matlab-toolboxunix')

4. Create the files getschedule.m, testserial.m, testparfor.m, testparfor2.m and testparallel.m. Run each of these files and check your email for the results. An exit status of zero indicates success.

'''For serial compiled jobs - possible to use all the >3000 cores at westgrid'''

'''note this steps to this process are very complicated. '''

5. You do not need any of the cluster support files if you're going to use this method. You are going to be submitting jobs yourself using the linux 'qsub' command. This has NOTHING to do with matlab. You are compiling a standalone version of your script. You will need to include all the supporting functions you use in your script, in the directory you are going to be compiling from. 

6. You will need to do the compiling snowpatch because it has matlab, not orcinus. You will be creating a directory called 'src' and 'deploy'. You will put your files in src. You will open matlab and run this command:

mcc -R -nodisplay -R -nojvm -R -singleCompThread -l -a ./ -m -v -w  enable -d ../deploy yourmainfunction.m

This command is important to understand. You are specifically excluding java interface files -nojvm. You are telling the matlab compiler to automatically make a wrapper with all your function headers in it -l. You are packaging up everything in the directory -a ./

6. This will barf everything in to deploy. You will then transfer over the deploy files to orcinus. You will then need to test your script. It will not work, almost for sure. The command you will likely need to test your script is:

/run_yourmainfunction.sh /global/software/matlab/mcr/v711 <args>

<args> will be your input arguments and no matter what you type, they will be converted to strings. You need to make sure your script recognizes this and uses str2num if need be, or whatever.

7. If that works, and it wont, so don't read this yet, you can now go ahead and edit either mine(Jordan) or Westgrid's PBS file that gets submitted as a job to westgrid. 

8. Now you can edit my python script that will call 'qsub' with the parameter variations that you want.

'''special note 1''' - this is not easy stuff. You will definitely need to look closely at the RLattN stuff to know what the hell I'm talking about. Your best friend in the world will be debugger.py. As you can imagine, editing your code, uploading it to snowpatch, compiling it, uploading it to orcinus, running it, checking for errors and repeating the process, is extremely time consuming. I have scripted this whole process. As you discover errors, it becomes easy to edit your scripts locally, and simply run my debugger. It will do everything for you and get you right back to testing.

'''special note 2''' - look closely at how I save output to orcinus. This is not obvious stuff.

'''special note 3''' - you will need to edit debugger.py to suit your purposes. It will definitely not work out of the box.

'''special note 4''' - look at debugger.py before you even attempt to start this whole thing. There's hints in there that will make your life easier.