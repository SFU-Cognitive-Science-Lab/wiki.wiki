## What's an SVN and Why Do I Need To Learn About It? 

**NOTE Mar 2019: Before GitHub, our lab primarily used SVN to share code to lab members so that all of our computers could stay up-to-date with the most recent version of any piece of code. It may be necessary for us to use some of its**

If you know what an SVN is and you're cool with the fact that you're being asked to learn to use an SVN you can skip this part.

An SVN is a kind of "source control." Source control let's a group of people keep a kind "master copy" of a bunch of code (or any kind of text file) that they're working on on some central computer. Then, everyone working on the code can download a "working copy" to their local machine, edit that code, and then upload the code they've changed back into the "master copy."

Why do we need this?

Our goal in bringing in an SVN is to develop software as a group. If you're a MATLAB developer and you're writing good code, you are "factoring out" the parts of your scripts that can be reused in other scripts and creating reusable modules (i.e. independent functions) that are written and tested once but used again and again (like a pro programmer does :)).

If you make good, reusable code and keep it on your computer, we can't use it :(. Also, if someone else makes good reusable code and keeps it on *their* computer, then *you* can't use it :(. We don't want this! We want to be able to share our code with each other. So, we use an SVN :).

## Using the SVN 

'''You're eventually going to need a username/password from Fil. Maybe you should get that now.'''

#### Repository URL
archived:
 svn://rcb7406-2.psyc.sfu.ca/Users/server/Documents/SVN
 svn://rcb7406-2.psyc.sfu.ca/Users/server/Documents/SVN/public
  http://cslab.psyc.sfu.ca/svn

current:
  https://subversion.assembla.com/svn/cslabsvn/

## Important Terms
Let's define some terms. Again, the idea of a SVN is that somewhere we have a bunch of code, which you think of as the **master copy**. You want to download parts of this **master copy** onto your computer to work on it on your own, personal, local computer. Your copy is called the **working copy**. 

The **master copy** sits on a **server**. The place where the master copy sits is called the **repository**. The repository has a URL that points to a specific directory on the server. 

The repository is broken up into **modules**. A module is like a directory. As far as we're concerned, when you download a module, you download the **whole** module.

The MATLAB module is called 'matlab'.

### Checkout - Getting Repository Code On Your Computer

Now we are going to download the MATLAB module from the repository to your local computer.

First, ask Jordan Barnes to give you a username and password for the repository.

You should do a practice try so that you know what is going to happen before you try checking out a module into a directory that you care about. So, create some directory 'temp'. Then, cd into that directory (i.e. go into that directory).

You "checkout" the matlab **module** from the **repository** with the URL above by typing:
> svn checkout svn://rcb7406-2.psyc.sfu.ca/Users/server/Documents/SVN matlab --username gregcoppola

I hope you realize that you'll need to change the username from 'gregcoppola' to whatever your username is.

If this works, then you have successfully imported the module to your local computer, in the current directory that you ran the svn command from! Explore this directory using Finder or however you want to.

This is called **checking out** a module.

### Commit, Add & Import - Saving Changes Back to the Repository and Adding New Code ===
From here on in, if you are prompted for your username, just put '--username yourname' after the svn command you are trying to execute.

We must now make a distinction between different places for you to add code to. The cases are these:
* You have not added a new file. You have changed a file. In this case, you just need to '''commit''' your changes.
* You have added a new file or directory as a subdirectory of a directory that you checked out (see above). In this case, you just _add_ (see below).
* You want to add an entirely new module. That is, you don't want your new file to be contained in any of the directories already on the server. In this case, you need to '''import''' your new code.

#### Committing Code

If you make a change to a file and want to upload your changes to the repository, you need to ''commit'' those changes. Just type:
> svn commit
Make sure you are cd'ed into the same directory that you checked out the code into! A warning to TortoiseSVN users: Your SVN client is flexible about case sensitivity but please make sure that your file name has the same case as the previous version before committing. Many other SVN clients are less forgiving about case mismatches. 

You may get bugged about an editor environment variable not set. In that case use:
> svn commit -m 'some message'

See, SVN wants you to put in a message to other developers about your change. If you don't want to mess around with setting environment variables, the line with -m will always work. Otherwise, you can set the value for EDITOR, or whatever, to the path of a text editor you like.

**Recursion note:** SVN will commit back all of the files you have changed in the directory you type commit in, as well as all subdirectories! It will not commit code from parent directories. (At least, this is the default behaviour) 

If you are within a directory that you have checked out, and you want to add a file to the repository, 

#### Adding New Code 

If you want to add a '''new''' file to the repository, you ''add'' the code. The command for this is:
> svn add filename1 filename2 ...

For example, you can do:
> svn add *.m

'''But!!!''' the files you add won't be saved to the repository until you do another commit.

#### Please note

When commiting to the svn, please do not use the following characters in your naming convention:

 / ? < > \ : * | ”


Also, please do not commit personal things into our SVN. There are other programs for such uses, such as Dropbox.

#### Importing Code

If you want to add a new module to the SVN (that is, you want to add a directory that you do not want to live as a subdirectory of any module already in the SVN), type:
> svn import path-to-your-new-directory URL

Where the URL is given above. (It either is or has a form similar to svn://rcb7406-2.psyc.sfu.ca/Users/server/Documents/SVN)

## Directory Structure
As of April 13, 2010, the directory structure is this:
* individual
* public
* library
* project


As of Feb 20, 2008, the directory structure is this:
* library
* project
* individual

The "library" directory is for common, reusable code only. Please upload to it only when your code is tested and stable. At the very least, clearly mark unfinished code as UNFINISHED with a comment near the top. Your reputation as a coder is at stake when you check into "library".

The "individual" directory has each of our names as subdirectories. That's your sandbox and it lets you keep a backup of your fucking around on the server if you feel like it.

The "project" directory lets others find code that was used on a specific project. It will be up to project teams to decide what the etiquette for each project's directory is.