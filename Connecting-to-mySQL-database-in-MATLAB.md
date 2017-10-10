### history

Once upon a time, we compiled MATLAB-mySQL connectors from scratch. This was terrible. We did it for each new release of Mac OS. We did for each new PC that came in the lab. Everyone aged faster than they needed to trying to connect to the SQL database to access the data they worked so hard to collected. Then suddenly, a wise wizard told Caitlyn to fix it. 

We're now transitioning to using the built-in MATLAB database connection tool. 

todo: archive old mexmaci (and PC equivalent) files in case someone needs them

# Getting Started 

This is a bit of a beast. Give yourself 60 minutes to focus on this. The good news is you'll only have to do it once, and then you're done until they release a new version of MATLAB or you get a new machine.

## Installing and using the database driver

You'll need to do this for each version of MATLAB you have installed on your computer. Note: this might be multiple times on a single computer if you have a few installations that you're actively using. Please make sure you have admin privileges, as we'll be digging into some hidden folders to get things working.

Mac users: follow [these instructions](https://www.mathworks.com/help/database/ug/mysql-jdbc-mac.html) exactly. 
PC users: we'll get to you soon. 

todo: get PC version of database driver sorted out

## Making a SQL call

There's a big, sprawling architecture used to make SQL calls and automate some analysis in the lab. Presently underway is a big overhaul of what happens when you type 

> mysql('select rowID from SSHRC_IFExpLvl')

for example. The look and feel of the existing scripts will be the same, but instead of using the mysql.mexmaci to connect to the specified database, we'll be using the JDBC (Mac) or ODBC (Windows) database connection scheme. As such, we have to do some work to restructure the data coming out of the calls, so there will be some bumps along the way. If, moving forward, you get some errors around the "conn" variable, it's probably because your MATLAB path is still prioritizing mysql.mexmaci over mysql.m which will contain code to deal with JDBC/ODBC  input-output. There's an old mysql.m too, which is all comments so if you see that your path is wrong. Unfortunately, there's no avoiding that name if we want to keep our existing scripts functioning.