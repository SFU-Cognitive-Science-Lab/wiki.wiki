### history

Once upon a time, we compiled MATLAB-mySQL connectors from scratch. This was terrible. We did it for each new release of Mac OS. We did for each new PC that came in the lab. Everyone aged faster than they needed to trying to connect to the SQL database to access the data they worked so hard to collected. Then suddenly, a wise wizard told Caitlyn to fix it. 

We're now transitioning to using the built-in MATLAB database connection tool. 

todo: archive old mexmaci (and PC equivalent) files in case someone needs them

# Getting Started 

This is a bit of a beast. Give yourself 60 minutes to focus on this. The good news is you'll only have to do it once, and then you're done until they release a new version of MATLAB or you get a new machine.

## Installing and using the database driver

You'll need to do this for each version of MATLAB you have installed on your computer. Note: this might be multiple times on a single computer if you have a few installations that you're actively using. Please make sure you have admin privileges, as we'll be digging into some hidden folders to get things working.

Mac users: follow [these instructions](https://www.mathworks.com/help/database/ug/mysql-jdbc-mac.html) exactly. 