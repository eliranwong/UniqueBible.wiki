# Custom Python Script

UBA can run your own python script when it starts up.

Python programmers may make use of this feature to develop "plugins" for use with UBA.

# Minimum UBA version

22.25

# How?

On "Set Config Flags" window, enable "customPythonOnStartup".

Enter your customised script in "custom.py", located in UniqueBible folder.

# An example: Overwrite config values:

The following example script set popover window's width and height relative to user screen size (3 quarters in this example).

Enter the following lines in file "custom.py" and start up UBA, with option "customPythonOnStartup" enabled.

> import config

> config.popoverWindowWidth = config.screenWidth * 3/4<br>
> config.popoverWindowHeight = config.screenHeight * 3/4

# An example: run command with main window

UBA's main window is accessible with config.mainWindow

The following script makes UBA to open John 3:16, display and speak "Jesus loves you" on startup.

> import config

> config.mainWindow.runTextCommand("John 3:16")<br>
> config.mainWindow.runTextCommand("SPEAK:::Jesus loves you!")<br>
> config.mainWindow.displayMessage("Jesus loves you!")

