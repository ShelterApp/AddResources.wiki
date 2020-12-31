Our repository is public and anybody can have fork it. We can't afford it have our sensitive database credentials or connection strings or azure connection details at any point of time. This information once checked in also remains available in code history and hence very difficult to remove entirely. 

We use concept of secrets to avoid exposing it in code while running it locally for testing and debugging. Thus avoiding checking in the code with credentials inadvertently

Our code uses mongoDb connection string in following format.  

`"mongodb+srv://" + os.environ['DBUSERNAME'] + ":" + os.environ['PW'] + "@shelter-rm3lc.azure.mongodb.net/shelter?retryWrites=true&w=majority"`

This means we need to add DBUSERNAME and PW as secrets/environmental variables. 

All you have to do is following:

1. For Windows users add them as Environmental Variables (user / system)
   Check the link here to how to add Environmental variables in windows. https://www.techjunkie.com/environment-variables-windows-10/

2. For Mac users you need to add them in users bash_profile
   Check the link here for the same: https://osxdaily.com/2015/07/28/set-enviornment-variables-mac-os-x/

Verify that the variables are set correctly:
0. Open the NEW terminal or command prompt.
1. Go to python shell on your machine or in virtual environment by typing `python`. This should bring up python shell as follows
   `Python 3.8.2 (tags/v3.8.2:7b3ab59, Feb 25 2020, 23:03:10) [MSC v.1916 64 bit (AMD64)] on win32``
   `Type "help", "copyright", "credits" or "license" for more information.``
   `>>>` 
2. Once the python shell prompt is available, type `import os` (You might have to `pip install os` package)
3. Then type `os.environ['DBUSERNAME'] `, that should reveal the value you set for it in your environmental variables section
4. Then type `os.environ['PW'] `, that should reveal the value you set for it in your environmental variables section

# Remember never check in code with sensitive credential information.